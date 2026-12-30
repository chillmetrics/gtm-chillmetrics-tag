# Chillmetrics Analytics for Google Tag Manager (web container)

Install [Chillmetrics](https://chillmetrics.co/en), the analytics solution by the Chillmetrics tracking and data agency, in your Google Tag Manager web container. It measures your traffic and conversions, works with your consent banner and follows the visitor's choice.

## 1. Install Chillmetrics (once)
Create a tag with the **Chillmetrics Analytics** template and paste your tag ID (`CM-XXXXXXXX`), shown in Chillmetrics.

- **Configuration and page views**: installs Chillmetrics and sends every page view. Recommended.
- **Configuration only**: installs Chillmetrics without sending page views.
- **Server GTM URL** (optional): also sends each event through your server container. Both copies keep the same ID and are counted once.

Trigger: **Initialization - All Pages**. If your consent banner sends an event, add it as a second trigger.

## 2. Send an event
Create a tag, choose **Event**, pick an event in the list or **Custom event**, then add your own trigger. Value, currency and ID appear only for the events that can use them.

## The Chillmetrics templates
- [Web tag](https://github.com/chillmetrics/gtm-chillmetrics-tag) (this one)
- [Server client](https://github.com/chillmetrics/gtm-chillmetrics-client)
- [Server tag](https://github.com/chillmetrics/gtm-chillmetrics-server-tag)

## About Chillmetrics
[Chillmetrics](https://chillmetrics.co/en) is a tracking, data and analytics agency based in Lille, France. We build reliable data collection, then turn it into dashboards, audiences and conversions. Chillmetrics is also our own analytics solution: traffic, conversions and attribution, on the web and from your server.

- [Tracking installation](https://chillmetrics.co/en/service/tracking-installation): web, app and server
- [Server-side tracking](https://chillmetrics.co/en/tracking-server-side)
- [Google Tag Manager](https://chillmetrics.co/en/service/tracking-installation/gtm-google-tag-manager)
- [Analytics audit](https://chillmetrics.co/en/service/analytics-audit) and [GDPR audit](https://chillmetrics.co/en/service/gdpr-audit)

Questions or a project? [Contact us on chillmetrics.co](https://chillmetrics.co/en).

## En français
Installez Chillmetrics, solution d'analytics, dans votre conteneur web Google Tag Manager : trafic et conversions, dans le respect du choix de consentement du visiteur.

[Chillmetrics](https://chillmetrics.co) est une agence tracking, data et analytics basée à Lille. Nous fiabilisons la collecte de vos données, puis nous les transformons en tableaux de bord, audiences et conversions. Chillmetrics est aussi notre solution d'analytics : trafic, conversions et attribution, sur le web et depuis votre serveur.

En savoir plus : [installation de tracking](https://chillmetrics.co/service/installation-tracking), [conteneur GTM et data layer](https://chillmetrics.co/service/installation-tracking/gtm-google-tag-manager), [audit analytics](https://chillmetrics.co/service/audit-analytics), [audit RGPD](https://chillmetrics.co/service/audit-rgpd).
