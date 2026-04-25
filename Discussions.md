# **1. Introduction**

## **1.1. Purpose of the Document**
This chapter discusses the AI and machine-learning components of the TARAS precision-agriculture platform. Rather than restating implementation details already covered in the System Architecture and Methodology report, its purpose is interpretive: to justify the design decisions that shaped the two ML modules, to reflect on the results obtained from them, and to situate those results against comparable work in the literature. The discussion therefore focuses on why the chosen approaches are appropriate for the problem, what the experimental evidence tells us about their behaviour, and where the current design meets its limits.

Throughout the chapter the Disease Detection and LLM-based Advisory modules are treated as separate subsystems. Although both contribute to the same decision-support workflow, they address different kinds of problems , one visual and discriminative, the other linguistic and generative , and they are therefore evaluated with different criteria and against different bodies of related work.

Where the discussion refers to specific results tables, performance metrics, or architectural diagrams, the reader is directed back to the corresponding sections of the main report. Where the current state of the system differs from the version originally documented in that report, those differences are made explicit.


## **1.2. AI/ML Scope of the Project**

TARAS includes several data-driven subsystems, but only two are machine-learning components in the strict sense: the vision-based plant-disease detection module and the LLM-based advisory module. The disease detection module classifies leaf images into disease categories using a convolutional neural network, while the advisory module interprets sensor readings, irrigation outputs, disease results, and user input to generate natural-language guidance.

The irrigation recommendation subsystem is excluded from this chapter. Although it is central to TARAS, it is based on calibrated agronomic calculations using reference evapotranspiration (ET₀), crop coefficient (Kc), and field sensor observations, following the FAO-56 methodology. Since this pipeline is deterministic and rule-based rather than learned from data, it is not evaluated here with classification metrics or learning-based arguments.

These two ML modules serve different purposes and are therefore discussed separately. Disease detection is a discriminative image-classification task, whereas the LLM advisory module is a generative, context-aware task that combines structured system outputs with user text. Because they differ in input type, output form, and evaluation criteria, they are compared against different bodies of related work.


# **Disease Detection Module**

## **2.1. Problem Definition**

The problem addressed by the disease detection module is the automatic identification of plant diseases from a single photograph of a leaf taken under field conditions. Given an RGB image of a leaf, the model must assign one of a fixed set of disease or health labels and a confidence score associated with that label. The current version of the module covers twelve classes across five crop groups:
* Bell pepper
* Corn
* Potato
* Squash
* Tomato 

The deployed label set are:
* Bell_pepper_bacterial_spot
* Bell_pepper_healthy
* Corn_common_rust
* Corn_northern_leaf_blight
* Potato_Leaf_blight
* Squash_powdery_mildew
* Tomato_healthy
* Tomato_Late_blight
* Tomato_Leaf_blight
* Tomato_Leaf_Mold
* Tomato_Septoria_leaf_spot
*  Tomato_Spider_mites_Two_spotted_spider_mite. 

This task is important because early disease identification is one of the most cost-effective interventions in crop management. Diseases such as late blight, bacterial spot, early blight, and leaf mold can spread quickly and cause serious yield loss if they are not addressed in time. Since many small-scale farmers do not have routine access to an agronomist, a tool that turns a smartphone photograph into a structured diagnosis can reduce the delay between noticing symptoms and taking action.

The main difficulty is that field images are highly variable. Photos may be taken under different lighting conditions, from different angles, with partial occlusion and complex natural backgrounds. In addition, several tomato diseases produce visually similar symptoms, especially in early stages. Dark leaf spots, for example, may correspond to bacterial spot, early blight, Septoria leaf spot, or target spot. Distinguishing them requires attention to subtle visual cues such as lesion shape, margins, concentric patterns, and small structures like pycnidia. For this reason, a model trained only on clean laboratory images may not perform reliably in real field conditions.

Within TARAS, the disease detection module has two roles. First, it works as a standalone diagnostic tool: the user uploads a leaf image, and the system returns a class label and confidence score. Second, its output is used by the LLM-based advisory module, which can combine the detected disease with recent humidity, irrigation, and field history to produce contextual guidance. Therefore, the module must be accurate enough to be useful on its own and structured enough to support downstream reasoning.


## **2.2. Dataset and Data Preparation**

The disease detection module is trained on a hybrid dataset that combines laboratory and real-world image sources. The laboratory component comes from PlantVillage, a public dataset of healthy and diseased leaf images captured under controlled conditions, usually with a single leaf placed against a plain background. Although this dataset is large and clean, it does not fully represent field conditions.

To reduce this limitation, TARAS also uses real-world image sources. The first is a curated RW dataset assembled for this project from permissively licensed sources such as iNaturalist, Wikimedia Commons, educational extension services, and other open repositories. Each image is tracked with metadata including its source URL, licence, label confidence, and visual difficulty. The second is PlantDoc, a real-world plant disease dataset containing images with natural backgrounds, varied lighting, multiple leaves, and other field-like conditions. Together, these sources make the training data more representative of real deployment scenarios.

