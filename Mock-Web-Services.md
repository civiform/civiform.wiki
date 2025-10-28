# Table of Contents
- [Summary](#summary)  
- [Running the Server](#running-the-server)  
  - [Testing Changes Locally](#testing-changes-locally)  
- [Esri Endpoints](#esri-endpoints)  
  - [Address Correction](#address-correction)  
  - [Service Area Validation](#service-area-validation)  
- [API Bridge Endpoints](#api-bridge-endpoints)
  - [Healthcheck](#healthcheck)
  - [Discovery](#discovery)
  - [Bridge](#bridge)
- [GeoJSON Endpoints](#geojson-endpoints)

# Summary

The Mock Web Services is a lightweight Python Flask app that is used to create
mock REST endpoints to mimic external vendor APIs. This allows for full testing,
including the network, of integrations to these APIs without being bound to the
real implementations.

# Running the Server

In normal operation this container will automatically be started when `bin/run-dev` or `bin/run-browser-test-env` are run.

To start this server manually, run `python app.py` from this directory or start the docker
container `docker run --name mockweb -p 8000:8000 civiform/mock-web-services:latest`

## Testing changes locally

If you want to modify Mock Web Services and verify your changes locally, there
are two options.

### Option 1: Python

You can use the `app.py` script to run the app locally:

```bash
cd mock-web-services
pip install -r requirements.txt
python app.py
```

Then, you can check the responses on http://localhost:8000 (see sample URLs
below). This is the fastest way to iterate.

### Option 2: Local Server

You can also re-build the Mock Web Services then re-run your local server to see
the changes in the context of the CiviForm app:

```bash
bin/build-mock-web-services
bin/run-dev
```

If it doesn't seem to update, try deleting the `mock-web-services` container
under `civiform` and try again.

# Esri Endpoints

There are currently two endpoints to handle Esri ArcGIS endpoints we leverage.
One for finding address candidates and one for determining service area
features.

These endpoints return JSON from files shared with the FakeEsriClient.java and
unit tests.

The EsriModule is used to determine if we load the RealEsriClient or the FakeEsriClient.
When using the mock service we want to use the RealEsriClient. This is what is
used when a value is provided for "esri_find_address_candidates_url". If no
value is configured we fall back to the FakeEsriClient.

## Address Correction

Endpoint to mock Esri [findAddressCandidates](https://developers.arcgis.com/rest/geocode/api-reference/geocoding-find-address-candidates.htm). We use the address as a key in determining which type of response this will return.

Valid options are:

- Address In Area
- Legit Address
- Bogus Address

See [find_address_candidates](https://github.com/civiform/civiform/blob/ad287486d941812ecbcd6d51926b35f14b1c531c/mock-web-services/esri/__init__.py#L18) in `esri/__init__.py`.

### Examples in curl

```bash
curl http://localhost:8000/esri/findAddressCandidates?address=Address%20In%20Area
```

```bash
curl http://localhost:8000/esri/findAddressCandidates?address=Legit%20Address
```

```bash
curl http://localhost:8000/esri/findAddressCandidates?address=Bogus%20Address
```

## Service Area Validation

Endpoint to mock Esri [Map Service/Layer](https://developers.arcgis.com/rest/services-reference/enterprise/query-feature-service-layer-.htm) and used for service area validations. We use the _y_ value in the geometry json parameter as a key in determining which type of response this will return.

Valid options are:

- 100.0
- 101.0
- 102.0

See [service_area_features](https://github.com/civiform/civiform/blob/ad287486d941812ecbcd6d51926b35f14b1c531c/mock-web-services/esri/__init__.py#L32) in `esri/__init__.py`.

Note that those `y` values correlate to address suggestions from
`server/test/resources/esri/findAddressCandidates.json`:

- "Address In Area" has `y = 100.0`
- "Address With No Service Area Features" has `y = 101.0`
- "Address Not In Area" has `y = 102.0`

#### Examples in curl

```bash
curl http://localhost:8000/esri/serviceAreaFeatures?geometry=%7B'x'%3A-100.0,'y'%3A100.0,'spatialReference'%3A4326%7D
```

```bash
curl http://localhost:8000/esri/serviceAreaFeatures?geometry=%7B'x'%3A-100.0,'y'%3A101.0,'spatialReference'%3A4326%7D
```

```bash
curl http://localhost:8000/esri/serviceAreaFeatures?geometry=%7B'x'%3A-100.0,'y'%3A102.0,'spatialReference'%3A4326%7D
```

# API Bridge Endpoints

These endpoints are used to simulate and test the API Bridge from within CiviForm either manually or via unit/browser tests.

To force specific type of response from these endpoints you can pass in a custom HTTP Header `Emulate-Response-Code` with the [HTTP Status Code](https://en.wikipedia.org/wiki/List_of_HTTP_status_codes) desired. For a list of supported HTTP Status Code for each endpoint see the API Bridge OpenAPI Specification. TODO: Add link to the OpenAPI Spec

## Healthcheck

### Default

```bash
curl http://localhost:8000/api-bridge/health-check
```

### Emulate HTTP 500

```bash
curl \
  --header "Emulate-Response-Code: 500" \
  --url http://localhost:8000/api-bridge/health-check
```

## Discovery

### Default

```bash
curl http://localhost:8000/api-bridge/discovery
```

### Emulate HTTP 500

```bash
curl \
  --header "Emulate-Response-Code: 500" \
  --url http://localhost:8000/api-bridge/discovery
```

## Bridge

### Default

The default call to the bridge endpoint returns an example payload in this shape:

```json
{
  "compatibility_level": "v1",
  "payload": {
    "accountNumber": 1111,
    "isValid": false
  }
}
```

The `isValid` field defaults to `false`, but when sending in `accountNumber=1234` on the POST request `isValid` will be `true`. 

```bash
curl \
  --request POST \
  --header "Content-Type: application/json" \
  --data "{\"payload\": {\"accountNumber\": 1111}}" \
  --url http://localhost:8000/api-bridge/bridge/success
```

### Emulate HTTP 500

```bash
curl \
  --request POST \
  --header "Content-Type: application/json" \
  --header "Emulate-Response-Code: 500" \
  --data "{\"payload\": {\"accountNumber\": 1111}}" \
  --url http://localhost:8000/api-bridge/bridge/success
```

# GeoJSON Endpoint

Endpoint to serve sample GeoJSON data for testing map questions. This endpoint returns a GeoJSON FeatureCollection from `server/test/resources/geojson/sample_locations.json`.

See [get_geojson_data](https://github.com/civiform/civiform/blob/main/mock-web-services/geojson/__init__.py#L24) in `geojson/__init__.py`.

```bash
curl http://localhost:8000/geojson/data
```