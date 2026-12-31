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

<div>
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 720 324" width="720" height="324" style="max-width: 100%; height: auto;" role="img" aria-labelledby="api-flow-title" aria-describedby="api-flow-description">
  <title id="api-flow-title">How a partner app connects to OnePayroll</title>
  <desc id="api-flow-description">The partner app requests an access token from Microsoft Entra ID, then sends it with a request to OnePayroll in Business Central. The API returns a response to the app.</desc>
  <defs>
    <marker id="api-flow-request-arrow" viewBox="0 0 8 8" refX="7" refY="4" markerWidth="5" markerHeight="5" orient="auto">
      <path d="M0 0l8 4-8 4z" fill="#db0000"/>
    </marker>
    <marker id="api-flow-response-arrow" viewBox="0 0 8 8" refX="7" refY="4" markerWidth="5" markerHeight="5" orient="auto">
      <path d="M0 0l8 4-8 4z" fill="#5c6468"/>
    </marker>
  </defs>
  <rect x="1" y="1" width="718" height="322" rx="15" fill="#f6f7f8" stroke="#ddd"/>
  <path d="M25 24v21" stroke="#db0000" stroke-width="3" stroke-linecap="round"/>
  <g fill="#fff" stroke="#c6cbce">
    <rect x="24" y="119" width="190" height="96" rx="10"/>
    <rect x="485" y="62" width="211" height="88" rx="10"/>
    <rect x="485" y="173" width="211" height="127" rx="10" stroke="#db0000"/>
  </g>
  <g fill="none" stroke-width="2">
    <g stroke="#db0000" marker-end="url(#api-flow-request-arrow)">
      <path d="M214 137h22q8 0 8-8V99q0-8 8-8h231"/>
      <path d="M214 177h42q8 0 8 8v22q0 8 8 8h211"/>
    </g>
    <g stroke="#5c6468" stroke-dasharray="5 4" marker-end="url(#api-flow-response-arrow)">
      <path d="M485 128H276q-8 0-8 8v15q0 8-8 8h-44"/>
      <path d="M485 250H248q-8 0-8-8v-32q0-8-8-8h-16"/>
    </g>
  </g>
  <g font-family="system-ui, sans-serif" fill="#0b1215">
    <g font-weight="700">
      <text x="36" y="41" font-size="22">How the connection works</text>
      <g font-size="18">
        <text x="40" y="160">Partner app</text>
        <text x="503" y="100">Microsoft Entra ID</text>
        <text x="503" y="247">OnePayroll REST API</text>
      </g>
    </g>
    <g font-size="16" fill="#444">
      <text x="40" y="185">HR, time, reporting</text>
      <text x="503" y="125">Issues access tokens</text>
      <text x="503" y="274">Business Central</text>
    </g>
    <g text-anchor="middle" font-size="16" font-weight="600">
      <text x="369" y="81">1. Request a token</text>
      <text x="369" y="118">2. Receive the token</text>
      <text x="369" y="205">3. Send request with token</text>
      <text x="369" y="240">4. Receive the response</text>
    </g>
  </g>
  <!-- Compact OnePayroll mark from logo.svg. -->
  <svg x="503" y="189" width="36" height="38" viewBox="155.95 0 70.27 75.11" aria-hidden="true">
    <path fill="#0b1215" d="M185.17,50.87v24.24h-18.43v-25.65c.63-6.73,4.86-12.8,11.07-15.5,6.83-2.97,16.45-.9,23.88-1.52,6.46-.54,9.08-8.47,3.98-12.45-.78-.61-2.69-1.5-3.65-1.5h-13.2V.06c6.96.32,14.27-.93,20.96,1.37,7.4,2.55,13.7,9.1,15.94,16.6,4.72,15.81-6.32,31.48-22.54,32.84h-18.02Z"/>
    <path fill="#db0000" d="M185.34.06v28.64c-.6.47-1.6.19-2.39.27-5.46.57-10.69,3.38-14.3,7.45-.66.74-1.14,1.67-1.91,2.33v-19.84l-.25-.25h-10.54L166.58.06h18.76Z"/>
  </svg>
</svg>
</div>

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