The reason for combining these datasets is the domain-shift problem in plant-disease classification. Models trained only on PlantVillage often perform very well on held-out PlantVillage images but perform much worse on field photographs. In this sense, PlantVillage is large but unrepresentative, while real-world datasets are more realistic but smaller and noisier. The hybrid dataset is designed to benefit from both: the scale of PlantVillage and the field variability of RW and PlantDoc images.

The real-world collection process prioritises both class balance and source diversity. The target is at least 100 real-world images per class, with 300 as a preferred goal when available. Images are reviewed for symptom clarity, background complexity, visibility of the leaf, and label reliability. Scarce classes are prioritised during collection, and duplicates or near-duplicates are removed using perceptual hashing to prevent the model from learning repeated images or source-specific patterns.

The same preprocessing pipeline is applied across all data sources. Images are checked for format and resolution, resized consistently, standardised in colour space, and normalised using the parameters expected by the backbone network. The same normalisation is also used during inference. Data augmentation, such as random flips, small rotations, brightness and contrast changes, and mild crop or zoom, is applied only to the training split. Validation and test images are not augmented, and they are drawn from real-world data so that reported performance reflects field-like conditions rather than clean laboratory images.

The final training dataset used for the current production candidate contains 5,913 training images across 12 classes. The training split is distributed as follows:


<img width="696" height="635" alt="ds10" src="https://github.com/user-attachments/assets/a47b28ff-95be-4dcd-a4d5-1fa60388502b" />


The validation design intentionally uses two separate splits. The first, val_pd, contains 182 images and is treated as the more realistic validation source. The second, val_pv, contains 518 images and reflects the easier PlantVillage-like domain. During model selection, TARAS uses a weighted combined score of 0.65 x val_pd macro F1 plus 0.35 x val_pv macro F1 so that real-world behaviour dominates checkpoint selection without discarding the stabilising value of the cleaner validation domain.

Two test sets are maintained. The first, test_pd, contains 244 images and is the principal real-world evaluation split used for deployment decisions. The second, test_balanced, contains 275 images and was created by adding extra PV examples to class categories in order to reduce the variance of test results across all classes.


## **2.3. Model Selection** 

The final deployment candidate selected for TARAS is Swin Small Transformer (swin_small_patch4_window7_224). This differs from earlier stages of the project, where EfficientNetV2 variants were used as the main baseline and an EfficientNetV2-M curriculum-trained checkpoint was considered the strongest option. After the label schema was revised and the merged 12-class dataset was finalized, the models were re-evaluated under the updated setting.

In the revised comparison experiment, ConvNeXt-Tiny, ConvNeXt-Small, EfficientNetV2-rm-M, and Swin-Tiny were trained using the same recipe. ConvNeXt-Small achieved the best result in that comparison run, with a test_pd macro F1 score of 0.8953. However, a later focused experiment with Swin-Small, using the same revised dataset and evaluation logic, produced stronger real-world performance and became the final deployment candidate.

The selection of Swin-Small is based on its overall performance and stability. In the final production-candidate run, it achieved 0.9344 accuracy and 0.9269 macro F1 on the test_pd set, outperforming the strongest models from the earlier comparison. It also performed well on the test_balanced set, reaching 0.9418 accuracy and 0.9412 macro F1. These results suggest that Swin-Small generalizes well across both real-world and balanced evaluation conditions.

Swin-Small is also suitable for the task from a modelling perspective. After label merging, the main challenge is less about broad class separation and more about fine-grained visual differences between similar diseases. Windowed self-attention allows the model to capture local lesion details while still considering broader leaf structure, which is useful for difficult pairs such as Potato_Leaf_blight vs. Tomato_Late_blight and Tomato_Leaf_blight vs. Tomato_Septoria_leaf_spot.

For deployment, the trained PyTorch model is converted to ONNX and served on AWS Lambda using ONNX Runtime. This replaced the earlier TensorFlow/Keras and TFLite path because it supports smaller container images, simpler CPU-only inference, and a clearer separation between training and serving. Before promotion, PyTorch and ONNX outputs are checked on fixture images, with a maximum absolute probability difference below 10⁻³ required for deployment.

## **2.4. Training Strategy** 

The current system uses a unified, single-stage training strategy instead of the earlier curriculum-based approach. This choice makes the pipeline simpler, more stable, and easier to reproduce while still allowing the model to learn from both laboratory and real-world images.

The final training set combines PlantVillage (PV) images with the curated real-world (RW) dataset. This exposes the model to both clean, label-consistent laboratory images and more variable field-style images during the same training process. Instead of applying a staged transition from PV to RW data, domain balance is handled through sampling and loss weighting.

