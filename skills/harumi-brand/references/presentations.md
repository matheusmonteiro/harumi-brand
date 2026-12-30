# Harumi presentations

Version 1.5.0, updated 2026-12-30.

## Start from a deck

| Deck | Use it to | File |
| --- | --- | --- |
| Company introduction | Open a first meeting with one late delivery. The slides show what a planner has to decide and how Harumi compares the options. | `assets/presentations/company-introduction.pptx` |
| Commercial proposal | Ask the sponsor for approval. The scope, the dates, the fees and the next step each get a slide. | `assets/presentations/commercial-proposal.pptx` |
| Technical review | Go through a replay with the planning team. It covers the result, the method and the orders that are still late. | `assets/presentations/technical-review.pptx` |

## Edit the file

- Open the PPTX and add slides from its layouts. Do not rebuild the master or draw the logo again. The logo and the deck name live in the layouts, so change the name there if yours is different.
- Fill the title and the source line at the bottom. Delete a placeholder you leave empty. The slide number is a field on each slide. Copy it from a sample slide if your tool does not add it.
- Reuse a slide from the deck when it already has the table or columns you need, and replace all of its content. Space the columns again when their number changes.
- Keep a title on one line, with up to 34 characters at 42 pt and 28 on Result on Ivory. Covers and the Decision layouts take two lines of up to 28 characters. These limits leave room for a wider font. Two sample titles run longer and wrap without the brand fonts, so shorten yours instead of copying their length.
- The charts are in the technical review deck. Copy one from there or build a native bar chart like it: horizontal, starting at zero, no gridlines, the value at the end of each bar, Marine for the baseline and Oxide for the change. Bars and labels follow the data, but set the axis maximum again just above the largest value. A copied slide can share its chart and workbook with the original, so give each chart its own. Show up to five categories in a chart and split a longer series into two charts side by side on one slide, each half the width with its own heading and legend, on the same axis maximum. A single series is Oxide when it shows the change and Marine otherwise, and an agreed limit in the same series is a Marine bar with its own point color. Replace the sample values in the chart and in its workbook, then read both back. Highlight a table cell with bold Oxide on Shell.
- Use theme colors. Graphite, Pine and Shell have no slot in the theme, so take their values from the tokens. Small numbers are Sky on Marine and Sage on Evergreen.
- Delete every sample slide you did not use. Rewrite the speaker notes, the alt text and the file properties. No sample figure may remain.
- Speaker notes travel with the file. Put evidence and transitions there. A disputed value carries [to confirm] on the slide, and the reason for the doubt stays in the review note.

| Layout | Use it for |
| --- | --- |
| Cover with print | Opens a company deck. The print bleeds to the right. |
| Cover with picture | Opens a proposal. Leave room for a square print. |
| Result on Ivory | Opens a review with one result and up to three figures. |
| Headline on white | Tables, charts and three-column explanations. |
| Headline on Ivory | Timelines, schedules and tables that need a pause. |
| Picture and headline | One print on the left with a short list. |
| Decision on Evergreen | A problem to solve or the final request for approval. |
| Decision on Marine | The question the deck answers, or a review gate that asks for no approval yet. |
| Close with print | One invitation and one contact line. |

## Slide setup

Widescreen, 13⅓ × 7½ in, with 0.67 in clear on each side. Content starts below the title and ends above the source line. The sample slides already carry the right sizes, with larger titles on covers. Use these ranges for anything you add.

- **Title.** Newsreader, 40 to 56 pt.
- **Body.** Instrument Sans, 18 to 24 pt.
- **Table.** Instrument Sans, 16 pt or larger.
- **Source.** Instrument Sans, 14.4 pt or larger.

- **Headline.** Write the result as a sentence. Set the phrase that carries the decision in bold.
- **Picture.** Use an approved print and crop around the action. Keep the logo and the headline on quiet paper.
- **Table.** Put the units in the header and align numbers right. Repeat the header when a table continues on another slide.
- **File.** Test the deck on the screen you will present from. Save the PPTX and the PDF under the same version.

