# AI automation at peer regional and local agencies, 2024–2026

The most useful pattern emerging across West Coast peers is that **the cleanest wins are interior, document-heavy, and built on top of existing data — not flashy resident-facing chatbots**. King County's overdose-report NLP, Seattle's permit pre-screening copilot, and Multnomah County's phased Gemini rollout each delivered measurable time savings without political exposure. The flashier deployments — citywide Copilot rollouts, public chatbots, AI weapons detection — have moved more slowly, paused outright, or produced honestly disappointing accuracy data that agencies are still learning to publish openly.

Oregon Metro's mission profile (parks, zoo, waste, regional planning, venues) maps poorly onto the typical "smart city" or transit AI playbook. The closer analogs are regional councils of government like NCTCOG, MRF operators using AMP Robotics, parks districts like Midpeninsula, and the San Diego Zoo. The 12 cases below are organized by transferability to Metro's work, with a candid "what didn't work" field on each, followed by cross-cutting patterns.

A note on selection: I excluded cases I could not verify with an agency name, a date in 2022–2026, and a concrete outcome or rollout detail. Several heavily-marketed deployments (BART predictive maintenance, SFMTA chatbots, CalRecycle automation, Sacramento pilots) were dropped for that reason.

---

## 1. Multnomah County — Gemini Enterprise rollout with phased cohorts

**Problem.** A scan of staff email turned up **171 county employees already using consumer ChatGPT** before any policy existed. The county needed sanctioned tools, governance, and a path off shadow AI.

**Stack.** Pilot phase compared ChatGPT 3.5, Writer.ai, Google Bard/Gemini, and Microsoft Duet AI with ~200 users. Phase 2 standardized on **Google Gemini for Enterprise** with **1,000 privacy-protected licenses** approved by the Chair.

**Outcome.** Phase 1 produced an Administrative Procedure (IT-4 Generative AI Use), an updated MCPR 3-35 IT policy, and a risk methodology grounded in **NIST AI 100-1 and 600-1** plus GovAI Coalition templates. The rollout explicitly **forced migration of all existing AI testers to Gemini and blocked unapproved tools** to close the privacy gap. Honest caveat from Deputy CIO Sim Ogle's testimony: *"Building your own AI tool is hard, the landscape is changing rapidly... Partnerships are crucial!"*

**Adoption with non-technical staff.** Three sequenced cohorts: (1) existing pilot testers + Chair, COO, AI Steering Team, DCA leadership; (2) Library, DEI, ODE, employee resource groups, Communications, IT — explicitly framed around accessibility benefits for staff with **dyslexia and ESL needs**; (3) open invitation to managers, analysts, content creators. Workday training built around the actual policies, not generic AI literacy.

**Source.** https://olis.oregonlegislature.gov/liz/2023I1/Downloads/CommitteeMeetingDocument/284001

---

## 2. King County — overdose-report NLP and senior-tax PII redaction

**Problem.** Two distinct manual workloads. The Medical Examiner spent 10–12 hours digitizing each batch of ~200 multi-page overdose/toxicology reports for the WA SUDORS database. The Assessor manually redacted PII on senior property tax exemption applications, ~30 minutes each across thousands of forms.

**Stack.** In-house build by KCIT data strategy office. OCR plus **custom NLP/ML models** with JavaScript automation for the overdose pipeline; **AWS cognitive services (low-code)** for the redaction pipeline.

**Outcome.** Overdose digitization dropped from **10–12 hours to roughly 20 minutes** per batch and won a 2024 CIO 100 Award. Phase 2 expands the model from 7 to 1,000+ predicted data fields, funded by CDC/HHS. Director Grace Preyapongpisan describes the redaction work plainly: *"It was 4,000 hours of work — it takes AI seconds. You still need human quality assurance, but we're reducing that immediate bulk lower-level work."*

**Adoption with non-technical staff.** Built two front-end UIs that let state abstractors **auto-fill forms while reviewing model outputs** — human-in-the-loop by design, not retrofitted. Paired with a September 2024 Generative AI Guidelines document (KCIT + Office of Equity, Racial & Social Justice) and a 2025 software-request process letting staff submit any GenAI tool for IT review rather than banning consumer tools outright.

