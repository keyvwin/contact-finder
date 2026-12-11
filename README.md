# Contact Finder for Cursor, Claude Code and Grok Bot

<img src="assets/logo.png" width="64" height="64" alt="Contact Finder logo">

Contact Finder is an email finder, phone number finder and mobile number lookup for the
people you already have. Find email from a profile URL, run a reverse email lookup to see
who is behind an address and where they work, use the work email finder with a name and a
company domain, or hand over a whole CSV for contact enrichment and bulk enrichment. Your
agent runs the b2bsearch Actors on Apify and pays per found row through your Apify
account; misses are free.

| You have | You get | Tool |
|---|---|---|
| profile URLs | the email addresses on record, labelled current employer, older company or personal | `b2bsearch--linkedin-email-finder` |
| profile URLs, emails or `Jane Smith, acme.com` lines | mobile numbers, mostly US | `b2bsearch--linkedin-to-phone` |
| profile URLs | the full career profile; emails and phones with `contacts: true` | `b2bsearch--profile-lookup` |
| email addresses | the person: name, job title, employer, profile URL, career | `b2bsearch--reverse-email-lookup` |
| email addresses | the profile URL with name and current role | `b2bsearch--email-to-linkedin` |
| name + company domain | ranked work email candidates, optional check of the best one | `b2bsearch--work-email-finder` |
| name + company domain | the profile URL and profile | `b2bsearch--name-to-profile` |
| a CSV of up to 50,000 people | one enriched row per CSV row | `b2bsearch--bulk-people-enrichment` |
| personal email addresses | current employer and job title | `b2bsearch--reverse-email-lookup` |
| email addresses | mobile number | `call-actor` → `b2bsearch/email-to-phone` |
| name + company domain | mobile number | `call-actor` → `b2bsearch/name-to-phone` |
| a GitHub, X or Facebook handle | the person; emails and phones with `contacts: true` | `call-actor` → `b2bsearch/social-handle-lookup` |
| X handles | the person; emails and phones with `contacts: true` | `call-actor` → `b2bsearch/social-handle-lookup` (`network: twitter`) |
| Facebook usernames | email address | `call-actor` → `b2bsearch/facebook-to-email` |
| a CSV that mixes people and bare company domains | people rows (`b2bsearch--bulk-people-enrichment`) and company rows (the domain-only rows go to `b2bsearch/domain-to-company`) | `call-actor` → `b2bsearch/domain-to-company` |

Seven skills teach the agent the method: route each ask to one tool, state the cost before
the run, label every email as work or personal, report what was not found and why. See
[skills/](skills/).

<!-- recipes:start -->
## Commands and ready-made tasks

Type `/` in Cursor or Claude Code (Claude Code shows them with the plugin prefix, such as
`/contact-finder:call-list`). Each command runs the free count or preview first, says the
most the run can cost, waits for your yes and then runs with a spend cap.

| Command | What it does |
|---|---|
| `/call-list` | Build a cold calling list with verified mobile numbers. |
| `/crm-bounce-check` | Find the CRM contacts whose email will bounce because they changed jobs. |
| `/qualify-signup` | Qualify inbound sign-ups by email, Gmail included. |

The `ready-made-tasks` skill holds 8 tested inputs, each a public Apify task page:


