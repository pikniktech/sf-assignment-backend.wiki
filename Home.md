**Please implement the following server side task:**

- Language requirement: Node.js
- Database requirement: MongoDB

1. **Create a Cron job(hourly) to grab the most popular videos(video id, name, views, desc, thumbnail) of Hong Kong for every hour from YouTube to Database.**

    Reference For getting the most popular video:
    https://www.googleapis.com/youtube/v3/videos?part=snippet&chart=mostPopular&regionCode=HK&maxResults=10&key=API_KEY

    [Read More](https://developers.google.com/youtube/v3/docs/videos/list)

2. **A restful API for getting the videos from Database by Date & Hour e.g.2016112510 or 2016112518**





