---
layout: page
title: Privacy policy
---

Last updated: 23 December 2026

Flow Catalogue ("the extension") is a Chrome extension that shows the Flows in your Salesforce org. This policy explains what data it uses and where that data goes. In short: your data stays in your browser and your own accounts. We run no servers and collect nothing.

## What the extension reads from Salesforce

When you open the extension, it uses the Salesforce session of the org you are already logged into. With that session it reads, from that org only: the list of Flows, their settings and the name of who last changed each one, your org's name, installed package names, and field labels. It never reads your records' data (such as Accounts or Cases) and never changes anything in your org. Your session is used only for these calls. It is not saved or sent anywhere else.

## What the extension saves

The extension saves the following in your browser's extension storage, on your computer only:

- tags, "Managed by" names and tag descriptions you add;
- AI summaries you ask for, and a list of which Flows call which (so "Called by" loads quickly);
- if you set up AI summaries: your AI provider, model and API key.

This data is not synced to your Google account and is not sent to us. Removing the extension deletes it. You can remove your AI key at any time in AI settings.

Chrome keeps extension storage on your computer without extra encryption. Other websites can't read it, but anyone with access to your computer account could. Remove your key in AI settings when you no longer need it.

## Optional AI summaries

AI summaries are off until you add your own API key for Claude (Anthropic), OpenAI or Gemini (Google). When you click to generate a summary, the extension sends that Flow's settings (such as its name, trigger, conditions and the fields it uses, but never your records) directly from your browser to the provider you chose, with your key. When you check a key, the extension asks that provider which models the key can use.

Your AI provider's own terms, privacy policy and charges apply to these requests. AI summaries can be wrong or incomplete, so check them before relying on them.

## What we collect

Nothing. The extension has no analytics, no tracking, no advertising and no accounts. We, the developers, never receive your Salesforce data, your session, your tags, your summaries or your API key.

## Sharing and sale

We don't sell or share any data, because we don't receive any. Data goes only to Salesforce (your own org) and, if you choose, your AI provider.

## Children

The extension is a work tool for Salesforce admins and is not directed at children.

## Changes

If this policy changes, we will update the date above and, for any significant change, say so in the extension's release notes.

## Contact

Questions: [plainkiteapps@gmail.com](mailto:plainkiteapps@gmail.com).

Flow Catalogue is an independent tool. It is not made, endorsed or supported by Salesforce. Salesforce is a trademark of Salesforce, Inc.