To reduce class imbalance, the training pipeline uses a WeightedRandomSampler, which increases the chance of selecting underrepresented classes during training. In addition, class-weighted cross-entropy loss is applied, with weights computed inversely to class frequency. This prevents the model from being dominated by high-frequency classes and helps each disease category contribute more fairly to the learning process.

Data augmentation is applied only to the training split. The pipeline includes random resized cropping, horizontal flipping, rotation, and mild brightness and contrast changes. These augmentations improve robustness to differences in viewpoint, lighting, and background while preserving the disease-specific visual patterns needed for classification.

The evaluation protocol is explicitly designed to reflect deployment conditions. Two separate test sets are maintained:
* **test_pd:** composed entirely of real-world images, representing the primary
benchmark for deployment performance.
* **test_balanced:** a more class-balanced evaluation set, constructed to analyse
 per-class behaviour under controlled distribution conditions.

Model selection is based on a weighted validation score computed from two
validation sets:

* **val_pd** (real-world dominant) — assigned a higher weight (% 0.65)
* **val_pv** (clean distribution) — assigned a lower weight (% 0.35)

This weighting ensures that the selected model prioritises real-world generalisation while still retaining sensitivity to clean, canonical visual patterns.

Instead of using a multi-stage curriculum, the current approach trains the model on all data sources at the same time. The balance between clean laboratory images and real-world images is handled through sampling and loss weighting, rather than switching between different training phases. At the same time, it reduces the overall complexity of the training pipeline, making the system easier to reproduce and maintain. 

## **2.5. Experimental Results** 

The most important numerical result of this work is the distinction between the final deployment candidate and the broader comparison set. The selected deployment model, Swin-Small, achieved 0.9344 accuracy and 0.9269  macro F1 on the primary real-world test set test_pd, and 0.9418 accuracy and 0.9412 macro F1 on the secondary test_balanced split. In the same run, the weighted F1 on test_pd was 0.9338, with macro precision 0.9330 and macro recall 0.9243.

<img width="663" height="122" alt="ds11" src="https://github.com/user-attachments/assets/fe6d3a74-892c-4b86-a8ff-de7c03fd751a" />


The benchmark comparison on the revised dataset produced the following ranking on test_pd macro F1: ConvNeXt-Small 0.8953, ConvNeXt-Tiny 0.8934, EfficientNetV2-rm-M 0.8783 and Swin-Tiny 0.8533. These results are still strong, but they establish that the separately tuned Swin-Small deployment run outperformed every model from the comparison set. This is why the document distinguishes between the benchmark comparison run and the selected deployment checkpoint.

<img width="711" height="255" alt="ds12" src="https://github.com/user-attachments/assets/08d74a39-d770-40c5-a1c7-c9d5d4b2e7a4" />


Per-class results of the final Swin-Smal model show that:

          Test_PD_Results:
                    Classification Report:

<img width="584" height="597" alt="dc20" src="https://github.com/user-attachments/assets/d3009513-d893-4161-bb4e-6fe8a219b3c3" />



            Test_PD_Results:
                     Classification Report:


<img width="533" height="588" alt="dc21" src="https://github.com/user-attachments/assets/c21d1490-102b-4033-b2f0-3878d51221ce" />


## **2.6. Interpretation of Results** 

The revised results support a more balanced conclusion than earlier project stages. The main finding is not that one architecture is always superior, but that label design, dataset quality, and model selection strongly affect final performance.

The comparison also shows that architecture alone does not determine success. Candidate models were trained and evaluated under the same experimental setup, and the final classifier was selected based on measured performance rather than assumptions about a specific architecture family. This makes the selection process more consistent with the deployment goal of the project.

Evaluation was also treated carefully. The real-world test split, test_pd, was used as the main indicator of deployment readiness, while test_balanced was used as a secondary sanity check. Swin-Small achieved 0.9269 macro F1 on test_pd and 0.9412 macro F1 on test_balanced. The small gap between these results suggests that the model performs well not only on the balanced split, but also on the harder field-oriented test set.

The remaining errors are understandable. For example, confusion between Potato_Leaf_blight and Tomato_Late_blight suggests that the model sometimes focuses more on disease-like visual patterns than crop identity. This is a common limitation in plant-disease classification and does not mean the model is unusable. Instead, it shows the boundary of what can be inferred from a single leaf image without additional crop metadata or multiple images.

Overall, the revised experiments show that the final TARAS classifier is not only a laboratory benchmark model. It is a deployment-oriented classifier selected after dataset revision, label-schema redesign, model comparison, and error analysis.


## **2.7. Comparison with Related Studies** 

The classic reference point remains Mohanty, Hughes and Salathe (2016), who trained deep CNNs on 54,306 PlantVillage images and reported 99.35% accuracy on a held-out test set.[1] That result established the feasibility of deep learning for plant disease detection, but it also exemplifies the main limitation that later studies exposed: excellent laboratory accuracy does not guarantee strong field performance.[2]  TARAS deliberately accepts lower headline numbers in exchange for evaluation on more realistic imagery and therefore addresses a different question than PlantVillage-only studies.

