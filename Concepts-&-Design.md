This page explains how the *Homebridge Google Smart Home* plugin allows Google Assistant to control your devices.

# Concepts 

Consider the image below which shows the process flow for a request coming from Google Assistant. Unlike Apple HomeKit; Google Smart Home depends on a **"Developer Cloud"** on the internet to broker the connection to the end user's devices.

In the case of the *Homebridge Google Smart Home* plugin the **"Developer Cloud"** shown in the image below is provided by the `homebridge-gsh.iot.oz.nu` service which is owned and operated by the owner of the project. The **"Devices"** shown in the image below is your own local Homebridge instance running the `homebridge-gsh` plugin.

![image](https://user-images.githubusercontent.com/3979615/62210057-90811100-b3de-11e9-8888-3002e1ca9e0b.png)

# Design

The *Homebridge Google Smart Home* plugin provides several services to make the onboarding process as simple as possible:

* [Authentication Provider](#authentication-provider)
* [Broker Service](#broker-service)
* [Google Smart Home Action](#google-smart-home-action)

![design](https://user-images.githubusercontent.com/3979615/62211304-74cb3a00-b3e1-11e9-84e6-bcf8061d2ec0.png)

## Authentication Provider

Google Smart Home actions need to be linked to your Google Home using OAuth2, to facilitate this, the project is using https://auth0.com to provide a reliable and secure way to connect users. Users are able to link their Google Accounts to their Homebridge instance by signing in with their Google or GitHub accounts.

## Broker Service

The Broker Service is what facilitates secure communication between your Homebridge instance the Google Smart Home. Your Homebridge instance running the `homebridge-gsh` plugin securely connects to the broker, `homebridge-gsh.iot.oz.nu`, via an encrypted TLS [WebSocket](https://en.wikipedia.org/wiki/WebSocket) connection.

When the Google Assistant wants to make a request, for example, to turn on the lights, several things happen very quickly:

1. Google will send a HTTPS POST request to the broker service.
2. The broker will then verify the request and send it to the intended user via their established WebSocket connection.
3. Once your Homebridge instance has turned on the lights, `homebridge-gsh` will send a message back the broker via the WebSocket connection with the result of the action.
4. The broker will respond to the HTTPS POST request with the results.

Depending on your geographical location, this all happens in 100-300ms.

The `homebridge-gsh.iot.oz.nu` broker server is currently hosted by AWS in `us-west-2` region. The server side code is included in this projects repository.

## Google Smart Home Action

The Google Smart Home Action is published in the Google Assistant library and allows you to connect your Google Home to Homebridge. For further information please see the following reference material:

* [Developers - Google Smart Home Actions](https://developers.google.com/actions/smarthome/)
* [Developers - Smart Home Intents](https://developers.google.com/actions/smarthome/concepts/intents)