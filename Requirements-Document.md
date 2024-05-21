# Functional Requirements

1. The site will facilitate sandbox-like, free exploration of data.

    1. The site will allow users to select data from the database.

    2. The site will allow users to visualize desired data from the database.

        1. A user will be able to visualize the flow of energy from the primary stage to the last stage of an analysis in a Sankey diagram.

        2. A user will be able to visualize the RUVY matrices corresponding to their desired data.

    3. The site will allow users to download data from the database.

        1. A user will be able to download desired data in both Excel and CSV formats.

2. The design will be structured in such a way that the project can easily be migrated to a cloud provider at a later date.

3. The site will allow for users to authenticate and be authorized to interact with the IEA private data.

    1. The site and client will communicate within a secure connection.

# Non-functional Requirements

1. Performance:
    1. The site should load within <u>**1 second**</u> of a user accessing the website.

    2. The process from receiving a query to displaying data and visualizations should take no more than <u>**5 seconds**</u>.

    3. The system should handle concurrent access by multiple users without significant performance degradation.

2. Security:

    1. The time overhead incurred by requirements outlined in Functional Requirements 3 should not hinder the requirement outlined in Performance 1.1.

4. Usability:

    1. The web interface should be intuitive and easy to navigate.

    2. Provide comprehensive documentation and user guides.

5. Maintainability:

    1. The system should be easy to maintain and update.

    2. Code should be well-documented and follow best practices for readability and maintainability.

