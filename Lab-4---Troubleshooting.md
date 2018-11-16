# Task 1 - common errors

Let's start with a very common error. Run the following command in Console. What is the error returned? And how can you fix it?

    PUT test/_doc/
    {
        "test": "test"
    }

Run the following command. What is the error returned? And how can you fix it?

    GET test1/_doc/1

Run the following command. What is the error returned? And how can you fix it?

    GET blogs/_search
    {
        "query": {
            "match": {
            "title": "open source software",
            "minimum_should_match": 2
            }
        }
    }

Run the following command. What is the error returned? And how can you fix it?

    GET blogs/_search
    {"query":{"match":{"title":{"query":"open source software,"minimum_should_match":2}}}}


Run the following commands that index two documents and run a query. What is the error returned from the query? And how can you fix it?

    PUT test1/_doc/1
    {
        "date": "2017-09-10"
    }

    PUT test2/_doc/1
    {
        "date": "September 10, 2017"
    }

    GET test*/_search
    {
        "query": {
            "match": {
            "date": "September"
            }
        }
    }