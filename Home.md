<table>
<tr>
<td>
<h1>Official Postmark Python SDK Wiki</h1>
</td>
<td align="right" valign="top">
<img src="postmark_python_sdk.png" width="200" alt="Postmark Python SDK">
</td>
</tr>
</table>

This wiki provides guides and examples for using the **postmark-python** library — a Python SDK for the [Postmark](https://postmarkapp.com) email delivery API. The library is async-first, with a synchronous wrapper available as of v0.3.0 for scripts, Flask apps, and other non-async contexts.

## Getting Started

- [Getting Started](Getting-Started) — Installation, setup, and your first email
- [Sync Client](Sync-Client) — Use the library without async/await (scripts, Flask, Jupyter)
- [Jupyter Notebooks](Jupyter-Notebooks) — Using the SDK in a notebook environment
- [Django Backend](Django-Backend) — Drop-in `EMAIL_BACKEND` for Django 4.2–6.1

## Sending Email

- [Email Sending](Email-Sending) — Simple sends, batch, bulk (and listing bulk requests), attachments, tracking, and custom headers
- [Templates](Templates) — Send with templates, manage templates

## Message Management

- [Messages](Messages) — Retrieve outbound and inbound messages
- [Bounces](Bounces) — Track and manage bounces
- [Suppressions](Suppressions) — Manage suppression lists
- [Trigger Inbound Rules](Trigger-Inbound-Rules) — Create and manage inbound rule triggers

## Configuration

- [Server](Server) — View and update your server's settings
- [Servers](Servers) — Manage multiple servers (account-level)
- [Message Streams](Message-Streams) — Create and manage message streams
- [Webhooks](Webhooks) — Configure, verify and monitor webhooks

## Account Management

- [Domains](Domains) — Manage sending domains
- [Sender Signatures](Sender-Signatures) — Manage sender email addresses
- [Data Removal](Data-Removal) — GDPR data removal requests

## Analytics

- [Stats](Stats) — Retrieve delivery, open, click, and bounce statistics

## Reference

- [Error Handling](Error-Handling) — Exception types and how to handle them
- [Upgrading to 0.5.0](Upgrading-to-0.5.0) — What changed, and what to check when you upgrade from 0.4.x
- [Postmark API Reference](https://postmarkapp.com/developer)
- [GitHub Repository](https://github.com/ActiveCampaign/postmark-python)
