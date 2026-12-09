# PhD Handoff: Belief Models, RL Learners, Results, and the Next Viewer Study

Date of this summary: 9 December 2026.
Purpose: give a new AI assistant everything it needs to (1) help prepare the upcoming supervisor meeting and (2) start the next simulation study, without re-reading earlier chats.

---

## 0. How to use this file (instructions for the AI reading it)

1. Read sections 1 to 3 first: they explain the system and where the research stands.
2. Sections 4 to 8 are the content of the upcoming presentation, already refined through a Q&A session with the researcher. Treat the "refined answers" as the agreed position. Do not re-introduce the corrected mistakes listed in section 9.
3. Section 10 is the next simulation study. This is the work to start now.
4. Writing style rules (section 13) are hard rules: in particular, never use em dashes or en dashes in any document written for the researcher.
5. Several facts still need confirmation from the researcher (section 12). Do not invent them. Ask.
6. Old viewer implementations (specific models used as viewers in earlier runs) have changed on the simulation PC. Do not rely on or emphasize earlier viewer model names unless the researcher asks. Talk in terms of viewer roles.

---

## 1. The research in one page

**Theme:** agentic, federated, zero-day-aware security for smart-home and IoT networks. The baseline from earlier work is called RAIDEN.

**The agent (a POMDP defender):**

- Every 5 seconds a traffic window is built (rates, timings, per protocol segment).
- Several frozen **viewers** (small detectors, each with a role) score the window.
- Each viewer score is calibrated (conformal p-values are the plan) and converted into belief **masses** over a frame of states.
- A **belief module** fuses the viewers' masses (Dempster, Yager, TBM, possibility, or others) into one belief.
- A **policy** reads the belief, the window features and the last action, and picks one rung of an **action ladder**: wait, rate-limit, temporary block, isolate and alert a human.
- A **reward** charges costs for missed attack traffic, wrongly cut legitimate traffic, and heavy actions.
- **PPO, DQN or DDQN** train the policy in a simulator. In the live home only the frozen policy runs. The belief is built outside the learner; the learner only reads it.

**Frame of states (design):** Normal (N), 7 known attack families from CICIoT2023 (DDoS, DoS, Recon, Web-based, Brute Force, Spoofing, Mirai), and U (an explicit "unknown attack" state). Belief block given to the policy in the design: masses on N, the 7 families, U, the "abnormal" group, Omega (no evidence) and K (conflict): 12 numbers.

**Current viewer roles:** normality (is the window normal?), attack (which known family?), hidden attack (read as: an attack the attack viewer cannot name; confirm with the researcher).

**Three symbols that must never be mixed:**

| Symbol | Meaning | Picture |
|---|---|---|
| Omega (Ω) | "I have no evidence"; neutral when fused | A witness who was not there |
| K, or m(∅) in TBM | The viewers disagree | One witness says red, the other says blue |
| U | A real attack from a family never trained on | A suspect not on the poster wall |

Agreed position: conflict (K) and ignorance (Ω) do **not** by themselves mean a zero-day. They point to one only in specific cases. U carries the "unknown attack" meaning.

---

## 2. Where the numbers stand

| Item | Value | Status |
|---|---|---|
| Best arm in the latest run | PPO reading the fused belief, normalized return 0.28, highest of all arms | Reported by researcher; normalization formula, seeds and arm list to confirm |
| Earlier first run (static replay) | DDQN about 0.23, PPO about 0.12 | Earlier roadmap note |
| Earlier "deployable" scores | About 0.4 to 0.5 | Earlier roadmap note |
| Oracle ceiling (policy given the true state) | 0.93 | Earlier roadmap note |
| Belief accuracy now | About 58% | Exact measure to confirm (read as: top state correct) |
| Possibility against TBM | Possibility about 4% higher | What it measures, which possibility rule, seeds: to confirm |

Diagnosis already reached: the loss is mainly in **perception** (viewers and their conversion to masses), not in the RL learner. A belief cannot be better than its viewers, and changing the RL algorithm cannot recover information the belief does not carry.

---

## 3. What was presented last time: the 7 belief methods

| # | Method | Plain idea | Gap it leaves |
|---|---|---|---|
| 1 | Bayesian, known states | One probability per state, Bayes' rule | Cannot say "I don't know" |
| 2 | Bayesian with U | Adds an unknown state with a prior | U's numbers are guesses |
| 3 | Dempster-Shafer, Dempster's rule | Mass on groups of states; Ω for ignorance | Divides conflict away, false confidence |
| 4 | Dempster-Shafer, Yager's rule | Conflict moved into Ω | Ignorance and conflict blur; order dependent pair by pair |
| 5 | EDL (Evidential Deep Learning) | Network outputs evidence counts; u = K/S | Can be confidently wrong on new attacks |
| 6 | Subjective logic | Opinion (b, u) from counts, base rate | No conflict number, no groups |
| 7 | Fuzzy logic (as converter) | Degree of fit to a vague word | Measures fit, not uncertainty |

The two gaps that motivate the next two methods: (1) where conflict goes; (2) how to fuse viewers that share data (correlated viewers).

---

## 4. Upcoming presentation: suggested order and the 60 second story

