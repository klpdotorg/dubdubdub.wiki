# API Conventions

## Types of API Calls

### API end-point that returns a list of entities

- Accepts geometry=yes/no (applicable for entities with geometries)
- Accepts fmt=json|csv
- Accepts 'page' and 'per_page' params, applicable only to JSON responses.
- For fmt=csv, always returns entire listing as CSV.

- When geometry=yes, returns GeoJSON. eg:

        {
            'type': 'FeatureCollection',
            'page': 1,
            'count': 1000,
            'next_page_url': '...'
            'features': [
                {
                    'properties': {
                        'id': 123,
                        'name': 'xyz'
                    },
                    'geometry': {
                        'type': 'Point',
                        'coordinates': [...]
                    }
                },
                {
                    ...
                }
            ]
        }



- When geometry=no, returns object like so:

        {
            'count': 1000,
            'page': 1,
            'next_page_url': '...'
            'features': [
                {
                    'id': 123,
                    'name': 'xyz'
                },
                {
                    'id': 124,
                    'name': 'abc'
                }
            ]
        }

- For CSV, when geometry=yes, the back-end outputs lat/lng columns if the features being returned are always Points, else, outputs a Geojson string in a column called 'geometry'


### API End-point that returns a single entity

- This is straightforward. If geometry=yes, returns GeoJSON, else returns key/value properties.