A useful field-oriented comparison is PlantDoc and later work built around it. Introduced PlantDoc as a challenging real-world benchmark with cluttered backgrounds and cross-domain variability [3], and later object-detection and classification studies continued to use it precisely because it is harder than PlantVillage. Relative to this line of work, TARAS is similar in spirit because it prioritises natural images, but it differs in being a task-specific hybrid corpus with label redesign guided by error analysis rather than a fixed public benchmark alone.

For comparison with modern transformer-based approaches,recent studies based on Swin Transformer architecture have demonstrated strong performance under natural and noisy image conditions.[4] TARAS is aligned with these findings: the final selection of Swin-Small over the revised 12-class dataset supports the claim that transformer-style feature modelling can be advantageous once the label schema and data preparation are appropriate.

The main point of difference is methodological. Most published papers compare architectures on a fixed benchmark, whereas TARAS also redesigns the label taxonomy when the benchmarked error patterns show that a finer distinction is not reliable enough for deployment. This is why the final document reports not only architecture comparison but also the decision to merge the two potato blight classes. For a live agricultural system, this decision is more meaningful than preserving a more granular taxonomy that produces unstable advice.
Taken together, the literature suggests that TARAS occupies an intermediate position. It does not chase PlantVillage-only accuracy numbers, and it does not depend exclusively on one public field dataset either. Instead, it uses a curated hybrid dataset, a deployment-oriented test split and a model-selection process that is directly tied to the target application 

## **2.8. Limitations of the Module** 

Several limitations follow from the current design and should be acknowledged clearly. First, the classifier is limited to twelve categories across five crops. Images outside this scope, such as different crops, unseen diseases, nutrient deficiencies, pest damage, or abiotic stress, may still be forced into one of the known classes. Since the model does not currently include an out-of-distribution rejection class, the backend confidence threshold is the only mechanism for reducing unreliable predictions, and this is not a perfect solution.

Second, the real-world dataset is still relatively small. Although source diversity was considered during collection, the dataset reflects the regions, seasons, and crop conditions available in permissively licensed image sources. As a result, the model is likely to perform better in contexts similar to the training data and less reliably in underrepresented conditions, such as specific greenhouse cases in Türkiye. Expanding the real-world dataset remains an important future improvement.

Third, some classes remain weaker because of dataset imbalance. PlantVillage contains fewer examples for classes such as Tomato Mosaic Virus and Potato Healthy, and augmentation cannot fully replace real image diversity. The curated real-world data helps reduce this issue, but these classes still represent weak points in the current model.

Fourth, the module works at the image level. It classifies one leaf image at a time and does not reason across multiple images of the same plant or track symptom progression over time. This limits performance in early-stage disease cases, where a single leaf may be ambiguous but several images over time could make the diagnosis clearer.

Finally, the module is only a visual diagnostic aid. Some plant-health problems, such as over-irrigation, nutrient deficiency, or root disease, may produce visible symptoms without being identifiable from the image alone. The LLM-based advisory module partially addresses this by combining disease predictions with sensor and irrigation history, but the image classifier should not be treated as a standalone diagnostic authority. Its role is to narrow down possible causes and support further investigation.


# **3. LLM Module**
## **3.1. Problem Definition** 

The LLM-based advisory module addresses a problem that is structurally different from
disease detection but complementary to it: translating the quantitative outputs of the rest
of the system into language that the user can actually use. A soil-moisture value of
twenty-seven percent volumetric, an irrigation recommendation that fires at a
crop-coefficient-adjusted depletion threshold, a disease label with an 82% confidence
score — each of these is meaningful in principle, but only to a user who already
understands what they are looking at. The substantial majority of end users, by design,
do not.

The module therefore answers questions of the form "what do these numbers
mean for my field today?" and "what should I do about it?" in natural language, with the
context of the user's specific farm, field, zone and crop folded into the answer. It does so
by reasoning over a structured context assembled from live sensor data, recent irrigation
decisions, recent disease detections and user-submitted information, under a prompt
design that constrains the output to remain grounded in the data the system actually
holds. The objective is not an open-ended chatbot but a decision-support assistant
whose answers can always be traced back to a concrete data source or a curated
knowledge fragment.

Formally, given a structured input context C — environmental data, model
outputs and user context — the module generates a natural-language response R that
both explains what is happening in the field and recommends a course of action
consistent with established agronomic practice. The central design tension of the module
is between usefulness and reliability: the module has to be flexible enough to answer a
wide range of questions, but constrained enough to avoid the well-known failure modes
of general-purpose LLMs — confident hallucination, spurious specificity, and
recommendations that are plausible-sounding but wrong.


## **3.2. System Design** 

