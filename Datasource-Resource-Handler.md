# Datasource Resource Handler

The following endpoints are available;

## Health
**Method**: "GET"

**URL**: /

**Description**: Checks that the API is alive


## Projects API

### Lists Projects
**Method**: "GET"

**URL**: /_

### Get Project
**Method**: "GET"

**URL**: /[projectName]

### Update Project
**Method**: "PUT"

**URL**: /[projectName]

### Delete Project
**Method**: "DELETE"

**URL**: /[projectName]

### Rename Project
**Method**: "POST"

**URL**: /[projectName]

## Subsystems API

### List Subsystems
**Method**: "GET"

**URL**: /[projectName]/_

### Get Subsystem
**Method**: "GET"

**URL**: /[projectName]/[subsystemName]

### Update Subsystem
**Method**: "PUT"

**URL**: /[projectName]/[subsystemName]

### Delete Subsystem
**Method**: "DELETE"

**URL**: /[projectName]/[subsystemName]

### Rename Subsystem
**Method**: "POST"

**URL**: /[projectName]/[subsystemName]

## Datapoint API
### List Datapoints
**Method**: "GET"

**URL**: /[projectName]/[subsystemName]/_

### Get Datapoint
**Method**: "GET"

**URL**: /[projectName]/[subsystemName]/[datapointName]

### Update Datapoint
**Method**: "PUT"

**URL**: /[projectName]/[subsystemName]/[datapointName]

### Delete Datapoint
**Method**: "DELETE"

**URL**: /[projectName]/[subsystemName]/[datapointName]

### Rename Datapoint
**Method**: "POST"

**URL**: /[projectName]/[subsystemName]/[datapointName]

## Limits API

### Get Current Limits
**Method**: "GET"

**URL**: /_limits/current

## Plans API
### List Plans
**Method**: "GET"

**URL**: /_plans

### Checkout
**Method**: "POST"

**URL**: /_plans/checkout

### Checkout Success
**Method**: "POST"

**URL**: /_checkout/success

### Checkout Cancelled
**Method**: "POST"

**URL**: /_checkout/cancelled

## Organizations API
### Get Organization
**Method**: "GET"

**URL**: /_organization

## Timeseries API

### Update Timeseries Value
**Method**: "PUT"

**URL**: /_timeseries/[projectName]/[subsystemName]/[datapointName]

**Body**: array of TsPair

**Body Example**:
```json
[
    { "ts": "20220723T14:15:16.012Z", "value": 123.45 },
    { "ts": "20220724T14:15:16.012Z", "value": 109.87 }
]
```