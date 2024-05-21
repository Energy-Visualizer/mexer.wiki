# Functional Requirements

1. The site will facilitate sandbox-like, free exploration of data.

    1. The site will allow users to form queries based on the various columns present in the PSUT data table which will be used to retrieve data from the database.

    2. The site will allow users to graphically visualize data that they recieve.

        1. A user will be able to visualize the flow of energy from the primary stage to the last stage of an analysis in a Sankey diagram.

        2. A user will be able to visualize the RUVY matrices corresponding to their desired data.

        3. A user will be able to create graphs of the following:

            * machine efficiencies

            * ECC stage efficiencies

            * product stage efficiencies

            * industry stage efficiencies

    3. The site will allow users to download data in both Excel and CSV formats.

2. The design will be structured in such a way that the project can easily be migrated to a cloud provider at a later date.

3. The site will allow for users to authenticate and be authorized to interact with the IEA proprietary data.

    1. The site and client will communicate within a secure connection.

4. The site will be able to interact with multiple data sets, each possibly within a separate database.

5. The site will function agnostic of any machines, energy carriers, or row & column names including if those attributes are changed or new entries are added to the data set.

6. The web interface will provide an mechanism easier than writing PostgreSQL scripts to make queries.

7. All functionality on the site will be easy to find and use will require only the technical skill of accessing the website. *?*

8. Any software used will provide enough external support that the project can be maintained and updated easily even between being handled by multiple, different teams.

# Performance Requirements

1. Performance:
    1. The site should load within **1.5 seconds** of a user accessing the website from the Calvin University campus.

    2. The process from receiving a query to displaying data and visualizations should take no more than **3 seconds**.

    3. The system should handle the concurrent accesses of up to **100 users** without going above the aforementioned time requirements.

2. Usability:

    1. Provide **1 page** of documentation in the repository's wiki designed to help users of the site understand the functionality provided and how to utilize it for features such as using the querying mechanism or using the IEA proprietary data. *ASK PROF*

3. Maintainability:

    1. Any functions present in the code base should be associated with at least **3 sentences** of comments that describe the function's:

        * parameter(s)

        * return value(s)

        * overall description