# It’s not even the end of November, yet data belonging to 70 million people has been left exposed

## — A “breach list” from the autumn of 2026

Here’s a recap of this month’s incidents.

**Sagawa Express (Japan)** — Up to 53 million personal records potentially leaked. Names, addresses, phone numbers, delivery histories. Attack vector: Unauthorized third-party access to the parcel tracking service.

**Rakuten Securities (Japan)** — Up to 15.72 million account records potentially exposed. Names, residential addresses, annual income, financial assets, bank account numbers. Attack vector: Unauthorized access to the test environment.

**Matsuya Foods (Japan)** — 2.38 million records leaked via hacker intrusion.

**Cabinet Office of Japan** — Over 60,000 email addresses compromised, after a contracted private email platform was hacked.

**Osaka City, Japan** — Online administrative systems breached.

**Cityline (Hong Kong)** — System intrusion leading to user data leakage.

**A Hong Kong chain fitness centre** — Unauthorized access to its member database.

**Hong Kong Arts Festival** — Related personal information leaked.

**Critical global PHP vulnerability** — Technical details leaked before patches were released; governments and enterprises across multiple countries rushed to shut down affected websites. China’s Ministry of State Security issued a risk alert.

These are only some of the publicly reported breaches in November 2026.

Add up Sagawa Express and Rakuten Securities alone, and that is nearly 70 million people. Names, home addresses and financial details of 70 million individuals drifted into the dark corners of the internet this autumn, like fallen leaves.

70 million people. More than the total population of many countries.

---

## A pattern proven time and again

I went through reports on dozens of these breaches and spotted a recurring pattern.

Nearly every affected organisation released a statement containing the exact same line:

>
> “We are assessing the scope of the impact.”

TSMC said it. Mitsubishi UFJ said it. Rakuten Securities said it. Sagawa Express said it. Every breached organisation in Hong Kong said it too.

Translated plainly: **They do not themselves know how much data has leaked.**

Why not?

Because the data was stored in plaintext. Intruders broke in, took whatever they could see, and there is no way to tally exactly what was stolen. It is like coming home to a ransacked drawer, with no inventory of what you kept inside. You cannot tell what is missing.

What if the data was encrypted?

An attacker breaks in, opens the drawer, and only sees gibberish. They copy piles of gibberish. They may not even know whether there is anything valuable underneath.

You return to find the drawer has been tampered with — yet you remain calm. You know the contents cannot be unlocked without the key. The key stays with you, and never leaves your control.

That is the difference between encryption and no encryption. It is not merely “harder to steal”. It means **stolen data is useless**.

---

## The words “test environment”: the costliest lesson of 2026

One detail from the Rakuten Securities breach deserves close attention.
Official announcements stated the leak originated from the **test environment**.

A test environment.
The space for developers to run tests — supposedly isolated from live production data, supposedly accessible only internally.

Yet 15.72 million customer accounts — names, addresses, income, assets and bank details — leaked out of this “test environment”.

This tells us the test environment held genuine live data. Either full copies were imported there, or the test system was directly connected to the production database.

The industry term for this is **data drift**: production data quietly drifts into places it should never go — development environments, test environments, staging servers, third-party integration systems. Every extra environment creates another copy of the data. Every extra copy opens another attack surface.

You may think your data lives in one place. In reality, it may be replicated across five or six locations. And the place you guard least carefully is often the attacker’s entry point.

---

## Why DoraBox is not a cloud drive

With that context, let me introduce something.

**DoraBox.**

It is not cloud storage. It is not a file manager. It is not a sync tool.

It is an **encrypted safe**.

Store your most sensitive items inside: ID photos, bank card details, scanned contracts, password backups, seed phrases, medical records — anything you want to keep private from others.

And then it does one core thing: **encrypts them.**

This is not cosmetic encryption, the kind many cloud services advertise. Most cloud platforms hold the encryption keys themselves. They can open your files. They must hand over your data when served with legal orders. If hackers compromise their servers, the keys and data are stolen together.

DoraBox uses **end-to-end encryption**. The encryption key stays solely in your possession. Your data is encrypted on your device before it ever leaves it. Even if intercepted in transit, even if the storage server is hacked, attackers only get meaningless noise.

Without the key, noise remains noise.

---

## Counterintuitive truth: encryption is less about technology, more about habit

Many treat encryption as a purely technical topic: AES‑256, RSA‑4096, zero-knowledge proofs — terms that sound intimidating.

But the breaches of 2026 show a blunt reality: **Almost no leaks happen because encryption algorithms are cracked. Most happen because the data was never encrypted at all.**

Was Sagawa Express’s 53 million-record dataset encrypted? Probably not. Otherwise attackers could not so easily grab plaintext records.

Were member records encrypted at those breached Hong Kong organisations? Judging by the wording “unauthorised access”, the data was likely stored in readable form in databases.

Was the data inside Rakuten Securities’ test environment encrypted? If 15.72 million records could be exported in one batch, attackers would still need separate access to encryption keys — and key management is normally kept separate from raw data.

The problem is never whether encryption is strong enough. The problem is whether you are using it.

Think of a front door lock. The best lock in the world offers no protection if you walk out and leave it unlocked.

DoraBox does not aim to build a stronger lock. It helps you build the habit of locking the door.

The workflow is minimal. Drop files in, and encryption happens automatically. Access requires your authorisation. No confusing settings, no difficult choices, no second-guessing whether you should turn encryption on.

Drop it in, and it is locked. That is all.

---

## The lesson from 70 million people

This November, 70 million people had their data exposed online.

Did they do something wrong?

No. They simply handed their information over to courier firms, securities brokers, restaurants and government bodies — who then failed to protect it.

You cannot stop a courier company from being hacked. You cannot stop a broker from copying live data into a test environment. You cannot secure the email platform a government agency chooses to use.

**But you can secure your own copies.**

Your ID photo sits in DoraBox, encrypted.
Your bank details sit in DoraBox, encrypted.
Your contracts and medical records sit in DoraBox, encrypted.

Even as breaches erupt everywhere else, your copy stays locked away.

In an era of exposed personal data, locking your own drawer is the last line of self-protection.

>
> **DoraBox** — your encrypted safe for private data. End-to-end encrypted, keys stay with you. Drop it in, and it is locked.