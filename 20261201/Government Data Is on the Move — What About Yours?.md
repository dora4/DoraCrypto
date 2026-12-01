# Government Data Is on the Move — What About Yours?

## — As the State Advances Data Sharing, How Can Individuals Uphold Their Personal Data Sovereignty?

Two developments unfolded on the same day.

On the morning of December 1, the 2nd 2026 “AI+” Industrial Ecosystem Conference opened in Zhongguancun, Beijing. Its core theme: *Fostering new forms of intelligent economy and scaling innovative application paradigms*. Put plainly: get AI and data flowing and turn them into productive value.

On the same day, the National Data Administration released an in-depth interpretation of the *Regulations on Government Data Sharing*. It laid out three clear priorities: channel government data back to grassroots authorities, empower frontline teams to cut administrative burdens, and scale pilot use cases. Zhang Wang from the National Data Administration remarked: “Policy design accounts for one part; execution accounts for nine.”

In plain language: **data needs to circulate, be shared, and be put to work.**

This is a positive development at the national level. Interconnected government data means less repetitive form-filling for grassroots staff, fewer document submissions for enterprises, and sharper, more evidence-based governance supported by AI.

Yet every time I see the phrase “data in circulation”, one question comes to mind:

The state is unlocking government data, corporate data flows across supply chains, and AI ingests every dataset it can reach. **What about your own data? It is also moving — without your knowledge, beyond your control.**

## Your Data Is Busier Than You Realize

Grab your phone and think:

- Your WeChat chat logs reside on Tencent’s servers
- Your photos sit on iCloud or Google Photos
- Your location trails are stored within Amap or Baidu Maps databases
- Your purchase history lives on Taobao, JD and Pinduoduo systems
- Your health records are kept in Apple Health or Huawei Health cloud services
- Your documents are saved on WPS, Shimo and Feishu servers

They are not just “resting in storage”. They are in constant motion.

With every app update, your data may be migrated to new server infrastructure. With every corporate acquisition, your data may be transferred to a new data controller. With every new third-party SDK integrated, another party gains potential access to your information. With every new AI feature rolled out, your data may be used for model training.

**You think you are “storing” your data somewhere. In reality, you are handing it over to a system. You do not decide how that system uses your data, who it shares it with, or how long it keeps it.**

Government data sharing is governed by formal regulations, overseen by the National Data Administration, and bound by clear security accountability frameworks.

What safeguards your personal data? A thirty-thousand-word User Agreement? Have you ever read it all?

## 2026 Delivers Three Stark Wake-Up Calls

Data breaches used to feel like isolated incidents in prior years. 2026 has made them commonplace.

**Japan: 260 million personal records leaked within half a year.**
Figures published by the Personal Information Protection Commission of Japan in October show that just months into the fiscal year (April 2026 – March 2027), roughly 260 million personal records had been exposed — twice Japan’s population. Retail, catering, finance, education and logistics sectors were all compromised. Sagawa Express alone may have leaked up to 53.23 million records.

**South Korea: Major banking systems breached in succession.**
Starting in late September, Shinhan Bank, KB Kookmin Bank, Hana Bank and BNK Busan Bank fell victim to hacks exposing customer data. South Korean President Lee Jae-myung ordered a full investigation. Multiple banks and local media described the attacks as “AI-enabled”.

**China: Ministry of Public Security released 10 typical hacking crime cases on November 30.**
A criminal gang in Shanxi used hacking tools to seize control of corporate systems, stealing credentials and gift cards for profit. Police in Inner Mongolia dismantled a criminal ring tampering with fuel dispenser metering data.

Three wake-up calls, three advanced economies — none spared.

**The core issue is not which organisation has stronger firewalls. The truth: as long as your data sits as plaintext on someone else’s system, you are hostage to their security posture.**

## “Data Sovereignty” Is Not Only a National Concept

The term “data sovereignty” has traditionally referred to a nation’s jurisdiction over data within its borders. The EU GDPR, China’s *Data Security Law* and *Personal Information Protection Law* are national frameworks built around this principle.

But events of 2026 show that **individuals also need personal data sovereignty — control over their own data.**

What does personal data sovereignty mean?
Simply put, three rights:

1. **Know** where your data resides
2. **Decide** who can access it
3. **Control** when it is permanently deleted

These sound basic. Open any mainstream cloud storage service, though: do you know how many copies of your files exist? Across how many data centres? Which third parties hold access privileges? How long after deletion do traces linger on servers?

You do not know. Those choices are not yours to make.

## DoraCloud Takes an Approach Against the Mainstream Grain

The commercial logic of mainstream cloud storage: **Keep as much of your data as possible within our system.**
Your data is an asset to them — for AI training, targeted recommendations, behavioural analytics and commercial monetisation.

DoraCloud’s logic works in reverse: **Help leave as little of your sensitive data as possible inside any system — including our own.**

How? **Partitioned storage.**

DoraCloud splits your files into two separate domains:

**General Workspace** — work documents, travel photos, study materials, everyday files. Fast sync, instant cross-device access, AI assistant search and organisation. The user experience matches mainstream cloud drives.

**Privacy Vault** — ID documents, contracts, financial records, medical files, password notes. Protected by end-to-end encryption: files are encrypted locally on your device before upload. DoraCloud’s servers only store ciphertext. Encryption keys remain exclusively in your possession.

What does this mean?

Within the Privacy Vault, **DoraCloud itself cannot see what you store.** It acts merely as a transport pipe for encrypted data. If DoraCloud is compelled to hand over data — whether by hackers, insiders or any other party — all that can be surrendered is a stream of undecipherable bytes.

**This is not a security promise. It is an architectural impossibility.**
It is not “we pledge not to look at your data”; it is “we are technically incapable of reading your data”.

## Why Partitioning Is the Critical Design Choice

Some may ask: why not encrypt everything?

Full encryption brings a trade-off: full loss of usability. AI assistants cannot parse your files, online preview fails, quick sharing breaks. You would need to decrypt files manually every time you access them.

DoraCloud’s partition design rests on a pragmatic observation:
**80%–95% of your files do not require maximum protection.**
Work slides, holiday photos, learning materials — the harm from exposure is low, while convenience matters greatly.

**5%–20% of your files demand the highest security tier.**
ID scans, bank details, contract copies, medical reports, seed phrases — exposure can trigger catastrophic consequences.

Partitioning gives that critical 5% vault-grade protection, while keeping the remaining 95% fully convenient.

This is not a compromise between security and convenience.
It is a design that lets security and convenience each serve their purpose.

## Choices in an Era of Flowing Data

Let us circle back to today’s AI+ conference and the *Regulations on Government Data Sharing*.

The state promotes data circulation because flowing data creates value. That is sound.

Yet there are two kinds of data flow:
**Controlled flow**: government data shared within a secure framework, bounded by regulations, accountability rules and audit trails.
**Uncontrolled flow**: your personal data passes through apps, SDKs, third parties, subcontractors and AI models without your awareness. You cannot track where it goes, nor stop its spread.

You cannot stop uncontrolled data flows entirely. Under today’s technical and legal landscape, you cannot force every data processor to explain themselves.

**But you can do one thing: keep your most critical data out of that uncontrolled pipeline from the start.**

Place ID scans, contracts, financial records, seed phrases — the irreplaceable things you cannot afford to lose — inside an encrypted vault. There, the data remains yours alone.

The era of flowing data is here. State data flows, enterprise data flows, AI datasets flow.

At least for the data you care about most, you can choose not to let it flow freely.

**DoraCloud — Partitioned management for private and general files, end-to-end encryption, keys held by users, platform holds no decryption keys.**