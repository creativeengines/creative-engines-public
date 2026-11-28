---
title: "Brand DNA and offerings – the brand's foundation, look and AI visibility"
description: "How to read a brand's website into its Brand DNA and offerings in Creative Engines, edit the Overview page, set Launch Preferences and the Visual identity, export the overview as a PDF, and run the AI Visibility Audit with its competitor view."
status: Current
last_updated: 2026-11-28
audience: [users, buyers, partners, ai-assistants]
tags: [docs, brand-dna, overview, brand-extraction, launch-preferences, visual-identity, offerings, ai-visibility-audit, seo, geo, competitor-snapshot, market-intelligence]
---

# Brand DNA and offerings – the brand's foundation, look and AI visibility

## What this part is for

The Brand DNA is the brand's foundation: what it promises, what it values, how it speaks and where it stands against
the alternatives. The offerings are what it sells. Both are drafted from the brand's website and then corrected by you.
Everything downstream – segments, narratives, voices, content – starts from what is recorded here, so a senior
person's understanding of the brand stops living only in their head or a slide and becomes something every later step
reads.

The same Overview page holds the brand's look for its graphics and the AI Visibility Audit, which shows how visible
the brand is to AI assistants and in search, and which rivals they name instead.

**What it helps you decide.** What the brand promises and to whom; which products and services are separate offers;
which countries and languages the research runs for; and where the brand stands in AI answers against the rivals
buyers meet first.

## Where this is in the product

Brand DNA → **Overview** and Brand DNA → **Offers** (the page is titled **Offerings**).

## Extract Brand DNA from a website

**Where:** Brand DNA → Overview → the **Initialize Brand** block.

**Steps**

1. Type the brand's website address into the field (https://example.com) and click **Extract Brand DNA**. The address
   has to be a real domain; a subdomain is fine. The platform reads the pages under that domain.
2. The block reports the state: **Queued** while it waits for a slot, then **Crawling site, extracting brand data...**,
   then **Brand DNA extracted successfully**. When the site cannot be read – a domain that does not exist, a page that is not there – the block
   says why in words; any other failure reads **Extraction failed. Try again or fill manually.** The address is saved
   when you leave the field.

**What the platform does.** It reads the site and drafts the brand's foundational profile and its list of offerings.

