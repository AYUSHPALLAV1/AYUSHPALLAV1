<img src="./assets/orbit.svg" width="100%" alt="Ayush Pallav — Applied AI and Python Backend">

<p align="center">
  <a href="https://www.linkedin.com/in/ayush-pallav-63a608294"><strong>LinkedIn</strong></a> &nbsp; · &nbsp;
  <a href="mailto:ayushpallav07@gmail.com">Email</a> &nbsp; · &nbsp;
  <a href="https://github.com/AYUSHPALLAV1?tab=repositories">Repositories</a>
</p>

I build Python APIs and machine learning tools. My work spans language models, computer vision and distributed jobs. I'm looking for applied AI and backend engineering roles in India.

## Explore my projects

| Project | What I built | Tools |
| --- | --- | --- |
| [TempHal](https://github.com/AYUSHPALLAV1/TempHal) | A pipeline that checks which parts of an LLM answer may be out of date | Python · Gemini · SQLite |
| [Crypto fraud detector](https://github.com/AYUSHPALLAV1/crypto-fraud-detector) | A transaction graph and risk scores to prioritize human review | FastAPI · XGBoost · React |
| [TaskForge](https://github.com/AYUSHPALLAV1/taskforge-scheduler) | A scheduler for background jobs with configurable retries | NestJS · PostgreSQL · Redis |
| [V2X animal detection](https://github.com/AYUSHPALLAV1/V2X-Animal-Detection-System) | A prototype that turns camera detections into alerts | YOLO · OpenCV · WebSockets |

<details>
<summary><strong>01 &nbsp; / &nbsp; How do I check for data leakage?</strong></summary>

I found 24 normalized claims shared between training and test in a local TempHal snapshot. The [split builder](https://github.com/AYUSHPALLAV1/TempHal/blob/main/split_claims.py) groups identical claims and excludes conflicting labels before partitioning. It removed exact overlaps on that snapshot. Paraphrases still need a separate check.

For transaction data, my [split audit](https://github.com/AYUSHPALLAV1/crypto-fraud-detector/blob/master/audit_split.py) compares transaction IDs and checks whether resampling changed test labels.

</details>

<details>
<summary><strong>02 &nbsp; / &nbsp; What else am I experimenting with?</strong></summary>

- [Learnable gates on CIFAR-10](https://github.com/AYUSHPALLAV1/Dynamic-Weight-Pruning-via-Learnable-Gates-1) — exploring when small weights can be removed without hurting accuracy.
- [MedQuAD](https://github.com/AYUSHPALLAV1/MedQuAD-Enhanced-Medical-AI-Q-A-System) — retrieving medical references for question answering.
- [Multimodal signal processing](https://github.com/AYUSHPALLAV1/parkinsons-detection-app-) — combining voice, handwriting and eye-tracking features in a research prototype.

The health projects are educational prototypes without clinical validation.

</details>

<details>
<summary><strong>03 &nbsp; / &nbsp; Open source and developer tools</strong></summary>

[My upsc parser contribution to jc](https://github.com/kellyjonbrazil/jc/pull/710) explores how to turn command-line output into structured data.

</details>
