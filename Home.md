**Please implement the following server side task:**

- Language requirement: Node.js
- Database requirement: MongoDB

1. Create a **Cron job**(hourly, scheduled at 12pm, 1pm...etc) to grab the information from **most popular videos** of **Hong Kong** from YouTube.
Grab the following information (id, title, views, description, thumbnail) from the result, create a table and put all these information in the database.

    Reference For getting the most popular video:
    https://www.googleapis.com/youtube/v3/videos?part=snippet&chart=mostPopular&regionCode=HK&maxResults=10&key=[API_KEY]

    [Read More](https://developers.google.com/youtube/v3/docs/videos/list)

2. Create a **RESTful API** for getting the video information from the database, the Api should take **Date** and **Hour** as the parameters (format: yyyymmddhh, e.g. 2016112518 represents 18:00 on 25/11/2016) and give the corresponding result. Please also **design the proper JSON format** to be returned which included all the fields in the table.

**Documentations/Comments is required** to explain the structure of your design. Please also consider the proper way to implement such task. The performance and the technical design will both be examined in this interview task.