## The three decks

### Company introduction

Open a first meeting with one late delivery. The slides show what a planner has to decide and how Harumi compares the options.

**Slides:** Cover; Problem; Approach; Timeline; Use cases; Close.

**Needs:** Prospect and industry; One real planning constraint; Audience, objective and duration; Approved logo and artwork.

Introduce Harumi to [prospect and industry] using [one real planning constraint]. Explain what the planner decides and what Harumi compares.

Start with six slides. Open with an industry print. Describe the disruption. Explain the method in three steps. Compare two feasible schedules on one time axis. Connect the example to the prospect’s operations. Invite the audience to bring one shift to a workshop. Mark fictional scenarios as illustrative. Keep each slide light enough for a live conversation.

### Commercial proposal

Ask the sponsor for approval. The scope, the dates, the fees and the next step each get a slide.

**Slides:** Cover; Approval request; Scope; Delivery plan; Investment; Next step.

**Needs:** Approved proposal, scope and pricing; Client and sponsor; Proposal ID, issue date and validity; Currency, taxes and payment terms.

Turn [approved proposal, scope, schedule and pricing] into a decision deck for [client and sponsor]. Keep proposal ID, issue date and validity visible.

Start with six slides. Cover the engagement, requested approval, deliverables and exclusions, milestones and owners, investment, then the next action. Show currency, taxes, invoice triggers and payment terms. Separate one-time and recurring fees. Reconcile the total to the approved proposal. Flag conflicting terms privately and leave them unresolved on the draft.

### Technical review

Go through a replay with the planning team. It covers the result, the method and the orders that are still late.

**Slides:** Readout; Method; Delivery; Setup; Exceptions; Review gate.

**Needs:** Baseline and new scenario; Dataset, period and units; Constraints and assumptions; Technical reviewers and decision owner.

Prepare a review of [baseline and new scenario] for [technical reviewers and decision owner]. Use [dataset, period, units, constraints and assumptions].

Start with six slides. Give the headline result. Explain fixed inputs and method. Compare two measures in separate charts. Reconcile exceptions in a table. Close with owners and the decision gate. State what is measured, simulated or projected. Do not extrapolate from a replay to a production guarantee. Put calculations and limitations in speaker notes.

For a longer request, keep the order of the closest deck and give each extra point its own slide. A technical review of ten slides can run from the result to the constraint, method, limits of the solver, two slides of results, the case that went worse, failure responses, access and owners, and the request. In a proposal, the evidence and its limits go after the request and before the scope. For a shorter one, merge the method into the notes.

## Rules for every deck

Build a widescreen 16:9 PowerPoint in US English. Use a decision-led headline on each slide, sentence case and selective bold. Write like an experienced planner. Use [audience], [meeting objective], [duration], [approved assets] and [source files]. Leave missing details in [brackets]. Never invent claims, customer names, fees or dates.

Use the supplied Harumi master. Otherwise create a 13⅓ × 7½ inch layout with 0.67 inch side margins. Use Newsreader 40–56 pt in Evergreen #112E27 for titles and Instrument Sans 18–24 pt in Charcoal #292C2B for body. Use at least 16 pt for table values. Choose white or Ivory #FAF8F2 backgrounds. Reserve deep Evergreen with Ivory type for a key decision. Keep woodblocks to covers and transitions. Use only approved logos and artwork.

Keep text, tables, shapes and charts editable. Use embedded chart data, direct labels and zero-based bars. Use Marine #233F56 for baseline and Oxide #99441F for comparison. Include units, period, source and data status. Check totals and distinguish percentage points from percent changes.

Add speaker notes with evidence and a transition for each slide. Move overflow to an appendix. Check for clipped content, missing fonts and unresolved fields. Deliver an editable .pptx and a PDF preview when supported. Otherwise give the full slide copy, notes, layout specifications and chart data. List outstanding questions separately.
