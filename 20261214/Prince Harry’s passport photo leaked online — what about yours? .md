# Prince Harry’s passport photo leaked online — what about yours?

**— How one security researcher’s blog exposed border systems across six countries**

On December 10, an independent cybersecurity researcher named Ethan Zweir published a blog post.

The post was straightforward: he shared data samples obtained from immigration and customs systems in six countries — Nigeria, Ethiopia, Fiji, Sri Lanka, Zambia and Ghana. Among them were redacted passport photos of Prince Harry and his wife, the Duchess of Sussex.

He did not hack into any system. He simply found vulnerabilities in those platforms.

Two days later, British Prime Minister Andy Burnham announced an urgent investigation. One of his remarks stuck with me:

>
> “Even when breaches of citizens’ information happen in other countries, they still have implications for UK national security.”

Notice the logic here: a British national’s passport details were exposed through a security flaw in a foreign system — and the UK Prime Minister had to step in to respond.

In our global digital world, your data security does not depend on how careful you personally are. It depends on the weakest link among every system that handles your data.

---

## How many ID photos do you have on your phone?

Pause for a moment. Open your phone’s photo gallery or file manager and search these terms:
ID card, passport, driver’s license, bank card, household registration booklet.

If you are like most people, you will likely find some of them. Maybe a photo taken for a visa application, a scanned copy made when opening a bank account, or a backup you saved “just in case.”

What state are these files in on your device?

Most likely: tucked away somewhere in your gallery, named something like `IMG_2847` or `scan001`. Unencrypted, with no access controls, mixed in with your travel snapshots and food delivery screenshots.

Now imagine this scenario: you lose your phone.

Not the kind of loss where it gets stolen and you immediately report it and remotely wipe the device. The kind where you fall asleep in a taxi, step out without noticing, and only realize your phone is gone later.

How long would it take whoever picks it up to find your ID photo in the gallery?

If the phone has no lock screen passcode — seconds. If there is a passcode but no storage encryption — it depends whether they are willing to spend time cracking it or flashing the device.

And a photo of your ID card, front and back, is one of the most valuable pieces of information there is.

---

## The downstream risks of an ID photo

You may think: it is only a photo of my ID. What harm can it do?

Let’s walk through the downstream possibilities:

**Tier 1: Direct impersonation.** With your full name and ID number, bad actors can register accounts, apply for credit loans, or open virtual bank cards on platforms with lax verification. In 2026, many online onboarding flows still accept “upload ID photo + facial recognition” for verification. If an attacker has a high-quality ID photo and uses AI face-swapping, the facial check is not unbeatable.

**Tier 2: Targeted scams.** Armed with your identity details, scam calls are no longer generic cold calls opening with “Hello, this is the police.” The caller can state your name, parts of your ID number, place of household registration, even services you have used before. This level of precision quickly lowers most people’s guard.

**Tier 3: Bulk data sales.** On underground marketplaces, a full personal data package — name, ID number, phone number, bank card number, residential address — is known as a “four-piece set” or “eight-piece set,” selling for hundreds to thousands of currency units. Your ID photo is a core part of this bundle.

**Tier 4: Long-dormant abuse.** Some identity misuse does not surface right away. A criminal may only register a mobile number using your identity, then use it for illegal activity months later. By the time you receive debt-collection calls or a court summons, you may have completely forgotten when or where you saved that ID photo.

---

## “Saved” does not mean “secure”

There is a common misconception to correct here.

Many people treat digital backups as a security measure. They reason: take a photo of my physical ID and store it on my phone as a backup; if the original is lost, I still have the digital copy.

That is not wrong on its own — but it confuses two separate concepts:

- **Backup solves availability**: you can still recover the file if the original is lost.
- **Encryption solves security**: others cannot use the file even if they get hold of it.

Saving an ID photo in your phone’s gallery only addresses availability. It does nothing for security. In fact, it creates a new attack surface: information that once existed only on a physical document now has an extra digital exposure point.

This is where DoraBox comes in.

---

## What DoraBox does

Put simply: DoraBox converts your private data from plaintext storage to encrypted storage.

A simple analogy explains the difference:

- **Plaintext storage**: writing your bank password on a slip of paper and putting it in a drawer. The drawer may have a lock (your phone passcode), but the paper itself is unprotected. Anyone who opens the drawer can read it.
- **Encrypted storage**: encoding that password using a rule only you know — for example, adding a secret offset to every digit. The paper stays in the drawer, but even if someone opens it, all they see is a meaningless string of numbers.

DoraBox’s encryption is not the superficial trick of “setting a password on a folder.” The content is encrypted the moment it is saved. The instant your ID photo is stored inside, it becomes ciphertext.

Even if your device is lost, even if the storage medium is read physically, even if an attacker bypasses all system-level permissions — what they obtain remains a jumble of data that cannot be decrypted without the correct key.

---

## A practical risk-based classification

Not every file needs encryption. Encrypting everything is wasteful, much like you do not need to lock every household item inside a safe.

A practical tiered approach:

**Must be encrypted (risk level: life-altering if leaked):**
Scans or photos of ID cards, passports, driver’s licenses; bank card photos; signature pages from contracts; files containing full account names and passwords; mnemonic phrases and private key backups.

**Recommended for encryption (risk level: major hassle if leaked):**
Medical reports, insurance policies, photos of property deeds and vehicle registration documents, payslips and tax records, backups of important business correspondence.

**No encryption needed (risk level: merely inconvenient if leaked):**
Personal photos, non-sensitive work documents, e-books and music files, social media backups.

DoraBox is built for the first two categories. It is not meant to replace cloud storage — keep your everyday photos and work documents wherever you normally do. It is the safe in your digital life, reserved for the things that can truly hurt you if exposed.

---

## One counterintuitive final point

After every data breach, you will see comments like: “Our data has already leaked everywhere these days. What’s the point of encryption?”

That sounds cynical, but it does not hold up logically.

It is true that some of your information may already have appeared in past breaches. That does not mean all your data is exposed. Leaks happen incrementally: today your phone number leaks, tomorrow your ID number, the next day your bank details. Each leak makes the next attack more damaging, because attackers assemble fragmented pieces into an increasingly complete profile of you.

The value of encrypted storage is not that it guarantees impenetrability. It raises the cost of compromise. When attackers find your data is encrypted, they must spend far more time and effort to extract usable information — and that window may be enough for you to freeze accounts, cancel cards and update credentials before they succeed.

It is the same logic as locking your front door. No lock is unpickable, but a good lock can make a burglar spend ten extra minutes at your neighbour’s door. Those ten minutes matter.

Prince Harry’s passport photo made headlines because he is famous. But the same thing happens to ordinary people every single day — it just never gets reported.

You do not need to be a celebrity to deserve protection.

---

*December 14, 2026 | DoraBox — your ID photos should not live alongside your food delivery screenshots*