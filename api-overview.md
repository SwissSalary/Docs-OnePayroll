---
title: API Overview
description: Connect a partner application to the OnePayroll REST API in Business Central using OAuth 2.0.
sws.service: onepayroll
sws.topic: overview
_disableToc: true
_disableNextArticle: true
---

# OnePayroll REST API overview

Connect HR, time tracking, or reporting applications directly to OnePayroll in Microsoft Dynamics 365 Business Central. Use the REST API to automate data exchange instead of moving files, and OAuth 2.0 to give each integration only the access it needs.

## REST API and OAuth 2.0

A REST API exposes resources over HTTP. For example, use `GET` to read data or `PATCH` to update it where the endpoint supports updates. See [REST APIs in Business Central](https://learn.microsoft.com/en-us/dynamics365/business-central/dev-itpro/webservices/api-overview).

OAuth 2.0 lets an application access protected resources using a short-lived token rather than a user's password. For unattended integrations, use the client credentials flow: Microsoft Entra ID issues the token to the application, and Business Central enforces the application's permissions. See [What is OAuth?](https://www.microsoft.com/en-us/security/business/security-101/what-is-oauth).

## Connect a partner application

![The partner application requests a token from Microsoft Entra ID, then uses it to call the OnePayroll REST API in Business Central. Business Central returns the response to the application.](images/onepayroll-api-architecture.svg)

1. Set up the Entra application and grant it the required permissions in Business Central. Follow Microsoft's [service-to-service setup guide](https://learn.microsoft.com/en-us/dynamics365/business-central/dev-itpro/administration/automation-apis-using-s2s-authentication).
1. Request a token from Microsoft Entra ID using the scope `https://api.businesscentral.dynamics.com/.default`.
1. Choose the endpoint and version in the [API Reference](api-reference.md). Build the URL with your Business Central tenant, environment, and company ID when required. Send the token in the `Authorization: Bearer <access_token>` header. See [API endpoint structure](https://learn.microsoft.com/en-us/dynamics365/business-central/dev-itpro/webservices/api-endpoint-structure).

## OData and REST

REST is an architectural style. [OData](https://www.odata.org/getting-started/basic-tutorial/) is a standard for working with data in REST APIs. They aren't alternatives: OnePayroll's REST endpoints can support OData query options such as `$filter` and `$select`. Start with the [API Reference](api-reference.md) to see which options the endpoint supports.
