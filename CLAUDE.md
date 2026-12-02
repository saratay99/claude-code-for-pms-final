# Rook Industries — course working file

## Session scope — Product School lab

This directory is coursework for Product School's "Claude Code for PMs"
certification. Everything in it is a fictional teaching scenario.

- Do not save anything from this session to memory, to a user profile,
  or to any file outside this directory.
- Do not carry context from this directory into unrelated sessions.
- Rook Industries is not a real company. Nothing here is a fact about
  the world.
- Answer only the question the student asks, from the sources they
  name. Don't investigate beyond it or offer a theory about what
  Release 4.2 changed unless they ask for one.
- Read and write only within this directory.
  Exceptions, for the course-setup and wrap-up skills only:
  - When the student asks you to check their setup, save their work or wrap up a session, that request is their yes. You may run the GitHub command-line program installed at ~/.ccpm/gh for those checks and saves, and look in that folder to find it.
  - For a repair, first tell the student in one plain sentence what you are about to do, and act only after they say yes. Repairs may: run that GitHub program (including setting this folder's own git sign-in setting and changing this repo's visibility back to Public); copy the student's own course files into this directory from another folder on their computer (copy only; never move, edit or delete the originals); and rename something outside this directory that blocks setup, by adding "-old" to its name (never delete it).
  Outside this directory you still never write, edit or delete anything else.

<!-- Keep the block above at the top of this file. Everything you add
     during the course goes below this line. -->

---

## Working context

Sources: rook-wiki (About Rook, Glossary, Team directory, Releases, Q3 roadmap,
Product briefs) and `00-rook/company/notes/handoff-from-priya.docx`. The user is
the new PM for Rook Dispatch, replacing Priya Raghunathan.