**Order:**

1. Bridge: the 7 methods and the two gaps.
2. TBM.
3. Possibility theory.
4. One comparison table of all 9 methods, then the "same message twice" slide.
5. DQN, DDQN and PPO.
6. Pipeline and arms.
7. Result: PPO with belief, 0.28.
8. Future work: 6G with PPO.

**60 second story:** Last time I presented seven ways to hold a belief about a hidden network state. They leave two gaps: where conflict between detectors goes, and how to fuse detectors that are correlated. TBM closes the first gap: it keeps conflict as mass on the empty set instead of hiding it. Since our frame already has U, that gives us a clean contradiction alarm. Possibility theory closes the second: its minimum rule never counts the same evidence twice. Then I compare the learners that act on a belief: DQN and Double DQN learn a score per action, PPO learns action probabilities in small clipped steps. We trained each learner with no belief, raw ML detector outputs, RNN memory, and our fused belief. PPO reading the fused belief scored highest, 0.28 normalized return. As future work we link this agent to 6G.

---

## 5. TBM (Transferable Belief Model)

**Key line for the slide:** TBM is the only method where "none of the above" is built into the math, as mass on ∅. Since our frame already has U, TBM's real extra for us is a clean contradiction alarm.

**Origin:** Philippe Smets, late 1980s; reference paper Smets and Kennes, Artificial Intelligence 66(2), 1994, pages 191 to 234.

**Two levels:** credal level (hold and combine beliefs: our belief module) and pignistic level (turn belief into betting probabilities only to decide: our policy).

**Math:**

