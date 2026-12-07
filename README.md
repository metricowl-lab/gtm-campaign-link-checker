# Metric Owl Campaign Link Checker Tag

A Google Tag Manager custom template (tag, web container) by Metric Owl.

Catches badly tagged campaign links the day they go live, not months later when the reports don't add up. When a visitor lands from a link that breaks your naming convention, the tag pushes an event to the dataLayer that you can send to GA4.

Documentation and examples: https://www.metricowl.co.uk/gtm-templates#campaign-link-checker

## What it checks

- `missing_source`, `missing_medium`, `missing_campaign`: a UTM is missing, or an ad click ID (msclkid, ttclid, li_fat_id) arrived without UTMs
- `unknown_medium`: not a common medium, or not in your allowed list
- `not_lowercase`: capitals in source, medium, campaign or content, which split one campaign into several in GA4
- `spaces`: spaces in source, medium, campaign or content (search keywords in utm_term can have both, so it isn't checked for these). Tick "Campaign names are filled in by the ad platforms" when each platform fills the UTMs itself (`{{campaign.name}}` in Meta and so on): those names are the same every time, so these two aren't reported
- `campaign_format`: the campaign name has the wrong number of parts for your convention, or an empty part
- `personal_data`: an email address in a UTM, content, term and utm_id included. The value is sent as `(redacted)`, never the address. GA4 still receives the full page address, so also switch on GA4's data redaction for email addresses.

It also reports links the MMM Campaign Key variable had to correct, so they get fixed at source: `typo_source`, `typo_medium`, `swapped_source_medium`, `unfilled_placeholder`, `empty_value`, `param_case`, `utm_in_fragment`, `double_encoded`, `click_id_conflict`, `source_from_referrer`, `campaign_corrected` and `campaign_not_listed` (see that template's README for each). Unfilled placeholders and email addresses are caught in utm_content and utm_term as well.

Google Ads auto-tagging (gclid alone) is accepted by default, and `fbclid` alone is ignored: Facebook and Instagram add it to every link, posts as well as ads.

## What it sends

```js
dataLayer.push({
  event: 'campaign_link_problem',
  campaign_link_problem: 'not_lowercase,spaces',
  campaign_link_source: 'facebook',
  campaign_link_medium: 'paid_social',
  campaign_link_campaign: 'black_friday',
  campaign_link_click_id: ''
});
```

Values are shown cleaned (lowercase, underscores for spaces) and cut to 100 characters.

## Set up

1. Add the tag with a Page View trigger (All Pages). It does nothing on pages without campaign information.
2. Set "Parts in a campaign name" and the separator to match your convention.
3. Add a GA4 event tag, event name `campaign_link_problem`, triggered by a Custom Event trigger on `campaign_link_problem`, with the four `campaign_link_` values as event parameters.
4. In GA4, an exploration or a custom alert on that event lists every broken link with its source and campaign.

It uses the same rules as the [Metric Owl MMM Campaign Key variable](https://github.com/metricowl-lab/gtm-mmm-campaign-key), so the two agree on what a good link is.

## Install

From the Community Template Gallery: in Google Tag Manager, open Templates, then Search Gallery, and search for "Metric Owl Campaign Link Checker".

Or import `template.tpl` from this repository: Templates, New, then the menu at the top right of the Template Editor, Import.

## Support

Open an issue in this repository, or email the address on https://www.metricowl.co.uk.

> **Email notice:** the Metric Owl email address is for legitimate enquiries only, such as questions about this template. Unsolicited marketing emails will be reported.

## Licence

Apache License 2.0. Copyright 2026 Metric Owl Ltd.
