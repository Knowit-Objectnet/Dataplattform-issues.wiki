Documentation for creating, understanding, and maintaining reports in Dataplattform.

<br><br>
## What is a "report"

A Dataplattform report is a stored SQL query string with an assigned endpoint to run and return the query result.<br>

<br><br>
## Where can i find existing reports

[dev.dataplattform.knowit.no](https://dev.dataplattform.knowit.no/) contains a Swagger UI that you can use to query reports.<br>
All existing reports can be found by querying [dev-api.dataplattform.knowit.no/data/report](https://dev-api.dataplattform.knowit.no/data/report) in the Swagger doc or with a GET request (and a valid accessToken).<br>
To make queries from the Swagger UI you must have a valid access token, which you can get by pressing the "Authorize" button.

<br><br>
## How can i create my own report

By using the Swagger UI, or by crafting your own, `POST` request to [/data/report](https://dev-api.dataplattform.knowit.no/data/report).<br>
Request structure:
```json
{
  "name": "string",
  "queryString": "string"
}
```

<br><br>
## Example | How can i create my own report

Define the report name and query string.
To find the relevant data for your report see the `Catalogue` requests avalible in the Swagger UI.
You can find the avalible databases and tables there.

```json
{
  "name": "myUniqueTestReport",
  "queryString": "select * from dev_database.employeeTable where age = '25'"
}
```