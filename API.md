This page is for developers and describes BGS-Tally's API for sending data to and receiving data from web services.

The API defines the following endpoints, but servers are only required to implement the `/discovery` endpoint:

* `GET /discovery`: Requests information from the server about its requirements and configuration. This allows the server to declare which endpoints it supports, to declare which events it is interested in receiving, to further filter those events based on RegEx pattern matching, and to define general parameters such as how often it would like to receive data and the size of event batches.
* `PUT /activities`: Sends aggregated and collated BGS and Thargoid War data for all activity by the user within the current tick.
* `POST /events`: Sends journal events from the E:D game journal. Events are primarily raw data directly from the journal, but are slightly enhanced by BGS-Tally with some additional useful fields. In addition, since API v1.6.0, BGS-Tally also generates a small number of synthetic events for in-game actions that do not have journal entries.
* `GET /objectives`: Requests the current objectives (missions) from the server.

The latest published version of the API is documented here:

* [v1.8.0](https://app.swaggerhub.com/apis-docs/bgstally/BGS-Tally/1.8.0) - Implemented in BGS-Tally 5.5.0

Earlier versions of the API are documented here:

* [v1.7.0](https://app.swaggerhub.com/apis-docs/bgstally/BGS-Tally/1.7.0) - Implemented in BGS-Tally 5.2.0
* [v1.6.0](https://app.swaggerhub.com/apis-docs/bgstally/BGS-Tally/1.6.0) - Implemented in BGS-Tally 5.0.0
* [v1.5.0](https://app.swaggerhub.com/apis-docs/bgstally/BGS-Tally/1.5.0) - Implemented in BGS-Tally 4.0.0
* [v1.4.0](https://app.swaggerhub.com/apis-docs/bgstally/BGS-Tally/1.4.0) - Implemented in BGS-Tally 3.6.0
* [v1.3.0](https://app.swaggerhub.com/apis-docs/bgstally/BGS-Tally/1.3.0) - Implemented in BGS-Tally 3.3.0
* [v1.2.0](https://app.swaggerhub.com/apis-docs/bgstally/BGS-Tally/1.2.0) - Implemented in BGS-Tally 3.2.0
* [v1.1.0](https://app.swaggerhub.com/apis-docs/bgstally/BGS-Tally/1.1.0) - Implemented in BGS-Tally 3.1.0
* [v1.0.0](https://app.swaggerhub.com/apis-docs/bgstally/BGS-Tally/1.0.0) - Implemented in BGS-Tally 3.0.0

> [!NOTE]
> Developers: The latest bleeding-edge version is [documented here](https://app.swaggerhub.com/apis/bgstally/BGS-Tally/latest), which is under development and subject to change and therefore may include as-yet unreleased features. Also, the OpenAPI YAML defining the API is published as a [separate GitHub project here](https://github.com/aussig/BGS-Tally-API), which is kept synchronised with API version releases from the Swagger project.