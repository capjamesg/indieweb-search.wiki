IndieWeb Search is divided into a few different folders. Each folder corresponds to a separate part of the searchengine.

Here is a list of all the folders in this project that are relevant to running this project:

- `crawler/`: This folder contains the modules that handle crawling web pages. The code in this folder is invoked by build_index.py in the main folder.
- `direct_answers/`: Code that handles direct answers to questions at the top of search results.
- `elasticsearch_server/`: The back-end code that runs the project Elasticsearch server. This server MUST be deployed on the same server on which your Elasticsearch cluster is running.
- `elasticsearch_helpers/`: Helper scripts used to interact with Elasticsearch. Most of these scripts relate to cleaning up the search index, deriving insights from the content in the index, and past experiments. The most used file in this folder is links.py which builds the project link index.
- `legacy/`: Code from the previous iteration of this project. Preserved just in case it is needed again in the future.
- `logs/`: Where all crawl logs are kept. This folder is not committed. You should create a logs folder before you run the crawler for the first time.
- `static/`: Static assets to be served by the front-end web application.
- `templates/`: HTML templates for the front-end of the web application.
- `search/`: Functions to process search queries.
- Main folder (root): This folder contains the main indexing file (build_index.py), the main search web server (main.py), and various configuration files.