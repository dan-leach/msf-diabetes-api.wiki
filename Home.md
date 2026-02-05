# MSF Diabetes Calculator API

An Express.js API calculating variables required for the management of paediatric diabetic ketoacidosis (DKA) in line with MSF guidance (2024). The API performs validation, runs clinical calculations, generates unique episode/audit IDs and stores encrypted audit data for each episode.

This API is designed to be used with the MSF Diabetes Calculator Client — see the client repository: [https://github.com/dan-leach/msf-diabetes].

See updates to this repo in the [changelog](https://github.com/dan-leach/msf-diabetes-api/wiki/Changelog).

## API
The API is served from https://api.msf.dka-calculator.co.uk/. The various functions of the API include validating and performing calculations on the input variables, generating unique episode IDs, inserting audit variables into the SQL database and returning the calculations and episode IDs to the client.

The API is tested with each update. The testing schema can be found in tests.json. [Run tests via Postman here](https://universal-capsule-155462.postman.co/workspace/msf-diabetes~01f35b4c-5141-4295-8fbe-d4cf83998024/run/create?collection=14785026-08ba7399-4122-4cff-899a-fd48da0bf7b7&type=manual-run&tab=functional).

### Primary functions:

* Validate incoming patient/episode data.
* Calculate treatment parameters (bolus, deficit, maintenance, bag speeds, insulin).
* Generate a unique auditID for each episode.
* Encrypt and insert audit data into the database.
* Return calculations and auditID to the client.
* The server exposes a small set of routes described below.
* Validation rules are implemented in `modules/validate.js` and calculations in `/modules/calculateVariables.js`. See the test collection in `tests.json` for example requests.

### Routes

#### GET /

Redirect to the main client site. Returns an HTML response linking to the client URL (configured in `config.json`).

#### GET /config

Returns the server configuration as JSON (includes API version, lastUpdated, feature flags and client URLs).

#### POST /calculate

Primary endpoint. Validated request body (POST JSON) should contain patient and episode fields. Validation rules are enforced by `/modules/validate.js`.

Request (validated fields):

- **legalAgreement** boolean | required — must be "true"
- **episodeType** string | required — allowed: ["real", "test"]
- **patientSex** string | required — allowed: ["male", "female"]
- **weight** float | required — range: 2 — 150 (kg)
- **patientAge** float | required — range: 0 — 19.01 (years)
- **weightLimitOverride** boolean | required
- **use2SD** boolean | required
- **operationalCentre** string | required
- **project** string | required
- **bloodGasAvailable** boolean | required
- **bloodKetonesAvailable** boolean | required
- **syringePumpAvailable** boolean | required
- **infusionPumpAvailable** boolean | required
- **dropFactor** number | required if infusionPumpAvailable is "false" — accepted values [60, 20]
- **glucoseUnit** string | required - accepted values ["mg/dL", "mmol/L"]
- **glucose** float | required — validated against unit-specific ranges in `config.json`
- **bloodKetones** float | optional (required if `urineKetones` not provided) — min in `config.json`
- **urineKetones** integer | optional (required if `bloodKetones` not provided) — min in `config.json`
- **diagnosticFeatures** boolean | required — must be "true"
- **pH** float | optional — range as per `config.json`
- **bicarbonate** float | optional — range as per `config.json`
- **shockPresent** boolean | required
- **gcs** float | optional (validated if `shockPresent` is false) — range as per `config.json`
- **respiratorySupport** boolean | optional (validated if `gcs` is not within severe range)
- **appVersion** object | required — object of string properties (client and api version metadata)
- **clientUseragent** string | required

Notes:
Validation errors return HTTP 400 with [{ errors: [...] }].

Response:
(success: HTTP 200 JSON)


- **auditID** string — unique episode/audit identifier generated for the episode.
- **calculations** object:
  - **severity** object:
    - **val** string | "standard" or "severe" | the DKA severity for the given inputs
    - **working** string | HTML string describing how the val was determined (pH/bicarbonate/clinical indicators)
   - **bolus** object:
     - **volume** object:
       - **val** number | calculated bolus volume in mL
       - **limit** number | cap applied to bolus volume (from config)
       - **isCapped** boolean | true if val was capped by limit
       - **working** string | HTML explanation showing calculation and any overrides (e.g., GCS/no-bolus criteria)
     - **duration** object:
       - **val** number | bolus duration in minutes (shock vs no-shock)
       - **working** string | explanation of selection
     - **rate** object:
       - **val** number | bolus infusion rate in mL/hour
       - **working** string | calculation showing volume ÷ duration (hours)
       - **drops** object | null or object (present when dropFactor provided):
         - **val** number | drops per minute for bolus
         - **working** string | calculation showing conversion to drops/min
  - **deficit** object:
    - **percentage** object:
      - **val** number | deficit percentage selected based on severity (from config)
      - **working** string | explanation linking severity → percentage
    - **standardSpeedVolume** object:
      - **val** number | deficit volume for standard-speed regime (mL)
      - **limit** number | cap applied (from config)
      - **isCapped** boolean | true if capped
      - **working** string | calculation showing % × weight × 10
    - **standardSpeedRate** object:
      - **val** number | deficit replacement rate in mL/hour (standard)
      - **working** string | deficit volume ÷ replacement duration
    - **highSpeedVolume** object:
      - **val** number | deficit volume for high-speed (severe) regime (mL)
      - **limit** number | cap applied (from config)
      - **isCapped** boolean | true if capped
      - **working** string | calculation showing % × weight × 10
    - **highSpeedRate** object:
      - **val** number | deficit replacement rate in mL/hour (high-speed)
      - **working** string | deficit volume ÷ replacement duration
  - **maintenance** object:
    - **volume** object:
      - **val** number | daily maintenance fluid volume in mL
      - **limit** number | cap applied (from config)
      - **isCapped** boolean | true if capped
      - **working** string | breakdown of 100/50/20 mL/kg tiers used to compute volume
    - **rate** object:
      - **val** number | maintenance rate in mL/hour (volume ÷ 24)
      - **working** string | calculation
  - **bagSpeeds** object:
    - When severity = "standard":
      - **standardSpeed** object:
        - **val** number | combined deficit+maintenance rate (mL/hour)
        - **working** string | shows deficit and maintenance working and the sum
      - **standardSpeedDrops** object | null or object:
        - **val** number | drops/minute for standard bag (if dropFactor provided)
        - **working** string
      - **halfStandardSpeed** object | null or object:
        - **val** number | half of standardSpeed (mL/hour)
        - **working** string
      - **halfStandardSpeedDrops** object | null or object:
        - **val** number | drops/minute for half-standard (if applicable)
      - **hypoSpeed** object:
        - **val** number | for hypoglycaemia management (uses severe deficit %)
        - **working** string | notes difference vs standard
    - When severity = "severe":
      - **highSpeed** object:
        - **val** number | combined deficit+maintenance rate for severe (mL/hour)
        - **working** string
      - **highSpeedDrops**, **halfHighSpeed**, **halfHighSpeedDrops** — analogous to the standard variants
  - **insulinRate** object:
    - **val** number | recommended IV insulin rate in Units/hour
    - **limit** number | cap applied (age-dependent cap from config)
    - **isCapped** boolean | true if capped
    - **working** string | formula and calculation (Units/kg/hr × weight)
  - **insulinDose** object:
    - **val** number | recommended IM insulin dose (Units), rounded to nearest 0.5 and capped
    - **limit** number | cap applied (age-dependent from config)
    - **isCapped** boolean | true if capped
    - **working** string | shows dose calculation, rounding and capping
- **errors** array: array of strings | any calculation-level errors or warnings encountered (empty on success)

Error responses:
Validation error: HTTP 400 with [{ errors: [...] }]
Calculation/processing error: HTTP 400 or 500 with descriptive error 

Important behaviour:
After validation and calculation, sensitive variables are encrypted before insertion.
A unique [auditID] is generated (see `modules/generateAuditID` and used to identify audit rows inserted by `modules/insertData`.

### Implementation notes & files of interest
Route and server setup: `/index.js`
Validation rules: `/modules/validate.js`
Clinical calculations: `/modules/calculateVariables.js`
Database insertion: `/modules/insertData.js`
Audit ID generation: `/modules/generateAuditID.js`
Encryption/decryption: `/modules/encrypt.js`, `/modules/decrypt.js`
Test collection: `/tests.json`
Configuration and caps/thresholds: `/config.json`

## Changelog & licensing
See the repository wiki changelog: [https://github.com/dan-leach/msf-diabetes-api/wiki/Changelog]
License: See [LICENSE] in repository root.