The module is implemented as an agentic pipeline rather than a single-shot prompt.
When the user asks a question, the model does not answer directly from its training-data
knowledge; it first decides, based on the content of the question and the scoped context
it has been given, which of a small set of read-only tools it needs to call to ground its
answer. Those tools query the live database, retrieve relevant fragments from a curated
knowledge base, or — in a small number of cases — signal to the mobile client that itshould navigate to a specific screen where the user can see the relevant data directly.

Only after the tool calls have returned is the final natural-language response generated,
using the tool outputs as evidence.

Nine tools are currently exposed to the agent: navigate_to_section for
mobile-client navigation; get_field_overview, get_zone_latest, get_zone_history,
get_zone_details, get_irrigation_history, get_sensor_diagnostics and
get_carbon_summary for live system data; and search_knowledge for retrieval over a
PostgreSQL-indexed curated knowledge base of roughly one hundred and forty-six
fragments covering crop guides, diseases, pests, soils, fertilisers, irrigation practice,
climate considerations and system how-to. Each tool has a strict input schema, a
scope-locked implementation that enforces the user's data ownership on every call, and
an audit-logged invocation. The agent is bounded by a three-iteration tool-use loop, a
maximum of eight tool calls per request, a thirty-second wall-clock timeout, and a
per-tool result cap to keep the context window bounded.

Retrieval-augmented generation, in the form of the search_knowledge tool
backed by PostgreSQL full-text search over a tsvector column and a GIN index, is the
mechanism by which the model is kept grounded on agricultural domain knowledge.
Rather than trusting the LLM's parametric memory for agronomic claims — which is a
known failure mode, even for strong models — the system retrieves the most relevant
fragments from the curated knowledge base and lets the model reason over them. The
knowledge base is project-controlled and seeded from the agronomic references used
elsewhere in the platform, which means that updates to the underlying guidance
propagate through the advisory module without retraining a model.

A second grounding mechanism operates at the level of the system prompt,
which is cached, comparatively compact (approximately 3,800 characters in the current
version), and written to impose a small number of strong behavioural constraints: answer
in the language the user used in their latest message; be short and direct by default, with
a three-to-four-sentence maximum unless detail is explicitly needed; use tools rather
than memory for anything that depends on the user's data; and use navigation sparingly
— only when visual information is genuinely easier to consume than text. This text-first
default is deliberate, because earlier versions of the system over-used navigation in
ways that disrupted the user's flow.

## **3.3. Model Selection and Explanation** 

The production model is Anthropic's Claude Haiku 4.5 (model identifier
claude-haiku-4-5-20251001), accessed through the Anthropic TypeScript SDK. Haiku 4.5
was selected over larger options in the same family because the advisory workload is
dominated by short, context-grounded answers rather than long open-ended generation,
and the smaller model is both significantly faster and materially cheaper at the volume ofrequests the system handles. With system-prompt caching enabled, the per-request cost
is on the order of four-tenths of a cent, which translates to approximately twelve US
dollars per month at a rate of one hundred requests per day — a cost structure that
scales comfortably with projected user growth.

The choice of model is orthogonal to the choice of architecture. What
differentiates this module from a straight chatbot is not which model is behind it but the
harness around it: an explicit tool-use loop, scoped read-only tool access, a curated
retrieval corpus, rate limiting, audit logging and a compact rules-based system prompt.
These are the components that make the system behave reliably, and they are largely
model-agnostic. This has been demonstrated in practice: the module ships with a
runtime fallback mode in which the same interface is served by Qwen3 via Groq when
the Anthropic provider is unavailable, with the mode controlled by a single environment
variable. The fallback mode is structurally simpler — it uses a shorter system prompt and
does not implement the full tool loop — but it keeps the core advisory function available
even when the primary provider is unreachable.

The agentic framing itself is worth calling out. The alternative designs considered
were (i) a single-shot prompt with the sensor context inlined, (ii) a retrieval-augmented
pipeline with fixed retrieval and no tool use, and (iii) the full agentic tool-loop design that
was ultimately chosen. The first two scale poorly when users ask questions that require
different pieces of the system's state: a question about soil-moisture trends needs
get_zone_history, a question about a recent disease finding needs get_irrigation_history
for cross-referencing, and a question about "why is this happening?" needs
search_knowledge. Inlining everything that might be needed for any possible question
produces a context that is both expensive and diluted; the tool-loop design lets the
model fetch exactly what it needs for the question at hand, with the additional benefit
that the tool call trace is itself a form of explainability — the agent's reasoning is visible in
the sequence of tools it chose to invoke.

## **3.4. Benefits and Challenges** 

The primary benefit of the advisory module, from the user's standpoint, is accessibility. A
soil-moisture figure and a crop coefficient mean nothing to a farmer who has not been
trained to read them, but a sentence explaining why a particular zone needs to be
watered this afternoon, and not the northern zone, and not tomorrow, is immediately
actionable. The advisory module is the layer of the system that closes this gap, and
without it the rest of the platform's outputs would be available only to users with enough
domain fluency to interpret raw numbers — a small minority of the intended audience.

