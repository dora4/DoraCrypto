# Six Government Departments Issued a Document Concerning Every "Upload" You Make

**— Understanding the Underlying Logic of Personal Data Protection from the *Plan for Governance of Data Circulation Security***

---

December 13 — a day easily overlooked.

The National Development and Reform Commission, the National Data Administration, the Cyberspace Administration of China, the Ministry of Industry and Information Technology, the Ministry of Public Security, and the State Administration for Market Regulation — six ministries and commissions jointly issued a document: *Implementation Plan on Improving Data Circulation Security Governance to Better Promote the Marketization and Value Realization of Data Factors*.

The title is long, and the information it carries is even greater. The core proposition of this document can be summed up in one sentence: **Security must run through the entire process of data supply, circulation, and use, achieving optimal security at minimum cost.**

Pay attention to several keywords: the whole process, the supply side, the circulation side, and the use side. This is not about setting up defenses only at one stage; it means protection throughout the entire lifecycle, from data generation to data destruction.

This is a top-level design at the national level. But if you are an ordinary user, what does this document have to do with you?

The connection is far greater than you might think.

---

## How Much "Circulating Data" Do You Generate Every Day?

Let's do a simple count:

- Waking up in the morning, opening your phone to check the weather — location data is uploaded once.
- Using Alipay to buy a cup of coffee — payment data and consumption records circulate once.
- Sending a voice message on WeChat — voice data and contact relationships are synchronized once.
- Opening a cloud drive to store a scanned copy of a contract — file data is uploaded once.
- Ordering a meal with a food delivery app in the afternoon — address, phone number, and payment information circulate again.
- Scrolling through short videos for half an hour at night — browsing history, dwell time, and interest tags are collected in one round.

This does not even include the invisible actions running in the background of your phone — app update checks, push service registration, advertising SDK data collection, third-party statistical analysis, and so on.

**You generate at least dozens of data circulation behaviors every day. With each one, your information moves from one node to another.**

The six departments' plan states that "security must run through the entire process of data circulation." But for individual users, the problem is that in most of these circulation links, you are neither aware of them nor able to control them.

---

## "Plaintext Transmission" and "Plaintext Storage": Two Terms You Should Understand

On December 16, the Ministry of Public Security just reported the supervision and inspection results of AI large models for 2026. The conclusion: **more than 60% of enterprises have problems in data source, annotation, and use, among other stages.**

Sixty percent. This is not a novice player in one industry; it is the entire AI industry — the sector regarded as representing the future — that has not yet passed the data governance test.

A commentary article on Guangming Online has a more direct title: "Beware of the Data Risks Behind the Booming Development of AI Large Models." It points out that the protection resources of most operating entities remain concentrated on making models "say fewer wrong things," while lacking verifiable and traceable control over where data comes from, who has handled it, what it is used for, and where it ultimately flows.

Two technical concepts involved here are worth understanding for readers without a technical background:

**Plaintext transmission** — data is transmitted over the network without any encryption. It is like sending a postcard: every person who handles it along the route can see what is written on it.

**Plaintext storage** — data is saved on a server without any encryption. It is like placing a document in a drawer without a lock; anyone with permission to open the drawer can see it.

The six departments' plan requires "security to run through the entire process of data supply, circulation, and use." Plaintext transmission and plaintext storage are precisely the opposite of this requirement — data is exposed in two of the most basic stages: transmission and storage.

---

## Encryption Is the Bottom Line, Not the Ceiling, of Data Circulation Security

After understanding the two concepts above, a conclusion naturally emerges: **if data transmission and storage are not encrypted, then the so-called "whole-process security governance" is merely empty talk.**

Encryption is not a new technology. Human history of cryptography dates back thousands of years to the Caesar cipher. Modern computer encryption technology began with the DES standard in the 1970s and has developed for more than half a century. Today, the AES-256 encryption algorithm has become a universal standard for finance, the military, and government-level use.

But for ordinary users, encryption remains something they know is important but do not know how to put into practice.

You know you should encrypt. But what should you encrypt? What should you use to encrypt it? How do you manage the keys after encryption? Will encryption affect the user experience?

