## API

This page is for developers and describes the plugin's API for sending data to web services.

The API defines three endpoints:

* `GET /discovery`: Requests information from the server about its requirements and configuration. This allows the server to declare which endpoints it supports, to declare which events it is interested in receiving, to further filter those events based on RegEx pattern matching, and to define general parameters such as how often it would like to receive data and the size of event batches.
* `PUT /activities`: Sends aggregated and collated BGS and Thargoid War data for all activity by the user within the current tick.
* `POST /events`: Sends journal events from the E:D game journal. Events are primarily raw data directly from the journal, but are slightly enhanced by BGS-Tally with some additional useful fields.

The latest version of all three endpoints is [documented on Apicurio here](https://studio-ws.apicur.io/sharing/281a84ad-dca9-42da-a08b-84e4b9af1b7e).

The above documentation is always the very latest and may include as-yet unreleased features. Previous versions of the API are documented here:

* [v1.4.0](https://studio-ws.apicur.io/sharing/3164656a-eea9-4588-a9b9-e3f5f7ee66bc) - Implemented in BGS-Tally 3.6.0
* [v1.3.0](https://studio-ws.apicur.io/sharing/d352797e-c40e-4f91-bcd8-773a14f40fc0) - Implemented in BGS-Tally 3.3.0
* [v1.2.0](https://studio-ws.apicur.io/sharing/cc3753c2-6569-4d74-8448-8fb9363898ce) - Implemented in BGS-Tally 3.2.0
* [v1.1.0](https://studio-ws.apicur.io/sharing/c2adeddc-f874-42d3-b450-49bd59ed1a79) - Implemented in BGS-Tally 3.1.0
* [v1.0.0](https://studio-ws.apicur.io/sharing/f4cb0368-de53-44e2-9873-acf4a3a23ad4) - Implemented in BGS-Tally 3.0.0
