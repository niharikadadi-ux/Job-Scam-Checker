# Job Scam Checker

A web app that helps job seekers spot fake, vague and outdated job ads. Paste a job description to get a scam score, a ghost score based on the posting's age, and a final judgement with the reasons behind it.

**[Open the app](https://niharikadadi-ux.github.io/Job-Scam-Checker/)** | **[Read the documentation (PDF)](Job-Scam-Checker-Documentation.pdf)**

![Home, paste and result screens](screenshots.png)

## What it does

- **Scam score:** adds fixed points for each warning sign, such as a fee request, a missing company name or a free email address.
- **Ghost score:** shows how stale the posting is, judged by its age.
- **Final judgement:** Safe, Scam, Clickbait or Check first.
- **Company background check:** looks up the company register, official website and website age in free public records.
- **Highlights:** shows the exact words in the ad that raised the score.
- **Privacy:** the ad stays in your browser. Only a company name and website are sent, and only when you tap Check company.

## Built with

HTML, CSS, JavaScript, pattern matching (regex) and rule-based scoring. Company records come from GLEIF, Wikidata and RDAP, which are free and need no keys. There is nothing to install.

## Testing

The app was tested on 20 made-up ads that were not used to set the rules. It got 16 right: 9 of 10 genuine ads and 7 of 10 scams. Every ad and result is in [test-ads.csv](test-ads.csv).

It missed a fake cheque offer, a courier charge and a software licence fee. It also flagged a genuine clerk's job that involves collecting fees.

It has not been tested on real job ads yet.

## Limits

- It reads English only and cannot open links.
- Many genuine small companies are not in the public records, so "no match" does not mean fake.
- Safe means the ad uses the company's known official website and shows few warning signs. It is not a guarantee.

## Next steps

Test on real job ads, adjust the points, and add AI reading.