**What you get back.** The **Brand DNA** block fills with **Unique Value Proposition**, **Core Values**, **Brand
Voice** and **Positioning Map**. The **Offerings** page fills with the products and services the site presents. The same run
fills the **Launch Preferences** (the audience's countries and languages) and, where it can, the colors and logo in
the **Visual identity**.

Running the extraction again reads the site anew: it rewrites the four Brand DNA fields and adds the offerings it
finds again. Make your hand edits after the last extraction, and to refresh one part, ask the chat instead.

## The Overview page

The Overview page is the brand's home. Its header shows the brand name; under it sits a row of counters – **Segments**,
**Mindsets**, **Offers**, **Narratives**, **Channels** – each a link to its page. Below are its blocks:

- **Initialize Brand** – the website address and the extraction button.
- **Launch Preferences** – **Geo – where the audience lives**, **Languages the audience speaks**, and **Preferred
  language** (the language of the platform's internal material for this brand; empty means the organization's
  language). **Derive from DNA** fills the first two again from the Brand DNA, for example after you edited it. These prefill the segment generation brief
  ([Segments and buyers](./segments-and-buyers.md)).
- **Brand DNA** – the four fields. Click a field, edit it, then **Save** or **Cancel**. Each field saves on its own.
- **AI Visibility Audit** – see below.
- **Visual identity** – see below.

**Fix and enrich it in the chat.** The extraction reads what the site says. When it merged two offers into one, split
one badly, or the site is out of date, ask a chat: *read the site again and split the offerings – the bean
subscription and the brewing workshops are separate offers*, or *use the documents I uploaded to enrich the Brand DNA
and the offerings*. The agent writes the changes into the records, and you correct any field by hand afterwards.

## Visual identity – the brand's look for its graphics

**Where:** Brand DNA → Overview → **Visual identity**.

The block holds the brand's look for its banners and carousels: **Colours** (name and hex), **Fonts**, **Logos**, the
visual guidelines and the **Image styles** (a named style, when to use it, and two or three reference pictures).

- **Fill gaps from site** reads the website again and fills only what is still empty. It shows **What would change**
  before you save.
- Edit anything by hand. A brand whose site uses an old logo uploads the current one here.

Check this block before the first banner, so the graphics made in the [Creative Studio](./creative-studio.md) look like
the brand's own.

## Export a Brand DNA overview (PDF)

Click **Overview to PDF** in the page header. When it is ready, **Download PDF** appears next to it. The PDF is a
shareable summary of the brand for a stakeholder or a client.

## The AI Visibility Audit

**Where:** Brand DNA → Overview → **AI Visibility Audit**.

**Steps**

1. The block needs the website address and a brand description (the Unique Value Proposition or the Core Values).
   Until both are there it reads **Add a website URL and brand description to enable AI Visibility Audit.**
2. Click **Run Audit**. While it runs, the block reads **Analyzing website, querying AI search engines, checking
   backlinks...**
3. When it is done, the block shows the audit date, a percentage score, and a summary line: how many AI answers named the
   brand out of all the answers (each question is asked of each assistant), the **Leader** – the competitor named most often by the
   assistants – with its count, how many pages were analyzed, and how many domains link to the brand.
4. Click **Details** to open the full result:
   - **Find – Can AI discover you?** A table of the questions the audit asked, with a mark per AI assistant saying
     whether the brand was named in the answer, the brand's position in Google for that question (or 50+), and whether
     an AI overview appeared.
   - **Read – Can AI cite your content?** **Avg words/page**, **Question H1s** (pages whose main heading is a
     question), **Factual density**, **Fresh pages**.
   - **Trust – Does AI trust your brand?** The competitor view: your brand on the first row, then up to three rival
     brands with their domain, the number of referring domains, the domain rank and a spam score.
5. Click **PDF** to download the audit as a branded report. The same competitor names and link figures are in it.

**What you get back.** A percentage score, the three sections, a named leader in AI-assistant mentions, a few rival
rows with their link authority, and a PDF. Each run replaces the previous result.

**How to use it.** The audit is a reading of where the brand stands today. The content work in the later pages is what
changes it: the narratives with search demand become articles and pages people search for, and the brand's own facts
give AI assistants something specific to cite.

## Manage offerings

**Where:** Brand DNA → **Offers**. The page is titled **Offerings**.

The table lists each offering with its type badge, **Description** and **Customer Benefits**; **Key Features** and
**Created** can be shown from the column picker. **New Offer** opens an empty card: fill it and click **Save**. Click a row to open the card:

- **Details** – Offering Name; Offering Type (Product, Service, Subscription or Event); Description.
- **Value** – Key Features, Customer Benefits.

On an existing offering, fields save one by one. **Active** and **Archive** switch the list; tick rows to archive
them in the active list, or to restore or delete them in the archive.

**Next.** Segments are researched against the active offerings, and narratives can be written from an offer
([Segments and buyers](./segments-and-buyers.md), [Narratives](./narratives.md)). The Functional Jobs view on the
Segments page shows which offers each job covers.

## Questions users ask

- *The brand has several sites or landing pages.* Extract from the main one, and upload the others as documents
  ([Brand Knowledge](./brand-knowledge.md)). The extraction reads one domain.
- *The brand has no website.* Create the brand, fill the Brand DNA fields by hand, and upload documents.
- *Can I correct what the extraction wrote?* Yes. Every field on the Overview and every offering is editable, and the
  edited text is what the platform reads from then on – until you run the extraction again, which rewrites the Brand
  DNA fields.
- *Can I choose which competitors the audit compares me with?* No. The audit picks the rivals it finds; the list is
  not editable.
- *Does the audit keep a history?* The Overview shows only the latest run. Each run's PDF is also saved under
  Documents, in the agent folder, so earlier reports stay there until you delete them.
- *Will my competitors get the same segments as I do?* Segments rest on what buyers say in public, so two brands in one
  niche can see overlapping buyer situations. What differs is the execution: the brand's own cases, voice, offers and
  the angles you choose to lead with.

## How it connects

The Brand DNA and the offerings are read by every later step: the segment research works from the active offerings
and the Launch Preferences; narratives are written from segments or offers; the official [Brand Voice](./brand-voices.md)
is drafted from what the brand already has; and the Visual identity gives the [Creative Studio](./creative-studio.md)
the brand's colors and logo.

## Public boundary

This page describes the Overview and Offerings pages as a user sees them. It does not publish how the site is read,
how the audit chooses its questions or rivals, how the score is computed, or which services the audit queries.

## See also

- [Documentation home](./README.md)
- [Getting started](./getting-started.md)
- [Brand Knowledge](./brand-knowledge.md)
- [Segments and buyers](./segments-and-buyers.md)
- [Be the answer AI gives](../concepts/be-the-answer-ai-gives.md)
- [Strategy-grounded content](../concepts/strategy-grounded-content.md)
