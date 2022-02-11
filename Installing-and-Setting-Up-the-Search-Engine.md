## Installation Instructions

You can install the required dependencies to run this project by running the following command:

    pip install -r requirements.txt

You may encounter errors when setting up the project that ask you to install nltk or spacy models.

Please read these errors individually and install the packages according to the instructions in the error message.

Documentation on exactly what to install will follow in the future.

### Configuration

Please create a `config.py` file in the root directory of this project before running the application for the first time.

The config.py file should contain the following variables:

    import os

    HEADERS = {
        "User-agent": "indieweb-search",
        "Accept": "text/html, application/xhtml+xml, text/xml, */*" # used for content negotiation
    }

    ROOT_DIRECTORY = os.path.dirname(os.path.abspath("__init__.py"))

    SECRET_KEY = os.urandom(24)

    ELASTICSEARCH_PASSWORD = "YOUR_ELASTICSEARCH_PASSWORD"

    ELASTICSEARCH_API_TOKEN = "YOUR_ELASTICSEARCH_API_TOKEN"

    MYSQL_DB_USER = "YOUR_MYSQL_DB_USERNAME"

    MYSQL_DB_PASSWORD = "YOUR_MYSQL_DB_PASSWORD"

The official indieweb-search engine uses indieweb-search as the user agent. Please choose another user agent if you use this crawler.

## Running the Web Application

To run the web application, execute these commands:

    flask seed build-tables
    python3 wsgi.py

You will not be able to perform a search query on the web application without having a server running the `elasticsearch_server.py` that has some indexed files.

## Running the Elasticsearch Application

This project uses Elasticsearch for indexing content. To make use of the Elasticsearch back-end server provided by this project -- which is integrated into many of the ingestion and helper scripts -- please install Elasticsearch and run the `elasticsearch_server.py` file as a web server.

You should have a copy of your `config.py` file in the root directory of your Elasticsearch web server. This is important because the Elasticsearch web server provided by this application relies on many of the same configuration values in the `config.py` file that the main application uses.

You will also need MySQL installed on the same server you use to run your Elasticsearch web server.

With MySQL and Elasticsearch installed, run the following command on your Elasticsearch web server:

    python3 seed.py

This command will seed the MySQL database with the tables you need to run the web server.

Now you are ready to run the `elasticsearch_server.py` script:

    python3 elasticsearch_server.py