---
title: "TRIPWIRE: A Dataset of Install-Time Environment Gates in Malicious npm and PyPI Packages"
authors: "Kavienan Jegatheesan (Co-Author)"
venue: "24th International Conference on Mining Software Repositories (MSR 2027), Data and Tool Showcase Track"
year: 2026
status: "submitted"
role: "Co-Author"
order: 4
---

Dynamic scanners for npm and PyPI install each package once, in a single sandbox. A malicious package that first checks its environment runs its payload only where the check passes, so the scanner can miss it. TRIPWIRE is a dataset of these install-time checks, which we call gates. Built from the Datadog and pypi malregistry malware corpora, it covers 243 campaigns of near-identical packages and analyses one package from each. Each gate records the value the code compares, how its conditions combine and an environment proposed for reaching each branch. Every claim cites hashed bytes of the package or of a file decoded from it. An LLM analyst writes each record, and we check each claim in it separately: a deterministic checker replays the cited evidence, and reviewers from two LLM families judge the claim from the cited code alone. No person labelled the data, and our results use only gates where neither the checker nor any reviewer contests that the check exists, what value it tests, what it guards or how its conditions combine. In a stratified sample, 18.6% of npm and 79.1% of PyPI packages with install code are gated, though most gated PyPI packages only check that a marker file is absent. Scored statically against five documented environments, the OpenSSF Package Analysis sandbox opens only 20.0% of gated campaigns, and 46 campaigns open only on a Windows CI runner. We release the records, verdicts, schema and tools, but no malware, to help scanner builders choose environments.
