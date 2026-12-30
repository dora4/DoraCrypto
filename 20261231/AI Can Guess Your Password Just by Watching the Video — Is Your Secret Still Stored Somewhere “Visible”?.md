# AI Can Guess Your Password Just by Watching the Video — Is Your Secret Still Stored Somewhere “Visible”?

**— DoraBox: Give the “last 20%” of your files a world they cannot read**

## 1. In December, the Whole Internet Was “Teasing” an AI

First, someone posted a video: the phone screen was completely covered, with only two fingers visible, moving up and down — and the AI reported the password being typed.

Then people tried something even more extreme: filming only the upper half of a pen barrel, and the AI guessed the words written on paper; shaking a dice cup a few times, and the AI reported the result.

This was a new model released on December 11. Test videos went viral on social platforms, and netizens called themselves “cyber Sherlock Holmes,” having great fun.

But an AI security expert told the media something that cooled people down: part of the abilities shown in these tests is real — **AI can already collect and infer information you “never provided” from movements, sounds, and images. **Conventional “anonymization” methods once considered safe may be failing.

In other words: the assumption that “what you cover up is safe” is outdated.

## 2. Behind the Hype, the Threat Has Changed Species

Looking back over the past decade, the classic script of personal data breaches was “theft”: database dumping, phishing, cracking cloud servers. So our defenses were also designed around “theft” — make passwords more complex, enable encryption on cloud drives, and after doing these two things, feel at ease.

But the “inference era” is different. It does not steal your files; it **calculates you from every gap you leave behind**. An uncensored corner, a casually shot video, or a “already desensitized” screenshot — all become mineable ore in the eyes of an inference-capable model.

So ask yourself a question, which may make you a little uneasy:

**What kind of environment are the most important files on your phone — mnemonic phrases, contracts, certificates, medical reports, diaries — currently lying in?**

Most people’s honest answer is: the photo album. Or WeChat Favorites. Or a folder called “New Folder,” protected by a password made from a birthday.

They live mixed with ordinary screenshots, sync automatically with the photo album, and are released to the entire directory whenever various apps request read permissions. In this new era, every entry point that can be “seen” is wide open.

## 3. DoraBox’s Approach: Make “Being Seen” Meaningless

Against an AI that can read minds, the most reliable method is not to hide better — it is **to make what it reads meaningless**.

**DoraBox** is not the kind of encryption that simply “adds a password to a folder.” It was reverse-designed according to the threat model of 2026, with three core principles:

**1. The key lives only on your device.**

The key system is generated on the client side and never uploaded or leaves the device. Even the development team has no second key — this is not a promise, but an architecture: under zero-knowledge design, the service provider technically cannot decrypt. Whether hacked or required to hand over data, only ciphertext can be handed over.

**2. The algorithm stack is configured at the top tier according to international standards.**

Data is encrypted with AES-256-GCM; the master password is derived with Argon2id (an algorithm specifically designed to resist GPU brute-force attacks); key exchange uses X25519 elliptic curves. This combination is the recommended configuration of standards bodies such as NIST and IETF, and is currently among the first tier of civilian encryption.

**3. There is no “plaintext window” throughout the entire chain.**

Data is stored locally first; when syncing across devices, it is encrypted locally before transmission over a TLS 1.3 channel, and remains ciphertext on the other device, decrypted and displayed only on authorized devices. The encrypted volume is mounted independently and isolated in a sandbox; even if malware enters the app, it cannot access the contents of the volume.

There is one more thing many people overlook: **mnemonic phrases.** For holders of encrypted assets, a string of mnemonic words is their entire fortune. Taking a photo of the mnemonic phrase and saving it in the album is equivalent to pasting the property deed on the community bulletin board. What it should live in inside DoraBox is an encrypted box that even the manufacturer cannot open, and where only ciphertext remains if the device is lost.

## 4. A Not-So-Romantic but Stable Ending

This article is not meant to sell anxiety. After all, the videos of AI guessing passwords are fun to watch.

It is just hoped that the next time you casually save an important file to your photo album, you will remember that finger watched by the whole internet —

**The way it moves up and down on the screen is already information.**

And the truly secure storage method of this era is: anywhere in the world, and for any sufficiently intelligent model, when it looks at your files, all it sees is ciphertext.

DoraBox. Your safe, which only you can open.