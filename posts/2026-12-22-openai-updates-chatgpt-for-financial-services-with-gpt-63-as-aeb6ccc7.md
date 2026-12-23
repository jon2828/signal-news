---
title: OpenAI updates ChatGPT for Financial Services with GPT-6.3 Astra
date: 2026-12-22
topic: ai
story: gpt-6-3-astra
score: 7
candidate_id: aeb6ccc70b9b6bc6
sources: ["https://openai.com/index/chatgpt-financial-services-updates"]
triage_reason: "New frontier model release (GPT-6.3 Astra) with specific enterprise focus, significant for AI industry."
---

OpenAI is folding GPT-6.3 Astra, the model it released earlier this month, into ChatGPT for Financial Services, along with a rebuilt financial search index, company‑screening tools, and new data feeds from LSEG and Grata Intelligence.

## The headline number grades its own homework

OpenAI says it evaluated Astra on 56 internal investment‑banking tasks, giving each model all the information needed to finish the work so the test measured reasoning and judgment rather than retrieval. Astra averaged **50.9 %**, while Claude Fable 5.2 scored **46.8 %**, and OpenAI claims roughly **70 % lower cost per task**.

Two things are worth sitting with. First, this is an internal eval. OpenAI picked the tasks, supplied the inputs, and scored the results. That doesn't make the number fake, but it makes it marketing until someone outside the company replicates it. Second, 50.9 % means the model failed about half the assignments OpenAI itself chose. For a product aimed at people who price risk for a living, that second figure is the honest headline.

The external benchmarks are thinner. OpenAI says Astra scored higher with the new search index on **FrontierFinance** and on **Vals AI's Finance Agent v2.1** at all five reasoning‑effort levels it tested, but the announcement doesn't put absolute scores on either one.

## Search is the real product

The more convincing work, to me, is on search. OpenAI built a financial search index on the same infrastructure behind ChatGPT's web search, and its models now spend more time processing and summarizing financial documents before anyone queries them. Astra was also trained on tasks drawn from real financial transactions, learning to find and reconcile information scattered across filings.

OpenAI's own example is a good one. A company's annual report shows **$800 million** in debt coming due the following year. A footnote in a later quarterly filing reveals that **$500 million** of it has been refinanced, pushing the maturity out five years. Miss the footnote and you misread the company's near‑term risk. This is the unglamorous reading analysts actually do, and it's where a tool like this either earns its seat or doesn't.

## New tools, and a quiet email ask

The feature list is long. **Company Screeners** let an investor filter for, say, public software companies with revenue growth above 10 % and positive operating margins, then ask what's driving the growth, with citations to the underlying disclosures. **Earnings Calls & Live Events** jumps from a line in a transcript to that moment in the recording. The add‑ins for **Excel**, **Word**, and **PowerPoint** now share ChatGPT history, account memory, and suggested prompts, so research started in chat can continue in a valuation model or a client deck.

Then there's **Email with ChatGPT**. Forward a lender's original and revised term sheets, get a side‑by‑side comparison back in your inbox, with interest‑rate changes, fee changes, and borrowing‑limit changes highlighted. Useful, sure. It also means routing live deal documents through OpenAI's servers as a matter of habit, and I'd love to know how compliance teams at **Millennium** or **Cantor Fitzgerald**, both named as partners alongside **BBVA** and **Evercore**, feel about that. **a16z** is also listed as a partner.

## The data land grab

The bigger story is the data. **LSEG I/B/E/S** consensus estimates and **Grata Intelligence**'s private‑company data join a roster that already includes **Daloopa**, **PitchBook**, **LSEG News**, **Quartr**, **Crunchbase**, **Nasdaq**, **FMP**, and **Fiscal.ai**. That is a lot of financial plumbing inside one chatbot.

**My read:** this is OpenAI moving onto Bloomberg‑terminal turf, one partnership at a time. Whether the reasoning is good enough to trust with real money is a different question, and a 50.9 % on your own exam suggests a tool that drafts well but may need human oversight. As of now, no public evaluations have been released beyond OpenAI's partner firms, so performance on live deals remains unverified.

## Sources

- [OpenAI: The new ChatGPT for Financial Services gets smarter with GPT‑6.3 Astra](https://openai.com/index/chatgpt-financial-services-updates)
