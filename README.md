# Deep Dive

Deep Dive into Site Reliability Engineering, 2nd Edition

---

## About
- **도서**: [Site Reliability Engineering, 2nd Edition](https://www.oreilly.com/library/view/site-reliability-engineering/9798341607675/) (O'Reilly)
- **구성**: 6 Parts · 23 Chapters · 7 Appendices
- **기간**: 2026.12.27 ~ 2027.01.05 (10일)
- 2016년 1판(*How Google Runs Production Systems*)을 전면 재작성한 개정판으로, 클라우드 시대의 프로덕션 변화와 AI가 SRE에 미치는 영향을 새로 다룬다.
- 한국어 번역서가 없어 원서로 읽으며, 쪽수 대신 챕터 단위로 범위를 나눈다.

## Contents

#### day1 (2026.12.27)
- **범위** Preface, **Part I. SRE in Context**
  - Ch.1 Introduction: Modeling What We Do and Why
  - Ch.2 The Value of Reliability
  - Ch.3 Trends in Production
- **정리**
  - [Ch.1 Introduction: Modeling What We Do and Why](day_01/README.md#chapter-1-introduction-modeling-what-we-do-and-why)
  - [Ch.2 The Value of Reliability](day_01/README.md#chapter-2-the-value-of-reliability)

#### day2 (2026.12.28)
- **범위** **Part II. Sociotechnical Foundations**
  - Ch.4 The Cultural Context of SRE
  - Ch.5 SRE Hiring, Training, and Career Management
  - Appendix A. Calculating the ROI of Training Investment

#### day3 (2026.12.29)
- **범위**
  - Ch.6 Organizational Structures for SRE
  - Ch.7 SRE Engagement Models
  - Appendix B. SRE Team Charter Template
  - Appendix C. SRE Team Charter Team Example
  - Appendix D. Example Production Meeting Minutes

#### day4 (2026.12.30)
- **범위** **Part III. Situational Awareness and Continuous Preparedness**
  - Ch.8 Service Level Objectives
  - Ch.9 Observability and Monitoring
  - Appendix E. The Mathematics of Composing SLOs
  - Appendix F. The Mathematics of Latency Alerting
  - Appendix G. Modern Observability: Statistics and ML

#### day5 (2026.12.31)
- **범위**
  - Ch.10 Incident Management and On-Call
  - Ch.11 Learning from Incidents

#### day6 (2027.01.01)
- **범위** **Part IV. Infrastructure Design**
  - Ch.12 Safety Engineering for SRE with STPA and CAST
  - Ch.13 Automation and Tooling

#### day7 (2027.01.02)
- **범위**
  - Ch.14 Testing
  - Ch.15 Capacity Planning

#### day8 (2027.01.03)
- **범위** **Part V. Resilient Products and Emergent Reliability**
  - Ch.16 Data Management
  - Ch.17 Designing for Resilience

#### day9 (2027.01.04)
- **범위**
  - Ch.18 Platform Engineering in SRE
  - Ch.19 SRE at the Tipping Point
  - **Part VI. Outlook**
  - Ch.20 How SRE Supports AI

#### day10 (2027.01.05)
- **범위**
  - Ch.21 How AI Supports SRE
  - Ch.22 SRE in Diverse Environments
  - Ch.23 Future of SRE

## Conventions

1. 정리를 시작할 때 해당 일차의 `day_XX/` 디렉터리를 만들고, 내용은 `README.md` 한 파일에 이어서 작성한다.
2. 메인 README에는 전체 읽기 계획을 유지하고, 정리한 챕터만 해당 일차의 **정리** 항목에 링크한다.
3. 이미지는 `img/`에 일차와 순서에 맞춰 저장한다. 예를 들어 day1의 첫 번째 이미지는 `img/img_01_1.png`로 저장하고 본문에서 `../img/img_01_1.png`로 연결한다.
4. 커밋은 일차별로 하나씩 만들고 메시지는 `docs: day1` 형식으로 작성한다.

## References
- [Google SRE Books](https://sre.google/books/)
- [Site Reliability Engineering 1st Edition (무료 공개)](https://sre.google/sre-book/table-of-contents/)
- [The Site Reliability Workbook (무료 공개)](https://sre.google/workbook/table-of-contents/)

---

## Contributors

|<img src="https://github.com/choijw1004.png" width="150" height="150"/>|
|:-:|
|최장우<br/>[@choijw1004](https://github.com/choijw1004)|