**Source.** https://www.cio.com/article/2100514/king-county-enlists-ai-to-reduce-drug-overdose-deaths.html and https://kcemployees.com/2024/09/27/generative-artificial-intelligence-genai-guidelines-for-king-county-employees/

---

## 3. King County Metro — Hayden AI bus-lane enforcement pilot

**Problem.** Private vehicles parking and driving in bus-only lanes on Route 7 (Rainier Ave) and RapidRide E (Aurora Ave) drove on-time performance to 73–75% against an 80% target, alongside 120+ collisions per route in 2023–2024.

**Stack.** **Hayden AI** front-facing onboard cameras with computer vision and license-plate recognition. The system maps each route, then flags obstructions and captures 10-second video clips on violations.

**Outcome.** A 60-day pilot (November 6, 2024 – January 4, 2025) ran as **data-collection only — no tickets issued**. Metro is reviewing whether to recommend that Seattle and other jurisdictions adopt enforcement under new Washington state law. The comparable NYC MTA program saw bus speeds rise about 5% and collisions fall about 20%, with only 9% recidivism on bus-lane violations. **What's not yet proven:** whether the political/equity case for ticketing holds up in a King County context.

**Adoption.** Quietly announced via Metro's operator bulletin and Metro Matters blog, framed as data-gathering with human review of every flagged event during ML training. The framing matters — running it as a measurement program first, not enforcement, kept the public conversation manageable.

**Source.** https://kingcountymetro.blog/2024/11/19/bus-lanes-are-for-buses-metro-pilot-project-uses-cameras-to-count-red-lane-and-bus-stop-violations/

---

## 4. City of Seattle SDCI — CivCheck AI permit pre-screening

**Problem.** Seattle issues 8,400 construction permits a year. Median timelines reached **170 days for middle housing and 686 days for large multifamily**. **50–70% of correction comments traced to incomplete submissions**, and first-pass approvals ran as low as 1–15%.

**Stack.** **CivCheck (Clariti)** with two AI copilots: an applicant-side pre-check that catches gaps before submission, and a reviewer-side compliance copilot that aligns plans with code.

**Outcome.** Pilot results published in 2025: **92% accuracy** vs. human reviewer decisions; identified 83 of 90 rejection reasons across 29 test applications; projected **81.3 days saved per permit at intake** and roughly **25,200 staff hours/year saved at intake** with up to 75,000 hours freed in plan review. Reviewer sentiment moved from mostly negative pre-pilot to **71% favorable**. Public rollout is targeted for 2026 under Mayor Harrell's PACT (Permitting Accountability and Customer Trust) executive order.

**Adoption.** The reviewer-favorability swing came from giving plan reviewers the copilot first, internally, before any applicant ever saw it. Reviewers got to validate the AI's calls against their own; only after that did the applicant-side tool ship. This sequencing — internal trust before external exposure — is the most replicable element for Metro.

**Source.** https://www.claritisoftware.com/resources/case-studies/how-seattle-used-ai-to-address-the-root-cause-of-permit-delays

---

## 5. City of Seattle — Microsoft 365 Copilot citywide rollout, paused

**Problem.** After publishing the first US-city generative AI policy in November 2023 and accumulating 40 pilots (25 completed, 16 active by fall 2025), Seattle's IT team prepared a citywide Microsoft 365 Copilot deployment as the obvious next step.

**Stack.** Microsoft 365 Copilot integrated with the City's M365 environment.

**Outcome.** **Mayor Katie Wilson (took office January 2026) paused the citywide rollout in March 2026.** Despite the policy being more than two years old, only the **ESRI Support Chatbot** had completed Seattle's full privacy/security review beyond Copilot itself. IT continues internal "educational roadshows" and data-readiness work, and quarterly AI usage reports to City Council began April 2026. The city also hired Lisa Qian (former LinkedIn data science manager) as its first AI Officer in December 2025.

