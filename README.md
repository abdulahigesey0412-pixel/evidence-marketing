# Evidence marketing

Marketing advice from Claude is often fluent and unsourced. This plugin gives Claude a bundled knowledge base in which each claim carries a grade, from A (tested, study read in full) to E (one person’s claim), and a citation. It is written for small teams, including nonprofits, that cannot afford to spend on a guess.

## What it does

* **marketing-lens** answers a marketing question with the evidence, its grade, the risk and a cheap test.
* **marketing-audit** scores marketing that is already running and ranks what to fix first.
* **marketing-ideas** makes new ideas and screens them for law, ethics, cost, testability and fit.

## Try it

* “Do referral rewards really drive growth?”
* “Audit the emails our food bank sends to donors.” Then paste the emails, with names removed.
* “Give us three ways to find volunteers that we can test for under $50.”

## How the evidence was checked

The study covered 45 fields of marketing. AI checkers opened 917 claims at their sources: 639 were confirmed, 198 were overstated, 35 were wrong and 45 could not be checked. Corrections were made before these files were written. The research and the checks were done with Claude, directed by the author. Errors may remain, so open the source before you rely on a claim that matters. The full edition, in the same GitHub repository, lists the sources behind each citation and adds a block on each field, benchmarks, more checklists, a handbook, worksheets and a glossary.

This is the short edition, made for Claude’s plugin directory. It holds the core: the findings with the strongest evidence, seven audit checklists, the test protocol, the idea engine and a short list of famous claims that failed.

## What it runs, sends and stores

The plugin is text only: no scripts, no hooks and no servers. It collects nothing and sends nothing. Claude may search the web if you ask it to. An audit or a list of ideas is saved as a file in your own working folder.

It gives no legal or tax rulings.

## Licence

MIT. See `LICENSE`.
