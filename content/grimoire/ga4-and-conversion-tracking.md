---
title: "If Your Marketing Doesn't Return Data, It Failed"
metaTitle: "GA4 Conversion Tracking: The Simple Setup"
slug: ga4-and-conversion-tracking
date: 2026-12-07
category: Analytics
draft: true
description: "Every campaign returns results and data. Skip the data and you paid for a result you can't repeat. GA4 in four boxes, one key event, and a report you'll read."
excerpt: "Marketing hands you two things, results and data, and the data is the half that tells you what to do next."
lead: "When you market, you get two things: results and data. If you aren't capturing the data, you wasted the money, even if something sold. You don't need all of GA4 to fix that. Learn four report areas, track one key event on your thank-you page, and schedule a report you'll actually read."
faq:
  - q: "What is the difference between a conversion and a key event in GA4?"
    a: >
      Nothing changed except the name inside Analytics. Google renamed GA4 conversions to key
      events in 2024, and existing conversions switched over on their own. Google Ads still uses
      the word conversion. If an old tutorial says "mark as conversion," look for "mark as key
      event" in Admin instead.
  - q: "How do I track a thank-you page as a conversion in GA4?"
    a: >
      Create a custom event that fires when a page_view happens on your thank-you page URL, then
      mark that event as a key event. Both steps live in GA4 Admin under Data display. It takes a
      few minutes and no developer. Test it by submitting your own form and checking the
      Realtime report.
  - q: "Which GA4 reports should a small business check?"
    a: >
      Four areas. Acquisition shows where visitors come from. Engagement shows what they do on the
      site. Monetization shows ecommerce revenue. Retention shows whether they come back. If your
      property doesn't show these, an Editor or Administrator can add the Life cycle collection
      from the report library.
  - q: "Do I need a heat map if I already have Google Analytics?"
    a: >
      Yes, if you want to know why a page underperforms. GA4 counts what people did. A heat map or
      session recording, from a tool like Microsoft Clarity or Hotjar, shows how they did it: where
      they stopped scrolling, what they clicked, where they gave up. Clarity is free.
  - q: "How often should I look at my marketing analytics?"
    a: >
      On a fixed schedule you don't have to remember. Have a report emailed to you weekly or
      monthly. A report that lands in your inbox gets read. A dashboard you have to go find
      gets skipped.
---

Every campaign you run pays out twice. Once in results, once in data. Most business owners collect the first and throw away the second.

That is backwards. Results tell you something happened. Data tells you what caused it, where it came from, and whether you can do it again. Without the data, a great month and a lucky month look identical. You can't pull the same lever twice if you never saw which lever it was.

My rule after 13 years of running campaigns: if your marketing doesn't return data, it failed. Even if it sold something.

## Why is the data more important than the result?

The data is the only part you can reuse. A sale is spent the moment it lands. The record of how that sale happened, which channel, which page, which ad, is what tells you where the next dollar goes.

Skip the tracking and every budget meeting turns into opinions. The person who talks loudest wins. Track it and the meeting gets short. This channel produced these actions at this cost. Do more of that.

Owners often run a campaign for three months, then ask whether it worked. Nobody can answer that after the fact. The answer had to be set up before the first click.

## What do you actually need from GA4?

Four boxes. That's the map. GA4 is a great tool and it is also a maze, so most people open it once, get lost, and never come back. Ignore everything except the four report areas in the Life cycle collection:

| Area | The question it answers |
|---|---|
| Acquisition | Where are people coming from? |
| Engagement | What do they do once they land? |
| Monetization | What did they buy? |
| Retention | Do they come back? |

Everything else is detail you can learn the day you need it.

One trap worth knowing: GA4 properties created after March 27, 2023 don't always show the Life cycle collection by default. If you open Reports and can't find Acquisition or Retention, it isn't broken. An Editor or Administrator can add the collection from the report library in a couple of clicks.

## How do you set up conversion tracking on a thank-you page?

Pick the page people only reach after doing the thing you want, then count every visit to it. That page is usually a thank-you or confirmation page after a form, a booking, or a purchase.

1. **Find your success page.** Submit your own form and copy the URL you land on.
2. **Create a custom event.** In GA4 Admin, under Data display, go to Events and click Create event. Set it to fire when the event is page_view and the page location contains your thank-you URL. Give it a plain name like lead_form_submit.
3. **Mark it as a key event.** Same Events screen, flip the "Mark as key event" toggle on your new event.
4. **Test it.** Submit the form again and watch the Realtime report for your event.

A note on the vocabulary. Google renamed GA4 "conversions" to "key events" in 2024. Old tutorials still say "mark as conversion." Same switch, new label. Google Ads still calls them conversions, so don't let the two words confuse you.

Don't take the shortcut of marking a broad event like every click as a key event. Then every link counts as a win and the number means nothing. Track the one action that pays the bills.

{{newsletter}}

## How do you make yourself actually look at the numbers?

Have the report come to you. The report that lands in your inbox gets read. The dashboard you have to go find doesn't.

Use a prebuilt reporting template, like a Looker Studio report pointed at your GA4 property, and schedule it to email you every week or every month. Keep it to the four boxes and your key events. A rough report you read every Monday beats a beautiful one nobody opens.

Look rarely. Act every time you do. If a report never changes a decision, cut it from the email.

## Why pair GA4 with a heat map?

Because numbers tell you what, and heat maps tell you why. GA4 can tell you that people leave your pricing page. It can't tell you they scrolled halfway, never saw the price, and gave up.

A heat map and session recordings show you exactly that. Microsoft Clarity is free and does both. Hotjar is the other common pick. My own site runs GA4 and Clarity side by side for this reason. One counts the leak. The other shows me where the pipe cracked.

Counting is what turns a fix into proof. One client page I worked on went from about 1.2% to 6.5% conversion off a single button change. That result exists only because the conversion was being counted. Without the count, it's a hunch.

## What should you do this week?

Answer one question about your last campaign: can you prove, in numbers, what it produced? If the answer is a shrug, you paid for results you can't repeat.

Fix it before you spend another dollar. Set up one key event on your most important thank-you page. Schedule one report to your inbox. Install a free heat map. That's an afternoon of work, and it turns every future campaign into something you can learn from.

This is the same discipline behind [picking one good channel](/grimoire/one-good-channel) and giving it a fair test. You can't call a test without a scoreboard. For the full sequence this fits into, start with [the Eight Dominoes](/eight-dominoes).

Put a counter on the door before you open it. Then never run anything you can't measure.
