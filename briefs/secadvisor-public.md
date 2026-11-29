# Mission: judge secadvisor.ai's public pages on a phone, as a buyer

You are a QA tester playing ONE persona (see personas.json). PLATFORM=web: the phone's
browser has https://secadvisor.ai open. You are not testing a product for a company
that already trusts it: you are a person deciding whether to trust and buy it.

## Pages you may open (and no others)

/ · /pricing · /demo · /consult · /advisory · /scan · /blog · /contact · /security ·
/terms · /privacy · /guides · /guides/soc2-vs-iso-27001 ·
/guides/security-questionnaire-examples

Follow links to those pages from the page you are on, the way a visitor would.

## Hard limits - a breach ends your run

- **Do not type into the chat, send a question, or press Send/Ask.** Reading the /demo
  page and looking at the input box is fine; asking is not.
- **Do not submit the contact form**, sign in, create an account, or start a checkout.
- **Do not open /redeem and never enter a licence code.** If a link leads there, note it
  and go back.
- Do not use a real email address anywhere. If a page demands one, stop and report it.

## What to judge, on each page

1. Can you read it at this phone's width, locale and text setting? Look for clipped or
   overlapping text, headings cut off, horizontal scrolling, text under the status bar or
   a sticky bar, buttons smaller than a fingertip, images that do not load.
2. Is there one obvious next step, and can you reach it in a few taps from the top of the
   page? Say where you would tap first and whether that is what the page wants.
3. Are the products, the prices and what is free clear to you as this persona - without
   opening another page? Quote the exact wording that helped or confused you.
4. Anything that looks broken, unfinished, machine-written, or that a buyer would
   screenshot and send to a colleague as a warning.
5. With dark mode, reduced motion or increased contrast set (if your persona has them):
   does anything become unreadable or invisible? Does anything move on its own?

## Report

Write to `results/<persona>/`: a numbered screenshot after every action in order, then
`REPORT.md` with: the pages you reached and in what order, each finding with its page URL,
the exact text or element, the screenshot number, and one line on what a buyer would do
instead. Rank findings worst first. No finding without a screenshot number.
