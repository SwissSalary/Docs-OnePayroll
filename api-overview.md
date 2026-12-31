---
title: API Overview
description: Learn what you can do with the OnePayroll REST API and what you need to connect a partner app.
sws.service: onepayroll
sws.topic: overview
_disableToc: true
_disableNextArticle: true
---

# OnePayroll REST API overview

OnePayroll runs in Microsoft Dynamics 365 Business Central. Its REST API lets HR, time tracking, and reporting apps exchange payroll data with OnePayroll, while OAuth 2.0 controls what those apps can access. Use this overview to understand how the connection works, then open the [API Reference](api-reference.md) to find the endpoints your integration needs.

## What is a REST API?

A REST API gives apps a standard way to exchange data over HTTP. For example, an app can use `GET` to read data or `PATCH` to update a record if the endpoint supports it. See [REST APIs in Business Central](https://learn.microsoft.com/en-us/dynamics365/business-central/dev-itpro/webservices/api-overview) for more background.

## System architecture

An app that runs on its own gets an access token from Microsoft Entra ID, then uses that token to call the OnePayroll API in Business Central.

![A partner app requests an access token from Microsoft Entra ID, sends it with a request to the OnePayroll API in Business Central, and receives a response.](images/onepayroll-api-architecture.svg)

## What is OAuth 2.0?

OAuth 2.0 lets an approved app access protected data without using anyone's Business Central password. Microsoft Entra ID issues a short-lived access token that the app sends with its requests. Business Central checks the token and enforces the app's permissions. See [Microsoft's introduction to OAuth](https://www.microsoft.com/en-us/security/business/security-101/what-is-oauth).

This video walks through the Microsoft Entra and Business Central setup using SwissSalary 365 as the example. For OnePayroll, use the [OnePayroll API Reference](api-reference.md) for endpoint URLs and work with your Business Central administrator to assign the permissions your app needs.

<iframe src="https://www.youtube-nocookie.com/embed/lFl9G1_cULk"
        title="Connect the SwissSalary API with OAuth 2.0: Microsoft Entra and Business Central setup"
        width="720" height="405"
        style="display: block; width: 100%; max-width: 720px; height: auto; aspect-ratio: 16 / 9; border: 0;"
        loading="lazy"
        referrerpolicy="strict-origin-when-cross-origin"
        allow="encrypted-media; picture-in-picture"
        allowfullscreen></iframe>

[Watch the OAuth 2.0 setup walkthrough on YouTube](https://www.youtube.com/watch?v=lFl9G1_cULk)

## Why use REST and OAuth together?

The REST API lets you automate a task like pulling payroll data into a reporting app, rather than exporting a file every time. OAuth lets you give that app only the access it needs. A reporting app, for example, can have permission to read data without permission to change it.

## What is OData?

[OData (Open Data Protocol)](https://www.odata.org/getting-started/basic-tutorial/) defines a common way to ask for specific data. For example, `$filter` narrows the records you get back, and `$select` limits the response to the fields you need.

## How is OData different from REST?

REST is an architectural style for designing APIs. OData builds on REST by specifying conventions such as how to filter or select data. They're not alternatives: a OnePayroll REST endpoint can use OData. Check the [API Reference](api-reference.md) to see which query options each endpoint supports.

## Before you connect

1. **Decide what to share.** Agree on which payroll data the app needs and whether it should only read it or also make changes. Use the [API Reference](api-reference.md) to choose an endpoint and version.
1. **Arrange access.** Work with your administrator to register the app in Microsoft Entra ID and give it only the permissions it needs in Business Central. Microsoft's [service-to-service setup guide](https://learn.microsoft.com/en-us/dynamics365/business-central/dev-itpro/administration/automation-apis-using-s2s-authentication) walks through setup and shows how to request and send the access token.
1. **Start in a sandbox.** Confirm the Business Central tenant, environment, and company if the endpoint requires one. Try a read request first to check that the app can access the expected data. See Microsoft's [guide to building the API URL](https://learn.microsoft.com/en-us/dynamics365/business-central/dev-itpro/webservices/api-endpoint-structure).