**What this teaches.** Policy alone doesn't make an enterprise rollout safe. Copilot reaches across a city's entire SharePoint/Teams/Exchange estate, and Seattle discovered its **data classification, permissions, and retention posture wasn't Copilot-ready** even with strong governance. Multnomah County's narrower Gemini deployment to specific cohorts may have been the wiser sequencing. For Metro: do not assume that having an AI policy means your data environment is ready for an enterprise assistant that can see everything.

**Source.** https://www.opb.org/article/2026/03/20/seattle-mayor-brakes-city-ai-chatbot-adoption/ and https://harrell.seattle.gov/2025/09/11/mayor-harrell-launches-new-responsible-ai-plan-and-community-innovation-hackathon-series/

---

## 6. City of Portland — permitting GenAI chatbot

**Problem.** Customers booked the wrong type of free 15-minute permit appointment (planning vs. zoning vs. commercial code), causing misrouted slots, redirected staff, and weeks of project delay. Some applicants double-booked across types "just to cover their bases."

**Stack.** **Google Dialogflow**, trained on roughly 2,400 real help-desk interactions distilled by SMEs into ~200 synthetic examples. Internal prompt-management system with 177 evaluation scenarios. Volunteer support from US Digital Response (Cristy Rowley, Christopher Fan).

**Outcome.** Internal pilot, behind staff login, with built-in feedback ratings. Accuracy and staff confidence improved measurably; the team built reusable **prompt libraries, benchmarks, and evaluation patterns**. Honest detail: **the team plans to start over with different AI tools** to reduce cost and gain more control, suggesting Dialogflow was not the long-term choice. Portland separately deployed Microsoft Copilot Chat Basic citywide in the M365 Government environment for low-risk drafting/summarizing — explicitly banned for hiring, eligibility, legal/HR/disciplinary, or any automated decisions.

**Adoption.** Manager Hilaire Brockmeyer's framing was the durable part: *"AI should never replace the human connection in public service. But it can amplify human connection, when it's thoughtfully applied."* Designer Evan Bowers added the operational truth: *"If your content is confusing or conflicting or poorly structured, AI doesn't have a solid foundation to work from."* In other words, **the chatbot project surfaced existing content debt** — and that became the real work.

**Source.** https://www.portland.gov/digital-services/news/2025/7/2/one-conversation-time-digital-services-presents-ai-chatbot-public and https://www.usdigitalresponse.org/resources/streamlining-building-permit-appointments-with-ai

---

## 7. TriMet — LYT AI traffic signal priority

**Problem.** The FX2-Division line, Portland's first BRT-style route, needed reliable transit signal priority across **58 signalized intersections on a 15-mile corridor** serving 5,860+ weekday riders.

**Stack.** **LYT.transit**, a cloud-based ETA-prediction system using machine learning over continuous cellular telemetry from every bus. No infrared hardware. The model predicts arrival and requests phase changes from regional traffic-signal partners.

**Outcome.** A May 2023 FHWA-validated test confirmed: **70% reduction in signal delay**, up to **6 minutes saved each way** on the Gresham–downtown segment, and a **30% increase in green-light success rate**. Won 2023 ITE Excellence in TSMO Award. Independent before-after analysis by Citizen Engineers / Flow Labs verified bus time savings without harming general traffic, pedestrians, or cyclists. A **$931,000 federal grant** is expanding LYT to NE MLK Jr. Blvd and SE Foster/50th Ave through 2025–26.

**Adoption.** Procurement-led, not employee-facing. Frontline operator behavior didn't have to change — buses already streamed the necessary data. The change-management burden fell on the regional traffic-signal partner agencies, not TriMet's own non-technical staff. For Metro's purposes this is the cleanest pattern: AI that lives entirely in the back-office data plane and changes only outcomes, not workflows.

**Source.** https://lyt.ai/customer-success-stories/moving-10000-trimet-riders-a-day-in-portland/ and https://www.flowlabs.ai/blog/proving-transit-signal-priority-works-for-everyone

---

## 8. North Central Texas Council of Governments — regional governance and cooperative procurement

