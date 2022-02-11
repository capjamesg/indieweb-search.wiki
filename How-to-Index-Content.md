To index content, first add a site URL to the `crawl_queue.txt` file. Then, run this command:

    python3 build_index.py

All content will be saved to `results.json`. This means you can index without having your own Elasticsearch server running.

Your site URL will be removed from the `crawl_queue.txt` file after your site has been fully crawled.

All crawls are limited to 15,000 URLs. To change this limit, search for "15000" in the `build_index.py` file and change the value to the desired limit.

You can run the crawler in the background using this command:

    nohup python3 build_index.py &

Running the crawler in the background is only recommended once you have crawled at least one site and made sure you have not encountered any errors.

The files that relate to the crawler are in the `crawler` folder if you would like to look at how the crawler works.