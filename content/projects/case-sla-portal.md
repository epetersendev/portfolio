---
title: A Power Pages customer portal with account- and contact-scoped security
client: Personal project, synthetic data
summary: A Power Pages site where customer contacts sign in and see only their own company's support cases and upload private documents only they can see, built on the same Dataverse tables as the Case and SLA insights report.
role: Designer and developer — security model, site configuration, Liquid, and ALM
platform: [Power Pages, Dataverse, Liquid, Dataverse file columns, Power Platform, GitHub Actions]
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

## Second slice: private document upload

Customers also need to send files, such as a signed form or a screenshot, without other people
at their company seeing them. This is the opposite of the case list: the rule is one person, not
one company.

![The My Documents page, where a contact sees only their own uploads, synthetic data](/case-sla-portal-my-documents.jpg)

- **A Portal Upload table** with a Contact lookup and a Dataverse **File** column (10 MB max).
  SharePoint document storage needs a tenant admin to set up, and a file column keeps the file
  under the same Dataverse security as the row.
- **A Contact-scoped table permission** through the upload-to-contact relationship, with Read,
  Create, Write and Append, plus a Self-scoped Contact permission with Append To, so the form
  can link each new row to the signed-in contact.
- **A two-step upload.** A file column can't take a file until the row exists, so an Insert
  form saves the name and sets the contact automatically, then redirects to an Edit form for
  the same row where the file is attached.
- **Downloads through the portal Web API**, which checks the same table permission as the list.

| Test (two contacts at the same company) | Expected | Result |
|---|---|---|
| Contact A uploads two files | Saved on A's rows, listed and downloadable | Pass |
| Contact A opens the list | Only A's documents | Pass: B's document not shown |
| Contact A requests B's file, record and an update through the Web API | Denied | Pass: 403 on all three |
| Contact A opens B's record in the edit form by ID | Denied | Pass: permissions message |
| One of A's rows is reassigned to B in Dataverse | A loses access | Pass after a cache clear: gone from the list, download 403 |
| Anonymous requests to the page, API and file | Sign-in | Pass: redirected to sign-in |

If you wanted to store the files in SharePoint instead, the security model stays the same.
Portal users never sign in to SharePoint; the site reaches it with its own app permission, so
table permissions still decide access. You'd turn on document management for the table, then
add a Parent-scoped permission on Document Location under the Contact-scoped parent, so a
contact can reach a folder only through a record they own. The trade-offs: SharePoint needs a
tenant admin to set up, and internal staff with access to the library can see every folder, so
the library's own permissions need locking down too. In return you get cheaper storage,
versioning and retention policies.

One thing I'd flag to a team: the portal caches data, so a change made in Dataverse (like
reassigning a document) can take a few minutes to reach the site unless the cache is cleared.

