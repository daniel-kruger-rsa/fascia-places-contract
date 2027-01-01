# Fascia Places API v1

Host-facing geography rail. Hosts consume this; they do not store polygons.

A **host** is a platform that builds Places into its own product. Its members use the host's app, and the host's backend calls this API on their behalf with a host key, never from a client. The host owns its members, its communities and which cells they cover; Places answers questions about geography and knows nothing of members or communities.


- **Base:** `https://places.fascia.network` (production), `http://localhost:8080` (local compose)
- **Version prefix:** `/v1/places`
- **Pack generation (ZA):** `stats-sa-2022` — the default. `mdb-zaf-2020` is still loaded and is the only route from a 2020 ward id to its 2026 successor; ask for either by name with `?generation=`, and read `/v1/places/generations` rather than this line.
- **Every response that resolves a generation** carries the header `x-places-generation: <generation>`, and beside it `x-places-contract`; polygon rows and FeatureCollections also carry `generation` in the body. **Both headers are DECLARED in the contract from 0.56.0 and were declared nowhere before it** -- served on nearly every response, named on five lines of prose, promised by nothing a machine could read. **The header names the pack that answered, and it named the wrong one on three paths until 0.55.0 and on every refusal until 0.56.0.** `/v1/places/search`, `/v1/places/areas/search` and `/v1/places/harvest` without `summary=1` answer with a bare JSON array; the server read the served generation off the body, an array has no such property, and the fallback was this deployment's default country. Measured on production on 26 December 2026: a `country=US` area search answered `200` with `x-places-generation: stats-sa-2022` while every element of its own body said `census-tiger-2026`. **If you persisted an `area_id` against that header rather than against the `generation` field in the body, the pairing is wrong for every non-default country you searched.** The body's field was correct throughout and is the one to persist -- which is what the refusal paragraph further down has always said, for the case where we expected the fault. **And it was wrong on refusals until 0.56.0, by the same fallback and for eight versions longer.** An error body has no `generation` property either, so every refusal fell through to this deployment's default country: measured on the dev stack on 26 December 2026, a `403` refusing India's geometry, a `400` for a missing bbox on India and a `401` on an Indian path all answered `stats-sa-2022` while a `200` on the same country answered `in-abdb-2025`. 0.55.0 fixed the three paths that had been measured and left the fallback they shared in place. **From 0.56.0 a refusal names the default generation of the country asked about, or names none**, and `x-places-contract` is absent wherever `x-places-generation` is, because the two are written together. Ten responses changed, measured before and after across every response class and three countries; **no `200` moved**. Two identically-worded refusals also stopped disagreeing: `/v1/places/layers` carried no header on an unknown generation while the same sentence from every other path carried one.
- **Machine contract:** [`places.v1.yaml`](places.v1.yaml) — where this prose and the contract disagree, the contract wins. Published at [fascia-places-contract](https://github.com/daniel-kruger-rsa/fascia-places-contract), tagged per version so a vendored copy can pin one

## Auth

| Path | Auth |
|---|---|
| `/health`, `/v1/places/generation`, `/v1/places/generations`, `/v1/places/coverage`, `/v1/places/layers` | none |
| Everything else under `/v1/places` | `Authorization: Bearer <host-key>` |

The host key is issued per host and is **server-to-server only**: call Places from your backend. It must never ship in a mobile or web bundle.

Unknown or missing key → `401 { "error": { "code": "unauthorized" } }`. Keys are compared in constant time.

`/` returns 404 in production. Locally it serves a Leaflet tester when `SERVE_UI=1`.

Every read accepts an optional **`generation`** parameter, resolved **within the country asked for**. Omit it and you get that country's default (`GET /v1/places/generation?country=ZA`); name one that country's pack does not hold and the answer is `400 bad_request` — including when the generation exists for another country, because a generation of one pack is not a generation of another. `x-places-generation` reports the generation the response was served from. This is what makes a cutover possible: load the new generation beside the old, compare, then move `PACK_GENERATION`.

Common validation, all `400 bad_request`: `country` must be a two-letter code; `kind` must be one of the layer codes or names; a bbox must have all four edges, `west < east`, `south < north`, within WGS84 range.

#### What `country` does when you leave it out — rewritten in `0.46.0`

**It is never a guess any more, and what happens depends on what else the request names.**

| the request names | leaving out `country` |
| --- | --- |
| an id — `area_id`, `building_id`, `street_id` | **the pack holding that id answers.** It is read from the row, not assumed |
| a `generation` | **the country that generation belongs to.** `?generation=sg-mp-2019` is Singapore |
| a coordinate — `/v1/places/point` | **`400`, unless a `generation` is named.** From `0.46.0` this path requires the request to name the pack — by `country`, or by `generation`, which implies its country |
| neither — the search and bbox paths | the deployment's default country, which you read from `default_country` on `/v1/places/generations` |

**Passing `country` is always correct and always refuses exactly as before.** On the by-id paths it is now redundant rather than required. If you added it to work around the caveat in `0.44.0`, that code is redundant, not wrong.

**`/point` accepts either `country` or `generation`.** The requirement is that the request name the pack, not that one particular parameter be present. `country` is the ordinary way to say it. The contract does **not** mark `country` as `required` on that path, deliberately: OpenAPI 3.0 cannot express a choice between two parameters, and marking it required would assert that a valid request is invalid.

**DO NOT REPLACE THIS REFUSAL WITH A DEFAULT OF YOUR OWN.** The `400` can only fire on a request that names no pack, so a `country` default in your client wrapper guarantees every request names one and **the instrument that catches the mistake can never fire for you**. A coordinate in the wrong country then comes back `no_cell: outside_all_layers` with nothing on the wire saying why -- strictly worse than the server-side default removed in `0.46.0`, because that one was at least visible in our access logs and a client-side one is visible nowhere. Pass the country the caller actually meant, or pass `generation`. This is written down because defaulting the parameter is the natural thing to do when one starts refusing, and a host who did it told us so after taking theirs out.

**Why `/point` refuses instead of searching every pack.** A coordinate lies in exactly one country and the caller knows which. Searching would answer, but a cross-border coordinate would migrate between packs on a boundary edition with nothing in the response saying so — an answer the caller cannot check. An id that resolves in one pack *is* the answer; a coordinate that resolves in one pack is a guess that looks like one.

**What this replaced, because the failure was a success.** Until `0.46.0` an id was resolved inside the default country's generation. Ask for a United States `area_id` without `country=US` and `/area/{id}` answered `200 {}`, `/geojson` an empty `FeatureCollection`, and `/neighbours` `200` with `generation: stats-sa-2022`, South African credits and `count: 0` — and `count: 0` is documented here as a cell with no neighbours, so **nothing on the wire distinguished the two readings.** `0.44.0` published that as a caveat and told hosts to pass `country` on every by-id path; this version retracts the caveat. The same call now answers `census-tiger-2026` with `count: 6`.

**And it was broken inside one country too.** An id from a non-default generation was looked up in the default one, so a `mdb-zaf-2020` cell asked for without a generation answered `200 {}` — and `mdb-zaf-2020` is described below as the only route from a 2020 ward id to its successor, so the one documented use of the non-default pack was the case that silently returned nothing.

### A cell may have no geometry, and `within` says so rather than going quiet

A pack can hold a cell's **name, codes and parent chain without a polygon**. The lawful boundary source for a country may not publish a cell at the level a host needs — India is the case, where the official boundary database carries no urban cell below the municipality and its conditions forbid altering the dataset — so the names exist and the geometry does not.

Two consequences for a reader:

- **`bbox` is omitted** on an `/areas/search` hit for such a cell, rather than returned as four nulls. A client that indexes it unconditionally will read `undefined`.
- **`within` resolves by ancestry** when its target has no polygon: is the target anywhere in the candidate's parent chain. For a pack built from one hierarchy that is containment, not an approximation of it. Where the target *has* a polygon, geometry still decides — South African sub-places and wards come from different sources and genuinely do not nest, so containment remains the truthful test.

**`400 within_unsupported`** when the target has neither geometry nor anything claiming it as a parent:

```json
{ "error": { "code": "within_unsupported",
             "message": "this pack cannot constrain a search to that area…",
             "within": "…" } }
```

Neither mechanism can say what is inside it, and an empty list would be indistinguishable from *no matches* — a host following the right rule would read it as the name being absent from the region. Treat it as *this pack cannot answer that question*.

### A pack may withhold its geometry

Some sources permit their boundaries to be **used** and not **redistributed**. Survey of India is the case: no prior permission is needed to use the Administrative Boundary Database, and altering the dataset is forbidden — so the India pack answers which cell contains a point and never hands over the polygon that decided it.

For such a country, the three endpoints that would return a polygon answer **`403 geometry_not_served`**:

```json
{ "error": { "code": "geometry_not_served",
             "message": "this pack may not serve geometry for IN…",
             "country": "IN",
             "attribution": [ { "source": "Survey of India", "…": "…" } ] } }
```

`/v1/places/geojson`, `/v1/places/area/{area_id}/geojson`, `/v1/places/street/{street_id}/geojson`.

**Everything that is not a polygon still works.** `/point` resolves a coordinate to a cell, `/areas/search` returns cells with their parent chains, `/area/{area_id}` returns the cell. A host that draws boundaries needs a fallback for such a country; a host that picks a cell from a list does not notice.

**And the credit rides along.** Where a source requires acknowledgement, the credit joins `attribution` on every response with room to carry one, beside the layer credits rather than instead of them: `/point`, `/area/{area_id}`, `/area/{area_id}/neighbours`, `/area/{area_id}/geojson`, `/v1/places/geojson`, `/harvest?summary=1`, `/building/{building_id}`, and the `403` itself.

**South Africa carries one as of 0.21.0.** Statistics South Africa supplied the acknowledgement they accept on 20 October 2026, so the South African pack records it and the API hands it over. See "Attribution is not optional" below for what a host must do with it.

### Switch on `error.code`, never on the status alone

Two different `404`s, and a host that reads only the status will conflate them:

| Status | `error.code` | Means |
| --- | --- | --- |
| `404` | `no_pack_for_country` | A settled answer about a country. No pack covers it; it will not start to between two screens |
| `404` | `not_found` | This deployment has no such path — a client bug or a stale client, not a fact about geography |
| `401` | `unauthorized` | The path exists; the key does not, or is wrong |

**A path that does not exist answers `404` with or without a key**, because existence is not a function of who is asking. It used to answer `401`, which hid the route table from unauthenticated callers — an argument that ended when the route table was published. A host read a `401` on a path Places has never served as a route that existed and was protected, and spent effort on a door that was never there. The change shipped in 0.14.0, on 1 October 2026.

Both `404`s assert no generation: **neither `x-places-generation` nor `x-places-contract` is on them**, and `no_pack_for_country` carries `generation: null` in the body. They are the only two responses in the contract that declare no headers at all.

**From 0.56.0 the header is absent on two more kinds of response**, and absence is an answer rather than an omission: a `country` that is not two letters, and **any response for a country that has generations loaded and no default configured** — there this deployment cannot say which generation a request without `?generation=` means, and `default` on `GET /v1/places/generations` is null in exactly that case. **Everywhere else a refusal now names the default generation of the country asked about**, which is the pack the refusal is about; it does not assert that whatever was asked for exists, because the body refuses that in words. **If you need the contract version on a path that may refuse, read `contract` from `GET /v1/places/generation` at boot**, which is where that field exists to be read.

### A country with no pack is refused by name

**`404 no_pack_for_country`**, on every read and on `/coverage` and `/generation`:

```json
{ "error": { "code": "no_pack_for_country",
             "message": "no pack for country IN; this deployment serves SG, US, ZA",
             "country": "IN", "countries": ["SG", "ZA"] },
  "generation": null }
```

This response **asserts no generation** — `generation` is null in the body and `x-places-generation` is absent from the headers. That is the point of it. The alternative, a `200` holding an empty result, cannot be told apart from a coordinate in the sea, and whatever generation it carried would belong to another country's pack: a host obeying *"never an `area_id` without its generation"* would persist a South African generation against an Indian community, using a value we supplied.

A country that is **configured but not yet ingested** is a different answer: reads return `200` and `/coverage` returns `measured: false`, both carrying that country's own generation. "We have no measures yet" and "we do not serve this country" are answers a host acts on differently.

## Layers

Polygons (harvest cells and admin stack) and named points (labels/search only).

**`adm` is the level. `kind` is this API's own word for it, NOT the custodian's -- that is `kind_local`, and the distinction is new in `0.52.0`.** Compare levels with `adm`. `kind` is a fixed vocabulary, so a word means the same KIND OF THING in every pack; label a cell for a person with `kind_local`. **This read "one word means one level in every pack" until `0.54.1`, and that was false:** `ward` is ADM4 in South Africa and ADM3 in Zimbabwe, where it is the pack's floor, and the map from `kind` to `adm` holds one level per word -- so a Zimbabwe pack would be served ADM4 for its wards. Latent, since no deployment holds that pack. **AND `adm` IS NOT A FLOOR TEST EITHER.** Branching on `adm === 'SP'` breaks on Zimbabwe exactly as branching on `kind === 'subplace'` broke on the United States -- a host's sentence, 24 December 2026, after they moved a floor read from the word to the level on the strength of the advice above. Read the floor as a ROLE: `kind=cell`, or `cell_kind` on `/v1/places/generation`, or `/v1/places/layers`, or the smallest area in a `/v1/places/point` response. **From `0.59.0` both tests break WITHIN one country**, which needs no second pack to bite: South Africa serves `stats-sa-2022`, floor `subplace` at `SP`, and `mdb-zaf-2020-gazetted`, floor `ward` at `ADM4`. Hard-code either for South Africa and you are right about one generation and draw an empty map over the other. **The floor belongs to the generation, not to the country.** `kind` still differs by country at the same level — South Africa's ADM3 is a `municipality`, India's is a `subdistrict`, which is a taluk and not a municipality in any sense — and the list grows as countries are added.

**It grew in `0.40.0`, by three words**, for a United States pack: `state` at ADM1, `county` at ADM2 and `tract` at `SP`. **Those three words describe served cells from `0.44.0`** — the pack loaded on 18 December 2026 and `country=US` answers. Until then this paragraph said no United States data was served by anything, which was true when written and stayed in the document for the few hours between the load and the correction. The three words also mean **`/v1/places/layers` now returns thirteen entries per country rather than ten**, the three new ones with `held: false` everywhere. Read `held`; do not count entries.

### `kind_local` — the custodian's word, and how far each one is sourced

**New in `0.52.0`, nullable, beside `kind` on every cell and on the `/v1/places/layers` catalogue.**
`kind` is ours; this is theirs — **to the extent we can show it, which is measured and is not
uniform.** Two cells with the same `kind` can differ here, and in two packs most of the interesting
ones do.

**Corrected in `0.54.3`. This heading read "the custodian's own word" and the line above read
"`kind` is ours; this is theirs" with nothing after it.** Since 24 December 2026 a build step
refuses to ship a word that does not appear inside a passage published by the custodian of that
level. Of the 30 words below, **10 are served exactly as published, 18 are quoted from a published
passage and then re-cased or re-numbered by us** — `Province` is title case and singular where
section 103 of the Constitution is lower case and plural — and **2 are quoted from nothing at
all**, marked in the table. **The first two figures read 11 and 17 in `0.54.3`**: `Subzone` moved
between the groups in `0.54.4` when a sentence of URA's prose replaced the dataset title it had
been resting on, and because that sentence is lower case and plural the better evidence made the
exact-match count go down. Read neither figure as a score. For those two, everything held is a column heading or a layer name
(`MP_NAME`, `SP_NAME`, `MainPlace2022`, `SubPlace2022`), which is data rather than prose. A letter
to Statistics South Africa is outstanding.

**If you print this beside a credit naming the custodian, the arrangement attributes the word to
them.** Do not do that for the two marked words, and remember for the other seventeen that the word
is theirs while its capitalisation is ours.

| Pack | ADM1 | ADM2 | ADM3 | MP | SP |
|---|---|---|---|---|---|
| ZA | Province | **Metropolitan Municipality** (8) / **District Municipality** (44) | Local Municipality | Main Place *(sourced by nothing)* | Sub Place *(sourced by nothing)* |
| IN | State | District | Sub District | — | Village |
| SG | Region | — | — | Planning Area | Subzone |
| US | State | **County** (2,999) / **Parish** (64) / **city** (40) / **Borough** (13) / **Census Area** (11) / **Planning Region** (9) / **City and Borough** (4) / **Municipality** (2) / **null** (2) | — | — | Census Tract |
| ZW | Province | District | Ward *(ADM3, its floor)* | — | — |

**Zimbabwe was surveyed on 24 December 2026, before its pack loads anywhere**, and its words come from the custodian: the OCHA dataset sourced from ZIMSTAT says "Admin 1: 10 Province, Admin 2: 91 District, Admin 3: 1961 Ward", counts that check against its own workbook exactly, and ZIMSTAT's 2022 census report heads its sections "Bulawayo Province" and "Harare Province" and its tables "Ward". Its ward is ADM3 and is the pack's floor, so `MP` and `SP` are empty for it rather than null. **One thing Zimbabwe does not tell you through this field:** section 267(1) of its Constitution names two of the ten provinces "Bulawayo Metropolitan Province" and "Harare Metropolitan Province", and ZIMSTAT writes neither -- its boundary rows are "Bulawayo" and "Harare" with an empty type column, and "metropolitan" appears nowhere in its census report. This field carries the custodian's wording, so it reads `Province` for all ten. If you need the constitutional category, this is not where to read it.

**The two bolded cells are why the field exists.** No enum can hold them: an enum carries one word
per tier per pack, and these two custodians use several words at one tier. 145 of the 3,144 United
States ADM2 cells (4.6%) and 8 of South Africa's 52 (15.4%) were described with a word their
custodian does not use, and still are by `kind`, which is now documented as ours rather than theirs.

**All four per-pack `kind` defects are corrected: Singapore's three in `0.53.0` and India's one
in `0.54.0`.** Singapore's ADM1, MP and SP read `region`, `planning_area` and `subzone`, which are
URA's own words; India's SP reads `village`, which is the Survey of India's. **No `area_id` changed
in either release** -- both packs hash the custodian's own codes into their ids and neither seed has
ever carried `kind`. What remains is the two defects no vocabulary can reach, because their
custodians use several words at one tier: the United States' nine ADM2 terms and South Africa's
eight metros. `kind_local` is the answer to those and is the only answer to them.

**Singapore's and India's rows are the ones where `kind` and this field now agree, and the field
is still not redundant there.** From `0.53.0` Singapore's `kind` reads `region`, `planning_area` and
`subzone`, and from `0.54.0` India's SP reads `village`; this field reads `Region`, `Planning Area`,
`Subzone` and `Village`. One is a snake_case vocabulary member you branch on, the other is the
word you print -- the custodian's, to the extent recorded above. **India's ADM3 is where that distinction is visible**: `kind` says
`subdistrict` and this field says `Sub District`, two words with a capital on each, which no enum
member will ever be. Read this one when you are showing a person a word.

**`null` means the source gives no word, and is never `kind` repeated.** Carson City and the
District of Columbia carry no legal term in the Census Bureau's own data, so both are null.

On `/v1/places/layers` null is about a layer rather than a cell, and means one of three things that
`held` and the row's `kind` tell apart: the country does not hold that layer (`held: false` -- the
catalogue lists the whole vocabulary, so South Africa's rows include `state`, `county`,
`subdistrict` and `tract`); the layer holds more than one word, so read it off each cell (`held:
true` and null -- United States ADM2 and South Africa ADM2, and no others); or the row is not a
custodian's cell tier at all (`geoname`, `street`, and `locality`, which is derived here rather
than published, so `LOC` is null in every pack).


