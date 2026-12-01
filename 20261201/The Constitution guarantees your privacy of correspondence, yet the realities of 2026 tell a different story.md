# The Constitution guarantees your privacy of correspondence, yet the realities of 2026 tell a different story

——Written on the first day of the Constitution Publicity Week

Today, December 1, the national Constitution Publicity Week of 2026 officially kicks off.

This year’s theme: *Help Xi Jinping Thought on the Rule of Law take deep root in people’s hearts, vigorously promote the spirit of the Constitution, and support the development of the rule-of-law China and a safer China at a higher level.*

The publicity week runs until December 7, and December 4 marks the 13th National Constitution Day.

Article 40 of the Constitution states clearly:

>
> "The freedom and privacy of correspondence of citizens of the People’s Republic of China are protected by law. No organization or individual may, on any ground, infringe upon citizens’ freedom and privacy of correspondence, except in cases where, to meet the needs of state security or of criminal investigation, the public security or procuratorial organs are permitted to censor correspondence in accordance with procedures prescribed by law."

This is a promise the state makes to every citizen.

But today I do not want to discuss legal clauses. I want to talk about a concrete question:

**When your “privacy of correspondence” — your photos, files, chat records, bank card details — are not lawfully inspected, but stolen, can the law get them back for you?**

The answer is no.

The law can punish the thief. But once data is copied, spread and used for crimes — it can never truly be “returned”.

The law protects your rights. But securing your own data is ultimately your responsibility.

## In 2026, data theft has become commonplace

I will not quote those staggering big figures again. But here are a few facts you need to know.

**Japan saw 260 million personal records leaked within half a year.**
Not 26 thousand, not 2.6 million, 260 million. Roughly twice Japan’s total population. Retail, catering, finance, education, logistics — no industry is safe. Sagawa Express alone may have exposed up to 53.23 million personal records.

**South Korea’s major banking systems fell victim to mass breaches.**
Shinhan Bank, KB Kookmin Bank, Hana Bank, BNK Busan Bank — these are not small lending firms; they are South Korea’s largest commercial banks. Multiple banks and media described the hackers’ techniques as “AI-powered”.

**In China, the Ministry of Public Security released 10 typical cases of hacker-related crimes on November 30.**
A criminal gang in Shanxi used hacking tools to take unauthorized control of corporate systems, stealing account credentials and gift cards for profit. Police in Inner Mongolia took down an industrial chain that tampered with fuel dispenser metering data. A test server belonging to a Fujian company was left online mistakenly and came under attack, causing massive abnormal outbound calls on its call system.

These incidents did not happen in war-torn countries or badly managed small firms. They happened in the world’s third-largest economy (Japan), the world’s tenth-largest economy (South Korea), and right here around us.

**The core problem: once your data sits as plaintext on someone else’s server, you can only hope that server will not be hacked. And the year 2026 has shown us — hope is not enough.**

## The law punishes harm after the fact; you need protection beforehand

The Constitution Publicity Week carries great significance. It helps every citizen understand their rights, and every organization know where the legal red line lies.

But the essence of law is accountability after harm occurs.

If someone steals your data — the law can arrest, convict and fine them. But your data has already leaked.

If someone opens credit cards using your identity — the law can cancel those cards and penalize the banks. But your credit record is already damaged.

If someone misuses your photos — the law can order deletion, compensation and imprisonment. But the photos are already circulating online.

**The law defends your rights, yet it cannot reverse the harm.**

It is like calling the police and catching a burglar who broke into your home, but your lost heirloom will not come back.

Therefore, rather than relying on the law to seek justice after damage is done, it is better to make your data unreadable before an attack succeeds.

## “Unreadable” is more reliable than “recoverable”

The core design philosophy of DoraBox can be summed up in three words:
**Unreadable.**

Not “hard to open”. Not “requiring complicated steps”. For nearly all third parties, it is **impossible to unlock**.

How is this achieved?

### 1. Your encryption keys stay solely in your possession

DoraBox never uploads your encryption keys to its servers. Never. Not in the past, not now, and not in the future.

