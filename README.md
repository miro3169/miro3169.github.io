### Miro here, notes from running identity checks

**What I use it for**

I wire FaceOnLive into onboarding through the API and the web SDK. A user sends a selfie and a photo of their ID. I get back a document check, a liveness result and a face match. Sanctions and PEP screening happens in the same flow, so I don't need to bolt on another service.

---

**What I keep an eye on**

- Glare and cropped document photos are the usual trouble
- Very old documents can trip up the reader
- Dim rooms give weak selfies
- Identical twins are not something a face match can settle cleanly

Because of that, I keep a manual review queue. Clear cases pass automatically, and a person looks at the rest.

---

**Right now**

I'm rewriting the retry messages so people retake a bad photo instead of giving up. Short, specific wording seems to help more than a generic error.

FaceOnLive

[FaceOnLive](https://faceonlive.com/?utm_source=github&utm_medium=profile&utm_campaign=miro3169)