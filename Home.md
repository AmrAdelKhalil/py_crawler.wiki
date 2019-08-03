# Welcome to the py_crawler wiki!
This is an introduction to this repository, You will find the [setup](https://github.com/AmrAdelKhalil/py_crawler/wiki/Intallation) section clarifying how it is going to make the project work, I used docker to make it easy to work.

- You will find the schema under the `migrations/versions` folder, This is responsible for the database's tables and how they are represented in the DB(attributes and so on), I used postgres while working with this project.

- I gathered some of the videos data to their corresponding attributes in the `videos` table, except the thumbnail and the origin-full size image, I made two attribute for each, one for the URL (on the internet) and one for the localized file path after I download it.

- There are `cron` jobs, one responsible for downloading thumbnail and full size image and the update the records and the other one for the whole videos to keep track of the data changes of the whole videos.

- The first one runs every 1 hour but the other one run every Sunday.

- I have separated the modules, So I decided to separate the APIs caller to a service called `importers/crawler.py`, the model itself under the `models` folder, the one responsible for persisting data under the `presistors`, and last the `services` which is a middle layer to manipulate the payload before asking the importers to request the request and return the proper data.