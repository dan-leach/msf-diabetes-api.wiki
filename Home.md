# MSF Diabetes Calculator API

An Express.js API calculating variables required for the management of paediatric diabetic ketoacidosis (DKA) in line with MSF guidance (2024). The API performs validation, runs clinical calculations, generates unique episode/audit IDs and stores encrypted audit data for each episode.

This API is designed to be used with the MSF Diabetes Calculator Client — see the client repository: [https://github.com/dan-leach/msf-diabetes].

See updates to this repo in the [changelog](https://github.com/dan-leach/msf-diabetes-api/wiki/Changelog).

## API
The API is served from https://api.msf.dka-calculator.co.uk/. The various functions of the API include validating and performing calculations on the input variables, generating unique episode IDs, inserting audit variables into the SQL database and returning the calculations and episode IDs to the client.

The API is tested with each update. The testing schema can be found in tests.json. [Run tests via Postman here](https://universal-capsule-155462.postman.co/workspace/msf-diabetes~01f35b4c-5141-4295-8fbe-d4cf83998024/run/create?collection=14785026-08ba7399-4122-4cff-899a-fd48da0bf7b7&type=manual-run&tab=functional).

Primary functions:

Validate incoming patient/episode data.
Calculate treatment parameters (bolus, deficit, maintenance, bag speeds, insulin).
Generate a unique [auditID](vscode-file://vscode-app/c:/Users/danie/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html) for each episode.
Encrypt and insert audit data into the database.
Return calculations and [auditID](vscode-file://vscode-app/c:/Users/danie/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html) to the client.
The server exposes a small set of routes described below. Validation rules are implemented in [validate.js](vscode-file://vscode-app/c:/Users/danie/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html) and calculations in [calculateVariables.js](vscode-file://vscode-app/c:/Users/danie/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html). See the test collection in [tests.json](vscode-file://vscode-app/c:/Users/danie/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html) for example requests.

Routes
GET /
Redirect to the main client site. Returns an HTML response linking to the client URL (configured in [config.json](vscode-file://vscode-app/c:/Users/danie/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html)).

GET /config
Returns the server configuration as JSON (includes API version, lastUpdated, feature flags and client URLs).

POST /calculate
Primary endpoint. Validated request body (POST JSON) should contain patient and episode fields. Validation rules are enforced by [calculateRules](vscode-file://vscode-app/c:/Users/danie/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html) and [validateRequest](vscode-file://vscode-app/c:/Users/danie/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html) (see [validate.js](vscode-file://vscode-app/c:/Users/danie/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html)).

Request (validated fields)

legalAgreement boolean | required — must be "true" (string boolean as validated)
[episodeType](vscode-file://vscode-app/c:/Users/danie/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html) string | required — allowed: real, [test](vscode-file://vscode-app/c:/Users/danie/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html)
[patientSex](vscode-file://vscode-app/c:/Users/danie/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html) string | required — allowed: male, female
[weight](vscode-file://vscode-app/c:/Users/danie/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html) float | required — range: 2 — 150 (kg)
[patientAge](vscode-file://vscode-app/c:/Users/danie/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html) float | required — range: 0 — 19.01 (years)
weightLimitOverride boolean | required
use2SD boolean | required
operationalCentre string | required
project string | required
Equipment availability booleans:
bloodGasAvailable boolean
bloodKetonesAvailable boolean
syringePumpAvailable boolean
infusionPumpAvailable boolean
[dropFactor](vscode-file://vscode-app/c:/Users/danie/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html) number | required if infusionPumpAvailable is "false" — accepted values from [config.json](vscode-file://vscode-app/c:/Users/danie/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html) (e.g. 60, 20)
[glucoseUnit](vscode-file://vscode-app/c:/Users/danie/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html) string | required — allowed units per [config.json](vscode-file://vscode-app/c:/Users/danie/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html) (mg/dL, mmol/L)
[glucose](vscode-file://vscode-app/c:/Users/danie/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html) float | required — validated against unit-specific ranges in [config.json](vscode-file://vscode-app/c:/Users/danie/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html)
Ketones:
[bloodKetones](vscode-file://vscode-app/c:/Users/danie/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html) float | optional (required if [urineKetones](vscode-file://vscode-app/c:/Users/danie/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html) not provided) — min in [config.json](vscode-file://vscode-app/c:/Users/danie/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html)
[urineKetones](vscode-file://vscode-app/c:/Users/danie/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html) integer | optional (required if [bloodKetones](vscode-file://vscode-app/c:/Users/danie/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html) not provided) — min in [config.json](vscode-file://vscode-app/c:/Users/danie/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html)
[diagnosticFeatures](vscode-file://vscode-app/c:/Users/danie/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html) boolean | required — must be "true" (clinical features required)
[pH](vscode-file://vscode-app/c:/Users/danie/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html) float | optional — range as per [config.json](vscode-file://vscode-app/c:/Users/danie/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html)
[bicarbonate](vscode-file://vscode-app/c:/Users/danie/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html) float | optional — range as per [config.json](vscode-file://vscode-app/c:/Users/danie/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html)
[shockPresent](vscode-file://vscode-app/c:/Users/danie/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html) boolean | required
[gcs](vscode-file://vscode-app/c:/Users/danie/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html) float | optional (validated if [shockPresent](vscode-file://vscode-app/c:/Users/danie/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html) is false) — range as per [config.json](vscode-file://vscode-app/c:/Users/danie/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html)
[respiratorySupport](vscode-file://vscode-app/c:/Users/danie/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html) boolean | optional (conditional)
[appVersion](vscode-file://vscode-app/c:/Users/danie/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html) object | required — object of string properties (client and api version metadata)
clientUseragent string | required
Notes:

Some fields used by the server (e.g. patientHash, patientPostcode, [clientDatetime](vscode-file://vscode-app/c:/Users/danie/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html)) may be accepted by the client but are not strictly validated in [calculateRules](vscode-file://vscode-app/c:/Users/danie/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html); they may be used/stored for audit/IMD lookups.
Validation errors return HTTP 400 with [{ errors: [...] }](vscode-file://vscode-app/c:/Users/danie/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html).
Response (success: HTTP 200 JSON)

[auditID](vscode-file://vscode-app/c:/Users/danie/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html) string — unique episode/audit identifier generated for the episode.
[calculations](vscode-file://vscode-app/c:/Users/danie/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html) object — produced by [calculateVariables](vscode-file://vscode-app/c:/Users/danie/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html) and contains:
[severity](vscode-file://vscode-app/c:/Users/danie/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html) object: [{ val: "standard"|"severe", working: "<html string explaining logic>" }](vscode-file://vscode-app/c:/Users/danie/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html)
[bolus](vscode-file://vscode-app/c:/Users/danie/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html) object:
[volume](vscode-file://vscode-app/c:/Users/danie/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html) object ([val](vscode-file://vscode-app/c:/Users/danie/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html), [working](vscode-file://vscode-app/c:/Users/danie/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html), possibly capped)
[duration](vscode-file://vscode-app/c:/Users/danie/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html) object
[rate](vscode-file://vscode-app/c:/Users/danie/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html) object
[drops](vscode-file://vscode-app/c:/Users/danie/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html) object (if [dropFactor](vscode-file://vscode-app/c:/Users/danie/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html) provided)
[deficit](vscode-file://vscode-app/c:/Users/danie/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html) object:
[percentage](vscode-file://vscode-app/c:/Users/danie/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html) object
[standardSpeedVolume](vscode-file://vscode-app/c:/Users/danie/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html) object (val, working, capped)
[standardSpeedRate](vscode-file://vscode-app/c:/Users/danie/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html) object
[highSpeedVolume](vscode-file://vscode-app/c:/Users/danie/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html) and [highSpeedRate](vscode-file://vscode-app/c:/Users/danie/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html) (for severe/high-speed regimes)
[maintenance](vscode-file://vscode-app/c:/Users/danie/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html) object:
[volume](vscode-file://vscode-app/c:/Users/danie/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html) object (daily maintenance mL)
[rate](vscode-file://vscode-app/c:/Users/danie/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html) object (mL/hour)
[bagSpeeds](vscode-file://vscode-app/c:/Users/danie/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html) object:
for [standard](vscode-file://vscode-app/c:/Users/danie/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html) severity: [standardSpeed](vscode-file://vscode-app/c:/Users/danie/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html), [standardSpeedDrops](vscode-file://vscode-app/c:/Users/danie/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html), [halfStandardSpeed](vscode-file://vscode-app/c:/Users/danie/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html), etc.
for [severe](vscode-file://vscode-app/c:/Users/danie/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html) severity: [highSpeed](vscode-file://vscode-app/c:/Users/danie/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html), [highSpeedDrops](vscode-file://vscode-app/c:/Users/danie/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html), [halfHighSpeed](vscode-file://vscode-app/c:/Users/danie/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html), etc.
each contains [val](vscode-file://vscode-app/c:/Users/danie/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html) and [working](vscode-file://vscode-app/c:/Users/danie/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html) (and drop rates when applicable)
[insulinRate](vscode-file://vscode-app/c:/Users/danie/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html) object ([val](vscode-file://vscode-app/c:/Users/danie/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html), [working](vscode-file://vscode-app/c:/Users/danie/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html), capped depending on age/weight)
[insulinDose](vscode-file://vscode-app/c:/Users/danie/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html) object ([val](vscode-file://vscode-app/c:/Users/danie/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html), [working](vscode-file://vscode-app/c:/Users/danie/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html), capped and rounded rules for IM dosing)
[errors](vscode-file://vscode-app/c:/Users/danie/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html) array — empty on success; populated when calculation-level issues occur
Error responses:

Validation error: HTTP 400 with [{ errors: [...] }](vscode-file://vscode-app/c:/Users/danie/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html) (as returned by [express-validator](vscode-file://vscode-app/c:/Users/danie/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html) middleware).
Calculation/processing error: HTTP 400 or 500 with descriptive error logged by [modules/handleError](vscode-file://vscode-app/c:/Users/danie/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html).
Important behaviour:

After validation and calculation, sensitive patient variables are encrypted before insertion.
A unique [auditID](vscode-file://vscode-app/c:/Users/danie/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html) is generated (see [modules/generateAuditID](vscode-file://vscode-app/c:/Users/danie/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html)) and used to identify audit rows inserted by modules/insertData.
GET /decrypt
Query parameter: [decryptID](vscode-file://vscode-app/c:/Users/danie/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html) (string)
Used to trigger server-side decryption of stored data (module [modules/decrypt](vscode-file://vscode-app/c:/Users/danie/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html)). Returns JSON confirming the decrypt run (used for admin/maintenance).
Catch-all
Any undefined route returns HTTP 400 with "Incorrect API route".
Testing
The API is tested using the Postman collection / test data in [tests.json](vscode-file://vscode-app/c:/Users/danie/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html). Import that file into Postman (File → Import) or use it as a collection to run the example requests against your running server or the hosted API.
The calculate route is covered extensively in the collection (see entries referencing /calculate).
Example: import steps

Open Postman → File → Import → choose repository [tests.json](http://_vscodecontentref_/89).
Run the collection against https://dev-api.msf.dka-calculator.co.uk/ or your local server (adjust base URL if needed).
Implementation notes & files of interest
Route and server setup: [index.js](vscode-file://vscode-app/c:/Users/danie/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html)
Validation rules: [validate.js](vscode-file://vscode-app/c:/Users/danie/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html)
Clinical calculations: [calculateVariables.js](vscode-file://vscode-app/c:/Users/danie/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html)
Database insertion: [insertData.js](vscode-file://vscode-app/c:/Users/danie/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html)
Audit ID generation: [generateAuditID.js](vscode-file://vscode-app/c:/Users/danie/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html)
Encryption/decryption: [encrypt.js](vscode-file://vscode-app/c:/Users/danie/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html), [decrypt.js](vscode-file://vscode-app/c:/Users/danie/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html)
Test collection: [tests.json](vscode-file://vscode-app/c:/Users/danie/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html)
Configuration and caps/thresholds: [config.json](vscode-file://vscode-app/c:/Users/danie/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html)
Changelog & licensing
See the repository wiki changelog: [https://github.com/dan-leach/msf-diabetes-api/wiki/Changelog](vscode-file://vscode-app/c:/Users/danie/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html)
License: See [LICENSE](vscode-file://vscode-app/c:/Users/danie/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html) in repository root.