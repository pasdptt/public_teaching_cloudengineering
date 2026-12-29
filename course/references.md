# References

Dated, with an explicit verification status for each entry. Readings are chosen to be
**free to access** and short enough to fit the 30-minute weekly reading budget.

## Verification status key

| Status | Meaning |
|---|---|
| **FETCHED 2026-09-21** | The page was retrieved during authoring and its content confirmed the claim made here |
| **SEARCH-CONFIRMED 2026-09-21** | Existence and bibliographic details confirmed via search results; full text not retrieved in this session |
| **NOT VERIFIED** | Cited from general knowledge — **must be checked before being given to students** |

Nothing in this repository may cite a source that has not reached at least
SEARCH-CONFIRMED before it is put in front of a class.

---

## R-01 · Google Cloud Free Trial and Free Tier
<https://cloud.google.com/free/docs/free-cloud-features>
**FETCHED 2026-09-21** (served from `docs.cloud.google.com`).

Confirmed: $300 Welcome credit over 90 days; eligibility limited to users who have never
been paying customers of Google Cloud, Google Maps Platform or Firebase and have not
previously signed up for the trial; a payment method is required for identity verification
(a temporary authorisation, not a charge); at trial end the billing account closes and
associated projects and resources are **stopped**, with a 30-day grace period for recovery
by upgrading; upgrading to paid billing is **manual**.

Always Free limits confirmed on the same page, relevant to this course:
1 non-preemptible `e2-micro` instance per month in `us-west1`, `us-central1` or `us-east1`,
plus 30 GB-months standard persistent disk and 1 GB egress · Cloud Storage 5 GB-months
regional in those US regions, 5,000 Class A and 50,000 Class B operations/month ·
Cloud Run 2M requests, 360,000 GB-seconds, 180,000 vCPU-seconds/month · Pub/Sub 10 GiB
messages/month · Cloud Logging first 50 GiB per project/month · Cloud Build 2,500
build-minutes/month.

**RE-FETCHED 2026-12-03** (page dated 2026-12-01): everything above unchanged. New since
September, none affecting the labs: the credit no longer pays for Gemini platform or AI Studio
use for sign-ups from 2026-11-16; a trial account cannot add GPUs, use Marketplace or request a
quota increase; "access to products may be limited to prevent abuse"; and in some countries
signup also asks to verify a bank account. The `e2-micro` allowance is counted in hours across
all `e2-micro` instances in the three regions, not per instance.

*Used by:* `operations/cloud-access-and-fallback.md`, `operations/cost-model.md`, D-18.

## R-02 · Google Cloud Free Trial FAQs
<https://cloud.google.com/signup-faqs>
**FETCHED 2026-09-21.**

Confirmed additionally: multiple users at the same organisation may each sign up and each
receive their own credit; a personal credit card is acceptable (a corporate card is not
required); a pending authorisation may appear for 1–14 business days; **no charges occur
unless the user manually upgrades**; after the trial and grace period the account closes
and workloads are deleted with no charge.

**RE-FETCHED 2026-12-03:** unchanged. The authorisation is $0.00–$1.00 and clears in 1–14
business days; billing starts only on a manual upgrade; a personal card is accepted.

*Used by:* the cost and access sections of the syllabus, and the pair-billing rules in
`assessment-plan.md`.

## R-03 · Terraform provider for Google Cloud — releases
<https://github.com/hashicorp/terraform-provider-google/releases>
**FETCHED 2026-09-21.** The provider is on the 8.x line (8.x releases dated late August /
early September 2026; a 7.46.1 maintenance release dated 2026-09-04 also present).

*Used by:* D-03. `infra/` pins `hashicorp/google ~> 8.0`. Re-check before each offering, and
note that v8.0.0 contained breaking changes — configurations written against 7.x are not
guaranteed to apply.

