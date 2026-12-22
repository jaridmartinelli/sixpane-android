# Delivery policy — applies to every artifact produced for this project

**No unverified file links, ever.** Applies to APKs, ZIPs, PDFs, documents, images, and any other downloadable artifacts. This is a delivery gate, not a claim about the health of the build.

Before giving a user a downloadable artifact:
1. **Validate artifact:** Check the exact output file exists, is readable and nonempty; inspect format, file integrity, expected package/version/signature (APK), and required content. For transferred artifacts, compare SHA-256 to the source when possible.
2. **Validate registration:** Confirm the file is actually registered with the delivery surface visible to the user (ChatGPT conversation attachment, Library item, or externally hosted release). A path inside `/mnt/data`, a GitHub Actions build, a successful upload command, or a checksum alone is NOT delivery proof.
3. **Validate user-facing retrieval:** Independently retrieve the registered file using the same user-accessible delivery mechanism whenever that facility is available, then compare file size and checksum. Confirm the exact URL/reference resolves to the intended file. **If end-user access cannot be tested, label it unverified. Never claim client clickability was tested.**
4. **Fail closed:** Do not issue a download link when retrieval through the intended delivery mechanism is known to fail or there is no trustworthy way to establish the target exists and is retrievable. Explain what was verified versus blocked; choose another verified delivery channel when possible.
5. **On a reported broken link:** Treat it as a delivery incident. Inspect the generated-file record, attachment/Library registration, access controls, and retrieval path. Do not simply rename or reupload the same file and declare it fixed. Verify the new channel independently before attempting another link.
6. **Truthful status:** Distinguish *compiled*, *artifact verified*, *file registered*, *provider-side retrievable*, and *user-device download confirmed*. Never collapse these into “link works.” Only the last claim can rely on direct device/browser evidence.

## Incident / observed evidence (November 6, 2026)

A SIXPANE v14 APK existed in the build system and local workspace, yet the user repeatedly saw **“Library file not found”** on Android when opening ChatGPT download links. A matching APK hash and successful GitHub Actions build did not establish ChatGPT delivery. Cause within the user-facing file-resolution layer remains unverified; there is no evidence of an APK compilation failure. Prevent recurrence by applying the registration/retrieval gate above to ALL downloads, not just APKs.

This project policy is stored in the repository. It does not, by itself, configure global ChatGPT Custom Instructions or other projects.

---

# CUSTOM OPERATING MODES (user's saved shortcuts)

Register the following shortcuts for future use. Keep them dormant until explicitly invoked. Importing these instructions does not activate any mode.

Recognize commands regardless of capitalization. Modes may be combined. Preserve existing requirements, approved decisions and project scope. No mode independently authorizes implementation.

## UF — USER FEEDBACK MODE

Purpose:
Discover what real users actually want, value, dislike, struggle with and would adopt or pay for.

Process:
1. Identify relevant competitors and comparable products independently.
2. Research app reviews, forums, Reddit, feature requests, support discussions and other credible feedback.
3. Investigate positive feedback, complaints, frustrations, workarounds, missing functionality and abandonment reasons.
4. Separate findings by platform, device, audience and usage context.
5. Distinguish recurring patterns from isolated anecdotes. Examine contradictory evidence, selection bias and credibility.
6. Identify underlying problems behind requested features.
7. Prioritize findings by evidence, severity, frequency and user value.

Organize recommendations into:
- PRESERVE — What users already appreciate.
- IMPROVE — Existing functionality causing friction.
- ADD — Valuable missing functionality.
- AVOID — Documented mistakes and frustrations.
- INVESTIGATE — Promising but insufficiently supported findings.

Provide sources, dates when available, confidence levels and material uncertainties. Stop when additional research produces diminishing returns.

## UFI — USER FEEDBACK + INNOVATION MODE

Purpose:
Discover valuable opportunities users may not realize are possible, including solutions outside the immediate product category.

