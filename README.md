# beamcast-data

The speed-camera list used by the BeamCast app.

`cameras.json` is a reduced copy of the Korean public dataset
**전국무인교통단속카메라표준데이터** (National Police Agency and local governments,
published on the Public Data Portal: <https://www.data.go.kr/data/15028200/standard.do>).
It keeps only fixed cameras that enforce a speed limit. Mobile cameras are not in the
source data, and parking-enforcement cameras are left out.

## Format

```json
{ "date": "2026-11-23", "stride": 4, "cams": [latE5, lonE5, limitKmh, flags, ...] }
```

- `date`: newest reference date among the source records.
- `cams`: four integers per camera.
  - `latE5`, `lonE5`: latitude and longitude times 100000.
  - `limitKmh`: the speed limit.
  - `flags = zone + 4 * section + 16 * kind`
    - `zone`: 0 none, 1 children's protection zone, 2 other protection zone.
    - `section`: 0 spot camera, 1 start of a section-speed stretch, 2 its end.
    - `kind`: 0 speed camera, 1 red-light camera that also measures speed.

## Updating

The source changes about twice a year. The file is rebuilt with
`scripts/update_speed_cameras.py` in the app's repository and committed here.
The app fetches
`https://raw.githubusercontent.com/codeonme/beamcast-data/main/cameras.json`.

출처: 경찰청, 지방자치단체 · 공공데이터포털
