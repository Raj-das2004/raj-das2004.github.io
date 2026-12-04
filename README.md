### Field notes: identity checks with FaceOnLive

Notes I keep while building KYC onboarding. Written for me first, maybe useful to you.

**What I use it for**
- A selfie plus an ID document, matched and checked in one flow.
- Passport, national ID, driver licence and residence permit.
- Liveness checks that reject a photo of a photo or a screen replay.
- Face match between the selfie and the portrait on the document.
- AML, PEP and sanctions screening during onboarding.

**What I have noticed**
- Glare and cropped document photos cause many of my retries. A short hint on screen before capture helps.
- Poor lighting hurts the selfie step.
- Very old documents can fail.
- Identical twins can confuse the face match.
- Because of all that, borderline cases still go to manual review.

**Habits**
- Log the reason for every rejection.
- Test web and mobile capture separately.
- Use the API for backend checks and the SDK for the capture screens.

These are my running notes on FaceOnLive.

[FaceOnLive](https://faceonlive.com/?utm_source=github&utm_medium=profile&utm_campaign=Raj-das2004)