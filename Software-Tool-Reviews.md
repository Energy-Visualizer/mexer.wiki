### *Container Software tool Reviews*

1. [Panel](https://panel.holoviz.org/getting_started/index.html)

    1. Cost
- Panel is completely free and open source [see here.](https://github.com/holoviz/panel).

    2. Community and long-term support (maintainability)
-  While it has a supportive community as part of the [HoloViz](https://holoviz.org/community.html) ecosystem, it is not as large or as mature as some older frameworks. Panel [Version1.0.0](https://panel.holoviz.org/about/releases.html#version-1-0-0) released only a year ago which makes it relatively new.

    3. Flexibility of native tools (linear Algebra)

- Panel relies on other libraries like NumPy, SciPy, and Pandas for linear algebra operations.

    4. Provides Sankey Diagrams and x-y line plots

-  It has excellent support for advanced visualizations through integration with libraries like Bokeh, [MatplotLib](https://panel.holoviz.org/reference/panes/Matplotlib.html), and [Plotly](https://panel.holoviz.org/reference/panes/Plotly.html). Example of sankey diagrams [with plotly](https://chart-studio.plotly.com/~alishobeiri/1591/plotly-sankey-diagrams/#/) and [with matPlotLib](https://stackoverflow.com/questions/70952944/matplotlib-is-it-possible-to-create-a-normal-sankey-chart).

    5. Performance (speed of software, concurrent users)
- [Perfomance](https://panel.holoviz.org/FAQ.html) of panel is limited by the underlying contents of the page. Panel's performance can be influenced by the complexity of the interactive elements and underlying computations.

    6. Ease of use and development speed

-  Panel simplifies development but integrating it with other frameworks can add complexity. Might not be as straightforward as  other software tools because For highly interactive and complex web applications, combining multiple frameworks (Panel, Flask/Django, SQLAlchemy) might require more development effort.

    7. Provides integrations with PostgreSQL

- It can be integrated with Flask or Django to connect to [PostgreSQL](https://github.com/holoviz/panel) databases​. 

    8. Provides authentication and authorization integrations

- It supports basic and OAuth authentication, typically handled through integration with Flask or Django. [Authentication](https://pypi.org/project/panel/) 

2. [Django](https://www.djangoproject.com/)

    1. Cost

- Django is free and open source.

    2. Community and long-term support (maintainability)

- Django has been around for since 2005 and has grown a strong community and documentation around it. See [this article](https://medium.com/@simeon.emanuilov/is-django-still-relevant-in-2024-1e68d2b13408) for a report of relevancy. 

    3. Flexibility of native tools (linear Algebra)

- Django is built atop Python, so it has the tools of one of the world's largest languages and *near*-native access to linear algebra tools through the famous pandas library.

    4. Provides Sankey Diagrams and x-y line plots

- Being on top of Python gives access to plotting tools through plotly or similar libraries.

    5. Performance (speed of software, concurrent users)

- While Django's speed is often criticized, it should be okay for having to service a maximum of one-hundred users within our requirements. See [this website post](https://www.reddit.com/r/django/comments/hslur7/is_django_really_as_slow_as_everyone_plays_it_out/) for a community discussion of Django performance. Additionally, Django is actively adding support for performance speed ups, [such as asynchronous processing](https://medium.com/@simeon.emanuilov/is-django-still-relevant-in-2024-1e68d2b13408).

    6. Ease of use and development speed

- Django is in the often named fastest development language Python. It also offers easy markup language integrations for display computed information and having more control over the HTML given to a client.

    7. Provides integrations with PostgreSQL

- Django gives tools specific for interaction with a PostgreSQL database and has the ability to read database rows into python objects to more easily work with received data.

    8. Provides authentication and authorization integrations

- Django provides a simple decorator that can put desired functionality behind a sign in.

3. [Flask](https://flask.palletsprojects.com/en/3.0.x/)

    1. Cost

- Flask is [free](https://python.plainenglish.io/what-is-python-flask-5e60f3f4a956) and open source.

    2. Community and long-term support (maintainability)

- It has a large and active community, extensive documentation, and long-term support. It is widely used and has been around since 2010.

    3. Flexibility of native tools (linear Algebra)

- While Flask does not natively support linear algebra operations, it is highly flexible and can integrate with a variety of [extensions](https://www.fullstackpython.com/flask.html) and libraries, such as NumPy and SciPy, for mathematical computations. [More](https://flask.palletsprojects.com/en/3.0.x/extensions/)

    4. Provides Sankey Diagrams and x-y line plots

- I doesn't provide visualization tools directly but can easily integrate with libraries like [Plotly](https://github.com/ewelchman/sankey_app) and Bokeh to create advanced visualizations.

    5. Performance (speed of software, concurrent users)

- Flask’s minimalistic design allows it to be fast. for high concurrency scenarios, additional setup may be required.

    6. Ease of use and development speed

- Is designed to be lightweight and easy to get started with. Flask's minimalistic approach provides the essentials for web development without enforcing a particular structure, allowing developers to add only the components they need.

    7. Provides integrations with PostgreSQL
- Support for PostgreSQL through [SQLAlchemy](https://flask-sqlalchemy.palletsprojects.com/en/3.1.x/)

    8. Provides authentication and authorization integrations

- It supports various authentication methods through extensions like [Flask-Security](https://flask-security-too.readthedocs.io/en/stable/), Flask-Login, and Flask-OAuthlib.

*Concern- parts of the things I read said that flask might need additional setup for a larger application.*

4. [React](https://react.dev)

    1. Cost

- React is free and open source.

    2. Community and long-term support (maintainability)

- React is an industry standard technology and thus has a large community and thorough documentation.

    3. Flexibility of native tools (linear Algebra)

- A separate JavaScript library would have to be used to support linear algebra operations.

    4. Provides Sankey Diagrams and x-y line plots

- Other software libraries such as D3 will be needed to make plots. [Example](https://www.react-graph-gallery.com/sankey-diagram).

    5. Performance (speed of software, concurrent users)

- [React is quite fast](https://medium.com/@siddhesh.ss26/why-react-is-so-fast-7a8eaaa91c21), but is only a front end software, so server performance will be more heavy on a web server software, such as NodeJS.

    6. Ease of use and development speed

- React syntax is easy and development speed is fairly quick due to simply building components once and then reusing them, but there *will* have to be integration with many other tools which will all support React. 

    7. Provides integrations with PostgreSQL

- This would have to be done by the actual web server, like NodeJS. NodeJS, for example, has a library that can connect to PostgreSQL ([example](https://blog.logrocket.com/getting-started-postgres-react-app/#creating-react-application)).

    8. Provides authentication and authorization integrations

- React has the ability to authenticate and authorize. [See example](https://www.turing.com/kb/master-react-user-authentication#introduction-to-user-authentication-in-react).

5. [Reflex](https://reflex.dev/docs/getting-started/introduction/)

    1. Cost

- It is free and open-source.

    2. Community and long-term support (maintainability)

- As a newer [framework](https://pypi.org/project/reflex/), it has a smaller community and less historical support.     

    3. Flexibility of native tools (linear Algebra)

- [Flexibility](https://github.com/reflex-dev/reflex) in integrating with various tools and libraries. 

    4. Provides Sankey Diagrams and x-y line plots

- It can integrate with visualization libraries, but might require additional setup. *not enough information*

    5. Performance (speed of software, concurrent users)

- Reflex offers good performance, potentially leveraging [modern](https://pypi.org/project/reflex/) practices for efficient handling of tasks. However, real-world benchmarks and extensive usage data are limited due to its newer status.   

    6. Ease of use and development speed

- It is a newer framework, and might have a steeper learning curve compared to more established frameworks.

    7. Provides integrations with PostgreSQL

- It has good support for PostgreSQL through various libraries, but it might require more setup compared to frameworks with built-in ORM support.

    8. Provides authentication and authorization integrations

- Because it supports basic authentication methods, but might require additional setup and integration for more complex authentication and authorization mechanisms.

6. Rust ([Actix](https://actix.rs/))

    1. Cost

- Actix is free, open source libraries.

    2. Community and long-term support (maintainability)

- Actix is has documentation and community & corporate backing.

    3. Flexibility of native tools (linear Algebra)

- Rust provides choices for a linear algebra library and is a fairly large language, so the finding tools shouldn't be very difficult.

    4. Provides Sankey Diagrams and x-y line plots

- Rust shows some promise of visualization libraries from simply searching around, but those are not what it is typically known for. [Example code](https://github.com/LukeMiles49/sankey-rs/blob/main/tests/tax.rs) for a Sankey library looks less than quick to create.

    5. Performance (speed of software, concurrent users)

- Rust is very well known for its speed and performance. Actix also promises very [fast speeds](https://www.techempower.com/benchmarks/#section=data-r21&hw=ph&test=fortune).

    6. Ease of use and development speed

- It would be a new and unfamiliar language for both of us, but Actix seems to have fairly straight forward syntax. Rust itself is type safe, which, in some situations, could make debugging faster.

    7. Provides integrations with PostgreSQL

- Actix has functions for interacting with PostgreSQL. See [here](https://github.com/actix/examples/tree/master/databases/postgres). Database interaction can additionally be made easier with the [Diesel](https://github.com/diesel-rs/diesel) library. 

    8. Provides authentication and authorization integrations

- It seems like it could be a lot of work with less opportunity for integrations, but is possible. See [an example](https://auth0.com/blog/build-an-api-in-rust-with-jwt-authentication-using-actix-web/).

7. [Shiny](https://shiny.posit.co/)

    1. Cost

- Shiny is free and open source.

    2. Community and long-term support (maintainability)

- Shiny is an industry player and thus has a good documentation and a large community.

    3. Flexibility of native tools (linear Algebra)

- Shiny can be used with both R and Python, which will both have good tools for working with linear algebra and both are large languages with strong tools.

    4. Provides Sankey Diagrams and x-y line plots

- Shiny can leverage Python or R's industry standard visualization libraries (plotly and ggplot, respectively). [Here](https://plotly.com/python/sankey-diagram/) is Plotly's provided sankey diagrams for example.

    5. Performance (speed of software, concurrent users)

- Overall consensus from searches seems to be that Shiny's performance will be performant if "built in the right way", or will otherwise start to slow down, which adds a larger learning curve to the software.

    6. Ease of use and development speed

- Shiny is built to be a quick tool to put together a data displaying site, but, as mentioned, the larger and more intensive apps have to be built "in the right way" for good performance.

    7. Provides integrations with PostgreSQL

- Shiny Python and R have libraries that can be used to interact with PostgreSQL. Python, for instance, can use the [psycopg2](https://pypi.org/project/psycopg2/) library, which was used in [this example](https://www.appsilon.com/post/shiny-for-python-databases-mysql-postgres). The querying mechanisms seem to be "clunky" with these libraries.

    8. Provides authentication and authorization integrations

- This should be doable in Python or R, but even [this article](https://paolo-cozzi.medium.com/managing-shiny-authentication-with-django-1d3b307e8c73) (one of the first to appear on a Google search) simply uses Django to handle authentication and authorization.


### *Web server Software tool Reviews*


1. [Nginx](https://nginx.org/en/docs/)

    1. Security

- NGINX doesn’t support dynamic module loading, as the web server must compile them within the core software. offers various official and third-party modules to integrate within the core software. More about [this](https://www.hostinger.com/tutorials/nginx-vs-apache-what-to-use/#:~:text=Modules%20%E2%80%93%20Apache%20modules%20support%20dynamic,NGINX%20are%20secure%20and%20reliable.).

    2. Good Community support

- Offers a dictated support and has long term support.

    3. Easy to proxy to the container

- NGINX highlights Docker integration.

2. [Apache](https://httpd.apache.org/docs/)

    1. Security

- Apache supports dynamic module loading which might pose security risks.

    2. Good Community support

- Apache offers extensive documentation that covers various topics about the software and long-term support.

    3. Easy to proxy to the container
- Slightly more complex configuration for [proxying](https://www.redswitches.com/blog/apache-vs-nginx/#:~:text=Flexibility%3A%20Apache%20boasts%20dynamic%20module,modules%20need%20compilation%20for%20precision.).


*Nginx has better perofmance while Apache is more flexible*
