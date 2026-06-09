When a query "fails," the user receives an empty spreadsheet from their query. A query can fail in two scenarios:

1. There is currently no data available that satisfies the query. **There is currently no such data.**
2. Some query parameters are orthogonal, such that there could never be any data that satisfies the query. **There could never be such data.**

In either case, the user receives an empty spreadsheet (headers only) which may mislead the user into believing that the data exists but some error prevented it from being fetched.

Both situations should be addressed by updating the user interface and providing more informative feedback to the user. To address each scenario respectively:

1. When a query is coherent but no data exists for the query, the website informs the user that no data is available through a pop-up, instead of downloading an empty spreadsheet.
2. The user interface should never allow the user to *submit* parameter combinations which are incoherent.

**Example for 1:** Hypothetically, there exists no data from Finland for 2024, but the user requests it. The request is allowed to go through, but the website should respond by telling the user no data currently exists for their query.

**Example for 2:** The user is currently allowed to request "PSUT matrices" data filtered to the "eta_i" matrix; that matrix is not present in the data. (As part of another issue, this matrix exists in the database but is impossible to retrieve from the database tables currently exposed by Mexer.) The user interface should make a request for this matrix impossible.

# Plan

To address scenario 1, the server simply detects when it would send back an empty dataset (something it already does for the plotting portion of the website) and initiates a pop-up on the client instead of sending the user the empty spreadsheet.

The following SQL query addresses scenario 2, finding all matrices present in the PSUT table.

```sql
SELECT m.*
FROM "matname" m
WHERE EXISTS (
    SELECT 1
    FROM "PSUT" p
    WHERE p."matname" = m."matnameID"
);
```

The query runs almost instantly. Mexer will query and cache valid matrices for all user-available database tables. These data will be supplied to the user client when they open the visualizer. Using JavaScript, the matrix dropdown will be updated depending on which database table the user is targeting. **Important:** the visualizer does not requery the database as user selections change; it does not even talk to the server. The mapping of database tables to available matrices will be small enough (fewer bytes than a PNG image) that the UI can react instantly to the user's choices.

Currently, **only the matrix dropdown** appears to need this treatment.

# Currently used tables

Currently, Mexer only provides user access to two tables; these are "PSUTReAllChopAllDsAllGrAll" and "IEAData", and the latter is only used when the "IEAEWEB2022" dataset is selected.

The user should not be able to query for PSUT matrices from the IEAData database table.