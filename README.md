# Conversational AI lead qualification: is it worth the cost per lead, which CloseBot plan fits, and what to set up before launch (full plan table)

Conversational AI lead qualification pays for itself only when your deal size can absorb 90 seconds to 4 minutes of back-and-forth per lead. A form takes 20 seconds and captures only the fields you thought to ask about. If your average deal is small and your criteria are simple, a scored form is still the cheaper answer, and no amount of agent tooling changes that arithmetic.

What follows is the cost side of conversational AI lead qualification on CloseBot's published rates, which of its three plans fits a business versus an agency, and the setup decisions that decide whether your sales team trusts the output or quietly ignores it.

> **Quick pick:** in-house teams should start on the **Free plan** (100 messages a month included, $0.08 per message beyond that) to test the script against real leads, then move to **Business** once the message ceiling is what's limiting you. Agencies that resell should go straight to **Agency** at $0.012 per message with re-billing built in. 👉 [See the current CloseBot plan comparison](https://closebot.com/plans?fpr=li87)

## CloseBot's plans, side by side

CloseBot sells three plan families rather than a ladder of fixed tiers. Free and Business are metered by a monthly message ceiling; Agency is metered per message and built to be marked up and resold to clients.

| Plan | What's included | Price | Fits | Get it |
| --- | --- | --- | --- | --- |
| **Free** | 100 messages per month included; pay-as-you-go past the cap | $0 base; $0.08 per message over 100 | A small business testing one qualification flow at low volume | [Start on the Free plan](https://closebot.com/plans?fpr=li87) |
| **Business** | 500 messages included; ceiling can be raised monthly, and bulk pricing improves as it rises | Monthly fee scales with the ceiling you choose; overage billed at 2x the per-message rate, drawn from your wallet | In-house sales teams qualifying and booking inside their own CRM | [Check Business plan pricing](https://closebot.com/plans?fpr=li87) |
| **Agency** | Per-message billing you re-bill at your own markup; client wallets top up through your Stripe account; white-label client portal | $0.012 per message to you | Agencies selling done-for-you AI agent services | [See the Agency plan terms](https://closebot.com/plans?fpr=li87) |

Three things the table can't show. CloseBot does not publish one flat Business price on its plans page; the monthly fee depends on the message ceiling you pick, so the number you see at checkout is the one that applies to your volume. Every plan also requires your own Anthropic or OpenAI API key, with model token costs sitting outside the subscription. And the agency side of the plans page advertises white-label client portals, unlimited team seats, unlimited training uploads and up to 100k AI replies, which is what separates it from a business account rather than a bigger message bucket.

## What the per-message price leaves out

The message fee is the visible cost. Your real cost per qualified conversation has three parts, and only one of them appears on the pricing page.

CloseBot V2 requires you to bring your own API key for Anthropic or OpenAI. Message fees pay for CloseBot's orchestration, not the underlying model. Switch an agent to the Agent Node, where you add many tools and unlimited instruction size, and CloseBot bills token costs instead of segments, which means a single reply can consume several messages' worth of spend. Knowledge library storage is billed on the text size of what you upload, at roughly 1MB of text per 1,000 pages, so a few product PDFs are cheap and a video archive billed by transcript is not.

Run the arithmetic on the agency rate: $0.012 per message, a qualification exchange that runs eight questions plus follow-ups lands around a dozen replies, so the platform side of one conversation costs about 14 cents. Model tokens add a few cents more. The expensive part was never the message fee. It is the 90 seconds to 4 minutes of a prospect's attention per lead, against 20 seconds for a form, plus the weeks you spend writing rules before the first conversation happens.

Overage is where budgets slip. On Free, messages past the cap bill at $0.08 each, roughly six times the agency per-message rate. On Business, overage bills at double your per-message rate out of a wallet, and CloseBot lets you enable wallet-based overage protection so a busy month doesn't quietly double your bill. One inconsistency worth knowing before you set client pricing: the plans page lists the agency rate at $0.012 per message, while CloseBot's help documentation still shows $0.006. Confirm the current rate at checkout before you commit to a markup.

👉 [Check the Free plan's 100-message ceiling against your monthly lead volume](https://closebot.com/plans?fpr=li87)

## How one qualification round actually runs

A working flow has six moves, and skipping any of them is what produces the "the bot books rubbish meetings" complaint.

1. **Recognise the enquiry.** Identify the stated goal and whether this flow applies at all.
2. **Collect the minimum.** Ask only questions whose answers change routing or the next step.
3. **Clarify ambiguity.** Confirm important details instead of guessing from half a sentence.
4. **Apply visible rules.** Match explicit answers against criteria the business owns and can show.
5. **Complete the next step.** Book, assign, create a record, or hand over a useful resource.
6. **Preserve context.** Pass the conversation, the answers and the routing reason to whoever picks it up.

Here is the shape of a conversation that qualifies without interrogating. It's an illustration of the structure, not a transcript from any product:

> **Agent:** What made you reach out today?
> **Lead:** We're looking at scheduling software. Our front desk spends half the day on the phone.
> **Agent:** How many locations and front desk staff?
> **Lead:** Three clinics, about eight people.
> **Agent:** What are you using to book appointments now?
> **Lead:** A shared spreadsheet, honestly.
> **Agent:** When would you like something in place?
> **Lead:** Before the new year if we can.
> **Agent:** Will anyone else be part of the decision?
> **Lead:** Our operations manager, Priya.
> **Agent:** That fits what our team handles. I can book a call so you and Priya can both see it. Tuesday at 10 or Wednesday at 2?

Six questions produced team size, current setup, timeline and a second stakeholder, and the prospect never filled a field. Note what didn't happen: no budget dropdown, no "how did you hear about us", no request for a work email before the second question.

## Where it beats a form, a button bot and an SDR

A form records only what you asked. A conversation records what the prospect volunteered: the objection they raised unprompted, the urgency in how they described the deadline, the fact that a colleague they didn't list is the actual blocker. A transcript with a verbatim quote pile compresses the 10 to 15 minute discovery call a rep would otherwise run.

First-generation chatbots broke on anything off-script. A prospect typing "40-person agency, need this quarter" hit a menu loop, because the bot was matching buttons, not reading a sentence. Conversational agents parse the whole reply and stop asking about team size.

Against a human SDR, the gain is consistency rather than charm. Every lead gets the same questions, every answer gets scored and logged, and the disqualification reason is recorded instead of living in someone's memory. The failure modes that make sales distrust the handoff are the same ones vendors now design against: no cherry-picking the obvious winners, no subjective standards drifting between reps, no unqualified lead passed to an account executive to be polite.

## The ACV test: does your deal size support this?

Plura's guidance is blunt and worth repeating: conversational qualification is worth the build cost when the purchase is considered, the ACV is high, or the cost of a bad lead is high. Form-based scoring is enough for transactional, low-ACV motions with simple, static criteria.

Put it in your own numbers. Take the loaded cost of a rep hour, the share of leads that are genuinely qualified, and the close rate on qualified ones. If a 4-minute conversation per lead, plus the setup weeks, plus your token spend, costs more than the expected margin from the incremental deals it surfaces, you have your answer. For a $200 self-serve product with three qualifying criteria, that math almost never works. For a $40k contract with six stakeholders, one extra qualified meeting a month covers the whole year.

There's a second cost that doesn't show up in any calculator: abandonment inside the conversation. Long qualification flows lose people partway through, exactly as long forms do. Track abandonment at each question and cut the ones that don't change a routing decision.

## How to read the vendor numbers

The performance figures circulating in this category are vendor-reported, self-selected and unaudited. Bland publishes a 70.5% transfer rate per conversation at Kin Insurance across 7,802 qualified leads, an 18.7% lift over human agents, and a 200% higher conversion rate than humans on qualification calls at MyPlanAdvocate. CapEngage reports a 94% BANT completion rate, sub-2-minute qualification, 70% less rep time on unqualified calls, and a commercial real estate client moving site-visit conversion from 14% to 46%.

Those numbers are real in the sense that the vendors published them. They are not benchmarks you can plan against, because they depend entirely on where the leads came from, how generous the qualification bar was, and whether "qualified" meant booked or merely not-rejected. The first-contact statistics get quoted even more loosely: a 47+ hour industry average for first contact, 100x higher connect odds within five minutes, a 391% conversion lift from a 60-second response. Treat all of it as directional.

Two figures in particular get merged and shouldn't be. One vendor's 68% abandonment applies to forms demanding budget and timeline dropdowns; another's roughly 70% applies to static demo forms. Different populations, different findings. Same for response speed: sub-2-second and sub-5-second claims come from different vendors with no shared measurement method. And a product latency figure like sub-200ms is not evidence against a third-party threshold of 800ms for "sounds unnatural" and 1,500ms for "conversation breaks" — one measures a product, the other describes a listener's tolerance.

## Six decisions to settle before you switch it on

**Write the qualification rules down first.** If your own reps disagree about what a qualified lead is, the agent will faithfully encode that disagreement. Pull your last 20 to 30 won deals, list what those buyers had in common, and turn each trait into one question and one rule.

**Put the disqualifiers first.** A lead that fails a hard requirement shouldn't answer six questions before being told no.

**Write the "no".** Decide the polite exit and the resource the agent offers someone who doesn't fit. A graceful close with a useful link costs less goodwill than silence.

**Agree the calendar routing.** Bookings land in whichever calendar you connect, and CloseBot's booking doesn't rotate meetings between reps on its own. Decide which calendar each lead type books into.

**Decide where the answers land.** Connect HubSpot or HighLevel before launch, since those are CloseBot's native integrations, and route everything else through your own automation rather than letting qualified leads pile up in a separate system.

**Name the person who reviews transcripts weekly.** Read a sample of conversations, especially the ones that ended in "not a fit", and tune the rules where the agent made a call your team wouldn't have.

Independent reviewers on G2 and SoftwareFinder describe the flow builder as the reason they stay, with granular control over what the agent does. They also describe setup as something you learn rather than switch on, and reporting as the weak spot: attributing bookings between the bot and the human team is the recurring complaint, alongside API changes in GoHighLevel breaking connections. One reviewer reports saving 2 to 3 hours a day on support conversations with about 2% of bot replies needing revision. Another saw a 4% booking rate on leads that had gone quiet for months.

## What the agent must never decide

The governance line is simpler than the compliance industry makes it sound. Ask only what changes routing, and explain why you're asking when the information is sensitive. Don't infer protected characteristics, and keep employment, credit, insurance and medical decisions out of a sales qualification flow entirely. Keep unknown answers visible rather than filling gaps with a guess. Let a rep override a routing decision and record the reason. Keep rules and agent versions auditable, and re-check the criteria on a fixed schedule as your ICP drifts.

Anything outbound is on you, not the platform: consent, calling hours and do-not-call rules in your market are the operator's responsibility. So is how the agent introduces itself, including whether it discloses that it's an AI, which depends on your brand and your regulators. Human handoff should trigger on commercial judgment, negotiation, unusual requests, strategic accounts, and any prospect who asks for a person.

## How to tell whether it's working

Conversation volume is the wrong metric, because it goes up when the agent is annoying people. Track these instead:

- Share of eligible enquiries that reach a confirmed next step
- Meetings booked and meetings actually attended
- Routes your sales team accepted versus corrected, and why
- Duplicate records and missing required fields
- Time from first enquiry to assigned owner
- Drop-off at each individual question
- Reasons logged for human review and disqualification

Add the two audit metrics almost nobody reports. False positives are leads the agent qualified and a rep rejected. False negatives are leads the agent disqualified that later closed anyway. Group both by campaign, source, language and agent version; the pattern tells you whether the problem is the rules, the traffic or the prompt.

## Which setup fits your situation

- **Website enquiries only, a few dozen a month, one person owning it:** Free plan. 100 messages covers roughly eight to ten real conversations once you count follow-ups, and $0.08 per message past the cap is a fine price for learning whether the script works.
- **In-house team qualifying and booking into HubSpot or HighLevel:** Business. The 500-message floor and raisable ceiling exist for exactly this shape, but watch the 2x overage rate and switch on wallet protection.
- **Agency reselling to clients:** Agency. At $0.012 per message, CloseBot's own calculator works from an average of $500 per client per month across 10 clients, and the white-label portal plus unlimited seats is what lets you bill that without building your own dashboard.

Two things to confirm before you pay. Whether you're supplying your own model key, because V2 requires it and your token bill is separate from the subscription. And how overage is charged on the plan you pick, since the difference between $0.08 a message and a 2x rate drawn from a wallet is the difference between a predictable bill and a surprising one.

👉 [Compare CloseBot's plans and pick your message ceiling](https://closebot.com/plans?fpr=li87)