A second benefit is that the advisory module acts as an integration layer across
the other subsystems. Disease detection, irrigation recommendations and sensor history
live in separate tables and are produced by separate processes, but a user's question rarely respects those boundaries. "Is this leaf spot because I have been watering too
much?" is a question that spans disease outputs, irrigation history and humidity
readings. The tool-loop design lets the advisory module stitch across these without
requiring the user to know which table the relevant answer lives in.

A third benefit is explainability. Because the module is required to cite its inputs
— the sensor readings, the growth stage, the recent irrigation decision, the retrieved
knowledge fragment — its answers are transparent in a way that single-shot LLM
outputs typically are not. This is not a cosmetic property; it is what makes the advisory
output trustworthy enough to be worth acting on. The underlying system prompt instructs
the model to reference the specific factors it is relying on, and in practice this manifests
as answers such as "soil moisture is currently 32%, below the 40% target for
flowering-stage tomato, so irrigation is recommended" rather than unjustified "irrigate
now" commands.

The challenges are the mirror image of these benefits. Accuracy is the first: any
LLM, including Haiku 4.5, will sometimes produce plausible-sounding but incorrect
reasoning, particularly for edge-case agronomic questions that fall outside the curated
knowledge base. The grounding mechanisms — tool use, retrieval over a
project-controlled corpus, a tightly scoped system prompt — are specifically designed to
reduce this risk, but they do not eliminate it, and the module is therefore presented to
users as advisory rather than prescriptive.

Latency is the second challenge. An agentic tool loop is inherently slower than a
single-shot response, because each tool call adds a round trip. Observed end-to-end
latency is typically in the three-to-six-second range for questions that require one or two
tool calls, with longer responses when multiple tools are chained. Text streaming is used
at the client so that the user sees output arriving incrementally rather than waiting for the
full response, which substantially improves perceived latency even when wall-clock
latency is unchanged.

Cost and rate control are the third challenge. Even at Haiku-scale pricing, a
pattern of abusive usage could inflate costs sharply, so the module enforces a per-user
rate limit (five advisory requests per minute, two hundred general requests per fifteen
minutes) via express-rate-limit middleware, with a result-size cap on each tool output to
prevent a single tool call from flooding the context. Reliability against provider outages is
the fourth: the Anthropic/Groq dual-provider architecture described in §3.3 exists
specifically so that a failure at the primary provider degrades the service to a simpler
fallback rather than taking it offline.

The fifth challenge — and arguably the most fundamental — is the
trustworthiness boundary. Users must understand that the advisory output is not a
substitute for expert diagnosis, particularly in high-stakes situations such as a possible late-blight outbreak. The system prompt and the user interface both reinforce this
framing, but no amount of framing fully substitutes for user literacy about the limits of the
tool.

## **3.5. Comparison with Related Studies** 

Recent work on large language models in agriculture — surveyed comprehensively by
Wang et al. (2024) — identifies the same problem that the TARAS advisory module
addresses: the gap between the analytical outputs of smart-farming systems and the
language-level comprehension of the farmers who are supposed to use them. The
survey argues that LLMs can bridge this gap by generating natural-language
explanations of agronomic advice, and it highlights retrieval-augmented generation and
domain-adapted fine-tuning as the two primary strategies for keeping outputs accurate.
The TARAS module belongs squarely to the RAG family: rather than fine-tuning a model
on agricultural text, it grounds a strong general-purpose model (Claude Haiku 4.5) on a
curated, system-controlled knowledge base queried via PostgreSQL full-text search.

Most published agricultural chatbot work to date sits at one of two extremes. At one end
are tightly-scripted rule-based systems, which give predictable and explainable outputs
but fail to generalise beyond the questions their authors anticipated. At the other end are
free-form LLM chatbots, which are flexible but inherit all the usual failure modes of
ungrounded language models — fluent-sounding advice that may be wrong, and no
accountability for specific claims. The TARAS module is positioned deliberately between
these extremes: flexible enough that users can phrase their questions naturally, but
constrained via a tool-use harness and retrieval grounding so that the model cannot
invent facts about a user's specific field.

The three structural properties that most clearly distinguish this module from the
bulk of the published agricultural-LLM literature are: first, integration with live sensor data
through scoped, audit-logged tools rather than through static document context; second,
a text-first default with sparing navigation, which reflects a deliberate design decision
that the advisory module should remain a conversational layer on top of the rest of the
platform rather than a front-end that dominates the user experience; and third, the
existence of a provider-independent fallback path, which treats availability as a first-class
design constraint rather than an operational afterthought.

## **3.6. Limitations of the Module** 

