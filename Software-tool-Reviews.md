### *Container Software tool Reviews*

1. [Panel](https://panel.holoviz.org/getting_started/index.html)

    1. Cost
- Panel is completely free and open source [see here.](https://github.com/holoviz/panel)

    2. Community and long-term support (maintainability)
-  While it has a supportive community as part of the [HoloViz](https://holoviz.org/community.html) ecosystem, it is not as large or as mature as some older frameworks. Panel [Version1.0.0](https://panel.holoviz.org/about/releases.html#version-1-0-0) released only a year ago which makes it relatively new.

    3. Flexibility of native tools (linear Algebra)

- Panel relies on other libraries like NumPy, SciPy, and Pandas for linear algebra operations

    4. Provides Sankey Diagrams and x-y line plots

-  It has excellent support for advanced visualizations through integration with libraries like Bokeh, [MatplotLib](https://panel.holoviz.org/reference/panes/Matplotlib.html), and [Plotly](https://panel.holoviz.org/reference/panes/Plotly.html). Example of sankey diagrams [with plotly](https://chart-studio.plotly.com/~alishobeiri/1591/plotly-sankey-diagrams/#/) and [with matPlotLib](https://stackoverflow.com/questions/70952944/matplotlib-is-it-possible-to-create-a-normal-sankey-chart)

    5. Performance (speed of software, concurrent users)
- [Perfomance](https://panel.holoviz.org/FAQ.html) of panel is limited by the underlying contents of the page. Panel's performance can be influenced by the complexity of the interactive elements and underlying computations.

    6. Ease of use and development speed
-  Panel simplifies development but integrating it with other frameworks can add complexity. Might not be as straightforward as  other software tools because For highly interactive and complex web applications, combining multiple frameworks (Panel, Flask/Django, SQLAlchemy) might require more development effort.

    7. Provides integrations with PostgreSQL
- it can be integrated with Flask or Django to connect to [PostgreSQL](https://github.com/holoviz/panel) databases​ 

    8. Provides authentication and authorization integrations
-  it supports basic and OAuth authentication, typically handled through integration with Flask or Django. [authentication](https://pypi.org/project/panel/) 
2. Django

    1. Cost

    2. Community and long-term support (maintainability)

    3. Flexibility of native tools (linear Algebra)

    4. Provides Sankey Diagrams and x-y line plots

    5. Performance (speed of software, concurrent users)

    6. Ease of use and development speed

    7. Provides integrations with PostgreSQL

    8. Provides authentication and authorization integrations


3. Flask

    1. Cost

- Flask is [free](https://python.plainenglish.io/what-is-python-flask-5e60f3f4a956) and open source

    2. Community and long-term support (maintainability)

- it has a large and active community, extensive documentation, and long-term support. It is widely used and has been around since 2010.

    3. Flexibility of native tools (linear Algebra)

While Flask does not natively support linear algebra operations, it is highly flexible and can integrate with a variety of [extensions](https://www.fullstackpython.com/flask.html) and libraries, such as NumPy and SciPy, for mathematical computations. [More](https://flask.palletsprojects.com/en/3.0.x/extensions/)

    4. Provides Sankey Diagrams and x-y line plots

- it doesn't provide visualization tools directly but can easily integrate with libraries like [Plotly](https://github.com/ewelchman/sankey_app) and Bokeh to create advanced visualizations.

    5. Performance (speed of software, concurrent users)

- Flask’s minimalistic design allows it to be fast. for high concurrency scenarios, additional setup might be required

    6. Ease of use and development speed

- is designed to be lightweight and easy to get started with. Flask's minimalistic approach provides the essentials for web development without enforcing a particular structure, allowing developers to add only the components they need

    7. Provides integrations with PostgreSQL
- support for PostgreSQL through [SQLAlchemy](https://flask-sqlalchemy.palletsprojects.com/en/3.1.x/)

    8. Provides authentication and authorization integrations

- it supports various authentication methods through extensions like [Flask-Security](https://flask-security-too.readthedocs.io/en/stable/), Flask-Login, and Flask-OAuthlib

*concer- parts of the things i read said that flask might need additional setup for a larger application.*

4. React

    1. Cost

    2. Community and long-term support (maintainability)

    3. Flexibility of native tools (linear Algebra)

    4. Provides Sankey Diagrams and x-y line plots

    5. Performance (speed of software, concurrent users)

    6. Ease of use and development speed

    7. Provides integrations with PostgreSQL

    8. Provides authentication and authorization integrations


5. Reflex

    1. Cost

    2. Community and long-term support (maintainability)

    3. Flexibility of native tools (linear Algebra)

    4. Provides Sankey Diagrams and x-y line plots

    5. Performance (speed of software, concurrent users)



    6. Ease of use and development speed

-It is a newer framework, and might have a steeper learning curve compared to more established frameworks

    7. Provides integrations with PostgreSQL

    8. Provides authentication and authorization integrations

6. Rust

    1. Cost

    2. Community and long-term support (maintainability)

    3. Flexibility of native tools (linear Algebra)

    4. Provides Sankey Diagrams and x-y line plots

    5. Performance (speed of software, concurrent users)

    6. Ease of use and development speed

    7. Provides integrations with PostgreSQL

    8. Provides authentication and authorization integrations

7. Shiny

    1. Cost

    2. Community and long-term support (maintainability)

    3. Flexibility of native tools (linear Algebra)

    4. Provides Sankey Diagrams and x-y line plots

    5. Performance (speed of software, concurrent users)

    6. Ease of use and development speed

    7. Provides integrations with PostgreSQL

    8. Provides authentication and authorization integrations


### *Web server Software tool Reviews*


1. Nginx

    1. Security

    2. Good Community support

    3. Easy to proxy to the container


2. Apache

    1. Security

    2. Good Community support

    3. Easy to proxy to the container
