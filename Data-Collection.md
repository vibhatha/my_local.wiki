# Data Collection: Phase 1

## Map Data

### Boundaries

#### Country
[Data Source](https://github.com/nuuuwan/gig-data/blob/master/ents/country.tsv)

**Schema**: 

id | country_id | name | population
-- | -- | -- | --

**Unique ID**: LK

#### District
[Data Source](https://github.com/nuuuwan/gig-data/blob/master/ents/district.tsv) | [Geographical Boundaries](https://github.com/vibhatha/gig-data/tree/master/geo/district)

**Schema**: 

id | name | centroid | province_id | district_id | ed_id | population
-- | -- | -- | -- | -- | -- | --

**Unique ID Variation**: LK-x y

Example:

id | name
-- | --
LK-11  |	Colombo
LK-12 |	Gampaha
LK-13 |	Kalutara 

#### Divisional Secretariat Division
[Data Source](https://github.com/nuuuwan/gig-data/blob/master/ents/dsd.tsv) | [Geographical Boundaries](https://github.com/vibhatha/gig-data/tree/master/geo/dsd)

**Schema**: 

id | name | centroid | province_id | district_id | dsd_id | ed_id | population
-- | -- | -- | -- | -- | -- | -- | --

**Unique ID Variation**: LK-x y z_1 z_2

Example:

| ID      | Name      | Province ID | District ID |
|---------|----------|------------|-------------|
| LK-1103 | Colombo  | LK-1       | LK-11       |
| LK-1106 | Kolonnawa | LK-1       | LK-11       |
| LK-1203 | Negombo  | LK-1       | LK-12       |
| LK-1206 | Katana   | LK-1       | LK-12       |
| LK-1309 | Horana   | LK-1       | LK-13       |

#### Electorial Divisions (?)
[Data Source](https://github.com/nuuuwan/gig-data/blob/master/ents/ed.tsv) | [Geographical Boundaries](https://github.com/vibhatha/gig-data/tree/master/geo/ed)

id | name | country_id | province_id | ed_id | centroid | population
-- | -- | -- | -- | -- | -- | --

**Unique ID Variation**:  EC-x_1 x_2

| ID     | Name     |
|--------|---------|
| EC-01  | Colombo |
| EC-02  | Gampaha |
| EC-03  | Kalutara |

#### Grama Niladari Divisions (?)
[Data Source](https://github.com/nuuuwan/gig-data/blob/master/ents/gnd.tsv) | [Geographical Boundaries](https://github.com/vibhatha/gig-data/tree/master/geo/gnd)

**Schema**: 

| ID   | Name   | Centroid   | GND Num | Province ID | District ID | DSD ID | GND ID | ED ID | MOH ID | LG ID | PD ID | Population |
|------|--------|------------|---------|-------------|-------------|--------|--------|-------|--------|-------|-------|-----------|

**Unique ID Variation**: LK-x y z_1 z_2 k_1 k_2 k_3

Example:

| ID         | Name                 | Province ID | District ID | DSD ID    |
|------------|----------------------|------------|-------------|-----------|
| LK-1103005 | Sammanthranapura     | LK-1       | LK-11       | LK-1103   |
| LK-1103010 | Mattakkuliya         | LK-1       | LK-11       | LK-1103   |
| LK-1106005 | Wadulla              | LK-1       | LK-11       | LK-1106   |
| LK-1106010 | Sedawatta            | LK-1       | LK-11       | LK-1106   |
| LK-1109210 | Thaldiyawala         | LK-1       | LK-11       | LK-1109   |
| LK-1109215 | Boralugoda           | LK-1       | LK-11       | LK-1109   |
| LK-1121155 | Kottawa Town         | LK-1       | LK-11       | LK-1121   |
| LK-1121160 | Pannipitiya South    | LK-1       | LK-11       | LK-1121   |

#### Local Authority
[Data Source](https://github.com/nuuuwan/gig-data/blob/master/ents/lg.tsv) | [Geographical Boundaries](https://github.com/vibhatha/gig-data/tree/master/geo/lg)

**Schema**: 

id | lg_id | name | province_id | district_id | centroid | population
-- | -- | -- | -- | -- | -- | --

**Unique ID Variation**: LG-x y z_1 z_2 z_3

Example:

| ID       | Name         | Province ID | District ID |
|----------|-------------|------------|-------------|
| LG-11001 | Colombo MC  | LK-1       | LK-11       |
| LG-11002 | Kolonnawa UC | LK-1       | LK-11       |
| LG-12001 | Negombo MC  | LK-1       | LK-12       |
| LG-12002 | Katana PS   | LK-1       | LK-12       |
| LG-23003 | Walapone PS | LK-2       | LK-23       |
| LG-23004 | Kotagala PS | LK-2       | LK-23       |

#### MOH
[Data Source](https://github.com/nuuuwan/gig-data/blob/master/ents/moh.tsv) | [Geographical Boundaries](https://github.com/vibhatha/gig-data/tree/master/geo/moh)

**Schema**: 

id | moh_id | name | province_id | district_id | ed_id | centroid | population
-- | -- | -- | -- | -- | -- | -- | --

**Unique ID Variation**: MOH-x y z_1 z_2 z_3

Example:

| ID        | Name                        | Province ID | District ID | ED ID  |
|-----------|-----------------------------|------------|-------------|--------|
| MOH-23001 | MATHURATA                   | LK-2       | LK-23       | EC-06  |
| MOH-23002 | WALAPANE                    | LK-2       | LK-23       | EC-06  |
| MOH-32001 | MATARA MC                   | LK-3       | LK-32       | EC-08  |
| MOH-52003 | KALNUMAI NORTH (TAMIL DIV)  | LK-5       | LK-52       | EC-13  |
| MOH-91008 | KAHAWATHTHA                 | LK-9       | LK-91       | EC-21  |


#### PD (Polling Division)
[Data Source](https://github.com/nuuuwan/gig-data/blob/master/ents/pd.tsv) | [Geographical Boundaries](https://github.com/vibhatha/gig-data/tree/master/geo/pd)

**Schema**: 

id | name | country_id | province_id | district_id | ed_id | pd_id | centroid | population
-- | -- | -- | -- | -- | -- | -- | -- | --

**Unique ID Variation** : EC-x_1 x_2 z

Example:

| ID     | Name              | Province ID | District ID | ED ID  |
|--------|------------------|------------|-------------|--------|
| EC-01A | Colombo North    | LK-1       | LK-11       | EC-01  |
| EC-01B | Colombo Central  | LK-1       | LK-11       | EC-01  |
| EC-02M | Kelaniya         | LK-1       | LK-12       | EC-02  |
| EC-03A | Panadura         | LK-1       | LK-13       | EC-03  |
| EC-07A | Balapitiya       | LK-3       | LK-31       | EC-07  |
| EC-07B | Ambalangoda      | LK-3       | LK-31       | EC-07  |

#### PD with Postal
[Data Source](https://github.com/nuuuwan/gig-data/blob/master/ents/pd_with_postal.tsv) | Geographical Boundaries (Not found)

**Schema**: 

id | name | country_id | province_id | district_id | ed_id | pd_id | centroid | population
-- | -- | -- | -- | -- | -- | -- | -- | --

**Unique ID Variation**:  EC-x_1 x_2 z

Example: 

| ID     | Name             | Province ID | District ID | ED ID  | PD ID   |
|--------|-----------------|------------|-------------|--------|--------|
| EC-01A | Colombo North   | LK-1       | LK-11       | EC-01  | EC-01A |
| EC-01B | Colombo Central | LK-1       | LK-11       | EC-01  | EC-01B |
| EC-02M | Kelaniya        | LK-1       | LK-12       | EC-02  | EC-02M |
| EC-03A | Panadura        | LK-1       | LK-13       | EC-03  | EC-03A |
| EC-07A | Balapitiya      | LK-3       | LK-31       | EC-07  | EC-07A |
| EC-07B | Ambalangoda     | LK-3       | LK-31       | EC-07  | EC-07B |

#### Provinces
[Data Source](https://github.com/nuuuwan/gig-data/blob/master/ents/province.tsv) | [Geographical Boundaries](https://github.com/vibhatha/gig-data/tree/master/geo/province)

**Schema**: 

id | name | centroid | province_id | population
-- | -- | -- | -- | --

**Unique ID Variation**: LK-x

| ID    | Name     |
|-------|---------|
| LK-1  | Western  |
| LK-2  | Central  |
| LK-3  | Southern |
 