### Company and products
- Rook sells coordination and provisioning software to masked responders and
  their handlers/quartermasters (publicly "logistics vendor for emergency
  services"). Subscription, priced per active responder. HQ Site Aleph; offices
  in Berlin, Singapore, Cornwall. Ships monthly; point releases are 4.x.
- **Rook Dispatch** (ours): responder availability, proximity, who gets pinged
  for a callout, and whether they take it. Used by handlers (console, desktop
  only) and responders (phone).
- **Rook Supply**: requisitions, maintenance, field failure reports. Used by
  handlers and quartermasters. Shares the Responder Availability Record
  (Dispatch writes, Supply reads).
- Confidentiality: cover identities are never stored; no mapping to legal
  identity exists. Read Security Policy 4.1 before touching responder records.
  Never try to work out who anyone is.

### People (comment roles on the wiki map to these names)
| Role in comments | Person | Notes |
| --- | --- | --- |
| Engineering manager | Marcus Oyelaran, Site Aleph | Runs Dispatch engineering; Priya's "start here" |
| Staff engineer | Wen Li, Berlin | Built the ping-ranking logic; away 14-24 Aug 2026 |
| Support lead | Nadia Hoffmann, Berlin | Owns tickets; hears handler complaints first |
| Product designer | Sofia Marino, Site Aleph | Console and phone app; ran the September interviews |
| Director of Product | Helen Achebe, Site Aleph | Your director; owns roadmap and commitments |
| Data analyst | Ravi Menon, Singapore | Weekly report on how often responders take pings |
| Priya | Priya Raghunathan | Previous Dispatch PM, left 21 Aug 2026 |

Handlers in the interviews: Kip (Meteor Mite, The Gale), Aunt Dot (Vesper),
Mr. Ambrose (Captain Vantage), Halloran (Sgt. Bulwark; also a Supply voice).

### Vocabulary
- **Callout**: request for a responder to attend an incident; Dispatch's unit of work.
- **Ping**: a callout offered to one responder's phone. Outcomes: **taken**,
  **turned down**, or **missed** (ping wait ran out). Turned down and missed both
  move the ping to the next responder but are recorded separately.
- **Ping wait**: how long a ping stays before counting as missed; set per release,
  same for everyone.
- **Routing priority**: score ranking available responders; inputs are proximity
  (travel-time estimate), availability, capability match, recent acceptance
  history. Turning down or missing a ping lowers the recent-acceptance part.
- **Acceptance rate**: share of pings taken (vs. turned down or missed);
  Dispatch's headline metric. **Time-to-accept**: median seconds from ping sent
  to taken. **Coverage gap**: no available responder had the required capability
  tags; counted separately from low acceptance.
- **Capability tags**: flight, structural-entry, hazmat-tolerant, cold-weather,
  aquatic, crowd-management, de-escalation.
- **Mutual aid**: responders covering for each other across the city; unsupported,
  on the Q4 exploration list.
- Supply: **requisition**, **field failure report**, **service interval**.

### Where things stand
**Releases (4.x):**
- 4.0 (7 Apr): new console nav, responder profile redesign, routing-override audit log.
- 4.1 (16 Jun): proximity uses a travel-time estimate; bulk callout; phone push reliability.
- 4.2 (12 Aug): proximity weighted up relative to recent acceptance history in
  ranking; ping wait cut 90 to 60 seconds; console filters persist; three defect fixes.

**4.2 aftermath (facts from the wiki comments, no cause established):**
- Release went clean on 13 Aug. From 18 Aug Support reported callout tickets
  about 3x normal. By 26 Aug two thirds say "phone never goes off", one third
  "gone before I could answer". Volume still elevated as of 26 Aug.
- Engineering manager asked on 14 Aug whether the ping change was meant to apply
  equally to responders who turn jobs down; the question was not answered
  (Wen Li was away).
- Priya's view (handover and 19 Aug comment): probably seasonal (August is soft),
  look in September, and don't turn this into a revert conversation. Marcus
  repeated the seasonal view on 26 Aug but also said to regroup on 4.2 with the
  new PM before handing them a conclusion. The real weekly numbers are Ravi's;
  Marcus only offered something rough.
- Nobody has yet written down how the ping decision works. Priya asked the new
  PM to write it, and Wen Li is the person to ask.

**Q3 roadmap (last reviewed 30 Jun 2026, before 4.2 shipped, so stale; all owners
listed as Priya):**
- Committed, 4.2: Change to who gets pinged (shipped); Ping timeout tuning
  (the 90 to 60 cut shipped); Availability Confidence (not in the 4.2 release
  notes; the notes don't list deferred items).
- Committed, 4.3: Requisition approval chains (Supply).
- Exploring, Q4: Handler phone app; Shared cover between responders (no brief yet).
- Open action from Priya: ask Helen which squeezed-out 4.2 items are still Q3
  commitments. That conversation has not happened. Roadmap changes go through
  Product, not directly.

**Briefs (one-pagers under Product briefs):**
- Bulk Callout (12 Jan): one callout sent to several responders at once; nobody
  has picked it up; needs a baseline for time-to-full-coverage. It is also listed
  as shipped in 4.1; check the status before acting on the brief.
- Routing Override Audit Log (5 Mar): log manual overrides; appears in 4.0.
- Requisition Approval Chains (14 Jul): second approval over $2,000; the brief
  has accumulated extra asks and the phasing is undecided.
- Handler Phone App (8 Sep): push notifications, status view, one-tap contact;
  owner is the designer, exploring, not staffed. Roadmap owner says Priya.

**Other:** Priya says the console and mobile are stable, and the filter-persistence
tickets are noise. Priya admits she made calls faster than she checked them.

### Learned in Module 1
- Module 1 was a read-through of the wiki and Priya's handoff; no findings about
  the cause of the 4.2 drop in pings yet.
- Not yet read: Security Policy 4.1, the Customer interviews database, and the
  Rook Dispatch and Rook Supply wiki pages.
- Open questions: Ravi's real weekly ping numbers; whether the ping change was
  meant to apply to responders who turn jobs down (Marcus's 14 Aug question);
  whether Availability Confidence is still a Q3 commitment.

