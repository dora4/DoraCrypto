# OpenAI and Anthropic Are Both Testing This Cryptography Tech. Still Think Encryption Is Far Away?

## — When Quantum Computers Start Unraveling the Internet, Are Your Files Ready?

On December 5, an event sent ripples through the tech world.
OpenAI and Anthropic, two fierce rivals in the AI space, issued a rare joint statement.

The core takeaway: **while testing unreleased AI models, each independently discovered vulnerabilities in some internet cryptography technologies.**

These are not merely theoretical weaknesses — they have been found in practice.

The two companies then announced they would move up their timeline for migrating their systems to post-quantum cryptography standards, shifting the target from "several years out" to the first half of 2027. Critical systems will be migrated even sooner.

What does this mean?
It means the cryptographic algorithms that secure your bank transfers, encrypted communications and digital signatures — mathematical tools like RSA and ECDSA that you use every day without ever seeing them — are hitting their limits in the face of more powerful computing.

"Harvest Now, Decrypt Later" is no longer a hypothetical scenario from academic papers. It is an active tactic used by intelligence agencies and hacker groups in the real world: **steal your encrypted data today and store it, then decrypt it once quantum computers mature.**

Your data may already be sitting on someone’s hard drive, waiting in line to be unlocked.

## What Does "Post-Quantum" Have to Do With You?

Most people’s first thought upon seeing "post-quantum cryptography" is: It doesn’t concern me. I’m not an important person.

That view has two flaws.

First: **You do not need to be high-profile for your data to be worth decrypting.**
All it takes is a bank account, a credit card, an electronic contract, a social security number. The encryption protecting this information relies on today’s mainstream cryptographic algorithms. If those algorithms are broken, your financial safety and identity are exposed.

Second: **"Harvest Now, Decrypt Later" means your encrypted data is already being collected today.**
Attackers do not need to crack your encryption right now. They only need to save the encrypted data — like storing a cask of wine — and "uncork it" once quantum computing power is ready.

This is why Alibaba Cloud has begun enabling the post-quantum encryption algorithm X25519MLKEM768 by default in its edge security acceleration products, turned on site-wide with no configuration required from users.

This is also why OpenAI and Anthropic released their joint statement — not because the threat is imminent at this very moment, but because **waiting until it is imminent will be too late.**

Cryptographic migration cannot happen overnight. It involves system architecture, protocol standards, hardware compatibility and staff training. Starting two years ahead gets you ready in time. Starting two months ahead leaves you only hoping for the best.

## What Can an Ordinary Person Do About Encryption?

Frankly, not a great deal.
You cannot upgrade the encryption algorithm in your banking app to post-quantum standards on your own. Nor can you force WeChat to switch its communication protocol to a quantum-resistant scheme. These are responsibilities of platforms and infrastructure providers.

But there is one thing you can, and should, do: **Make sure your most sensitive data is encrypted the moment it is stored.**

Note: this is not the same as "being encrypted after you upload it to the cloud." That covers transmission encryption and at-rest encryption controlled by the service provider; you do not hold the keys, nor do you know the exact implementation details.

What we mean here is: **on your own device, before the file leaves your possession, it is already encrypted.**

These are two entirely different security models.
The first says: I trust the service provider to encrypt it for me. The second says: I do not need to trust anyone, because I encrypted it myself.

DoraBox follows the second path.

## DoraBox’s Encryption Logic: Files Get Their Armor Before They Leave Your Device

Many people understand "encrypted storage" simply as setting a password on a file.

That is not encryption. That is locking it.

What is the difference between locking and encryption? A simple analogy:
Locking puts your file inside a metal box, and you hold the key. If someone gets that key (or picks the lock), the file inside is fully readable.

Encryption transforms the file itself into a jumble of seemingly random characters. Even if someone gets hold of your device, bypasses all system permissions, or even removes the storage chip and reads it directly — all they see is gibberish. Without the decryption key, that gibberish is worthless to them.

This is what DoraBox does.
Photos of your ID card, scanned bank cards, original contracts, seed phrase backups — the moment they are saved to DoraBox, they are processed by encryption algorithms. What lands on the storage medium is ciphertext, not plaintext behind a lock.

Even if the device is lost, the storage is physically read, or an attacker bypasses every layer of system permissions, they still only get ciphertext.
And the decryption key stays firmly under your control.

## Before the Post-Quantum Era Arrives, Here Are Steps You Can Take

OpenAI and Anthropic have pulled forward their cryptography migration timeline to the first half of 2027. Major cloud vendors are also rolling out post-quantum encryption capabilities. These are positive signs — the industry is taking this threat seriously.

Still, there is a window before large-scale systems finish their migration. During this period, protecting your data falls largely on you.

**First, audit your digital assets.**
Open the photo gallery and file manager on your phone, and ask yourself: How many photos of my ID card do I have? Did I save pictures of my bank cards? Where are my scanned contracts stored? Where are my seed phrases and password backups?

You do not need a perfect Excel spreadsheet. You just need to identify anything whose leakage would cause you real financial loss or legal risk.

**Second, pull these highly sensitive files out of their unprotected state.**
If you keep ID photos in your phone gallery: delete them and move them into encrypted storage. If contract scans sit in an ordinary cloud folder: download them, shift them to encrypted storage, then delete the copies from the cloud.

"Unprotected" means the file exists as plaintext somewhere you do not have full control over it.

**Third, assign different protection levels to different kinds of data.**
Not every file needs encryption. Your travel photos and music files do not need it — encryption would only add friction. But your identity documents, financial records, health data, passwords and keys absolutely must be encrypted.

DoraBox is positioned as a digital safe for this second category. It is not meant to replace your cloud drive; instead, it sits alongside it as dedicated space for your most sensitive data.

## A Counterintuitive Truth

Whenever data security and encryption come up, someone always says: "I’m just a regular person. Why would anyone hack me?"

The problem with this thinking is that modern cyberattacks are rarely targeted. No single hacker is singling you out specifically.

Attacks are automated. Hackers run scripts to scan for vulnerabilities at scale, use AI tools to crack weak passwords in bulk, and deploy automated tools to harvest decryptable data. You are not the target — you are just one data point in the statistics.

On December 6, China’s Cybersecurity Bureau of the Ministry of Public Security released its supervision inspection results for large AI models in 2026. The findings: **over 60% of enterprises had security issues in their training data pipelines.** That means the data you submit to AI platforms — documents you upload, prompts you type, images you send — has more than a 60% chance of being inadequately protected at some stage.

That same week, the Ministry of Industry and Information Technology notified 34 apps and SDKs for illegally collecting user information.
That same week, 55 GB of data was stolen from Foxconn.
That same week, 125,000 files from Canadian government networks were leaked.

These incidents look unrelated, yet they all point to one conclusion: **When it comes to protecting your data, you cannot rely on third parties.**

Not because these third parties are malicious. But when they get breached, your data gets exposed alongside theirs. Their emergency response teams will prioritize protecting their own assets, not yours.

The only protection you can trust is the one applied before your data leaves your hands.

Encrypted storage is not paranoia. It is prudence.

*December 7, 2026 | DoraBox — Your privacy deserves encryption.*