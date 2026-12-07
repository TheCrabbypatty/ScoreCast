# ScoreCast

Predict your score on a real test from your practice test scores, with a trust meter showing how reliable the prediction is and what to do next to make it more reliable.

Built for [BUILD 4 ALL](https://devpost.com/submit-to/31297-build-4-all) (Dec 5–12, 2026), a single-page web app. No build step, no server: open `index.html` in a browser and it just works.

## How it works

1. **Set your test.** Presets for a class test (/100), SAT (/1600), ACT (/36), AP (/5), or a custom scale. Optionally add a goal score and the real test date.
2. **Add practice scores.** Each entry has a date and how you took it: timed full-length, timed partial, or untimed.
3. **Get your prediction.** ScoreCast combines a recency-weighted average with a damped trend and shows a likely range, not just one number.
4. **Check the trust meter (0–100).** It breaks down into four factors: amount of data, consistency, test-like conditions, and recency. A trajectory chart shows how your scores are moving.
5. **See what to do next.** The app targets your weakest trust factor, including how many more practice tests you would need at your current pace to hit your goal.

Three one-tap example students (steady climber, inconsistent scores, only one test) make it demo-ready in seconds.

## Submission

- Hackathon: BUILD 4 ALL, Devpost
- Submission window: Dec 5, 9:00 a.m. PST – Dec 12, 8:00 p.m. PST
- Demo video (max 3 min) required

Built by Patrick Chen (TheCrabbypatty).


## Last Updated

<!-- TIMESTAMP_START -->
_Last updated: 2026-12-07 10:44 UTC_
<!-- TIMESTAMP_END -->