- Mass function over subsets of the frame Ω, summing to 1. Classic Dempster-Shafer forces m(∅) = 0; TBM allows m(∅) > 0.
- bel(A) = sum of m(B) over non-empty B inside A; pl(A) = sum of m(B) over B that intersect A.
- Conjunctive rule (TBM's fusion): m12(A) = sum over B ∩ C = A of m1(B) × m2(C), including A = ∅. The mass on ∅ equals Dempster's conflict K.
- Dempster divides every non-empty mass by (1 minus K) and sets m(∅) = 0. Yager adds K to m(Ω). TBM keeps m(∅) = K.
- Pignistic transform: BetP(ω) = [1 / (1 minus m(∅))] × sum over sets A containing ω of m(A) / |A|.
- Why order never matters for the conjunctive rule: written as commonality numbers q(A) = sum of m(B) for B containing A, the rule is just q12(A) = q1(A) × q2(A), a plain multiplication.

**Worked example 1 (clash):** Viewer 1 {N} 0.9, Ω 0.1. Viewer 2 {D} 0.9, Ω 0.1.

| Rule | m(∅) | N | D | Ω | Reading |
|---|---|---|---|---|---|
| TBM | 0.81 | 0.09 | 0.09 | 0.01 | 81% of evidence collided |
| Dempster | 0 | 0.47 | 0.47 | 0.05 | Confident 50/50, clash hidden |
| Yager | 0 | 0.09 | 0.09 | 0.82 | Looks like "no evidence" |

BetP is identical for TBM and Dempster (N 0.49, D 0.49, S 0.01, U 0.01). The bet is a tie, but the credal level shows 81% contradiction.

**Worked example 2 (three viewers, order):** A {N} 0.6, Ω 0.4; B {D} 0.5, Ω 0.5; C {N} 0.5, Ω 0.5.
TBM in any order: ∅ 0.40, N 0.40, D 0.10, Ω 0.10. Dempster: N 0.67, D 0.17, Ω 0.17.
Yager pair by pair depends on order: (A, B) then C gives N 0.55, D 0.10, Ω 0.35; (A, C) then B gives N 0.40, D 0.10, Ω 0.50. Reason: the "move conflict into Ω" step after each pair is like rounding after every multiplication. Yager over all viewers at once (one grid, move the total conflict once) is order free.

**Strengths (refined):**

1. Conflict is its own number, kept inside the belief.
2. Open world by design: "none of the listed states" is part of the model. Others need a workaround (a U state, or a flag such as EDL's u or possibility's height). With U in our frame, this mostly becomes a clean contradiction alarm.
3. Ignorance (Ω) and conflict (∅) stay separate: watch when Ω is high, investigate when ∅ is high.
4. Order independence pair by pair (unlike Yager pair by pair).
5. No accuracy cost: class ranking equals Dempster's.
6. Matches the architecture: belief module = credal level, policy = pignistic level.
7. A full toolbox of combination rules inside one theory (section 7).

**Gaps (refined to match the U design):**

1. m(∅) has several causes: a miscalibrated viewer, a traffic shift, or an attack that fools one viewer. In our frame this is fine, because U carries the unknown-attack meaning and m(∅) only serves as a contradiction alarm. The gap bites only in the "TBM without U" arm.
2. m(∅) only grows if belief is carried across windows. With a fresh belief each window it cannot build up. If belief is later carried over time, fade it with the keep factor k or reset it (Ioannou, Louvieris and Clewley 2019 reset it at each new attack phase).
3. Assumes distinct sources: viewers that share training data or features fail on the same windows and get double counted. Fix to test: the cautious rule.
4. Cost grows as 2 to the power |Ω|: 9 states give 512 subsets, still small.
5. Masses are still design choices (conversion recipes, trust).
6. TBM alone does not improve classification; its value must show as a better alarm or a better policy input.

**Prior use in intrusion detection:** Raggad (WSEAS 2005, abstract only), Ioannou, Louvieris and Clewley (IEEE Access 2019, multi-phase TBM). Neither puts a learned RL policy on top (as far as found).

**Arms to test:** TBM with U and TBM without U; metrics: novelty AUROC on held-out families, false alarms at fixed detection rate, known-class accuracy, calibration, conflict readout.

---

## 6. Possibility theory

**Core idea:** "How surprised would I be if this were the state?" instead of "how likely is it?". Zadeh 1977 memo, 1978 Fuzzy Sets and Systems; developed by Dubois and Prade from the 1980s; echoes Shackle's "degrees of potential surprise".

**Math:**

- Possibility distribution π over states, values in [0, 1], max equals 1. 1 = not surprised, 0 = impossible. Values do not sum to 1.
- Π(A) = max of π over A. N(A) = 1 minus Π(not A).
- Π(A ∪ B) = max(Π(A), Π(B)); N(A) ≤ Π(A); if N(A) > 0 then Π(A) = 1. Each claim gets [N, Π], like [bel, pl]. Total ignorance = every π = 1.
- Relation to Dempster-Shafer: a possibility distribution is a belief function with nested focal sets; then plausibility = Π and belief = N.
- Relation to fuzzy: Zadeh set π numerically equal to a fuzzy membership, so fuzzy ramps read directly as possibilities.
- Relation to probability: for any compatible probability, N(A) ≤ P(A) ≤ Π(A).
- Wording rule: PPO picks actions by probability. Say "possibility" only for this theory.

**Worked example (one viewer):** Normal 1.0, DDoS 0.7, Scan 0.2, U 0.1. N(Normal) = 1 minus 0.7 = 0.3. N(not U) = 1 minus 0.1 = 0.9. "Some attack": Π 0.7, N 0.

**Why necessity exists (answer refined in session):** possibility alone only says what is not ruled out; it cannot tell "sure" from "can't tell".

| Situation | π for N, D, S, U | Π(Normal) | N(Normal) | Reading |
|---|---|---|---|---|
| Clear | 1.0, 0.1, 0.1, 0.1 | 1.0 | 0.9 | Normal, almost surely |
| Ambiguous | 1.0, 1.0, 0.1, 0.1 | 1.0 | 0.0 | Cannot tell |

For the agent: act mildly when an attack is possible (Π high), act hard only when it is necessary (N high). Court analogy: suspicion justifies questioning, proof justifies conviction. Π minus N = how unsure we are about that claim.

**Fusion:** possibility theory is a language; the minimum is only one fusion rule in it.

- Conjunctive minimum: π = min(π1, π2). Height h = max of the result; conflict = 1 minus h. Rescaling by h hides the conflict (same trap as Dempster), so save the conflict first.
- Clash example: Viewer 1 (N 1.0, D 0.3, S 0.1), Viewer 2 (N 0.2, D 1.0, S 0.1). Min = (0.2, 0.3, 0.1), h = 0.3, conflict 0.7. Rescaled: N 0.67, D 1.0, S 0.33.
- Disjunctive: max (at least one viewer reliable).
- Adaptive rule (Dubois and Prade 1994): π = max(π_min / h, min(1 minus h, π_max)). In the clash example: N 0.7, D 1.0, S 0.33.
- Product rule: reinforces for independent viewers (Benferhat and Sossai). Łukasiewicz: max(0, a + b minus 1), reinforces hard.

**The "same message twice" slide (corrected, fair version):** both viewers give DDoS 30% support. In Dempster-Shafer: {D} 0.3, Ω 0.7. In possibility: π(DDoS) = 1, all others 0.7, so N(DDoS) = 0.3.

| Rule | Support for DDoS after both |
|---|---|
| Dempster-Shafer: conjunctive, Dempster or TBM | 1 minus 0.7 × 0.7 = 0.51 |
| Possibility, product | 1 minus 0.7 × 0.7 = 0.51 |
| Possibility, minimum | 1 minus min(0.7, 0.7) = 0.30 |
| Dempster-Shafer, cautious | 0.30 |
| Possibility, Łukasiewicz | 1 minus max(0, 0.4) = 0.60 |

Lesson: reinforcement is a choice of rule, not of theory. Reinforcing rules for independent viewers; idempotent rules (minimum, cautious) for viewers that share data.

**Why 0.51 and not 0.3 × 0.3 = 0.09:** 0.09 is only the cell where both viewers said DDoS. When one says DDoS and the other says "don't know" (Ω), the cell still lands on DDoS, because {D} ∩ Ω = {D}.

| | Viewer 2: {D} 0.3 | Viewer 2: Ω 0.7 |
|---|---|---|
| Viewer 1: {D} 0.3 | D 0.09 | D 0.21 |
| Viewer 1: Ω 0.7 | D 0.21 | Ω 0.49 |

Total for D = 0.51. Shortcut: multiply the doubts (0.7 × 0.7 = 0.49), not the supports.

**Why the fusion rule matters for PPO:** window A: one viewer says DDoS 0.3, the other says nothing. Window B: two independent viewers both say DDoS 0.3. Minimum gives 0.30 in both, so PPO sees identical inputs and cannot learn to act harder in B. Product gives 0.30 and 0.51. If the fused number loses agreement, PPO cannot get it back (unless it also sees the separate viewer outputs).

**Strengths:** cheapest fusion (one min or max per state); idempotent (correlated viewers cannot inflate confidence); two-sided [N, Π] per claim; native home for fuzzy outputs; ignorance without a special symbol; a conflict number 1 minus h; with pure min and max, ranking is unchanged by a common increasing rescale of scores.

**Gaps (refined):**

1. With the minimum rule agreement cannot raise confidence; the product rule fixes that for independent viewers.
2. Nested evidence only: cannot hold separate evidence on a group such as {D, S}.
3. No counted-evidence number of its own. A viewer that counts (EDL vacuity u) can supply it by discounting: π' = max(π, u), so thin evidence pushes every state toward 1. (The researcher's point: this gap is filled by a viewer, correct.)
4. Rescaling after a clash can lift a weak state to 1.
5. Ties at 1.0 are common; needs a tie-break (necessity or the policy).
6. Under repeated min fusion the height only falls, so conflict only grows.