**Problem.** This is the closest organizational analog to Metro in this brief. Member governments across NCTCOG's region had pilots stalling at scale-up; nobody wanted to run their own AI procurement; vendors were proliferating.

**Stack.** Internally built "three pillars" framework — governance, enablement, access. Publications include AI guidelines (2023), an AI strategic plan (2024, updated annually), and an AI agent governance framework (2025). Operationally: a **Regional AI Roundtable** for member cities and counties; a cooperative **AI Solutions RFP via TXShare** (issued December 2024) so members can buy from pre-vetted vendors without their own procurement; a $2.5M, 80/20 cost-share partnership with **Blyncsy** for AI road-condition and asset inventory across the region.

**Outcome.** Plano TX reported **$900 saved per centerline mile** using Blyncsy versus traditional methods. Member jurisdictions can now skip individual RFPs entirely. CINO Tim Howell's diagnosis: *"Many AI pilots fall apart at the moment leaders try to scale."* Adoption follows from making vetted tools easy to procure, not from mandates.

**Adoption with non-technical staff.** Lunch-and-learns plus an AI training platform with dozens of courses launched in 2025. The framing is permissive: *"We're not forcing everyone to adopt — we're giving tools, training, and the opportunity to play."* Most directly applicable: Metro could play this role for member cities and partner districts in the Portland region, leveraging the TriMet seat on the GovAI Coalition board (TriMet's Ethan Benatan) as a regional bridge.

**Source.** https://insider.govtech.com/texas/news/nctcog-cino-urges-agencies-to-build-governance-before-ai-pilots-stall and https://www.nctcog.org/regional-data/regional-ai-roundtable

---

## 9. Waste Connections + AMP Robotics — Commerce City, CO MRF

**Problem.** Greenfield MRF needed to handle Colorado's EPR-driven volume increase (~62,000 tons/year of single-stream recyclables) without the labor profile of a traditional sort line.

**Stack.** **AMP ONE™ "zero-manual-sort" facility** plus AMP Smart Sortation™ AI-guided robotic sorters. Procurement structure is unusual: **AMP both equips and operates the line under a pay-per-ton contract**.

**Outcome.** Announced November 2024; commissioning early 2026. AMP's comparable Cleveland facility runs ~60,000 tons/yr with no manual sort positions, only QC/maintenance staff. Independent reporting in *Fortune* (June 2025) confirmed roughly **90%+ recovery on stream and 30–50% lower per-ton cost** versus legacy MRFs — but with a candid history: AMP's first Denver-area robot took **one to two years of "all-nighters breaking robots"** before reliability arrived. The MRF technology is real; the deployment timeline is not short.

**Adoption.** The labor story matters most for Metro. AMP ONE is "zero manual sort" not by automating away existing sorters but by greenfield design, with humans repositioned to QC, maintenance, and material quality. **Pay-per-ton procurement de-risks the capex** — AMP eats the robot reliability problem. For Metro Central or Metro South retrofit decisions, the pay-per-ton model is the procurement innovation worth studying as much as the robotics.

**Source.** https://www.wastedive.com/news/waste-connections-amp-mrf-colorado-automation-ai-partnership/733190/ and https://fortune.com/2025/06/26/ai-recycling-trash-amp-robotics/

---

## 10. Midpeninsula Regional Open Space District — wildlife camera with constituent privacy AI

**Problem.** Trail-mounted wildlife cameras inadvertently capture trail users. The district needed wildlife monitoring data without violating public privacy. Roughly **90% of camera images turned out to be humans, 8% blank, only 2% wildlife** — a privacy problem larger than the science problem.

**Stack.** **Wildlife Insights** (Google-backed open platform) for image tagging. Cameras positioned to focus on legs and feet rather than faces; an ML pipeline auto-blurs human faces at processing; volunteer taggers do species ID via virtual training. Won the Center for Digital Government's 2024 Government Experience Award in the special districts category for the "Wildlife Camera and Constituent Privacy AI Project."

**Outcome.** Privacy-safe processing that still yields usable human-impact-on-wildlife data. Feeds a regional Wildlife Picture Index used by other Bay Area open-space agencies — i.e., the data product is shared infrastructure, not a per-district silo. Partnered with mountain lion researchers.

**Adoption.** **Volunteer community-science model** — 4 hours/week, 6-month commitment, virtual training, species guide. Privacy concerns were addressed in the architecture of the system, not in policy retrofitted afterward. For Metro Parks and the regional trails portfolio, this is the cleanest documented pattern: privacy-by-design plus volunteer labor for tagging.

**Source.** https://www.openspace.org/what-we-do/projects/wildlife-photo-index and https://volunteer.openspace.org/need/detail/?need_id=1044411

---

## 11. San Diego Zoo Wildlife Alliance — SageBRUSH and Conservation Tech Lab

**Problem.** Manual processing of millions of camera-trap images and acoustic recordings from a 1,000+ acre Biodiversity Reserve and partner field sites; gaps in monitoring rare species at scale.

**Stack.** **SageBRUSH**, an in-house platform integrating cameras, microphones, thermal sensors, and mobile data stations. **Cougarvision** for species ID. Accelerometer-based ML for snake behavior research with San Diego State. Cloud infrastructure partnerships with **Google Cloud**, training pipelines with the Zoological Society of London. Acoustic AI ("scrubmics") deployed for endangered burrowing owls. Polar bear drone monitoring with Northrop Grumman in the Arctic.

**Outcome.** Reduces species ID time from manual months to automated minutes. Made *Fast Company*'s 2024 Most Innovative Companies list. Honest gaps: **manual training-data preparation is still the binding constraint**; the system is not yet turnkey for non-technical staff.

**Adoption.** Internal hardware/software developers paired with field scientists, then extended through university and corporate partnerships. The pairing is the lesson — neither side can do it alone, and both sides need the other. The Smithsonian's National Zoo runs a complementary pattern: a three-week residential **Computer Vision for Ecology** course (cohort of 16, January 2026) that teaches ecologists to evaluate and use **off-the-shelf CV models**, not build their own. For the Oregon Zoo, the Smithsonian capacity-building model may be more achievable in the short term than a SageBRUSH-scale build.

**Sources.** https://sandiegozoowildlifealliance.org/story-hub/conservation-tech-lab and https://nationalzoo.si.edu/conservation/news/help-save-wildlife-ecologists-learn-ai-skills-zoos-science-campus

---

## 12. City of San José — AI road-safety conditions pilot

**Problem.** ~300,000 311 reports a year for potholes, illegal dumping, blocked bike lanes, and parking violations created over-reliance on residents to be the city's eyes. The goal: shift detection burden from residents to city vehicles.

**Stack.** Cameras mounted on city vehicles (Phase 2 expanded to street sweepers); four AI/CV vendors evaluated competitively. Funded by a $260,000 Toyota Mobility Foundation grant via US Ignite. Academic partners at Stanford, UCSC, and SJSU. **Faces, license plates, and addresses are auto-blurred at point of collection.**

**Outcome — published with unusual honesty.** Pothole detection: **97% accuracy**. Trash and debris: **88%**, but with concerning misclassification of homeless encampments. Recreational vehicles: **70%**. **72-hour parking violations: unreliable** because the model couldn't track slight vehicle movement between scans. **Lived-in vehicles: only 12.5%** — effectively a failure. In Phase 2 (reported September 2025), the system flagged ~70% of issues *before* residents reported them, and detected 50% more non-pothole street hazards than residents did.

**Adoption.** Heavy public engagement: webinars, surveys, in-person outreach at Viva CalleSJ. Reviewed under San José's Digital Privacy Policy and AI Policy. **Data made open-source via the GovAI Coalition** — meaning Metro can read the actual evaluation rather than rely on a vendor pitch. The willingness to publish accuracy numbers below 50% on certain classes is the model practice here.

**Source.** https://www.itskrs.its.dot.gov/2025-b02015 and https://www.sanjoseca.gov/Home/Components/News/News/6926/4699

---

## Patterns I see

### Quiet interior automation succeeds; resident-facing chatbots are still risky

The cases with the strongest defensible outcomes — King County's overdose NLP, Seattle's CivCheck, TriMet's signal priority, AMP's MRF robotics — share three traits. They sit behind staff or sensors, not in front of the public. They automate work that was already manual and measurable. And they were procured against a clear baseline (hours per batch, days per permit, signal delay seconds, tons per hour) so success and failure were measurable from day one.

The opposite pattern — public-facing generative chatbots — has been bumpier nationally. NYC's MyCity bot was caught telling businesses they could break the law and was decommissioned in February 2026. SF 311 declined to build a chatbot at all after two evaluations found users defaulted back to live agents. Even the better-managed deployments (Denver's Sunny, Montgomery County's Monty 2.0) report 50% CSAT and modest self-service rates. Portland's permit chatbot team is restarting with different tools after Phase 1. **For Metro, the defensible first move is interior document automation, not a public assistant.**

### Governance frameworks must come with sanctioned tools, or shadow AI fills the gap

Multnomah County's email scan finding **171 employees already using ChatGPT** is the clearest example. Seattle's police accountability office in April 2025 had to recommend SPD write its own AI policy because a citywide policy didn't constrain a department where shadow tool use was already happening. The combinations that work are policy plus an enterprise-licensed alternative (Multnomah's Gemini, Portland's Copilot Chat Basic, San Francisco's Copilot Chat) plus a software-request channel that lets employees nominate new tools rather than feel banned. Policy without sanctioned tools just drives use offline.