## R-04 · Google Cloud pricing (per-SKU list)
<https://cloud.google.com/pricing/list>
**PARTIALLY VERIFIED.** Two Compute Engine pricing pages were fetched on 2026-09-21
(`/compute/all-pricing` and `/products/compute/pricing/general-purpose`) and **neither
returned usable E2-family figures**. No `e2-micro` on-demand rate therefore appears in this
repository, and none was invented.

This turned out not to matter: under the free-tier-first policy (D-19) the `e2-micro` in
`us-central1` is covered by the Always Free tier (R-01), so the course does not need its
on-demand rate. The rates the course *does* depend on — external IP, Artifact Registry,
Firestore, Cloud Run — were each fetched individually and appear below as R-09 … R-12.

Students still retrieve rates themselves in Lab 6; this entry is the starting point.

## R-09 · VPC network pricing — external IP addresses
<https://cloud.google.com/vpc/network-pricing>
**FETCHED 2026-09-21.**

Confirmed: static **and** ephemeral external IPv4 addresses attached to a **running standard
VM** cost **$0.005/hour**; on preemptible or Spot VMs **$0.0025/hour**; a **static address
reserved but not attached to anything costs $0.01/hour** — double the attached rate. Free
tier: **one hour per month per account**, for addresses on standard VM instances.

Also confirmed: a **static** IP counts as "in use" while its VM is *stopped*; an
**ephemeral** IP counts as in use only while the instance is *running*.

*Used by:* decision D-21, and the central cost lesson in `operations/cost-model.md` §2 and §6.
This is the only resource in the whole course that reliably costs money.

## R-10 · Artifact Registry pricing
<https://cloud.google.com/artifact-registry/pricing>
**FETCHED 2026-09-21.** Storage 0–0.5 GiB/month is **free**; above that,
**$0.000136986 per GiB-hour** (≈ $0.10 per GiB-month). No fixed or idle charge for having a
repository — you pay for stored bytes only.

*Used by:* Lab 4's cost model and the image-cleanup step. 0.5 GiB is small enough that
accumulated rebuild layers are a genuine risk, which is why deleting old images is part of
the lab rather than a footnote.

## R-11 · Firestore pricing and free quota
<https://cloud.google.com/firestore/pricing>
**FETCHED 2026-09-21.**

Confirmed free quota (Standard edition): **1 GiB stored per database**, **50,000 document
reads / 20,000 writes / 20,000 deletes per day**, 10 GiB outbound transfer per month.
Quotas reset daily around midnight US Pacific. Crucially: **no fixed or idle cost** — an
unused Firestore database charges nothing.

Two constraints that decide how the lab is written: **one free database per project**, and a
**named (non-default) database does not qualify for the free quota at all** — billing must be
enabled and charges start immediately. TTL deletes, PITR, backup, restore and clone are
outside the free quota.

*Used by:* decision D-20, which resolves Q-03. This is why Firestore was chosen over Cloud
SQL, which has no free tier and bills hourly when idle.

## R-12 · Cloud Run pricing
<https://cloud.google.com/run/pricing>
**FETCHED 2026-09-21.**

Confirmed free tier (request-based billing): **2,000,000 requests**, **180,000 vCPU-seconds**,
**360,000 GiB-seconds** per month. Instance-based billing has a different allowance
(240,000 vCPU-s, 450,000 GiB-s). **Free tier is aggregated across projects per billing
account**, and resets monthly.

Confirmed: a service with **`min-instances = 0`** and no traffic costs **$0.00** — there is
no charge for a deployed service merely existing, and idle instances that are not minimum
instances are not charged. CPU and memory are billed while an instance is starting, shutting
down, or processing a request.

*Used by:* Lab 4's cost model, and the explicit teaching point that setting minimum instances
above zero converts request-priced execution into always-on execution.

## R-15 · Cloud Storage soft delete
<https://docs.cloud.google.com/storage/docs/soft-delete> ·
<https://docs.cloud.google.com/storage/docs/deleting-buckets> ·
<https://cloud.google.com/storage/pricing>
**FETCHED 2026-12-24.**