That means even if DoraBox’s servers are hacked, attackers will only see ciphertext. Even if a court order demands DoraBox hand over your data, all they can provide is ciphertext. The service simply does not hold the keys — not because it refuses to surrender them, but because they never exist on the server side.

### 2. Repeated failed verification leads to key erasure

After multiple consecutive failed verification attempts, DoraBox erases the local key. The encrypted data remains stored, yet it can no longer be decrypted by anyone.

For attackers: failing to guess the passphrase does not merely mean they cannot unlock it — the data effectively vanishes.

### 3. No backdoors, no convenient bypasses

DoraBox has no “forgot password” feature. No reset via email. No customer-service unlock.

These functions sound convenient. But every such convenience creates an attack surface. A password-reset function means the service provider can decrypt your data — and can be compelled to decrypt it. Customer support unlock means a human staff member can access your data, and that person may be targeted via social engineering.

DoraBox chooses inconvenience. This inconvenience protects you.

### 4. Encryption designed for the year 2036

AES-256-GCM encryption, Argon2id key derivation, X25519 key encapsulation. Cybersecurity researchers have confirmed the “harvest now, decrypt later” threat model: hackers do not attempt decryption today; they store ciphertext and wait until quantum computing matures. DoraBox’s architecture reserves an upgrade path for post-quantum algorithms. Data you store today stays secure ten years down the line.

## Law sets the baseline; encryption builds the defensive line

Constitution Publicity Week reminds us: the state safeguards your rights.

Data breaches in 2026 remind us: protection of rights does not equal protection of raw data.

Law and data encryption are not an either-or choice. They form two layers of protection:

- **Law is the baseline**: it clearly tells everyone that data theft is a crime, and privacy violations carry severe consequences. This matters greatly.
- **Encryption is the defensive line**: even if someone ignores the law and chooses to attack, whatever they steal remains unusable. This matters even more.

The baseline ensures “crimes will be prosecuted”. The defensive line ensures “crimes yield no usable gain”.

A healthy society needs both.

The Constitution and laws give us the baseline. DoraBox gives you the defensive line.

## Who guards your privacy of correspondence?

Article 40 of the Constitution states your privacy of correspondence is protected by law.

But law is written text. It needs enforcement, compliance and defense.

In the physical world, public security organs, procuratorates and courts enforce the law.

In the digital world, who guards your privacy of correspondence?

The answer: your apps, cloud drives, messaging software, device manufacturers — they are supposed to do this work. Or rather, they **ought** to do it.

But everything that happened in 2026 proves there is a huge gap between “what they ought to do” and “what they actually deliver”.

260 million personal records leaked in Japan. South Korea’s banking systems were breached. Criminal gangs in China stole corporate data using hacking tools.

These companies and institutions **ought** to protect your data. They failed.

**In a world where “ought to be secure” grows increasingly untrustworthy, DoraBox offers protection that does not depend on promises.**

It does not rely on the assumption “we should be safe”. It relies on an architecture where compromise yields no reward.

Not because DoraBox’s team works harder, is more responsible or more ethical than other companies. From the start, DoraBox is built so that server compromise does not compromise your secrets: keys are not stored on servers, so breaching the server achieves nothing; brute-force attempts trigger key erasure, so forced attacks also achieve nothing.

**This is not trust. This is mathematics.**

## Today marks the first day of Constitution Publicity Week

Over the coming week, you will see many promotions on the spirit of the Constitution, reports on the development of the rule of law, and discussions about citizens’ rights.

All of these are positive.

But while you welcome the progress of the rule of law, consider one practical thing:

Pick up your phone and ask yourself — where is your most sensitive data right now? Is it stored encrypted? Do you hold the encryption key?

If the answer makes you uneasy, DoraBox can help lock those irreplaceable assets into a vault only you can open.

The law protects your rights. DoraBox protects your data.

**DoraBox — encrypted storage for private data, zero-knowledge architecture, local key management, no plaintext in the full pipeline, post-quantum-ready encryption design.**