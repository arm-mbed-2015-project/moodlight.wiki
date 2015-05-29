# Backend Specification

## Overview

- CoffeeScript
- NodeJS
    - [bluebird](https://github.com/petkaantonov/bluebird) -- promises
    - [broadway](https://github.com/flatiron/broadway) -- dependency injection / inversion of control
        + http://blog.nodejitsu.com/ioc-and-dependency-injection-with-broadway/
    - [express](https://github.com/strongloop/express) -- http server
- MongoDB
    - [incremental mapreduce](http://docs.mongodb.org/manual/tutorial/perform-incremental-map-reduce/) for real-time statistics
- external weather data (backend periodically fetches)
    - http://openweathermap.org/api

---

## REST API

All the commands should have the `Content-Type: application/json` header.

### Endpoints

#### GET /endpoints

List all endpoints (that have data).

Return codes
- 200 ok
- 500 internal server error

```bash
curl -i -L -X GET \
-H 'Content-Type: application/json' \
 'http://localhost:8646/endpoints'
```

Example response

```json
["node-001", "node-002"]
```

### Endpoint Settings

#### GET /endpoints/:endpoint/settings

Returns the endpoint's settings.

Return codes
- 200 ok
- 500 internal server error

```bash
curl -i -L -X GET \
-H 'Content-Type: application/json' \
 'http://localhost:8646/endpoints/node-001/settings'
```

Example response

```json
{
    "city": "Oulu, FI"
}
```

#### PUT /endpoints/:endpoint/settings

Updates the settings.

Return codes
- 204 no content
- 400 bad request
    + response json will have a list of errors
- 500 internal server error

Example request

```bash
curl -i -L -X PUT \
-H 'Content-Type: application/json' \
-d '{"city": "Helsinki, FI"}' \
 'http://localhost:8646/endpoints/node-001/settings'
```

### Endpoint Resources

#### GET /endpoints/:endpoint/resources

List all the resources for this endpoint. Append the `stats_only=1` query paramenter if you only want to list the resources that have measurements in the database.

Return codes
- 200 ok
- 500 internal server error

```bash
curl -i -L -X GET \
-H 'Content-Type: application/json' \
 'http://localhost:8646/endpoints/node-001/resources'
```

Example response

```json
["/mode", "/sen/temperature", "/sen/bpm"]
```

#### GET /endpoints/:endpoint/resources/:resource

Get the value of a resource.

Return codes
- 200 ok
- 400 bad request
    + response json will have a list of errors
- 410 gone
    + endpoint is offline or does not exist
- 500 internal server error

Example request

```bash
curl -i -L -X GET \
-H 'Content-Type: application/json' \
 'http://localhost:8646/endpoints/node-001/resources/mode'
```

Example response

```json
{
  "value": 6
}
```

#### PUT /endpoints/:endpoint/resources/:resource

Set the value of a resource (if it is writable).

Return codes
- 204 no content
- 400 bad request
    + response json will have a list of errors
- 410 gone
    + endpoint is offline or does not exist
- 500 internal server error

Example request

```bash
curl -i -L -X PUT \
-H 'Content-Type: application/json' \
-d '{"value":2}' \
 'http://localhost:8646/endpoints/node-001/resources/mode'
```

### Endpoint Statistics

Required query parameters

Parameter | Description
----------|------------
from | ISO timestamp (e.g. 2015-04-02T12:10:46.978Z)
to | ISO timestamp (e.g. 2015-04-02T12:10:46.978Z)
resources | array of resources (sensors)

Return codes
- 200 ok
- 400 bad request
    + response json will have a list of errors
- 500 internal server error

#### GET /endpoints/:endpoint/stats/all

Returns all the data points for the given endpoint and resource(s).

Example request

```bash
curl -i -L -X GET \
-H 'Content-Type: application/json' \
 'http://localhost:8646/endpoints/node-001/stats/all?resources%5B%5D=%2Fsen%2Ftemperature&from=2015-04-02T18%3A00%3A00Z&to=2015-04-02T18%3A01%3A00Z'
```

Example response

```json
[
    {
        "path": "/sen/temperature",
        "value": -19,
        "ts": "2015-04-02T18:00:00.000Z"
    },
    {
        "path": "/sen/temperature",
        "value": -5,
        "ts": "2015-04-02T18:00:01.000Z"
    },
    
    ...

    {
        "path": "/sen/temperature",
        "value": -18,
        "ts": "2015-04-02T18:00:59.000Z"
    }
]
```

#### GET /endpoints/:endpoint/stats/30s

Returns data grouped by every 30 seconds for the given endpoint and resource(s).

Example request

```bash
curl -i -L -X GET \
-H 'Content-Type: application/json' \
 'http://localhost:8646/endpoints/node-001/stats/30s?resources%5B%5D=%2Fsen%2Ftemperature&from=2015-04-02T17%3A00%3A00Z&to=2015-04-02T21%3A00%3A00Z'
```

Example response

```json
[
    {
        "_id": {
            "ep": "node-001",
            "path": "/sen/temperature",
            "ts": "2015-04-02T17:05:00.000Z"
        },
        "value": {
            "count": 66,
            "total": -33,
            "min": -19,
            "max": 20,
            "avg": -0.5
        }
    },
    {
        "_id": {
            "ep": "node-001",
            "path": "/sen/temperature",
            "ts": "2015-04-02T17:05:30.000Z"
        },
        "value": {
            "count": 299,
            "total": 85,
            "min": -20,
            "max": 20,
            "avg": 0.2842809364548495
        }
    },

    ...

    {
        "_id": {
            "ep": "node-001",
            "path": "/sen/temperature",
            "ts": "2015-04-02T18:10:00.000Z"
        },
        "value": {
            "count": 280,
            "total": -43,
            "min": -20,
            "max": 20,
            "avg": -0.15357142857142858
        }
    }
]

```

#### GET /endpoints/:endpoint/stats/5m

Returns data grouped by every five minutes for the given endpoint and resource(s).

Example request

```bash
curl -i -L -X GET \
-H 'Content-Type: application/json' \
 'http://localhost:8646/endpoints/node-001/stats/5m?resources%5B%5D=%2Fsen%2Ftemperature&from=2015-04-02T17%3A00%3A00Z&to=2015-04-02T21%3A00%3A00Z'
```

Example response

```json
[
    {
        "_id": {
            "ep": "node-001",
            "path": "/sen/temperature",
            "ts": "2015-04-02T17:05:00.000Z"
        },
        "value": {
            "count": 66,
            "total": -33,
            "min": -19,
            "max": 20,
            "avg": -0.5
        }
    },
    {
        "_id": {
            "ep": "node-001",
            "path": "/sen/temperature",
            "ts": "2015-04-02T17:10:00.000Z"
        },
        "value": {
            "count": 299,
            "total": 85,
            "min": -20,
            "max": 20,
            "avg": 0.2842809364548495
        }
    },

    ...

    {
        "_id": {
            "ep": "node-001",
            "path": "/sen/temperature",
            "ts": "2015-04-02T18:10:00.000Z"
        },
        "value": {
            "count": 280,
            "total": -43,
            "min": -20,
            "max": 20,
            "avg": -0.15357142857142858
        }
    }
]

```

#### GET /endpoints/:endpoint/stats/hourly

Returns data grouped by the hour for the given endpoint and resource(s).

Example request

```bash
curl -i -L -X GET \
-H 'Content-Type: application/json' \
 'http://localhost:8646/endpoints/node-001/stats/hourly?resources%5B%5D=%2Fsen%2Ftemperature&from=2015-04-02T17%3A00%3A00Z&to=2015-04-02T21%3A00%3A00Z'
```

Example response

```json
[
    {
        "_id": {
            "ep": "node-001",
            "path": "/sen/temperature",
            "ts": "2015-04-02T17:00:00.000Z"
        },
        "value": {
            "count": 3062,
            "total": 237,
            "min": -20,
            "max": 20,
            "avg": 0.07740039190071848
        }
    },
    {
        "_id": {
            "ep": "node-001",
            "path": "/sen/temperature",
            "ts": "2015-04-02T18:00:00.000Z"
        },
        "value": {
            "count": 880,
            "total": -980,
            "min": -20,
            "max": 20,
            "avg": -1.1136363636363635
        }
    }
]
```

#### GET /endpoints/:endpoint/stats/daily

Returns data grouped by the day for the given endpoint and resource(s).

Example request

```bash
curl -i -L -X GET \
-H 'Content-Type: application/json' \
 'http://localhost:8646/endpoints/node-001/stats/daily?resources%5B%5D=%2Fsen%2Ftemperature&from=2015-04-02T00%3A00%3A00Z&to=2015-04-03T00%3A00%3A00Z'
```

Example response

```json
[
    {
        "_id": {
            "ep": "node-001",
            "path": "/sen/temperature",
            "ts": "2015-04-02T00:00:00.000Z"
        },
        "value": {
            "count": 3942,
            "total": -743,
            "min": -20,
            "max": 20,
            "avg": -0.1884830035514967
        }
    }
]

```
