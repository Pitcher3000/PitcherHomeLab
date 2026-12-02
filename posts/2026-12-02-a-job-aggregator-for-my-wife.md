# v1.5 — A job aggregator for my wife

Date: 2 December 2026

The latest addition to PitcherHomeLab started with a practical household need: make my wife's job search easier to manage. Relevant opportunities are spread across different sites, and each listing takes time to check for scientific fit, language requirements and location.

I built a job aggregator for my wife to bring those listings into one place, rank them against her search criteria and keep track of what needs another look. It runs alongside the household services already on the fanless Fujitsu FUTRO S940.

## Five sources, one review queue

An n8n workflow collects listings from Arbeitsagentur Jobsuche, Arbeitnow, Jobicy, Himalayas and AI Dev Jobs. The search focuses on biotech, medtech, bioinformatics and related scientific roles, with Germany-wide and remote opportunities in scope.

Before sending candidates for AI scoring, the workflow checks known listing IDs. That avoids paying to score the same listing repeatedly. It does not guarantee that the same vacancy cannot appear through different sources.

## Ranking that helps with the next decision

The scoring rubric considers four things: scientific domain, role and skills, language requirements, and location. The board keeps fit highlights and caveats alongside the ranking so there is context behind the number.

These scores are a way to prioritize reading. They are not a prediction of interview chances, and the original vacancy still needs a human check. Language requirements and remote-work eligibility can be decisive even when a role sounds like a strong match.

## From a listing to an application

The review board uses FastAPI and SQLite in WAL mode. Listings can be saved, marked as applied or hidden, so the shortlist also records progress.

A link resolver attempts to find a direct employer or applicant-tracking-system destination. Where it cannot identify a specific application page, it can fall back to an official careers page or an email route. That reduces some of the clicking through aggregators, while leaving the final destination and application decision for manual review.

## What the first run actually showed

The first on-demand run on 2 December fetched 1,169 listings and scored 64 new candidates. A later health check reported 44 visible listings on the board. The n8n execution completed successfully through its email-digest step; the private KB also records SMTP acceptance of that message. That confirms the sending step, not that the recipient opened the email.

The published workflow is active for Mondays at 08:00 Europe/Berlin, and a scan can also be requested on demand. The weekly schedule has not yet had its first observed run. Today's result establishes that the initial pipeline completed, not how reliably it will perform over the coming weeks.

## Keeping the household tool private and recoverable

Fresh checks found the application container healthy and its local health endpoint responding successfully. Unauthenticated requests to the external board and jobs API both returned login redirects through the existing identity layer.

The database lives inside the existing Restic-to-R2 backup scope, including the SQLite staging scan. I have not yet verified a completed backup containing this new app or performed an app-specific restore drill. Those remain follow-up checks.

The public write-up leaves out personal profiles, contact details, application history and private service addresses.

The next useful test is everyday use: whether the shortlist saves time, whether the direct links hold up, and how much the ranking needs adjusting after real review. For now, the lab has one more concrete household job to do.

Explore the [project home](https://lewis.support/), browse [earlier releases](https://lewis.support/releases), or try the [Lab simulator](https://lewis.support/lab), which uses simulated data.
