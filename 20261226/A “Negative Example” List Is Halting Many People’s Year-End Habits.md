# A “Negative Example” List Is Halting Many People’s Year-End Habits

On December 25, the Cyberspace Administration of Jiangsu Province released the 2026 annual typical cases of online law enforcement.

The list is short, but the first entry sends a chill down the spine of many internet companies: an app operated by a technology company, which provides generative AI services such as Q&A, image generation, and video generation, was penalized for **failing to conduct security assessments as required**. The notice is quite specific — the company’s AI capabilities came from calling the interfaces of third-party registered large models, but it forgot: the interface belongs to someone else, while the responsibility is its own.

Another case is equally striking: the official website of an electronics enterprise in Shanghai was tampered with. The investigation found that the cause was not some sophisticated attack, but a long-term weak password on the backend administrator account, which was brute-forced.

The two cases share one common point: **the incidents happened precisely in places where people thought “it couldn’t happen.”**

## The Files You Upload Are Living a Life You Cannot See

These final days of the year are a peak period for uploading.

Rushing annual reports, you toss contracts and financial spreadsheets into online tools for AI polishing; organizing photo albums, you upload family portraits and your child’s birth certificate to cloud drives all at once; you even photograph medical reports and save them in a “smart health assistant” for convenience.

Uploading takes only two seconds. But after the file leaves your device, you have no idea what happens to it: Will it be retained for model training? Will it drift through some resale chain? Will the service provider change its privacy terms tomorrow?

The phrase “failed to conduct security assessments as required” in the enforcement case translates, from a user’s perspective, into one sentence — **what you think of as “cloud service” is often actually “someone else’s hard drive.”**

## When It Comes to Storage, the Real Difference Lies in “Partitioning”

That is why many people have recently been discussing a product called **DoraCloud**. Its positioning is straightforward: **one-stop storage for private data and ordinary files**.

Note that this is not an “either-or” choice; it means making distinctions within a one-stop service. Here are several design features worth noting:

**First, partition management.** Movies, reference materials, and work documents go into the ordinary zone, arranged however is most convenient; certificates, contracts, and medical records go into the privacy zone, governed by a separate encryption logic. Most cloud drives treat all files the same way, while DoraCloud believes that data of different sensitivity levels should not live on the same floor.

**Second, encryption happens on the client side before upload.** Files are encrypted on your device before they leave it, and the server only receives ciphertext. This means that even if something goes wrong on the platform side, what leaks out is a pile of unreadable gibberish. This is a different security level from the traditional approach of encrypting in transit while storing plaintext on the server.

**Third, some content can be “visible only locally.”** Multi-device sync is convenient, but not all data deserves that convenience. DoraCloud allows you to set certain folders to exclude them from synchronization — returning the choice to users instead of defaulting to full cloud upload.

**Fourth, files can be found again.** The most common failure of storage products is not loss, but “stored yet impossible to find.” Search by filename, tags, and time dimension; when you dig through old contracts at year-end, you will appreciate this feature.

## A Five-Minute Year-End Check: Where Do Your Files Live Now?

Based on this enforcement notice, here is a self-check list that ordinary users can complete in five minutes:

1. Open the two or three most frequently used cloud tools on your phone and review the sections on “data retention” and “use for model training” in their privacy policies.
2. Separate ID photos, scanned contracts, and medical documents from your photo album — are they currently living together with your selfies?
3. Check the passwords for all your storage accounts: if they are still “company name + birth year,” change them tonight. The tampered website in the enforcement case failed precisely at this step.
4. Officially separate private files from ordinary files. Regardless of the tool you use, first establish the concept of partitioning.

After completing these four steps, you will probably have a new understanding of the word “storage”: **it is not a capacity business; it is a trust business.**

Regulators are turning data security from “advocacy” into “enforcement.” This applies to enterprises, and the same is true for individuals — no one can complete your data compliance for you; tools can only make the task less troublesome.

DoraCloud stores private data and ordinary files in separate partitions, encrypts first, and uploads afterward.

Before gathering your files at year-end, think clearly: are you storing, or merely depositing?