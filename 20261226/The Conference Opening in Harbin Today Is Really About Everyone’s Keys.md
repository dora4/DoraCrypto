# The Conference Opening in Harbin Today Is Really About Everyone’s Keys

On December 26, the 3rd Artificial Intelligence and Security Conference opened in Harbin.

Hosted by the Chinese Association for Artificial Intelligence and organized by Harbin Institute of Technology, the event featured 7 keynote reports, 12 thematic forums, and more than 200 experts. A few items on the agenda deserve a closer look from ordinary people: **AI and data security, large-model and agent security, and AI adversarial security.**

Put in plain language: experts are focusing on one question — what happens when you hand your data over to AI.

## A Thought Experiment

Imagine you hire a new assistant today.

You say to them: “Here are all my chat records, medical reports, bank statements, company contracts, photos of my family, and my password book. Help me organize and archive them, write an annual summary, and reply to a few emails.”

Would you hesitate?

Most likely, yes. Because you know this assistant can see everything, may or may not remember it, and whether they keep it confidential depends entirely on their conscience.

But with an AI agent, many people do not hesitate. Asking a large model to “help me organize my folders” or letting an agent “manage my to-do list and receipts” has become commonplace in 2026. We are simply giving the same assistant a packaging that does not raise suspicion.

The AI Security Conference is discussing “agent security” for three days because the attack surface is already there: prompt injection, unauthorized access, context leakage, model interfaces in the supply chain… Behind every term lies the question: whose work might your sensitive data be doing?

## The Solution Is Not to Avoid AI, but to Decide What It Can See

Tools are neutral; architecture has boundaries. The real dividing line is: **whether your core data resides in a place that neither AI nor the platform can access.**

From day one, **DoraBox** has been designed to answer this question. It is not a general-purpose cloud drive. It does only one thing: **encrypted storage for private data.**

Here is its four-layer architecture:

**Zero-knowledge system.** The platform side does not know what is stored, how much is stored, or when it was viewed. This is not a promise in a privacy policy; it is an architectural necessity — by design, it has no ability to “see.”

**The keys remain in your hands.** Encryption keys are generated and held locally. The platform does not store, host, or access them. If the server is breached, attackers obtain only a pile of ciphertext. With the key absent from the scene, the safe remains a safe.

**No compromise on cryptographic standards.** AES-256-GCM encryption and Argon2id key derivation — these are mainstream engineering answers against brute-force attacks, not marketing buzzwords. They are choices documented in the white paper.

**No plaintext window across the entire chain.** From device to transmission to disk storage, data never needs to be exposed to any third party for even one second. Local-first, encrypted synchronization.

## Lock the Vault First, Then Bring in AI

The agent era will create a new kind of gap between rich and poor: **those with an encrypted vault and those without.**

When the former use AI, the AI can only see the parts it is allowed to see, while core assets remain locked in a zero-knowledge safe. When the latter use AI, it is equivalent to handing the entire house to a temporary worker who keeps being replaced.

The experts at the Harbin venue are discussing industry-level security issues, but the conclusion can be applied to everyone in just eight characters:

**Lock your private vault first, then talk about intelligence.**

DoraBox — end-to-end encryption, keys in your hands, security all the way.

As AI becomes increasingly capable, may you always hand over only the part you are willing to give.