# Project requirements

Developers should uphold all functional, design, and performance requirements.

## Functional requirements

1. The site will provide free, sandbox-like visualization and exportation of energy transfer data.
  - The site will be flexible in terms of query complexity. That is:
    - The user can visualize or download data from one region or many regions.
    - The user can specify which columns in the PSUT data table they would like to download or visualize.
    - The user interface design is minimalist but informative, with an emphasis on visual clarity and obvious function of interface elements. Information pop-ups must be provided when function is not obvious.
    - The user interface will not permit the input of queries which logically or deterministically fail (e.g. queries that *do* and *always will* export zero rows).
  - The site will export the queried data in CSV or XLSX format.
  - The site will graphically visualize queried data in a web interface, on user request:
    - The graphical interface prioritizes cleanliness and organization.
    - The graphical interface is interactive, allowing the user to pan, zoom, show and hide data, and hover graphical elements for detailed information.
    - The site generates Sankey diagrams to visualize the flow of energy from the primary stage to the last stage of an analysis.
    - The site generates visualizations of RUVY matrices corresponding to the queried data.
    - The site generates the following graphs:
      - Machine efficiencies
      - ECC-stage efficiencies
      - Product-stage efficiencies
      - Industry-stage efficiencies

2. The site is environment agnostic, such that it may be hosted on either a physical or cloud server.

3. The site will allow for users to authenticate and be authorized to interact with the IEA proprietary data.
  - The site will establish a secure connection with the client.

4. The site will be able to interact with multiple data sets, each possibly within separate databases on the same database management system.

5. The site will be responsive to any machines, energy carriers, or row and column names. It will adapt automatically when those attributes are changed or new entries are added to the data set.

6. The web query interface will be easier than making manual database queries.

7. The site should be no harder to use than any other website.

8. Any software dependencies used will provide enough external support that the project can be maintained and updated easily even between being handled by multiple, different teams.

## Design requirements

1. The Mexer website will be clear, lean, attractive, simple, and natural to use.
  - The function of a user interface element will be obvious just by looking at it. In this way, additional instructions for using an interface element should only be provided in extreme cases.
  - The site will be free of any excessive animations, bright colors, or oversized margins which distract the user or waste screen real estate.
  - The site will consistently use one sans-serif font.
  - The site will have a uniform, unobtrusive color scheme. The site will prioritize high-contrast interfaces with visual cues for interactive elements, avoiding transparency, solid-fill colors (except when appropriate for interactive elements), unexpected changes in size or position, and unnecessary dialog boxes.

2. The visualizer will be coherent: easy for the user to understand, interpret, and navigate.
  - Sankey diagrams will flow from the left side of the screen to the right.
  - Geometric or graphic elements will not occlude text.
  - Text will be black, or will contrast with any background colors. If absolutely necessary, text may be colored to match an associated graphic element of the diagram or chart.

## Performance requirements

1. Performance:
  - The site should load within **1.5 seconds** of a user accessing the website from the Calvin University campus.
  - The process from receiving a query to displaying data and visualizations should take no more than **3 seconds**.
  - The system should handle the concurrent accesses of up to **100 users** without going above the aforementioned time requirements.

2. Provide **1 page** of documentation on the website designed to help users of the site understand the website and what it provides.
  - Provide popups as needed across the website.

3. Any function present in the code base should be associated with at least **3 sentences** of comments that outline the function's...
  - parameter(s)
  - return value(s)
  - overall description