| Code | `kind` (ZA) | `kind` (IN) | `kind` (US) | Source | Role |
|---|---|---|---|---|---|
| ADM1 | `province` | `state` | `state` | geoBoundaries / MDB · SOI ABDB · Census TIGER | Admin — **India said `province` until 24 December 2026**, which is not a word any Indian source uses for a State; corrected after a host reported it |
| ADM2 | `district` | `district` | `county` | geoBoundaries / MDB · SOI ABDB · Census TIGER | Admin — **and the parent of the United States harvest cell**, which no other pack does at this level |
| ADM3 | `municipality` | `subdistrict` | — | geoBoundaries / MDB · SOI ABDB | Admin — **the same level, a different thing** |
| ADM4 | `ward` | — | — | geoBoundaries / MDB · OCHA COD | Admin — **and Zimbabwe's harvest cell**, because the ward is its finest official tier and nothing below it is published by any provider. Which deployments hold that pack is a question for `/v1/places/generations` and not for this table |
| MP | `mainplace` | — *(none; see below)* | — | Stats SA Census 2022 | Place |
| SP | `subplace` | `village` | `tract` | Stats SA Census 2022 · SOI ABDB · Census TIGER | **The harvest-cell tier, and no two packs spell it the same way any more.** South Africa declares `subplace`, India `village` (**`subplace` until `0.54.0`**), Singapore `subzone` (**`subplace` until `0.53.0`**) and the United States `tract`. That is the point of `kind=cell`: four packs, four words, one role. A declaration is stable; which of them a deployment holds is not, so read `/v1/places/generations` for that and `cell_kind` on `/v1/places/generation` for the word you will get back. Not every pack's floor; read `cell_kind` below |
| GN | `geoname` | — | — | GeoNames (feature class P) | Label / search — **not** a harvest cell. Hits carry `capital_of`: `national`, `province`, `district`, `municipality` or `null` |
| LOC | — | `locality` | — | OpenStreetMap (ODbL) | **Unofficial cell** — named by OSM, by no government. No polygon, so containment never reaches one and it never answers `/point`; reached by name. **South Africa's pack holds 9,215 of them since 29 October 2026**, 2,134 carrying `codes.same_name_as_parent`; a pack that holds none answers `200` with an empty array rather than `400`, so a fallback onto this tier can still be written and tested against a country that has no localities. A locality carries `lng`/`lat` and **no `bbox`**, and its identity is `codes.osm_type` plus `codes.osm_id`, never its name |
| ST | `street` | — | — | OpenStreetMap (ODbL) | Label / search — **not** a harvest cell. One row per street per SP |


`kind` query params accept either the code (`SP`) or the name (`subplace`). **An `adm` code resolves to whichever word that country's pack uses**, so `kind=ADM3` finds municipalities in South Africa and sub-districts in India without the caller knowing which. A literal word that the country does not use returns nothing rather than an error, the same as a bbox over the sea.

**`kind=cell` asks for the harvest cell whatever it is called, and from `0.38.0` that is the one to use.** The harvest cell is not the same `kind` in every country. **South Africa declares `subplace`, India `village`, Singapore `subzone`, the United States `tract`, and Zimbabwe `ward`** — Zimbabwe's finest official tier is ADM3, with nothing below it from any provider. **Three of those five packs have had their floor word change since 3 December 2026** — Singapore's in `0.53.0`, India's in `0.54.0` — which is exactly the reason to ask for the role and not the word. Those are declarations, which hold wherever a pack is or is not loaded. A country whose pack a deployment does not hold answers `404` `no_pack_for_country` and never a cell kind, and `/v1/places/generations` is what says which those are. **The United States declaration became a pack in `0.44.0`**, having been declared in `0.40.0`; until 18 December 2026 this paragraph said there was no United States pack anywhere, in production or development. **Corrected in `0.39.2`**, which named four countries as though each answered. `cell` is the role rather than a tier name, so a client serving more than one country does not have to know which word each pack uses — and **`/v1/places/generation` reports `cell_kind`** so you can read what you will get instead of trusting the alias.

**Until `0.38.0` the default was the literal `subplace` and that was a wrong answer, not a missing one.** `/harvest` and `/geojson` asked without `kind` resolved to `subplace`, so for a pack whose cells are called something else they answered `200` with an empty list — which reads as an empty region rather than as a question that does not fit the pack. The default is now the pack's own floor. `kind=subplace` still works exactly as it did and is simply empty where there is no sub-place tier.