The module's outputs are only as good as the data feeding them. A zone with failing
sensors, stale readings or inconsistent metadata will receive advisory responses that
reflect those problems, even when the responses are grammatically and rhetorically
fluent. The system partially mitigates this with the get_sensor_diagnostics tool, which
exposes sensor-health state to the agent and lets it caveat its answer when the
underlying data is unreliable, but the dependency remains — the advisory module
cannot be more accurate than its upstream inputs.
underlying data is unreliable, but the dependency remains — the advisory module
cannot be more accurate than its upstream inputs.

Retrieval quality is the second limiting factor. The knowledge base, at roughly
one hundred and forty-six curated fragments across eight categories, is deliberately
compact rather than encyclopaedic. Queries that fall cleanly within its coverage tend to
return well-targeted fragments that keep the model grounded; queries that fall outside it
fall back on the model's parametric knowledge, which is strong for mainstream topics but
weaker at the edges. Expanding and maintaining the knowledge base is an ongoing
operational responsibility and is treated as such in the future-work section.

The module does not replace expert agronomic judgement. For complex
situations — unusual disease presentations, interactions between multiple stressors,
decisions with high economic stakes — the advisory output is intended as a starting
point for further investigation, not a final recommendation. This limitation is reinforced in
the system prompt and in the user interface, but no prompt-level safeguard is sufficient
in contexts where the user is under time pressure and inclined to accept the first
confident-sounding answer. The module is, and should remain, a decision-support aid.

The agentic tool loop itself introduces a small but non-zero risk of failure modes
that are specific to tool-using systems: a wrong tool selected for a question, a
misinterpretation of tool output, or, in rare cases, a tool call that returns early and leaves
the model with partial context. These are mitigated by the iteration cap, the tool-output
cap, the scope checks on every call, and the result-size cap, but they are structural
properties of the agentic paradigm rather than bugs that can be fixed at the application
level.

Finally, the module requires an internet connection. This is an unremarkable
constraint in most deployment scenarios but a meaningful one in rural or remote
agricultural settings where connectivity is intermittent. There is no on-device advisory
fallback at present; the mobile client handles connectivity loss by showing the last-known
advisory state rather than by regenerating responses locally. An offline-capable
mini-model variant is noted as a future-work item.

# **4. Future Work** 
Both ML modules are at a point where the core design is stable and the remaining work is
largely incremental — extending coverage, improving robustness, and closing specific gaps
identified during development. The items below are grouped by module and ordered loosely by
estimated impact on the user experience.

## **4.1. Disease Detection Improvements** 

The next improvements for the disease-detection module should build directly on the
success of the revised 12-class system rather than reverting to a broader but less
reliable taxonomy. The first priority is targeted expansion of the hardest categories,
especially Potato_Leaf_blight and the classes that still overlap with it visually. Additional
real-world images from Turkish greenhouse and open-field conditions would likely yield a
larger marginal gain than switching backbones again.

A second priority is confidence calibration and rejection handling. The current
model provides strong top-1 predictions, but production use would benefit from
calibrated confidence thresholds and a fallback path for uncertain cases. This would
allow TARAS to answer, in effect, 'low confidence - please capture another image or
consult the advisory module' instead of always forcing a decisive class label.

Finally, future architecture experiments should be selective rather than
exhaustive. The revised experiments already show that the project has a strong
deployment candidate and several credible alternatives. The most rational next step is
therefore not another large search over many backbones, but focused improvements to
the selected Swin-Small pipeline and occasional regression testing against one or two
strong baselines such as ConvNeXt-Small.

## **4.2. LLM Module Improvements** 

The LLM advisory module has four open directions for extension. The first is
knowledge-base growth. At one hundred and forty-six curated fragments the knowledge
base covers the mainstream cases well but leaves gaps at the edges — unusual
pest–disease interactions, region-specific varietal guidance, less-common soil types.
Expanding the corpus is largely an editorial task and can be done incrementally; the
important constraint is that new fragments remain curated and attributable rather than
being scraped indiscriminately from the open web, because the grounding guarantee
offered by the retrieval mechanism depends on the corpus being trustworthy.

The second is tool expansion. Three tools that would demonstrably broaden the
module's usefulness are: a weather-forecast tool that would let the advisor reason about
next-day conditions when recommending irrigation or spray timing; a historical-analogue
tool that surfaces similar past situations on the same field and their outcomes, turning
the current point-in-time advisory into a trend-aware one; and a batch-alert or
push-notification tool that would let the advisor proactively surface situations the user
should look at, rather than only responding when asked. Each of these is an incremental
addition within the existing tool-loop framework and does not require architectural
changes.

The third is offline and low-bandwidth support. The module is currently
cloud-dependent by design, which is acceptable for the mainstream deployment
scenario but limiting for users in intermittent-connectivity conditions. An on-device
lightweight model — trained or distilled to answer a narrow subset of the most common
questions using only cached field data — would close this gap without replacing the
main cloud-based advisor. The scope of such a fallback would be intentionally narrow
(irrigation-status questions, recent disease-detection look-ups, basic crop-growth-stage
guidance) so that its footprint stays within mobile-deployment constraints.

