---
title: "Prerequisites"
---

An inference system must be optimized to fulfill the specific demands of a model, a product, and traffic. The more constraints introduced, the better outcomes achieved.  

Things to have a clear idea of:
- **Model requirements:** Which model(s) to run inference on?
- **Application interface:** How will inputs be delivered to the model, and how is the output expected to be formatted?
- **Latency budget:** End-to-end, how fast does a product need to respond to a user action?
- **Unit economics:** What does it make sense to spend on a per-request, per-user, or per-month basis?
- **Usage patterns:** How many concurrent users to be served, and is there any pattern to their usage (e.g., more activity during business hours)?

Early on in building an AI product, the answers to these questions may not be clear. At this early stage, it’s often better to use off-the-shelf APIs whenever possible rather than investing in dedicated inference. As the
product scales, requirements become clear and inference engineering becomes a worthwhile pursuit.

**Two ways to add an AI model to a product:**  
- **Shared inference:** Send requests to a public API endpoint for a given model and pay per million tokens or some other consumption-based metric.
- **Dedicated deployments:** Rent GPUs and set up an inference service exclusively for your application, paying per hour of GPU time (or purchase and install GPUs on-premises).

One of the key motivations for adopting open models is that it unlocks unrestricted dedicated inference. With a closed model, we can get dedicated inference if the provider allows it. Open models make inference easier to customize. A hosted API is usually easier to start using.

![Shared_Inference](Shared_Inference.png)

Over time, shifting AI products to dedicated deployments is essential due to:
- **Scale:** You are processing enough volume of traffic that it’s more economical to pay per GPU than per million tokens.
- **Specialization:** You are running a custom or fine-tuned model, or you
have specific latency or uptime requirements.
- **Orchestration:** Your product relies on multiple models and multi-step pipelines and you need to minimize network latency and deployment complexity.  

Note that the switch to dedicated deployments puts one in charge of their own inference engineering.  

When building inference for vertical AI-native apps, you want to add as many constraints as possible by getting specific with your use case.

![Examples](Examples.png)

### Online vs Offline

One of the primary tradeoffs in inference engineering is latency versus throughput. Lower latency makes your application faster, but higher throughput makes it cheaper at scale because you can use fewer GPUs for the same number of users.  

Most AI applications – code completion, chat, voice agents are online applications that run in real time. With an impatient user waiting on the other end of every API call, these online applications should be optimized for latency.  
However, some applications have offline batch inference needs. Offline jobs are better served by high-throughput model deployments where each individual request would be too slow for a good user experience, but the system as a whole processes far more requests per hour in parallel.  
**Some example offline workloads:**
- **Catalog transcription:** Transcribing a back catalog of podcasts, interviews, or other audio to make it searchable.
- **Document processing:** Embedding, converting, or analyzing a set of documents on a regular basis.
- **Corpus preparation:** Cleaning, embedding, or otherwise preparing
massive corpora of data for model training.

It’s possible to have a single model that is used for both online and offline
jobs. Whisper, a speech-to-text model, could be used in both a real-time
dictation app and a batch transcription job. Assuming both use cases
have enough volume, it will be more cost effective to create two separate
deployments for the same model, with one optimized for latency and the
other optimized for throughput.

### Consumer vs B2B  

Applications built for consumers and businesses have different inference
needs.  

Consumer applications are generally much more cost-sensitive and have less predictable usage patterns. A single launch or marketing campaign can drive a spike
in usage overnight.  
Inference engineers working on consumer apps should prioritize marginal cost (the cost of one extra inference request) and flexibility (how the inference setup adapts with demand) while keeping latency and availability at a decent standard.  

Business-to-business products often have better margins and more stable usage but require high availability and consistently low latency. Inference engineers building for businesses must favor latency and uptime,
though cost and scale are important secondary concerns.  

Some additional considerations for both applications:
- **Data sovereignty:** Are your GPUs in a geographic region where you
are allowed to send user data?
- **User privacy:** Are the inputs and outputs of your model kept private
and secure?
- **Regulatory compliance:** Are you and your underlying providers compliant with all relevant regulations?

### Model Selection

All else being equal: hardware, runtime, optimizations, architecture,
inference on a smaller model with fewer parameters will be faster and cheaper than inference on a larger model with more parameters.