Confirmed: soft delete is **on by default** for new buckets, with a **7-day** retention
(settable from 3 to 90 days, or 0 to switch it off). Soft-deleted objects are charged for
storage in the same way as live ones, until the retention ends. A deleted bucket is itself
soft-deleted and can be restored in that time. **Not stated:** whether the Always Free 5
GB-months covers soft-deleted bytes. At Lab 3's volumes (kilobytes) it makes no practical
difference.

*Used by:* Lab 3's teardown and the week 6 notes.

## R-16 · Firestore read consistency
<https://docs.cloud.google.com/firestore/docs/understand-reads-writes-scale>
**FETCHED 2026-12-26.**

Confirmed: Firestore reads are **strongly consistent by default**: a read returns the latest
version, reflecting every write committed before the read started. A stale read is opt-in,
through the `read_time` option.

*Used by:* the week 7 notes, deck and teaching guide.

## R-17 · Firestore bulk delete
<https://docs.cloud.google.com/firestore/docs/manage-data/bulk-delete>
**FETCHED 2026-12-26.**

Confirmed: `gcloud firestore bulk-delete --collection-ids=…` deletes whole collections. Billing
must be enabled on the project. It is charged as one delete per document plus index-entry reads,
counted against the free quota when the operation completes. Documents written after it starts
are not deleted. **Not run** against a real project by the course.

*Used by:* Lab 3's teardown, as a suggestion.

## R-18 · Firestore locations
<https://docs.cloud.google.com/firestore/docs/locations>
**FETCHED 2026-12-26.**

Confirmed: a database can sit in a **multi-region** or a **single region**. `nam5` is a
multi-region with read-write regions `us-central1` (Iowa) and `us-central2` (Oklahoma);
`us-central1` is also a valid location by itself. The location cannot be changed after creation.
Earlier versions of the course notes said `us-central1` was not accepted. That was wrong.

*Used by:* Lab 3 Part 3, the week 7 deck and teaching guide.

## R-05 · NIST SP 800-145, *The NIST Definition of Cloud Computing*
Mell, P. and Grance, T., NIST, September 2011.
<https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication800-145.pdf>
**FETCHED 2026-09-21.** Authors, date, the five essential characteristics (on-demand
self-service, broad network access, resource pooling, rapid elasticity, measured service)
and the three service models (SaaS, PaaS, IaaS) all confirmed.

*Assigned in:* Week 1. Three pages, free, and the canonical definition — which is exactly
why it is used rather than a vendor's marketing page. Worth telling students that this
definition is from 2011 and predates serverless, so the gaps are informative.

## R-06 · *Site Reliability Engineering* (the Google SRE Book), free online edition
<https://sre.google/sre-book/table-of-contents/>
**FETCHED 2026-09-21.** Free to read online under CC BY-NC-ND 4.0. Chapters confirmed:
**Ch. 4 Service Level Objectives**, **Ch. 6 Monitoring Distributed Systems**,
**Ch. 21 Handling Overload**, **Ch. 22 Addressing Cascading Failures**.

*Assigned in:* Week 12 (Ch. 4 and selected parts of Ch. 6). Chapters 21–22 are offered as
optional enrichment — they are excellent and too long for the budget.

## R-07 · Armbrust, M. et al., "A View of Cloud Computing"
*Communications of the ACM*, 2010, 53(4), pp. 50–58. DOI 10.1145/1721654.1721672
**SEARCH-CONFIRMED 2026-09-21.** Bibliographic details confirmed; the CACM page returned
403 to automated retrieval in this session, so **check student access before assigning**.
Institutional ACM access or an open-access mirror may be needed.

*Candidate for:* Week 1 enrichment. Historically important framing of elasticity,
statistical multiplexing and the obstacles to adoption. If access proves awkward, R-05
alone is sufficient for the required reading.