Generated from [recipes/tasks.json](https://github.com/keyvwin/b2bsearch-plugin/blob/main/recipes/tasks.json).
<!-- recipes:end -->

## Install

### Cursor

[![Add Contact Finder to Cursor](https://cursor.com/deeplink/mcp-install-dark.svg)](https://cursor.com/install-mcp?name=contact-finder&config=eyJ1cmwiOiJodHRwczovL21jcC5hcGlmeS5jb20vP3Rvb2xzPWNhbGwtYWN0b3IsZmV0Y2gtYWN0b3ItZGV0YWlscyxiMmJzZWFyY2gvbGlua2VkaW4tZW1haWwtZmluZGVyLGIyYnNlYXJjaC9saW5rZWRpbi10by1waG9uZSxiMmJzZWFyY2gvcHJvZmlsZS1sb29rdXAsYjJic2VhcmNoL3JldmVyc2UtZW1haWwtbG9va3VwLGIyYnNlYXJjaC9lbWFpbC10by1saW5rZWRpbixiMmJzZWFyY2gvd29yay1lbWFpbC1maW5kZXIsYjJic2VhcmNoL25hbWUtdG8tcHJvZmlsZSxiMmJzZWFyY2gvYnVsay1wZW9wbGUtZW5yaWNobWVudCZjbGllbnQ9Y29udGFjdC1maW5kZXIifQ==)

Import this repository as a plugin (**Dashboard → Plugins & MCPs → Add Marketplace →
Import from Repo**), or copy the folder to `~/.cursor/plugins/local/contact-finder` and
reload the window. Connect the `contact-finder` MCP server when Cursor asks; the browser
opens the Apify sign-in.

### Claude Code

```bash
claude plugin marketplace add keyvwin/contact-finder
claude plugin install contact-finder@contact-finder
```

Run `/mcp` to sign in to the `contact-finder` server.

### Grok Bot

Connect the official Apify plugin (**Settings → Plugins → Apify → Add**) and sign in with
Apify. Then ask for these Actors by id, for example "run `b2bsearch/reverse-email-lookup`
on these addresses". The Actor ids in the table above are what to ask for.

### Any other MCP client

The server is Apify's hosted MCP with the Contact Finder tools pre-selected:

```
https://mcp.apify.com/?tools=call-actor,fetch-actor-details,b2bsearch/linkedin-email-finder,b2bsearch/linkedin-to-phone,b2bsearch/profile-lookup,b2bsearch/reverse-email-lookup,b2bsearch/email-to-linkedin,b2bsearch/work-email-finder,b2bsearch/name-to-profile,b2bsearch/bulk-people-enrichment&client=contact-finder
```

Streamable HTTP, OAuth 2.1 with dynamic client registration; an `Authorization: Bearer
<apify token>` header works where OAuth is not available.

## Try it

- "Here are 40 profile URLs from our webinar list. Find an email for each and tell me which
  ones are at their current employer."
- "Who is behind the address on this inbound demo request, and where do they work now?"
- "These 300 sign-ups used Gmail and Outlook. Which companies do they work at, and what are
  their job titles?"
- "Find the work email of Jane Smith at acme.com and check the best candidate."
- "Get mobile numbers for these 25 US sales directors." (profile URLs attached)
- "Find the profile URLs for these 12 names; they all work at acme.com."
- "These 30 GitHub usernames contributed to our repo. Who are they, where do they work, and
  what are their work emails?"
- "Enrich this CSV of 8,000 rows: some have emails, some profile URLs, some only a name and
  a company website."

## Pricing and the Free plan

Every tool charges per found row; a miss, an invalid entry and a person without the
requested field are free rows that say why. Per 1,000 found rows, read from the Apify
Store on 2026-12-08 (the tool description's price applies if it differs). Prices are for
the Free and Starter plans, Scale, and Business and up; one number means the same on every
plan:

| Tool | Charged when | Free and Starter | Scale | Business and up |
|---|---|---|---|---|
| `linkedin-email-finder` | an address at the current employer or a personal one / only an older company address | $10 / $3 | $9 / $3 | $8 / $3 |
| `linkedin-to-phone`, `email-to-phone`, `name-to-phone` | a mobile number is found | $18 | $16 | $14 |
| `profile-lookup` | a person is found / with a live email, phone or social link (`contacts: true`) | $3.20 / $8 | $2.88 / $7.20 | $2.56 / $6.40 |
| `reverse-email-lookup` | a person is found / with `contacts: true` | $6 / $8 | $4.50 / $7.20 | $2.56 / $6.40 |
| `name-to-profile` | a name is resolved / with `contacts: true`; the full career profile adds $2 ($1.80 Scale, $1.60 Business and up) | $3.20 / $8 | $2.88 / $7.20 | $2.56 / $6.40 |
| `email-to-linkedin` | a profile URL is found (the row carries the career card free) | $6 | $4.50 | $2.56 |
| `work-email-finder` | a name produces candidates / the top candidate is checked (`verifyTopCandidate`) | $8 / $6 | $7.20 / $5.40 | $6.40 / $4.80 |
| `social-handle-lookup` | a person is found / with a live contact | $3.20 / $8 | $2.88 / $7.20 | $2.56 / $6.40 |
| `bulk-people-enrichment` | a person is found / with `contacts: true` | $3.20 / $8 | same | same |
| `facebook-to-email` | an email is found | $8 | $7.20 | $6.40 |
| `domain-to-company` | a company is found | $6.50 | $5.50 | $4.40 |

Add-ons on the contacts rows of `profile-lookup`, `reverse-email-lookup`, `name-to-profile`
and `bulk-people-enrichment`: a direct phone $10 per 1,000 people who have one ($9 Scale,
$8 Business and up) and social links $3 per 1,000 people who have them. `includePhones`
and `includeSocialLinks` are on unless turned off; off, the row says `phoneOnRecord` or
`socialLinksOnRecord`. `linkedin-email-finder` has options that are off unless asked for: a
profile without an email $3.50 (`includeProfilesWithoutEmail`), a direct phone $18
(`includePhones`), social links $3 (`includeSocialLinks`); no email means no charge.

Deprecated, use the successor: `waterfall-lead-enrichment` → `bulk-people-enrichment`,
`email-to-company` → `reverse-email-lookup` (person and employer) or `domain-to-company`
(company card), `twitter-to-email` → `social-handle-lookup`. Existing runs keep working.

Each run also carries Apify's start fee of $0.0002. On the Free Apify plan each Actor gives
an account 500 rows a month (found rows and misses alike) and up to 100 rows per run; any
paid Apify plan lifts the limits.

## Data and rules

The answers come from a professional-profile database, not a live scrape; a person who
changed jobs without updating their profile still shows the old employer. The plugin is for B2B outreach, account
research and CRM hygiene, not consumer lists or private individuals. You are responsible
for a lawful basis and for the rules that apply to your outreach, including GDPR and
CAN-SPAM. Apify terms and privacy apply to the account you connect:
[General terms](https://docs.apify.com/legal/general-terms-and-conditions) ·
[Privacy policy](https://docs.apify.com/legal/privacy-policy).

## Data sources, legal basis and removal

**Sources.** Rows come from a licensed company and professional-profile database built from public professional profiles, public company pages, company websites, public job posts and public funding announcements. Email addresses are built from the company's own email format and our address records, and work emails can be checked against the company's mail server; phone numbers come from our address records

**Legal basis.** Business contact data is processed on the basis of legitimate interests (GDPR and UK GDPR Article 6(1)(f)) for business-to-business contact about a person's role. You need your own lawful basis for what you do with the results, and you must honour every opt-out you receive

**Removal.** To have a person's data removed, open an issue on any [b2bsearch Actor](https://apify.com/b2bsearch) with only the profile link or the work email, or write to support@sputnik.io. The record is removed from every b2bsearch listing

## Disclosure

Maintained by the author of the b2bsearch Actors on Apify; no referral parameters.

## More b2bsearch plugins

Same data and the same Apify account, split by job:

- [Full ICP Search](https://github.com/keyvwin/full-icp-search): size an ideal customer profile for free, then people, leads, decision makers, companies and job postings
- [B2B Leads Finder](https://github.com/keyvwin/b2b-leads-finder): lead lists with emails and phones, saved-search import, weekly top-ups
- [Hiring Signals](https://github.com/keyvwin/hiring-signals): who is hiring for a role, postings that mention a technology, decision makers at hiring companies
- [Account Signals](https://github.com/keyvwin/account-signals): new hires and job changes at target accounts, champion tracking, lookalike companies

All of them install from one Claude Code marketplace: `claude plugin marketplace add keyvwin/b2bsearch-plugin`.

<!-- actor-links:start -->
## Apify Actors used here

- [LinkedIn Email Finder](https://apify.com/b2bsearch/linkedin-email-finder)
- [LinkedIn Phone Number Finder](https://apify.com/b2bsearch/linkedin-to-phone)
- [LinkedIn Profile Scraper](https://apify.com/b2bsearch/profile-lookup)
- [Reverse Email Lookup](https://apify.com/b2bsearch/reverse-email-lookup)
- [Email to LinkedIn Profile Finder](https://apify.com/b2bsearch/email-to-linkedin)
- [Work Email Finder by Name & Domain](https://apify.com/b2bsearch/work-email-finder)
- [LinkedIn Profile URL Finder by Name & Company Domain](https://apify.com/b2bsearch/name-to-profile)
- [Bulk LinkedIn Profile Scraper & Email Enrichment](https://apify.com/b2bsearch/bulk-people-enrichment)
- [Email to Phone Number Finder](https://apify.com/b2bsearch/email-to-phone)
- [Phone Number Finder by Name & Company](https://apify.com/b2bsearch/name-to-phone)
- [GitHub, X & Facebook Handle to LinkedIn Profile Finder](https://apify.com/b2bsearch/social-handle-lookup)
- [Facebook to Email Finder](https://apify.com/b2bsearch/facebook-to-email)
<!-- actor-links:end -->

## License

MIT, see [LICENSE](LICENSE). Issues and requests: the GitHub issue tracker of this
