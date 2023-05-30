Welcome to the getting started guide for the PDK! We're going to walk through the development flow using an example application.

As a prerequisite, please ensure you've read the following pieces:
* [Building Like a G](https://github.com/Prosperity-Path/Wealth-Building-Content/blob/8a7296cc6830b79f75a250a85c1dcae90e09ec56/Building-Like-a-G.md)
* [Value-add Driven Testing and Development](https://github.com/Prosperity-Path/Wealth-Building-Content/blob/8a7296cc6830b79f75a250a85c1dcae90e09ec56/Value-add-Driven-Testing-and-Dev.md)

The PDK is just as much a paradigm as a toolkit, so it's important to understand the concepts behind the approach. That being said, we'll start with a conceptual examination of our demo app, [Peace Pal](https://github.com/Prosperity-Path/Peace-Pal). In the README of the demo app, you'll find the answers to the questions outlined in Value-add Driven Testing and Development. At their core, these questions ensure that, before you write a line of code, you truly understand the friction you're trying to reduce for your users and what actions are going to reduce it. 

Recall that the PDK is anchored in message exchange, so as we think about reducing friction for users, we should keep that context in mind. As an aid, the first step in developing an application with the PDK is populate a `JSON` file called `triggers.json` which provides structure around triggered actions according to the PDK's message passing patterns. Below is the `triggers.json` for Peace Pal. First, notice `appAddress`, which is the [Username portion](https://www.techwalla.com/articles/what-are-the-different-parts-of-an-email-address) of an email address, and essentially represents the name of your app to users (interacting via email messaging). Next, we have `triggers`, which contain objects for 4 core triggers: `first-message`, `reply`, `new-message`, and `schedule.`
```
{
    "appAddress": "peace.pal",
    "triggers":
    [
        {
            "testInput": "Hi- would like to try",
            "description": "initally asks user about what is going to be most valuable to them.",
            "trigger": "first-message"
        },
        {
            "testInput": "Im feeling frustrated that people dont understand my art",
            "description": "assesses new message from user",
            "trigger": "new-message"
        },
        {
            "testInput": "help",
            "description": "process a reply to an existing message",
            "trigger": "reply"
        },
        {
            "description": "runs process at scheduled time",
            "trigger": "schedule",
            "schedule": "0 8 * * *"
        }
    ]
}

```
You'll find that each trigger object's description contains a sentence about the intended friction-reducing functionality associated with the trigger. Other than schedule, there's a `testInput` for each trigger, which is an example message to be passed to your app to test that trigger. On the other hand, `schedule` is a unique case in that there's a [cron](https://crontab.cronhub.io/) schedule parameter to create schedule that triggers asynchronously. 

At any rate, the more thoughtful you are about populating your `triggers.json`, the smoother path you'll have to creating value with the PDK. Then, once you're happy with your `triggers.json` as a starting point, you can start to build out routes. The first route to build, is `GET '/'`, which has the purpose of serving the `triggers.json` file to the PDK and acting as a basic health check. Next, you'll create `POST` routes for each trigger. You can check out Peace Pal for examples in Python using `FastAPI`. Note that the schedule route is not strictly necessary, but can be helpful in many applications that use some type of daily (or any time) based trigger.

Once you have a baseline version of your routes and the logic behind them, you should make sure your server runs on `localhost:8080`, where `localhost` is the same host where you're running the PDK. Then, you can start the PDK, which will start polling your app's root endpoint(`/`) to ingest the data from `triggers.json`. The PDK will output the connectivity status.
![image](https://github.com/Prosperity-Path/PDK/assets/6632111/c8e60fce-b809-4e97-b171-635a9855a62f)

Now that the PDK is up, you can start to test your trigger routes. To do so, the PDK offers a `tests/:trigger` route. So to test `first-message` you would use 
```
curl http://localhost:3000/tests/first-message
```

which yields

![image](https://github.com/Prosperity-Path/PDK/assets/6632111/49b53528-4c56-484b-915a-8c884c2c0e5e)

As you can see, test route returns the `JSON` of a sent message according to your logic for that trigger. And so you now have the core flow down for developing and doing some basic testing according to the triggers we conceptualized earlier.