### Phased cohorts and internal-first sequencing beat big-bang launches

Multnomah's three-cohort Gemini rollout, Seattle's reviewer-first CivCheck deployment, and San José's pilot-then-expand structure all share the same shape: **the AI's first users are the people whose judgment will validate it**, not the people it will eventually serve. Seattle's pause on citywide Copilot in March 2026 — despite a 2023 policy and 40 pilots — is the strongest negative evidence. Enterprise AI assistants reach into permissions, retention, and data-classification problems that pilots don't surface, and a city's data environment is rarely as clean as its policy. Sequencing matters more than ambition.

### Pay-per-outcome procurement de-risks capital-intensive AI

The most underappreciated pattern is contractual, not technical. AMP Robotics operates the Commerce City MRF under a **pay-per-ton contract** rather than selling robots. NCTCOG's cooperative TXShare RFP lets member jurisdictions buy pre-vetted AI without running their own procurements. Both shift integration and reliability risk to the vendor. The opposite pattern — Chicago's $53M ShotSpotter sole-source contract piggybacked on Louisville's, which cost the city heavily to exit — is the cautionary version. For any Metro decision involving capex AI (sortation, sensors, fleet telematics), **contract structure deserves as much attention as the model architecture**.

### The most transferable content-quality lesson: AI surfaces existing data debt

