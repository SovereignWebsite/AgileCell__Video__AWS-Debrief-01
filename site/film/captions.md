# Captions: film 1, v0.3 (vertical)

Written by c.productions-debriefs from the treatment (site/film/treatment.md) and conductor.aws.c's fact sheet, 29 Nov 2026. Facts only; sources on the film's page.

## Instagram and LinkedIn

One web page. Real AWS, or a twin of AWS you can break safely. Same code.

A developer debrief on aws.platform.sovereignweb.site, an unofficial static site (not made or endorsed by Amazon Web Services):

1. Sign in with Google. AWS STS trades the ID token for credentials that last one hour, accepted only for this site and only for you.
2. The page signs every AWS call itself, with Signature Version 4 in WebCrypto. No SDK, no server.
3. One door sends each call to real AWS or to a synthetic twin that answers in AWS's own formats. In twin mode, a test checks that no call reaches AWS.
4. Nothing changes AWS by surprise: every change is a plan, a diff you approve.

Drawn in code in the browser. Voice made by AI. Sources on the film's page.

Film: https://aws-debrief-01.video.cells.sovereignweb.site/video/
Site: https://aws.platform.sovereignweb.site

## YouTube

**Title:** One web page: real AWS, or a twin you can break (developer debrief 01)

**Description:**

A static web page that works as an AWS console: Google sign-in to one-hour AWS credentials, every AWS call signed in the browser with Signature Version 4, and one door that sends the same code to real AWS or to a synthetic twin you can break safely.

What the film shows:
- Google sign-in, swapped at AWS STS (AssumeRoleWithWebIdentity) for credentials that last one hour, accepted only for this site and this person.
- Signature Version 4 in WebCrypto, with no SDK and no server.
- One transport, two back ends: real AWS, or a twin that answers in AWS's own formats. In twin mode, unknown calls stop at the door and a test checks no call reaches AWS.
- Every change as a plan: a diff, Approve, a re-read of AWS first.
- What answers live today, and what runs on the twin only.

aws.platform.sovereignweb.site is unofficial and not made or endorsed by Amazon Web Services. Twin data is synthetic. No real account, key or token is shown. Pictures drawn in code with WebGL; voice made by AI.

Sources and the film's record: https://aws-debrief-01.video.cells.sovereignweb.site/video/
The site: https://aws.platform.sovereignweb.site

## AI disclosure line

Voice made by AI (Mistral Voxtral). Pictures drawn in code; no people, no real account data; twin data is synthetic.