These questions block most people at the threshold of encryption.

---

## National Standards Have Already Pointed the Way

The national standard *Cybersecurity Technology — Storage Security Guide*, officially implemented on December 1, 2026, puts forward systematic technical requirements for storage security. The *Administrative Measures for the Use of Cryptography in Electronic Certification Services*, effective July 1 of the same year, regulates the security baseline of electronic certification services from the perspective of cryptographic use.

Together with the six departments' *Plan for Data Circulation Security Governance* on December 13, a series of standards and policies have been intensively introduced in the data security field in the second half of 2026, forming a complete framework ranging from technical standards to administrative regulations.

The common direction of these policies is very clear: **data must be encrypted, encryption must be in place, and the standard for being in place is "verifiable and traceable throughout the entire lifecycle."**

Enterprises are being pushed forward. But what about individual users?

---

## The "Encryption Dilemma" of Individual Users

Frankly speaking, most personal encryption tools currently on the market share a common problem: **they make an either-or choice between "security" and "ease of use."**

Either secure but inconvenient — command-line tools, complex key management, and a technical background required to operate. Ordinary users are overwhelmed as soon as they open the interface.

Or convenient but insecure — products claiming to be "encrypted cloud drives" actually keep the encryption keys with the service provider, who can decrypt your data at any time. The difference from no encryption is only that there is an extra lock you cannot open yourself.

This is the "encryption dilemma" faced by individual users:

- To have security, you must endure complexity.
- To have convenience, you must sacrifice security.
- There is almost no third option on the market.

---

## DoraBox Attempts to Become the Third Option

DoraBox's product positioning directly responds to this dilemma.

It does several things, each corresponding to the pain points mentioned above:

**End-to-end encryption, with keys in the user's hands.** Data is encrypted on your device before being uploaded. The service provider stores only ciphertext and cannot decrypt it without the key. This means that even if the server is compromised (as happened to the United Nations Refugee Agency), attackers obtain only a pile of unreadable gibberish.

**Encryption does not affect the user experience.** The encryption and decryption processes are transparent to users. Storing and retrieving files works no differently from an ordinary cloud drive. The security layer runs underneath, and you do not need to learn any additional operations.

**Privacy files and ordinary files are managed in separate zones.** Echoing DoraCloud's layered storage design, DoraBox focuses on encrypted storage of privacy data. ID cards, bank cards, contracts, medical records — these most sensitive files deserve the highest level of protection.

**Key management is transparent and controllable.** It does not rely on the server to keep keys, nor does it offer the pseudo-security of "we encrypt for you." Key generation, storage, and use remain within the user's control.

---

## From Policy to Product, the Logic Is Consistent

Looking back at the six departments' plan, its core logic can be condensed into three sentences:

1. Data circulation must be secure.
2. Security must run through the entire process.
3. Security should be achieved with cost minimization as the goal.

Translating these three sentences into individual user scenarios:

1. Every upload, synchronization, and file sharing you make should be protected by encryption.
2. From data generation to data destruction, there should be no security blind spot at any stage.
3. You do not need to learn complex cryptography, nor do you need to purchase expensive enterprise-grade security equipment.

This is exactly what DoraBox is doing.

**It is not inventing a new security theory, but putting the data security standards already promoted by the state into products that every ordinary user can use.**

---

## A Final Reminder for 2026

2026 is a year when data security policies have been intensively implemented. From the Q&A on personal information protection policies and regulations at the beginning of the year, to the cryptographic management measures in the middle of the year, to the six-department data circulation governance plan at the end of the year — the state has built a fairly complete framework at the institutional level.

But institutions are institutions, and execution is execution. On the enterprise side, there is regulation, compliance pressure, and penalty mechanisms. For individual users, in the final analysis, it comes down to relying on themselves.

Your data is in your hands. Whether to encrypt it is your own choice.

But at least now, you know what the six departments are saying, what the national standards require, and — that there is a product called DoraBox on the market trying to turn these requirements into something you can use directly.

The choice is yours. But information should not be asymmetric.

---

*DoraBox — End-to-end encryption, so security is no longer a barrier.*