**A country may hold no cell at a level, and that is not a gap in the pack.** `ADM4`, `MP`, `GN`
and `ST` are all absent from the India pack. **This sentence read "`LOC` is absent from South
Africa's" until `0.40.0`, and that stopped being true on 29 October 2026**, when South Africa began
serving 9,215 localities — the table above has said so since, and these two lines disagreed with
each other for six weeks. Corrected here rather than quietly dropped, because a host may have
written that absence into a branch. A layer a pack
does not hold answers `200` with an empty array rather than `400`, and
[`/v1/places/layers`](#layers) reports what a country actually carries — read it rather than
assuming the South African stack.

**`SP` means the finest official cell, not "a subdivision of a settlement".** This is the one
place where reading the code's English will mislead you. South Africa has two place levels below
ADM3 — a `mainplace` and the `subplace` inside it — and India has one, the revenue village. The
village is `SP` because `SP` is the floor of the official stack, and the floor is what the rest of
the API is built on: harvest cells are `SP`, streets are merged one row per street per `SP`, and a
`LOC` cell's official parent is the `SP` containing it.

So an Indian village is **not** the counterpart of a South African sub-place, despite sharing the
code:

| | cells | median km² | hangs off |
|---|---:|---:|---|
| ZA `mainplace` | 13,698 | 3.23 | `municipality` (ADM3) |
| ZA `subplace` | 24,743 | 1.93 | `mainplace` |
| IN `subplace` (a village) | 44,262 | 4.81 | `subdistrict` (ADM3) |
| US `tract` | 84,415 | 4.88 | `county` (ADM2) |

**A UNITED STATES TRACT AND AN INDIAN VILLAGE ARE THE SAME SIZE**, 4.88 km² against 4.81, and
both rows are measured over served cells. **This paragraph said 4.52 and that `country=US` answers
`404` until `0.49.0`** — an eighth stale claim of the same family `0.44.0` corrected seven of, and
the only one of them that contradicted its own table two lines above. The figure moved to 4.88 in
`0.44.0`, measured across all 84,415 tracts, and this sentence kept the placeholder it had carried
while there was nothing to measure. A reader who trusted the prose over the table would have
concluded the pack did not exist. It is here because the pair is the useful thing to know: the two
packs put a cell of almost identical area behind very different drawings, and `geometry_scale`
below is the field that tells them apart. **Cell size and
boundary confidence are independent, and only one of them is in this table.**

A village hangs **directly off ADM3**, which is where a South African *main* place hangs, and by
median area it is larger than one. If your logic is "register at `MP`, `SP` is too fine", that
logic inverts between the two packs: in India `MP` is empty and `SP` is the settlement.

**A United States tract hangs off ADM2, higher than either**, which makes this a three-way
spread rather than a pair — added to the table in `0.40.0`, when the kind was declared, and
measured in `0.44.0`, when the pack was loaded. **The median area was promised here as soon as
there was a pack to measure, and 4.88 km² is that measurement**, taken across all 84,415 tracts in
production. It replaces 4.52, which this table carried while saying in the same breath that the
median was neither measured nor guessed at — a figure with no stated provenance, which is the
worse half of that contradiction. The population figure that decided the floor is unchanged:
331,449,281 people, a median of 3,761 per tract.

**The cell count moved by one, and `0.45.0` can say why.** The Census Bureau's own count for the
50 states and DC is **84,414**, which is what this table carried until `0.44.0`. We load **84,415**
from the Bureau's own files, measured on every run and identical on our development stack and in
production, from downloads with matching hashes.

**Both are right, for different vintages, and the whole difference is Connecticut.** Measured on
19 December 2026 by joining every tract we serve to the 2020 Decennial Census by GEOID:

| | this pack (2026) | 2020 census |
| --- | --- | --- |
| total | 84,415 | 84,414 |
| Connecticut | 884 | 883 |
| everywhere else | **83,531** | **83,531** |

Outside Connecticut the two are not merely the same size — they are the **same GEOIDs**, tract for
tract. Connecticut's eight counties were replaced by nine councils of governments after 2020, and
the state went from 883 tracts to 884 with them. **Earlier versions of this paragraph said "we do
not know which is right and this document does not guess", which was the honest answer until the
join was measured.** The number above is still what we serve.

**NU** on MP/SP names = Stats SA **Non-Urban** (farm/rural remainder), not a suburb.

Always persist `area_id` **with** `generation`. An id without a generation is not a stable key.

---

## Checking your transport

**If anything between you and this API rebuilds a response rather than forwarding it, read this.**
A layer that enumerates the fields it passes on drops every field added after it was written, and
we add fields additively and deliberately. One host's Edge layer dropped three of ours over five
weeks — `loaded`, then `contract`, then `attribution`. The third meant a rights holder's
acknowledgement was absent from a member's licence screen for at least three hours while every
check on either side passed: their source was correct, our response was correct, and the deployed
thing in between was not. Nothing knew what a complete answer looked like, so nothing could tell.

**So every tag publishes `examples.v1.json`: a complete real response per path, generated from a
live deployment rather than written by hand.**

```
https://raw.githubusercontent.com/daniel-kruger-rsa/fascia-places-contract/<tag>/examples.v1.json
```

| It | Because |
|---|---|
| Is an **example**, not a schema | A schema makes you build a validator, and a validator is one more thing that can be wrong in the same silent direction. The assertion here is blunt: every key path in the file survives your transport |
| Needs **no host key** to fetch | A check that needs a production credential either does not run, or the credential ends up somewhere it should not be. Both end with the check not running |
| **Carries the contract version** in `contract` | Drift between the tag you pinned and the version we serve becomes a signal rather than something noticed later |
| Lists **`key_paths_covered`** | Every key path across every example, flattened, so the assertion can be a set comparison instead of a tree walk |
| Says what it **does not** cover | An optional field only appears when the data warrants it, so coverage is a property of the calls in the file. A field no example exercises is one this cannot protect, and that is stated rather than left to be discovered |
| Says what a **skip** costs, and what that cannot tell you | Every example lists `key_paths_unique_to_this_example`, the key paths it and no other produces, so a gate can print what it just stopped testing beside the reason. **An empty list means nothing is lost by skipping that example ALONE -- not that the skip is free:** a path two examples produce is unique to neither and sits on neither list. Most paths here have more than one producer, and the file publishes both counts. To price a SET of skips, assert against the paths of the examples you KEEP |

**Point it at your deployed component, not your source.** This is the whole of the incident above:
source was correct for three days while the thing serving members was not, and every check either
side had looked at source. The shape that would have caught all three fields is — fetch the
example, send the same call through your own deployed proxy, assert recursively that no key was
lost. That makes it a deployment gate rather than a build gate, which is a different thing and the
one that matters.

**And if the file cannot be fetched, report that you could not check — never pass.** A check whose
silence cannot be told from its absence is not a check, and that applies to this instrument as much
as to anything it measures.

## Public

### `GET /health`

```json
{ "ok": true }
```

### `GET /v1/places/coverage`

What this pack can and cannot answer for a country, as **data a host reads** rather than a country list it ships — one that would be wrong inside a single country anyway, since sparse Farmall AH identifies buildings better than dense Faerie Glen.

| Query | Required | Notes |
|---|---|---|
| `country` | no | Omitted, falls to the deployment's default country, read from `default_country` on `/v1/places/generations`. The contract declares no default |
| `generation` | no | Default the pack's |

As served on `/v1/places/coverage?country=ZA` — the default generation, `stats-sa-2022`:

```json
{
  "country": "ZA",
  "generation": "stats-sa-2022",
  "measured": true,
  "layers": {
    "cells": true,
    "geonames": true,
    "streets": true,
    "cell_stats": true,
    "neighbours": true,
    "buildings": true,
    "population": false,
    "housing_units": false
  },
  "measures": {
    "buildings_any": {
      "value": 0.9966455159034878,
      "detail": {
        "cells": 24743,
        "source": "google_open_buildings",
        "structures": 29766025,
        "cells_with_any": 24660
      }
    },
    "crowding_10m": {
      "value": 0.44999998807907104,
      "detail": {
        "p50": 0.44999998807907104,
        "p90": 0.949999988079071,
        "note": "mean other structures within 10 m; sizes a building picker, per cell on /area/{id}",
        "measured_cells": 24660
      }
    },
    "osm_entrance_ref": {
      "value": 0.015839041095890412,
      "detail": {
        "note": "an entrance picker is only worth building where this is high",
        "with_ref": 74,
        "entrances": 4672
      }
    },
    "osm_housenumber": {
      "value": 0.019473931722990247,
      "detail": {
        "with": 78720,
        "buildings": 4042327
      }
    },
    "osm_levels": {
      "value": 0.014981469831609367,
      "detail": {
        "with": 60560,
        "buildings": 4042327
      }
    }
  },
  "cells_uncovered": null,
  "guidance": {
    "building_candidates": 2,
    "entrance_picker": false
  }
}
```

- **This example carried no `layers` object at all until 1 January 2027, and named `mdb-zaf-2020` — a generation that stopped being the default on 4 November 2026.** Every figure in it was a vintage behind as well. It is reproduced above exactly as `/v1/places/coverage?country=ZA` answers in production, which is the only form worth publishing: a reader comparing this block against a live response should see the same bytes. **Read `population: false` and `housing_units: false` here by the rule three paragraphs down** — South Africa's are permanent, Census 2022 being published at ward level and the harvest cell being the sub-place, not an ingest that has yet to run.

- **`cells_uncovered` is land we have no cell for at all, and it is deliberately not a measure.** Every entry in `measures` is a fraction of *our* cells or structures; this is square kilometres of land a **newer edition of the same custodian's boundary** delineates and our cells do not cover. Its denominator is not ours, which is why it sits outside `measures` — a km² figure run through a formatter built for fractions renders `12.13` as `1213%`. **`null` means not measured; it never means there is no gap.** A pack that measured and found none reports `km2: 0`. **SINGAPORE'S DEFAULT REPORTS `null` SINCE 29 DECEMBER 2026 and is now this rule's own example rather than its counter-example**: the default moved to `sg-mp-2025`, whose cells are Master Plan 2025 subzones, and nobody has compared those against MP2025's planning areas. The measurement below is unchanged and still served, on `?generation=sg-mp-2019`.

As served on `/v1/places/coverage?country=SG&generation=sg-mp-2019` — **not** on the default:

```json
"cells_uncovered": {
  "km2": 12.13,
  "detail": {
    "share": 0.015221,
    "compared_with": "URA Master Plan 2025 Planning Area Boundary (No Sea)",
    "measured": "2026-12-02",
    "by_parent": [
      { "name": "CHANGI BAY", "km2": 9.66 }, { "name": "CHANGI", "km2": 1.89 },
      { "name": "WESTERN ISLANDS", "km2": 0.37 }, { "name": "PASIR RIS", "km2": 0.16 }
    ],
    "by_parent_km2": 12.08
  }
}
```

  **`by_parent` does not sum to `km2` and is not meant to** — it names the largest pieces, and `by_parent_km2` (12.08 of 12.13) is what they account for. Reconcile against that, never against `km2`.

  **Read `by_parent`, not the national `share`.** Singapore's 1.52% hides the shape: 9.66 of the 12.13 km² is Changi Bay, a planning area `sg-mp-2019` holds as 1.97 km² with a single subzone — so the land Master Plan 2025 assigns to it that that generation cannot answer for is nearly five times what it has. The other three are fringes. A coordinate in any of it answers `no_cell: { "reason": "outside_all_layers" }` **on that generation**. **On the default it has not been re-measured**: `sg-mp-2025` holds a CHANGI BAY subzone of its own, so the land is probably answered for now — probably, which is not a measurement, which is why the default reports `null` rather than `km2: 0`.

- **`buildings_any`** is the structural number: can a building be identified *at all*. **`osm_*`** are the quality-of-life numbers: entrances, floors, house numbers. They are reported separately on purpose — conflating them builds a feature that works in one country and is absent in another.
- **`crowding_10m`** is the mean number of **other** structures whose centroid lies within 10 m of a structure's centroid, averaged over a sample per cell. It sizes a picker. It is **measured, not derived from density** — settlements cluster, so a density estimate understates a township threefold. Measured for ZA: median 0.47 across cells, 2.25 in Khayelitsha, 0.43 in Faerie Glen, 0.23 in the Johannesburg CBD.
  Note it is not the same number as the `within 10 m` column in the Stage 0 table, which counted structures around a *simulated fix* and included the structure itself, and so runs about one higher.
- **`guidance`** is convenience, not gospel: `building_candidates` is the country-typical list length, and the per-cell figure on `/area/{id}` is the one to use. `entrance_picker` is false where almost no entrance carries a `ref`.
- `measured: false` means no ingest has measured that country yet. It is not a 404 — the pack simply does not know.
- **`layers` says what the pack holds, and `false` means absent rather than empty.** Check it before rendering a zero as "none here":

| A response | With the layer absent | Indistinguishable from |
| --- | --- | --- |
| `/v1/places/streets?q=…` | `[]` | no street of that name |
| `/v1/places/area/{id}/neighbours` | `count: 0` | a cell with no neighbours |
| `/v1/places/area/{id}` | no `stats` | an unmeasured cell |
| `/point?include=building` | no candidates | no structures nearby |

  Those four cases are the same bytes either way, so a host that says "nothing here" without consulting `layers` will eventually say it about a layer that was never ingested. `/coverage` itself is the exception — `measured: false` already says it does not know. Every key is present either way, including for a country configured but never ingested, where all of them read `false`. Read from the data, not from what an ingest recorded, because a fixture pack records one source for everything and a half-run ingest can record a source whose rows were never written.

### `GET /v1/places/generations`

**A generation belongs to a country.** Census years differ, so cadence does: South Africa can sit on 2011 cells while another country's pack is already on a newer vintage. Each country has its own default and its own cutovers.

Everything this pack holds. During a geography change the old and the new generation are both loaded, and a host can read either one. **Both shapes below are read from production, not drawn by hand** — they showed one generation, marked the retired one `"default": true` and named four layers where nine are served, for every tag from `0.29.0` to `0.33.0`. A host told us, which is the only reason this paragraph and its own illustration now agree.

```json
{
  "default": "stats-sa-2022",
  "generations": [
    { "generation": "stats-sa-2022", "loaded_at": "2026-10-27T08:38:16.348Z", "default": true,
      "layers": ["counts_buildings","coverage","derived","lines_streets","places_census",
                 "places_osm","points_geonames","polygons_adm","polygons_ward_mdb"] },
    { "generation": "mdb-zaf-2020", "loaded_at": "2026-10-22T04:01:21.544Z", "default": false,
      "layers": ["counts_buildings","coverage","derived","lines_streets","places_census",
                 "points_geonames","polygons_adm"] }
  ]
}
```

The two differ by exactly the layers the newer pack added: `places_osm`, the locality tier, and `polygons_ward_mdb`, the 2026 ward layer. **`default: false` is not "retired"** — `mdb-zaf-2020` is fully readable, and is the only route from a 2020 ward id to its successor.

```json
{
  "default_country": "ZA",
  "default": "stats-sa-2022",
  "generations": [ { "generation": "stats-sa-2022", "…": "…", "default": true },
                   { "generation": "mdb-zaf-2020", "…": "…", "default": false } ],
  "countries": [
    { "country": "ZA", "default": "stats-sa-2022", "loaded": true,
      "generations": [ { "generation": "stats-sa-2022", "…": "…" },
                       { "generation": "mdb-zaf-2020", "…": "…" } ] }
  ]
}
```

`countries` is the whole picture; the top-level `default` and `generations` describe the **default country**, so a host written against the single-country response keeps working. `loaded: false` means a country is configured but its pack has not been ingested yet.

**`loaded: true` does not mean readable without `?generation=`, and `default: null` is where that shows.** A country can have generations ingested and no default configured, and then every read that does not name a generation is refused `400 unknown generation for country <CC>` while a read naming one of its loaded generations answers `200`. Measured on a dev stack on 26 and 27 December 2026: Zimbabwe served `loaded: true`, `default: null` and one loaded generation, refused `/v1/places/coverage?country=ZW`, and answered `200` for the same path with `&generation=zimstat-zwe-2018`. **Branch on `default`, not on `loaded`**, to decide whether you must pass the parameter. Both fields are declared `required` from `0.56.0`, and `default` is declared `nullable` — it always could be, and said so nowhere.

A generation appears here once an ingest has written its `pack_meta` row.

### `GET /v1/places/generation`

Takes `country` (default: the deployment's default country) and `generation` (default: that country's default generation).

```json
{ "country": "ZA", "generation": "mdb-zaf-2020", "loaded": true, "contract": "0.21.0",
  "cell_kind": "subplace", "geometry_scale": null, "no_rights_claimed": [],
  "attribution": [ { "source": "Statistics South Africa", "statement": "…", "…": "…" } ] }
```

Pin this on the host, with the country. When it changes, refresh cached `area_id`s. A country with no pack gets `404 no_pack_for_country`, not the default country's generation.

**`generation` works here from `0.42.0`, and before that it was accepted and ignored.** A query string accepts anything, so the parameter was never refused -- it was read by nothing. `?country=ZA&generation=mdb-zaf-2020` answered `200` naming `stats-sa-2022`, with that generation's `boundary_provenance`, `geometry_scale`, `attribution` and `cell_kind`; `?country=ZA&generation=totally-made-up` answered `200` with the same body, where every other endpoint refuses an unknown generation with `400` naming it. **So the one endpoint whose job is to say which pack answered was the one endpoint you could not ask about a pack.** A host on a non-default generation was handed a provenance chain and a stated map scale belonging to different boundaries, under the name of the generation it asked about. **If you have ever called this path with `?generation=`, re-read it** and compare the `generation` in the response against what you asked for. Reported by a host on 13 December 2026, from this document and the contract -- both of which said the path takes `country`, which was true and was the smaller half of it.

**`contract` is the version of [the published contract](https://github.com/daniel-kruger-rsa/fascia-places-contract) this deployment implements.** Compare it at boot against the version you vendored. Below your floor deserves its own failure reason — *the server is older than this app expects* — and never a sentence about geography: a rollback past your floor would otherwise serve you a contract you did not pin, with every call looking fine. It is also on every response that carries `x-places-generation`, as `x-places-contract`.

**`attribution` is this country's display duty** — the credits whose sources require acknowledgement, each with the wording that source has approved, and empty where no source asks for one. Build the licence screen from it at boot; see [Attribution is not optional](#attribution-is-not-optional).

**`cell_kind` is the `kind` this pack's harvest cells are. New in `0.38.0`.** Read it here, at boot, rather than assuming. **South Africa declares `subplace`, India `village`, Singapore `subzone`, the United States `tract` and Zimbabwe `ward`** — confirmed on the wire 4 December 2026 for the first group, 18 December 2026 for the United States, and 24 December 2026 for Singapore and India, whose words moved in `0.53.0` and `0.54.0`. A pack a deployment does not hold is not readable from here at all, so this path answers for the loaded packs only and `/v1/places/generations` lists which those are. **Corrected in `0.39.2`**, which listed all four countries without saying two of them answer `404`, and **again in `0.44.0`**, which is when the United States stopped being one of the countries that answered `404`. It is what makes `kind=cell` safe to depend on — you can see what the alias will give you instead of trusting it to mean what you hope.

`null` means this deployment has no declaration for that country, which is **not** the same as the field being absent: a country can be configured and hold nothing. On `null`, send no `kind` and take the default. **Do not substitute `subplace`** — that is exactly what this API did until `0.38.0`, and it is why `/harvest` answered `200` with an empty list for a country whose cells are called something else.

**`geometry_scale` is at what map scale this pack's cell boundaries were drawn, as the custodian states it. New in `0.39.0`.** Read it at boot, for the same reason as `cell_kind`: an outline does not say how accurate it is, and sometimes the accuracy is of the same order as the cell.

```json
{ "country": "IN", "generation": "in-abdb-2025", "cell_kind": "subplace",
  "geometry_scale": {
    "layer": "polygons_soi_abdb",
    "scale": "1:1000000",
    "stated_by": "custodian",
    "stated_on": "2026-12-02",
    "superseded": { "scale": "1:50000", "accuracy_m": 12.5, "source": "…" } } }
```

**Why you want this.** Answering a letter about something else, Survey of India volunteered that the boundary layer behind the India pack is at **1:1,000,000**. A median cell in that pack is 4.81 km². The band of doubt such a ratio implies is a few hundred metres — so **more than half of a typical cell lies inside the uncertainty of its own edge, and roughly one cell in eight is smaller than that uncertainty altogether.** A `/point` answer against such a cell is less a wrong answer than a question the data cannot be asked. If you resolve coordinates to cells and act on the result, this is the field that tells you when not to.

**No derived number is served.** The metres implied by a ratio depend on a map convention *you* choose: 0.25 mm of map gives ±250 m at 1:1,000,000, and the conventional 0.5 mm gives ±500 m. That choice is yours to defend, so you get the ratio the custodian stated rather than our arithmetic on it.

### And from `0.41.0`, the per-cell half of that question

**`geometry_scale` tells you a pack may not be answerable. `perimeter_m` tells you whether the cell you actually got is.** It is on `/v1/places/area/{id}` beside `area_m2`, and the two together give you the formula:

```
share = min(1, perimeter_m * w / area_m2)
```

the fraction of that cell lying inside a band `w` metres wide either side of its own boundary. Exact for a thin strip, pessimistic for a compact one, which is the direction to err in. **Measured through this API on two cells of one Indian pack:**

| cell | `area_m2` | `perimeter_m` | share at ±250 m |
|---|---:|---:|---:|
| Pune (M Corp) | 510,884,370 | 171,710 | **8.4%** — a cell you can act on |
| Pachambe Punarvasan Khershet (N.V.) | 7,120 | 335 | **100%** — a cell smaller than the doubt about its own edge |

**That is the whole point: one pack, one stated scale, and two cells on opposite sides of usable.** Before this field a host could only refuse the country or trust all of it.

**Use `area_m2` and never `area_km2` as the denominator.** `area_km2` is rounded to 0.1 for reading, which is 100,000 m² of granularity — the second cell above serves `area_km2: 0`. The first version of this change published the formula over `area_km2`, and the cells it exists to flag are exactly the ones that make it divide by zero.

**`w` is yours and it comes from `geometry_scale`, read once at boot.** Where `geometry_scale` is `null` — **South Africa, Singapore and the United States, all three of them, today** — no custodian has stated a scale, nothing is known about positional accuracy in either direction, and **you do not have a band.** Do not borrow India's. Run 250 m over South Africa's 24,743 sub-places and the median share comes out at **92.5%** with 11,139 cells swallowed whole, entirely because they are small (median 1.93 km²) and not because anyone has suggested their boundaries are uncertain by 250 m. The smaller cells always look worse on a band that was never theirs.

**`superseded` carries figures the custodian published earlier and has since overridden** — for India, the ISO 19115 record's 1:50,000 and ±12.5 m. They travel along rather than being hidden, so that anyone comparing the two finds both. **Do not use them.** Where a custodian's answer and their own published metadata disagree, the answer governs.

**`no_rights_claimed` names the layers whose custodian states that no rights are claimed in the material. New in `0.40.0`.** Always present, always an array, and **no longer empty everywhere: South Africa and Singapore answer `[]`, and the United States answers one entry naming `polygons_tiger`.** **Corrected in `0.44.1`**, which is the version that should have carried it: `0.44.0` loaded that pack and left this sentence saying the array is `[]` on every country served — the one claim in this document that a host could act on by never rendering a custodian's statement at all.

```json
{ "country": "XX", "generation": "…", "no_rights_claimed": [
    { "layer": "polygons_tiger",
      "stated": "…the custodian's own words…",
      "stated_by": "…who said it…",
      "stated_on": "2026-12-16",
      "url": "https://…" } ] }
```

**Why `attribution` could not tell you this.** That array is the display duty, and it is built from layers that record a credit. A layer with **no rights holder** contributes nothing to it — which is correct, and unreadable: a gap in the duty looks exactly the same whether nothing is owed or nobody recorded what is. One of those means your licence screen is complete and the other means it is wrong. Until 19 December 2026 every pack served had a rights holder behind every layer, so the distinction had never had to exist. **The United States pack populates this array:** one entry, for `polygons_tiger`. South Africa and Singapore serve `[]`, which is the statement that they claim no such layer. `counts_census_dhc_2020` is **not** listed even though its `statement` carries the same sentence, because an entry here names the dated public document it was read in and that document has been read for the boundaries product and not for the counts product.

**It does not say "public domain", and the pack behind it does not either.** Whether a work is free of copyright has different answers in different jurisdictions — 17 U.S.C. 105 is about United States copyright and nothing else — and that is not ours to answer for a custodian. You get **who said what, when, and where you can read it yourself.** The conclusion is yours to draw. Same discipline as `geometry_scale`: the custodian's ratio, never our arithmetic on it.

**A claim with nobody's name on it is not served at all.** A layer recording the statement and naming nobody as having made it is left out of this array rather than published with blank fields — the same rule that stops a bare `scale` being served. A claim nobody is on record as having made is *ours*, and publishing it under a custodian's field name would make it look like theirs.

**A layer can appear here and still owe you a credit.** The U.S. Census Bureau states, inside every TIGER/Line shapefile's own metadata, that the products are *not copyrighted* **and** that *acknowledgement must be given to the U.S. Census Bureau as the source* — both halves, in one sentence. So the same layer may be listed in this array and also contribute a credit to `attribution`. That is not a contradiction and not a bug in the pack: an acknowledgement can be asked for without a copyright behind it. **Render both.**

**`boundary_provenance` names who determines each layer's boundaries and where this pack got its copy. New in `0.40.0`.** Always present, always an array.

```json
{ "country": "XX", "generation": "…", "boundary_provenance": [
    { "layer": "polygons_adm",
      "determined_by": "Municipal Demarcation Board",
      "obtained_from": "geoBoundaries gbOpen ZAF simplified, by way of OCHA ROSEA",
      "from_determining_body": false,
      "kinds": ["district", "municipality", "province"] },
    { "layer": "polygons_ward_mdb",
      "determined_by": "Municipal Demarcation Board",
      "obtained_from": "spatialhub-mdb-sa.opendata.arcgis.com, the Municipal Demarcation Board's own data portal",
      "from_determining_body": true,
      "kinds": ["ward"] } ] }
```

**Both entries above are live: that is what South Africa's `stats-sa-2022` serves**, measured
13 December 2026, along with a third entry for `places_census`. Singapore serves one entry. The
`kinds` arrays were measured off the loaded pack in development on 14 December 2026 and are shown
as the `facts` verb records them; **until that verb has run against a pack, every layer of it
answers `kinds: null`.** (The two objects in this example were printed with mismatched brackets in
every version of this file before `0.43.0`. The values were right and the JSON would not parse.)

**`kinds` says WHICH CELLS each chain describes, so you can read provenance per cell instead of per
pack. New in `0.43.0`.** The key is always present. Each value is either an array of `kind` values —
the same vocabulary `GET /v1/places/layers` and every cell's own `kind` field use — or `null`.

**This is the key that makes the rest of the entry usable.** Before it, a response carrying three
chains gave you no way to tell which chain described the cell in front of you, and for South Africa
that is not a theoretical gap: within the one generation above, **the wards come from the Board that
gazettes them and the provinces come from a republisher's copy**, `true` and `false` on the same
response. A host that read the first entry and stopped would conclude none of these boundaries are
the authority's own; one that read the last would conclude all of them are. Join a cell's `kind` to
these arrays and you get the one chain that applies to it.

**`null` means not recorded. It never means "no tiers".** The arrays are measured off a fully loaded
pack rather than declared, so a pack loaded before `0.43.0` answers `null` here while every other
key on the entry is populated — exactly as `[]` on the array itself means "not recorded yet" rather
than "nothing to record". **An empty array is never served:** no boundary layer draws no tiers, so a
measurement that came back empty is a measurement that failed, and a failed measurement reads as
absence like any other. If you need the answer for a pack serving `null`, ask us rather than
inferring one from the layer name.

**Do not resolve a tier list per country, or copy one between generations.** South Africa's two
loaded generations attribute the **same tier to different layers**: `ward` belongs to
`polygons_ward_mdb` in `stats-sa-2022` and to `polygons_adm` in `mdb-zaf-2020`, because the ward
ingest replaces the republished wards in one generation and does not run for the other. Those two
layers' chains are each other's inverse on `from_determining_body`, so getting this the wrong way
round does not degrade the answer — it reverses it. **Read `kinds` from the same response as the
generation you asked about**, which is also why `?generation=` had to start working first
(`0.42.0`).

**No tier is claimed by two layers of one generation.** If you ever see one, that is a defect on our
side and worth telling us about: it means a host joining on `kind` is handed two chains for one
cell, which for the case above means being told both things at once.

**An empty array means "not recorded yet", and it never means "straight from the custodian".** These
values are written when a pack is loaded, so a pack loaded before `0.40.0` carries none of them
until it is brought up to date — South Africa's and Singapore's were, on 13 December 2026, and a
pack we add later may serve `[]` for a while. A layer is also left out individually if it records
only part of a chain, because a half-recorded chain is worse than none: you would read a missing
`obtained_from` as directness. **So treat an absence as a question we have not answered on the
wire, and read [PROVENANCE.md](PROVENANCE.md), published beside this document, rather than
inferring a chain from it.** It carries one row per credit the API can attach to a response:
the holder, the credit string, the licence and the source, with any wording a holder requires
in full.

**It is generated from the objects the deployment serves credits from, not written alongside
them.** If a credit's holder, text, licence or source moves, that file moves with it or the
build fails. So the two cannot drift, which matters here more than it reads: `source` and `text`
are the fields you match on, and both are pinned.

**All thirteen credits record a licence.** Two did not until `0.48.4`, both United States Census
Bureau, and that was our record being behind rather than a gap at the source: the Bureau's
Geography Division answered on 14 December 2026 that copyright protection is not available for a
work of the United States Government under Title 17 U.S.C. Section 105, and asked to be cited as
the source. Those cells said "Not recorded. Ask us before relying on it" for a week after that --
telling you to come and ask about a question already settled, with the answer quoted in the same
row's required wording. If you read that and parked a question, you can unpark it.

**THIS PARAGRAPH THEN DID THE SAME THING AGAIN, AND `0.49.0` IS THE CORRECTION.** It said one
thing about those two credits was genuinely open -- what the repackaging display duty requires of a
JSON API, which has no cover and no first page -- and that it was asked on 17 December 2026 and
unanswered. **The Bureau answered it on 18 December 2026**, the day after it was asked: the
statement we proposed is complete, the per-response credit satisfies their citation criteria, and
both kinds of derived number are permitted. So this reference told you a question was open, in the
paragraph immediately below the one explaining that these same two cells had told you to come and
ask about a question already settled. **Nothing is outstanding with the Census Bureau.**

**What remains is yours rather than ours, and it is a duty rather than a question.** Section 1.1
asks a repackager to display a conspicuously placed statement. The Bureau approved the wording we
proposed. It is deliberately not in `statement`, because that field carries the rights holder's own
words and this text includes a sentence of ours that the Bureau asked us to keep -- approved by
them is not written by them, and that distinction is why the question was asked in the first place.

**From `0.57.0` the wording is on the credit, in `repackaging_statement`, and you no longer have
to ask.** Read it from the credit for `polygons_tiger` in `/v1/places/generation` and display it
verbatim. The whole notice is also written out as that field's `example` in `places.v1.yaml`, so
you can read it before you integrate; a build step asserts that the example, the served string and
the letter the Bureau answered are the same text. Three rules come with it, and the first is the
one that catches people:

- **Match on the credit, not on `source`.** The Census Bureau is credited twice in a US response
  -- boundaries and counts -- and only the boundaries credit carries this notice. A screen keyed
  on the holder's name prints it under the Decennial counts too, which misstates what it covers.
- **Display it verbatim**, and do not reconstruct it from the duty described in `license`. The
  approval attaches to these words, not to their gist.
- **Do not attribute it to the Census Bureau.** The sentence *"Fascia Places is not a Census Bureau
  product, and the Census Bureau has not reviewed or approved it"* is ours. We offered to drop it
  and the Bureau asked us to keep it, for their own reason -- they do not want people coming to
  them to ask about our product. It is in the approved notice because they asked for it, which is
  not the same as their having written it.

*Why this paragraph used to end "the credits say so and tell you to ask us for it", and why that
was not good enough. Between `0.49.0` and `0.56.0` the approved wording appeared nowhere a host
could fetch: measured on 27 December 2026 against the published tree, zero occurrences in
`places.v1.yaml`, zero in this file, zero in the published source record, zero in the examples, and
served on no response. Its only copy outside our own correspondence file was in one note to one
host -- and that was the note that went missing for eight days at the host's end. They built their
licence screen, searched their tree for the wording, could not find it, wrote their own notice from
the duty instead, and shipped it. Their reasoning was sound and their text was not the approved
text. Nobody asked us in those eight days because nothing they could fetch recorded that anything
was outstanding. "Ask us" is not a way of publishing something; it is a way of finding out
afterwards who did not ask.*

*What this paragraph said between `0.40.0` and `0.48.1`, and why it is worth a note. It told you
to read our internal provenance record and linked it in a repository hosts cannot open: a 404 to
every reader it was written for, in seventeen published tags. The publish guard allowed it,
because that guard refuses relative links to files the public repository does not hold and
advises "link them absolutely" -- and an absolute link into a private repository satisfies the
rule while still answering a reader with a 404. A guard whose remedy introduces the defect it
was written to prevent is worth recording where it happened. `0.48.1` withdrew the promise;
`0.48.2` keeps it. What is published is the chain, generated: the internal record also holds our
working notes on each layer, including correspondence with publishers that is still open, and
that is ours rather than yours.*

**One South African layer answers `true` and it is the one in force.** `polygons_ward_mdb` holds the
wards for the 2026-27 local government elections, read from the Demarcation Board's own portal;
`polygons_adm` is a republished copy that reached us through two intermediaries and holds 4,392
wards against the Board's published 4,468. Both describe boundaries the same body determines, and
only one of them came from that body — which is the distinction this field exists to carry, and the
reason to read it per layer rather than per pack.

**Why `attribution` could not tell you this either.** That array is the **display duty** — who you must credit. It is not ordered by authority and does not claim to be. South Africa's `polygons_adm` credits two bodies because CC BY requires crediting the licensor, and nothing in it says that the first determines those boundaries under its own Act and gazettes them, while the second republishes a copy and disclaims that the copy is valid.

**A statistical or indicative cell is not a legal boundary, and this API will not tell you which is which.** Custodians differ, and most do not answer: the U.S. Census Bureau states its cells are *"for statistical data collection and tabulation purposes only"* and *"does not constitute a determination of jurisdictional authority"*; South Africa's Municipal Demarcation Board states the opposite about its own, as *"an independent authority responsible for the determination of municipal boundaries"*; Singapore's URA calls its subzones *"indicative"*. **Those are their positions to state and not ours to infer**, so `boundary_provenance` gives you the body to go and ask instead. If a decision of yours turns on jurisdiction — eligibility, territory, which rules apply — read `determined_by` and go to that body's own published record.

**`from_determining_body: false` does not mean the data is wrong.** It means the copy served here is not the determining body's own record, so **where the two differ, theirs governs.** Concretely: the South African administrative copy holds **4,392 wards where the Board published 4,468**.

**A partial chain is not served at all.** A layer naming the determining body and not the route is left out entirely — a missing `obtained_from` reads as "straight from the custodian", which is the one wrong answer this field exists to prevent. The flag is strictly boolean; a quoted `"false"` is ignored rather than read as true.

**What to do with it: nothing yet, and one thing not to do.** Do not read a layer appearing here as a licence, and do not read its absence as one. If you show a licence screen, the shape to build towards is this array **beside** `attribution` — the first is what you owe, the second is what is deliberately not owed, and before `0.40.0` the second could not be told from an omission.

`null` means **no layer in this pack declares a scale**. It is not a statement that the boundaries are accurate. **Of the five declared packs, exactly one declares a scale: India's ABDB layer, at 1:1000000. The other four declare none and answer `null`.** The United States answers `null` for a stated reason rather than an omission: the Census Bureau's own documentation says the TIGER/Line shapefiles are for statistical data collection and tabulation, makes no warranty as to positional accuracy, and states no scale. **So whether you ever see a non-null answer depends on whether this deployment holds the India pack, which `/v1/places/generations` tells you and this document deliberately does not.** Do not write a client that handles only the `null` branch on the strength of a roster read here. Treat `null` as *unknown*, never as *fine*. **Corrected in `0.39.1`**, which said Zimbabwe answered `null`.

**This is the capability probe, so read `loaded` with the generation.** A country that is configured but not yet ingested answers with its own generation — correctly — and holds nothing. A probe that treated a generation coming back as "ready" would un-hide every Places surface while every read returned empty: a flag that reports ready while nothing works, which is worse than no flag. `loaded: false` is the state to wait on.

**`loaded: true` IS NOT THE SAME AS READY, and a gate built on this field alone has the failure it was built to prevent.** A country with generations ingested and no default configured serves `loaded: true` and refuses every read that does not name a generation — the flag reports ready while nothing works, which is the sentence above, arriving through the field the sentence recommends. Measured on a dev stack on 26 and 27 December 2026 on Zimbabwe. **Read `default` alongside it**: null means a generation must be named. `GET /v1/places/generations` carries both per country, and `0.56.0` is the first version in which either is declared `required`. `GET /v1/places/generations` carries the same field per country, for a host that wants the whole picture.

### `GET /v1/places/layers`

Takes `country` (default: the deployment's default country), because the response carries a generation.

**The example below is abridged** — seven entries of the thirteen a real response carries, and
`held` is left off each of them to keep the vintage fields readable. **Do not count it.** A
response lists every level in the vocabulary for every country, so the count is a property of the
contract version rather than of the pack: ten until `0.40.0`, thirteen from it.

```json
{
  "country": "ZA",
  "generation": "mdb-zaf-2020",
  "layers": [
    { "adm": "ADM1", "kind": "province",      "vintage": "2020" },
    { "adm": "ADM2", "kind": "district",      "vintage": "2020" },
    { "adm": "ADM3", "kind": "municipality",  "vintage": "2020" },
    { "adm": "ADM4", "kind": "ward",          "vintage": "2020",
      "superseded_by": "MDB ward delimitation 2024/2026",
      "superseded_from": "2026-11-04", "current": true },
    { "adm": "MP",   "kind": "mainplace",     "vintage": "2011",
      "superseded_by": "Stats SA Census 2022 place names", "current": true },
    { "adm": "SP",   "kind": "subplace",      "vintage": "2011",
      "superseded_by": "Stats SA Census 2022 place names", "current": true },
    { "adm": "GN",   "kind": "geoname" }
  ]
}
```

**Every layer says which vintage it is of.** `vintage` is the year the boundaries represent;
`effective_from` is the date it starts describing what is in force; `superseded_by` names a
newer vintage that exists; `superseded_from` is the date ours stops; and **`current` is the one
to branch on**. All are omitted on a layer whose pack records no vintage.

Three states, and `current` is true only in the middle one:

| | `current` |
| --- | --- |
| Before `effective_from` — published, not yet in force | `false` |
| In force | `true` |
| From `superseded_from` | `false` |

**A boundary that has been published is not yet a boundary that exists.** South Africa's ward
layer is the MDB's 2026 delimitation — 4,485 wards, downloadable since September 2026 and
applying from **4 November**, election day. Until that morning `current` is false, and on it the
flag flips with no deployment. The cells are real throughout: `/point` resolves them and
`/areas/search` finds them. A layer that is not in force is **labelled, never withheld**.

A generation name cannot carry this, because one generation holds layers on different cadences
from different custodians: in `mdb-zaf-2020`, the wards are a 2020 demarcation and the
sub-places a 2011 census. And the two kinds of staleness are not the same — a newer census
existing does not make the older snapshot wrong, while a ward whose delimitation has been
replaced simply no longer exists. `current` is false only for the second.

**South Africa's wards go stale on 4 November 2026**, election day, when 4,468 wards become
4,488. `current` flips on the day, computed per request, with no deployment. If you filter or
label by ward, read it; the sub-place harvest cell is unaffected.

### If you store an `area_id`: two kinds of change, two different signals

A host read the fields above, built the obvious rule from them — alert on a non-null
`superseded_from`, treat `current: false` as act now — and then asked where the warning appears
for the one layer it actually persists. The fields were not the problem. What was missing was
which of them fires for which kind of change. **You need both, and neither is enough alone.**

**1. A whole pack is replaced, and the `generation` name moves.** Cells are re-minted wholesale.
Measured on one coordinate across South Africa's two loaded generations:

| | `mdb-zaf-2020` | `stats-sa-2022` |
| --- | --- | --- |
| `SP` | `b82f101e…` Fort Glamorgan | `ca146e27…` Fort Glamorgan SP2 |
| `MP` | `5fcd99c6…` East London | `4d434b04…` East London |
| `ADM3` | `25a371ea…` Buffalo City | `25a371ea…` Buffalo City |

A different `area_id` and a different name at both census levels; the municipality did not move.
**Read the live generation before writing a stored row and refuse if it has moved.** That is the
whole guard for this case and it is sufficient for it.

**2. One layer is revised inside a generation, and then `generation` is silent.** This is the
case that guard cannot see, and it is not hypothetical: on 4 November 2026 every South African
ward `area_id` changed while `generation` stayed `stats-sa-2022`. **`superseded_from` on that
layer's entry is the only signal**, it carries a date, and it arrives before the change — the
retiring ward layer carried `superseded_from: "2026-11-04"` for thirteen days beforehand.

**`superseded_by` without `superseded_from` is not a warning.** It means a newer vintage exists
upstream and nothing more: a newer OpenStreetMap extract always exists, a newer GeoNames dump
exists daily, and `current` stays true because only a dated change moves it. Alerting on
`superseded_by` alone would alarm permanently on layers working exactly as intended — four of
South Africa's are in that state right now.

**And `superseded_from` is reachable only on the generation being replaced.** Ask for the
generation your stored rows belong to, by name, not just the default: the layer that announces
its own retirement is the layer that then goes, so the default carries no trace of it afterwards.
A `superseded_by` seen on a non-default generation is the record of a replacement that has
**already completed**, not a warning of one coming.

**What this API undertakes:** a layer replaced in place, inside a generation, carries
`superseded_from` ahead of the change. Nothing else would tell you, which is why it is written
as a promise rather than left as a description of what happened once.


---

## `GET /v1/places/point`

Resolve a click / GPS fix. **The primary verb for a host.**

| Query | Required | Notes |
|---|---|---|
| `lng` | yes | WGS84 |
| `lat` | yes | WGS84 |
| `country` | **yes, unless `generation` is given** | Two-letter code. From `0.46.0` this path is `400` unless the request names the pack, by `country` or by `generation`. **No default** — a coordinate lies in one country and this path will not choose one |
| `generation` | no | Names a pack, and so implies its country. Satisfies the requirement above on its own |
| `kind` | no | One layer. Omit for full stack |

**Full stack (no `kind`):** smallest containing polygon (usually SP) plus every layer that contains the point, plus nearest GeoNames place.

```json
{
  "lat": -26.2041,
  "lng": 28.0473,
  "area_id": "…",
  "name": "Edenburg",
  "kind": "subplace",
  "country": "ZA",
  "generation": "mdb-zaf-2020",
  "place": { "geoname_id": 958724, "name": "Sandton", "meters": 180, "lat": -26.107, "lng": 28.057 },
  "nearby": [],
  "layers": {
    "ADM1": { "area_id": "…", "name": "Gauteng", "kind": "province" },
    "SP": { "area_id": "…", "name": "Edenburg", "kind": "subplace" }
  },
  "stack": [{ "adm": "ADM1", "name": "Gauteng", "kind": "province", "area_id": "…" }]
}
```

- `stack` is large → small: ADM1 … SP.
- `place` / `nearby` are GeoNames **P** within 8 km.
- **`include=building`** adds `building`: a **ranked candidate list**, nearest first, of the structures within 60 m — never a single answer. A 10 m fix picks the right structure 90.7% of the time in a Moscow panel district and 25.6% in Khayelitsha, so the response carries `confirm_required: true` and the member picks. How many candidates comes from the cell's `crowding_10m`. Omit the parameter and no building data is returned: a structure is close to a home.
- `street` is the nearest named street within 120 m, or `null`: `{ street_id, name, highway, sp_area_id, meters }`. A real street in range beats a nearer named `service` way (OSM puts shop and complex names on those). Villages and many townships have no street names in OSM at all, so hosts must treat it as optional. When it is present the response carries `attribution`.
- **Miss:** the response **says so** rather than leaving you to notice that `area_id`, `layers` and `stack` are absent. It carries `{ "lat", "lng", "generation", "place", "nearby", "street", "attribution", "no_cell" }` — no `name` / `area_id` — and `if (no_cell)` is the whole test. **Two reasons, and they are different events:**
  - `{ "no_cell": { "reason": "outside_all_layers" } }` — no polygon of any kind in this generation contains the coordinate. This is "outside coverage".
  - `{ "no_cell": { "reason": "kind_not_present_here", "kind": "ward" } }` — the pack **does** contain this coordinate, just not at the layer you asked for. Render "no ward here", not "outside coverage". **`kind=LOC` is the easiest way to see this shape**: a locality holds no polygon, so no coordinate is ever inside one, and any point the pack holds answers this way rather than with a 400 or an empty body.
- **`place` can still be set on a miss**, and that is the trap `no_cell` exists for: GeoNames is searched to 8 km, so a coordinate in Singapore's Changi Bay reclamation answers with a place **6,086 m away** and no cell. Read `place.meters` before showing it.
- **`?kind=SP`:** that one area only. No `stack`.
- `/point` never assigns membership. The host may *propose* a community; the member confirms. Persist the cell (`area_id` + `generation`), not the coordinate.

`400` if `lng`/`lat` missing or out of range, or `kind` unknown.

### `GET /v1/places/building/{building_id}`

One structure: what a host stores after a member confirms it, and what it compares when asking whether two people are in the same building.

```json
{ "building_id": "…", "generation": "mdb-zaf-2020", "country": "ZA",
  "source": "google_open_buildings", "source_ref": "5G5C+14",
  "area_m2": 300, "lng": 28.0477, "lat": -26.2044,
  "area": { "area_id": "…", "name": "Johannesburg SP", "kind": "subplace", "adm": "SP" },
  "attribution": [ { "source": "Google Open Buildings", "…": "…" } ] }
```

`source_ref` is the source's own key, kept because **no ML source publishes a stable id**: Google and Microsoft re-detect from imagery each release. `building_id` is minted here and is stable **within a generation** — persist it with the generation, as with `area_id`. Unknown id → `{}`. Non-UUID → `400`.

---

## `GET /v1/places/search`

GeoNames name search (labels, not harvest cells). Host then calls `/point` on the chosen hit.

| Query | Required |
|---|---|
| `q` | yes, min 2 chars |
| `country` | no — falls to the deployment's default country, read from `default_country` on `/v1/places/generations`. The contract declares no default |

---

## `GET /v1/places/areas/search`

Name search over the polygon layers — ADM1–4, MP and SP — and over unofficial cells at LOC, which have no polygon. Use it when the member or mapping team knows the area's name ("Parktown", "City of Tshwane", "Ga-Rankuwa Unit 16"); use `/search` for GeoNames labels.

For a city whose official cells carry no name a member would use, this is the **only** route to a cell: LOC holds no geometry, so `/point` cannot reach it. Greater Mumbai's official cells are `F/South - Ward No. 203` and the like.

**WHICH OF THE TWO ANSWERS A PERSON'S OWN TOWN DEPENDS ON THE PACK, AND IN THE UNITED STATES IT IS NOT THIS ONE.** This path searches polygons, so it can only answer with a name some polygon carries. The US pack fills `state`, `county` and `tract`, and a tract is numbered — so `areas/search?q=Denver&country=US` returns Denver County, and `areas/search?q=Brooklyn&country=US` returns `200` with `[]`. Not a refusal, not an error, and `coverage` reporting `cells: true` is no warning: there are cells, and none of them is called Brooklyn. `/search` answers that name, from GeoNames. Compare South Africa, where sub-places carry the names members use and this path is the right one. **Decide per pack, from `/v1/places/layers`, not once for your product** — and see the `areas_search_us` and `search_us` examples, published side by side from `0.48.5` for exactly this reason.

| Query | Required | Notes |
|---|---|---|
| `q` | yes, min 2 chars | Case-insensitive; matched literally (`%` and `_` are not wildcards) |
| `kind` | no | One layer or a comma-separated list, codes or names (`SP`, `ADM3,MP`, `subplace`, `LOC`). Default: all seven. A layer this pack does not hold answers `200` with `[]`, not `400`, so you may widen onto `LOC` before any locality exists. `GN` is `400` — use `/search` |
| `within` | no | An `area_id` of any layer. Resolved by **geometry** where the target has a polygon (point-on-surface inside it), and by **ancestry** where it does not — for a pack built from one hierarchy, ancestry is containment rather than an approximation. Unknown id still gives `[]`; a target with neither geometry nor anything claiming it as a parent is refused, see below |
| `limit` | no | Default 20, max 50 |
| `country` | no | Omitted, falls to the deployment's default country, read from `default_country` on `/v1/places/generations`. The contract declares no default |

Order: exact name, then prefix, then contains; within each, larger layers first (ADM1 … SP … LOC), then shorter names.

Response (values illustrative):

```json
[
  {
    "area_id": "…",
    "name": "Parktown",
    "kind": "subplace",
    "adm": "SP",
    "country": "ZA",
    "generation": "mdb-zaf-2020",
    "parents": [
      { "adm": "ADM1", "area_id": "…", "name": "Gauteng", "kind": "province" },
      { "adm": "ADM2", "area_id": "…", "name": "City of Johannesburg", "kind": "district" },
      { "adm": "ADM3", "area_id": "…", "name": "City of Johannesburg", "kind": "municipality" },
      { "adm": "MP", "area_id": "…", "name": "Johannesburg", "kind": "mainplace" }
    ],
    "bbox": [28.03, -26.18, 28.05, -26.17]
  }
]
```

- `parents` is the pack's parent chain, large → small: SP → MP → ADM3 → ADM2 → ADM1; a ward's chain is ADM3 → ADM2 → ADM1. Show it next to the name — names repeat across the country.
- `bbox` is `[west, south, east, north]` for fitBounds; `/area/{id}/geojson` gives the outline.
- Persist `area_id` **with** `generation`, as everywhere.

---

## `GET /v1/places/streets`


**`total` is how many streets matched; `count` is how many this page holds.** `returned` is an unambiguous twin of `count`, and `truncated` states the relation.

`count` has meant the page since this endpoint shipped and **keeps that meaning** — a wire field that changes meaning under a host is worse than one that was badly named. Prefer `total` and `returned`. Measured on `stats-sa-2022`: 203 streets in Delft SP match `q=st`, and this endpoint answered `count: 50` — the limit — with nothing to distinguish "exactly 50" from "50 of 203". The contract's own `FeatureCollection` has carried `count` *and* `total` from the start, so the convention existed here and this endpoint never followed it.

Street name search. Streets are **labels**, like GeoNames: never harvest cells, never a membership key.

| Query | Required | Notes |
|---|---|---|
| `q` | yes, min 2 chars | Normalised the same way the ingest normalised street names, so "Main Rd" finds "Main Road" |
| `within` | no | An `area_id` of any layer: only streets in that cell, or in cells inside it. Same two mechanisms and the same refusal as `/areas/search`, since a street hangs off a cell |
| `limit` | no | Default 20, max 50 |
| `country` | no | Omitted, falls to the deployment's default country, read from `default_country` on `/v1/places/generations`. The contract declares no default |

Order: exact normalised name, then prefix, then contains; real streets before named `service`/`track` ways; longer first.

```json
{
  "generation": "mdb-zaf-2020",
  "attribution": [
    { "source": "OpenStreetMap contributors", "text": "© OpenStreetMap contributors",
      "url": "https://www.openstreetmap.org/copyright",
      "license": "Open Database License (ODbL) 1.0" }
  ],
  "count": 1,
  "streets": [
    {
      "street_id": "…",
      "name": "Atterbury Road",
      "highway": "primary",
      "length_m": 6039,
      "subplace": { "area_id": "…", "name": "Faerie Glen", "kind": "subplace", "adm": "SP" },
      "parents": [ { "adm": "ADM1", "name": "Gauteng", "…": "…" } ],
      "bbox": [28.27, -25.79, 28.31, -25.78]
    }
  ]
}
```

One row per street **per sub-place**: a road crossing three sub-places is three rows. "Main Road" exists hundreds of times, so show `subplace` and `parents` beside the name.

### `GET /v1/places/street/{street_id}/geojson`

One street's line (`MultiLineString`) for drawing or fitBounds, with `attribution`. Unknown id → empty FeatureCollection. Non-UUID → `400`.

### Attribution is not optional

Street data is OpenStreetMap under ODbL. Every response carrying streets carries `attribution`, and the host **must** show "© OpenStreetMap contributors" wherever a street name is displayed, linked to openstreetmap.org/copyright. The method producing this layer is published at [fascia-places-streets](https://github.com/daniel-kruger-rsa/fascia-places-streets).

**Boundaries carry their own duty, and it differs by country.** A pack whose source requires acknowledgement says so, and its credit arrives in the same `attribution` array:

| Field | What to do with it |
| --- | --- |
| `text` | The short line, and **the only field with a length a caption can rely on**. Show it wherever the data is shown — under a map, beside a cell name. Every credit names its own rights holder inside it, so a one-line acknowledgement needs nothing appended |
| `statement` | The full acknowledgement, in the rights holder's own words, present only where one was supplied. Show it on a licence or about screen |
| `url` | Link, for that screen |
| `license` | Terms, for that screen. **Prose-capable and not length-bounded — do not inline it into a caption** |

**Read the duty once, at boot, from `GET /v1/places/generation?country=XX`.** Its `attribution` array is the whole display duty for that country and generation. Three reasons that is the right place rather than collecting credits from responses: the duty is static per pack, the endpoint needs no host key, and three read endpoints — `/search`, `/areas/search`, and `/harvest` without `summary=1` — answer with a bare JSON array and so cannot carry a credit at all. Those shapes are not changing inside v1.

**South Africa, from 0.21.0 — and the edition in that sentence was wrong here for seven weeks.** Boundaries derive from Statistics South Africa's **Census 2022** place-name framework. Stats SA supplied the wording they accept on 20 October 2026; the pack carries it as `statement` and it is the text to show. **This document said "Census 2011" until 13 December 2026**, which was true when it was written and stopped being true on 22 October 2026, when the generation production serves moved to the 2022 release Stats SA supplied direct on 29 September. The served `statement` and `text` moved with the pack and have said 2022 since that day; only this paragraph and the source column in the table above did not, and the two source columns said 2011 as well. **The authority is the response, never this file:** read `attribution` from `GET /v1/places/generation?country=XX` and show what it says. Two fields there name the edition, `text` and `statement`, and both are generated from the pack, so neither can go stale the way this paragraph did. `boundary_provenance`, added in 0.40.0, names no edition at all by design — it says who determined the boundaries and where this copy came from, and the edition is `attribution`'s to state. It covers two things at once — that Stats SA is the source and rights holder, and that the boundaries are not sold or charged for as a standalone product, any fee attaching to work built on top of them.

**South Africa's duty is six holders, not three, from 0.32.0 — and all three additions were owed from the first day the pack existed.** The administrative layers (`polygons_adm`: province, district, municipality, ward) come from the **Municipal Demarcation Board**, by way of **geoBoundaries'** release of the OCHA ROSEA copy under CC BY 3.0 IGO, and the populated-place points (`points_geonames`) come from **GeoNames** under CC BY 4.0. All three licences make acknowledgement a condition; none of the three reached a response until 31 October 2026, because each layer recorded its licence and no credit object, and this API serves a credit only where the layer records one. `GET /v1/places/geojson?kind=ward` was returning MDB ward polygons under a credit to Stats SA and OpenStreetMap, neither of whom supplied a cell in it. If you built a licence screen from the duty before `0.32.0`, it is short by three cards; re-read it. **The number six is not a promise — read the array, never a count.** A host corrected their own in-app manual on 31 October 2026 from "all three are credited" and then, on a second pass, removed the number altogether rather than changing it to six: *"the same defect one number along"*. The count here is the record of a version, not a fact about every version after it.

**One layer can owe two rights holders.** `polygons_adm` carries two entries whose `layers` both read `["polygons_adm"]` — the MDB demarcated those boundaries, geoBoundaries publishes the copy we ingest, and CC BY requires crediting the licensor. So `layers` is not a deduplication key any more than `source` is: dedupe on the whole credit apart from `layers`.

**`license` CAN HOLD PROSE, AND NOTHING SAID SO UNTIL `0.48.8`.** A value may be a short identifier or several sentences of the rights holder's own terms. There is no maximum and none will be added inside v1. **It will not be trimmed** -- the text is the rights holder's, and a shortened licence is a different licence. **This paragraph used to quote the measured length of every credit in every pack, and `0.49.1` removed those figures**: within a day the United States values had grown, a fourth credit had arrived, and the sentence still said three packs when five countries were served. A host carrying our numbers in a comment of their own found it before we did. To know what a pack serves, read `/v1/places/generation` for that country -- the answer is the pack's own and cannot disagree with itself. The contract carried a type and an example for this property and nothing else, and the example is a 32-character licence *name*; a host built a caption as `text` then `license` and was carrying a multi-sentence statement in one dim row over a map, at the largest accessibility text sizes over the ground the member opened the screen to look at. They repaired their own side, moved long values to their licence screen, checked that nothing was credited less, and then asked us to say plainly whether prose was intended. It is. **If you want one short row over a map, draw `text` alone.**

**AND A RIGHTS HOLDER CAN APPEAR TWICE, which `0.48.7` corrected the contract for saying otherwise.** The U.S. Census Bureau appears **twice** in the United States duty: once with `["counts_census_dhc_2020", "counts_census_dhc_2020_ct_blocks"]` and once with `["polygons_tiger"]`, each carrying a different `text`, `url` and `statement`, because the Bureau approved different wording for the decennial counts and for the TIGER/Line boundaries. **Those two cannot be merged** -- merging means choosing one approved `text` and showing it against a product the rights holder approved other words for. South Africa has six entries and six sources and Singapore three and three, so no pack before this one could tell a card-per-`source` screen from a correct one. **A card per `source` drops an acknowledgement**, and here it drops one of two disclaimers that differ in substance.

**AND ONE ENTRY CAN LIST SEVERAL LAYERS, which has been true since the first pack.** A second product of the same rights holder under the *same* approved wording deduplicates into one entry carrying several `layers`, not into a second entry: South Africa's OpenStreetMap entry lists `["lines_streets", "places_osm"]` and its Municipal Demarcation Board entry `["polygons_adm", "polygons_ward_mdb"]`, and Singapore's OpenStreetMap entry lists three. **`0.50.0` said no pack had exercised that and it was false when written** -- the first two are in the `examples.v1.json` we published at `0.45.0`. What was new on 24 December 2026 is narrower: the United States counts entry gained a second layer after its pack had been loaded, which no entry had done before. **Dedupe on the whole credit apart from `layers`, never on `source`.**

---

## `GET /v1/places/crosswalk`

What became of a cell when the geography changed. For re-linking stored `area_id`s after a cutover, and for nothing else.

**Two directions since `0.60.0`.** `area_id` asks what your old cell became; `to_area_id` asks what fed into a cell you hold now. For some layers only the reverse works — see [Asking the other way round](#asking-the-other-way-round) below.

```
GET /v1/places/crosswalk?country=ZA&from=mdb-zaf-2020&to=stats-sa-2022&area_id=<uuid>,<uuid>
```

```json
{ "country": "ZA", "from": "mdb-zaf-2020", "to": "stats-sa-2022",
  "results": [
    { "area_id": "…", "verdict": "same", "from_name": "Rietpoort SP",
      "to": [ { "area_id": "…", "name": "Rietpoort SP", "kind": "subplace", "adm": "SP", "basis": "overlap", "share": 0.997 } ] },
    { "area_id": "…", "verdict": "split",
      "to": [ { "area_id": "…", "name": "Ennerdale Ext 14", "share": 0.41, "…": "…" },
              { "area_id": "…", "name": "Ennerdale Ext 12", "share": 0.33, "…": "…" },
              { "area_id": "…", "name": "Ennerdale Ext 13", "share": 0.25, "…": "…" } ] },
    { "area_id": "…", "verdict": "unresolved", "to": [] },
    { "area_id": "…", "verdict": "unknown",    "to": [] } ] }
```

**It returns a list, not one id, and that is the point.** One id is always available and often wrong. Measured on Census 2011 against Census 2022 sub-places: 86.2% of old cells have exactly one successor, 13.8% split into two or more, and **every single old centre falls inside some new cell**. A single-id answer would be well formed and wrong for one cell in seven, and a host would store it without ever learning.

**`same` is a claim about ground, not about your link.** It says the cell did not change. Whether your link was *correct when it was made* is a question this endpoint cannot reach — and a crosswalk run is often the only moment anybody looks at an old link, which makes it the right moment to check the thing geometry cannot see.

That is what `from_name` is for. It is what the cell was called under `from`, carried in the crosswalk itself rather than looked up, so it survives the old generation being dropped. **Put it beside your own name for the thing you linked.**

A host re-linking two communities across the Census 2022 cutover found one that had been placed four weeks earlier on the cell whose *name* matched the community — 1.7 km from the ground the community occupies. The crosswalk said `same`, share `1.000`, and it was telling the truth: that cell's boundary had not moved an inch. Scripting every `same` would have carried the error onto the new pack at full confidence, and the rename that forced a person to look was the one event that exposed it.

So: `split` and `unresolved` need a person because the geometry demands it. `same` and `moved` are worth a *cheap* person — your name beside `from_name`, and a prompt only where they differ. "Cedar Lakes Estate" against "Needwood" is a mismatch read in a second.

**Branch on `verdict`.** Not on the shares — the thresholds are ours to tune and yours to ignore.

**And read `basis` before you read a number.** It says *how* a successor was found, and only the field that basis measured is present:

| `basis` | Carries | Means |
|---|---|---|
| `overlap` | `share` | The polygons intersect, and `share` is how much of the old cell this one holds |
| `feature` | neither | The same underlying source feature on both sides — its own evidence, so nothing was computed |
| `proximity` | `meters` | No overlap and no shared feature: the nearest candidate to the old cell's point. **A locality has no polygon, so this is the only basis available to it** |

`verdict` says what to do; `basis` says on what evidence. A cell measured to overlap its successor and a cell that was merely the nearest thing to the old one can both come back `moved`, and those deserve different confidence. `share` is **absent** rather than `0` on the other two bases, because a zero would read as a measured absence of overlap.

| `verdict` | Means | What to do |
| --- | --- | --- |
| `same` | One successor holding ≥ 98% of the old cell | Re-point the stored id. No human needed |
| `moved` | One successor, 50–98% | Re-point it; the boundary moved materially |
| `split` | Two or more successors | **Ask a person.** Which successor a member belongs to is not a geometry question |
| `unresolved` | No successor holds half the old cell | Do not guess. Keep the old id, keep reading the old generation for that row, or send someone to look. `to` still lists any partial overlaps — the verdict says do not re-point automatically, not that nothing is known |
| `unknown` | This generation does not hold that `area_id` | Your id is wrong — wrong country, wrong layer, or a typo. Deliberately not `unresolved` |

Up to **200** `area_id`s per call; re-link in batches. Results come back in the order asked.

**A generation pair with no crosswalk computed answers `404 crosswalk_not_loaded`,** naming the pair. That is not a claim that the cells are unchanged — it means the mapping does not exist yet. A crosswalk is built per layer pair and takes minutes of compute, so it exists for the pairs someone has needed. A misspelled generation lands here too, and the refusal names the pair so you can see it.

**Neither generation has to still be loaded.** A crosswalk outlives the generations it maps between, and that is the point: once we drop the old generation, a host still holding its ids needs this answer more than it did before. A successor's `name` and `kind` are omitted if the target generation is gone; `area_id` and `basis` are always there.

**Names change too, and the crosswalk does not carry them.** 35% of 2011 sub-places have a differently-spelled or differently-named 2022 successor. If you stored a name string rather than reading it from us, re-read it.

### Asking the other way round

**New in `0.60.0`.** Everything above answers one question: *my stored id is from `from` — what did it become?* Send `to_area_id` instead of `area_id` to ask the opposite: *my id is from `to` — what fed into it?* The answer carries **`from`** instead of `to`. Exactly one of the two parameters is required, and **sending both is a 400**.

```
GET /v1/places/crosswalk?country=ZA&from=mdb-zaf-2020&to=stats-sa-2022&to_area_id=<uuid>
```

```json
{ "country": "ZA", "from": "mdb-zaf-2020", "to": "stats-sa-2022",
  "results": [
    { "area_id": "0260a038-…",
      "from": [
        { "area_id": "…", "name": "New Thorndale AH", "kind": "subplace", "adm": "SP",
          "basis": "overlap", "share": 1, "verdict": "same" },
        { "area_id": "…", "name": "Doornkloof AH",    "share": 1,     "verdict": "same",  "…": "…" },
        { "area_id": "…", "name": "Rietpoort AH",     "share": 1,     "verdict": "same",  "…": "…" },
        { "area_id": "…", "name": "Seekoeihoek AH",   "share": 0.986, "verdict": "same",  "…": "…" },
        { "area_id": "…", "name": "Zwartkop AH",      "share": 0.826, "verdict": "split", "…": "…" },
        { "area_id": "…", "name": "Mogale City NU",   "share": 0.775, "verdict": "split", "…": "…" },
        { "area_id": "…", "name": "Hillside AH",      "share": 0.526, "verdict": "split", "…": "…" } ] } ] }
```

That is the published `crosswalk_reverse` example, abridged from ten predecessors to seven. It is a **merge**: ten 2020 sub-places became one 2022 cell.

**For some layers this is the only direction that works, and that is why it exists.** A forward lookup assumes your stored ids exist on the `from` side. That holds where a layer seeds `area_id` from a source key both generations share, and fails where each generation's source mints its own. Measured 1 January 2027: **0 of 4,485 South African ward ids in the default generation appear as a `from_area_id`** in either South African ward crosswalk, because no South African ward generation shares a single `area_id` with any other — three generations, three sources, three mintings. Before this parameter, an id you read from us could not query those crosswalks at all.

**`verdict` is inside each predecessor, not beside `area_id`.** A verdict says what became of an *old* cell, and the example above shows why that cannot be collapsed: from each of those six cells' point of view **nothing changed** — which is exactly what `same` says — while the cell you asked about gained ten predecessors. Both statements are true, and they are facts about different cells. A result-level verdict would have had to hold one of them, and whichever it held would read as an answer and mean nothing. The only result-level verdict in a reverse answer is `unknown`, for an id this crosswalk does not hold.

**Do not sum `share` across `from` and expect 1.** Each `share` is the fraction of **its own** old cell that the new cell covers — not the fraction of the new cell that the old one supplied. **Six of the ten above carry `share: 1`**, because each of those old cells was absorbed whole, and the ten sum to **9.113**. That answer is correct. The crosswalk measures each old cell's fate; it does not measure how a new cell was composed, and nothing here claims to. If you need that, you need the areas, not this endpoint.

**`from_name` and `from` are different things and never appear together.** `from_name` is the old name of the cell you asked about, in a forward answer. `from` is the predecessor array, in a reverse answer. The older key keeps its name because renaming it would break every client that reads it.

---

## `GET /v1/places/geonames`

Viewport GeoNames dots. Bbox required. `limit` default 250, max 500. Optional `country`; omitted, it falls to the deployment's default country, read from `default_country` on `/v1/places/generations`. The contract declares no default for it.

Returns a point FeatureCollection with `generation`, `kind: "geoname"`, `adm: "GN"`, `count`.

---

## `GET /v1/places/harvest`

### Covered-set contract (decided)

| Role | Owner |
|---|---|
| Which cells are **covered** (linked to one of the host's groups) | **Host** |
| Which polygons exist in a bbox | **Fascia** |

Fascia does not know about communities. The harvest *field* is a host-owned list of SP `area_id`s + `generation`.

`GET /harvest?covered=` is an optional **small-set convenience** (mapping-team picker, a few dozen ids). It is **not** the production map path.

**Map paint:** call `GET /geojson` for “SP (or ADM*) cells in bbox”. The host's backend subtracts its own covered set and paints two colours. Do **not** send the national covered set to Fascia on every pan.

Do not put thousands of UUIDs on a GET query string. If a server-side remainder of a large set is ever needed, that would be a future `POST /harvest` with a JSON body — not this GET.

| Query | Required | Notes |
|---|---|---|
| `west` `south` `east` `north` | yes | bbox |
| `kind` | no | default: **this pack's harvest cell** (`cell_kind` on `/v1/places/generation`). Pass `cell` for the same thing explicitly. Was the literal `subplace` before `0.38.0` |
| `covered` | no | comma-separated UUID `area_id`s, **at most 200** — more is `400`; non-UUIDs are `400` |
| `summary` | no | `1` / `true` → counts only |
| `country` | no | Omitted, falls to the deployment's default country, read from `default_country` on `/v1/places/generations`. The contract declares no default |

**List:** `[{ "area_id", "name", "kind", "country", "generation" }]` (max 5000, ordered by name). Persist `area_id` **with** `generation`. **This form answers `held` in the `x-places-kind-held` header and nowhere else, from `0.47.0`** -- a JSON array cannot carry a foreign member, and wrapping it in an object would break every client reading it as a list.

**Summary:** `{ "generation", "kind", "held", "uncovered", "covered", "uncovered_totals": { "road_km", "named_road_km", "buildings" } }` — `uncovered_totals` sums `area_stats` over the uncovered cells in the viewport, so a host can report "18 km of road and 2,400 structures still uncovered" rather than a cell count. Values are `null` until the measuring ingest has run; `attribution` accompanies them.

---

## `GET /v1/places/geojson`

Viewport polygons for **one** layer. This is the map overlay.

Zoom → kind ladder (host-enforced): ADM1/ADM2 at country zoom; SP only when close. Never request SP polygons at country zoom.

| Query | Default |
|---|---|
| `kind` | **this pack's harvest cell** (`cell_kind` on `/v1/places/generation`). Pass `cell` for it explicitly. Was the literal `subplace` before `0.38.0`. **This cell enumerated the roster until `0.46.3`, and the enumeration had been eight versions stale; it is quoted below rather than here, because no parameter row in this document may name a country again.** |
| `west` `south` `east` `north` | **required** for `ward`, `mainplace`, `subplace` (`400` without). Optional for `province`, `district`, `municipality`, which may be fetched pack-wide. |
| `limit` | 2500 (max 8000) |
| `simplify` | 0.0006 degrees |
| `country` | the deployment's default country, read from `default_country` on `/v1/places/generations` — the contract declares none |

Feature `properties` carry `area_id`, `name`, `kind`, `adm`, `generation`.

`count` = features returned; `total` = matches in viewport. If `count < total`, zoom in. Quantise bbox to a tile grid on the host so two members on the same city share a cache key.

**`held` SAYS WHETHER THE LEVEL YOU ASKED FOR IS ONE THIS PACK HAS. New in `0.47.0`, and it answers a question this document used to leave to correlation.** A level the pack does not hold answers `200` with an empty collection, deliberately, because a question that does not fit a pack is not a bad request. So did a level it holds with nothing in the viewport. Both read `count: 0, total: 0` and **nothing on the wire told them apart** -- a host had to compare the response against `/v1/places/layers` read at boot. Now:

| what you asked | `held` | `count` | what it means |
|---|---|---|---|
| a level this pack holds, cells in view | `true` | more than 0 | cells |
| a level this pack holds, nothing in view | `true` | `0` | nothing here -- pan or zoom |
| a level this pack does not hold | `false` | `0` | **not a level this pack has** -- read `/v1/places/layers` |

**`true` means EVERY kind named, not some of them.** `kind` may name more than one when an `adm` code resolves to several, so `held` is the conjunction and `false` means at least one is absent. `/v1/places/layers` stays the per-kind authority and is what to read when `held` is `false` and you named more than one.

**It rides in `x-places-kind-held` as well as in the body**, on the same terms as `x-places-generation`: a response should be readable on its own rather than against something you cached at boot. Both are absent from a refusal -- a `403` for a pack that may not serve geometry is decided before `kind` is read at all.

**TWO STATES, NOT THREE, AND `0.47.0` SAID OTHERWISE FOR ONE VERSION.** That version declared the field `nullable` and described a `null` for "no kind was resolved". No `200` can carry it: an unresolvable `kind` answers `400` before this field is reached, so the null was unreachable, no example ever showed one, and `0.48.0` removes it. The header's enum was always the two real states. **Reported by a host on 21 December 2026**, who noticed the body promised three states and the header two and asked which the wire actually carries.

**THE TRAP IS ABSENCE, NOT NULL, AND IT IS WORTH ONE LINE OF YOUR CODE.** `held` is missing entirely from responses that resolve no caller-chosen kind -- `/area/{area_id}/geojson`, `/street/{street_id}/geojson` and `/geonames`, which have nothing to answer -- and from the bare-array form of `/v1/places/harvest`, which answers in the header instead. So `if (!held)` reads an absent field as *not held*, which is the same defaulting this contract refuses to do on a refusal, one layer in. **Test for the key, not for the value.** The same host wrote this one down against their own code rather than asking us to change anything, which is why it is here rather than only in their copy.

**Asked for by a host on 21 December 2026**, who had drawn an empty map over New York with a hard-coded `kind=subplace` against a pack whose cells are tracts, and who offered us the get-out that `kind=cell` made the question moot. It does not. `cell` stops you *asking* for a level the pack lacks; it says nothing to a client that asks for a **named** level, which is what they were doing and what anyone drawing an administrative overlay does with `ward` or `county`.

**THE ROSTER IS DATA, AND THIS TABLE RESTATED IT FOR EIGHT PUBLISHED VERSIONS.** The `kind`
default is whatever this pack calls its harvest cell, and the deployment serves that word from
`cell_kind` on `/v1/places/generation` — **one call per generation**, and no document needs to
know the answer. This cell listed it anyway, and so listed a roster taken when there were four
declared packs and three served countries. The United States pack was declared in `0.40.0` and
loaded in `0.44.0`; this cell never gained it, and from `0.44.0` to `0.46.2` it named four
countries while the deployment answered for a fifth it did not mention. It read, in full:
*"this pack's harvest cell — `subplace` for ZA/IN/SG, `ward` for ZW. Pass `cell` for it explicitly."*
**Reported by a host on
21 December 2026**, who had hard-coded the literal `subplace` on their viewport reads and drew an
empty map over New York; the row would not have saved them, because they never read it, but the
next reader would have been told that the United States is not a country this parameter has an
answer for.

**AND THE UNIT OUTLIVED THE ROSTER. This read "three calls, one per country" until
31 December 2026**, in the very paragraph that is about a count going stale beside a list that
grows. South Africa now serves two generations whose floors differ — `subplace` in
`stats-sa-2022`, `ward` in `mdb-zaf-2020-gazetted` — so a read taken once per country returns one
of two right answers and cannot tell you which. The count is gone as well as the unit: **one call
per generation.**

**WHAT MAKES THIS WORTH A PARAGRAPH IS WHICH SWEEP MISSED IT.** `0.46.2` corrected the `country`
row of **this table** — the last row above — and left this one, the first row above, naming a
roster that had been stale for eight versions. The sweep's subject was the `country` default, so
it visited this table, fixed the row that was its subject, and did not look up. The same host
described the identical shape on their own side in the same letter: they took a sentence of ours
naming the by-id paths, fixed the paths it named, and left the viewport reads that had the same
defect. **A sweep scoped to a sentence finds what the sentence names.** A check in our build now
fails if any parameter row in this document names a pack country at all, which is the only rule
that would have caught both this row and the four `Default ZA` cells.

---

## `GET /v1/places/area/{area_id}`

Properties only, including `parent_ids` and `generation`. Unknown id → `{}`. Non-UUID → `400`.

> **AN ID IS READ IN ITS OWN PACK, FROM `0.46.0`. THIS NOTE USED TO SAY THE OPPOSITE AND IS CORRECTED IN `0.46.1`.** Every id in this API is scoped to a country, and from `0.46.0` the five by-id paths — `/area/{area_id}`, `/area/{area_id}/geojson`, `/area/{area_id}/neighbours`, `/street/{street_id}/geojson` and `/building/{building_id}` — resolve that country **from the row**, so omitting `country` resolves the id correctly. Passing it is redundant rather than required, and still refuses exactly as before. `country` is needed only to disambiguate an id two served countries both hold, which no id is today, because each is derived from its own source's identifiers.
>
> **WHAT THIS PARAGRAPH SAID UNTIL `0.46.1`, AND WHY IT IS QUOTED RATHER THAN DELETED.** It told hosts to pass `country` if the id did not come from a `ZA` response, because those paths resolved inside the default country: omitted, a Singapore subzone id answered `200 {}`, and `/street/{street_id}/geojson` answered an empty `FeatureCollection` stamped with South Africa's `generation`. That was true, and `0.44.0` published it as a caveat. **`0.46.0` fixed the defect and retracted the caveat at the top of this document — and left this paragraph standing**, so for one version this file told a host at line 54 that the caveat was retracted and here that it applied. A host following this paragraph wrote a workaround it no longer needed; the code is redundant, not wrong, and nothing it produced was incorrect. A host found the same class of error in the covering note for `0.46.0` -- it claimed the contract marks `country` as `required` on `/point`, which it deliberately does not -- and looking for other copies of that claim is what sent us here.
>
> The parameter has always worked; it was documented on none of these five paths until `0.37.0`, after a host followed a note of ours recommending it, could not find it in the published contract, and said so.

When an ingest has measured the cell, the response also carries `stats` and the credits those measures require:

```json
{
  "stats": { "road_km": 30.0, "named_road_km": 5.0, "buildings": 2500,
             "area_km2": 8.3, "land_class": "urban",
             "centroid": { "lng": 28.318136, "lat": -25.786582 } },
  "attribution": [ { "source": "OpenStreetMap contributors", "…": "…" }, { "source": "Google Open Buildings", "…": "…" } ]
}
```

- `road_km` counts **all** street-like OSM ways in the cell, named or not; `named_road_km` only the named ones. In much of the country the two differ sharply — the Eastern Cape has named streets in 12% of sub-places, Gauteng in 96% — so **coverage should be measured against `road_km` or `buildings`, never against named streets**.
- `buildings` is a count of Google Open Buildings structures whose centroid falls in the cell. No footprints are stored or served.
- `area_km2` and `centroid` are derived from the polygon; the centroid is a point **on** the cell, so it can pin a label even on a crescent-shaped one.
- `land_class` is `urban`, `non_urban`, `agricultural_holdings` or `smallholdings` for MP and SP, and `null` for admin layers. It is inferred from Stats SA's naming (` NU`, ` AH`, ` SH` suffixes), which is the same inference behind "do not harvest an NU cell as though it were a suburb".
- `crowding_10m` and `building_candidates` size a building picker for **this cell**, which is better than the country typical value from `/v1/places/coverage`.
- Any column is `null` when its ingest has not run for that generation.

### `GET /v1/places/area/{area_id}/neighbours`

The cells touching this one — the answer to "what should this group take next", which a bounding box cannot give. Sub-places only; any other layer returns an empty list.

```json
{
  "area_id": "…", "generation": "mdb-zaf-2020", "count": 8,
  "neighbours": [
    { "area_id": "…", "name": "Garsfontein", "kind": "subplace", "adm": "SP",
      "country": "ZA", "area_km2": 7.3, "land_class": "urban", "buildings": 11850 }
  ]
}
```

Each neighbour carries its own measures, so a picker can rank candidates without a second call. Adjacency is by intersection rather than strict touching: census polygons share slivers and rounding, and a strict test drops neighbours a person would point at.

### `GET /v1/places/area/{area_id}/geojson`

One simplified polygon (highlight / fitBounds). FeatureCollection carries `generation`. Unknown id → empty FeatureCollection.

Parent chain in the pack: subplace → mainplace → municipality → district → province; ward → municipality. Census and MDB layers come from different sources, so cross-source links are by point-on-surface containment.

#### `?stats=` — the cell's measures, and you name the basis

`stats` takes one or both of `within` and `intersects`, comma-separated. The single feature's `properties.stats` then carries the measures keyed by basis, with `bases` echoing what came back. **Omit the parameter and the response is unchanged** — byte for byte, checked with `cmp` against captures taken before the parameter existed.

```
GET /v1/places/area/4a737ee2-…/geojson?stats=within,intersects
```

```json
"stats": {
  "bases": ["within", "intersects"],
  "within": {
    "road_km": 29.8, "named_road_km": 17.1, "buildings": 1157,
    "crowding_10m": 0.43, "building_candidates": 2,
    "area_km2": 5, "land_class": "agricultural_holdings",
    "centroid": { "lng": 27.954685, "lat": -25.995082 }
  },
  "intersects": { "streets": 28, "streets_with_length_inside": 15, "named_road_km": 17.04 }
}
```

**Why you have to say which.** The two bases answer different questions and neither is the obvious default, so `stats` with no value — or with any other word — is a `400` that lists the accepted ones. Guessing would hand back a number whose meaning you did not choose.

| | `within` | `intersects` |
| --- | --- | --- |
| measured | at ingest, over the features **assigned** to this cell | at request time, over the features whose **geometry touches** the polygon |
| cost | one row lookup | a clip per intersecting street |
| same as | the `stats` object on `/area/{area_id}`, field for field | nothing else in the contract |

`within` is built from the same place in the server as `/area/{area_id}`, so the two cannot drift.

**`intersects` reports no `road_km` and no structure count. Both absences are measurements, not oversights.**

- **No `road_km`.** The stored `road_km` is measured over every OSM road in the cell, unnamed ones included. The streets layer holds only *named* streets, so nothing computed from it can see an unnamed road. On the cell above, stored `road_km` is 29.8 and every named street inside the same polygon totals 17.0. A field of that name here would invite that 43% to be read as missing coverage. **Compare `named_road_km` across the two bases; never `road_km` against anything on the `intersects` side.**
- **No structure count.** A building is a centroid, and a centroid is inside the polygon or it is not, so the geometric test and the ingest's assignment cannot disagree — measured equal at 1,157. The geometric form would be a slower route to an identical answer: against 59,531,872 rows it runs 122 ms for a 5 km² cell and **145 seconds** for a province. Read structures from `within`.

**The gap between `streets` and `streets_with_length_inside`** is roads that only touch the boundary while belonging to a neighbouring cell. Above, 28 streets intersect and 15 have length inside; the other 13 contribute 0.0 m. A bare 28 reads as "28 streets here" and 15 of them are, so both are given.

**`intersects` has a ceiling and refuses by name above it**, with the street count in the message, rather than answering slowly — you cannot tell a slow answer from a hung one. An *area* ceiling was tried first and was wrong: the pack's largest cell is a 38,346 km² Karoo farm remainder holding 18 streets, while its busiest holds 500 and a province holds 76,304. Cost tracks the street count, not the size. No cell in the pack is near the ceiling; use `within` above cell level.

#### `?fields=` — narrow the measures

Comma-separated measure names. Requires `stats`; leave it off and each basis returns everything it holds. **`fields` without `stats` is a 400** — it narrows a request for measures and is not one, and a response with no measures would look exactly like a pack that holds none.

```
GET /v1/places/area/{area_id}/geojson?stats=within&fields=buildings                 → {"buildings": 1157}
GET /v1/places/area/{area_id}/geojson?stats=within,intersects&fields=named_road_km  → within 17.1, intersects 17.04
GET /v1/places/area/{area_id}/geojson?stats=intersects&fields=streets               → {"streets": 28}
```

A measure comes back on each requested basis that can produce it. `named_road_km` is the only one on both, which is why it's the only one worth comparing across them.

**A measure no requested basis can produce is a 400 that says where it *is* measured**, not a missing key — a client cannot tell a missing key from "this pack hasn't measured it":

```
?stats=intersects&fields=buildings
400  fields: buildings is measured on within, not on intersects.
     The basis you asked for holds: intersects -> streets, streets_with_length_inside, named_road_km.
```

**Narrowing decides what the expensive basis costs, which is the real point.** On `intersects`, `streets` is a count the spatial index answers — no clipping — so **`fields=streets` is exempt from the street ceiling**. Measured: a whole province answers in **469 ms** with `streets: 76304`, where asking for a clipped measure on the same polygon is refused. Ask for `streets_with_length_inside` or `named_road_km` and the ceiling is back, because that's the work it was measured against.

#### `?fields=population` and `?fields=housing_units` — people and dwellings

**New in 0.45.0, and before it both were always a refusal.** They are served where a pack's census publishes a count **at** the harvest cell, and refused with a country-specific reason where it does not. `population_method` and `housing_units_method` travel with their values — including when you narrow to one measure — and say which census and which vintage produced the number.

**Read `layers.population` and `layers.housing_units` on `/v1/places/coverage` before branching on a null.** A null on one cell cannot tell you "this country will never answer" from "this cell has no count", and those want different code.

| | `population` | `housing_units` | `buildings` |
| --- | --- | --- | --- |
| **United States** | yes, a 2020 census count, **noise-infused by design** (21 cells apportioned) | yes, a 2020 census count (21 cells apportioned) | **no source at all** |
| **South Africa** | **no, ward level only** | **no** | yes, measured |

**These three are complements, not a ladder, and that is the trap.** "No `buildings`? estimate from `population`" and "no `population`? estimate from `buildings`" are each **exactly inverted in one of the two countries**. The United States has no footprint source because the layer behind `buildings` does not cover the country. South Africa cannot have a per-cell population because Census 2022 is published above the harvest cell. **Neither absence is a pending ingest.**

**A zero is a measurement; a null is the absence of one.** 559 United States tracts had a population of zero when that was measured on 19 December 2026 — water, parks, airports, industrial land — and 610 had zero housing units. Connecticut's 884 cells were `null` on that date and carry counts from 24 December, which adds eight more population zeros: five water tracts and three with land and nobody living on it.

**And the two census measures are not substitutes for each other.** Measured 19 December 2026 over the 83,531 tracts carrying both on that date — Connecticut's 884 were `null` then and carry both from 24 December, so the figure today is all 84,415: **73 hold people and zero housing units** (group quarters — prisons, dormitories, barracks), and **22 hold housing units and zero people** (vacant or seasonal). The median is 2.35 people per unit and it hides both tails, so each substitution returns a zero where the other measure returns a number.

**Connecticut's 884 cells answered `null` until 24 December 2026, and they now carry a count built a different way.** Its eight counties were replaced by nine councils of governments after 2020, so the 2026 boundaries this pack carries have no 2020 census *tract* row to join to. The counts are built from 2020 census **blocks** instead, which are published on boundaries small enough to nest inside both, and `population_method` says which of two ways each cell was arrived at: `census_dhc_2020_block_sum` where the cell is the union of whole blocks (863 of the 884, a sum of published counts, measured), and `census_dhc_2020_block_apportioned` where the Bureau cut a block across the cell's boundary (21 of the 884, 101,656 people, divided by land area). **Those 21 are the only apportioned figures this API serves** — the state total is exact, 3,605,944 people and 1,530,197 dwellings against the Bureau's own published figure, but the split between two cells sharing a cut block is not, by about 240 people statewide. With that, **every one of the pack's 84,415 cells carries a population.**

An ACS estimate covers all 884 exactly and is still not served, because it is a survey estimate for a different period and would arrive under the same field name as a census count. `null` was never a guess and is not recorded as one.

**EVERY UNITED STATES FIGURE HERE BELOW STATE LEVEL HAS NOISE IN IT BY DESIGN, AND "a census count" ABOVE DOES NOT MEAN "the number of people counted".** The 2020 Census is published through the Census Bureau's TopDown Algorithm, which adds calibrated noise under differential privacy. Three statistics bypass it: the total population of each state, the total number of **housing units** in each census block, and the number and type of occupied group quarters in each block. Everything else, in the Bureau's words, has "had noise introduced" -- **including population counts for every geography below the state level**, which is every cell this API serves. This is not an ingest defect, a rounding artefact, or something a later vintage fixes; it is the published data.

**What that is worth in persons, measured by the Bureau.** Mean absolute error in total population at production settings: **1.94 at tract level**, 1.75 at county, 0.00 at state. For scale, the Bureau's own simulations of the census's ordinary operational and coverage error put county-level error at **117 and 964 persons** against the algorithm's 1.75. **At the level this API serves, the deliberate noise is far smaller than the error a census has always carried and never quantified.** Do not treat these figures as exact, and do not treat them as unusable -- the disclosure noise is the smaller of the two problems in a tract-level population figure.

**`housing_units` and `population` are not protected the same way, and we believe the difference favours `housing_units`.** Block-level **total** housing units are invariant -- published exactly as enumerated -- and the Bureau enforces counts to be consistent across geographies, so a tract total is the sum of exact block values. **That conclusion is ours, not a statement the Bureau publishes**: we derive it from two facts it does state, and we flag it rather than assert it. `population` carries no such argument at any level below state. If your use needs a figure you can treat as exact, `housing_units` has a case and `population` does not.

**Two consequences for what you build on these.** A ratio of the two -- persons per dwelling -- is reliable in well-populated cells and is not in sparse ones; the Bureau says so itself about this exact division. And the 73 cells holding people with zero housing units, and the 22 holding housing units with zero people, are **not necessarily errors in the source**: nationally, 4.80% of census blocks are published with a population and no occupied dwellings, as a direct consequence of counts being forced non-negative. At tract level that falls to 0.11%, which is the order of what this pack shows.

**Sources, so you need not take ours:** the 2020 Census disclosure-avoidance handbook; Abowd et al., *The 2020 Census Disclosure Avoidance System TopDown Algorithm*, Harvard Data Science Review, June 2022; and the 2020 Census Demographic and Housing Characteristics File technical documentation, April 2023. The first two describe the redistricting file and say so -- the third is the one that governs the data served here, and it states the same three invariants.

Where a pack does **not** hold the measure, the reason depends on the country:

- **South Africa**: the figure cannot exist at the source. Stats SA publishes Census 2022 counts at ward level only — not sub-place, not SAL — so there is no per-cell figure to request. `buildings` **is** held and is a measured structure count, which is a different thing.
- **Anywhere else**: no ingest has written it for that country.

**Corrected in 0.44.3**: the refusal read as one universal sentence naming Stats SA, so a United States tract was told what Stats SA publishes as the reason its own count could not exist. It was true of South Africa and of nowhere else served.

#### `?include=streets` — the collection, not the count

**`stats` is for measures; `include` is for features. The split is not cosmetic.**

| | measure (`stats`) | feature (`include`) |
| --- | --- | --- |
| has an id you can re-fetch | no | yes — `street_id` → `/street/{street_id}/geojson` |
| size of the answer | fixed | grows with the cell |
| needs `limit`, order, total | no | yes |
| compared across generations by | subtraction | joining on the id |

Anything whose answer can be unbounded belongs behind `include`, with a limit and a truthful total. `include` already existed on this API for `/point?include=building` — one convention, not two. Asking `include` for a measure, or `stats` for a collection, is a 400 either way.

```
?include=streets&limit=200&offset=0
```

```json
"streets": {
  "basis": "within", "total": 500, "returned": 200,
  "limit": 200, "offset": 0, "truncated": true,
  "items": [{ "street_id": "…", "name": "Aberdare Road", "highway": "residential", "length_m": 412,
              "bbox": [18.642145, -34.027318, 18.648902, -34.023771] }]
}
```

- **`bbox` is `[west, south, east, north]` and it is the same box** — the same four numbers, from the same geometry, as `bbox` on a hit from `/v1/places/streets`, rounded by the same function. A renderer that handles one handles the other, and the two compare by equality rather than tolerance. Added `0.37.0`, because without it placing a cell's streets on a map meant **one `/street/{street_id}/geojson` per street — 500 on Delft SP** — and `/v1/places/geojson` serves area polygons by `kind`, so there is no street layer to ask for by viewport either.
- **A box may be degenerate in one axis and that is not a defect.** A street drawn exactly north–south has `west == east`. Do not reject the item and do not widen the box. **The rule for an area is the opposite** — an area with no extent omits `bbox` and answers `lng`/`lat` — so a pipeline that learned the area rule and applied it here would drop real streets.
- It is a box, not a line. `/street/{street_id}/geojson` is still the call for geometry; this is enough to decide **which** street to ask for, and to frame it.

**`total` is what the cell has; `returned` is what this page holds**, and `truncated` states the relation so neither has to be guessed from whether `returned` happens to equal `limit`. `limit` maxes at 200, defaults to 50. Order is name then id, stable across pages. **Paging past the end returns `returned: 0` with the real `total`** — an empty page is not an empty cell.

**The embedded collection is the ASSIGNED set and will not match the intersecting count.** On Delft SP, the busiest cell in the pack:

| | |
| --- | --- |
| `include=streets` → `total` | **500** — streets whose cell this is |
| `stats=intersects` → `streets` | **519** — streets whose geometry touches this polygon |

The extra 19 are roads that touch the boundary while belonging next door. **Neither is wrong, and 500 is not a page of 519.** They answer "which streets are this cell's" and "how many streets touch this cell". The assigned set is also the indexed one, so it is bounded work.


---

## Errors

| HTTP | `error.code` |
|---|---|
| 400 | `bad_request` |
| 401 | `unauthorized` |
| 404 | `not_found`, or `no_pack_for_country` — see above |
| 500 | `unavailable` — body never includes database detail |