**Why possibility is rare in RL:** it exists as planning, not learning: possibilistic MDPs and POMDPs (Sabbadin from 1998; Drougard and colleagues, UAI 2013) for cases where belief or observation probabilities are imprecise for lack of data. General π-POMDPs remain intractable (belief space grows exponentially). Qualitative criteria lack decision power ("drowning effect"; lexicographic refinements by Ben Amor and colleagues). RL maximizes an expected return, and max and min have no expectation, so standard convergence results and policy gradients do not carry over. Deep RL tools assume probability distributions over actions. One positive: on a target recognition task with imprecise observations the possibilistic POMDP was ranked above probabilistic POMDPs. None of this blocks our design: the policy only reads possibility numbers as inputs.

**Prior use in intrusion detection:** Premaratne and colleagues (possibilistic anomaly detection for IEEE 802.11 industrial devices, abstract only); Arfaoui and colleagues 2006 (possibilistic networks beat Bayesian networks on DARPA 99, abstract only). None with RL found.

---

## 7. Combination rules, side by side (TBM toolbox)

Test cases: same message twice ({D} 0.3, Ω 0.7 from both); clash ({N} 0.9 against {D} 0.9).

| Rule | Assumes | Logic | Same message twice | Clash | Use when |
|---|---|---|---|---|---|
| Conjunctive (TBM) | All reliable and independent | AND, intersect | {D} 0.51 | ∅ 0.81 kept | Viewers read different data |
| Dempster | Same | AND, then divide by 1 minus K | {D} 0.51 | N 0.47, D 0.47 | Same, low conflict |
| Disjunctive | At least one reliable, unknown which | OR, unite | {D} 0.09, Ω 0.91 | {N, D} 0.81, Ω 0.19 | Clash and you cannot tell which to trust |
| Cautious (Denœux 2008) | All reliable, may share data | AND without double counting | {D} 0.30 | ∅ 0.81 (same as conjunctive) | Viewers share training data or features |

How the cautious rule works, plainly: it splits each viewer's belief into pieces of support, one per set, and for each set keeps the strongest piece instead of multiplying them. The same support twice stays the same; different supports still combine (so the clash result does not change). It is commutative, associative and idempotent.

The disjunctive rule never creates conflict (a union is never empty); it buys safety with vagueness.

Practical mix (suggestion): cautious inside a group of viewers that share data, conjunctive between groups.

---

## 8. All 9 methods compared

| Method | Layer | Ignorance | Conflict number | Groups | Fusion | Decision | Main weakness |
|---|---|---|---|---|---|---|---|
| Bayesian, known states | Belief language | None | None | No | Multiply, rescale | Highest posterior | No "I don't know" |
| Bayesian with U | Belief language | Guessed prior on U | None | No | Multiply, rescale | Highest posterior | U numbers are guesses |
| DS Dempster | Language and fusion | m(Ω) | K, divided away | Yes | Conjunctive, divide by 1 minus K | BetP | False confidence under conflict |
| DS Yager | Fusion | m(Ω) mixed with K | K into Ω | Yes | Conjunctive, K to Ω | BetP | Blurred; order dependent pair by pair |
| EDL | Viewer | u = K/S | None | No | None | Expected probability | Confidently wrong on new attacks |
| Subjective logic | Belief language | u from counts | None | No | Cumulative or averaging | P = b + a × u | No conflict, no groups |
| Fuzzy | Converter | None | None | No | AND min, OR max | Rule firing | Fit, not uncertainty |
| TBM | Language and fusion | m(Ω) | m(∅), kept | Yes | Conjunctive, no division | BetP after dividing by 1 minus m(∅) | m(∅) ambiguous, grows over time |
| Possibility | Language and fusion | All π = 1 | 1 minus h | Nested only | Min, product, max or adaptive | Rank by N or Π | Min cannot reinforce; numbers are design choices |

