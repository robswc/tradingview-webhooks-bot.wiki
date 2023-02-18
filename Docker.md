# TVWB, now with Docker!

To run tvwb with docker, you must first install docker and docker-compose.

[Docker Installation Guide](https://docs.docker.com/get-docker/)

[Docker Compose (might already be installed w/Docker)](https://docs.docker.com/compose/install/)

## Commands

There's two things to keep in mind.  Starting the app and entering the app for configuration.

#### Starting/Running the app

To simply start the app, do the following command:

```docker-compose run app start```

Dissecting this command, we have `docker-compose` which is the base command.  The `run` argument is saying to run a particular "service."  In our case, it is the `app` service, defined in `docker-compose.yml`.  The `start` is the `start` argument from the `tvwb.py` file.

To start the app detached (in the background) you can run:

```docker-compose run -d app start```

#### Entering/configuring the app

To configure or enter the app (as if you were doing it the "original" way) you can run the following command:

```docker-compose run app shell```

This command puts you into the `tvwb.py` shell.  This allows you to [create actions and events](https://github.com/robswc/tradingview-webhooks-bot/wiki#quickstart).