The fourth is the feedback loop. The module currently logs audit trails of its tool
calls but does not systematically capture whether users found the generated advice
helpful. Adding a lightweight explicit-feedback mechanism (a thumbs-up/thumbs-down
control on each advisory response) would produce a signal that could be used to identify
failure patterns, update the system prompt, and refine the knowledge-base curation
strategy. Beyond that, user-submitted corrections could feed into an evaluation set for
ongoing regression testing of prompt and knowledge-base changes.

Secondary items include: multi-turn session summarisation for conversations that
exceed the context budget, so that long running sessions remain coherent; voice input
support for field-side use, where typing is impractical; a what-if scenario simulator that
lets the user explore the effect of delayed or advanced irrigation before acting; and
finer-grained per-tool authorisation (today the scope is locked at the user level, which is
sufficient but leaves room for more granular access rules as the platform grows).


# **5. Conclusion** 

This chapter has discussed the two AI and machine-learning components of the TARAS
platform — the vision-based disease detection module and the LLM-based advisory module —
as separate subsystems that address structurally different problems but contribute to a single
decision-support workflow.

In the final disease-detection configuration, the project converged on a 12-class label
schema and selected a Swin-Small checkpoint as the deployment candidate after iterative error
analysis, dataset revision and comparative retraining.

The final experimental evidence is strong. In a dedicated deployment-oriented run, the
selected Swin-Small model reached 0.9344 accuracy and 0.9269 macro F1 on the primary
real-world test split and 0.9418 accuracy and 0.9412 macro F1 on the secondary balanced test
split. A separate multi-model benchmark on the same revised dataset showed that
ConvNeXt-Small, ConvNeXt-Tiny, EfficientNetV2-M and Swin-Tiny all remained competitive, but
none exceeded the final Swin-Small deployment run. This distinction between benchmark
comparison and selected deployment checkpoint is central to interpreting the results correctly.

The project also demonstrates a broader lesson: the largest gains did not come from
changing backbone architecture alone. They came from aligning the taxonomy, the dataset and
the evaluation protocol with the deployment scenario

The LLM advisory module is a generative, context-aware pipeline whose job is to convert
the structured outputs of the rest of the platform into natural-language explanations and
recommendations, and its design — an agentic tool loop over a scoped set of nine read-only
tools, grounded by retrieval over a curated one-hundred-forty-six-fragment knowledge base,
served by Claude Haiku 4.5 with a Qwen3/Groq fallback — is structured around two goals,
usefulness and reliability, that would pull a naive LLM implementation in opposite directions.

The LLM module has been demonstrated end-to-end in production, with observed
latencies of three to six seconds for typical questions and evaluated qualitatively for explanation
coherence and consistency with system outputs; it has not been subjected to the kind of
large-scale quantitative evaluation that would let us quote a single accuracy number for its
advisory quality, and a rigorous evaluation design of that kind is itself a non-trivial research
question that lies outside the scope of the present work.

Where the current system is weakest — a twelve-class vision scope, a
curated-but-compact knowledge base, cloud dependence for the advisor, no explanation maps
on the classifier — the future-work section has identified concrete, incremental steps rather than
speculative rearchitectures. That reflects the state of the two modules at the time of writing: the
foundational design decisions are in place and have been validated in production, and what
remains is the steady work of expanding coverage, tightening evaluation, and refining the user
experience.

Taken together, the two modules illustrate a consistent underlying philosophy. Neither is
a black box: the disease classifier's evaluation discipline and the advisor's scoped, audit-logged
tool interface both exist to keep the system's behaviour inspectable from the outside. Neither is
presented as a replacement for expert human judgement; both are decision-support aids
designed to expand what a non-expert user can do with the data their own field produces. That
framing — useful without overreaching, flexible without being ungrounded — is the throughline
of the AI/ML work in TARAS, and it is the standard against which the limitations and the future
work discussed above should be read.

# **6.References**

[1] Mohanty, S. P., Hughes, D. P., & Salathé, M. (2016).
Using Deep Learning for Image-Based Plant Disease Detection.
https://www.frontiersin.org/journals/plant-science/articles/10.3389/fpls.2016.01419/full

[2] Barbedo, J. G. A. (2018).
Impact of dataset size and quality on deep learning-based plant disease classification.
https://www.researchgate.net/publication/326957145_Impact_of_dataset_size_and_variety_on_
the_effectiveness_of_deep_learning_and_transfer_learning_for_plant_disease_classification

[3] Singh, D., Jain, N., Jain, P., et al. (2020).
PlantDoc: A Dataset for Visual Plant Disease Detection.
https://dl.acm.org/doi/epdf/10.1145/3371158.3371196

[4]Liu, Z., Lin, Y., Cao, Y., et al. (2021).
Swin Transformer: Hierarchical Vision Transformer using Shifted Windows.
https://arxiv.org/pdf/2103.14030
