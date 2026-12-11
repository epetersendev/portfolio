---
title: A Power Pages customer portal with account-scoped security
client: Personal project, synthetic data
summary: A Power Pages site where customer contacts sign in and see only their own company's support cases, with open and overdue counts, built on the same Dataverse tables as the Case and SLA insights report.
role: Designer and developer — security model, site configuration, Liquid, and ALM
platform: [Power Pages, Dataverse, Liquid, Power Platform, GitHub Actions]
year: "2026"
url: https://github.com/epetersendev/case-sla-insights
order: 4
---

![The My Cases page for a signed-in customer at company A, synthetic data](/case-sla-portal-my-cases.jpg)

## The problem

Support customers want to check their own cases without calling in. A portal on the same
Dataverse data is the natural answer, but it only works if one customer can never see another
customer's cases, and that has to hold no matter how the data is requested.

## What I built

- **A Customer Users web role.** Signing in alone grants nothing; someone has to assign the
  role, which is how a real company controls who gets access.
- **An Account-scoped table permission on Case**, through the case-to-account relationship.
  A signed-in contact sees only cases whose account is their own company.
- **A My Cases page** with a case list that leaves out internal columns like the assigned
  agent, and a page permission so only Customer Users can open it. The list is a Liquid
  FetchXML template, so it is filtered by the same table permission. Opening a single case
  with `?id=` returns "Case not found" for another company's case.
- **A Liquid web template** that shows open and overdue case counts. It has no account filter
  on purpose: the FetchXML query runs through the same table permissions, so the counts cover
  only the user's company.
- **Source control:** the site's configuration lives in the same Dataverse solution as the
  tables (site, table permission, pages, page permission and templates are all solution
  components) and exports through the GitHub Actions pipeline.

## Key decisions

- **Account scope over Contact scope.** Cases link to an account, not a contact, and in B2B
  support anyone at the customer company should see the company's cases. Contact scope would
  have needed a new lookup column.
- **Let the permission do the filtering.** Lists, forms, Liquid queries and the Web API all go
  through table permissions on the server, so there is one rule to get right instead of a
  filter in every page.
- **Verify in Dataverse, not the designer.** The design studio showed "Saved" for pages that
  never reached Dataverse, so I checked every component with a Web API query after creating
  it, and rebuilt the missing ones through the Portal Management data model.
- **No Account table permission yet.** The list doesn't show the company record, so the first
  slice grants read access to cases only. Least privilege first, more when a page needs it.

## How I tested it

Run on synthetic data with one test contact, switching its company and web role between runs
and clearing the site cache each time. Company A had 70 cases (1 open), company B 61 (2 open).

| Test | Expected | Result |
|---|---|---|
| Anonymous visitor opens My Cases | Sign-in prompt, no data | Pass: redirected to sign-in |
| Signed in, no Customer Users role | No case data | Pass: 0 rows and 0 counts. The page shell still loaded because the test contact was also a site Administrator, whose Grant Change on Home carries down to child pages. The table permission is what protected the data. |
| Customer A | Only company A's cases | Pass: 50 of 50 rows company A; counts 1 open, 1 overdue, matching Dataverse |
| Customer B | Only company B's cases, none of A's | Pass: 50 of 50 rows company B; counts 2 and 2 |
| Customer A opens a company B case by ID in the URL | No data | Pass: "Case not found"; the user's own case by ID still opens |
| Customer B opens the company A case by ID | No data | Pass: "Case not found" |