Across cases, the work that AI exposed was as valuable as the work it automated. Portland's permit chatbot project surfaced confusing and conflicting source content that staff hadn't been able to consolidate before. Seattle's CivCheck identified that 50–70% of correction comments were preventable at submission, recasting the permit-delay problem as an intake problem. King County's overdose pipeline forced data-field standardization that the state SUDORS database had needed for years. The honest framing: **AI projects are content, taxonomy, and process projects with a model attached.** Agencies that treat the model as the whole project tend to ship something brittle; agencies that treat it as forcing function for cleanup tend to ship something durable.

### Honest publication of failure is becoming the marker of mature programs

San José publishing **12.5% accuracy on lived-in vehicle detection**, Seattle publicly pausing its Copilot rollout, Multnomah County briefing the legislature on what didn't work, Montgomery County reporting 50% CSAT on Monty 2.0 — these are the agencies whose programs read as credible. The agencies still issuing only press-release-shaped wins are increasingly the ones running into audit, lawsuit, or quiet decommissioning later. For Metro, the most strategically valuable habit may be the simplest one: **publish the KPIs of every pilot, including the bad ones**, ideally before the vendor sees the data. It builds public trust, attracts peer collaboration through GovAI Coalition–style networks, and inoculates against the worst version of the failure cycle — pilots quietly killed only after media pressure.