**Prepared answer: "Possibility scored about 4% higher than TBM. Why keep TBM?"**
Not because of reinforcement (possibility has the product rule). TBM's lasting edge is expressiveness: it holds evidence on any group of states and keeps contradiction as its own mass. Possibility holds only nested evidence, so it must approximate as more viewers speak about different groups. That is the scaling argument. Read the 4% as a clue: the minimum wins when viewers overlap, because it never double counts. Fair rematch: TBM with the cautious rule against possibility with the minimum. Then test, do not assert: scaling (add viewers, lineups L1 and L2) and learning (PPO return on each belief).

**Fair comparison rules:** compare within a layer (viewers against viewers, fusion rules against fusion rules); same viewers and converters for every fusion arm; equal tuning budget; separate tuning and evaluation seeds; thresholds on validation only; held-out families never used for tuning.

---

## 9. Corrections made in the session (do not repeat these mistakes)

1. **Unfair agreement example.** An earlier version compared π(DDoS) = 0.3 (which means DDoS is barely possible, evidence against DDoS) with {D} 0.3 (30% support for DDoS). The fair version is in section 6.
2. **"Possibility cannot reinforce."** Wrong as a statement about the theory. Only the minimum rule cannot; product and Łukasiewicz reinforce.
3. **"Open world: the frame need not list every family" as a unique TBM strength.** Refined: TBM is the only method where "none of the above" is formal (mass on ∅), but other methods reach it by workarounds (U state, EDL u, possibility height), and our frame already has U.
4. **TBM gaps stated as if U did not exist.** Refined in section 5.
5. **Yager "cannot take viewers in any order".** Refined: it can, but pair-by-pair results depend on order; all-at-once Yager is order free.
6. **Viewer model names.** Removed. Talk in roles; the implementations changed.

---

## 10. DQN, Double DQN and PPO (for the presentation)

- All three maximize discounted return G = sum of γ^k × r. Our rewards are costs; γ swept from 0.95 to 0.99.
- **DQN** (Mnih and colleagues 2013, Nature 2015): learns Q(s, a), picks the highest. Target y = r + γ × max Q_target(s', a'); loss (y minus Q(s, a)) squared. Replay memory, target network, ε-greedy exploration. Off-policy, discrete actions. Worked number: γ 0.9, reward minus 0.7, best next minus 0.2 gives target minus 0.88; old minus 1.5 with learning rate 0.1 moves to minus 1.438.
- **Double DQN** (van Hasselt, Guez and Silver 2015/2016): fixes over-optimism. Online network picks the next action, target network scores it. Example: true values all minus 1.0, estimates minus 1.3, minus 0.7, minus 1.1, minus 0.9; DQN uses minus 0.7 (0.3 too optimistic). Matters for rare high-U situations where heavy actions could be overrated.
- **PPO** (Schulman and colleagues 2017): actor gives action probabilities, critic predicts value. Advantage via GAE. Ratio ρ = π_new / π_old; clipped objective min(ρ × A, clip(ρ, 1 minus ε, 1 + ε) × A). Plus critic error and entropy bonus. On-policy: batch used for a few epochs then discarded. Clip example with ε 0.2: good action (A = +1.5) at ratio 1.5 earns at most 1.8; bad action (A = minus 2.0) at ratio 1.4 keeps the full minus 2.8.
- On-policy vs off-policy: DQN reuses old data (fewer environment steps), PPO is steadier with fewer interacting knobs.
- Expectation: DDQN does well when actions do not change the next window; PPO gains with delayed effects, drift and memory.

**Arms (what the policy reads):**

| Arm | Learner | Memory | Reads beyond window features and last action | Plain words |
|---|---|---|---|---|
| G1 | PPO | None | Nothing | PPO with nothing |
| G2 | RecurrentPPO (LSTM) | RNN | Nothing | PPO with RNN |
| G3 | PPO | None | Fused belief | PPO with belief (main arm) |
| G4 | RecurrentPPO | RNN | Fused belief | Belief plus RNN |
| G5 | PPO | None | Raw ML viewer outputs, stacked | PPO with ML |
| D1 | DQN | None | With and without belief | |
| D2 | Double DQN | None | With and without belief | |
| D3 | Recurrent DQN (optional) | RNN | Belief | |
| Random, Rule, Oracle | | | Coin flip; hand thresholds on U, Ω, K; true state | Floor, rival, ceiling |

Comparisons: G1 vs G3 = belief effect; G3 vs G5 = fusion vs raw ML; G2 vs G4 and G3 vs G4 = belief vs memory; G3 vs D arms with belief = learner effect; best vs Rule = does learning beat thresholds (Hammar and Stadler show optimal intrusion prevention policies have threshold structure); best vs Oracle = perception gap.

**Result slide wording:** "Under an identical environment, reward and tuning budget, PPO reading the fused evidential belief achieved the highest normalized return (0.28) among the tested arms." Keep each clause only if it held in the run. Show mean and spread over seeds (at least 10 seeds; fewer means "pilot"), random and rule baselines, oracle ceiling.

