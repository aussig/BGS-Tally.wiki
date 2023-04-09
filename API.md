## API

This page is for developers and describes the plugin's API for sending data to web services.

The API defines three endpoints:

* `GET /discovery`: Requests information from the server about its requirements and configuration. This allows the server to declare which endpoints it supports, to declare which events it is interested in receiving, to further filter those events based on RegEx pattern matching, and to define general parameters such as how often it would like to receive data and the size of event batches.
* `PUT /activities`: Sends aggregated and collated BGS and Thargoid War data for all activity by the user within the current tick.
* `POST /events`: Sends journal events from the E:D game journal. Events are primarily raw data directly from the journal, but are slightly enhanced by BGS-Tally with some additional useful fields.

All three endpoints are [documented on Apicurio here](https://studio-ws.apicur.io/sharing/281a84ad-dca9-42da-a08b-84e4b9af1b7e).
