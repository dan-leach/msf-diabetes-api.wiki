# MSF Diabetes Calculator API

A Express.js API calculating variables required for individualised versions of the **integrated care pathway for the management of children and young people under the age of 18 years with Diabetic Ketoacidosis** (2021) in line with [BSPED guidance](https://www.bsped.org.uk/clinical-resources/bsped-dka-guidelines/).

This API is designed to be used with MSF Diabetes Calculator Client, see repository <https://github.com/dan-leach/msf-diabetes>.

## API

The API is served from `https://api.msf.dka-calculator.co.uk/`. The various functions of the API include validating and performing calculations on the input variables, generating unique episode IDs, inserting audit variables into the SQL database and returning the calculations and episode IDs to the client.

The API is tested with each update. The testing schema can be found in `tests.json`. [Run tests via Postman here (TBC)]().

### API routes

TBC