**Prepared hard answers:** 0.28 is a relative win; if the ceiling is near 0.93, it closes about 30% of it, so perception is the bottleneck. If PPO now beats DDQN while DDQN won before, name what changed; otherwise call it noise until seeds say otherwise. If scores dropped from 0.4 to 0.5, say whether the test became stricter.

---

## 11. Future work: 6G and PPO (searched and sourced in the session)

- 6G is not standardized yet. 3GPP approved TR 38.914 (6G scenarios and requirements) at RAN#112, June 2026. Release 21 opens with the 6G Work Item in March 2027; 80% checkpoint March 2028; Stage 2 freeze June 2028; Stage 3 freeze December 2028; code freeze March 2029. RAN#114 (December 2026) is expected to settle the migration option, the Release 21 package and the 6G Work Item scope. Commercial deployments expected around 2030.
- PPO already appears in 6G-era work: OpenRAN Gym (PPO-based xApps on a near-RT RIC), AE-MAPPO (attention multi-agent PPO for 6G RAN slicing: latency spike resolved in 18 ms, troubleshooting time cut 93%), Proactive-ISAC defense (PPO decides when to run ISAC probing against beam stealing; 92.8% mean attacker detection), MTD-secured O-RAN slicing (PPO hardened with moving target defense), "How to Poison an xApp" (backdoors in DRL xApps up to about 0.9 attack success; about 87% eMBB throughput loss on a live testbed), Trust-By-Learning (evidence theory plus meta-RL in 6G), BF-PPO (PPO with particle-filter belief on CAGE-2).
- Gap: none of the works found feeds PPO an evidential belief with an unknown-attack state, conflict and ignorance. Word it "not found in a limited search", never "first".
- Six links, cheapest first: (1) response layer above the radio (6G coexists with NB-IoT and LTE-M; battery-free devices on ambient IoT); (2) portability test on 5G-NIDD; (3) policy as an O-RAN app: our 5 s step matches the non-RT RIC loop (above 1 s, rApps), not the near-RT loop (10 ms to 1 s, xApps); (4) training in a network digital twin (closed loop); (5) federated PPO across edge sites; (6) ISAC sensing as an extra viewer, with TBM conflict flagging radio vs traffic disagreement.
- New risk: learned controllers are an attack surface; shadow-mode release gate needed.
- Do not claim: first PPO for 6G security; first belief plus RL in 6G; first belief-input PPO for cyber defense; any 6G result or 6G dataset; vision numbers like 1 Tbps or 0.1 ms.

---

## 12. Open items to confirm with the researcher

1. Normalization formula behind 0.28, seeds per arm, which arms ran, which fusion rule built the belief.
2. What changed between earlier runs (0.23 vs 0.12; 0.4 to 0.5) and the 0.28 run.
3. What the 58% belief figure measures.
4. What the 4% possibility advantage measures, which possibility rule, and seeds.
5. Exact meaning of the "hidden attack" role.

---

## 13. The next study: viewers first, then belief, then PPO

**Agreed principle:** fix the viewers before the fusion rule. A belief can only rearrange the evidence its viewers give, and the right fusion rule depends on how much the viewers overlap. Order: frame, roles, each viewer alone, their overlap, conversion to masses, fusion rule, policy.

### 13.1 Diagnostics on the current setup (before changing anything)

| Check | How | What it tells you |
|---|---|---|
| Best single viewer against "any viewer right" | Per window: does each viewer alone support the true state; does at least one | "Any right" near 58%: information missing, add roles or data. Far above: conversion or fusion loses evidence |
| Oracle swap per role | In the label-aware reference version, replace one role at a time with a perfect copy | The role whose perfect copy lifts belief most is the bottleneck |
| Error overlap | Count windows where two viewers are wrong together | High: cautious or minimum inside that pair. Low: conjunctive or product |
| Decision-level accuracy | Score belief at the level the policy needs: normal, known attack, unknown | The 9-state 58% may understate what the agent gets |

### 13.2 The role menu

| Role | Question | Learns from | Speaks about |
|---|---|---|---|
| Normality | Is this window normal for this home? | Benign only | {N} or "not N" |
| Any attack | Is it an attack at all? | Known families vs benign, binary | "not N" |
| Family | Which known family? | Known families | A family or a set of families |
| Unknown (hidden attack) | Unlike every known family? | Distances to known-family prototypes | {U} or nearest family |
| Timing | Bursts, beacons, slow drips? | Benign timing | "not N" |
| Sequence | Does this window follow from the last ones? | Benign sequences | "not N" |
| Relations | Fan-out, new peers, many-to-one? | Benign baseline plus rules | Groups such as {Recon} or {DoS, DDoS} |
| Protocol rules | Broken protocol rules? | Specifications | Named families when a rule fires, else Ω |
| Device profile | Is this device still itself? | Per-device benign history | "not N" for that device |
| Herd | Do same-type devices behave like this? | Same-type devices | "not N" |
| Drift referee | Is the change benign (new device, update, time of day)? | Long benign history | Lowers trust in normality; no mass |
| Evidence amount | How much evidence did the viewer see? | Counts (EDL style) | More Ω when thin, by discounting |

### 13.3 Model and role grid (test every model in every role it can fill)

A model can win one role and lose another (for example LightGBM may beat TabNet as the family viewer and still lose the unknown role).

