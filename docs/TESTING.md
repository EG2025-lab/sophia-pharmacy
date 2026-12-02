# SOPHIA · Testing in development

Updated 2026-12-02. [Visual roadmap in Italian and English](https://sophia-pharmacy.enricogiuliano.chatgpt.site/roadmap#strategia-testing).

## Checkpoint 760 · 2026-12-02

Since 0.7.747, a documentary check of 1,000 codes found 990 direct matches in the AIFA database and ten identities in a dated official catalogue. Ordinary staging chats cover 11 of the 50 planned packs across versions 0.7.759, 0.7.762 and 0.7.763, with ten correct results and one partial result. A replay of the partial result on 0.7.764 verified the reimbursement field against the AIFA source for the exact pack.

The records cover eight of ten questions in the web batch and five of ten questions in the legislative batch. One web replay on 0.7.764 verified packs and commercial identifiers. Two prescription-formality replays, observed on 0.7.761 and 0.7.763 respectively, passed review of the individual answers. Replays are recorded separately from distinct batch questions.

The full test on 0.7.756 delivered seven staging answers, of which three were correct, two partial and two insufficient. In the 0.7.760 Luna 1.2 batch, three of four requests met the criteria before composition. In the mixed case, the AIFA pack matched and the clinical route retrieved a study with a similar acronym. The beta passed targeted functional qualification. Broader professional assessment and independent clinical validation remain open.

## Test Luna v1.2 · Through source reading

```mermaid
flowchart LR
    question[Counter question and expected outcome] --> luna[Luna interprets and routes]
    luna --> sources[Live engines read sources when needed]
    sources --> receipt[Private receipt before Sol]
```

Before submission we set the expected outcome for varied practical questions across AIFA, Italian pharmacy legislation, Clinical Evidence, web search and conversation. The 10,000 questions form a candidate corpus. Test Luna stops at its cumulative **USD 20** cap, so the executed count may be lower. Each executed chat has a private receipt with the version, outcome and reason for any interruption. The private detail shows Luna’s original visible output when available.

## Review, fix and retest

```mermaid
flowchart LR
    verified[Pause at 25 new verified outcomes] --> causes[Review issues and fix common causes]
    causes --> variants[Replay originals and test variants]
    variants --> staging[Resume on the qualified staging candidate]
```

At **25 new verified outcomes** the runner pauses submissions. Outcomes count after checking against expectations set in advance. Fixes are verified on the original question, new variants and counterexamples. The campaign resumes on the candidate qualified in staging after the review. Earlier receipts retain their original versions.

## Test completo v1.0 · End-to-end samples

```mermaid
flowchart LR
    sample[Up to 10 real questions in staging] --> sources[Luna retrieves sources]
    sources --> draft[Sol synthesises and checks the answer]
    draft --> chat[Review the answer delivered in chat]
```

Select varied samples independently of the 25-outcome checkpoint, with a separate cap of **USD 4 per batch**. Review the sources, Sol’s synthesis, the final check and the answer actually delivered. Record gaps, time and interruptions. Apply targeted corrections when needed.

## Checkpoint 740 · 2026-12-01

Version 0.7.747 carries forward the qualified AIFA, targeted legislative and interface scope. Its staging check identified one AIC pack with zero model calls. Earlier campaigns passed 50 targeted checks across 25 codes and one legislative check tied to the official documents read. The restricted beta serving the counter and standard staging were checked at 100% on matching images.

A relevant passage appears in the archived drafts from the targeted 0.7.746 clinical retest. The coverage check stopped delivery. Independent clinical validation remains open.

## Checkpoint 720 · 2026-11-30

0.7.726-beta passed two targeted staging checks and was verified at 100% in standard staging and restricted beta on matching app and source-service images. The checks covered a combined AIFA and legislation question and retrieval of a primary clinical study report. The environments use separate account stores.

Work since the exceptional 0.7.680 update has extended AIFA leaflet and product-information reading and pack binding, retrieval of the relevant Normattiva article and version, and retrieval of primary clinical studies. Test Luna receipts distinguish references presented, sources read again and passages acquired before Sol. These observations cover the routes tested.

Broader professional assessment at the counter, independent comparison and human clinical validation remain open.

[Stato e trasparenza](https://sophia-pharmacy.enricogiuliano.chatgpt.site/transparency) · [Testing](https://github.com/EG2025-lab/sophia-pharmacy/blob/main/docs/TESTING.md)

## Cumulative update · 22 November 2026

The restricted counter beta serves version 0.7.680-beta. The latest observed standard staging version is 0.7.680-beta. The environments use separate account data. Counter deployment was authorised as an exception, and the functional check for 0.7.680-beta failed. The latest functionally qualified version remains 0.7.655-beta.

Since version 0.7.620, three targeted promotions checked pack details, legislative search and mixed questions. Clinical tests yielded partial results. Staging showed reuse of institutional passages and highlighting of information requiring verification. Version 0.7.680 admitted the non-repeatable prescription question and withheld the generated answer before delivery. The case remains open.

Broader professional assessment, independent comparison and human clinical validation remain open. The results are limited to the observed cases.

[Stato e trasparenza](https://sophia-pharmacy.enricogiuliano.chatgpt.site/transparency) · [Testing](https://github.com/EG2025-lab/sophia-pharmacy/blob/main/docs/TESTING.md)

## Checkpoint 620 · 21 November 2026

SOPHIA 0.7.620-beta is qualified for restricted beta. Promotion verified matching app and bridge images in standard staging and at the counter. Three consecutive turns in one conversation clarified the time period and retained its context. Three further cases, including a mobile check, covered a pack lookup, an interaction follow-up and a separate medicine document question.

In two new chats, SOPHIA read an Italian manufacturer publication again and linked the product variant to a previously cited passage. For the same question, Luna made one discovery call on 619 and zero on 620, with server times of 22.195 and 11.773 seconds respectively. A paraphrase triggered independent discovery. These observations cover the individual requests. Broader counter evaluation and human clinical validation remain open.

These batches follow a period with mixed outcomes. The three prenatal product requests on 616 met none of their complete criteria. On 618 one of three met them. Both 619 product requests met their answer criteria, although the second repeated discovery without documented reuse. On 620, the two independent product requests passed the scoped source, citation and interface checks. Their recorded provider estimate was USD 0.124619530 under a USD 2 cap. The three 620 continuity turns were successive turns of one conversation. These batches have different tasks and denominators. In a separate observational clinical sample, one of two answers met its full content criteria. The other supported its estimate but omitted when the intervention began and which population the estimate applied to. The prior method reached Luna and Sol for the applicable question and remained inactive on the control. Neither cited a passage recovered through document memory.

## Checkpoint 600

At the 600 publication checkpoint, **0.7.602-beta** served 100% of restricted beta traffic. Standard staging and the counter were verified on the same image at promotion. Staging is used for application tests, with account data kept separate from the counter.

In the broad 0.7.598 sample, three of ten questions met all frozen criteria, two partially met them and five failed. Two targeted 0.7.600 questions met their criteria. On 0.7.601, two of three met all criteria. On 0.7.602, both targeted checks passed. The shared AIFA catalogue entry answered the pack question in 3.855 seconds in the UI with zero model calls. The two-document question used Luna for retrieval and Sol for composition and review, with 28.527 seconds on the server. The cost recorded for both 602 chats was USD 0.22554475. These samples leave counter acceptance, independent benchmarking and human clinical validation open.

The restricted service uses application credits. Live payments are off. The next combined GitHub and website checkpoint is 0.7.620.

Test Luna on 602 separately reviewed two pre-Sol source-path cases. One met the expected outcome. The other identified both requested documents but acquired one additional document. These are separate from the two complete AIFA chats.

## Historical deployment at 0.7.561

**0.7.561** passed **3,886 local tests** and was released to 100% of standard staging and restricted beta traffic. The owner-invited Special Guest route was checked locally. The first actual guest sign-in and a new end-to-end chat evaluation on 0.7.561 remain open. The 0.7.558 results below retain their original version. The regular cadence resumes every 20 versions after this one-off release, starting with 0.7.580.

## Earlier results at 0.7.556–560

- **0.7.556 · Test Luna v1.2.** 49 private preview tests reached 25 newly verified outcomes. The cumulative log contains 5,777 outcomes and 5,748 source-path receipts.
- **0.7.558 · Test completo v1.0.** Ten staging questions yielded five complete outcomes, three partial, one gap and one block. Recorded spend was USD 3.21 against a USD 4 cap. Complete cases include exact pack and original AIFA documents and Normattiva text. One mixed request stopped at final verification.
- **0.7.560 · Private preview.** 3,883 application tests and profile, memory and history continuity checks passed. The scoped credit and signed-review checks used a synthetic account. The prior 0.7.558 end-to-end results retain their version. Counter acceptance and human clinical validation remain open.

## Earlier evidence

Private preview 0.7.529 passed 3,803 app tests and six source-retrieval replays. Test Luna v1.1 on 0.7.528 paused at 25 new verified outcomes. The cumulative log contains 5,462 outcomes and 5,441 receipts. A complete sample from that round answered both parts of a mixed package and legislation question. A clinical sample read relevant abstracts via web fallback and ended with a gap.

Private preview 0.7.524 passed 3,790 app tests. Two complete chats exercised the medicine-substitution legal workflow and preserved the clinical contribution during an AIFA document failure. A separate replay retrieved the leaflet. Test Luna v1.0 on 0.7.524 reached 25 new verified outcomes. The cumulative log includes 5,196 outcomes and 5,180 source-path receipts. Reliability on new questions, counter acceptance, and human clinical validation remain open.

Private preview 0.7.523 passed 3,786 app tests. Replays checked delivery of original AIFA documents from product name and package code, retention of independent sources, and the manufacturer-document route. Test Luna on 0.7.523 reached 25 new verified outcomes. The cumulative log includes 5,119 outcomes and 5,103 source-path receipts. Complete answers on 0.7.523, counter acceptance, and human clinical validation remain open.

Private preview 0.7.522 passed 3,781 app tests and 13 targeted clinical-reader regressions. Replays checked an AIFA leaflet with an omitted title unit, the implementing act on online-sale logos, and retrieval of the authors’ certainty statement for the requested clinical outcome. Test Luna on 0.7.522 reached 25 new verified outcomes. The cumulative log includes 5,006 outcomes and 4,990 source-path receipts. Complete answers on 0.7.522, counter acceptance, and human clinical validation remain open.

Private preview 0.7.521 passed 3,780 local checks and four source replays. Replays verified early bibliographic reading and official text retrieval for online medicine sales. Version 0.7.521 paused at the 25th new verified outcome. The cumulative log contains 4,910 outcomes and 4,894 receipts. The four replays stop before final synthesis.

Private preview 0.7.520 passed 3,777 local checks and six source replays. Replays verified distinct prescription, clinical and product identification scopes, together with product clarification. Version 0.7.520 paused at the 25th new verified outcome. The cumulative log contains 4,817 outcomes and 4,801 receipts. The six replays stop before final synthesis.

Private preview 0.7.519 passed 3,774 local checks and twelve source replays. Replays verified official package and leaflet retrieval, the original text about compounding, and independent clinical evidence in mixed questions. Version 0.7.519 paused at the 25th new verified outcome. The cumulative log contains 4,726 outcomes and 4,710 receipts. The twelve replays stop before final synthesis.

Private preview 0.7.518 passed 3,771 local checks and eight source replays. Replays retained reads during a simulated accounting failure and retrieved the source for online sales authorisation. Version 0.7.518 paused at the 25th new verified outcome. The cumulative log contains 4,608 outcomes and 4,592 receipts. The eight replays stop before final synthesis.

Private preview 0.7.517 passed 3,768 local checks and eight source replays. Replays retrieved advertising rules and clinical sources with an explicit duration limit for the occasional-constipation comparison. Version 0.7.517 paused at the 25th new verified outcome. The cumulative log contains 4,495 outcomes and 4,479 receipts. The eight replays stop before final synthesis.

Private preview 0.7.516 passed 3,763 local checks and six source replays. Clinical retrieval found passages about the requested comparison before Sol. National health service sources distinguish paper prescriptions from electronic metadata. Version 0.7.516 paused at the 25th new verified outcome. The cumulative log contains 4,418 outcomes and 4,406 receipts. The six replays stop before final synthesis.

Private preview 0.7.515 passed 3,759 local checks and six technical replays. The full staging sample on applicator instructions asked for the missing identifier in 10.28 seconds with one Luna call. The mixed sample returned an AIFA leaflet and a partial clinical answer in 177.63 seconds with nine calls. Test Luna paused after 25 new verified outcomes.

Verified outcomes at the checkpoint have frozen expectations for the exact AIFA pack and documents or the official article read. Clinical relevance and unanswered evidence needs are reviewed separately. Running and archiving a chat does not qualify it for the checkpoint.

The restricted beta remains on **0.7.231-beta**, with operational recovery still to be verified. Standard staging is **0.7.453-beta**. [Current state and evidence](STATUS.md).