At the early stage of a product its best to use prebuilt pay-per-token APIs for powerful frontier models.   
When its time to scale the opposite advice applies: Find or create the smallest, easiest-to-run model that’s smart enough to handle the task at hand.

Which model you pick also affects what inference optimizations are available to you. Inference engines vary in the depth of support for different
model architectures. Stick with popular model architectures to ensure you’ll
find robust support across the performance tooling landscape.

### Model Evaluation

Model evaluation is the practice of systematically measuring model intelligence.  Evals help inference engineers ensure the model is useful before making it fast, and establish a baseline as some performance optimization techniqes risk reducing model quality.

Evals are tailored to specific products, domains, and tasks. Intelligence benchmarks are useful for shortlisting models, but they have
become saturated or even gamed.  
**Goodhart’s Law** states that “when a
measure becomes a target, it ceases to be a good measure," and this
applies to frontier labs’ heavy incentive to show new world-record intelligence benchmarks with each model release.

### Fine Tuning for Domain Specific Quality

Fine-tuning is the practice of taking a pre-trained foundation model and
adapting it to a specific use case by introducing new data. If you can fi ne-tune a small model to pass your evals, you set yourself up for an easier time hitting your latency and cost targets for inference.  

A great example of a domain where fi ne-tuning is effective is translating
English into SQL. General-purpose coding models are good at writing SQL, but these
models are hundreds of billions of parameters. SQL is a relatively
constrained language, so for an application that only needs to generate
SQL queries from natural language prompts, a tiny fine-tuned model
of just a few billion parameters can reach equivalent performance on
this specific task.

### Distillation

Distillation is the process of using a large “teacher” model to train a smaller
“student” model to emulate the larger model’s behavior. Unlike fi ne-tuning
on synthetic data, where the model is trained on input-output pairs, distillation shows the student model the teacher model’s actual probability
distributions, not just its final answers.  
 
This technique sees substantially less real world use than fine-tuning, because:
- You need access to the teacher’s probabilities.
- Running a large teacher and storing its token distributions or computing them during training adds cost. If a small model already classifies tickets well after fine-tuning on labeled examples, there’s little reason to add that step.

In practice, distillation also includes fine-tuning a student on the teacher’s generated answers. DeepSeek-R1-Distill is an example.  

Prefer fine tuning when you have a large number of reliable, task specific labelled examples.  
Prefer distillation when you have a large model that does the task well, but it is expensive to serve.

### Measuring Latency and Throughput

The two most common performance metrics for LLMs are TTFT (time to first token) and TPS (tokens per second).

![Metrics](Metrics.png)

Note that TPS can be a latency
metric (tokens per second per user) or a throughput metric (tokens per
second for the entire inference service). Most people use TPS to mean a per-user latency metric. More specific metrics:
- **Perceived TPS:** The observed tokens per second per user after the
first token (latency).
- **Total TPS:** The total number of tokens generated each second by the
inference service (throughput).
- **Inter-token latency (ITL):** The time between subsequent tokens. An
ITL of 10 milliseconds equates to 100 tokens per second per user.

TTFT and TPS are most commonly used for user-facing LLM systems like
chatbots, where output is streamed to the user. For other requests, like a
tool call for an agent, you instead measure latency as total response time
as the tokens aren’t useful individually.

#### Latency Percentiles

![Latency](Latency.png)

The naive approach is to simply look at an average (mean) TTFT or TPS.
However, this does not tell the whole story. LLM total response time is generally a right-skewed distribution, where most times concentrate around a
mode, but outliers can take significantly longer, which can dramatically affect user experience.

Thus inference engineers measure latency in percentiles.  

![LP](LP.png)

Good performance work also
focuses on reducing P90/P99 latencies for a more reliable user experience.

#### End-to-End Metrics

The other important distinction in metrics is whether you’re measuring
solely inference time: the on-GPU time required to generate tokens or
an end-to-end measurement that accounts for network latency and any
queue time.  

Both inference-only and end-to-end metrics are valuable to know. Inference time tells you how effective your model performance work is, while end-to-end metrics reveal your users’ perception of how fast your application is. When inference time is fast but end-to-end time is slow, turn your
attention to infrastructure rather than model performance optimization.  
Eg. end-to-end latency includes time taken for the request to travel to the server, time taken for the request to wait in a queue due to busy GPUs etc.
