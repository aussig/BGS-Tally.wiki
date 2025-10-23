This page is for developers and describes BGS-Tally's API for sending data to and receiving data from web services.

The API defines the following endpoints, but servers are only required to implement the `/discovery` endpoint:

* `GET /discovery`: Requests information from the server about its requirements and configuration. This allows the server to declare which endpoints it supports, to declare which events it is interested in receiving, to further filter those events based on RegEx pattern matching, and to define general parameters such as how often it would like to receive data and the size of event batches.
* `PUT /activities`: Sends aggregated and collated BGS and Thargoid War data for all activity by the user within the current tick.
* `POST /events`: Sends journal events from the E:D game journal. Events are primarily raw data directly from the journal, but are slightly enhanced by BGS-Tally with some additional useful fields. In addition, since API v1.6.0, BGS-Tally also generates a small number of synthetic events for in-game actions that do not have journal entries.
* `GET /objectives`: Requests the current objectives (missions) from the server.

The latest published version of the API is documented here:

* [v1.7.0](https://studio-ws.apicur.io/sharing/290c8aa2-50df-42ae-9bde-0e180bfb4df2) - Implemented in BGS-Tally 5.2.0

Earlier versions of the API are documented here:

* [v1.6.0](https://studio-ws.apicur.io/sharing/4cc039a5-fcdf-4bdb-adb3-1cd4b78f70d8) - Implemented in BGS-Tally 5.0.0
* [v1.5.0](https://studio-ws.apicur.io/sharing/0f4472d2-d6b8-4718-8d38-205fc4539402) - Implemented in BGS-Tally 4.0.0
* [v1.4.0](https://studio-ws.apicur.io/sharing/3164656a-eea9-4588-a9b9-e3f5f7ee66bc) - Implemented in BGS-Tally 3.6.0
* [v1.3.0](https://studio-ws.apicur.io/sharing/d352797e-c40e-4f91-bcd8-773a14f40fc0) - Implemented in BGS-Tally 3.3.0
* [v1.2.0](https://studio-ws.apicur.io/sharing/cc3753c2-6569-4d74-8448-8fb9363898ce) - Implemented in BGS-Tally 3.2.0
* [v1.1.0](https://studio-ws.apicur.io/sharing/c2adeddc-f874-42d3-b450-49bd59ed1a79) - Implemented in BGS-Tally 3.1.0
* [v1.0.0](https://studio-ws.apicur.io/sharing/f4cb0368-de53-44e2-9873-acf4a3a23ad4) - Implemented in BGS-Tally 3.0.0

> [!NOTE]
> Developers: The latest bleeding-edge version is [documented here](https://studio-ws.apicur.io/sharing/281a84ad-dca9-42da-a08b-84e4b9af1b7e), which is under development and subject to change and therefore may include as-yet unreleased features. Also, the OpenAPI YAML defining the API is published as a [separate GitHub project here](https://github.com/aussig/BGS-Tally-API), which is kept synchronised with API version releases from the Apicurio project.