| Model | Roles to test |
|---|---|
| LightGBM, XGBoost, Random Forest | Any attack, family, unknown (distance on leaf embeddings), relations (graph features) |
| TabNet | Any attack, family, unknown (embedding distance) |
| 1D-CNN | Any attack, family, unknown, sequence |
| LSTM, GRU | Any attack, family, sequence residual, timing |
| Transformer on flows | Any attack, family, sequence |
| Autoencoder, variational autoencoder | Normality, unknown (reconstruction), sequence (LSTM autoencoder) |
| Isolation Forest, LOF, Deep SVDD | Normality, unknown |
| One-Class SVM, KitNET | Normality |
| Prototype, Mahalanobis, kNN distance | Unknown, on top of any family model's embeddings |
| Energy score, OpenMax | Unknown, on top of a neural family model |
| Siamese or contrastive network | Family, unknown |
| EDL network | Any attack, family, evidence amount |
| HMM, MMPP, periodicity detector | Timing |
| Graph neural network (E-GraphSAGE type), fan-out rules | Relations |
| Zeek or Suricata style rules | Protocol rules |
| Device fingerprint model | Device profile (CICIoT2023 has per-device identifiers) |
| Drift detectors (ADWIN, KS test on features) | Drift referee |
| Newer: traffic foundation models, LLM-based detectors, diffusion anomaly detectors | Any attack, family, unknown (exploratory) |

Note: a literature search for published numbers, how many viewers fusion papers use, and unused viewer types was planned but did not run (usage limit). Run it before writing the related-work section. Do not quote accuracy or AUROC values from memory.

### 13.4 Shuffling learned and unlearned families on CICIoT2023

1. **Leave one family out:** 7 runs. Each category (DDoS, DoS, Recon, Web-based, Brute Force, Spoofing, Mirai) takes a turn as unseen: removed from training, tuning and calibration.
2. **Leave two out:** pairs from different stages (for example Recon with Spoofing).
3. **Harshest:** train on one family, test on each of the others (7 by 7 matrix).
4. Every cell reports seen-family and unseen-family results separately.

### 13.5 What each model and role cell records

| Group | Metrics |
|---|---|
| Detection | Accuracy, macro F1, AUROC, detection at 1% false alarms |
| Unseen families | Novelty AUROC, detection at 1% false alarms on the held-out family |
| Trust | Calibration error (ECE) after conformal calibration |
| Cost | Training time, latency per 5 s window, memory, hub deployable or not |
| Practicality | Implementation complexity (1 to 5), labels needed or benign only |
| Fusion fit | Error overlap with every other role's best model |

Seeds: 5 for screening, 10 for finalists.

### 13.6 Picking winners

1. Rank by each role's main metric: unseen-family detection at 1% false alarms (unknown, normality); macro F1 (family); AUROC (any attack).
2. Drop models that cannot run within one 5 s window on a hub.
3. Prefer the model whose errors overlap least with the other roles' winners.
4. Keep a runner-up per role.

### 13.7 Lineups to build from the winners

| Lineup | Viewers | Idea | Start with fusion | Datasets |
|---|---|---|---|---|
| L0 Baseline | Normality, attack, hidden attack | Today | As now | CICIoT2023 |
| L1 Split attack | Normality, any attack, family, unknown | Separate "is it an attack" from "which one" | TBM with U; cautious between any attack and family | CICIoT2023, Edge-IIoTset, TII-SSRC-23 |
| L2 Different senses | Family, timing, relations, protocol rules, normality | Different data slices, less error overlap | Conjunctive or product | CICIoT2023, Edge-IIoTset, TON_IoT; 5G-NIDD for portability |
| L3 Device aware | Device profile, herd, family, unknown | A compromised device stands out against its own past | TBM with U | CICIoT2023, CIC IoT 2022, CICIoMT2024; Deakin and NIMS benign |
| L4 Stage aware | One detector per stage (recon, intrusion, control, impact), unknown | A new family still passes known stages; the ladder needs stage | TBM over {N, Recon, Intrusion, Control, Impact, U} | CICIoT2023 mapped, TON_IoT, Das and Nair |
| L5 Shift aware | Normality, family, unknown, drift referee | Benign change vs attack | TBM with U plus discounting | Deakin, NIMS, CICIoT2023 with injected drift |
| L6 Per protocol | IP/Wi-Fi, Zigbee, Z-Wave, BLE, MQTT viewers plus cross-protocol referee | Paper 3 | Cautious inside a protocol, conjunctive across | BCCC-IoT-IDS-Zwave-2025, CIC IoT 2022, CICIoMT2024, SHARP (later) |

CICIoT2023 to stages (for L4): Recon to Recon; Brute Force, Web-based, Spoofing to Intrusion; DoS, DDoS, Mirai (botnet floods) to Impact; no control-channel class in CICIoT2023 (needs TON_IoT backdoor or a multi-stage set).

Hypotheses (not results): L1 is the cheapest lift on held-out families; L2 helps most if viewers currently fail together; L4 helps the agent most because the ladder needs the stage; L5 lowers false alarms on long benign runs.

### 13.8 Then 5G-NIDD

