Results pages from IndieWeb Search are programmatically accessible in two ways:

1. By using one of the search result feeds, as mentioned in the "Supported Feeds" section of this document.
2. By using the dedicated JSON API flags in the URL of a results page.

To find out more information about a result, including the raw text stored in the index that corresponds to the result, we recommend using the API.

## Supported Feeds

All IndieWeb Search results are marked up with a h-feed containing h-entry objects. This means you can subscribe to any search results page in a feed reader that can process h-feed. In addition, the following feed types are supported:

- [jf2 Feed](https://indieweb.org/jf2)
- [JSON Feed](https://www.jsonfeed.org)
- RSS Feed

### Feed API

You can also use the custom JSON API which contains more granular search information. The data in the JSON API is *not* JSON Feed data as per the [JSON Feed](https://www.jsonfeed.org) specification. Instead, the JSON API is a custom JSON object that contains more information than other forms of structured data allow.

To use the JSON API, append one of the two flags below to the end of a search result URL:

- `format=direct_serp_json`: Returns the featured snippet displayed in the search result. No more than one featured snippet will be returned.
- `format=results_page_json`: Returns all results displayed in the search result, excluding the featured snippet result.

Here is an example JSON API call:

    https://indieweb-search.jamesg.blog/results?query=what+is+a+web+crawler&format=results_page_json

This API call returns:

- category
- domain
- h1
- h2
- h3
- incoming_links (integer)
- length (whole document length)
- meta_description
- outgoing_links (integer)
- published_on (not always available)
- title
- url
- word_count (integer)

## Discovery APIs

IndieWeb Search has open APIs that implement the authorship discovery and post type discovery IndieWeb specifications. You can access these APIs to find the original author of a post and the type of a post, respectively/

### Post Type API

The post type API can be accessed by making the following API call:

    /api/post_type?url=URL

Where URL is equal to the URL whose post type you want to discover.

A successful API call will return a JSON object with the following properties:

    {
        "status": "success",
        "result": "post_type (i.e. 'like')"
    }

A failed API call will return the following response:

    {
        "status": "failed",
        "message": "An error message",
        "result: ""
    }

### Authorship Discovery API

The authorship discovery API returns a h-card for the author who wrote a post.

A successful API call will return:

    {
        "status": "success",
        "result": {
            "name": "Author Name",
            "url": "https://author.example.com",
            "photo": "https://author.example.com/photo.jpg",
            "summary": "Author summary",
            "h-card": {
                "name": "Author Name",
                "url": "https://author.example.com",
                "photo": "https://author.example.com/photo.jpg",
                "summary": "Author summary"
            }
        }
    }

A failed API call will return:

    {
        "status": "failed",
        "message": "An error message",
        "result": []
    }