## R-08 · "Exponential Backoff And Jitter", AWS Architecture Blog
<https://aws.amazon.com/blogs/architecture/exponential-backoff-and-jitter/>
**SEARCH-CONFIRMED 2026-09-21.** Not fetched. The related Amazon Builders' Library article
"Timeouts, Retries, and Backoff with Jitter" has **moved** — the `aws.amazon.com/builders-library/`
URL now redirects to `builder.aws.com`, and the new location did not return article content
to automated retrieval. Verify the working URL before assigning either.

*Candidate for:* Week 11. Deliberately chosen from a **different** provider to a GCP course,
so students see that retry and jitter reasoning is not GCP-specific. Note for the teaching
guide: a vendor engineering blog is a good source for a mechanism and a poor source for a
comparative claim.

## R-13 · GitHub Actions pricing
<https://github.com/pricing>
**FETCHED 2026-09-22.** Confirmed: Actions minutes are **free for public repositories**. The
Free plan includes 2,000 CI/CD minutes per month and the Team plan 3,000, but those
allowances apply to **private** repositories — "Minutes are free for public repositories".

*Used by:* decision D-26. This course repository is public, so CI costs nothing, and the CI
thread from week 3 (D-23) adds $0 to the course's cost model.

**RE-CHECKED 2026-11-20** against <https://docs.github.com/en/billing/managing-billing-for-your-products/managing-billing-for-github-actions/about-billing-for-github-actions>,
because students now work in **private** copies (D-73). Standard runners are still free in
public repositories. Private repositories draw on an included amount per month that GitHub
now states in dollars, not minutes: **$12 for GitHub Free**, $18 for Pro. A Linux 2-core
minute is $0.006, so $12 is about 2,000 Linux minutes (our arithmetic, not GitHub's
wording). Without a payment method, usage is **blocked**, not billed, once the amount is used.
One CI run is two jobs under 20 seconds each (measured 2026-11-16); GitHub rounds each job
up to a minute, so a run costs 2 minutes.

## R-14 · `google-github-actions/auth`
<https://github.com/google-github-actions/auth>
**FETCHED 2026-09-22.**

Confirmed: **Workload Identity Federation is the preferred method** — it "obviates the need
to export a long-lived credential and establishes a trust delegation relationship between a
particular GitHub Actions workflow invocation and permissions on Google Cloud". Service
Account Key JSON is explicitly discouraged: such keys "are long-lived credentials and must be
treated like a password", and "by default, these credentials never expire, which is why the
former authentication options are much preferred". Direct WIF is most preferred but not all
resources support `principalSet` identities and its token lasts at most 10 minutes.

Minimum workflow permissions confirmed as `contents: read` and `id-token: write`.

*Used by:* decision D-26 and Lab 6. The warning against exported keys is quoted to students
directly — the course has been saying "never embed credentials" since week 4, and this is
where they get to implement it.

---

## Deliberately not used

- **Vendor comparison tables** ("GCP service X = AWS service Y"). They encourage exactly
  the interchangeability error `concept-to-gcp-map.md` exists to prevent.
- **Certification study guides.** Wrong objective (A-10, non-goals).
- **Paywalled textbooks as required reading.** Required readings must be free to access.
  *Release It!* (Nygard) and *Designing Data-Intensive Applications* (Kleppmann) are
  excellent and are mentioned as optional purchases only — neither is required, and
  neither has been verified as available through the institution.
- **Any source cited from memory without a check.** See the status key above.

---

## Maintenance

| Task | When |
|---|---|
| Re-fetch R-01 and R-02 (trial terms) | Before each offering, and before finalising setup instructions |
| Re-fetch R-03 (provider version) and re-test `infra/` | Before each offering |
| Re-fetch R-09 … R-12 (the rates and allowances the design depends on) | Before each offering |
| Re-fetch R-13 (Actions free for public repos, and the private-repo allowance) and R-14 (WIF guidance and action version) | Before each offering |
| Re-check each lab's quantities against the current free-tier allowances | Before each offering |
| Re-check R-07 and R-08 access | Before assigning them |

Every claim about current GCP behaviour, pricing, quotas or trial limits in this repository
traces to an entry above. If a claim has no reference, it is a bug.
