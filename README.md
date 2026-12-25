# lovgolf

Open-source Solana safety and honest backtesting tools. Free, read-only or paper-only, and written to show what **doesn't** work as well as what does.

None of these tools can trade real money, and none ask for keys or wallets.

## Start here

New to checking a Solana token? Begin with **[awesome-solana-token-safety](https://github.com/lovgolf/awesome-solana-token-safety)**: a 60-second checklist plus free tools for each check, and the limits of each. Then try [solana-token-safety-check](https://github.com/lovgolf/solana-token-safety-check) to run the main checks on any token mint.

## Token safety

| Project | What it does |
|---|---|
| [awesome-solana-token-safety](https://github.com/lovgolf/awesome-solana-token-safety) | A curated list of free checks to run before buying a Solana token, with what each shows and its limits |
| [solana-token-safety-check](https://github.com/lovgolf/solana-token-safety-check) | Read-only check of mint and freeze authority, transfer fee, Token-2022 extensions, LP locked % and top holders |
| [solana-rugcheck-toolkit](https://github.com/lovgolf/solana-rugcheck-toolkit) | Read-only tool that scores a token for common scam signs using public APIs |
| [liquidity-volume-check](https://github.com/lovgolf/liquidity-volume-check) | Compares 24h volume with pool liquidity and warns about possible wash volume |
| [trading-repo-safety-scanner](https://github.com/lovgolf/trading-repo-safety-scanner) | Scans a trading-bot repo for key-stealing and other risky code without running it |
| [rug-news-radar](https://github.com/lovgolf/rug-news-radar) | Reads public security and crypto news feeds and writes a daily digest of scam, exploit and rug headlines, with the source and time on every line |

## Backtesting / research checks

| Project | What it does |
|---|---|
| [honest-crypto-backtester](https://github.com/lovgolf/honest-crypto-backtester) | A backtester that charges fees and slippage on every fill, with a walk-forward example |
| [backtest-fee-reality-check](https://github.com/lovgolf/backtest-fee-reality-check) | Shows how fees and slippage can turn a "winning" backtest into a loser |
| [lookahead-bias-checker](https://github.com/lovgolf/lookahead-bias-checker) | Finds backtests that accidentally use future data |
| [build-your-own-honest-backtester](https://github.com/lovgolf/build-your-own-honest-backtester) | A step-by-step guide to building a small honest backtester in Python, with offline sample data and tests |
| [solana-copytrade-wallet-grader](https://github.com/lovgolf/solana-copytrade-wallet-grader) | Grades whether copying a Solana wallet would still have paid when you arrive late |

## Paper trading

| Project | What it does |
|---|---|
| [paper-trading-bot-template](https://github.com/lovgolf/paper-trading-bot-template) | A small paper-trading skeleton with a 1% risk manager and no live-trading code |

## Notes

| Project | What it is |
|---|---|
| [crypto-trading-research-notes](https://github.com/lovgolf/crypto-trading-research-notes) | Plain-language research notes on costs, backtesting traps and scams, including what failed |
| [free-crypto-data-apis](https://github.com/lovgolf/free-crypto-data-apis) | A hand-checked list of free crypto and Solana data sources, with key needs and free-tier limits |

## Creator tools

| Project | What it does |
|---|---|
| [crypto-post-lint](https://github.com/lovgolf/crypto-post-lint) | Checks a crypto draft post before you publish it: length, AI-sounding words, hype and advice wording, hashtags and repeats. Scores 0 to 50, works offline |
| [x-outlier-audit](https://github.com/lovgolf/x-outlier-audit) | Finds the posts that beat their author's usual numbers in a CSV or JSON file, with ratios and format tags. No API key |

## Useful AI agent skills (forks)

Forks of three open-source (MIT) agent skill repos that are useful for writing and research. Each one keeps its original licence and credits its author.

| Fork | Original | What it does and how to use it |
|---|---|---|
| [humanizer](https://github.com/lovgolf/humanizer) | [blader/humanizer](https://github.com/blader/humanizer) | An agent skill that rewrites AI-sounding English so it reads naturally. Use it as a final polish pass on scripts, READMEs and posts, or open its `SKILL.md` and paste your draft under the prompt |
| [last30days-skill](https://github.com/lovgolf/last30days-skill) | [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill) | An agent skill that researches what people said about a topic in the last 30 days across Reddit, X, YouTube, Hacker News, Polymarket and more. Handy for finding timely topics; see its README for setup |
| [marketingskills](https://github.com/lovgolf/marketingskills) | [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) | A collection of marketing skills for AI agents covering copywriting, SEO, conversion and growth. Useful as a reference for headlines, titles and copy |

## A note on trading

Most trading bots and most memecoin traders lose money. I share this work to help others avoid common mistakes, not to promote anything. **Nothing here is financial advice, and no profit is promised.**

## Say hi

Feedback, corrections and suggestions are welcome through issues on any of the repos above. More on X: [@0xhac](https://x.com/0xhac).