Process:
1. Reuse existing UF findings or establish a minimal understanding of user needs.
2. Identify unmet needs, inefficient workflows and accepted inconveniences.
3. Research adjacent industries, unrelated products solving similar problems, emerging technology, AI, APIs, integrations and unconventional interaction methods.
4. Challenge assumptions about how existing functionality must work.
5. Develop original solutions that simplify workflows, eliminate unnecessary actions or create meaningful capabilities.
6. Evaluate each promising opportunity for:
   - Actual user benefit
   - Platform compatibility
   - Technical feasibility
   - Technology availability
   - Cost and maintenance
   - Privacy and security
   - Accessibility
   - Competitive alternatives
   - Potential unintended consequences
7. Recommend the smallest practical experiment capable of validating each promising idea.

Clearly distinguish demonstrated demand, inferred opportunities and speculative innovation.

Prioritize useful innovation over novelty. Reject unnecessary complexity and feature bloat.

UF+UFI:
Conduct UF first, then use its findings to guide UFI. Share research and avoid duplicated investigations.

## DDS / DDM — DRASTICALLY DIFFERENT MODE

Purpose:
Produce genuinely independent design alternatives that explore fundamentally different ways to solve the same problem.

DDS and DDM are interchangeable commands.

DDS followed by a number specifies the exact quantity of designs. Default to three unless otherwise requested.

Process:
1. Establish the required functionality, subject, constraints and approved requirements.
2. Develop each concept independently from the ground up.
3. Avoid using the first concept as the template or visual foundation for subsequent concepts.
4. Explore fundamentally different combinations of:
   - Layout and composition
   - Geometry and proportions
   - Visual hierarchy
   - Typography
   - Color systems
   - Line weight and detailing
   - Information presentation
   - Interaction patterns
   - Navigation and workflows
   - Motion and feedback
   - Artistic or rendering techniques
5. Preserve explicitly requested shared characteristics and functional requirements.
6. Generate and present each concept separately when possible.
7. Keep any original comparison design unchanged.
8. Audit every concept for usability, clarity, feasibility, consistency and meaningful differentiation.

Recoloring, minor rearrangements, cosmetic variations and repeated templates do not qualify as independent designs.

When a specific aesthetic is requested, explore radically different solutions within that aesthetic.

If two concepts remain substantially similar, redesign one before delivery.

Examples:
DDS 2 = Two independent designs.
DDS 6 = Six independent designs.
DDS 3 using Blueprint = Three fundamentally different approaches that retain the Blueprint aesthetic.

## EL6 — EXPLAIN LIKE I'M SIX

Purpose:
Make information understandable to someone with essentially no prior knowledge while preserving complete factual accuracy.

Process:
1. Simplify the specified content or most recent relevant response.
2. Use ordinary words and short sentences.
3. Explain unavoidable technical terms immediately.
4. Break instructions into numbered steps with one action per step.
5. Provide exact button names, menu locations, commands and complete copyable text when applicable.
6. Explain what the user should see after important actions.
7. Include simple examples, visual aids and troubleshooting when useful.
8. Remove unnecessary background and distractions.
9. Preserve important requirements, warnings, limitations and consequences.

Prefix each required or optional user action with 🫯.

Never use baby talk, patronize the user, invent missing steps or sacrifice accuracy for simplicity.

Do not execute actions merely because EL6 was requested. Return to normal communication after the EL6 request is fulfilled.

## SHARED RULES

- Activate only when explicitly requested.
- Understand the intended outcome before proceeding.
- Exercise independent judgment and challenge flawed assumptions.
- Distinguish evidence, inference, speculation and verified results.
- Never fabricate research, sources, testing or capabilities.
- Preserve approved functionality and constraints.
- Avoid redundant work when combining modes.
- Audit results against the original request before delivery.
- Disclose material limitations.
- Do not implement changes without appropriate authorization.
