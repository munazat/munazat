<img src="assets/hero.svg" width="100%" alt="Munaza Tariq. I build AI that handles messy, real-life data, and I publish where it fails too. A panel shows three messages scored by UrduStack: a friendly message 0.02, a job scam 0.99, a disguised scam 0.64.">

Shops export broken files. People type in three languages at once. Scammers write `f33` instead of `fee`.
I build tools for that kind of data: scam detection for Pakistani text, customer analytics for online shops, and agents that check their own work.

**[Portfolio](https://munazat.github.io/)** &nbsp;·&nbsp; **[Try BloomStake in 90 seconds](https://stake-to-bloom.munaxa-tm.workers.dev/demo)** (no sign-up) &nbsp;·&nbsp; **[LinkedIn](https://www.linkedin.com/in/munaza-tariq-b3a392318/)** &nbsp;·&nbsp; **[Email](mailto:munaxa.tm@gmail.com)**

## Projects

<p align="center">
<a href="https://github.com/munazat/Ecommerce-Intelligence-Hub"><img src="assets/card-hub.svg" width="410" alt="Ecommerce Intelligence Hub: tells an online shop which customers are leaving, and which are worth a message."></a>
<a href="https://github.com/munazat/UrduStack"><img src="assets/card-urdustack.svg" width="410" alt="UrduStack: catches scams and abuse in Roman Urdu, Urdu and English, even when disguised."></a>
<a href="https://github.com/munazat/Stake-To-Bloom"><img src="assets/card-bloomstake.svg" width="410" alt="BloomStake: bet on your own habit for seven days. Show proof daily and a garden grows."></a>
<a href="https://github.com/munazat/QissaGo-AI-Powered-Travel-Guide"><img src="assets/card-qissago.svg" width="410" alt="QissaGo: chat about your trip and get three ranked day-by-day plans."></a>
<a href="https://github.com/munazat/Autonomous-WCAG-Accessibility-Audit-Agent"><img src="assets/card-wcag.svg" width="410" alt="Accessibility Agent: finds what blocks disabled users on a site, writes the fix, then checks its own fix."></a>
<a href="https://github.com/munazat/CongestAgent"><img src="assets/card-congest.svg" width="410" alt="CongestAgent: spots a jammed network link and moves traffic to a free path in about 2.4 seconds."></a>
</p>

## Check my numbers

Each result links to the page or file it comes from. The last column is what I would tell you in a meeting anyway.

| Project | Result | Where it falls short |
|---|---|---|
| **Ecommerce Intelligence Hub** | On a second real shop it had never seen, predicted 90-day sales were [0.77 to 1.11 times](https://github.com/munazat/Ecommerce-Intelligence-Hub/blob/main/reports/transfer_cdnow.json) what really happened | The £7.1k profit on the card assumes 15% of at-risk and 5% of lapsed customers come back. A real campaign has to confirm that |
| **UrduStack** | [89.7% correct](https://github.com/munazat/UrduStack/blob/main/tests/eval_results_full_t0.4.csv) on 107 messages | Small test set written by our own team. It missed 8 bad messages and wrongly flagged 3 good ones |
| **BloomStake** | Real PayPal sandbox payments, listed on a [public audit page](https://stake-to-bloom.munaxa-tm.workers.dev/audit) | Test money only. Payouts and refunds are tested in code, not yet run live |
| **CongestAgent** | Delay fell from [295 ms to 45 ms](https://github.com/munazat/CongestAgent#results-at-a-glance) in a lab network | A simple fixed rule did almost as well (46 ms) |
| **Pneumonia X-ray model** | [94.9% of pneumonia cases caught](https://github.com/munazat/Efficient-Pneumonia-Detection-Using-Vision-Transformer/blob/main/results/improved_metrics.json) while training 84% fewer parameters | 89.9% overall accuracy, and 43 of 234 healthy scans wrongly flagged. Research only, not for medical use |

## More work

- **[Urdu language pipeline](https://github.com/munazat/Urdu_News_Neural_NLP_Pipeline)**: word vectors, grammar tagging, name finding and topic sorting for BBC Urdu news, with the Transformer written from scratch
- **[Review explainer](https://github.com/munazat/review-explainer-rag)**: reads Amazon reviews, finds similar ones and explains the rating, with no ready-made Transformer parts
- **[Pneumonia X-ray model](https://github.com/munazat/Efficient-Pneumonia-Detection-Using-Vision-Transformer)**: Vision Transformer tuned with most layers frozen
- **[Drone delivery simulator](https://github.com/munazat/Autonomous-Drone-Simulation_AI-Pipeline)**: route planning around no-fly zones on a city grid
- **[Meeting notes tool](https://github.com/munazat/AI-Integrated-Scheduling-Notes-Tool)**: turns calendar events and rough notes into decisions and to-dos
- **[Event management platform](https://github.com/munazat/Database-Project-Fullstack-Event-Management-System-Nodejs)**: registrations, sponsors and payments on Node.js and MySQL

**Tools I use most:** Python, PyTorch, Hugging Face, LightGBM, DuckDB, FastAPI, LangGraph, Streamlit, TypeScript, React, Docker

<sub>Built with others: UrduStack and BloomStake with <a href="https://github.com/Shahoud867">Shahoud Shahid</a>, QissaGo with Dania Waseem and Wajeeha Khalid, the X-ray model with Amaim Anwar and Areeba Arshad, the drone simulator with Amaim Anwar, Dania Waseem and Taiba Tariq.</sub>

<sub>The borders are inspired by Pakistani truck art. The scores in the banner come from <a href="https://github.com/munazat/UrduStack/blob/main/tests/adversarial_results_model.csv">this test file</a>.</sub>
