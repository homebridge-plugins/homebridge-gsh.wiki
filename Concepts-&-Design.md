This page explains how the *Homebridge Google Smart Home* plugin allows Google Assistant to control your devices.

# Concepts 

Consider the image below which shows the process flow for a request coming from Google Assistant. Unlike Apple HomeKit; Google Smart Home depends on a **"Developer Cloud"** on the internet to broker the connection to the end user's devices.

In the case of the *Homebridge Google Smart Home* plugin the **"Developer Cloud"** shown in the image below is provided by the `homebridge-gsh.iot.oz.nu` service which is owned and operated by the owner of the project. The **"Devices"** shown in the image below is your own local Homebridge instance running the `homebridge-gsh` plugin.

![image](https://user-images.githubusercontent.com/3979615/62210057-90811100-b3de-11e9-8888-3002e1ca9e0b.png)

# Design

The *Homebridge Google Smart Home* plugin provides several services to make the onboarding process as simple as possible:

* Authentication Provider
* Broker Service
* Google Action


![design](https://user-images.githubusercontent.com/3979615/62211304-74cb3a00-b3e1-11e9-84e6-bcf8061d2ec0.png)


### Authentication Provider

Google Smart Home actions need to be linked to your Google Home using OAuth2, to facilitate this, the project is using https://auth0.com to provide a reliable and secure way to connect users. Users are able to link their Google Accounts to their Homebridge instance by signing in with their Google or GitHub accounts.

### Broker Service