Take winners and runners-up to 5G-NIDD (floods, slow-rate DoS, scans: maps to DDoS, DoS, Recon). Two runs: retrain on 5G-NIDD, and transfer from CICIoT2023 with a documented feature mapping. The question is whether the ranking per role survives, not whether scores stay equal. Expect a drop; cross-dataset transfer has collapsed before without adaptation.

### 13.9 Then fusion, then PPO

Fusion arms on the best two lineups: Dempster, Yager (all at once), TBM with U, TBM without U, TBM cautious, possibility minimum, possibility product, plain averaging, best single viewer. Report 9-state and decision-level belief accuracy, novelty AUROC of U, conflict readout. Then PPO (and DDQN) on the best two lineups with the same seeds and budget.

### 13.10 Two-week schedule

| Days | Work |
|---|---|
| 1 to 2 | Clean, audit, split CICIoT2023; build 5 s windows; freeze the rotation splits |
| 3 to 6 | Cheap models in every role |
| 7 to 9 | Heavy models (TabNet, Transformer, GNN, Siamese, EDL) |
| 10 | Rotation summary: seen against unseen per model and role |
| 11 to 12 | Error overlap matrix, oracle swap, winners, lineups |
| 13 to 14 | 5G-NIDD runs |

### 13.11 Rules for every viewer and experiment

- Build features from fields every dataset has (timestamps, addresses, ports, sizes, flags); rebuild windows from raw pcap where possible, so a lineup runs on every dataset.
- Calibrate each score (conformal p-values) before turning it into mass.
- Every viewer may abstain: outside its competence it gives Ω.
- Every viewer reports its evidence amount, so thin evidence becomes Ω by discounting.
- Clean pipeline order: read, clean, audit, split first (held-out families chosen before tuning), preprocess on training split only, imbalance handling on training split only.
- Two versions of every pipeline: a label-aware reference (diagnostic only, never reported as a result) and the deployable version.
- Per experiment: one main dataset, one cross-dataset test, one benign set. Never tune on held-out families or the cross-dataset set.

---

## 14. Datasets shortlist

| Use | Datasets |
|---|---|
| Main | CICIoT2023 (105 devices, 33 attacks in 7 categories, per-device identifiers) |
| Cross-dataset | Edge-IIoTset, TII-SSRC-23, TON_IoT, X-IIoTID |
| Portability (5G) | 5G-NIDD (Oulu test network; floods, slow-rate DoS, scans) |
| Device and benign calibration | Deakin IoT Traffic (24 devices, 119 days, benign), NIMS benign (device states), NIMS converged set |
| Multi-protocol (Paper 3) | BCCC-IoT-IDS-Zwave-2025, CIC IoT 2022, CICIoMT2024, SHARP |
| Multi-stage | Das and Nair (MITRE Caldera scenarios), TON_IoT backdoor |

Check before relying on any dataset: license, raw pcap availability, per-device identifiers, time ordering, benign share, family distinctness, feature mapping across datasets.

---

## 15. Writing and working style (hard rules for the AI)

- Never use em dashes or en dashes in writing for the researcher. Use commas, colons, parentheses, or "to" for ranges.
- Plain words, short sentences, worked numeric examples. The researcher prefers direct, decisive answers and bold ideas over small tweaks.
- Mark hypotheses as hypotheses. No "first" claims without a database sweep. Verify every citation before it goes into a paper.
- Working stance: a weak result is a signal to investigate, not a verdict; change one thing at a time and log it.

---

## 16. Key sources

- Smets and Kennes (1994), The Transferable Belief Model, Artificial Intelligence 66(2).
- Denœux (2008), cautious rule, Artificial Intelligence.
- Zadeh (1977/1978), Fuzzy Sets as a Basis for a Theory of Possibility.
- Dubois and Prade (1994), Possibility theory and data fusion in poorly informed environments.
- Benferhat and Sossai, Merging uncertain knowledge bases in a possibilistic logic framework (product vs minimum).
- Ioannou, Louvieris and Clewley (2019), Markov Multi-Phase TBM, IEEE Access.
- Sabbadin (1998 onward), possibilistic MDPs and POMDPs; Drougard and colleagues (UAI 2013); Ben Amor and colleagues (lexicographic refinements).
- Mnih and colleagues (2013, 2015), DQN; van Hasselt, Guez and Silver (2015/2016), Double DQN; Schulman and colleagues (2017), PPO.
- Hammar and Stadler (2022), Intrusion Prevention through Optimal Stopping; Le and Stadler (2025), BF-PPO on CAGE-2.
- 3GPP TR 38.914 news (June 2026); IEEE ComSoc Release 21 timeline; Keysight TSG#112 takeaways.
- OpenRAN Gym; AE-MAPPO (2026); Proactive-ISAC defense (2025); MTD-secured O-RAN slicing (2023); How to Poison an xApp (2025); Trust-By-Learning (2025); BlueSky AI-native 6G vision (2026); DRL for 6G AI-RAN survey (2026).

The companion Claude Doc "Meeting Prep Q&A: TBM, Possibility Theory, PPO vs DQN vs DDQN, and 6G" holds the same content with diagrams and links, plus a "Viewer lineups to test" tab.
