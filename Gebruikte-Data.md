In mijn concept maak ik gebruik van 2 datasets van het RDW en door het gebruik van de OpenCage Geocoder API weet ik de locatie van de parkeerplaatsen.

## Specificaties Parkeergebied (RDW)
- *AreaID*: Met deze kolom kan ik de data koppelen aan een andere dataset
- *Capacity*: Deze kolom bevat het aantal parkeerplaatsen van een parkeergebied
- *DisabledAccess*: Deze kolom geeft aan of een parkeerplaats toegankelijk is met een rolstoel

```js
{
    areaid: "599_KRZM"
    areamanagerid: "599"
    capacity: "1700"
    chargingpointcapacity: "4"
    disabledaccess: "0"
    enddatespecifications: "20991231235959"
    maximumvehicleheight: "0"
    startdatespecifications: "20141101000000"
}
```
[link naar dataset](https://opendata.rdw.nl/Parkeren/Open-Data-Parkeren-SPECIFICATIES-PARKEERGEBIED/b3us-f26s)

<br>

## Geometrie Gebied (RDW)
- *AreaID*: Met deze kolom kan ik de data koppelen aan een andere dataset
- *GeoDataAsText*: Deze kolom bevat de geo-locaties van een parkeergebied. Deze locaties kan ik naar een API opsturen die mij de plaatsnaam terug geeft.
```js
{
    areageometryastext: "POINT (6.8635054 53.325557274)"
    areaid: "3_PRSTA"
    areamanagerid: "3"
    startdatearea: "2015-05-01T00:00:00.000"
}
```
[link naar dataset](https://opendata.rdw.nl/Parkeren/Open-Data-Parkeren-GEOMETRIE-GEBIED/nsk3-v9n7)

<br>

## OpenCage Geocoding API (API)
De plaatsnamen binnen deze dataset staan niet altijd in dezelfde entry. Daarom moet ik op meerdere plekken kijken naar plaatsnaam.
- *geometry*: Deze kolom bevat de latitude en longitude, zodat ik weet over welke parkeerplaats de data gaat
- *suburb*, *village*, *city*: Deze kolommen bevatten de plaatsnaam van de geolocatie (geolocatie = parkeerplaats)
- *postcode*: Deze kolom bevat de postcode van de geolocatie
- *state*: Deze kolom bevat de provincienaam van de geolocatie

```js
{
    "cityInfo": {
        "ISO_3166-1_alpha-2": "NL",
        "ISO_3166-1_alpha-3": "NLD",
        "_category": "transportation",
        "_type": "parking",
        "city": "Almere",
        "continent": "Europe",
        "country": "Nederland",
        "country_code": "nl",
        "neighbourhood": "Centrum",
        "parking": "Hospitaalgarage",
        "political_union": "European Union",
        "road": "Forum",
        "state": "Flevoland",
        "state_code": "FL"
    },
    "geometry": {
        "lat": 52.3688818,
        "lng": 5.2209867
    }
}
```
[link naar API](https://opencagedata.com/api)
