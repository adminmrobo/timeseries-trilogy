**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

![시계열 3부작 표지](assets/img/cover_index.webp)

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# 시계열 3부작 — ARIMA와 LSTM

lookback 14일과 window 14일은 같은 말일까? 같은 창을 보고도 ARIMA는 가중 평균을, LSTM은 조합을 찾는다. 며칠을 돌아볼지에서 시작해 숨은 상태와 고차원, "신경"이라는 이름의 아이러니까지, 3부 21쪽으로 따라가는 연구실 해설 대시보드입니다.

- 사이트: https://adminmrobo.github.io/timeseries-trilogy/
- 목차: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.html) · 퀴즈 정답 모음: [00_answers.html](https://adminmrobo.github.io/timeseries-trilogy/00_answers.html)
- 글 · 안상선 ((주)M-Robo 대표) · AI 보조 제작

## 언어

지금은 **한국어판만** 있습니다. 2026-11-11 최신 연구실 스킬로 전면 다시 쓰면서 이전 외국어판(영어·중국어·일본어·우즈베크어·러시아어·베트남어)은 내렸고, 한국어판 검토가 끝나면 다시 만듭니다.

<!-- i18n:langtable -->
| 언어 | 파일 이름 | 바로 보기 |
|---|---|---|
| 한국어 | `00_index.html` | [바로 보기](https://adminmrobo.github.io/timeseries-trilogy/00_index.html) |
<!-- /i18n:langtable -->

## 무엇을 배우나

| 부 | 주제 | 쪽 | 대결 결과 (검증 MAE, 만 원) |
|---|---|---|---|
| 1부 | 며칠을 돌아볼 것인가 — lookback·window, 훈련·검증·시험 나누기, AR(14) 한 걸음씩, 한 번에 vs 굴려 가며, 세 선수 7·14·30, 학습 샘플 수 | 1-1 ~ 1-7 | AR(14) 3.16 vs AR(30) 2.74 → 주판봇 승 |
| 2부 | 같은 창, 다른 생각 — 계산기형 vs 독서형, LSTM 게이트, 가중합 vs 비선형 조합, 평평한 면 vs 휜 면, 표현 학습, 특성공학 | 2-1 ~ 2-7 | AR 2.89 vs LSTM 0.82 → 주판봇 승 |
| 3부 | 숨은 상태, 고차원, 그리고 신경의 아이러니 — HMM과 LSTM, 커널 트릭, 기준선 먼저, 표현력과 탐색, 과적합과 절제, 커넥톰 | 3-1 ~ 3-7 | AR 3.08 vs LSTM 2.97 → 무승부 (차이 5% 이내) |

3부 끝에서 봉인했던 시험 50일을 한 번만 엽니다(LSTM 2.06, AR(30) 2.37). 판정은 미리 정한 규칙(검증 기준)대로 바꾸지 않습니다.

## 페이지에 들어 있는 것

- 쪽마다: 원래 대화를 살린 대화 노트, 페이지 안에서 직접 돌려 보는 계산(AR 적합, 롤링 예측, 작은 LSTM·MLP), 용어 말풍선, 확인 퀴즈(전체 178문항)
- 부마다 마지막 쪽에 대결: 인턴 시아가 심판 깃발을 들고, 인턴 모아와 방청석의 누군가들이 지켜봅니다
- 지식 색인: 개념 799개, 관계 1,126개 (21쪽 합계) · 온톨로지·서지 꾸러미: JSON-LD, Turtle, CSV, CSL-JSON, BibTeX, RIS
- 부마다 파이썬 코드(numpy·statsmodels·PyTorch) — 페이지의 숫자를 그대로 다시 만든다
- 매출 기록 데이터는 설명용으로 만든 모형이며 실제 데이터가 아닙니다.

## 등장인물

| 이름 | 역할 |
|---|---|
| 박사 | 해설과 판정. 판정은 숫자대로 내린다 |
| 조수(하루) | 실험 진행과 숫자 발표. 판정은 하지 않는다 |
| 초파리 연구원 | 의심하는 쪽. 기준선과 검증부터 본다 |
| 주판봇 | 확신하는 쪽. 높은 숫자에 건다 |
| 인턴 시아 | 대결 심판. 시작 신호와 판정 확인 깃발 |
| 인턴 모아 | 방청석 응원과 안내. 대결이 끝나면 차를 권한다 |
| 미공개 X1·X2·X3 | 방청석의 누군가(실루엣). 목차의 "미공개 식구 보기" 버튼을 눌러야 보인다 |

## 파일 구성

| 파일 | 내용 |
|---|---|
| `index.html` | 첫 화면 (목차로 옮겨 감) |
| `00_index.html` | 목차, 매출 기록 목록, 대결 규칙, 강의자 키트, 등장인물 |
| `00_answers.html` | 퀴즈 178문항 정답·풀이 (인쇄용) |
| `1_1_…html` ~ `3_7_…html` | 본문 21쪽 (그림이 모두 들어 있는 단일 파일) |
| `cover_manifest.json` | 표지·온톨로지·번역 현황 목록 (현황판용) |
| `docs/` | 쪽별 이미지 명세서, 표지 지시문(`COVER_PROMPTS_timeseries.md`), 목차 헤드·썸네일 지시문(`THUMB_PROMPTS_timeseries.md`), 지식 색인 등록분 |
| `assets/img/` | 표지 4장(목차·1~3부, 1600·960 WebP), 목차 헤드 배경, 썸네일 21장, 공유 미리보기, `src/`에 받은 원본 PNG |

그림은 Genspark로 만들었습니다(2026-11-11).

## 참고 문헌

1. Box & Jenkins (1970), Time Series Analysis: Forecasting and Control
2. Hyndman & Athanasopoulos (2021), Forecasting: Principles and Practice (3rd ed.)
3. Hochreiter & Schmidhuber (1997), Long Short-Term Memory, Neural Computation
4. Gers, Schmidhuber & Cummins (2000), Learning to Forget: Continual Prediction with LSTM, Neural Computation
5. Rabiner (1989), A Tutorial on Hidden Markov Models and Selected Applications in Speech Recognition, Proceedings of the IEEE
6. Cortes & Vapnik (1995), Support-Vector Networks, Machine Learning
7. Aizerman, Braverman & Rozonoer (1964), Theoretical Foundations of the Potential Function Method in Pattern Recognition Learning
8. Rumelhart, Hinton & Williams (1986), Learning Representations by Back-Propagating Errors, Nature
9. Makridakis, Spiliotis & Assimakopoulos (2018), The M4 Competition: Results, Findings, Conclusion and Way Forward, IJF
10. Makridakis, Spiliotis & Assimakopoulos (2020), The M4 Competition: 100,000 Time Series and 61 Forecasting Methods, IJF
11. Smyl 외 (2018), M4 Forecasting Competition: Introducing a New Hybrid ES-RNN Model, Uber Engineering Blog
12. Dorkenwald 외 (2024), Neuronal Wiring Diagram of an Adult Brain, Nature
13. Balasubramanian (2021), Brain Power, PNAS

## 라이선스

- 글: [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/)
- 캐릭터(박사 · 조수 하루 · 초파리 연구원 · 주판봇 · 인턴 시아 · 인턴 모아 · 미공개 X1~X3)의 이름·설정·그림은 저작권자 안상선에게 있으며 허락 없이 쓸 수 없습니다.

## 만든 도구

- 해설 대시보드: [ahnboat_lab_explainer](https://github.com/adminmrobo/ahnboat_lab_explainer) (ai-lab-explainer, 캐릭터 팩 1.4)
- 캐릭터 그림: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (86d04ac)

---

<a id="en"></a>

# Time-Series Trilogy — ARIMA and LSTM

Is a 14-day lookback the same thing as a 14-day window? A lab explainer dashboard in 3 parts and 21 pages, from how many days to look back to hidden states, higher dimensions and the irony of the name "neural".

Only the **Korean edition** is available right now. The series was fully rewritten on 2026-11-11 with the latest lab skill; the earlier translated editions were taken down and will be rebuilt after the Korean edition is reviewed. Start here: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.html).

Characters: Professor, Assistant (Haru), Fruit Fly Researcher, AbaBot, intern Sia (duel referee), intern Moa (audience, guide) and three unrevealed silhouettes X1–X3 (audience). Text: CC BY-NC 4.0. Character names, settings and artwork © Ahn Sangsun; not to be used without permission.

---

<a id="zh"></a>

# 时间序列三部曲 — ARIMA 与 LSTM

回看 14 天的 lookback 和 14 天的 window 是一回事吗？这是一套分 3 部、共 21 页的研究室讲解仪表板。

目前只有**韩语版**。本系列已于 2026-11-11 用最新的研究室技能全面重写，原有外语版已下架，韩语版审阅完成后会重新制作。入口：[00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.html)。

登场人物：博士、助手（Haru）、果蝇研究员、算盘宝、实习生 西娅（对决裁判）、实习生 茉雅（观众席·引导），以及未公开的剪影 X1~X3（观众）。文字：CC BY-NC 4.0。角色名称、设定和图画的著作权属于 Ahn Sangsun，未经许可不得使用。

---

<a id="ja"></a>

# 時系列三部作 — ARIMA と LSTM

14日の lookback と 14日の window は同じものでしょうか。3部21ページでたどる研究室の解説ダッシュボードです。

現在は**韓国語版のみ**です。2026-11-11 に最新の研究室スキルで全面的に書き直し、以前の外国語版は取り下げました。韓国語版の確認が終わってから作り直します。入口：[00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.html)。

登場人物：博士、助手（Haru）、ショウジョウバエ研究員、アバボット、インターンのシア（対決の審判）、インターンのモア（観客席・案内）、未公開のシルエット X1〜X3（観客）。文章：CC BY-NC 4.0。キャラクターの名前・設定・絵の著作権は Ahn Sangsun にあり、許可なく使うことはできません。

---

<a id="uz"></a>

# Vaqt qatorlari trilogiyasi — ARIMA va LSTM

14 kunlik lookback bilan 14 kunlik window bir narsami? 3 qism, 21 sahifadan iborat laboratoriya tushuntirish paneli.

Hozircha faqat **koreyscha nusxa** mavjud. Seriya 2026-11-11 da eng yangi laboratoriya koʻnikmasi bilan toʻliq qayta yozildi; avvalgi tarjimalar olib tashlandi va koreyscha nusxa koʻrib chiqilgach qayta tayyorlanadi. Boshlash: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.html).

Qahramonlar: Professor, Yordamchi (Haru), Meva pashshasi tadqiqotchi, AbaBot, stajyor Sia (bellashuv hakami), stajyor Moa (tomoshabinlar, yoʻl koʻrsatuvchi) va oshkor qilinmagan uchta siluet X1–X3 (tomoshabinlar). Matn: CC BY-NC 4.0. Qahramonlar nomlari, tavsiflari va rasmlariga mualliflik huquqi Ahn Sangsunga tegishli; ruxsatsiz foydalanish mumkin emas.

---

<a id="ru"></a>

# Трилогия о временных рядах — ARIMA и LSTM

Ретроспектива (lookback) в 14 дней и окно (window) в 14 дней — это одно и то же? Учебная панель лаборатории из 3 частей и 21 страницы.

Сейчас доступна только **корейская версия**. 2026-11-11 серия полностью переписана по новейшему навыку лаборатории; прежние переводы сняты и будут сделаны заново после проверки корейской версии. Начать: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.html).

Персонажи: Профессор, Ассистент (Хару), Исследователь Дрозофила, АбаБот, стажёр Сия (судья поединка), стажёр Моа (зрители, гид) и три нераскрытых силуэта X1–X3 (зрители). Текст: CC BY-NC 4.0. Имена, описания и рисунки персонажей принадлежат правообладателю Ahn Sangsun; использование без разрешения запрещено.

---

<a id="vi"></a>

# Bộ ba chuỗi thời gian — ARIMA và LSTM

Lookback 14 ngày và window 14 ngày có phải là một? Bảng điều khiển giải thích của phòng thí nghiệm gồm 3 phần, 21 trang.

Hiện chỉ có **bản tiếng Hàn**. Ngày 2026-11-11 bộ bài đã được viết lại toàn bộ theo kỹ năng phòng thí nghiệm mới nhất; các bản dịch cũ đã được gỡ xuống và sẽ được làm lại sau khi bản tiếng Hàn được duyệt. Bắt đầu: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.html).

Nhân vật: Giáo sư, Trợ lý (Haru), Nhà nghiên cứu Ruồi giấm, AbaBot, thực tập sinh Sia (trọng tài cuộc đấu), thực tập sinh Moa (khán đài, hướng dẫn) và ba bóng đen chưa công bố X1–X3 (khán giả). Văn bản: CC BY-NC 4.0. Tên, thiết lập và hình vẽ các nhân vật thuộc quyền tác giả của Ahn Sangsun; không được sử dụng khi chưa được phép.

---

<a id="en"></a>

![Time Series Trilogy cover](assets/img/cover_index.webp)

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Time Series Trilogy — ARIMA and LSTM

Is lookback 14 days the same as window 14 days? On the same window, ARIMA finds a weighted average while the LSTM finds combinations. Starting from how many past days to look back, through hidden states and high dimensions, to the irony of the name "neural," this is a lab explainer dashboard that follows the 21 pages of Part 3.

- Site: https://adminmrobo.github.io/timeseries-trilogy/00_answers.en.html
- Index: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.en.html) · Quiz answer key: [00_answers.html](https://adminmrobo.github.io/timeseries-trilogy/00_answers.en.html)
- Article · Ahn Sangsun (CEO, M-Robo Inc.) · Drafted with AI assistance

## Language

Only the **Korean edition** exists for now. With the latest lab skill of 2026-11-11 the whole series was rewritten, and the earlier foreign-language editions (English, Chinese, Japanese, Uzbek, Russian, Vietnamese) were taken down. They will be rebuilt after the Korean edition is reviewed.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `00_index.html` | [Open](https://adminmrobo.github.io/timeseries-trilogy/00_index.html) |
<!-- /i18n:langtable -->

## What you will learn

| Part | Topic | Pages | Showdown result (validation MAE, 10,000 won) |
|---|---|---|---|
| Part 1 | How many past days to look back — lookback and window, splitting train/validation/test, AR(14) one step at a time, all at once vs rolling, three contenders 7·14·30, training sample count | 1-1 ~ 1-7 | AR(14) 3.16 vs AR(30) 2.74 → AbaBot wins |
| Part 2 | Same window, different thinking — calculator vs reader, LSTM gates, weighted sum vs nonlinear combination, flat vs curved surface, representation learning, feature engineering | 2-1 ~ 2-7 | AR 2.89 vs LSTM 0.82 → AbaBot wins |
| Part 3 | Hidden states, high dimensions, and the irony of "neural" — HMM and LSTM, the kernel trick, baseline first, expressiveness and search, overfitting and restraint, connectome | 3-1 ~ 3-7 | AR 3.08 vs LSTM 2.97 → tie (gap within 5%) |

At the end of Part 3 the sealed 50-day test is opened once (LSTM 2.06, AR(30) 2.37). The verdict is not changed from the pre-set rule (validation criterion).

## What the pages contain

- Each page: conversation notes that keep the original dialogue, calculations you run right on the page (AR fitting, rolling forecast, small LSTM and MLP), term callouts, check quizzes (178 questions in total)
- Each part ends with a showdown: Intern Sia holds the referee flag, Intern Moa and some people in the gallery watch
- Knowledge index: 799 concepts, 1,126 relations (21 pages total) · Ontology & bibliography package: JSON-LD, Turtle, CSV, CSL-JSON, BibTeX, RIS
- Python code for each part (numpy · statsmodels · PyTorch) — rebuilds the numbers on the pages as they are
- The sales-record data is a model made for explanation and is not real data.

## Characters

| Name | Role |
|---|---|
| Doctor | Explanation and verdicts. Verdicts follow the numbers |
| Assistant (Haru) | Runs the experiments and announces numbers. Does not judge |
| Fruit Fly Researcher | The skeptic. Looks at baselines and validation first |
| AbaBot | The confident one. Bets on high numbers |
| Intern Sia | Showdown referee. Gives the start signal and raises the verdict flag |
| Intern Moa | Gallery cheers and guidance. Offers tea when the showdown ends |
| Secret X1·X2·X3 | Someone in the gallery (silhouette). Appears after pressing the "View secret family" button on the index |

## File layout

| Files | Content |
|---|---|
| `index.html` | Front page (moves to the index) |
| `00_index.html` | Index, sales-record list, showdown rules, lecturer kit, characters |
| `00_answers.html` | Quiz answers with explanations for all 178 questions (for printing) |
| `1_1_…html` ~ `3_7_…html` | Main text, 21 pages (single file with all figures) |
| `cover_manifest.json` | Cover, ontology, translation status list (for the status board) |
| `docs/` | Per-page image specs, cover prompts (`COVER_PROMPTS_timeseries.md`), index head and thumbnail prompts (`THUMB_PROMPTS_timeseries.md`), knowledge-index entries |
| `assets/img/` | Four covers (index, Parts 1–3; 1600·960 WebP), index head background, 21 thumbnails, share preview, and the original PNGs in `src/` |

Images were made with Genspark (2026-11-11).

## References

1. Box & Jenkins (1970), Time Series Analysis: Forecasting and Control
2. Hyndman & Athanasopoulos (2021), Forecasting: Principles and Practice (3rd ed.)
3. Hochreiter & Schmidhuber (1997), Long Short-Term Memory, Neural Computation
4. Gers, Schmidhuber & Cummins (2000), Learning to Forget: Continual Prediction with LSTM, Neural Computation
5. Rabiner (1989), A Tutorial on Hidden Markov Models and Selected Applications in Speech Recognition, Proceedings of the IEEE
6. Cortes & Vapnik (1995), Support-Vector Networks, Machine Learning
7. Aizerman, Braverman & Rozonoer (1964), Theoretical Foundations of the Potential Function Method in Pattern Recognition Learning
8. Rumelhart, Hinton & Williams (1986), Learning Representations by Back-Propagating Errors, Nature
9. Makridakis, Spiliotis & Assimakopoulos (2018), The M4 Competition: Results, Findings, Conclusion and Way Forward, IJF
10. Makridakis, Spiliotis & Assimakopoulos (2020), The M4 Competition: 100,000 Time Series and 61 Forecasting Methods, IJF
11. Smyl et al. (2018), M4 Forecasting Competition: Introducing a New Hybrid ES-RNN Model, Uber Engineering Blog
12. Dorkenwald et al. (2024), Neuronal Wiring Diagram of an Adult Brain, Nature
13. Balasubramanian (2021), Brain Power, PNAS

## License

- Text: [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/deed.en)
- The names, settings, and artwork of the characters (Doctor · Assistant Haru · Fruit Fly Researcher · AbaBot · Intern Sia · Intern Moa · Secret X1–X3) belong to the author, Ahn Sangsun, and may not be used without permission.

## Tools used

- Explainer dashboard: [ahnboat_lab_explainer](https://github.com/adminmrobo/ahnboat_lab_explainer) (ai-lab-explainer, character pack 1.4)
- Character art: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (86d04ac)

---

<a id="en"></a>

# Time-Series Trilogy — ARIMA and LSTM

Is a 14-day lookback the same thing as a 14-day window? A lab explainer dashboard in 3 parts and 21 pages, from how many days to look back to hidden states, higher dimensions and the irony of the name "neural".

Only the **Korean edition** is available right now. The series was fully rewritten on 2026-11-11 with the latest lab skill; the earlier translated editions were taken down and will be rebuilt after the Korean edition is reviewed. Start here: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.en.html).

Characters: Professor, Assistant (Haru), Fruit Fly Researcher, AbaBot, intern Sia (duel referee), intern Moa (audience, guide) and three unrevealed silhouettes X1–X3 (audience). Text: CC BY-NC 4.0. Character names, settings and artwork © Ahn Sangsun; not to be used without permission.

---

<a id="zh"></a>

# 时间序列三部曲 — ARIMA 与 LSTM

回看 14 天的 lookback 和 14 天的 window 是一回事吗？这是一套分 3 部、共 21 页的研究室讲解仪表板。

目前只有**韩语版**。本系列已于 2026-11-11 用最新的研究室技能全面重写，原有外语版已下架，韩语版审阅完成后会重新制作。入口：[00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.en.html)。

登场人物：博士、助手（Haru）、果蝇研究员、算盘宝、实习生 西娅（对决裁判）、实习生 茉雅（观众席·引导），以及未公开的剪影 X1~X3（观众）。文字：CC BY-NC 4.0。角色名称、设定和图画的著作权属于 Ahn Sangsun，未经许可不得使用。

---

<a id="ja"></a>

# 時系列三部作 — ARIMA と LSTM

14日の lookback と 14日の window は同じものでしょうか。3部21ページでたどる研究室の解説ダッシュボードです。

現在は**韓国語版のみ**です。2026-11-11 に最新の研究室スキルで全面的に書き直し、以前の外国語版は取り下げました。韓国語版の確認が終わってから作り直します。入口：[00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.en.html)。

登場人物：博士、助手（Haru）、ショウジョウバエ研究員、アバボット、インターンのシア（対決の審判）、インターンのモア（観客席・案内）、未公開のシルエット X1〜X3（観客）。文章：CC BY-NC 4.0。キャラクターの名前・設定・絵の著作権は Ahn Sangsun にあり、許可なく使うことはできません。

---

<a id="uz"></a>

# Vaqt qatorlari trilogiyasi — ARIMA va LSTM

14 kunlik lookback bilan 14 kunlik window bir narsami? 3 qism, 21 sahifadan iborat laboratoriya tushuntirish paneli.

Hozircha faqat **koreyscha nusxa** mavjud. Seriya 2026-11-11 da eng yangi laboratoriya koʻnikmasi bilan toʻliq qayta yozildi; avvalgi tarjimalar olib tashlandi va koreyscha nusxa koʻrib chiqilgach qayta tayyorlanadi. Boshlash: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.en.html).

Qahramonlar: Professor, Yordamchi (Haru), Meva pashshasi tadqiqotchi, AbaBot, stajyor Sia (bellashuv hakami), stajyor Moa (tomoshabinlar, yoʻl koʻrsatuvchi) va oshkor qilinmagan uchta siluet X1–X3 (tomoshabinlar). Matn: CC BY-NC 4.0. Qahramonlar nomlari, tavsiflari va rasmlariga mualliflik huquqi Ahn Sangsunga tegishli; ruxsatsiz foydalanish mumkin emas.

---

<a id="ru"></a>

# Трилогия о временных рядах — ARIMA и LSTM

Ретроспектива (lookback) в 14 дней и окно (window) в 14 дней — это одно и то же? Учебная панель лаборатории из 3 частей и 21 страницы.

Сейчас доступна только **корейская версия**. 2026-11-11 серия полностью переписана по новейшему навыку лаборатории; прежние переводы сняты и будут сделаны заново после проверки корейской версии. Начать: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.en.html).

Персонажи: Профессор, Ассистент (Хару), Исследователь Дрозофила, АбаБот, стажёр Сия (судья поединка), стажёр Моа (зрители, гид) и три нераскрытых силуэта X1–X3 (зрители). Текст: CC BY-NC 4.0. Имена, описания и рисунки персонажей принадлежат правообладателю Ahn Sangsun; использование без разрешения запрещено.

---

<a id="vi"></a>

# Bộ ba chuỗi thời gian — ARIMA và LSTM

Lookback 14 ngày và window 14 ngày có phải là một? Bảng điều khiển giải thích của phòng thí nghiệm gồm 3 phần, 21 trang.

Hiện chỉ có **bản tiếng Hàn**. Ngày 2026-11-11 bộ bài đã được viết lại toàn bộ theo kỹ năng phòng thí nghiệm mới nhất; các bản dịch cũ đã được gỡ xuống và sẽ được làm lại sau khi bản tiếng Hàn được duyệt. Bắt đầu: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.en.html).

Nhân vật: Giáo sư, Trợ lý (Haru), Nhà nghiên cứu Ruồi giấm, AbaBot, thực tập sinh Sia (trọng tài cuộc đấu), thực tập sinh Moa (khán đài, hướng dẫn) và ba bóng đen chưa công bố X1–X3 (khán giả). Văn bản: CC BY-NC 4.0. Tên, thiết lập và hình vẽ các nhân vật thuộc quyền tác giả của Ahn Sangsun; không được sử dụng khi chưa được phép.

---

<a id="zh"></a>

![时间序列三部曲封面](assets/img/cover_index.webp)

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# 时间序列三部曲 —— ARIMA 与 LSTM

lookback 14 天和 window 14 天是同一回事吗？同一个窗口里，ARIMA 求加权平均，LSTM 寻找组合。从要回看多少天开始，一直讲到隐藏状态、高维，以及“神经”这个名字的讽刺，是一份 21 页第三部分的实验室解说仪表盘。

- 站点：https://adminmrobo.github.io/timeseries-trilogy/00_answers.zh.html
- 目录：[00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.zh.html) · 测验答案汇总：[00_answers.html](https://adminmrobo.github.io/timeseries-trilogy/00_answers.zh.html)
- 文 · 安尚善（M-Robo 公司 CEO）· AI 辅助制作

## 语言

目前**仅提供韩文版**。2026-11-11 用最新实验室技能全面重写，之前的外文版（英、中、日、乌兹别克、俄、越南）已下线，韩文版审阅完成后会重新制作。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `00_index.html` | [直接查看](https://adminmrobo.github.io/timeseries-trilogy/00_index.html) |
<!-- /i18n:langtable -->

## 将学到什么

| 部分 | 主题 | 页 | 对决结果（验证 MAE，万元） |
|---|---|---|---|
| 第 1 部分 | 要回看多少天 —— lookback·window、训练·验证·测试划分、AR(14) 逐步、一次性 vs 滚动、三位选手 7·14·30、训练样本数 | 1-1 ~ 1-7 | AR(14) 3.16 vs AR(30) 2.74 → 算盘宝胜 |
| 第 2 部分 | 同一个窗口，不同的想法 —— 计算器型 vs 阅读型、LSTM 门、加权和 vs 非线性组合、平坦的面 vs 弯曲的面、表示学习、特征工程 | 2-1 ~ 2-7 | AR 2.89 vs LSTM 0.82 → 算盘宝胜 |
| 第 3 部分 | 隐藏状态、高维，以及神经的讽刺 —— HMM 与 LSTM、核技巧、先设基线、表达力与探索、过拟合与节制、连接组 | 3-1 ~ 3-7 | AR 3.08 vs LSTM 2.97 → 平局（差距在 5% 以内） |

在第 3 部分结尾打开一次曾经封存的 50 天测试（LSTM 2.06，AR(30) 2.37）。判定不按结果改，仍遵循事先定好的规则（验证标准）。

## 页面包含的内容

- 每页：保留原始对话的对话笔记、页面内可直接运行的计算（AR 拟合、滚动预测、小型 LSTM·MLP）、术语气泡、确认测验（共 178 题）
- 每部分末页有对决：实习生西娅举着裁判旗，实习生茉雅和观众席上的人们观战
- 知识索引：概念799个，关系1,126条（21页合计） · 本体·文献包：JSON-LD, Turtle, CSV, CSL-JSON, BibTeX, RIS
- 每部分都有 Python 代码（numpy·statsmodels·PyTorch）——能原样重现页面上的数字
- 销售记录数据是为说明而制作的模拟数据，并非真实数据。

## 登场人物

| 名字 | 角色 |
|---|---|
| 博士 | 讲解与判定。判定以数字为准 |
| 助手（Haru） | 实验进行与公布数字。不做判定 |
| 果蝇研究员 | 持怀疑态度。先看基线和验证 |
| 算盘宝 | 充满自信。押注高分数 |
| 实习生西娅 | 对决裁判。发出开始信号与判定确认旗 |
| 实习生茉雅 | 观众席的应援与引导。对决结束后请大家喝茶 |
| 未公开 X1·X2·X3 | 观众席上的某人（剪影）。需点击目录中的“查看未公开家人”按钮才能看到 |

## 文件构成

| 文件 | 内容 |
|---|---|
| `index.html` | 首页（跳转到目录） |
| `00_index.html` | 目录、销售记录列表、对决规则、讲师套件、登场人物 |
| `00_answers.html` | 测验 178 题的答案与解析（打印版） |
| `1_1_…html` ~ `3_7_…html` | 正文 21 页（包含全部图片的单一文件） |
| `cover_manifest.json` | 封面·本体·翻译现状列表（用于现状看板） |
| `docs/` | 各页图片说明书、封面提示词（`COVER_PROMPTS_timeseries.md`）、目录头图与缩略图提示词（`THUMB_PROMPTS_timeseries.md`）、知识索引登记项 |
| `assets/img/` | 封面 4 张（目录·第 1~3 部分，1600·960 WebP）、目录头图背景、缩略图 21 张、分享预览图、`src/` 中保存的原始 PNG |

图片由 Genspark 生成（2026-11-11）。

## 参考文献

1. Box & Jenkins (1970), Time Series Analysis: Forecasting and Control
2. Hyndman & Athanasopoulos (2021), Forecasting: Principles and Practice (3rd ed.)
3. Hochreiter & Schmidhuber (1997), Long Short-Term Memory, Neural Computation
4. Gers, Schmidhuber & Cummins (2000), Learning to Forget: Continual Prediction with LSTM, Neural Computation
5. Rabiner (1989), A Tutorial on Hidden Markov Models and Selected Applications in Speech Recognition, Proceedings of the IEEE
6. Cortes & Vapnik (1995), Support-Vector Networks, Machine Learning
7. Aizerman, Braverman & Rozonoer (1964), Theoretical Foundations of the Potential Function Method in Pattern Recognition Learning
8. Rumelhart, Hinton & Williams (1986), Learning Representations by Back-Propagating Errors, Nature
9. Makridakis, Spiliotis & Assimakopoulos (2018), The M4 Competition: Results, Findings, Conclusion and Way Forward, IJF
10. Makridakis, Spiliotis & Assimakopoulos (2020), The M4 Competition: 100,000 Time Series and 61 Forecasting Methods, IJF
11. Smyl 等 (2018), M4 Forecasting Competition: Introducing a New Hybrid ES-RNN Model, Uber Engineering Blog
12. Dorkenwald 等 (2024), Neuronal Wiring Diagram of an Adult Brain, Nature
13. Balasubramanian (2021), Brain Power, PNAS

## 许可协议

- 文字：[CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/deed.zh-hans)
- 角色（博士 · 助手 Haru · 果蝇研究员 · 算盘宝 · 实习生西娅 · 实习生茉雅 · 未公开 X1~X3）的名字、设定与插图版权归作者安尚善所有，未经许可不得使用。

## 制作工具

- 解说仪表盘：[ahnboat_lab_explainer](https://github.com/adminmrobo/ahnboat_lab_explainer)（ai-lab-explainer，角色包 1.4）
- 角色插图：[fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)（86d04ac）

---

<a id="en"></a>

# Time-Series Trilogy — ARIMA and LSTM

Is a 14-day lookback the same thing as a 14-day window? A lab explainer dashboard in 3 parts and 21 pages, from how many days to look back to hidden states, higher dimensions and the irony of the name "neural".

Only the **Korean edition** is available right now. The series was fully rewritten on 2026-11-11 with the latest lab skill; the earlier translated editions were taken down and will be rebuilt after the Korean edition is reviewed. Start here: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.zh.html).

Characters: Professor, Assistant (Haru), Fruit Fly Researcher, AbaBot, intern Sia (duel referee), intern Moa (audience, guide) and three unrevealed silhouettes X1–X3 (audience). Text: CC BY-NC 4.0. Character names, settings and artwork © Ahn Sangsun; not to be used without permission.

---

<a id="zh"></a>

# 时间序列三部曲 — ARIMA 与 LSTM

回看 14 天的 lookback 和 14 天的 window 是一回事吗？这是一套分 3 部、共 21 页的研究室讲解仪表板。

目前只有**韩语版**。本系列已于 2026-11-11 用最新的研究室技能全面重写，原有外语版已下架，韩语版审阅完成后会重新制作。入口：[00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.zh.html)。

登场人物：博士、助手（Haru）、果蝇研究员、算盘宝、实习生 西娅（对决裁判）、实习生 茉雅（观众席·引导），以及未公开的剪影 X1~X3（观众）。文字：CC BY-NC 4.0。角色名称、设定和图画的著作权属于 Ahn Sangsun，未经许可不得使用。

---

<a id="ja"></a>

# 時系列三部作 — ARIMA と LSTM

14日の lookback と 14日の window は同じものでしょうか。3部21ページでたどる研究室の解説ダッシュボードです。

現在は**韓国語版のみ**です。2026-11-11 に最新の研究室スキルで全面的に書き直し、以前の外国語版は取り下げました。韓国語版の確認が終わってから作り直します。入口：[00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.zh.html)。

登場人物：博士、助手（Haru）、ショウジョウバエ研究員、アバボット、インターンのシア（対決の審判）、インターンのモア（観客席・案内）、未公開のシルエット X1〜X3（観客）。文章：CC BY-NC 4.0。キャラクターの名前・設定・絵の著作権は Ahn Sangsun にあり、許可なく使うことはできません。

---

<a id="uz"></a>

# Vaqt qatorlari trilogiyasi — ARIMA va LSTM

14 kunlik lookback bilan 14 kunlik window bir narsami? 3 qism, 21 sahifadan iborat laboratoriya tushuntirish paneli.

Hozircha faqat **koreyscha nusxa** mavjud. Seriya 2026-11-11 da eng yangi laboratoriya koʻnikmasi bilan toʻliq qayta yozildi; avvalgi tarjimalar olib tashlandi va koreyscha nusxa koʻrib chiqilgach qayta tayyorlanadi. Boshlash: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.zh.html).

Qahramonlar: Professor, Yordamchi (Haru), Meva pashshasi tadqiqotchi, AbaBot, stajyor Sia (bellashuv hakami), stajyor Moa (tomoshabinlar, yoʻl koʻrsatuvchi) va oshkor qilinmagan uchta siluet X1–X3 (tomoshabinlar). Matn: CC BY-NC 4.0. Qahramonlar nomlari, tavsiflari va rasmlariga mualliflik huquqi Ahn Sangsunga tegishli; ruxsatsiz foydalanish mumkin emas.

---

<a id="ru"></a>

# Трилогия о временных рядах — ARIMA и LSTM

Ретроспектива (lookback) в 14 дней и окно (window) в 14 дней — это одно и то же? Учебная панель лаборатории из 3 частей и 21 страницы.

Сейчас доступна только **корейская версия**. 2026-11-11 серия полностью переписана по новейшему навыку лаборатории; прежние переводы сняты и будут сделаны заново после проверки корейской версии. Начать: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.zh.html).

Персонажи: Профессор, Ассистент (Хару), Исследователь Дрозофила, АбаБот, стажёр Сия (судья поединка), стажёр Моа (зрители, гид) и три нераскрытых силуэта X1–X3 (зрители). Текст: CC BY-NC 4.0. Имена, описания и рисунки персонажей принадлежат правообладателю Ahn Sangsun; использование без разрешения запрещено.

---

<a id="vi"></a>

# Bộ ba chuỗi thời gian — ARIMA và LSTM

Lookback 14 ngày và window 14 ngày có phải là một? Bảng điều khiển giải thích của phòng thí nghiệm gồm 3 phần, 21 trang.

Hiện chỉ có **bản tiếng Hàn**. Ngày 2026-11-11 bộ bài đã được viết lại toàn bộ theo kỹ năng phòng thí nghiệm mới nhất; các bản dịch cũ đã được gỡ xuống và sẽ được làm lại sau khi bản tiếng Hàn được duyệt. Bắt đầu: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.zh.html).

Nhân vật: Giáo sư, Trợ lý (Haru), Nhà nghiên cứu Ruồi giấm, AbaBot, thực tập sinh Sia (trọng tài cuộc đấu), thực tập sinh Moa (khán đài, hướng dẫn) và ba bóng đen chưa công bố X1–X3 (khán giả). Văn bản: CC BY-NC 4.0. Tên, thiết lập và hình vẽ các nhân vật thuộc quyền tác giả của Ahn Sangsun; không được sử dụng khi chưa được phép.

---

<a id="ja"></a>

![Time Series Trilogy cover](assets/img/cover_index.webp)

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# 時系列3部作 — ARIMAとLSTM

Is the lookback of 14 days the same as the window of 14 days? Looking at the same window, ARIMA finds a weighted average while the LSTM finds a combination. Starting from how many days to look back, through hidden states and high dimensions to the irony of the name “neural,” this is a lab-explainer dashboard that follows the 21 pages of Part 3.

- Site: https://adminmrobo.github.io/timeseries-trilogy/00_answers.ja.html
- Index: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.ja.html) · Quiz answer collection: [00_answers.html](https://adminmrobo.github.io/timeseries-trilogy/00_answers.ja.html)
- Written by Ahn Sangsun (M-Robo Inc. CEO) · Made with AI assistance

## Languages

Right now there is **only the Korean edition**. With the full rewrite using the latest lab skill on 2026-11-11, the earlier foreign-language editions (English, Chinese, Japanese, Uzbek, Russian, Vietnamese) were taken down, and they will be rebuilt once the Korean edition review is done.

<!-- i18n:langtable -->
| Languages | File name | Open directly |
|---|---|---|
| 한국어 | `00_index.html` | [Open directly](https://adminmrobo.github.io/timeseries-trilogy/00_index.html) |
<!-- /i18n:langtable -->

## What you will learn

| 部 | Topic | ページ | 対決結果（検証MAE、万ウォン） |
|---|---|---|---|
| 第1部 | How many days to look back — lookback and window, splitting training/validation/test, AR(14) one step at a time, all-at-once vs rolling, three contenders 7·14·30, number of training samples | 1-1 ~ 1-7 | AR(14) 3.16 vs AR(30) 2.74 → Abacus-bot wins |
| 第2部 | Same window, different thinking — calculator-type vs reader-type, LSTM gates, weighted sum vs nonlinear combination, flat surface vs curved surface, representation learning, feature engineering | 2-1 ~ 2-7 | AR 2.89 vs LSTM 0.82 → Abacus-bot wins |
| 第3部 | Hidden states, high dimensions, and the irony of “neural” — HMM and LSTM, kernel trick, baseline first, expressiveness and search, overfitting and restraint, connectome | 3-1 ~ 3-7 | AR 3.08 vs LSTM 2.97 → draw (gap within 5%) |

At the end of Part 3, the sealed 50-day test is opened once (LSTM 2.06, AR(30) 2.37). The verdict is not changed from the pre-set rule (validation basis).

## What the pages contain

- Each page: conversation notes that keep the original dialogue, calculations you can run right on the page (AR fitting, rolling forecast, small LSTM and MLP), term speech bubbles, check quizzes (178 questions in total)
- Each part ends with a match: intern Sia raises the referee flag, while intern Moa and someone in the audience watch
- 知識索引：概念799件、関係1,126件（21ページ合計）· オントロジー・書誌パッケージ：JSON-LD、Turtle、CSV、CSL-JSON、BibTeX、RIS
- Python code for each part (numpy · statsmodels · PyTorch) — recreates the page's numbers as-is
- The sales record data is a model made for explanation and is not real data.

## 登場人物

| 名前 | Role |
|---|---|
| Doctor | Explanation and verdicts. Verdicts follow the numbers |
| Assistant (Haru) | Runs experiments and announces numbers. Does not give verdicts |
| Fruit fly researcher | The skeptic. Checks the baseline and validation first |
| Abacus-bot | The confident one. Bets on high numbers |
| Intern Sia | Match referee. Start signal and verdict-check flag |
| Intern Moa | Audience cheering and guidance. Offers tea when the match ends |
| Unreleased X1·X2·X3 | Someone in the audience (silhouette). Appears after pressing the "View unreleased family" button on the index |

## File layout

| ファイル | 内容 |
|---|---|
| `index.html` | Front page (moves to index) |
| `00_index.html` | Index, sales record list, match rules, instructor kit, characters |
| `00_answers.html` | Quiz 178 questions with answers and explanations (for printing) |
| `1_1_…html` ~ `3_7_…html` | Main text 21 pages (single file with all figures) |
| `cover_manifest.json` | Cover, ontology, translation status list (for the status board) |
| `docs/` | Per-page image specs, cover prompts (`COVER_PROMPTS_timeseries.md`), index head and thumbnail prompts (`THUMB_PROMPTS_timeseries.md`), knowledge index entries |
| `assets/img/` | 4 covers (index, Parts 1–3, 1600·960 WebP), index head background, 21 thumbnails, share preview, original PNGs received in `src/` |

Figures were made with Genspark (2026-11-11).

## References

1. Box & Jenkins (1970), Time Series Analysis: Forecasting and Control
2. Hyndman & Athanasopoulos (2021), Forecasting: Principles and Practice (3rd ed.)
3. Hochreiter & Schmidhuber (1997), Long Short-Term Memory, Neural Computation
4. Gers, Schmidhuber & Cummins (2000), Learning to Forget: Continual Prediction with LSTM, Neural Computation
5. Rabiner (1989), A Tutorial on Hidden Markov Models and Selected Applications in Speech Recognition, Proceedings of the IEEE
6. Cortes & Vapnik (1995), Support-Vector Networks, Machine Learning
7. Aizerman, Braverman & Rozonoer (1964), Theoretical Foundations of the Potential Function Method in Pattern Recognition Learning
8. Rumelhart, Hinton & Williams (1986), Learning Representations by Back-Propagating Errors, Nature
9. Makridakis, Spiliotis & Assimakopoulos (2018), The M4 Competition: Results, Findings, Conclusion and Way Forward, IJF
10. Makridakis, Spiliotis & Assimakopoulos (2020), The M4 Competition: 100,000 Time Series and 61 Forecasting Methods, IJF
11. Smyl et al. (2018), M4 Forecasting Competition: Introducing a New Hybrid ES-RNN Model, Uber Engineering Blog
12. Dorkenwald et al. (2024), Neuronal Wiring Diagram of an Adult Brain, Nature
13. Balasubramanian (2021), Brain Power, PNAS

## License

- Text: [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/deed.ja)
- The characters (Doctor · Assistant Haru · Fruit fly researcher · Abacus-bot · Intern Sia · Intern Moa · Unreleased X1–X3) — their names, settings, and art are owned by the rights holder Ahn Sangsun and may not be used without permission.

## Tools used

- Explainer dashboard: [ahnboat_lab_explainer](https://github.com/adminmrobo/ahnboat_lab_explainer) (ai-lab-explainer, character pack 1.4)
- Character art: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (86d04ac)

---

<a id="en"></a>

# Time-Series Trilogy — ARIMA and LSTM

Is a 14-day lookback the same thing as a 14-day window? A lab explainer dashboard in 3 parts and 21 pages, from how many days to look back to hidden states, higher dimensions and the irony of the name "neural".

Only the **Korean edition** is available right now. The series was fully rewritten on 2026-11-11 with the latest lab skill; the earlier translated editions were taken down and will be rebuilt after the Korean edition is reviewed. Start here: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.ja.html).

Characters: Professor, Assistant (Haru), Fruit Fly Researcher, AbaBot, intern Sia (duel referee), intern Moa (audience, guide) and three unrevealed silhouettes X1–X3 (audience). Text: CC BY-NC 4.0. Character names, settings and artwork © Ahn Sangsun; not to be used without permission.

---

<a id="zh"></a>

# 时间序列三部曲 — ARIMA 与 LSTM

回看 14 天的 lookback 和 14 天的 window 是一回事吗？这是一套分 3 部、共 21 页的研究室讲解仪表板。

目前只有**韩语版**。本系列已于 2026-11-11 用最新的研究室技能全面重写，原有外语版已下架，韩语版审阅完成后会重新制作。入口：[00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.ja.html)。

登场人物：博士、助手（Haru）、果蝇研究员、算盘宝、实习生 西娅（对决裁判）、实习生 茉雅（观众席·引导），以及未公开的剪影 X1~X3（观众）。文字：CC BY-NC 4.0。角色名称、设定和图画的著作权属于 Ahn Sangsun，未经许可不得使用。

---

<a id="ja"></a>

# 時系列三部作 — ARIMA と LSTM

14日の lookback と 14日の window は同じものでしょうか。3部21ページでたどる研究室の解説ダッシュボードです。

現在は**韓国語版のみ**です。2026-11-11 に最新の研究室スキルで全面的に書き直し、以前の外国語版は取り下げました。韓国語版の確認が終わってから作り直します。入口：[00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.ja.html)。

登場人物：博士、助手（Haru）、ショウジョウバエ研究員、アバボット、インターンのシア（対決の審判）、インターンのモア（観客席・案内）、未公開のシルエット X1〜X3（観客）。文章：CC BY-NC 4.0。キャラクターの名前・設定・絵の著作権は Ahn Sangsun にあり、許可なく使うことはできません。

---

<a id="uz"></a>

# Vaqt qatorlari trilogiyasi — ARIMA va LSTM

14 kunlik lookback bilan 14 kunlik window bir narsami? 3 qism, 21 sahifadan iborat laboratoriya tushuntirish paneli.

Hozircha faqat **koreyscha nusxa** mavjud. Seriya 2026-11-11 da eng yangi laboratoriya koʻnikmasi bilan toʻliq qayta yozildi; avvalgi tarjimalar olib tashlandi va koreyscha nusxa koʻrib chiqilgach qayta tayyorlanadi. Boshlash: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.ja.html).

Qahramonlar: Professor, Yordamchi (Haru), Meva pashshasi tadqiqotchi, AbaBot, stajyor Sia (bellashuv hakami), stajyor Moa (tomoshabinlar, yoʻl koʻrsatuvchi) va oshkor qilinmagan uchta siluet X1–X3 (tomoshabinlar). Matn: CC BY-NC 4.0. Qahramonlar nomlari, tavsiflari va rasmlariga mualliflik huquqi Ahn Sangsunga tegishli; ruxsatsiz foydalanish mumkin emas.

---

<a id="ru"></a>

# Трилогия о временных рядах — ARIMA и LSTM

Ретроспектива (lookback) в 14 дней и окно (window) в 14 дней — это одно и то же? Учебная панель лаборатории из 3 частей и 21 страницы.

Сейчас доступна только **корейская версия**. 2026-11-11 серия полностью переписана по новейшему навыку лаборатории; прежние переводы сняты и будут сделаны заново после проверки корейской версии. Начать: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.ja.html).

Персонажи: Профессор, Ассистент (Хару), Исследователь Дрозофила, АбаБот, стажёр Сия (судья поединка), стажёр Моа (зрители, гид) и три нераскрытых силуэта X1–X3 (зрители). Текст: CC BY-NC 4.0. Имена, описания и рисунки персонажей принадлежат правообладателю Ahn Sangsun; использование без разрешения запрещено.

---

<a id="vi"></a>

# Bộ ba chuỗi thời gian — ARIMA và LSTM

Lookback 14 ngày và window 14 ngày có phải là một? Bảng điều khiển giải thích của phòng thí nghiệm gồm 3 phần, 21 trang.

Hiện chỉ có **bản tiếng Hàn**. Ngày 2026-11-11 bộ bài đã được viết lại toàn bộ theo kỹ năng phòng thí nghiệm mới nhất; các bản dịch cũ đã được gỡ xuống và sẽ được làm lại sau khi bản tiếng Hàn được duyệt. Bắt đầu: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.ja.html).

Nhân vật: Giáo sư, Trợ lý (Haru), Nhà nghiên cứu Ruồi giấm, AbaBot, thực tập sinh Sia (trọng tài cuộc đấu), thực tập sinh Moa (khán đài, hướng dẫn) và ba bóng đen chưa công bố X1–X3 (khán giả). Văn bản: CC BY-NC 4.0. Tên, thiết lập và hình vẽ các nhân vật thuộc quyền tác giả của Ahn Sangsun; không được sử dụng khi chưa được phép.

---

<a id="uz"></a>

![Vaqt qatorlari trilogiyasi muqovasi](assets/img/cover_index.webp)

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Vaqt qatorlari uch qismlik seriyasi — ARIMA va LSTM

Lookback 14 kun va window 14 kun bir narsami? Bir xil derazaga qarab ham ARIMA vaznli o‘rtacha, LSTM esa birikmani qidiradi. Necha kunga qaralishidan boshlab yashirin holat, yuqori o‘lcham va “neyron” nomining kinoyasigacha 3-qismning 21 sahifasi bo‘ylab boradigan laboratoriya sharhi boshqaruv paneli.

- Sayt: https://adminmrobo.github.io/timeseries-trilogy/00_answers.uz.html
- Mundarija: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.uz.html) · Testlar javoblari to‘plami: [00_answers.html](https://adminmrobo.github.io/timeseries-trilogy/00_answers.uz.html)
- Muallif · Ahn Sangsun (M-Robo kompaniyasi rahbari) · AI yordamida tayyorlangan

## Tillar

Hozir faqat **koreyscha nashr** mavjud. 2026-11-11 dagi so‘nggi laboratoriya mahorati bo‘yicha to‘liq qayta yozilganda oldingi xorijiy nashrlar (ingliz, xitoy, yapon, oʻzbek, rus, vyetnam tillari) olib tashlandi, koreyscha nashr tekshiruvdan o‘tgach qayta tayyorlanadi.

<!-- i18n:langtable -->
| Tillar | Fayl nomi | Ochish |
|---|---|---|
| 한국어 | `00_index.html` | [Ochish](https://adminmrobo.github.io/timeseries-trilogy/00_index.html) |
<!-- /i18n:langtable -->

## Nimalarni o‘rganasiz

| qism | Mavzu | Sahifa | Bellashuv natijasi (tekshiruv MAE, ming so‘m) |
|---|---|---|---|
| 1-qism | Necha kunga qarash — lookback·window, o‘qitish·tekshiruv·test bo‘lish, AR(14) qadam-baqadam, bir zumda vs siljib, uchta nomzod 7·14·30, o‘qitish namunalari soni | 1-1 ~ 1-7 | AR(14) 3.16 vs AR(30) 2.74 → AbaBot gʻolib |
| 2-qism | Bir xil deraza, boshqa g‘oya — hisoblagich turi vs o‘qish turi, LSTM eshiklari, vaznli yig‘indi vs chiziqsiz birikma, tekis yuza vs egilgan yuza, ifodalovchi o‘rganish, xususiyat muhandisligi | 2-1 ~ 2-7 | AR 2.89 vs LSTM 0.82 → AbaBot gʻolib |
| 3-qism | Yashirin holat, yuqori o‘lcham va “neyron” nomining kinoyasi — HMM va LSTM, yadro hiylasi, avval asosiy chiziq, ifodalilik va qidiruv, haddan tashqari moslashish va cheklash, konnektom | 3-1 ~ 3-7 | AR 3.08 vs LSTM 2.97 → durang (farq 5% ichida) |

3-qism oxirida yashirgan 50 kunlik testni bir marta ochamiz (LSTM 2.06, AR(30) 2.37). Hukm oldindan belgilangan qoida (tekshiruv mezoni) bo‘yicha o‘zgartirilmaydi.

## Sahifada nimalar bor

- Har sahifada: asl suhbatni saqlagan suhbat daftari, sahifaning o‘zida ishga tushiriladigan hisoblar (AR moslash, siljuvchi bashorat, kichik LSTM va MLP), atamalar pufakchalari, tekshiruv testlari (jami 178 savol)
- Har qismning oxirgi sahifasida bellashuv: stajyor Sia hakam bayrog‘ini ko‘taradi, stajyor Moa va tomoshabinlardan ba’zilari kuzatadi
- Bilimlar indeksi: 799 ta tushuncha, 1,126 ta munosabat (21 sahifa jami) · Ontologiya va bibliografiya to‘plami: JSON-LD, Turtle, CSV, CSL-JSON, BibTeX, RIS
- Har qismda Python kodi (numpy·statsmodels·PyTorch) — sahifadagi raqamlarni aynan qayta hosil qiladi
- Savdo yozuvi maʼlumotlari tushuntirish uchun yaratilgan model bo‘lib, haqiqiy maʼlumot emas.

## Qahramonlar

| Nomi | Vazifasi |
|---|---|
| Doktor | Tushuntirish va hukm. Hukm raqamlar bo‘yicha chiqariladi |
| Yordamchi (Haru) | Tajriba jarayoni va raqamlarni e’lon qilish. Hukm chiqarmaydi |
| Meva pashshasi tadqiqotchisi | Shubhalanuvchi tomon. Avval asosiy chiziq va tekshiruvga qaraydi |
| AbaBot | Ishonuvchi tomon. Yuqori raqamga tikadi |
| Stajyor Sia | Bellashuv hakami. Start signali va hukm tasdiqlash bayrog‘i |
| Stajyor Moa | Tomoshabinlar uchun qo‘llab-quvvatlash va yo‘riqnoma. Bellashuv tugagach choy taklif qiladi |
| Sir X1·X2·X3 | Tomoshabinlardan kimdir (siluet). Mundarijadagi “Sir do‘stlarni ko‘rish” tugmasini bosganda ko‘rinadi |

## Fayllar tarkibi

| Fayllar | Mazmun |
|---|---|
| `index.html` | Bosh sahifa (mundarijaga o‘tadi) |
| `00_index.html` | Mundarija, savdo yozuvlari ro‘yxati, bellashuv qoidalari, ma’ruzachi to‘plami, qahramonlar |
| `00_answers.html` | 178 test savolining javoblari va izohlari (bosma uchun) |
| `1_1_…html` ~ `3_7_…html` | 21 sahifali asosiy matn (barcha rasmlar bitta faylda) |
| `cover_manifest.json` | Muqova, ontologiya va tarjima holati ro‘yxati (holat paneli uchun) |
| `docs/` | Sahifalar bo‘yicha tasvir spetsifikatsiyasi, muqova ko‘rsatmalari (`COVER_PROMPTS_timeseries.md`), mundarija sarlavhasi va miniatyura ko‘rsatmalari (`THUMB_PROMPTS_timeseries.md`), bilimlar indeksiga kiritilganlar |
| `assets/img/` | 4 ta muqova rasmi (mundarija, 1-3 qismlar, 1600·960 WebP), mundarija sarlavha foni, 21 ta miniatyura, ulashish oldindan ko‘rinishi, `src/` ichidagi asl PNG fayllar |

Rasmlar Genspark yordamida yaratilgan (2026-11-11).

## Adabiyotlar

1. Box & Jenkins (1970), Time Series Analysis: Forecasting and Control
2. Hyndman & Athanasopoulos (2021), Forecasting: Principles and Practice (3rd ed.)
3. Hochreiter & Schmidhuber (1997), Long Short-Term Memory, Neural Computation
4. Gers, Schmidhuber & Cummins (2000), Learning to Forget: Continual Prediction with LSTM, Neural Computation
5. Rabiner (1989), A Tutorial on Hidden Markov Models and Selected Applications in Speech Recognition, Proceedings of the IEEE
6. Cortes & Vapnik (1995), Support-Vector Networks, Machine Learning
7. Aizerman, Braverman & Rozonoer (1964), Theoretical Foundations of the Potential Function Method in Pattern Recognition Learning
8. Rumelhart, Hinton & Williams (1986), Learning Representations by Back-Propagating Errors, Nature
9. Makridakis, Spiliotis & Assimakopoulos (2018), The M4 Competition: Results, Findings, Conclusion and Way Forward, IJF
10. Makridakis, Spiliotis & Assimakopoulos (2020), The M4 Competition: 100,000 Time Series and 61 Forecasting Methods, IJF
11. Smyl va boshqalar (2018), M4 Forecasting Competition: Introducing a New Hybrid ES-RNN Model, Uber Engineering Blog
12. Dorkenwald va boshqalar (2024), Neuronal Wiring Diagram of an Adult Brain, Nature
13. Balasubramanian (2021), Brain Power, PNAS

## Litsenziya

- Matn: [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/deed.en)
- Qahramonlar (Doktor · yordamchi Haru · meva pashshasi tadqiqotchisi · AbaBot · stajyor Sia · stajyor Moa · sir X1~X3) nomi, tavsifi va rasmlari muallif Ahn Sangsunga tegishli va ruxsatsiz ishlatib bo‘lmaydi.

## Yaratish vositalari

- Tushuntirish boshqaruv paneli: [ahnboat_lab_explainer](https://github.com/adminmrobo/ahnboat_lab_explainer) (ai-lab-explainer, qahramon to‘plami 1.4)
- Qahramon rasmlari: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (86d04ac)

---

<a id="en"></a>

# Time-Series Trilogy — ARIMA and LSTM

Is a 14-day lookback the same thing as a 14-day window? A lab explainer dashboard in 3 parts and 21 pages, from how many days to look back to hidden states, higher dimensions and the irony of the name "neural".

Only the **Korean edition** is available right now. The series was fully rewritten on 2026-11-11 with the latest lab skill; the earlier translated editions were taken down and will be rebuilt after the Korean edition is reviewed. Start here: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.uz.html).

Characters: Professor, Assistant (Haru), Fruit Fly Researcher, AbaBot, intern Sia (duel referee), intern Moa (audience, guide) and three unrevealed silhouettes X1–X3 (audience). Text: CC BY-NC 4.0. Character names, settings and artwork © Ahn Sangsun; not to be used without permission.

---

<a id="zh"></a>

# 时间序列三部曲 — ARIMA 与 LSTM

回看 14 天的 lookback 和 14 天的 window 是一回事吗？这是一套分 3 部、共 21 页的研究室讲解仪表板。

目前只有**韩语版**。本系列已于 2026-11-11 用最新的研究室技能全面重写，原有外语版已下架，韩语版审阅完成后会重新制作。入口：[00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.uz.html)。

登场人物：博士、助手（Haru）、果蝇研究员、算盘宝、实习生 西娅（对决裁判）、实习生 茉雅（观众席·引导），以及未公开的剪影 X1~X3（观众）。文字：CC BY-NC 4.0。角色名称、设定和图画的著作权属于 Ahn Sangsun，未经许可不得使用。

---

<a id="ja"></a>

# 時系列三部作 — ARIMA と LSTM

14日の lookback と 14日の window は同じものでしょうか。3部21ページでたどる研究室の解説ダッシュボードです。

現在は**韓国語版のみ**です。2026-11-11 に最新の研究室スキルで全面的に書き直し、以前の外国語版は取り下げました。韓国語版の確認が終わってから作り直します。入口：[00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.uz.html)。

登場人物：博士、助手（Haru）、ショウジョウバエ研究員、アバボット、インターンのシア（対決の審判）、インターンのモア（観客席・案内）、未公開のシルエット X1〜X3（観客）。文章：CC BY-NC 4.0。キャラクターの名前・設定・絵の著作権は Ahn Sangsun にあり、許可なく使うことはできません。

---

<a id="uz"></a>

# Vaqt qatorlari trilogiyasi — ARIMA va LSTM

14 kunlik lookback bilan 14 kunlik window bir narsami? 3 qism, 21 sahifadan iborat laboratoriya tushuntirish paneli.

Hozircha faqat **koreyscha nusxa** mavjud. Seriya 2026-11-11 da eng yangi laboratoriya koʻnikmasi bilan toʻliq qayta yozildi; avvalgi tarjimalar olib tashlandi va koreyscha nusxa koʻrib chiqilgach qayta tayyorlanadi. Boshlash: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.uz.html).

Qahramonlar: Professor, Yordamchi (Haru), Meva pashshasi tadqiqotchi, AbaBot, stajyor Sia (bellashuv hakami), stajyor Moa (tomoshabinlar, yoʻl koʻrsatuvchi) va oshkor qilinmagan uchta siluet X1–X3 (tomoshabinlar). Matn: CC BY-NC 4.0. Qahramonlar nomlari, tavsiflari va rasmlariga mualliflik huquqi Ahn Sangsunga tegishli; ruxsatsiz foydalanish mumkin emas.

---

<a id="ru"></a>

# Трилогия о временных рядах — ARIMA и LSTM

Ретроспектива (lookback) в 14 дней и окно (window) в 14 дней — это одно и то же? Учебная панель лаборатории из 3 частей и 21 страницы.

Сейчас доступна только **корейская версия**. 2026-11-11 серия полностью переписана по новейшему навыку лаборатории; прежние переводы сняты и будут сделаны заново после проверки корейской версии. Начать: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.uz.html).

Персонажи: Профессор, Ассистент (Хару), Исследователь Дрозофила, АбаБот, стажёр Сия (судья поединка), стажёр Моа (зрители, гид) и три нераскрытых силуэта X1–X3 (зрители). Текст: CC BY-NC 4.0. Имена, описания и рисунки персонажей принадлежат правообладателю Ahn Sangsun; использование без разрешения запрещено.

---

<a id="vi"></a>

# Bộ ba chuỗi thời gian — ARIMA và LSTM

Lookback 14 ngày và window 14 ngày có phải là một? Bảng điều khiển giải thích của phòng thí nghiệm gồm 3 phần, 21 trang.

Hiện chỉ có **bản tiếng Hàn**. Ngày 2026-11-11 bộ bài đã được viết lại toàn bộ theo kỹ năng phòng thí nghiệm mới nhất; các bản dịch cũ đã được gỡ xuống và sẽ được làm lại sau khi bản tiếng Hàn được duyệt. Bắt đầu: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.uz.html).

Nhân vật: Giáo sư, Trợ lý (Haru), Nhà nghiên cứu Ruồi giấm, AbaBot, thực tập sinh Sia (trọng tài cuộc đấu), thực tập sinh Moa (khán đài, hướng dẫn) và ba bóng đen chưa công bố X1–X3 (khán giả). Văn bản: CC BY-NC 4.0. Tên, thiết lập và hình vẽ các nhân vật thuộc quyền tác giả của Ahn Sangsun; không được sử dụng khi chưa được phép.

---

<a id="ru"></a>

![Обложка трилогии о временных рядах](assets/img/cover_index.webp)

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Трилогия о временных рядах — ARIMA и LSTM

Lookback 14 дней и window 14 дней — одно и то же? На одном и том же окне ARIMA ищет взвешенное среднее, а LSTM — комбинацию. От вопроса «сколько дней назад оглянуться» до скрытых состояний, многомерности и иронии слова «нейронный» — панель исследовательской лаборатории на 21 странице в трёх частях.

- Сайт: https://adminmrobo.github.io/timeseries-trilogy/00_answers.ru.html
- Оглавление: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.ru.html) · Ответы на квизы: [00_answers.html](https://adminmrobo.github.io/timeseries-trilogy/00_answers.ru.html)
- Автор: Ahn Sangsun (генеральный директор M-Robo) · создано с помощью ИИ

## Языки

Сейчас доступна **только корейская версия**. С переработкой лабораторным навыком от 2026-11-11 прежние иноязычные версии (английская, китайская, японская, узбекская, русская, вьетнамская) сняты; будут созданы заново после проверки корейского текста.

<!-- i18n:langtable -->
| Языки | Имя файла | Открыть |
|---|---|---|
| 한국어 | `00_index.html` | [Открыть](https://adminmrobo.github.io/timeseries-trilogy/00_index.html) |
<!-- /i18n:langtable -->

## Чему учит

| Часть | Тема | стр. | Итоги поединков (MAE валидации, тыс. вон) |
|---|---|---|---|
| Часть 1 | Сколько дней оглянуться — lookback и window, разделение на обучение/валидацию/тест, AR(14) шаг за шагом, одним разом против скользящего, три игрока 7·14·30, число обучающих примеров | 1-1 ~ 1-7 | AR(14) 3.16 против AR(30) 2.74 → победа Бота |
| Часть 2 | Одно окно, разные идеи — счётный и читательский подход, ворота LSTM, взвешенная сумма против нелинейной комбинации, плоская и изогнутая поверхность, обучение представлений, инженерия признаков | 2-1 ~ 2-7 | AR 2.89 против LSTM 0.82 → победа Бота |
| Часть 3 | Скрытые состояния, многомерность и ирония слова «нейронный» — HMM и LSTM, трюк ядра, сначала базовая линия, выразительность и поиск, переобучение и сдержанность, коннектом | 3-1 ~ 3-7 | AR 3.08 против LSTM 2.97 → ничья (разрыв в пределах 5%) |

В конце части 3 запечатанный тест за 50 дней открывается один раз (LSTM 2.06, AR(30) 2.37). Вердикт по заранее установленному правилу (по валидации) не меняется.

## Что есть на страницах

- На каждой странице: заметки разговора с сохранением исходных реплик, расчёты, которые можно запустить прямо на странице (подгонка AR, скользящий прогноз, маленькие LSTM и MLP), всплывающие подсказки терминов, квизы для проверки (всего 178 вопросов)
- В конце каждой части — поединок: ассистентка-стажёрка Сия держит флажок судьи, а стажёрка Моа и кто-то из зрителей наблюдают
- Указатель знаний: 799 понятий, 1 126 связей (всего по 21 странице) · Пакет онтологии и библиографии: JSON-LD, Turtle, CSV, CSL-JSON, BibTeX, RIS
- В каждой части — код на Python (numpy, statsmodels, PyTorch), который повторяет числа со страницы
- Данные ряда продаж — учебная модель, а не реальные данные.

## Персонажи

| Название | Роль |
|---|---|
| Доктор | Объяснения и вердикты. Вердикт выносится по цифрам |
| Ассистент (Хару) | Ведёт опыты и объявляет цифры. Вердикты не выносит |
| Исследователь-дрозофила | Тот, кто сомневается. Смотрит сначала на базовую линию и валидацию |
| АбаБот | Тот, кто уверен. Ставит на высокую цифру |
| Стажёрка Сия | Судья поединка. Даёт старт и поднимает флажок с вердиктом |
| Стажёрка Моа | Поддерживает зрителей и ведёт их. По окончании поединка предлагает чай |
| Секрет X1·X2·X3 | Кто-то из зрителей (силуэт). Появляется по кнопке «Посмотреть секретных гостей» в оглавлении |

## Состав файлов

| Файлы | Содержание |
|---|---|
| `index.html` | Первый экран (переход к оглавлению) |
| `00_index.html` | Оглавление, список рядов продаж, правила поединка, набор для ведущего, персонажи |
| `00_answers.html` | Квизы: 178 вопросов с ответами и разбором (для печати) |
| `1_1_…html` ~ `3_7_…html` | Текст на 21 странице (один файл со всеми картинками) |
| `cover_manifest.json` | Обложки, онтология и статус переводов (для панели статуса) |
| `docs/` | Спецификация изображений по страницам, указания по обложке (`COVER_PROMPTS_timeseries.md`), указания по заголовку оглавления и миниатюрам (`THUMB_PROMPTS_timeseries.md`), записи индекса знаний |
| `assets/img/` | 4 обложки (оглавление и части 1–3, WebP 1600·960), фон заголовка оглавления, 21 миниатюра, превью для соцсетей, исходные PNG в `src/` |

Картинки созданы в Genspark (2026-11-11).

## Литература

1. Box & Jenkins (1970), Time Series Analysis: Forecasting and Control
2. Hyndman & Athanasopoulos (2021), Forecasting: Principles and Practice (3rd ed.)
3. Hochreiter & Schmidhuber (1997), Long Short-Term Memory, Neural Computation
4. Gers, Schmidhuber & Cummins (2000), Learning to Forget: Continual Prediction with LSTM, Neural Computation
5. Rabiner (1989), A Tutorial on Hidden Markov Models and Selected Applications in Speech Recognition, Proceedings of the IEEE
6. Cortes & Vapnik (1995), Support-Vector Networks, Machine Learning
7. Aizerman, Braverman & Rozonoer (1964), Theoretical Foundations of the Potential Function Method in Pattern Recognition Learning
8. Rumelhart, Hinton & Williams (1986), Learning Representations by Back-Propagating Errors, Nature
9. Makridakis, Spiliotis & Assimakopoulos (2018), The M4 Competition: Results, Findings, Conclusion and Way Forward, IJF
10. Makridakis, Spiliotis & Assimakopoulos (2020), The M4 Competition: 100,000 Time Series and 61 Forecasting Methods, IJF
11. Smyl et al. (2018), M4 Forecasting Competition: Introducing a New Hybrid ES-RNN Model, Uber Engineering Blog
12. Dorkenwald et al. (2024), Neuronal Wiring Diagram of an Adult Brain, Nature
13. Balasubramanian (2021), Brain Power, PNAS

## Лицензия

- Текст: [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/deed.ru)
- Персонажи (Доктор · ассистент Хару · Исследователь-дрозофила · АбаБот · стажёрка Сия · стажёрка Моа · секретные X1–X3): имена, описания и изображения принадлежат автору Ahn Sangsun и не могут использоваться без разрешения.

## Инструменты

- Панель объяснений: [ahnboat_lab_explainer](https://github.com/adminmrobo/ahnboat_lab_explainer) (ai-lab-explainer, пакет персонажей 1.4)
- Изображения персонажей: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (86d04ac)

---

<a id="en"></a>

# Time-Series Trilogy — ARIMA and LSTM

Is a 14-day lookback the same thing as a 14-day window? A lab explainer dashboard in 3 parts and 21 pages, from how many days to look back to hidden states, higher dimensions and the irony of the name "neural".

Only the **Korean edition** is available right now. The series was fully rewritten on 2026-11-11 with the latest lab skill; the earlier translated editions were taken down and will be rebuilt after the Korean edition is reviewed. Start here: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.ru.html).

Characters: Professor, Assistant (Haru), Fruit Fly Researcher, AbaBot, intern Sia (duel referee), intern Moa (audience, guide) and three unrevealed silhouettes X1–X3 (audience). Text: CC BY-NC 4.0. Character names, settings and artwork © Ahn Sangsun; not to be used without permission.

---

<a id="zh"></a>

# 时间序列三部曲 — ARIMA 与 LSTM

回看 14 天的 lookback 和 14 天的 window 是一回事吗？这是一套分 3 部、共 21 页的研究室讲解仪表板。

目前只有**韩语版**。本系列已于 2026-11-11 用最新的研究室技能全面重写，原有外语版已下架，韩语版审阅完成后会重新制作。入口：[00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.ru.html)。

登场人物：博士、助手（Haru）、果蝇研究员、算盘宝、实习生 西娅（对决裁判）、实习生 茉雅（观众席·引导），以及未公开的剪影 X1~X3（观众）。文字：CC BY-NC 4.0。角色名称、设定和图画的著作权属于 Ahn Sangsun，未经许可不得使用。

---

<a id="ja"></a>

# 時系列三部作 — ARIMA と LSTM

14日の lookback と 14日の window は同じものでしょうか。3部21ページでたどる研究室の解説ダッシュボードです。

現在は**韓国語版のみ**です。2026-11-11 に最新の研究室スキルで全面的に書き直し、以前の外国語版は取り下げました。韓国語版の確認が終わってから作り直します。入口：[00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.ru.html)。

登場人物：博士、助手（Haru）、ショウジョウバエ研究員、アバボット、インターンのシア（対決の審判）、インターンのモア（観客席・案内）、未公開のシルエット X1〜X3（観客）。文章：CC BY-NC 4.0。キャラクターの名前・設定・絵の著作権は Ahn Sangsun にあり、許可なく使うことはできません。

---

<a id="uz"></a>

# Vaqt qatorlari trilogiyasi — ARIMA va LSTM

14 kunlik lookback bilan 14 kunlik window bir narsami? 3 qism, 21 sahifadan iborat laboratoriya tushuntirish paneli.

Hozircha faqat **koreyscha nusxa** mavjud. Seriya 2026-11-11 da eng yangi laboratoriya koʻnikmasi bilan toʻliq qayta yozildi; avvalgi tarjimalar olib tashlandi va koreyscha nusxa koʻrib chiqilgach qayta tayyorlanadi. Boshlash: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.ru.html).

Qahramonlar: Professor, Yordamchi (Haru), Meva pashshasi tadqiqotchi, AbaBot, stajyor Sia (bellashuv hakami), stajyor Moa (tomoshabinlar, yoʻl koʻrsatuvchi) va oshkor qilinmagan uchta siluet X1–X3 (tomoshabinlar). Matn: CC BY-NC 4.0. Qahramonlar nomlari, tavsiflari va rasmlariga mualliflik huquqi Ahn Sangsunga tegishli; ruxsatsiz foydalanish mumkin emas.

---

<a id="ru"></a>

# Трилогия о временных рядах — ARIMA и LSTM

Ретроспектива (lookback) в 14 дней и окно (window) в 14 дней — это одно и то же? Учебная панель лаборатории из 3 частей и 21 страницы.

Сейчас доступна только **корейская версия**. 2026-11-11 серия полностью переписана по новейшему навыку лаборатории; прежние переводы сняты и будут сделаны заново после проверки корейской версии. Начать: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.ru.html).

Персонажи: Профессор, Ассистент (Хару), Исследователь Дрозофила, АбаБот, стажёр Сия (судья поединка), стажёр Моа (зрители, гид) и три нераскрытых силуэта X1–X3 (зрители). Текст: CC BY-NC 4.0. Имена, описания и рисунки персонажей принадлежат правообладателю Ahn Sangsun; использование без разрешения запрещено.

---

<a id="vi"></a>

# Bộ ba chuỗi thời gian — ARIMA và LSTM

Lookback 14 ngày và window 14 ngày có phải là một? Bảng điều khiển giải thích của phòng thí nghiệm gồm 3 phần, 21 trang.

Hiện chỉ có **bản tiếng Hàn**. Ngày 2026-11-11 bộ bài đã được viết lại toàn bộ theo kỹ năng phòng thí nghiệm mới nhất; các bản dịch cũ đã được gỡ xuống và sẽ được làm lại sau khi bản tiếng Hàn được duyệt. Bắt đầu: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.ru.html).

Nhân vật: Giáo sư, Trợ lý (Haru), Nhà nghiên cứu Ruồi giấm, AbaBot, thực tập sinh Sia (trọng tài cuộc đấu), thực tập sinh Moa (khán đài, hướng dẫn) và ba bóng đen chưa công bố X1–X3 (khán giả). Văn bản: CC BY-NC 4.0. Tên, thiết lập và hình vẽ các nhân vật thuộc quyền tác giả của Ahn Sangsun; không được sử dụng khi chưa được phép.

---

<a id="vi"></a>

![Bìa bộ ba chuỗi thời gian](assets/img/cover_index.webp)

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Bộ ba chuỗi thời gian — ARIMA và LSTM

Lookback 14 ngày và cửa sổ 14 ngày có phải là một? Trên cùng một cửa sổ, ARIMA tìm trung bình có trọng số còn LSTM tìm cách kết hợp. Từ việc chọn xem bao nhiêu ngày quay lại, qua trạng thái ẩn, không gian chiều cao, cho đến cái nghịch lý của cái tên "thần kinh", đây là bảng điều khiển giải thích của phòng nghiên cứu theo 21 trang Phần 3.

- Trang web: https://adminmrobo.github.io/timeseries-trilogy/00_answers.vi.html
- Mục lục: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.vi.html) · Đáp án quiz: [00_answers.html](https://adminmrobo.github.io/timeseries-trilogy/00_answers.vi.html)
- Bài viết · Ahn Sangsun (Giám đốc điều hành M-Robo) · Có sự hỗ trợ của AI

## Ngôn ngữ

Hiện chỉ có **bản tiếng Hàn**. Ngày 2026-11-11, khi viết lại toàn bộ theo kỹ năng mới nhất của phòng nghiên cứu, các bản ngoại ngữ cũ (tiếng Anh, Trung, Nhật, Uzbek, Nga, Việt) đã được gỡ xuống; sẽ làm lại khi bản tiếng Hàn được duyệt xong.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `00_index.html` | [Xem ngay](https://adminmrobo.github.io/timeseries-trilogy/00_index.html) |
<!-- /i18n:langtable -->

## Sẽ học được gì

| Phần | Chủ đề | Trang | Kết quả trận đấu (MAE kiểm định, vạn won) |
|---|---|---|---|
| Phần 1 | Cần quay lại bao nhiêu ngày — lookback·cửa sổ, chia huấn luyện·kiểm định·kiểm tra, AR(14) từng bước, một lần vs trượt dần, ba tuyển thủ 7·14·30, số mẫu huấn luyện | 1-1 ~ 1-7 | AR(14) 3,16 vs AR(30) 2,74 → AbaBot thắng |
| Phần 2 | Cùng một cửa sổ, khác cách nghĩ — kiểu máy tính vs kiểu đọc hiểu, cổng LSTM, kết hợp có trọng số vs phi tuyến, mặt phẳng vs mặt cong, học biểu diễn, kỹ thuật đặc trưng | 2-1 ~ 2-7 | AR 2,89 vs LSTM 0,82 → AbaBot thắng |
| Phần 3 | Trạng thái ẩn, không gian cao chiều, và nghịch lý của cái tên "thần kinh" — HMM và LSTM, thủ thuật nhân, đường cơ sở trước, biểu đạt và thăm dò, quá khớp và tiết chế, connectome | 3-1 ~ 3-7 | AR 3,08 vs LSTM 2,97 → hòa (chênh lệch trong 5%) |

Ở cuối Phần 3, bài kiểm tra 50 ngày đã niêm phong sẽ được mở đúng một lần (LSTM 2,06, AR(30) 2,37). Phán quyết không thay đổi theo quy tắc đặt trước (tiêu chí kiểm định).

## Những gì có trong trang

- Mỗi trang: ghi chú hội thoại giữ lại lời thoại gốc, phép tính chạy trực tiếp trong trang (khớp AR, dự đoán trượt, LSTM·MLP nhỏ), bong bóng giải thích thuật ngữ, quiz kiểm tra (tổng 178 câu)
- Mỗi phần kết thúc bằng một trận đấu: thực tập sinh Sia cầm cờ trọng tài, thực tập sinh Moa và những người trên khán đài theo dõi
- Chỉ mục tri thức: 799 khái niệm, 1.126 quan hệ (tổng 21 trang) · Gói bản thể học·thư mục: JSON-LD, Turtle, CSV, CSL-JSON, BibTeX, RIS
- Mỗi phần có mã Python (numpy·statsmodels·PyTorch) — tái tạo đúng các con số trên trang
- Dữ liệu chuỗi doanh thu là mô hình minh họa, không phải dữ liệu thực.

## Nhân vật

| Tên | Vai trò |
|---|---|
| Tiến sĩ | Giải thích và phán quyết. Phán quyết theo con số |
| Trợ lý (Haru) | Tiến hành thí nghiệm và công bố số liệu. Không phán quyết |
| Nhà nghiên cứu Ruồi giấm | Bên hoài nghi. Luôn xem đường cơ sở và kiểm định trước |
| AbaBot | Bên tự tin. Đặt cược vào con số cao |
| Thực tập sinh Sia | Trọng tài trận đấu. Cầm cờ ra hiệu bắt đầu và xác nhận phán quyết |
| Thực tập sinh Moa | Cổ vũ và hướng dẫn trên khán đài. Sau trận mời trà |
| Bí mật X1·X2·X3 | Ai đó trên khán đài (bóng đen). Phải bấm nút "Xem thành viên bí mật" ở mục lục mới thấy |

## Cấu trúc tệp

| Tệp | Nội dung |
|---|---|
| `index.html` | Trang đầu (chuyển sang mục lục) |
| `00_index.html` | Mục lục, danh sách chuỗi doanh thu, quy tắc trận đấu, bộ công cụ giảng viên, nhân vật |
| `00_answers.html` | Đáp án quiz 178 câu (bản in) |
| `1_1_…html` ~ `3_7_…html` | Nội dung chính 21 trang (tệp đơn chứa toàn bộ hình ảnh) |
| `cover_manifest.json` | Bìa·gói ontology·danh sách trạng thái dịch (cho bảng trạng thái) |
| `docs/` | Đặc tả hình ảnh từng trang, chỉ dẫn bìa (`COVER_PROMPTS_timeseries.md`), chỉ dẫn đầu mục lục và ảnh thu nhỏ (`THUMB_PROMPTS_timeseries.md`), mục đăng ký chỉ mục tri thức |
| `assets/img/` | 4 ảnh bìa (mục lục, Phần 1~3, WebP 1600·960), nền đầu mục lục, 21 ảnh thu nhỏ, ảnh xem trước chia sẻ, bản PNG gốc trong `src/` |

Hình ảnh được tạo bằng Genspark (2026-11-11).

## Tài liệu tham khảo

1. Box & Jenkins (1970), Time Series Analysis: Forecasting and Control
2. Hyndman & Athanasopoulos (2021), Forecasting: Principles and Practice (3rd ed.)
3. Hochreiter & Schmidhuber (1997), Long Short-Term Memory, Neural Computation
4. Gers, Schmidhuber & Cummins (2000), Learning to Forget: Continual Prediction with LSTM, Neural Computation
5. Rabiner (1989), A Tutorial on Hidden Markov Models and Selected Applications in Speech Recognition, Proceedings of the IEEE
6. Cortes & Vapnik (1995), Support-Vector Networks, Machine Learning
7. Aizerman, Braverman & Rozonoer (1964), Theoretical Foundations of the Potential Function Method in Pattern Recognition Learning
8. Rumelhart, Hinton & Williams (1986), Learning Representations by Back-Propagating Errors, Nature
9. Makridakis, Spiliotis & Assimakopoulos (2018), The M4 Competition: Results, Findings, Conclusion and Way Forward, IJF
10. Makridakis, Spiliotis & Assimakopoulos (2020), The M4 Competition: 100,000 Time Series and 61 Forecasting Methods, IJF
11. Smyl et al. (2018), M4 Forecasting Competition: Introducing a New Hybrid ES-RNN Model, Uber Engineering Blog
12. Dorkenwald et al. (2024), Neuronal Wiring Diagram of an Adult Brain, Nature
13. Balasubramanian (2021), Brain Power, PNAS

## Giấy phép

- Bài viết: [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/deed.vi)
- Nhân vật (Tiến sĩ · Trợ lý Haru · Nhà nghiên cứu Ruồi giấm · AbaBot · Thực tập sinh Sia · Thực tập sinh Moa · Bí mật X1~X3) thuộc quyền của tác giả Ahn Sangsun về tên gọi, thiết lập và hình vẽ; không được sử dụng khi chưa có sự cho phép.

## Công cụ đã dùng

- Bảng điều khiển giải thích: [ahnboat_lab_explainer](https://github.com/adminmrobo/ahnboat_lab_explainer) (ai-lab-explainer, bộ nhân vật 1.4)
- Hình nhân vật: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (86d04ac)

---

<a id="en"></a>

# Time-Series Trilogy — ARIMA and LSTM

Is a 14-day lookback the same thing as a 14-day window? A lab explainer dashboard in 3 parts and 21 pages, from how many days to look back to hidden states, higher dimensions and the irony of the name "neural".

Only the **Korean edition** is available right now. The series was fully rewritten on 2026-11-11 with the latest lab skill; the earlier translated editions were taken down and will be rebuilt after the Korean edition is reviewed. Start here: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.vi.html).

Characters: Professor, Assistant (Haru), Fruit Fly Researcher, AbaBot, intern Sia (duel referee), intern Moa (audience, guide) and three unrevealed silhouettes X1–X3 (audience). Text: CC BY-NC 4.0. Character names, settings and artwork © Ahn Sangsun; not to be used without permission.

---

<a id="zh"></a>

# 时间序列三部曲 — ARIMA 与 LSTM

回看 14 天的 lookback 和 14 天的 window 是一回事吗？这是一套分 3 部、共 21 页的研究室讲解仪表板。

目前只有**韩语版**。本系列已于 2026-11-11 用最新的研究室技能全面重写，原有外语版已下架，韩语版审阅完成后会重新制作。入口：[00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.vi.html)。

登场人物：博士、助手（Haru）、果蝇研究员、算盘宝、实习生 西娅（对决裁判）、实习生 茉雅（观众席·引导），以及未公开的剪影 X1~X3（观众）。文字：CC BY-NC 4.0。角色名称、设定和图画的著作权属于 Ahn Sangsun，未经许可不得使用。

---

<a id="ja"></a>

# 時系列三部作 — ARIMA と LSTM

14日の lookback と 14日の window は同じものでしょうか。3部21ページでたどる研究室の解説ダッシュボードです。

現在は**韓国語版のみ**です。2026-11-11 に最新の研究室スキルで全面的に書き直し、以前の外国語版は取り下げました。韓国語版の確認が終わってから作り直します。入口：[00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.vi.html)。

登場人物：博士、助手（Haru）、ショウジョウバエ研究員、アバボット、インターンのシア（対決の審判）、インターンのモア（観客席・案内）、未公開のシルエット X1〜X3（観客）。文章：CC BY-NC 4.0。キャラクターの名前・設定・絵の著作権は Ahn Sangsun にあり、許可なく使うことはできません。

---

<a id="uz"></a>

# Vaqt qatorlari trilogiyasi — ARIMA va LSTM

14 kunlik lookback bilan 14 kunlik window bir narsami? 3 qism, 21 sahifadan iborat laboratoriya tushuntirish paneli.

Hozircha faqat **koreyscha nusxa** mavjud. Seriya 2026-11-11 da eng yangi laboratoriya koʻnikmasi bilan toʻliq qayta yozildi; avvalgi tarjimalar olib tashlandi va koreyscha nusxa koʻrib chiqilgach qayta tayyorlanadi. Boshlash: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.vi.html).

Qahramonlar: Professor, Yordamchi (Haru), Meva pashshasi tadqiqotchi, AbaBot, stajyor Sia (bellashuv hakami), stajyor Moa (tomoshabinlar, yoʻl koʻrsatuvchi) va oshkor qilinmagan uchta siluet X1–X3 (tomoshabinlar). Matn: CC BY-NC 4.0. Qahramonlar nomlari, tavsiflari va rasmlariga mualliflik huquqi Ahn Sangsunga tegishli; ruxsatsiz foydalanish mumkin emas.

---

<a id="ru"></a>

# Трилогия о временных рядах — ARIMA и LSTM

Ретроспектива (lookback) в 14 дней и окно (window) в 14 дней — это одно и то же? Учебная панель лаборатории из 3 частей и 21 страницы.

Сейчас доступна только **корейская версия**. 2026-11-11 серия полностью переписана по новейшему навыку лаборатории; прежние переводы сняты и будут сделаны заново после проверки корейской версии. Начать: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.vi.html).

Персонажи: Профессор, Ассистент (Хару), Исследователь Дрозофила, АбаБот, стажёр Сия (судья поединка), стажёр Моа (зрители, гид) и три нераскрытых силуэта X1–X3 (зрители). Текст: CC BY-NC 4.0. Имена, описания и рисунки персонажей принадлежат правообладателю Ahn Sangsun; использование без разрешения запрещено.

---

<a id="vi"></a>

# Bộ ba chuỗi thời gian — ARIMA và LSTM

Lookback 14 ngày và window 14 ngày có phải là một? Bảng điều khiển giải thích của phòng thí nghiệm gồm 3 phần, 21 trang.

Hiện chỉ có **bản tiếng Hàn**. Ngày 2026-11-11 bộ bài đã được viết lại toàn bộ theo kỹ năng phòng thí nghiệm mới nhất; các bản dịch cũ đã được gỡ xuống và sẽ được làm lại sau khi bản tiếng Hàn được duyệt. Bắt đầu: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.vi.html).

Nhân vật: Giáo sư, Trợ lý (Haru), Nhà nghiên cứu Ruồi giấm, AbaBot, thực tập sinh Sia (trọng tài cuộc đấu), thực tập sinh Moa (khán đài, hướng dẫn) và ba bóng đen chưa công bố X1–X3 (khán giả). Văn bản: CC BY-NC 4.0. Tên, thiết lập và hình vẽ các nhân vật thuộc quyền tác giả của Ahn Sangsun; không được sử dụng khi chưa được phép.

---

<a id="en"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

![Time Series Trilogy cover](assets/img/cover_index.webp)

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Time Series Trilogy — ARIMA and LSTM

Is lookback 14 days the same as window 14 days? On the same window, ARIMA finds a weighted average while the LSTM finds combinations. Starting from how many past days to look back, through hidden states and high dimensions, to the irony of the name "neural," this is a lab explainer dashboard that follows the 21 pages of Part 3.

- Site: https://adminmrobo.github.io/timeseries-trilogy/00_answers.en.html
- Index: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.en.html) · Quiz answer key: [00_answers.html](https://adminmrobo.github.io/timeseries-trilogy/00_answers.en.html)
- Article · Ahn Sangsun (CEO, M-Robo Inc.) · Drafted with AI assistance

## Language

Only the **Korean edition** exists for now. With the latest lab skill of 2026-11-11 the whole series was rewritten, and the earlier foreign-language editions (English, Chinese, Japanese, Uzbek, Russian, Vietnamese) were taken down. They will be rebuilt after the Korean edition is reviewed.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `00_index.html` | [Open](https://adminmrobo.github.io/timeseries-trilogy/00_index.html) |
<!-- /i18n:langtable -->

## What you will learn

| Part | Topic | Pages | Showdown result (validation MAE, 10,000 won) |
|---|---|---|---|
| Part 1 | How many past days to look back — lookback and window, splitting train/validation/test, AR(14) one step at a time, all at once vs rolling, three contenders 7·14·30, training sample count | 1-1 ~ 1-7 | AR(14) 3.16 vs AR(30) 2.74 → AbaBot wins |
| Part 2 | Same window, different thinking — calculator vs reader, LSTM gates, weighted sum vs nonlinear combination, flat vs curved surface, representation learning, feature engineering | 2-1 ~ 2-7 | AR 2.89 vs LSTM 0.82 → AbaBot wins |
| Part 3 | Hidden states, high dimensions, and the irony of "neural" — HMM and LSTM, the kernel trick, baseline first, expressiveness and search, overfitting and restraint, connectome | 3-1 ~ 3-7 | AR 3.08 vs LSTM 2.97 → tie (gap within 5%) |

At the end of Part 3 the sealed 50-day test is opened once (LSTM 2.06, AR(30) 2.37). The verdict is not changed from the pre-set rule (validation criterion).

## What the pages contain

- Each page: conversation notes that keep the original dialogue, calculations you run right on the page (AR fitting, rolling forecast, small LSTM and MLP), term callouts, check quizzes (178 questions in total)
- Each part ends with a showdown: Intern Sia holds the referee flag, Intern Moa and some people in the gallery watch
- Knowledge index: 799 concepts, 1,126 relations (21 pages total) · Ontology & bibliography package: JSON-LD, Turtle, CSV, CSL-JSON, BibTeX, RIS
- Python code for each part (numpy · statsmodels · PyTorch) — rebuilds the numbers on the pages as they are
- The sales-record data is a model made for explanation and is not real data.

## Characters

| Name | Role |
|---|---|
| Doctor | Explanation and verdicts. Verdicts follow the numbers |
| Assistant (Haru) | Runs the experiments and announces numbers. Does not judge |
| Fruit Fly Researcher | The skeptic. Looks at baselines and validation first |
| AbaBot | The confident one. Bets on high numbers |
| Intern Sia | Showdown referee. Gives the start signal and raises the verdict flag |
| Intern Moa | Gallery cheers and guidance. Offers tea when the showdown ends |
| Secret X1·X2·X3 | Someone in the gallery (silhouette). Appears after pressing the "View secret family" button on the index |

## File layout

| Files | Content |
|---|---|
| `index.html` | Front page (moves to the index) |
| `00_index.html` | Index, sales-record list, showdown rules, lecturer kit, characters |
| `00_answers.html` | Quiz answers with explanations for all 178 questions (for printing) |
| `1_1_…html` ~ `3_7_…html` | Main text, 21 pages (single file with all figures) |
| `cover_manifest.json` | Cover, ontology, translation status list (for the status board) |
| `docs/` | Per-page image specs, cover prompts (`COVER_PROMPTS_timeseries.md`), index head and thumbnail prompts (`THUMB_PROMPTS_timeseries.md`), knowledge-index entries |
| `assets/img/` | Four covers (index, Parts 1–3; 1600·960 WebP), index head background, 21 thumbnails, share preview, and the original PNGs in `src/` |

Images were made with Genspark (2026-11-11).

## References

1. Box & Jenkins (1970), Time Series Analysis: Forecasting and Control
2. Hyndman & Athanasopoulos (2021), Forecasting: Principles and Practice (3rd ed.)
3. Hochreiter & Schmidhuber (1997), Long Short-Term Memory, Neural Computation
4. Gers, Schmidhuber & Cummins (2000), Learning to Forget: Continual Prediction with LSTM, Neural Computation
5. Rabiner (1989), A Tutorial on Hidden Markov Models and Selected Applications in Speech Recognition, Proceedings of the IEEE
6. Cortes & Vapnik (1995), Support-Vector Networks, Machine Learning
7. Aizerman, Braverman & Rozonoer (1964), Theoretical Foundations of the Potential Function Method in Pattern Recognition Learning
8. Rumelhart, Hinton & Williams (1986), Learning Representations by Back-Propagating Errors, Nature
9. Makridakis, Spiliotis & Assimakopoulos (2018), The M4 Competition: Results, Findings, Conclusion and Way Forward, IJF
10. Makridakis, Spiliotis & Assimakopoulos (2020), The M4 Competition: 100,000 Time Series and 61 Forecasting Methods, IJF
11. Smyl et al. (2018), M4 Forecasting Competition: Introducing a New Hybrid ES-RNN Model, Uber Engineering Blog
12. Dorkenwald et al. (2024), Neuronal Wiring Diagram of an Adult Brain, Nature
13. Balasubramanian (2021), Brain Power, PNAS

## License

- Text: [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/deed.en)
- The names, settings, and artwork of the characters (Doctor · Assistant Haru · Fruit Fly Researcher · AbaBot · Intern Sia · Intern Moa · Secret X1–X3) belong to the author, Ahn Sangsun, and may not be used without permission.

## Tools used

- Explainer dashboard: [ahnboat_lab_explainer](https://github.com/adminmrobo/ahnboat_lab_explainer) (ai-lab-explainer, character pack 1.4)
- Character art: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (86d04ac)

---

<a id="en"></a>

# Time-Series Trilogy — ARIMA and LSTM

Is a 14-day lookback the same thing as a 14-day window? A lab explainer dashboard in 3 parts and 21 pages, from how many days to look back to hidden states, higher dimensions and the irony of the name "neural".

Only the **Korean edition** is available right now. The series was fully rewritten on 2026-11-11 with the latest lab skill; the earlier translated editions were taken down and will be rebuilt after the Korean edition is reviewed. Start here: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.en.html).

Characters: Professor, Assistant (Haru), Fruit Fly Researcher, AbaBot, intern Sia (duel referee), intern Moa (audience, guide) and three unrevealed silhouettes X1–X3 (audience). Text: CC BY-NC 4.0. Character names, settings and artwork © Ahn Sangsun; not to be used without permission.

---

<a id="zh"></a>

# 时间序列三部曲 — ARIMA 与 LSTM

回看 14 天的 lookback 和 14 天的 window 是一回事吗？这是一套分 3 部、共 21 页的研究室讲解仪表板。

目前只有**韩语版**。本系列已于 2026-11-11 用最新的研究室技能全面重写，原有外语版已下架，韩语版审阅完成后会重新制作。入口：[00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.en.html)。

登场人物：博士、助手（Haru）、果蝇研究员、算盘宝、实习生 西娅（对决裁判）、实习生 茉雅（观众席·引导），以及未公开的剪影 X1~X3（观众）。文字：CC BY-NC 4.0。角色名称、设定和图画的著作权属于 Ahn Sangsun，未经许可不得使用。

---

<a id="ja"></a>

# 時系列三部作 — ARIMA と LSTM

14日の lookback と 14日の window は同じものでしょうか。3部21ページでたどる研究室の解説ダッシュボードです。

現在は**韓国語版のみ**です。2026-11-11 に最新の研究室スキルで全面的に書き直し、以前の外国語版は取り下げました。韓国語版の確認が終わってから作り直します。入口：[00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.en.html)。

登場人物：博士、助手（Haru）、ショウジョウバエ研究員、アバボット、インターンのシア（対決の審判）、インターンのモア（観客席・案内）、未公開のシルエット X1〜X3（観客）。文章：CC BY-NC 4.0。キャラクターの名前・設定・絵の著作権は Ahn Sangsun にあり、許可なく使うことはできません。

---

<a id="uz"></a>

# Vaqt qatorlari trilogiyasi — ARIMA va LSTM

14 kunlik lookback bilan 14 kunlik window bir narsami? 3 qism, 21 sahifadan iborat laboratoriya tushuntirish paneli.

Hozircha faqat **koreyscha nusxa** mavjud. Seriya 2026-11-11 da eng yangi laboratoriya koʻnikmasi bilan toʻliq qayta yozildi; avvalgi tarjimalar olib tashlandi va koreyscha nusxa koʻrib chiqilgach qayta tayyorlanadi. Boshlash: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.en.html).

Qahramonlar: Professor, Yordamchi (Haru), Meva pashshasi tadqiqotchi, AbaBot, stajyor Sia (bellashuv hakami), stajyor Moa (tomoshabinlar, yoʻl koʻrsatuvchi) va oshkor qilinmagan uchta siluet X1–X3 (tomoshabinlar). Matn: CC BY-NC 4.0. Qahramonlar nomlari, tavsiflari va rasmlariga mualliflik huquqi Ahn Sangsunga tegishli; ruxsatsiz foydalanish mumkin emas.

---

<a id="ru"></a>

# Трилогия о временных рядах — ARIMA и LSTM

Ретроспектива (lookback) в 14 дней и окно (window) в 14 дней — это одно и то же? Учебная панель лаборатории из 3 частей и 21 страницы.

Сейчас доступна только **корейская версия**. 2026-11-11 серия полностью переписана по новейшему навыку лаборатории; прежние переводы сняты и будут сделаны заново после проверки корейской версии. Начать: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.en.html).

Персонажи: Профессор, Ассистент (Хару), Исследователь Дрозофила, АбаБот, стажёр Сия (судья поединка), стажёр Моа (зрители, гид) и три нераскрытых силуэта X1–X3 (зрители). Текст: CC BY-NC 4.0. Имена, описания и рисунки персонажей принадлежат правообладателю Ahn Sangsun; использование без разрешения запрещено.

---

<a id="vi"></a>

# Bộ ba chuỗi thời gian — ARIMA và LSTM

Lookback 14 ngày và window 14 ngày có phải là một? Bảng điều khiển giải thích của phòng thí nghiệm gồm 3 phần, 21 trang.

Hiện chỉ có **bản tiếng Hàn**. Ngày 2026-11-11 bộ bài đã được viết lại toàn bộ theo kỹ năng phòng thí nghiệm mới nhất; các bản dịch cũ đã được gỡ xuống và sẽ được làm lại sau khi bản tiếng Hàn được duyệt. Bắt đầu: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.en.html).

Nhân vật: Giáo sư, Trợ lý (Haru), Nhà nghiên cứu Ruồi giấm, AbaBot, thực tập sinh Sia (trọng tài cuộc đấu), thực tập sinh Moa (khán đài, hướng dẫn) và ba bóng đen chưa công bố X1–X3 (khán giả). Văn bản: CC BY-NC 4.0. Tên, thiết lập và hình vẽ các nhân vật thuộc quyền tác giả của Ahn Sangsun; không được sử dụng khi chưa được phép.

---

<a id="en"></a>

![Time Series Trilogy cover](assets/img/cover_index.webp)

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Time Series Trilogy — ARIMA and LSTM

Is lookback 14 days the same as window 14 days? On the same window, ARIMA finds a weighted average while the LSTM finds combinations. Starting from how many past days to look back, through hidden states and high dimensions, to the irony of the name "neural," this is a lab explainer dashboard that follows the 21 pages of Part 3.

- Site: https://adminmrobo.github.io/timeseries-trilogy/00_answers.en.html
- Index: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.en.html) · Quiz answer key: [00_answers.html](https://adminmrobo.github.io/timeseries-trilogy/00_answers.en.html)
- Article · Ahn Sangsun (CEO, M-Robo Inc.) · Drafted with AI assistance

## Language

Only the **Korean edition** exists for now. With the latest lab skill of 2026-11-11 the whole series was rewritten, and the earlier foreign-language editions (English, Chinese, Japanese, Uzbek, Russian, Vietnamese) were taken down. They will be rebuilt after the Korean edition is reviewed.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `00_index.html` | [Open](https://adminmrobo.github.io/timeseries-trilogy/00_index.html) |
<!-- /i18n:langtable -->

## What you will learn

| Part | Topic | Pages | Showdown result (validation MAE, 10,000 won) |
|---|---|---|---|
| Part 1 | How many past days to look back — lookback and window, splitting train/validation/test, AR(14) one step at a time, all at once vs rolling, three contenders 7·14·30, training sample count | 1-1 ~ 1-7 | AR(14) 3.16 vs AR(30) 2.74 → AbaBot wins |
| Part 2 | Same window, different thinking — calculator vs reader, LSTM gates, weighted sum vs nonlinear combination, flat vs curved surface, representation learning, feature engineering | 2-1 ~ 2-7 | AR 2.89 vs LSTM 0.82 → AbaBot wins |
| Part 3 | Hidden states, high dimensions, and the irony of "neural" — HMM and LSTM, the kernel trick, baseline first, expressiveness and search, overfitting and restraint, connectome | 3-1 ~ 3-7 | AR 3.08 vs LSTM 2.97 → tie (gap within 5%) |

At the end of Part 3 the sealed 50-day test is opened once (LSTM 2.06, AR(30) 2.37). The verdict is not changed from the pre-set rule (validation criterion).

## What the pages contain

- Each page: conversation notes that keep the original dialogue, calculations you run right on the page (AR fitting, rolling forecast, small LSTM and MLP), term callouts, check quizzes (178 questions in total)
- Each part ends with a showdown: Intern Sia holds the referee flag, Intern Moa and some people in the gallery watch
- Knowledge index: 799 concepts, 1,126 relations (21 pages total) · Ontology & bibliography package: JSON-LD, Turtle, CSV, CSL-JSON, BibTeX, RIS
- Python code for each part (numpy · statsmodels · PyTorch) — rebuilds the numbers on the pages as they are
- The sales-record data is a model made for explanation and is not real data.

## Characters

| Name | Role |
|---|---|
| Doctor | Explanation and verdicts. Verdicts follow the numbers |
| Assistant (Haru) | Runs the experiments and announces numbers. Does not judge |
| Fruit Fly Researcher | The skeptic. Looks at baselines and validation first |
| AbaBot | The confident one. Bets on high numbers |
| Intern Sia | Showdown referee. Gives the start signal and raises the verdict flag |
| Intern Moa | Gallery cheers and guidance. Offers tea when the showdown ends |
| Secret X1·X2·X3 | Someone in the gallery (silhouette). Appears after pressing the "View secret family" button on the index |

## File layout

| Files | Content |
|---|---|
| `index.html` | Front page (moves to the index) |
| `00_index.html` | Index, sales-record list, showdown rules, lecturer kit, characters |
| `00_answers.html` | Quiz answers with explanations for all 178 questions (for printing) |
| `1_1_…html` ~ `3_7_…html` | Main text, 21 pages (single file with all figures) |
| `cover_manifest.json` | Cover, ontology, translation status list (for the status board) |
| `docs/` | Per-page image specs, cover prompts (`COVER_PROMPTS_timeseries.md`), index head and thumbnail prompts (`THUMB_PROMPTS_timeseries.md`), knowledge-index entries |
| `assets/img/` | Four covers (index, Parts 1–3; 1600·960 WebP), index head background, 21 thumbnails, share preview, and the original PNGs in `src/` |

Images were made with Genspark (2026-11-11).

## References

1. Box & Jenkins (1970), Time Series Analysis: Forecasting and Control
2. Hyndman & Athanasopoulos (2021), Forecasting: Principles and Practice (3rd ed.)
3. Hochreiter & Schmidhuber (1997), Long Short-Term Memory, Neural Computation
4. Gers, Schmidhuber & Cummins (2000), Learning to Forget: Continual Prediction with LSTM, Neural Computation
5. Rabiner (1989), A Tutorial on Hidden Markov Models and Selected Applications in Speech Recognition, Proceedings of the IEEE
6. Cortes & Vapnik (1995), Support-Vector Networks, Machine Learning
7. Aizerman, Braverman & Rozonoer (1964), Theoretical Foundations of the Potential Function Method in Pattern Recognition Learning
8. Rumelhart, Hinton & Williams (1986), Learning Representations by Back-Propagating Errors, Nature
9. Makridakis, Spiliotis & Assimakopoulos (2018), The M4 Competition: Results, Findings, Conclusion and Way Forward, IJF
10. Makridakis, Spiliotis & Assimakopoulos (2020), The M4 Competition: 100,000 Time Series and 61 Forecasting Methods, IJF
11. Smyl et al. (2018), M4 Forecasting Competition: Introducing a New Hybrid ES-RNN Model, Uber Engineering Blog
12. Dorkenwald et al. (2024), Neuronal Wiring Diagram of an Adult Brain, Nature
13. Balasubramanian (2021), Brain Power, PNAS

## License

- Text: [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/deed.en)
- The names, settings, and artwork of the characters (Doctor · Assistant Haru · Fruit Fly Researcher · AbaBot · Intern Sia · Intern Moa · Secret X1–X3) belong to the author, Ahn Sangsun, and may not be used without permission.

## Tools used

- Explainer dashboard: [ahnboat_lab_explainer](https://github.com/adminmrobo/ahnboat_lab_explainer) (ai-lab-explainer, character pack 1.4)
- Character art: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (86d04ac)

---

<a id="en"></a>

# Time-Series Trilogy — ARIMA and LSTM

Is a 14-day lookback the same thing as a 14-day window? A lab explainer dashboard in 3 parts and 21 pages, from how many days to look back to hidden states, higher dimensions and the irony of the name "neural".

Only the **Korean edition** is available right now. The series was fully rewritten on 2026-11-11 with the latest lab skill; the earlier translated editions were taken down and will be rebuilt after the Korean edition is reviewed. Start here: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.en.html).

Characters: Professor, Assistant (Haru), Fruit Fly Researcher, AbaBot, intern Sia (duel referee), intern Moa (audience, guide) and three unrevealed silhouettes X1–X3 (audience). Text: CC BY-NC 4.0. Character names, settings and artwork © Ahn Sangsun; not to be used without permission.

---

<a id="zh"></a>

# 时间序列三部曲 — ARIMA 与 LSTM

回看 14 天的 lookback 和 14 天的 window 是一回事吗？这是一套分 3 部、共 21 页的研究室讲解仪表板。

目前只有**韩语版**。本系列已于 2026-11-11 用最新的研究室技能全面重写，原有外语版已下架，韩语版审阅完成后会重新制作。入口：[00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.en.html)。

登场人物：博士、助手（Haru）、果蝇研究员、算盘宝、实习生 西娅（对决裁判）、实习生 茉雅（观众席·引导），以及未公开的剪影 X1~X3（观众）。文字：CC BY-NC 4.0。角色名称、设定和图画的著作权属于 Ahn Sangsun，未经许可不得使用。

---

<a id="ja"></a>

# 時系列三部作 — ARIMA と LSTM

14日の lookback と 14日の window は同じものでしょうか。3部21ページでたどる研究室の解説ダッシュボードです。

現在は**韓国語版のみ**です。2026-11-11 に最新の研究室スキルで全面的に書き直し、以前の外国語版は取り下げました。韓国語版の確認が終わってから作り直します。入口：[00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.en.html)。

登場人物：博士、助手（Haru）、ショウジョウバエ研究員、アバボット、インターンのシア（対決の審判）、インターンのモア（観客席・案内）、未公開のシルエット X1〜X3（観客）。文章：CC BY-NC 4.0。キャラクターの名前・設定・絵の著作権は Ahn Sangsun にあり、許可なく使うことはできません。

---

<a id="uz"></a>

# Vaqt qatorlari trilogiyasi — ARIMA va LSTM

14 kunlik lookback bilan 14 kunlik window bir narsami? 3 qism, 21 sahifadan iborat laboratoriya tushuntirish paneli.

Hozircha faqat **koreyscha nusxa** mavjud. Seriya 2026-11-11 da eng yangi laboratoriya koʻnikmasi bilan toʻliq qayta yozildi; avvalgi tarjimalar olib tashlandi va koreyscha nusxa koʻrib chiqilgach qayta tayyorlanadi. Boshlash: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.en.html).

Qahramonlar: Professor, Yordamchi (Haru), Meva pashshasi tadqiqotchi, AbaBot, stajyor Sia (bellashuv hakami), stajyor Moa (tomoshabinlar, yoʻl koʻrsatuvchi) va oshkor qilinmagan uchta siluet X1–X3 (tomoshabinlar). Matn: CC BY-NC 4.0. Qahramonlar nomlari, tavsiflari va rasmlariga mualliflik huquqi Ahn Sangsunga tegishli; ruxsatsiz foydalanish mumkin emas.

---

<a id="ru"></a>

# Трилогия о временных рядах — ARIMA и LSTM

Ретроспектива (lookback) в 14 дней и окно (window) в 14 дней — это одно и то же? Учебная панель лаборатории из 3 частей и 21 страницы.

Сейчас доступна только **корейская версия**. 2026-11-11 серия полностью переписана по новейшему навыку лаборатории; прежние переводы сняты и будут сделаны заново после проверки корейской версии. Начать: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.en.html).

Персонажи: Профессор, Ассистент (Хару), Исследователь Дрозофила, АбаБот, стажёр Сия (судья поединка), стажёр Моа (зрители, гид) и три нераскрытых силуэта X1–X3 (зрители). Текст: CC BY-NC 4.0. Имена, описания и рисунки персонажей принадлежат правообладателю Ahn Sangsun; использование без разрешения запрещено.

---

<a id="vi"></a>

# Bộ ba chuỗi thời gian — ARIMA và LSTM

Lookback 14 ngày và window 14 ngày có phải là một? Bảng điều khiển giải thích của phòng thí nghiệm gồm 3 phần, 21 trang.

Hiện chỉ có **bản tiếng Hàn**. Ngày 2026-11-11 bộ bài đã được viết lại toàn bộ theo kỹ năng phòng thí nghiệm mới nhất; các bản dịch cũ đã được gỡ xuống và sẽ được làm lại sau khi bản tiếng Hàn được duyệt. Bắt đầu: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.en.html).

Nhân vật: Giáo sư, Trợ lý (Haru), Nhà nghiên cứu Ruồi giấm, AbaBot, thực tập sinh Sia (trọng tài cuộc đấu), thực tập sinh Moa (khán đài, hướng dẫn) và ba bóng đen chưa công bố X1–X3 (khán giả). Văn bản: CC BY-NC 4.0. Tên, thiết lập và hình vẽ các nhân vật thuộc quyền tác giả của Ahn Sangsun; không được sử dụng khi chưa được phép.

---

<a id="zh"></a>

![时间序列三部曲封面](assets/img/cover_index.webp)

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# 时间序列三部曲 —— ARIMA 与 LSTM

lookback 14 天和 window 14 天是同一回事吗？同一个窗口里，ARIMA 求加权平均，LSTM 寻找组合。从要回看多少天开始，一直讲到隐藏状态、高维，以及“神经”这个名字的讽刺，是一份 21 页第三部分的实验室解说仪表盘。

- 站点：https://adminmrobo.github.io/timeseries-trilogy/00_answers.zh.html
- 目录：[00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.zh.html) · 测验答案汇总：[00_answers.html](https://adminmrobo.github.io/timeseries-trilogy/00_answers.zh.html)
- 文 · 安尚善（M-Robo 公司 CEO）· AI 辅助制作

## 语言

目前**仅提供韩文版**。2026-11-11 用最新实验室技能全面重写，之前的外文版（英、中、日、乌兹别克、俄、越南）已下线，韩文版审阅完成后会重新制作。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `00_index.html` | [直接查看](https://adminmrobo.github.io/timeseries-trilogy/00_index.html) |
<!-- /i18n:langtable -->

## 将学到什么

| 部分 | 主题 | 页 | 对决结果（验证 MAE，万元） |
|---|---|---|---|
| 第 1 部分 | 要回看多少天 —— lookback·window、训练·验证·测试划分、AR(14) 逐步、一次性 vs 滚动、三位选手 7·14·30、训练样本数 | 1-1 ~ 1-7 | AR(14) 3.16 vs AR(30) 2.74 → 算盘宝胜 |
| 第 2 部分 | 同一个窗口，不同的想法 —— 计算器型 vs 阅读型、LSTM 门、加权和 vs 非线性组合、平坦的面 vs 弯曲的面、表示学习、特征工程 | 2-1 ~ 2-7 | AR 2.89 vs LSTM 0.82 → 算盘宝胜 |
| 第 3 部分 | 隐藏状态、高维，以及神经的讽刺 —— HMM 与 LSTM、核技巧、先设基线、表达力与探索、过拟合与节制、连接组 | 3-1 ~ 3-7 | AR 3.08 vs LSTM 2.97 → 平局（差距在 5% 以内） |

在第 3 部分结尾打开一次曾经封存的 50 天测试（LSTM 2.06，AR(30) 2.37）。判定不按结果改，仍遵循事先定好的规则（验证标准）。

## 页面包含的内容

- 每页：保留原始对话的对话笔记、页面内可直接运行的计算（AR 拟合、滚动预测、小型 LSTM·MLP）、术语气泡、确认测验（共 178 题）
- 每部分末页有对决：实习生西娅举着裁判旗，实习生茉雅和观众席上的人们观战
- 知识索引：概念799个，关系1,126条（21页合计） · 本体·文献包：JSON-LD, Turtle, CSV, CSL-JSON, BibTeX, RIS
- 每部分都有 Python 代码（numpy·statsmodels·PyTorch）——能原样重现页面上的数字
- 销售记录数据是为说明而制作的模拟数据，并非真实数据。

## 登场人物

| 名字 | 角色 |
|---|---|
| 博士 | 讲解与判定。判定以数字为准 |
| 助手（Haru） | 实验进行与公布数字。不做判定 |
| 果蝇研究员 | 持怀疑态度。先看基线和验证 |
| 算盘宝 | 充满自信。押注高分数 |
| 实习生西娅 | 对决裁判。发出开始信号与判定确认旗 |
| 实习生茉雅 | 观众席的应援与引导。对决结束后请大家喝茶 |
| 未公开 X1·X2·X3 | 观众席上的某人（剪影）。需点击目录中的“查看未公开家人”按钮才能看到 |

## 文件构成

| 文件 | 内容 |
|---|---|
| `index.html` | 首页（跳转到目录） |
| `00_index.html` | 目录、销售记录列表、对决规则、讲师套件、登场人物 |
| `00_answers.html` | 测验 178 题的答案与解析（打印版） |
| `1_1_…html` ~ `3_7_…html` | 正文 21 页（包含全部图片的单一文件） |
| `cover_manifest.json` | 封面·本体·翻译现状列表（用于现状看板） |
| `docs/` | 各页图片说明书、封面提示词（`COVER_PROMPTS_timeseries.md`）、目录头图与缩略图提示词（`THUMB_PROMPTS_timeseries.md`）、知识索引登记项 |
| `assets/img/` | 封面 4 张（目录·第 1~3 部分，1600·960 WebP）、目录头图背景、缩略图 21 张、分享预览图、`src/` 中保存的原始 PNG |

图片由 Genspark 生成（2026-11-11）。

## 参考文献

1. Box & Jenkins (1970), Time Series Analysis: Forecasting and Control
2. Hyndman & Athanasopoulos (2021), Forecasting: Principles and Practice (3rd ed.)
3. Hochreiter & Schmidhuber (1997), Long Short-Term Memory, Neural Computation
4. Gers, Schmidhuber & Cummins (2000), Learning to Forget: Continual Prediction with LSTM, Neural Computation
5. Rabiner (1989), A Tutorial on Hidden Markov Models and Selected Applications in Speech Recognition, Proceedings of the IEEE
6. Cortes & Vapnik (1995), Support-Vector Networks, Machine Learning
7. Aizerman, Braverman & Rozonoer (1964), Theoretical Foundations of the Potential Function Method in Pattern Recognition Learning
8. Rumelhart, Hinton & Williams (1986), Learning Representations by Back-Propagating Errors, Nature
9. Makridakis, Spiliotis & Assimakopoulos (2018), The M4 Competition: Results, Findings, Conclusion and Way Forward, IJF
10. Makridakis, Spiliotis & Assimakopoulos (2020), The M4 Competition: 100,000 Time Series and 61 Forecasting Methods, IJF
11. Smyl 等 (2018), M4 Forecasting Competition: Introducing a New Hybrid ES-RNN Model, Uber Engineering Blog
12. Dorkenwald 等 (2024), Neuronal Wiring Diagram of an Adult Brain, Nature
13. Balasubramanian (2021), Brain Power, PNAS

## 许可协议

- 文字：[CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/deed.en)
- 角色（博士 · 助手 Haru · 果蝇研究员 · 算盘宝 · 实习生西娅 · 实习生茉雅 · 未公开 X1~X3）的名字、设定与插图版权归作者安尚善所有，未经许可不得使用。

## 制作工具

- 解说仪表盘：[ahnboat_lab_explainer](https://github.com/adminmrobo/ahnboat_lab_explainer)（ai-lab-explainer，角色包 1.4）
- 角色插图：[fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)（86d04ac）

---

<a id="en"></a>

# Time-Series Trilogy — ARIMA and LSTM

Is a 14-day lookback the same thing as a 14-day window? A lab explainer dashboard in 3 parts and 21 pages, from how many days to look back to hidden states, higher dimensions and the irony of the name "neural".

Only the **Korean edition** is available right now. The series was fully rewritten on 2026-11-11 with the latest lab skill; the earlier translated editions were taken down and will be rebuilt after the Korean edition is reviewed. Start here: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.zh.html).

Characters: Professor, Assistant (Haru), Fruit Fly Researcher, AbaBot, intern Sia (duel referee), intern Moa (audience, guide) and three unrevealed silhouettes X1–X3 (audience). Text: CC BY-NC 4.0. Character names, settings and artwork © Ahn Sangsun; not to be used without permission.

---

<a id="zh"></a>

# 时间序列三部曲 — ARIMA 与 LSTM

回看 14 天的 lookback 和 14 天的 window 是一回事吗？这是一套分 3 部、共 21 页的研究室讲解仪表板。

目前只有**韩语版**。本系列已于 2026-11-11 用最新的研究室技能全面重写，原有外语版已下架，韩语版审阅完成后会重新制作。入口：[00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.zh.html)。

登场人物：博士、助手（Haru）、果蝇研究员、算盘宝、实习生 西娅（对决裁判）、实习生 茉雅（观众席·引导），以及未公开的剪影 X1~X3（观众）。文字：CC BY-NC 4.0。角色名称、设定和图画的著作权属于 Ahn Sangsun，未经许可不得使用。

---

<a id="ja"></a>

# 時系列三部作 — ARIMA と LSTM

14日の lookback と 14日の window は同じものでしょうか。3部21ページでたどる研究室の解説ダッシュボードです。

現在は**韓国語版のみ**です。2026-11-11 に最新の研究室スキルで全面的に書き直し、以前の外国語版は取り下げました。韓国語版の確認が終わってから作り直します。入口：[00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.zh.html)。

登場人物：博士、助手（Haru）、ショウジョウバエ研究員、アバボット、インターンのシア（対決の審判）、インターンのモア（観客席・案内）、未公開のシルエット X1〜X3（観客）。文章：CC BY-NC 4.0。キャラクターの名前・設定・絵の著作権は Ahn Sangsun にあり、許可なく使うことはできません。

---

<a id="uz"></a>

# Vaqt qatorlari trilogiyasi — ARIMA va LSTM

14 kunlik lookback bilan 14 kunlik window bir narsami? 3 qism, 21 sahifadan iborat laboratoriya tushuntirish paneli.

Hozircha faqat **koreyscha nusxa** mavjud. Seriya 2026-11-11 da eng yangi laboratoriya koʻnikmasi bilan toʻliq qayta yozildi; avvalgi tarjimalar olib tashlandi va koreyscha nusxa koʻrib chiqilgach qayta tayyorlanadi. Boshlash: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.zh.html).

Qahramonlar: Professor, Yordamchi (Haru), Meva pashshasi tadqiqotchi, AbaBot, stajyor Sia (bellashuv hakami), stajyor Moa (tomoshabinlar, yoʻl koʻrsatuvchi) va oshkor qilinmagan uchta siluet X1–X3 (tomoshabinlar). Matn: CC BY-NC 4.0. Qahramonlar nomlari, tavsiflari va rasmlariga mualliflik huquqi Ahn Sangsunga tegishli; ruxsatsiz foydalanish mumkin emas.

---

<a id="ru"></a>

# Трилогия о временных рядах — ARIMA и LSTM

Ретроспектива (lookback) в 14 дней и окно (window) в 14 дней — это одно и то же? Учебная панель лаборатории из 3 частей и 21 страницы.

Сейчас доступна только **корейская версия**. 2026-11-11 серия полностью переписана по новейшему навыку лаборатории; прежние переводы сняты и будут сделаны заново после проверки корейской версии. Начать: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.zh.html).

Персонажи: Профессор, Ассистент (Хару), Исследователь Дрозофила, АбаБот, стажёр Сия (судья поединка), стажёр Моа (зрители, гид) и три нераскрытых силуэта X1–X3 (зрители). Текст: CC BY-NC 4.0. Имена, описания и рисунки персонажей принадлежат правообладателю Ahn Sangsun; использование без разрешения запрещено.

---

<a id="vi"></a>

# Bộ ba chuỗi thời gian — ARIMA và LSTM

Lookback 14 ngày và window 14 ngày có phải là một? Bảng điều khiển giải thích của phòng thí nghiệm gồm 3 phần, 21 trang.

Hiện chỉ có **bản tiếng Hàn**. Ngày 2026-11-11 bộ bài đã được viết lại toàn bộ theo kỹ năng phòng thí nghiệm mới nhất; các bản dịch cũ đã được gỡ xuống và sẽ được làm lại sau khi bản tiếng Hàn được duyệt. Bắt đầu: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.zh.html).

Nhân vật: Giáo sư, Trợ lý (Haru), Nhà nghiên cứu Ruồi giấm, AbaBot, thực tập sinh Sia (trọng tài cuộc đấu), thực tập sinh Moa (khán đài, hướng dẫn) và ba bóng đen chưa công bố X1–X3 (khán giả). Văn bản: CC BY-NC 4.0. Tên, thiết lập và hình vẽ các nhân vật thuộc quyền tác giả của Ahn Sangsun; không được sử dụng khi chưa được phép.

---

<a id="ja"></a>

![Time Series Trilogy cover](assets/img/cover_index.webp)

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# 時系列3部作 — ARIMAとLSTM

Is the lookback of 14 days the same as the window of 14 days? Looking at the same window, ARIMA finds a weighted average while the LSTM finds a combination. Starting from how many days to look back, through hidden states and high dimensions to the irony of the name “neural,” this is a lab-explainer dashboard that follows the 21 pages of Part 3.

- Site: https://adminmrobo.github.io/timeseries-trilogy/00_answers.ja.html
- Index: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.ja.html) · Quiz answer collection: [00_answers.html](https://adminmrobo.github.io/timeseries-trilogy/00_answers.ja.html)
- Written by Ahn Sangsun (M-Robo Inc. CEO) · Made with AI assistance

## Languages

Right now there is **only the Korean edition**. With the full rewrite using the latest lab skill on 2026-11-11, the earlier foreign-language editions (English, Chinese, Japanese, Uzbek, Russian, Vietnamese) were taken down, and they will be rebuilt once the Korean edition review is done.

<!-- i18n:langtable -->
| Languages | File name | Open directly |
|---|---|---|
| 한국어 | `00_index.html` | [Open directly](https://adminmrobo.github.io/timeseries-trilogy/00_index.html) |
<!-- /i18n:langtable -->

## What you will learn

| 部 | Topic | ページ | 対決結果（検証MAE、万ウォン） |
|---|---|---|---|
| 第1部 | How many days to look back — lookback and window, splitting training/validation/test, AR(14) one step at a time, all-at-once vs rolling, three contenders 7·14·30, number of training samples | 1-1 ~ 1-7 | AR(14) 3.16 vs AR(30) 2.74 → Abacus-bot wins |
| 第2部 | Same window, different thinking — calculator-type vs reader-type, LSTM gates, weighted sum vs nonlinear combination, flat surface vs curved surface, representation learning, feature engineering | 2-1 ~ 2-7 | AR 2.89 vs LSTM 0.82 → Abacus-bot wins |
| 第3部 | Hidden states, high dimensions, and the irony of “neural” — HMM and LSTM, kernel trick, baseline first, expressiveness and search, overfitting and restraint, connectome | 3-1 ~ 3-7 | AR 3.08 vs LSTM 2.97 → draw (gap within 5%) |

At the end of Part 3, the sealed 50-day test is opened once (LSTM 2.06, AR(30) 2.37). The verdict is not changed from the pre-set rule (validation basis).

## What the pages contain

- Each page: conversation notes that keep the original dialogue, calculations you can run right on the page (AR fitting, rolling forecast, small LSTM and MLP), term speech bubbles, check quizzes (178 questions in total)
- Each part ends with a match: intern Sia raises the referee flag, while intern Moa and someone in the audience watch
- 知識索引：概念799件、関係1,126件（21ページ合計）· オントロジー・書誌パッケージ：JSON-LD、Turtle、CSV、CSL-JSON、BibTeX、RIS
- Python code for each part (numpy · statsmodels · PyTorch) — recreates the page's numbers as-is
- The sales record data is a model made for explanation and is not real data.

## 登場人物

| 名前 | Role |
|---|---|
| Doctor | Explanation and verdicts. Verdicts follow the numbers |
| Assistant (Haru) | Runs experiments and announces numbers. Does not give verdicts |
| Fruit fly researcher | The skeptic. Checks the baseline and validation first |
| Abacus-bot | The confident one. Bets on high numbers |
| Intern Sia | Match referee. Start signal and verdict-check flag |
| Intern Moa | Audience cheering and guidance. Offers tea when the match ends |
| Unreleased X1·X2·X3 | Someone in the audience (silhouette). Appears after pressing the "View unreleased family" button on the index |

## File layout

| ファイル | 内容 |
|---|---|
| `index.html` | Front page (moves to index) |
| `00_index.html` | Index, sales record list, match rules, instructor kit, characters |
| `00_answers.html` | Quiz 178 questions with answers and explanations (for printing) |
| `1_1_…html` ~ `3_7_…html` | Main text 21 pages (single file with all figures) |
| `cover_manifest.json` | Cover, ontology, translation status list (for the status board) |
| `docs/` | Per-page image specs, cover prompts (`COVER_PROMPTS_timeseries.md`), index head and thumbnail prompts (`THUMB_PROMPTS_timeseries.md`), knowledge index entries |
| `assets/img/` | 4 covers (index, Parts 1–3, 1600·960 WebP), index head background, 21 thumbnails, share preview, original PNGs received in `src/` |

Figures were made with Genspark (2026-11-11).

## References

1. Box & Jenkins (1970), Time Series Analysis: Forecasting and Control
2. Hyndman & Athanasopoulos (2021), Forecasting: Principles and Practice (3rd ed.)
3. Hochreiter & Schmidhuber (1997), Long Short-Term Memory, Neural Computation
4. Gers, Schmidhuber & Cummins (2000), Learning to Forget: Continual Prediction with LSTM, Neural Computation
5. Rabiner (1989), A Tutorial on Hidden Markov Models and Selected Applications in Speech Recognition, Proceedings of the IEEE
6. Cortes & Vapnik (1995), Support-Vector Networks, Machine Learning
7. Aizerman, Braverman & Rozonoer (1964), Theoretical Foundations of the Potential Function Method in Pattern Recognition Learning
8. Rumelhart, Hinton & Williams (1986), Learning Representations by Back-Propagating Errors, Nature
9. Makridakis, Spiliotis & Assimakopoulos (2018), The M4 Competition: Results, Findings, Conclusion and Way Forward, IJF
10. Makridakis, Spiliotis & Assimakopoulos (2020), The M4 Competition: 100,000 Time Series and 61 Forecasting Methods, IJF
11. Smyl et al. (2018), M4 Forecasting Competition: Introducing a New Hybrid ES-RNN Model, Uber Engineering Blog
12. Dorkenwald et al. (2024), Neuronal Wiring Diagram of an Adult Brain, Nature
13. Balasubramanian (2021), Brain Power, PNAS

## License

- Text: [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/deed.en)
- The characters (Doctor · Assistant Haru · Fruit fly researcher · Abacus-bot · Intern Sia · Intern Moa · Unreleased X1–X3) — their names, settings, and art are owned by the rights holder Ahn Sangsun and may not be used without permission.

## Tools used

- Explainer dashboard: [ahnboat_lab_explainer](https://github.com/adminmrobo/ahnboat_lab_explainer) (ai-lab-explainer, character pack 1.4)
- Character art: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (86d04ac)

---

<a id="en"></a>

# Time-Series Trilogy — ARIMA and LSTM

Is a 14-day lookback the same thing as a 14-day window? A lab explainer dashboard in 3 parts and 21 pages, from how many days to look back to hidden states, higher dimensions and the irony of the name "neural".

Only the **Korean edition** is available right now. The series was fully rewritten on 2026-11-11 with the latest lab skill; the earlier translated editions were taken down and will be rebuilt after the Korean edition is reviewed. Start here: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.ja.html).

Characters: Professor, Assistant (Haru), Fruit Fly Researcher, AbaBot, intern Sia (duel referee), intern Moa (audience, guide) and three unrevealed silhouettes X1–X3 (audience). Text: CC BY-NC 4.0. Character names, settings and artwork © Ahn Sangsun; not to be used without permission.

---

<a id="zh"></a>

# 时间序列三部曲 — ARIMA 与 LSTM

回看 14 天的 lookback 和 14 天的 window 是一回事吗？这是一套分 3 部、共 21 页的研究室讲解仪表板。

目前只有**韩语版**。本系列已于 2026-11-11 用最新的研究室技能全面重写，原有外语版已下架，韩语版审阅完成后会重新制作。入口：[00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.ja.html)。

登场人物：博士、助手（Haru）、果蝇研究员、算盘宝、实习生 西娅（对决裁判）、实习生 茉雅（观众席·引导），以及未公开的剪影 X1~X3（观众）。文字：CC BY-NC 4.0。角色名称、设定和图画的著作权属于 Ahn Sangsun，未经许可不得使用。

---

<a id="ja"></a>

# 時系列三部作 — ARIMA と LSTM

14日の lookback と 14日の window は同じものでしょうか。3部21ページでたどる研究室の解説ダッシュボードです。

現在は**韓国語版のみ**です。2026-11-11 に最新の研究室スキルで全面的に書き直し、以前の外国語版は取り下げました。韓国語版の確認が終わってから作り直します。入口：[00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.ja.html)。

登場人物：博士、助手（Haru）、ショウジョウバエ研究員、アバボット、インターンのシア（対決の審判）、インターンのモア（観客席・案内）、未公開のシルエット X1〜X3（観客）。文章：CC BY-NC 4.0。キャラクターの名前・設定・絵の著作権は Ahn Sangsun にあり、許可なく使うことはできません。

---

<a id="uz"></a>

# Vaqt qatorlari trilogiyasi — ARIMA va LSTM

14 kunlik lookback bilan 14 kunlik window bir narsami? 3 qism, 21 sahifadan iborat laboratoriya tushuntirish paneli.

Hozircha faqat **koreyscha nusxa** mavjud. Seriya 2026-11-11 da eng yangi laboratoriya koʻnikmasi bilan toʻliq qayta yozildi; avvalgi tarjimalar olib tashlandi va koreyscha nusxa koʻrib chiqilgach qayta tayyorlanadi. Boshlash: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.ja.html).

Qahramonlar: Professor, Yordamchi (Haru), Meva pashshasi tadqiqotchi, AbaBot, stajyor Sia (bellashuv hakami), stajyor Moa (tomoshabinlar, yoʻl koʻrsatuvchi) va oshkor qilinmagan uchta siluet X1–X3 (tomoshabinlar). Matn: CC BY-NC 4.0. Qahramonlar nomlari, tavsiflari va rasmlariga mualliflik huquqi Ahn Sangsunga tegishli; ruxsatsiz foydalanish mumkin emas.

---

<a id="ru"></a>

# Трилогия о временных рядах — ARIMA и LSTM

Ретроспектива (lookback) в 14 дней и окно (window) в 14 дней — это одно и то же? Учебная панель лаборатории из 3 частей и 21 страницы.

Сейчас доступна только **корейская версия**. 2026-11-11 серия полностью переписана по новейшему навыку лаборатории; прежние переводы сняты и будут сделаны заново после проверки корейской версии. Начать: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.ja.html).

Персонажи: Профессор, Ассистент (Хару), Исследователь Дрозофила, АбаБот, стажёр Сия (судья поединка), стажёр Моа (зрители, гид) и три нераскрытых силуэта X1–X3 (зрители). Текст: CC BY-NC 4.0. Имена, описания и рисунки персонажей принадлежат правообладателю Ahn Sangsun; использование без разрешения запрещено.

---

<a id="vi"></a>

# Bộ ba chuỗi thời gian — ARIMA và LSTM

Lookback 14 ngày và window 14 ngày có phải là một? Bảng điều khiển giải thích của phòng thí nghiệm gồm 3 phần, 21 trang.

Hiện chỉ có **bản tiếng Hàn**. Ngày 2026-11-11 bộ bài đã được viết lại toàn bộ theo kỹ năng phòng thí nghiệm mới nhất; các bản dịch cũ đã được gỡ xuống và sẽ được làm lại sau khi bản tiếng Hàn được duyệt. Bắt đầu: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.ja.html).

Nhân vật: Giáo sư, Trợ lý (Haru), Nhà nghiên cứu Ruồi giấm, AbaBot, thực tập sinh Sia (trọng tài cuộc đấu), thực tập sinh Moa (khán đài, hướng dẫn) và ba bóng đen chưa công bố X1–X3 (khán giả). Văn bản: CC BY-NC 4.0. Tên, thiết lập và hình vẽ các nhân vật thuộc quyền tác giả của Ahn Sangsun; không được sử dụng khi chưa được phép.

---

<a id="uz"></a>

![Vaqt qatorlari trilogiyasi muqovasi](assets/img/cover_index.webp)

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Vaqt qatorlari uch qismlik seriyasi — ARIMA va LSTM

Lookback 14 kun va window 14 kun bir narsami? Bir xil derazaga qarab ham ARIMA vaznli o‘rtacha, LSTM esa birikmani qidiradi. Necha kunga qaralishidan boshlab yashirin holat, yuqori o‘lcham va “neyron” nomining kinoyasigacha 3-qismning 21 sahifasi bo‘ylab boradigan laboratoriya sharhi boshqaruv paneli.

- Sayt: https://adminmrobo.github.io/timeseries-trilogy/00_answers.uz.html
- Mundarija: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.uz.html) · Testlar javoblari to‘plami: [00_answers.html](https://adminmrobo.github.io/timeseries-trilogy/00_answers.uz.html)
- Muallif · Ahn Sangsun (M-Robo kompaniyasi rahbari) · AI yordamida tayyorlangan

## Tillar

Hozir faqat **koreyscha nashr** mavjud. 2026-11-11 dagi so‘nggi laboratoriya mahorati bo‘yicha to‘liq qayta yozilganda oldingi xorijiy nashrlar (ingliz, xitoy, yapon, oʻzbek, rus, vyetnam tillari) olib tashlandi, koreyscha nashr tekshiruvdan o‘tgach qayta tayyorlanadi.

<!-- i18n:langtable -->
| Tillar | Fayl nomi | Ochish |
|---|---|---|
| 한국어 | `00_index.html` | [Ochish](https://adminmrobo.github.io/timeseries-trilogy/00_index.html) |
<!-- /i18n:langtable -->

## Nimalarni o‘rganasiz

| qism | Mavzu | Sahifa | Bellashuv natijasi (tekshiruv MAE, ming so‘m) |
|---|---|---|---|
| 1-qism | Necha kunga qarash — lookback·window, o‘qitish·tekshiruv·test bo‘lish, AR(14) qadam-baqadam, bir zumda vs siljib, uchta nomzod 7·14·30, o‘qitish namunalari soni | 1-1 ~ 1-7 | AR(14) 3.16 vs AR(30) 2.74 → AbaBot gʻolib |
| 2-qism | Bir xil deraza, boshqa g‘oya — hisoblagich turi vs o‘qish turi, LSTM eshiklari, vaznli yig‘indi vs chiziqsiz birikma, tekis yuza vs egilgan yuza, ifodalovchi o‘rganish, xususiyat muhandisligi | 2-1 ~ 2-7 | AR 2.89 vs LSTM 0.82 → AbaBot gʻolib |
| 3-qism | Yashirin holat, yuqori o‘lcham va “neyron” nomining kinoyasi — HMM va LSTM, yadro hiylasi, avval asosiy chiziq, ifodalilik va qidiruv, haddan tashqari moslashish va cheklash, konnektom | 3-1 ~ 3-7 | AR 3.08 vs LSTM 2.97 → durang (farq 5% ichida) |

3-qism oxirida yashirgan 50 kunlik testni bir marta ochamiz (LSTM 2.06, AR(30) 2.37). Hukm oldindan belgilangan qoida (tekshiruv mezoni) bo‘yicha o‘zgartirilmaydi.

## Sahifada nimalar bor

- Har sahifada: asl suhbatni saqlagan suhbat daftari, sahifaning o‘zida ishga tushiriladigan hisoblar (AR moslash, siljuvchi bashorat, kichik LSTM va MLP), atamalar pufakchalari, tekshiruv testlari (jami 178 savol)
- Har qismning oxirgi sahifasida bellashuv: stajyor Sia hakam bayrog‘ini ko‘taradi, stajyor Moa va tomoshabinlardan ba’zilari kuzatadi
- Bilimlar indeksi: 799 ta tushuncha, 1,126 ta munosabat (21 sahifa jami) · Ontologiya va bibliografiya to‘plami: JSON-LD, Turtle, CSV, CSL-JSON, BibTeX, RIS
- Har qismda Python kodi (numpy·statsmodels·PyTorch) — sahifadagi raqamlarni aynan qayta hosil qiladi
- Savdo yozuvi maʼlumotlari tushuntirish uchun yaratilgan model bo‘lib, haqiqiy maʼlumot emas.

## Qahramonlar

| Nomi | Vazifasi |
|---|---|
| Doktor | Tushuntirish va hukm. Hukm raqamlar bo‘yicha chiqariladi |
| Yordamchi (Haru) | Tajriba jarayoni va raqamlarni e’lon qilish. Hukm chiqarmaydi |
| Meva pashshasi tadqiqotchisi | Shubhalanuvchi tomon. Avval asosiy chiziq va tekshiruvga qaraydi |
| AbaBot | Ishonuvchi tomon. Yuqori raqamga tikadi |
| Stajyor Sia | Bellashuv hakami. Start signali va hukm tasdiqlash bayrog‘i |
| Stajyor Moa | Tomoshabinlar uchun qo‘llab-quvvatlash va yo‘riqnoma. Bellashuv tugagach choy taklif qiladi |
| Sir X1·X2·X3 | Tomoshabinlardan kimdir (siluet). Mundarijadagi “Sir do‘stlarni ko‘rish” tugmasini bosganda ko‘rinadi |

## Fayllar tarkibi

| Fayllar | Mazmun |
|---|---|
| `index.html` | Bosh sahifa (mundarijaga o‘tadi) |
| `00_index.html` | Mundarija, savdo yozuvlari ro‘yxati, bellashuv qoidalari, ma’ruzachi to‘plami, qahramonlar |
| `00_answers.html` | 178 test savolining javoblari va izohlari (bosma uchun) |
| `1_1_…html` ~ `3_7_…html` | 21 sahifali asosiy matn (barcha rasmlar bitta faylda) |
| `cover_manifest.json` | Muqova, ontologiya va tarjima holati ro‘yxati (holat paneli uchun) |
| `docs/` | Sahifalar bo‘yicha tasvir spetsifikatsiyasi, muqova ko‘rsatmalari (`COVER_PROMPTS_timeseries.md`), mundarija sarlavhasi va miniatyura ko‘rsatmalari (`THUMB_PROMPTS_timeseries.md`), bilimlar indeksiga kiritilganlar |
| `assets/img/` | 4 ta muqova rasmi (mundarija, 1-3 qismlar, 1600·960 WebP), mundarija sarlavha foni, 21 ta miniatyura, ulashish oldindan ko‘rinishi, `src/` ichidagi asl PNG fayllar |

Rasmlar Genspark yordamida yaratilgan (2026-11-11).

## Adabiyotlar

1. Box & Jenkins (1970), Time Series Analysis: Forecasting and Control
2. Hyndman & Athanasopoulos (2021), Forecasting: Principles and Practice (3rd ed.)
3. Hochreiter & Schmidhuber (1997), Long Short-Term Memory, Neural Computation
4. Gers, Schmidhuber & Cummins (2000), Learning to Forget: Continual Prediction with LSTM, Neural Computation
5. Rabiner (1989), A Tutorial on Hidden Markov Models and Selected Applications in Speech Recognition, Proceedings of the IEEE
6. Cortes & Vapnik (1995), Support-Vector Networks, Machine Learning
7. Aizerman, Braverman & Rozonoer (1964), Theoretical Foundations of the Potential Function Method in Pattern Recognition Learning
8. Rumelhart, Hinton & Williams (1986), Learning Representations by Back-Propagating Errors, Nature
9. Makridakis, Spiliotis & Assimakopoulos (2018), The M4 Competition: Results, Findings, Conclusion and Way Forward, IJF
10. Makridakis, Spiliotis & Assimakopoulos (2020), The M4 Competition: 100,000 Time Series and 61 Forecasting Methods, IJF
11. Smyl va boshqalar (2018), M4 Forecasting Competition: Introducing a New Hybrid ES-RNN Model, Uber Engineering Blog
12. Dorkenwald va boshqalar (2024), Neuronal Wiring Diagram of an Adult Brain, Nature
13. Balasubramanian (2021), Brain Power, PNAS

## Litsenziya

- Matn: [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/deed.en)
- Qahramonlar (Doktor · yordamchi Haru · meva pashshasi tadqiqotchisi · AbaBot · stajyor Sia · stajyor Moa · sir X1~X3) nomi, tavsifi va rasmlari muallif Ahn Sangsunga tegishli va ruxsatsiz ishlatib bo‘lmaydi.

## Yaratish vositalari

- Tushuntirish boshqaruv paneli: [ahnboat_lab_explainer](https://github.com/adminmrobo/ahnboat_lab_explainer) (ai-lab-explainer, qahramon to‘plami 1.4)
- Qahramon rasmlari: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (86d04ac)

---

<a id="en"></a>

# Time-Series Trilogy — ARIMA and LSTM

Is a 14-day lookback the same thing as a 14-day window? A lab explainer dashboard in 3 parts and 21 pages, from how many days to look back to hidden states, higher dimensions and the irony of the name "neural".

Only the **Korean edition** is available right now. The series was fully rewritten on 2026-11-11 with the latest lab skill; the earlier translated editions were taken down and will be rebuilt after the Korean edition is reviewed. Start here: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.uz.html).

Characters: Professor, Assistant (Haru), Fruit Fly Researcher, AbaBot, intern Sia (duel referee), intern Moa (audience, guide) and three unrevealed silhouettes X1–X3 (audience). Text: CC BY-NC 4.0. Character names, settings and artwork © Ahn Sangsun; not to be used without permission.

---

<a id="zh"></a>

# 时间序列三部曲 — ARIMA 与 LSTM

回看 14 天的 lookback 和 14 天的 window 是一回事吗？这是一套分 3 部、共 21 页的研究室讲解仪表板。

目前只有**韩语版**。本系列已于 2026-11-11 用最新的研究室技能全面重写，原有外语版已下架，韩语版审阅完成后会重新制作。入口：[00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.uz.html)。

登场人物：博士、助手（Haru）、果蝇研究员、算盘宝、实习生 西娅（对决裁判）、实习生 茉雅（观众席·引导），以及未公开的剪影 X1~X3（观众）。文字：CC BY-NC 4.0。角色名称、设定和图画的著作权属于 Ahn Sangsun，未经许可不得使用。

---

<a id="ja"></a>

# 時系列三部作 — ARIMA と LSTM

14日の lookback と 14日の window は同じものでしょうか。3部21ページでたどる研究室の解説ダッシュボードです。

現在は**韓国語版のみ**です。2026-11-11 に最新の研究室スキルで全面的に書き直し、以前の外国語版は取り下げました。韓国語版の確認が終わってから作り直します。入口：[00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.uz.html)。

登場人物：博士、助手（Haru）、ショウジョウバエ研究員、アバボット、インターンのシア（対決の審判）、インターンのモア（観客席・案内）、未公開のシルエット X1〜X3（観客）。文章：CC BY-NC 4.0。キャラクターの名前・設定・絵の著作権は Ahn Sangsun にあり、許可なく使うことはできません。

---

<a id="uz"></a>

# Vaqt qatorlari trilogiyasi — ARIMA va LSTM

14 kunlik lookback bilan 14 kunlik window bir narsami? 3 qism, 21 sahifadan iborat laboratoriya tushuntirish paneli.

Hozircha faqat **koreyscha nusxa** mavjud. Seriya 2026-11-11 da eng yangi laboratoriya koʻnikmasi bilan toʻliq qayta yozildi; avvalgi tarjimalar olib tashlandi va koreyscha nusxa koʻrib chiqilgach qayta tayyorlanadi. Boshlash: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.uz.html).

Qahramonlar: Professor, Yordamchi (Haru), Meva pashshasi tadqiqotchi, AbaBot, stajyor Sia (bellashuv hakami), stajyor Moa (tomoshabinlar, yoʻl koʻrsatuvchi) va oshkor qilinmagan uchta siluet X1–X3 (tomoshabinlar). Matn: CC BY-NC 4.0. Qahramonlar nomlari, tavsiflari va rasmlariga mualliflik huquqi Ahn Sangsunga tegishli; ruxsatsiz foydalanish mumkin emas.

---

<a id="ru"></a>

# Трилогия о временных рядах — ARIMA и LSTM

Ретроспектива (lookback) в 14 дней и окно (window) в 14 дней — это одно и то же? Учебная панель лаборатории из 3 частей и 21 страницы.

Сейчас доступна только **корейская версия**. 2026-11-11 серия полностью переписана по новейшему навыку лаборатории; прежние переводы сняты и будут сделаны заново после проверки корейской версии. Начать: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.uz.html).

Персонажи: Профессор, Ассистент (Хару), Исследователь Дрозофила, АбаБот, стажёр Сия (судья поединка), стажёр Моа (зрители, гид) и три нераскрытых силуэта X1–X3 (зрители). Текст: CC BY-NC 4.0. Имена, описания и рисунки персонажей принадлежат правообладателю Ahn Sangsun; использование без разрешения запрещено.

---

<a id="vi"></a>

# Bộ ba chuỗi thời gian — ARIMA và LSTM

Lookback 14 ngày và window 14 ngày có phải là một? Bảng điều khiển giải thích của phòng thí nghiệm gồm 3 phần, 21 trang.

Hiện chỉ có **bản tiếng Hàn**. Ngày 2026-11-11 bộ bài đã được viết lại toàn bộ theo kỹ năng phòng thí nghiệm mới nhất; các bản dịch cũ đã được gỡ xuống và sẽ được làm lại sau khi bản tiếng Hàn được duyệt. Bắt đầu: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.uz.html).

Nhân vật: Giáo sư, Trợ lý (Haru), Nhà nghiên cứu Ruồi giấm, AbaBot, thực tập sinh Sia (trọng tài cuộc đấu), thực tập sinh Moa (khán đài, hướng dẫn) và ba bóng đen chưa công bố X1–X3 (khán giả). Văn bản: CC BY-NC 4.0. Tên, thiết lập và hình vẽ các nhân vật thuộc quyền tác giả của Ahn Sangsun; không được sử dụng khi chưa được phép.

---

<a id="ru"></a>

![Обложка трилогии о временных рядах](assets/img/cover_index.webp)

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Трилогия о временных рядах — ARIMA и LSTM

Lookback 14 дней и window 14 дней — одно и то же? На одном и том же окне ARIMA ищет взвешенное среднее, а LSTM — комбинацию. От вопроса «сколько дней назад оглянуться» до скрытых состояний, многомерности и иронии слова «нейронный» — панель исследовательской лаборатории на 21 странице в трёх частях.

- Сайт: https://adminmrobo.github.io/timeseries-trilogy/00_answers.ru.html
- Оглавление: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.ru.html) · Ответы на квизы: [00_answers.html](https://adminmrobo.github.io/timeseries-trilogy/00_answers.ru.html)
- Автор: Ahn Sangsun (генеральный директор M-Robo) · создано с помощью ИИ

## Языки

Сейчас доступна **только корейская версия**. С переработкой лабораторным навыком от 2026-11-11 прежние иноязычные версии (английская, китайская, японская, узбекская, русская, вьетнамская) сняты; будут созданы заново после проверки корейского текста.

<!-- i18n:langtable -->
| Языки | Имя файла | Открыть |
|---|---|---|
| 한국어 | `00_index.html` | [Открыть](https://adminmrobo.github.io/timeseries-trilogy/00_index.html) |
<!-- /i18n:langtable -->

## Чему учит

| Часть | Тема | стр. | Итоги поединков (MAE валидации, тыс. вон) |
|---|---|---|---|
| Часть 1 | Сколько дней оглянуться — lookback и window, разделение на обучение/валидацию/тест, AR(14) шаг за шагом, одним разом против скользящего, три игрока 7·14·30, число обучающих примеров | 1-1 ~ 1-7 | AR(14) 3.16 против AR(30) 2.74 → победа Бота |
| Часть 2 | Одно окно, разные идеи — счётный и читательский подход, ворота LSTM, взвешенная сумма против нелинейной комбинации, плоская и изогнутая поверхность, обучение представлений, инженерия признаков | 2-1 ~ 2-7 | AR 2.89 против LSTM 0.82 → победа Бота |
| Часть 3 | Скрытые состояния, многомерность и ирония слова «нейронный» — HMM и LSTM, трюк ядра, сначала базовая линия, выразительность и поиск, переобучение и сдержанность, коннектом | 3-1 ~ 3-7 | AR 3.08 против LSTM 2.97 → ничья (разрыв в пределах 5%) |

В конце части 3 запечатанный тест за 50 дней открывается один раз (LSTM 2.06, AR(30) 2.37). Вердикт по заранее установленному правилу (по валидации) не меняется.

## Что есть на страницах

- На каждой странице: заметки разговора с сохранением исходных реплик, расчёты, которые можно запустить прямо на странице (подгонка AR, скользящий прогноз, маленькие LSTM и MLP), всплывающие подсказки терминов, квизы для проверки (всего 178 вопросов)
- В конце каждой части — поединок: ассистентка-стажёрка Сия держит флажок судьи, а стажёрка Моа и кто-то из зрителей наблюдают
- Указатель знаний: 799 понятий, 1 126 связей (всего по 21 странице) · Пакет онтологии и библиографии: JSON-LD, Turtle, CSV, CSL-JSON, BibTeX, RIS
- В каждой части — код на Python (numpy, statsmodels, PyTorch), который повторяет числа со страницы
- Данные ряда продаж — учебная модель, а не реальные данные.

## Персонажи

| Название | Роль |
|---|---|
| Доктор | Объяснения и вердикты. Вердикт выносится по цифрам |
| Ассистент (Хару) | Ведёт опыты и объявляет цифры. Вердикты не выносит |
| Исследователь-дрозофила | Тот, кто сомневается. Смотрит сначала на базовую линию и валидацию |
| АбаБот | Тот, кто уверен. Ставит на высокую цифру |
| Стажёрка Сия | Судья поединка. Даёт старт и поднимает флажок с вердиктом |
| Стажёрка Моа | Поддерживает зрителей и ведёт их. По окончании поединка предлагает чай |
| Секрет X1·X2·X3 | Кто-то из зрителей (силуэт). Появляется по кнопке «Посмотреть секретных гостей» в оглавлении |

## Состав файлов

| Файлы | Содержание |
|---|---|
| `index.html` | Первый экран (переход к оглавлению) |
| `00_index.html` | Оглавление, список рядов продаж, правила поединка, набор для ведущего, персонажи |
| `00_answers.html` | Квизы: 178 вопросов с ответами и разбором (для печати) |
| `1_1_…html` ~ `3_7_…html` | Текст на 21 странице (один файл со всеми картинками) |
| `cover_manifest.json` | Обложки, онтология и статус переводов (для панели статуса) |
| `docs/` | Спецификация изображений по страницам, указания по обложке (`COVER_PROMPTS_timeseries.md`), указания по заголовку оглавления и миниатюрам (`THUMB_PROMPTS_timeseries.md`), записи индекса знаний |
| `assets/img/` | 4 обложки (оглавление и части 1–3, WebP 1600·960), фон заголовка оглавления, 21 миниатюра, превью для соцсетей, исходные PNG в `src/` |

Картинки созданы в Genspark (2026-11-11).

## Литература

1. Box & Jenkins (1970), Time Series Analysis: Forecasting and Control
2. Hyndman & Athanasopoulos (2021), Forecasting: Principles and Practice (3rd ed.)
3. Hochreiter & Schmidhuber (1997), Long Short-Term Memory, Neural Computation
4. Gers, Schmidhuber & Cummins (2000), Learning to Forget: Continual Prediction with LSTM, Neural Computation
5. Rabiner (1989), A Tutorial on Hidden Markov Models and Selected Applications in Speech Recognition, Proceedings of the IEEE
6. Cortes & Vapnik (1995), Support-Vector Networks, Machine Learning
7. Aizerman, Braverman & Rozonoer (1964), Theoretical Foundations of the Potential Function Method in Pattern Recognition Learning
8. Rumelhart, Hinton & Williams (1986), Learning Representations by Back-Propagating Errors, Nature
9. Makridakis, Spiliotis & Assimakopoulos (2018), The M4 Competition: Results, Findings, Conclusion and Way Forward, IJF
10. Makridakis, Spiliotis & Assimakopoulos (2020), The M4 Competition: 100,000 Time Series and 61 Forecasting Methods, IJF
11. Smyl et al. (2018), M4 Forecasting Competition: Introducing a New Hybrid ES-RNN Model, Uber Engineering Blog
12. Dorkenwald et al. (2024), Neuronal Wiring Diagram of an Adult Brain, Nature
13. Balasubramanian (2021), Brain Power, PNAS

## Лицензия

- Текст: [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/deed.en)
- Персонажи (Доктор · ассистент Хару · Исследователь-дрозофила · АбаБот · стажёрка Сия · стажёрка Моа · секретные X1–X3): имена, описания и изображения принадлежат автору Ahn Sangsun и не могут использоваться без разрешения.

## Инструменты

- Панель объяснений: [ahnboat_lab_explainer](https://github.com/adminmrobo/ahnboat_lab_explainer) (ai-lab-explainer, пакет персонажей 1.4)
- Изображения персонажей: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (86d04ac)

---

<a id="en"></a>

# Time-Series Trilogy — ARIMA and LSTM

Is a 14-day lookback the same thing as a 14-day window? A lab explainer dashboard in 3 parts and 21 pages, from how many days to look back to hidden states, higher dimensions and the irony of the name "neural".

Only the **Korean edition** is available right now. The series was fully rewritten on 2026-11-11 with the latest lab skill; the earlier translated editions were taken down and will be rebuilt after the Korean edition is reviewed. Start here: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.ru.html).

Characters: Professor, Assistant (Haru), Fruit Fly Researcher, AbaBot, intern Sia (duel referee), intern Moa (audience, guide) and three unrevealed silhouettes X1–X3 (audience). Text: CC BY-NC 4.0. Character names, settings and artwork © Ahn Sangsun; not to be used without permission.

---

<a id="zh"></a>

# 时间序列三部曲 — ARIMA 与 LSTM

回看 14 天的 lookback 和 14 天的 window 是一回事吗？这是一套分 3 部、共 21 页的研究室讲解仪表板。

目前只有**韩语版**。本系列已于 2026-11-11 用最新的研究室技能全面重写，原有外语版已下架，韩语版审阅完成后会重新制作。入口：[00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.ru.html)。

登场人物：博士、助手（Haru）、果蝇研究员、算盘宝、实习生 西娅（对决裁判）、实习生 茉雅（观众席·引导），以及未公开的剪影 X1~X3（观众）。文字：CC BY-NC 4.0。角色名称、设定和图画的著作权属于 Ahn Sangsun，未经许可不得使用。

---

<a id="ja"></a>

# 時系列三部作 — ARIMA と LSTM

14日の lookback と 14日の window は同じものでしょうか。3部21ページでたどる研究室の解説ダッシュボードです。

現在は**韓国語版のみ**です。2026-11-11 に最新の研究室スキルで全面的に書き直し、以前の外国語版は取り下げました。韓国語版の確認が終わってから作り直します。入口：[00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.ru.html)。

登場人物：博士、助手（Haru）、ショウジョウバエ研究員、アバボット、インターンのシア（対決の審判）、インターンのモア（観客席・案内）、未公開のシルエット X1〜X3（観客）。文章：CC BY-NC 4.0。キャラクターの名前・設定・絵の著作権は Ahn Sangsun にあり、許可なく使うことはできません。

---

<a id="uz"></a>

# Vaqt qatorlari trilogiyasi — ARIMA va LSTM

14 kunlik lookback bilan 14 kunlik window bir narsami? 3 qism, 21 sahifadan iborat laboratoriya tushuntirish paneli.

Hozircha faqat **koreyscha nusxa** mavjud. Seriya 2026-11-11 da eng yangi laboratoriya koʻnikmasi bilan toʻliq qayta yozildi; avvalgi tarjimalar olib tashlandi va koreyscha nusxa koʻrib chiqilgach qayta tayyorlanadi. Boshlash: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.ru.html).

Qahramonlar: Professor, Yordamchi (Haru), Meva pashshasi tadqiqotchi, AbaBot, stajyor Sia (bellashuv hakami), stajyor Moa (tomoshabinlar, yoʻl koʻrsatuvchi) va oshkor qilinmagan uchta siluet X1–X3 (tomoshabinlar). Matn: CC BY-NC 4.0. Qahramonlar nomlari, tavsiflari va rasmlariga mualliflik huquqi Ahn Sangsunga tegishli; ruxsatsiz foydalanish mumkin emas.

---

<a id="ru"></a>

# Трилогия о временных рядах — ARIMA и LSTM

Ретроспектива (lookback) в 14 дней и окно (window) в 14 дней — это одно и то же? Учебная панель лаборатории из 3 частей и 21 страницы.

Сейчас доступна только **корейская версия**. 2026-11-11 серия полностью переписана по новейшему навыку лаборатории; прежние переводы сняты и будут сделаны заново после проверки корейской версии. Начать: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.ru.html).

Персонажи: Профессор, Ассистент (Хару), Исследователь Дрозофила, АбаБот, стажёр Сия (судья поединка), стажёр Моа (зрители, гид) и три нераскрытых силуэта X1–X3 (зрители). Текст: CC BY-NC 4.0. Имена, описания и рисунки персонажей принадлежат правообладателю Ahn Sangsun; использование без разрешения запрещено.

---

<a id="vi"></a>

# Bộ ba chuỗi thời gian — ARIMA và LSTM

Lookback 14 ngày và window 14 ngày có phải là một? Bảng điều khiển giải thích của phòng thí nghiệm gồm 3 phần, 21 trang.

Hiện chỉ có **bản tiếng Hàn**. Ngày 2026-11-11 bộ bài đã được viết lại toàn bộ theo kỹ năng phòng thí nghiệm mới nhất; các bản dịch cũ đã được gỡ xuống và sẽ được làm lại sau khi bản tiếng Hàn được duyệt. Bắt đầu: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.ru.html).

Nhân vật: Giáo sư, Trợ lý (Haru), Nhà nghiên cứu Ruồi giấm, AbaBot, thực tập sinh Sia (trọng tài cuộc đấu), thực tập sinh Moa (khán đài, hướng dẫn) và ba bóng đen chưa công bố X1–X3 (khán giả). Văn bản: CC BY-NC 4.0. Tên, thiết lập và hình vẽ các nhân vật thuộc quyền tác giả của Ahn Sangsun; không được sử dụng khi chưa được phép.

---

<a id="vi"></a>

![Bìa bộ ba chuỗi thời gian](assets/img/cover_index.webp)

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Bộ ba chuỗi thời gian — ARIMA và LSTM

Lookback 14 ngày và cửa sổ 14 ngày có phải là một? Trên cùng một cửa sổ, ARIMA tìm trung bình có trọng số còn LSTM tìm cách kết hợp. Từ việc chọn xem bao nhiêu ngày quay lại, qua trạng thái ẩn, không gian chiều cao, cho đến cái nghịch lý của cái tên "thần kinh", đây là bảng điều khiển giải thích của phòng nghiên cứu theo 21 trang Phần 3.

- Trang web: https://adminmrobo.github.io/timeseries-trilogy/00_answers.vi.html
- Mục lục: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.vi.html) · Đáp án quiz: [00_answers.html](https://adminmrobo.github.io/timeseries-trilogy/00_answers.vi.html)
- Bài viết · Ahn Sangsun (Giám đốc điều hành M-Robo) · Có sự hỗ trợ của AI

## Ngôn ngữ

Hiện chỉ có **bản tiếng Hàn**. Ngày 2026-11-11, khi viết lại toàn bộ theo kỹ năng mới nhất của phòng nghiên cứu, các bản ngoại ngữ cũ (tiếng Anh, Trung, Nhật, Uzbek, Nga, Việt) đã được gỡ xuống; sẽ làm lại khi bản tiếng Hàn được duyệt xong.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `00_index.html` | [Xem ngay](https://adminmrobo.github.io/timeseries-trilogy/00_index.html) |
<!-- /i18n:langtable -->

## Sẽ học được gì

| Phần | Chủ đề | Trang | Kết quả trận đấu (MAE kiểm định, vạn won) |
|---|---|---|---|
| Phần 1 | Cần quay lại bao nhiêu ngày — lookback·cửa sổ, chia huấn luyện·kiểm định·kiểm tra, AR(14) từng bước, một lần vs trượt dần, ba tuyển thủ 7·14·30, số mẫu huấn luyện | 1-1 ~ 1-7 | AR(14) 3,16 vs AR(30) 2,74 → AbaBot thắng |
| Phần 2 | Cùng một cửa sổ, khác cách nghĩ — kiểu máy tính vs kiểu đọc hiểu, cổng LSTM, kết hợp có trọng số vs phi tuyến, mặt phẳng vs mặt cong, học biểu diễn, kỹ thuật đặc trưng | 2-1 ~ 2-7 | AR 2,89 vs LSTM 0,82 → AbaBot thắng |
| Phần 3 | Trạng thái ẩn, không gian cao chiều, và nghịch lý của cái tên "thần kinh" — HMM và LSTM, thủ thuật nhân, đường cơ sở trước, biểu đạt và thăm dò, quá khớp và tiết chế, connectome | 3-1 ~ 3-7 | AR 3,08 vs LSTM 2,97 → hòa (chênh lệch trong 5%) |

Ở cuối Phần 3, bài kiểm tra 50 ngày đã niêm phong sẽ được mở đúng một lần (LSTM 2,06, AR(30) 2,37). Phán quyết không thay đổi theo quy tắc đặt trước (tiêu chí kiểm định).

## Những gì có trong trang

- Mỗi trang: ghi chú hội thoại giữ lại lời thoại gốc, phép tính chạy trực tiếp trong trang (khớp AR, dự đoán trượt, LSTM·MLP nhỏ), bong bóng giải thích thuật ngữ, quiz kiểm tra (tổng 178 câu)
- Mỗi phần kết thúc bằng một trận đấu: thực tập sinh Sia cầm cờ trọng tài, thực tập sinh Moa và những người trên khán đài theo dõi
- Chỉ mục tri thức: 799 khái niệm, 1.126 quan hệ (tổng 21 trang) · Gói bản thể học·thư mục: JSON-LD, Turtle, CSV, CSL-JSON, BibTeX, RIS
- Mỗi phần có mã Python (numpy·statsmodels·PyTorch) — tái tạo đúng các con số trên trang
- Dữ liệu chuỗi doanh thu là mô hình minh họa, không phải dữ liệu thực.

## Nhân vật

| Tên | Vai trò |
|---|---|
| Tiến sĩ | Giải thích và phán quyết. Phán quyết theo con số |
| Trợ lý (Haru) | Tiến hành thí nghiệm và công bố số liệu. Không phán quyết |
| Nhà nghiên cứu Ruồi giấm | Bên hoài nghi. Luôn xem đường cơ sở và kiểm định trước |
| AbaBot | Bên tự tin. Đặt cược vào con số cao |
| Thực tập sinh Sia | Trọng tài trận đấu. Cầm cờ ra hiệu bắt đầu và xác nhận phán quyết |
| Thực tập sinh Moa | Cổ vũ và hướng dẫn trên khán đài. Sau trận mời trà |
| Bí mật X1·X2·X3 | Ai đó trên khán đài (bóng đen). Phải bấm nút "Xem thành viên bí mật" ở mục lục mới thấy |

## Cấu trúc tệp

| Tệp | Nội dung |
|---|---|
| `index.html` | Trang đầu (chuyển sang mục lục) |
| `00_index.html` | Mục lục, danh sách chuỗi doanh thu, quy tắc trận đấu, bộ công cụ giảng viên, nhân vật |
| `00_answers.html` | Đáp án quiz 178 câu (bản in) |
| `1_1_…html` ~ `3_7_…html` | Nội dung chính 21 trang (tệp đơn chứa toàn bộ hình ảnh) |
| `cover_manifest.json` | Bìa·gói ontology·danh sách trạng thái dịch (cho bảng trạng thái) |
| `docs/` | Đặc tả hình ảnh từng trang, chỉ dẫn bìa (`COVER_PROMPTS_timeseries.md`), chỉ dẫn đầu mục lục và ảnh thu nhỏ (`THUMB_PROMPTS_timeseries.md`), mục đăng ký chỉ mục tri thức |
| `assets/img/` | 4 ảnh bìa (mục lục, Phần 1~3, WebP 1600·960), nền đầu mục lục, 21 ảnh thu nhỏ, ảnh xem trước chia sẻ, bản PNG gốc trong `src/` |

Hình ảnh được tạo bằng Genspark (2026-11-11).

## Tài liệu tham khảo

1. Box & Jenkins (1970), Time Series Analysis: Forecasting and Control
2. Hyndman & Athanasopoulos (2021), Forecasting: Principles and Practice (3rd ed.)
3. Hochreiter & Schmidhuber (1997), Long Short-Term Memory, Neural Computation
4. Gers, Schmidhuber & Cummins (2000), Learning to Forget: Continual Prediction with LSTM, Neural Computation
5. Rabiner (1989), A Tutorial on Hidden Markov Models and Selected Applications in Speech Recognition, Proceedings of the IEEE
6. Cortes & Vapnik (1995), Support-Vector Networks, Machine Learning
7. Aizerman, Braverman & Rozonoer (1964), Theoretical Foundations of the Potential Function Method in Pattern Recognition Learning
8. Rumelhart, Hinton & Williams (1986), Learning Representations by Back-Propagating Errors, Nature
9. Makridakis, Spiliotis & Assimakopoulos (2018), The M4 Competition: Results, Findings, Conclusion and Way Forward, IJF
10. Makridakis, Spiliotis & Assimakopoulos (2020), The M4 Competition: 100,000 Time Series and 61 Forecasting Methods, IJF
11. Smyl et al. (2018), M4 Forecasting Competition: Introducing a New Hybrid ES-RNN Model, Uber Engineering Blog
12. Dorkenwald et al. (2024), Neuronal Wiring Diagram of an Adult Brain, Nature
13. Balasubramanian (2021), Brain Power, PNAS

## Giấy phép

- Bài viết: [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/deed.en)
- Nhân vật (Tiến sĩ · Trợ lý Haru · Nhà nghiên cứu Ruồi giấm · AbaBot · Thực tập sinh Sia · Thực tập sinh Moa · Bí mật X1~X3) thuộc quyền của tác giả Ahn Sangsun về tên gọi, thiết lập và hình vẽ; không được sử dụng khi chưa có sự cho phép.

## Công cụ đã dùng

- Bảng điều khiển giải thích: [ahnboat_lab_explainer](https://github.com/adminmrobo/ahnboat_lab_explainer) (ai-lab-explainer, bộ nhân vật 1.4)
- Hình nhân vật: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (86d04ac)

---

<a id="en"></a>

# Time-Series Trilogy — ARIMA and LSTM

Is a 14-day lookback the same thing as a 14-day window? A lab explainer dashboard in 3 parts and 21 pages, from how many days to look back to hidden states, higher dimensions and the irony of the name "neural".

Only the **Korean edition** is available right now. The series was fully rewritten on 2026-11-11 with the latest lab skill; the earlier translated editions were taken down and will be rebuilt after the Korean edition is reviewed. Start here: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.vi.html).

Characters: Professor, Assistant (Haru), Fruit Fly Researcher, AbaBot, intern Sia (duel referee), intern Moa (audience, guide) and three unrevealed silhouettes X1–X3 (audience). Text: CC BY-NC 4.0. Character names, settings and artwork © Ahn Sangsun; not to be used without permission.

---

<a id="zh"></a>

# 时间序列三部曲 — ARIMA 与 LSTM

回看 14 天的 lookback 和 14 天的 window 是一回事吗？这是一套分 3 部、共 21 页的研究室讲解仪表板。

目前只有**韩语版**。本系列已于 2026-11-11 用最新的研究室技能全面重写，原有外语版已下架，韩语版审阅完成后会重新制作。入口：[00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.vi.html)。

登场人物：博士、助手（Haru）、果蝇研究员、算盘宝、实习生 西娅（对决裁判）、实习生 茉雅（观众席·引导），以及未公开的剪影 X1~X3（观众）。文字：CC BY-NC 4.0。角色名称、设定和图画的著作权属于 Ahn Sangsun，未经许可不得使用。

---

<a id="ja"></a>

# 時系列三部作 — ARIMA と LSTM

14日の lookback と 14日の window は同じものでしょうか。3部21ページでたどる研究室の解説ダッシュボードです。

現在は**韓国語版のみ**です。2026-11-11 に最新の研究室スキルで全面的に書き直し、以前の外国語版は取り下げました。韓国語版の確認が終わってから作り直します。入口：[00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.vi.html)。

登場人物：博士、助手（Haru）、ショウジョウバエ研究員、アバボット、インターンのシア（対決の審判）、インターンのモア（観客席・案内）、未公開のシルエット X1〜X3（観客）。文章：CC BY-NC 4.0。キャラクターの名前・設定・絵の著作権は Ahn Sangsun にあり、許可なく使うことはできません。

---

<a id="uz"></a>

# Vaqt qatorlari trilogiyasi — ARIMA va LSTM

14 kunlik lookback bilan 14 kunlik window bir narsami? 3 qism, 21 sahifadan iborat laboratoriya tushuntirish paneli.

Hozircha faqat **koreyscha nusxa** mavjud. Seriya 2026-11-11 da eng yangi laboratoriya koʻnikmasi bilan toʻliq qayta yozildi; avvalgi tarjimalar olib tashlandi va koreyscha nusxa koʻrib chiqilgach qayta tayyorlanadi. Boshlash: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.vi.html).

Qahramonlar: Professor, Yordamchi (Haru), Meva pashshasi tadqiqotchi, AbaBot, stajyor Sia (bellashuv hakami), stajyor Moa (tomoshabinlar, yoʻl koʻrsatuvchi) va oshkor qilinmagan uchta siluet X1–X3 (tomoshabinlar). Matn: CC BY-NC 4.0. Qahramonlar nomlari, tavsiflari va rasmlariga mualliflik huquqi Ahn Sangsunga tegishli; ruxsatsiz foydalanish mumkin emas.

---

<a id="ru"></a>

# Трилогия о временных рядах — ARIMA и LSTM

Ретроспектива (lookback) в 14 дней и окно (window) в 14 дней — это одно и то же? Учебная панель лаборатории из 3 частей и 21 страницы.

Сейчас доступна только **корейская версия**. 2026-11-11 серия полностью переписана по новейшему навыку лаборатории; прежние переводы сняты и будут сделаны заново после проверки корейской версии. Начать: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.vi.html).

Персонажи: Профессор, Ассистент (Хару), Исследователь Дрозофила, АбаБот, стажёр Сия (судья поединка), стажёр Моа (зрители, гид) и три нераскрытых силуэта X1–X3 (зрители). Текст: CC BY-NC 4.0. Имена, описания и рисунки персонажей принадлежат правообладателю Ahn Sangsun; использование без разрешения запрещено.

---

<a id="vi"></a>

# Bộ ba chuỗi thời gian — ARIMA và LSTM

Lookback 14 ngày và window 14 ngày có phải là một? Bảng điều khiển giải thích của phòng thí nghiệm gồm 3 phần, 21 trang.

Hiện chỉ có **bản tiếng Hàn**. Ngày 2026-11-11 bộ bài đã được viết lại toàn bộ theo kỹ năng phòng thí nghiệm mới nhất; các bản dịch cũ đã được gỡ xuống và sẽ được làm lại sau khi bản tiếng Hàn được duyệt. Bắt đầu: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.vi.html).

Nhân vật: Giáo sư, Trợ lý (Haru), Nhà nghiên cứu Ruồi giấm, AbaBot, thực tập sinh Sia (trọng tài cuộc đấu), thực tập sinh Moa (khán đài, hướng dẫn) và ba bóng đen chưa công bố X1–X3 (khán giả). Văn bản: CC BY-NC 4.0. Tên, thiết lập và hình vẽ các nhân vật thuộc quyền tác giả của Ahn Sangsun; không được sử dụng khi chưa được phép.

---

<a id="zh"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

![时间序列三部曲封面](assets/img/cover_index.webp)

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# 时间序列三部曲 —— ARIMA 与 LSTM

lookback 14 天和 window 14 天是同一回事吗？同一个窗口里，ARIMA 求加权平均，LSTM 寻找组合。从要回看多少天开始，一直讲到隐藏状态、高维，以及“神经”这个名字的讽刺，是一份 21 页第三部分的实验室解说仪表盘。

- 站点：https://adminmrobo.github.io/timeseries-trilogy/00_answers.zh.html
- 目录：[00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.zh.html) · 测验答案汇总：[00_answers.html](https://adminmrobo.github.io/timeseries-trilogy/00_answers.zh.html)
- 文 · 安尚善（M-Robo 公司 CEO）· AI 辅助制作

## 语言

目前**仅提供韩文版**。2026-11-11 用最新实验室技能全面重写，之前的外文版（英、中、日、乌兹别克、俄、越南）已下线，韩文版审阅完成后会重新制作。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `00_index.html` | [直接查看](https://adminmrobo.github.io/timeseries-trilogy/00_index.html) |
<!-- /i18n:langtable -->

## 将学到什么

| 部分 | 主题 | 页 | 对决结果（验证 MAE，万元） |
|---|---|---|---|
| 第 1 部分 | 要回看多少天 —— lookback·window、训练·验证·测试划分、AR(14) 逐步、一次性 vs 滚动、三位选手 7·14·30、训练样本数 | 1-1 ~ 1-7 | AR(14) 3.16 vs AR(30) 2.74 → 算盘宝胜 |
| 第 2 部分 | 同一个窗口，不同的想法 —— 计算器型 vs 阅读型、LSTM 门、加权和 vs 非线性组合、平坦的面 vs 弯曲的面、表示学习、特征工程 | 2-1 ~ 2-7 | AR 2.89 vs LSTM 0.82 → 算盘宝胜 |
| 第 3 部分 | 隐藏状态、高维，以及神经的讽刺 —— HMM 与 LSTM、核技巧、先设基线、表达力与探索、过拟合与节制、连接组 | 3-1 ~ 3-7 | AR 3.08 vs LSTM 2.97 → 平局（差距在 5% 以内） |

在第 3 部分结尾打开一次曾经封存的 50 天测试（LSTM 2.06，AR(30) 2.37）。判定不按结果改，仍遵循事先定好的规则（验证标准）。

## 页面包含的内容

- 每页：保留原始对话的对话笔记、页面内可直接运行的计算（AR 拟合、滚动预测、小型 LSTM·MLP）、术语气泡、确认测验（共 178 题）
- 每部分末页有对决：实习生西娅举着裁判旗，实习生茉雅和观众席上的人们观战
- 知识索引：概念799个，关系1,126条（21页合计） · 本体·文献包：JSON-LD, Turtle, CSV, CSL-JSON, BibTeX, RIS
- 每部分都有 Python 代码（numpy·statsmodels·PyTorch）——能原样重现页面上的数字
- 销售记录数据是为说明而制作的模拟数据，并非真实数据。

## 登场人物

| 名字 | 角色 |
|---|---|
| 博士 | 讲解与判定。判定以数字为准 |
| 助手（Haru） | 实验进行与公布数字。不做判定 |
| 果蝇研究员 | 持怀疑态度。先看基线和验证 |
| 算盘宝 | 充满自信。押注高分数 |
| 实习生西娅 | 对决裁判。发出开始信号与判定确认旗 |
| 实习生茉雅 | 观众席的应援与引导。对决结束后请大家喝茶 |
| 未公开 X1·X2·X3 | 观众席上的某人（剪影）。需点击目录中的“查看未公开家人”按钮才能看到 |

## 文件构成

| 文件 | 内容 |
|---|---|
| `index.html` | 首页（跳转到目录） |
| `00_index.html` | 目录、销售记录列表、对决规则、讲师套件、登场人物 |
| `00_answers.html` | 测验 178 题的答案与解析（打印版） |
| `1_1_…html` ~ `3_7_…html` | 正文 21 页（包含全部图片的单一文件） |
| `cover_manifest.json` | 封面·本体·翻译现状列表（用于现状看板） |
| `docs/` | 各页图片说明书、封面提示词（`COVER_PROMPTS_timeseries.md`）、目录头图与缩略图提示词（`THUMB_PROMPTS_timeseries.md`）、知识索引登记项 |
| `assets/img/` | 封面 4 张（目录·第 1~3 部分，1600·960 WebP）、目录头图背景、缩略图 21 张、分享预览图、`src/` 中保存的原始 PNG |

图片由 Genspark 生成（2026-11-11）。

## 参考文献

1. Box & Jenkins (1970), Time Series Analysis: Forecasting and Control
2. Hyndman & Athanasopoulos (2021), Forecasting: Principles and Practice (3rd ed.)
3. Hochreiter & Schmidhuber (1997), Long Short-Term Memory, Neural Computation
4. Gers, Schmidhuber & Cummins (2000), Learning to Forget: Continual Prediction with LSTM, Neural Computation
5. Rabiner (1989), A Tutorial on Hidden Markov Models and Selected Applications in Speech Recognition, Proceedings of the IEEE
6. Cortes & Vapnik (1995), Support-Vector Networks, Machine Learning
7. Aizerman, Braverman & Rozonoer (1964), Theoretical Foundations of the Potential Function Method in Pattern Recognition Learning
8. Rumelhart, Hinton & Williams (1986), Learning Representations by Back-Propagating Errors, Nature
9. Makridakis, Spiliotis & Assimakopoulos (2018), The M4 Competition: Results, Findings, Conclusion and Way Forward, IJF
10. Makridakis, Spiliotis & Assimakopoulos (2020), The M4 Competition: 100,000 Time Series and 61 Forecasting Methods, IJF
11. Smyl 等 (2018), M4 Forecasting Competition: Introducing a New Hybrid ES-RNN Model, Uber Engineering Blog
12. Dorkenwald 等 (2024), Neuronal Wiring Diagram of an Adult Brain, Nature
13. Balasubramanian (2021), Brain Power, PNAS

## 许可协议

- 文字：[CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/deed.zh-hans)
- 角色（博士 · 助手 Haru · 果蝇研究员 · 算盘宝 · 实习生西娅 · 实习生茉雅 · 未公开 X1~X3）的名字、设定与插图版权归作者安尚善所有，未经许可不得使用。

## 制作工具

- 解说仪表盘：[ahnboat_lab_explainer](https://github.com/adminmrobo/ahnboat_lab_explainer)（ai-lab-explainer，角色包 1.4）
- 角色插图：[fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)（86d04ac）

---

<a id="en"></a>

# Time-Series Trilogy — ARIMA and LSTM

Is a 14-day lookback the same thing as a 14-day window? A lab explainer dashboard in 3 parts and 21 pages, from how many days to look back to hidden states, higher dimensions and the irony of the name "neural".

Only the **Korean edition** is available right now. The series was fully rewritten on 2026-11-11 with the latest lab skill; the earlier translated editions were taken down and will be rebuilt after the Korean edition is reviewed. Start here: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.zh.html).

Characters: Professor, Assistant (Haru), Fruit Fly Researcher, AbaBot, intern Sia (duel referee), intern Moa (audience, guide) and three unrevealed silhouettes X1–X3 (audience). Text: CC BY-NC 4.0. Character names, settings and artwork © Ahn Sangsun; not to be used without permission.

---

<a id="zh"></a>

# 时间序列三部曲 — ARIMA 与 LSTM

回看 14 天的 lookback 和 14 天的 window 是一回事吗？这是一套分 3 部、共 21 页的研究室讲解仪表板。

目前只有**韩语版**。本系列已于 2026-11-11 用最新的研究室技能全面重写，原有外语版已下架，韩语版审阅完成后会重新制作。入口：[00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.zh.html)。

登场人物：博士、助手（Haru）、果蝇研究员、算盘宝、实习生 西娅（对决裁判）、实习生 茉雅（观众席·引导），以及未公开的剪影 X1~X3（观众）。文字：CC BY-NC 4.0。角色名称、设定和图画的著作权属于 Ahn Sangsun，未经许可不得使用。

---

<a id="ja"></a>

# 時系列三部作 — ARIMA と LSTM

14日の lookback と 14日の window は同じものでしょうか。3部21ページでたどる研究室の解説ダッシュボードです。

現在は**韓国語版のみ**です。2026-11-11 に最新の研究室スキルで全面的に書き直し、以前の外国語版は取り下げました。韓国語版の確認が終わってから作り直します。入口：[00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.zh.html)。

登場人物：博士、助手（Haru）、ショウジョウバエ研究員、アバボット、インターンのシア（対決の審判）、インターンのモア（観客席・案内）、未公開のシルエット X1〜X3（観客）。文章：CC BY-NC 4.0。キャラクターの名前・設定・絵の著作権は Ahn Sangsun にあり、許可なく使うことはできません。

---

<a id="uz"></a>

# Vaqt qatorlari trilogiyasi — ARIMA va LSTM

14 kunlik lookback bilan 14 kunlik window bir narsami? 3 qism, 21 sahifadan iborat laboratoriya tushuntirish paneli.

Hozircha faqat **koreyscha nusxa** mavjud. Seriya 2026-11-11 da eng yangi laboratoriya koʻnikmasi bilan toʻliq qayta yozildi; avvalgi tarjimalar olib tashlandi va koreyscha nusxa koʻrib chiqilgach qayta tayyorlanadi. Boshlash: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.zh.html).

Qahramonlar: Professor, Yordamchi (Haru), Meva pashshasi tadqiqotchi, AbaBot, stajyor Sia (bellashuv hakami), stajyor Moa (tomoshabinlar, yoʻl koʻrsatuvchi) va oshkor qilinmagan uchta siluet X1–X3 (tomoshabinlar). Matn: CC BY-NC 4.0. Qahramonlar nomlari, tavsiflari va rasmlariga mualliflik huquqi Ahn Sangsunga tegishli; ruxsatsiz foydalanish mumkin emas.

---

<a id="ru"></a>

# Трилогия о временных рядах — ARIMA и LSTM

Ретроспектива (lookback) в 14 дней и окно (window) в 14 дней — это одно и то же? Учебная панель лаборатории из 3 частей и 21 страницы.

Сейчас доступна только **корейская версия**. 2026-11-11 серия полностью переписана по новейшему навыку лаборатории; прежние переводы сняты и будут сделаны заново после проверки корейской версии. Начать: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.zh.html).

Персонажи: Профессор, Ассистент (Хару), Исследователь Дрозофила, АбаБот, стажёр Сия (судья поединка), стажёр Моа (зрители, гид) и три нераскрытых силуэта X1–X3 (зрители). Текст: CC BY-NC 4.0. Имена, описания и рисунки персонажей принадлежат правообладателю Ahn Sangsun; использование без разрешения запрещено.

---

<a id="vi"></a>

# Bộ ba chuỗi thời gian — ARIMA và LSTM

Lookback 14 ngày và window 14 ngày có phải là một? Bảng điều khiển giải thích của phòng thí nghiệm gồm 3 phần, 21 trang.

Hiện chỉ có **bản tiếng Hàn**. Ngày 2026-11-11 bộ bài đã được viết lại toàn bộ theo kỹ năng phòng thí nghiệm mới nhất; các bản dịch cũ đã được gỡ xuống và sẽ được làm lại sau khi bản tiếng Hàn được duyệt. Bắt đầu: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.zh.html).

Nhân vật: Giáo sư, Trợ lý (Haru), Nhà nghiên cứu Ruồi giấm, AbaBot, thực tập sinh Sia (trọng tài cuộc đấu), thực tập sinh Moa (khán đài, hướng dẫn) và ba bóng đen chưa công bố X1–X3 (khán giả). Văn bản: CC BY-NC 4.0. Tên, thiết lập và hình vẽ các nhân vật thuộc quyền tác giả của Ahn Sangsun; không được sử dụng khi chưa được phép.

---

<a id="en"></a>

![Time Series Trilogy cover](assets/img/cover_index.webp)

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Time Series Trilogy — ARIMA and LSTM

Is lookback 14 days the same as window 14 days? On the same window, ARIMA finds a weighted average while the LSTM finds combinations. Starting from how many past days to look back, through hidden states and high dimensions, to the irony of the name "neural," this is a lab explainer dashboard that follows the 21 pages of Part 3.

- Site: https://adminmrobo.github.io/timeseries-trilogy/00_answers.en.html
- Index: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.en.html) · Quiz answer key: [00_answers.html](https://adminmrobo.github.io/timeseries-trilogy/00_answers.en.html)
- Article · Ahn Sangsun (CEO, M-Robo Inc.) · Drafted with AI assistance

## Language

Only the **Korean edition** exists for now. With the latest lab skill of 2026-11-11 the whole series was rewritten, and the earlier foreign-language editions (English, Chinese, Japanese, Uzbek, Russian, Vietnamese) were taken down. They will be rebuilt after the Korean edition is reviewed.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `00_index.html` | [Open](https://adminmrobo.github.io/timeseries-trilogy/00_index.html) |
<!-- /i18n:langtable -->

## What you will learn

| Part | Topic | Pages | Showdown result (validation MAE, 10,000 won) |
|---|---|---|---|
| Part 1 | How many past days to look back — lookback and window, splitting train/validation/test, AR(14) one step at a time, all at once vs rolling, three contenders 7·14·30, training sample count | 1-1 ~ 1-7 | AR(14) 3.16 vs AR(30) 2.74 → AbaBot wins |
| Part 2 | Same window, different thinking — calculator vs reader, LSTM gates, weighted sum vs nonlinear combination, flat vs curved surface, representation learning, feature engineering | 2-1 ~ 2-7 | AR 2.89 vs LSTM 0.82 → AbaBot wins |
| Part 3 | Hidden states, high dimensions, and the irony of "neural" — HMM and LSTM, the kernel trick, baseline first, expressiveness and search, overfitting and restraint, connectome | 3-1 ~ 3-7 | AR 3.08 vs LSTM 2.97 → tie (gap within 5%) |

At the end of Part 3 the sealed 50-day test is opened once (LSTM 2.06, AR(30) 2.37). The verdict is not changed from the pre-set rule (validation criterion).

## What the pages contain

- Each page: conversation notes that keep the original dialogue, calculations you run right on the page (AR fitting, rolling forecast, small LSTM and MLP), term callouts, check quizzes (178 questions in total)
- Each part ends with a showdown: Intern Sia holds the referee flag, Intern Moa and some people in the gallery watch
- Knowledge index: 799 concepts, 1,126 relations (21 pages total) · Ontology & bibliography package: JSON-LD, Turtle, CSV, CSL-JSON, BibTeX, RIS
- Python code for each part (numpy · statsmodels · PyTorch) — rebuilds the numbers on the pages as they are
- The sales-record data is a model made for explanation and is not real data.

## Characters

| Name | Role |
|---|---|
| Doctor | Explanation and verdicts. Verdicts follow the numbers |
| Assistant (Haru) | Runs the experiments and announces numbers. Does not judge |
| Fruit Fly Researcher | The skeptic. Looks at baselines and validation first |
| AbaBot | The confident one. Bets on high numbers |
| Intern Sia | Showdown referee. Gives the start signal and raises the verdict flag |
| Intern Moa | Gallery cheers and guidance. Offers tea when the showdown ends |
| Secret X1·X2·X3 | Someone in the gallery (silhouette). Appears after pressing the "View secret family" button on the index |

## File layout

| Files | Content |
|---|---|
| `index.html` | Front page (moves to the index) |
| `00_index.html` | Index, sales-record list, showdown rules, lecturer kit, characters |
| `00_answers.html` | Quiz answers with explanations for all 178 questions (for printing) |
| `1_1_…html` ~ `3_7_…html` | Main text, 21 pages (single file with all figures) |
| `cover_manifest.json` | Cover, ontology, translation status list (for the status board) |
| `docs/` | Per-page image specs, cover prompts (`COVER_PROMPTS_timeseries.md`), index head and thumbnail prompts (`THUMB_PROMPTS_timeseries.md`), knowledge-index entries |
| `assets/img/` | Four covers (index, Parts 1–3; 1600·960 WebP), index head background, 21 thumbnails, share preview, and the original PNGs in `src/` |

Images were made with Genspark (2026-11-11).

## References

1. Box & Jenkins (1970), Time Series Analysis: Forecasting and Control
2. Hyndman & Athanasopoulos (2021), Forecasting: Principles and Practice (3rd ed.)
3. Hochreiter & Schmidhuber (1997), Long Short-Term Memory, Neural Computation
4. Gers, Schmidhuber & Cummins (2000), Learning to Forget: Continual Prediction with LSTM, Neural Computation
5. Rabiner (1989), A Tutorial on Hidden Markov Models and Selected Applications in Speech Recognition, Proceedings of the IEEE
6. Cortes & Vapnik (1995), Support-Vector Networks, Machine Learning
7. Aizerman, Braverman & Rozonoer (1964), Theoretical Foundations of the Potential Function Method in Pattern Recognition Learning
8. Rumelhart, Hinton & Williams (1986), Learning Representations by Back-Propagating Errors, Nature
9. Makridakis, Spiliotis & Assimakopoulos (2018), The M4 Competition: Results, Findings, Conclusion and Way Forward, IJF
10. Makridakis, Spiliotis & Assimakopoulos (2020), The M4 Competition: 100,000 Time Series and 61 Forecasting Methods, IJF
11. Smyl et al. (2018), M4 Forecasting Competition: Introducing a New Hybrid ES-RNN Model, Uber Engineering Blog
12. Dorkenwald et al. (2024), Neuronal Wiring Diagram of an Adult Brain, Nature
13. Balasubramanian (2021), Brain Power, PNAS

## License

- Text: [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/deed.zh-hans)
- The names, settings, and artwork of the characters (Doctor · Assistant Haru · Fruit Fly Researcher · AbaBot · Intern Sia · Intern Moa · Secret X1–X3) belong to the author, Ahn Sangsun, and may not be used without permission.

## Tools used

- Explainer dashboard: [ahnboat_lab_explainer](https://github.com/adminmrobo/ahnboat_lab_explainer) (ai-lab-explainer, character pack 1.4)
- Character art: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (86d04ac)

---

<a id="en"></a>

# Time-Series Trilogy — ARIMA and LSTM

Is a 14-day lookback the same thing as a 14-day window? A lab explainer dashboard in 3 parts and 21 pages, from how many days to look back to hidden states, higher dimensions and the irony of the name "neural".

Only the **Korean edition** is available right now. The series was fully rewritten on 2026-11-11 with the latest lab skill; the earlier translated editions were taken down and will be rebuilt after the Korean edition is reviewed. Start here: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.en.html).

Characters: Professor, Assistant (Haru), Fruit Fly Researcher, AbaBot, intern Sia (duel referee), intern Moa (audience, guide) and three unrevealed silhouettes X1–X3 (audience). Text: CC BY-NC 4.0. Character names, settings and artwork © Ahn Sangsun; not to be used without permission.

---

<a id="zh"></a>

# 时间序列三部曲 — ARIMA 与 LSTM

回看 14 天的 lookback 和 14 天的 window 是一回事吗？这是一套分 3 部、共 21 页的研究室讲解仪表板。

目前只有**韩语版**。本系列已于 2026-11-11 用最新的研究室技能全面重写，原有外语版已下架，韩语版审阅完成后会重新制作。入口：[00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.en.html)。

登场人物：博士、助手（Haru）、果蝇研究员、算盘宝、实习生 西娅（对决裁判）、实习生 茉雅（观众席·引导），以及未公开的剪影 X1~X3（观众）。文字：CC BY-NC 4.0。角色名称、设定和图画的著作权属于 Ahn Sangsun，未经许可不得使用。

---

<a id="ja"></a>

# 時系列三部作 — ARIMA と LSTM

14日の lookback と 14日の window は同じものでしょうか。3部21ページでたどる研究室の解説ダッシュボードです。

現在は**韓国語版のみ**です。2026-11-11 に最新の研究室スキルで全面的に書き直し、以前の外国語版は取り下げました。韓国語版の確認が終わってから作り直します。入口：[00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.en.html)。

登場人物：博士、助手（Haru）、ショウジョウバエ研究員、アバボット、インターンのシア（対決の審判）、インターンのモア（観客席・案内）、未公開のシルエット X1〜X3（観客）。文章：CC BY-NC 4.0。キャラクターの名前・設定・絵の著作権は Ahn Sangsun にあり、許可なく使うことはできません。

---

<a id="uz"></a>

# Vaqt qatorlari trilogiyasi — ARIMA va LSTM

14 kunlik lookback bilan 14 kunlik window bir narsami? 3 qism, 21 sahifadan iborat laboratoriya tushuntirish paneli.

Hozircha faqat **koreyscha nusxa** mavjud. Seriya 2026-11-11 da eng yangi laboratoriya koʻnikmasi bilan toʻliq qayta yozildi; avvalgi tarjimalar olib tashlandi va koreyscha nusxa koʻrib chiqilgach qayta tayyorlanadi. Boshlash: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.en.html).

Qahramonlar: Professor, Yordamchi (Haru), Meva pashshasi tadqiqotchi, AbaBot, stajyor Sia (bellashuv hakami), stajyor Moa (tomoshabinlar, yoʻl koʻrsatuvchi) va oshkor qilinmagan uchta siluet X1–X3 (tomoshabinlar). Matn: CC BY-NC 4.0. Qahramonlar nomlari, tavsiflari va rasmlariga mualliflik huquqi Ahn Sangsunga tegishli; ruxsatsiz foydalanish mumkin emas.

---

<a id="ru"></a>

# Трилогия о временных рядах — ARIMA и LSTM

Ретроспектива (lookback) в 14 дней и окно (window) в 14 дней — это одно и то же? Учебная панель лаборатории из 3 частей и 21 страницы.

Сейчас доступна только **корейская версия**. 2026-11-11 серия полностью переписана по новейшему навыку лаборатории; прежние переводы сняты и будут сделаны заново после проверки корейской версии. Начать: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.en.html).

Персонажи: Профессор, Ассистент (Хару), Исследователь Дрозофила, АбаБот, стажёр Сия (судья поединка), стажёр Моа (зрители, гид) и три нераскрытых силуэта X1–X3 (зрители). Текст: CC BY-NC 4.0. Имена, описания и рисунки персонажей принадлежат правообладателю Ahn Sangsun; использование без разрешения запрещено.

---

<a id="vi"></a>

# Bộ ba chuỗi thời gian — ARIMA và LSTM

Lookback 14 ngày và window 14 ngày có phải là một? Bảng điều khiển giải thích của phòng thí nghiệm gồm 3 phần, 21 trang.

Hiện chỉ có **bản tiếng Hàn**. Ngày 2026-11-11 bộ bài đã được viết lại toàn bộ theo kỹ năng phòng thí nghiệm mới nhất; các bản dịch cũ đã được gỡ xuống và sẽ được làm lại sau khi bản tiếng Hàn được duyệt. Bắt đầu: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.en.html).

Nhân vật: Giáo sư, Trợ lý (Haru), Nhà nghiên cứu Ruồi giấm, AbaBot, thực tập sinh Sia (trọng tài cuộc đấu), thực tập sinh Moa (khán đài, hướng dẫn) và ba bóng đen chưa công bố X1–X3 (khán giả). Văn bản: CC BY-NC 4.0. Tên, thiết lập và hình vẽ các nhân vật thuộc quyền tác giả của Ahn Sangsun; không được sử dụng khi chưa được phép.

---

<a id="zh"></a>

![时间序列三部曲封面](assets/img/cover_index.webp)

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# 时间序列三部曲 —— ARIMA 与 LSTM

lookback 14 天和 window 14 天是同一回事吗？同一个窗口里，ARIMA 求加权平均，LSTM 寻找组合。从要回看多少天开始，一直讲到隐藏状态、高维，以及“神经”这个名字的讽刺，是一份 21 页第三部分的实验室解说仪表盘。

- 站点：https://adminmrobo.github.io/timeseries-trilogy/00_answers.zh.html
- 目录：[00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.zh.html) · 测验答案汇总：[00_answers.html](https://adminmrobo.github.io/timeseries-trilogy/00_answers.zh.html)
- 文 · 安尚善（M-Robo 公司 CEO）· AI 辅助制作

## 语言

目前**仅提供韩文版**。2026-11-11 用最新实验室技能全面重写，之前的外文版（英、中、日、乌兹别克、俄、越南）已下线，韩文版审阅完成后会重新制作。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `00_index.html` | [直接查看](https://adminmrobo.github.io/timeseries-trilogy/00_index.html) |
<!-- /i18n:langtable -->

## 将学到什么

| 部分 | 主题 | 页 | 对决结果（验证 MAE，万元） |
|---|---|---|---|
| 第 1 部分 | 要回看多少天 —— lookback·window、训练·验证·测试划分、AR(14) 逐步、一次性 vs 滚动、三位选手 7·14·30、训练样本数 | 1-1 ~ 1-7 | AR(14) 3.16 vs AR(30) 2.74 → 算盘宝胜 |
| 第 2 部分 | 同一个窗口，不同的想法 —— 计算器型 vs 阅读型、LSTM 门、加权和 vs 非线性组合、平坦的面 vs 弯曲的面、表示学习、特征工程 | 2-1 ~ 2-7 | AR 2.89 vs LSTM 0.82 → 算盘宝胜 |
| 第 3 部分 | 隐藏状态、高维，以及神经的讽刺 —— HMM 与 LSTM、核技巧、先设基线、表达力与探索、过拟合与节制、连接组 | 3-1 ~ 3-7 | AR 3.08 vs LSTM 2.97 → 平局（差距在 5% 以内） |

在第 3 部分结尾打开一次曾经封存的 50 天测试（LSTM 2.06，AR(30) 2.37）。判定不按结果改，仍遵循事先定好的规则（验证标准）。

## 页面包含的内容

- 每页：保留原始对话的对话笔记、页面内可直接运行的计算（AR 拟合、滚动预测、小型 LSTM·MLP）、术语气泡、确认测验（共 178 题）
- 每部分末页有对决：实习生西娅举着裁判旗，实习生茉雅和观众席上的人们观战
- 知识索引：概念799个，关系1,126条（21页合计） · 本体·文献包：JSON-LD, Turtle, CSV, CSL-JSON, BibTeX, RIS
- 每部分都有 Python 代码（numpy·statsmodels·PyTorch）——能原样重现页面上的数字
- 销售记录数据是为说明而制作的模拟数据，并非真实数据。

## 登场人物

| 名字 | 角色 |
|---|---|
| 博士 | 讲解与判定。判定以数字为准 |
| 助手（Haru） | 实验进行与公布数字。不做判定 |
| 果蝇研究员 | 持怀疑态度。先看基线和验证 |
| 算盘宝 | 充满自信。押注高分数 |
| 实习生西娅 | 对决裁判。发出开始信号与判定确认旗 |
| 实习生茉雅 | 观众席的应援与引导。对决结束后请大家喝茶 |
| 未公开 X1·X2·X3 | 观众席上的某人（剪影）。需点击目录中的“查看未公开家人”按钮才能看到 |

## 文件构成

| 文件 | 内容 |
|---|---|
| `index.html` | 首页（跳转到目录） |
| `00_index.html` | 目录、销售记录列表、对决规则、讲师套件、登场人物 |
| `00_answers.html` | 测验 178 题的答案与解析（打印版） |
| `1_1_…html` ~ `3_7_…html` | 正文 21 页（包含全部图片的单一文件） |
| `cover_manifest.json` | 封面·本体·翻译现状列表（用于现状看板） |
| `docs/` | 各页图片说明书、封面提示词（`COVER_PROMPTS_timeseries.md`）、目录头图与缩略图提示词（`THUMB_PROMPTS_timeseries.md`）、知识索引登记项 |
| `assets/img/` | 封面 4 张（目录·第 1~3 部分，1600·960 WebP）、目录头图背景、缩略图 21 张、分享预览图、`src/` 中保存的原始 PNG |

图片由 Genspark 生成（2026-11-11）。

## 参考文献

1. Box & Jenkins (1970), Time Series Analysis: Forecasting and Control
2. Hyndman & Athanasopoulos (2021), Forecasting: Principles and Practice (3rd ed.)
3. Hochreiter & Schmidhuber (1997), Long Short-Term Memory, Neural Computation
4. Gers, Schmidhuber & Cummins (2000), Learning to Forget: Continual Prediction with LSTM, Neural Computation
5. Rabiner (1989), A Tutorial on Hidden Markov Models and Selected Applications in Speech Recognition, Proceedings of the IEEE
6. Cortes & Vapnik (1995), Support-Vector Networks, Machine Learning
7. Aizerman, Braverman & Rozonoer (1964), Theoretical Foundations of the Potential Function Method in Pattern Recognition Learning
8. Rumelhart, Hinton & Williams (1986), Learning Representations by Back-Propagating Errors, Nature
9. Makridakis, Spiliotis & Assimakopoulos (2018), The M4 Competition: Results, Findings, Conclusion and Way Forward, IJF
10. Makridakis, Spiliotis & Assimakopoulos (2020), The M4 Competition: 100,000 Time Series and 61 Forecasting Methods, IJF
11. Smyl 等 (2018), M4 Forecasting Competition: Introducing a New Hybrid ES-RNN Model, Uber Engineering Blog
12. Dorkenwald 等 (2024), Neuronal Wiring Diagram of an Adult Brain, Nature
13. Balasubramanian (2021), Brain Power, PNAS

## 许可协议

- 文字：[CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/deed.zh-hans)
- 角色（博士 · 助手 Haru · 果蝇研究员 · 算盘宝 · 实习生西娅 · 实习生茉雅 · 未公开 X1~X3）的名字、设定与插图版权归作者安尚善所有，未经许可不得使用。

## 制作工具

- 解说仪表盘：[ahnboat_lab_explainer](https://github.com/adminmrobo/ahnboat_lab_explainer)（ai-lab-explainer，角色包 1.4）
- 角色插图：[fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)（86d04ac）

---

<a id="en"></a>

# Time-Series Trilogy — ARIMA and LSTM

Is a 14-day lookback the same thing as a 14-day window? A lab explainer dashboard in 3 parts and 21 pages, from how many days to look back to hidden states, higher dimensions and the irony of the name "neural".

Only the **Korean edition** is available right now. The series was fully rewritten on 2026-11-11 with the latest lab skill; the earlier translated editions were taken down and will be rebuilt after the Korean edition is reviewed. Start here: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.zh.html).

Characters: Professor, Assistant (Haru), Fruit Fly Researcher, AbaBot, intern Sia (duel referee), intern Moa (audience, guide) and three unrevealed silhouettes X1–X3 (audience). Text: CC BY-NC 4.0. Character names, settings and artwork © Ahn Sangsun; not to be used without permission.

---

<a id="zh"></a>

# 时间序列三部曲 — ARIMA 与 LSTM

回看 14 天的 lookback 和 14 天的 window 是一回事吗？这是一套分 3 部、共 21 页的研究室讲解仪表板。

目前只有**韩语版**。本系列已于 2026-11-11 用最新的研究室技能全面重写，原有外语版已下架，韩语版审阅完成后会重新制作。入口：[00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.zh.html)。

登场人物：博士、助手（Haru）、果蝇研究员、算盘宝、实习生 西娅（对决裁判）、实习生 茉雅（观众席·引导），以及未公开的剪影 X1~X3（观众）。文字：CC BY-NC 4.0。角色名称、设定和图画的著作权属于 Ahn Sangsun，未经许可不得使用。

---

<a id="ja"></a>

# 時系列三部作 — ARIMA と LSTM

14日の lookback と 14日の window は同じものでしょうか。3部21ページでたどる研究室の解説ダッシュボードです。

現在は**韓国語版のみ**です。2026-11-11 に最新の研究室スキルで全面的に書き直し、以前の外国語版は取り下げました。韓国語版の確認が終わってから作り直します。入口：[00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.zh.html)。

登場人物：博士、助手（Haru）、ショウジョウバエ研究員、アバボット、インターンのシア（対決の審判）、インターンのモア（観客席・案内）、未公開のシルエット X1〜X3（観客）。文章：CC BY-NC 4.0。キャラクターの名前・設定・絵の著作権は Ahn Sangsun にあり、許可なく使うことはできません。

---

<a id="uz"></a>

# Vaqt qatorlari trilogiyasi — ARIMA va LSTM

14 kunlik lookback bilan 14 kunlik window bir narsami? 3 qism, 21 sahifadan iborat laboratoriya tushuntirish paneli.

Hozircha faqat **koreyscha nusxa** mavjud. Seriya 2026-11-11 da eng yangi laboratoriya koʻnikmasi bilan toʻliq qayta yozildi; avvalgi tarjimalar olib tashlandi va koreyscha nusxa koʻrib chiqilgach qayta tayyorlanadi. Boshlash: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.zh.html).

Qahramonlar: Professor, Yordamchi (Haru), Meva pashshasi tadqiqotchi, AbaBot, stajyor Sia (bellashuv hakami), stajyor Moa (tomoshabinlar, yoʻl koʻrsatuvchi) va oshkor qilinmagan uchta siluet X1–X3 (tomoshabinlar). Matn: CC BY-NC 4.0. Qahramonlar nomlari, tavsiflari va rasmlariga mualliflik huquqi Ahn Sangsunga tegishli; ruxsatsiz foydalanish mumkin emas.

---

<a id="ru"></a>

# Трилогия о временных рядах — ARIMA и LSTM

Ретроспектива (lookback) в 14 дней и окно (window) в 14 дней — это одно и то же? Учебная панель лаборатории из 3 частей и 21 страницы.

Сейчас доступна только **корейская версия**. 2026-11-11 серия полностью переписана по новейшему навыку лаборатории; прежние переводы сняты и будут сделаны заново после проверки корейской версии. Начать: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.zh.html).

Персонажи: Профессор, Ассистент (Хару), Исследователь Дрозофила, АбаБот, стажёр Сия (судья поединка), стажёр Моа (зрители, гид) и три нераскрытых силуэта X1–X3 (зрители). Текст: CC BY-NC 4.0. Имена, описания и рисунки персонажей принадлежат правообладателю Ahn Sangsun; использование без разрешения запрещено.

---

<a id="vi"></a>

# Bộ ba chuỗi thời gian — ARIMA và LSTM

Lookback 14 ngày và window 14 ngày có phải là một? Bảng điều khiển giải thích của phòng thí nghiệm gồm 3 phần, 21 trang.

Hiện chỉ có **bản tiếng Hàn**. Ngày 2026-11-11 bộ bài đã được viết lại toàn bộ theo kỹ năng phòng thí nghiệm mới nhất; các bản dịch cũ đã được gỡ xuống và sẽ được làm lại sau khi bản tiếng Hàn được duyệt. Bắt đầu: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.zh.html).

Nhân vật: Giáo sư, Trợ lý (Haru), Nhà nghiên cứu Ruồi giấm, AbaBot, thực tập sinh Sia (trọng tài cuộc đấu), thực tập sinh Moa (khán đài, hướng dẫn) và ba bóng đen chưa công bố X1–X3 (khán giả). Văn bản: CC BY-NC 4.0. Tên, thiết lập và hình vẽ các nhân vật thuộc quyền tác giả của Ahn Sangsun; không được sử dụng khi chưa được phép.

---

<a id="ja"></a>

![Time Series Trilogy cover](assets/img/cover_index.webp)

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# 時系列3部作 — ARIMAとLSTM

Is the lookback of 14 days the same as the window of 14 days? Looking at the same window, ARIMA finds a weighted average while the LSTM finds a combination. Starting from how many days to look back, through hidden states and high dimensions to the irony of the name “neural,” this is a lab-explainer dashboard that follows the 21 pages of Part 3.

- Site: https://adminmrobo.github.io/timeseries-trilogy/00_answers.ja.html
- Index: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.ja.html) · Quiz answer collection: [00_answers.html](https://adminmrobo.github.io/timeseries-trilogy/00_answers.ja.html)
- Written by Ahn Sangsun (M-Robo Inc. CEO) · Made with AI assistance

## Languages

Right now there is **only the Korean edition**. With the full rewrite using the latest lab skill on 2026-11-11, the earlier foreign-language editions (English, Chinese, Japanese, Uzbek, Russian, Vietnamese) were taken down, and they will be rebuilt once the Korean edition review is done.

<!-- i18n:langtable -->
| Languages | File name | Open directly |
|---|---|---|
| 한국어 | `00_index.html` | [Open directly](https://adminmrobo.github.io/timeseries-trilogy/00_index.html) |
<!-- /i18n:langtable -->

## What you will learn

| 部 | Topic | ページ | 対決結果（検証MAE、万ウォン） |
|---|---|---|---|
| 第1部 | How many days to look back — lookback and window, splitting training/validation/test, AR(14) one step at a time, all-at-once vs rolling, three contenders 7·14·30, number of training samples | 1-1 ~ 1-7 | AR(14) 3.16 vs AR(30) 2.74 → Abacus-bot wins |
| 第2部 | Same window, different thinking — calculator-type vs reader-type, LSTM gates, weighted sum vs nonlinear combination, flat surface vs curved surface, representation learning, feature engineering | 2-1 ~ 2-7 | AR 2.89 vs LSTM 0.82 → Abacus-bot wins |
| 第3部 | Hidden states, high dimensions, and the irony of “neural” — HMM and LSTM, kernel trick, baseline first, expressiveness and search, overfitting and restraint, connectome | 3-1 ~ 3-7 | AR 3.08 vs LSTM 2.97 → draw (gap within 5%) |

At the end of Part 3, the sealed 50-day test is opened once (LSTM 2.06, AR(30) 2.37). The verdict is not changed from the pre-set rule (validation basis).

## What the pages contain

- Each page: conversation notes that keep the original dialogue, calculations you can run right on the page (AR fitting, rolling forecast, small LSTM and MLP), term speech bubbles, check quizzes (178 questions in total)
- Each part ends with a match: intern Sia raises the referee flag, while intern Moa and someone in the audience watch
- 知識索引：概念799件、関係1,126件（21ページ合計）· オントロジー・書誌パッケージ：JSON-LD、Turtle、CSV、CSL-JSON、BibTeX、RIS
- Python code for each part (numpy · statsmodels · PyTorch) — recreates the page's numbers as-is
- The sales record data is a model made for explanation and is not real data.

## 登場人物

| 名前 | Role |
|---|---|
| Doctor | Explanation and verdicts. Verdicts follow the numbers |
| Assistant (Haru) | Runs experiments and announces numbers. Does not give verdicts |
| Fruit fly researcher | The skeptic. Checks the baseline and validation first |
| Abacus-bot | The confident one. Bets on high numbers |
| Intern Sia | Match referee. Start signal and verdict-check flag |
| Intern Moa | Audience cheering and guidance. Offers tea when the match ends |
| Unreleased X1·X2·X3 | Someone in the audience (silhouette). Appears after pressing the "View unreleased family" button on the index |

## File layout

| ファイル | 内容 |
|---|---|
| `index.html` | Front page (moves to index) |
| `00_index.html` | Index, sales record list, match rules, instructor kit, characters |
| `00_answers.html` | Quiz 178 questions with answers and explanations (for printing) |
| `1_1_…html` ~ `3_7_…html` | Main text 21 pages (single file with all figures) |
| `cover_manifest.json` | Cover, ontology, translation status list (for the status board) |
| `docs/` | Per-page image specs, cover prompts (`COVER_PROMPTS_timeseries.md`), index head and thumbnail prompts (`THUMB_PROMPTS_timeseries.md`), knowledge index entries |
| `assets/img/` | 4 covers (index, Parts 1–3, 1600·960 WebP), index head background, 21 thumbnails, share preview, original PNGs received in `src/` |

Figures were made with Genspark (2026-11-11).

## References

1. Box & Jenkins (1970), Time Series Analysis: Forecasting and Control
2. Hyndman & Athanasopoulos (2021), Forecasting: Principles and Practice (3rd ed.)
3. Hochreiter & Schmidhuber (1997), Long Short-Term Memory, Neural Computation
4. Gers, Schmidhuber & Cummins (2000), Learning to Forget: Continual Prediction with LSTM, Neural Computation
5. Rabiner (1989), A Tutorial on Hidden Markov Models and Selected Applications in Speech Recognition, Proceedings of the IEEE
6. Cortes & Vapnik (1995), Support-Vector Networks, Machine Learning
7. Aizerman, Braverman & Rozonoer (1964), Theoretical Foundations of the Potential Function Method in Pattern Recognition Learning
8. Rumelhart, Hinton & Williams (1986), Learning Representations by Back-Propagating Errors, Nature
9. Makridakis, Spiliotis & Assimakopoulos (2018), The M4 Competition: Results, Findings, Conclusion and Way Forward, IJF
10. Makridakis, Spiliotis & Assimakopoulos (2020), The M4 Competition: 100,000 Time Series and 61 Forecasting Methods, IJF
11. Smyl et al. (2018), M4 Forecasting Competition: Introducing a New Hybrid ES-RNN Model, Uber Engineering Blog
12. Dorkenwald et al. (2024), Neuronal Wiring Diagram of an Adult Brain, Nature
13. Balasubramanian (2021), Brain Power, PNAS

## License

- Text: [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/deed.zh-hans)
- The characters (Doctor · Assistant Haru · Fruit fly researcher · Abacus-bot · Intern Sia · Intern Moa · Unreleased X1–X3) — their names, settings, and art are owned by the rights holder Ahn Sangsun and may not be used without permission.

## Tools used

- Explainer dashboard: [ahnboat_lab_explainer](https://github.com/adminmrobo/ahnboat_lab_explainer) (ai-lab-explainer, character pack 1.4)
- Character art: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (86d04ac)

---

<a id="en"></a>

# Time-Series Trilogy — ARIMA and LSTM

Is a 14-day lookback the same thing as a 14-day window? A lab explainer dashboard in 3 parts and 21 pages, from how many days to look back to hidden states, higher dimensions and the irony of the name "neural".

Only the **Korean edition** is available right now. The series was fully rewritten on 2026-11-11 with the latest lab skill; the earlier translated editions were taken down and will be rebuilt after the Korean edition is reviewed. Start here: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.ja.html).

Characters: Professor, Assistant (Haru), Fruit Fly Researcher, AbaBot, intern Sia (duel referee), intern Moa (audience, guide) and three unrevealed silhouettes X1–X3 (audience). Text: CC BY-NC 4.0. Character names, settings and artwork © Ahn Sangsun; not to be used without permission.

---

<a id="zh"></a>

# 时间序列三部曲 — ARIMA 与 LSTM

回看 14 天的 lookback 和 14 天的 window 是一回事吗？这是一套分 3 部、共 21 页的研究室讲解仪表板。

目前只有**韩语版**。本系列已于 2026-11-11 用最新的研究室技能全面重写，原有外语版已下架，韩语版审阅完成后会重新制作。入口：[00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.ja.html)。

登场人物：博士、助手（Haru）、果蝇研究员、算盘宝、实习生 西娅（对决裁判）、实习生 茉雅（观众席·引导），以及未公开的剪影 X1~X3（观众）。文字：CC BY-NC 4.0。角色名称、设定和图画的著作权属于 Ahn Sangsun，未经许可不得使用。

---

<a id="ja"></a>

# 時系列三部作 — ARIMA と LSTM

14日の lookback と 14日の window は同じものでしょうか。3部21ページでたどる研究室の解説ダッシュボードです。

現在は**韓国語版のみ**です。2026-11-11 に最新の研究室スキルで全面的に書き直し、以前の外国語版は取り下げました。韓国語版の確認が終わってから作り直します。入口：[00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.ja.html)。

登場人物：博士、助手（Haru）、ショウジョウバエ研究員、アバボット、インターンのシア（対決の審判）、インターンのモア（観客席・案内）、未公開のシルエット X1〜X3（観客）。文章：CC BY-NC 4.0。キャラクターの名前・設定・絵の著作権は Ahn Sangsun にあり、許可なく使うことはできません。

---

<a id="uz"></a>

# Vaqt qatorlari trilogiyasi — ARIMA va LSTM

14 kunlik lookback bilan 14 kunlik window bir narsami? 3 qism, 21 sahifadan iborat laboratoriya tushuntirish paneli.

Hozircha faqat **koreyscha nusxa** mavjud. Seriya 2026-11-11 da eng yangi laboratoriya koʻnikmasi bilan toʻliq qayta yozildi; avvalgi tarjimalar olib tashlandi va koreyscha nusxa koʻrib chiqilgach qayta tayyorlanadi. Boshlash: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.ja.html).

Qahramonlar: Professor, Yordamchi (Haru), Meva pashshasi tadqiqotchi, AbaBot, stajyor Sia (bellashuv hakami), stajyor Moa (tomoshabinlar, yoʻl koʻrsatuvchi) va oshkor qilinmagan uchta siluet X1–X3 (tomoshabinlar). Matn: CC BY-NC 4.0. Qahramonlar nomlari, tavsiflari va rasmlariga mualliflik huquqi Ahn Sangsunga tegishli; ruxsatsiz foydalanish mumkin emas.

---

<a id="ru"></a>

# Трилогия о временных рядах — ARIMA и LSTM

Ретроспектива (lookback) в 14 дней и окно (window) в 14 дней — это одно и то же? Учебная панель лаборатории из 3 частей и 21 страницы.

Сейчас доступна только **корейская версия**. 2026-11-11 серия полностью переписана по новейшему навыку лаборатории; прежние переводы сняты и будут сделаны заново после проверки корейской версии. Начать: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.ja.html).

Персонажи: Профессор, Ассистент (Хару), Исследователь Дрозофила, АбаБот, стажёр Сия (судья поединка), стажёр Моа (зрители, гид) и три нераскрытых силуэта X1–X3 (зрители). Текст: CC BY-NC 4.0. Имена, описания и рисунки персонажей принадлежат правообладателю Ahn Sangsun; использование без разрешения запрещено.

---

<a id="vi"></a>

# Bộ ba chuỗi thời gian — ARIMA và LSTM

Lookback 14 ngày và window 14 ngày có phải là một? Bảng điều khiển giải thích của phòng thí nghiệm gồm 3 phần, 21 trang.

Hiện chỉ có **bản tiếng Hàn**. Ngày 2026-11-11 bộ bài đã được viết lại toàn bộ theo kỹ năng phòng thí nghiệm mới nhất; các bản dịch cũ đã được gỡ xuống và sẽ được làm lại sau khi bản tiếng Hàn được duyệt. Bắt đầu: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.ja.html).

Nhân vật: Giáo sư, Trợ lý (Haru), Nhà nghiên cứu Ruồi giấm, AbaBot, thực tập sinh Sia (trọng tài cuộc đấu), thực tập sinh Moa (khán đài, hướng dẫn) và ba bóng đen chưa công bố X1–X3 (khán giả). Văn bản: CC BY-NC 4.0. Tên, thiết lập và hình vẽ các nhân vật thuộc quyền tác giả của Ahn Sangsun; không được sử dụng khi chưa được phép.

---

<a id="uz"></a>

![Vaqt qatorlari trilogiyasi muqovasi](assets/img/cover_index.webp)

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Vaqt qatorlari uch qismlik seriyasi — ARIMA va LSTM

Lookback 14 kun va window 14 kun bir narsami? Bir xil derazaga qarab ham ARIMA vaznli o‘rtacha, LSTM esa birikmani qidiradi. Necha kunga qaralishidan boshlab yashirin holat, yuqori o‘lcham va “neyron” nomining kinoyasigacha 3-qismning 21 sahifasi bo‘ylab boradigan laboratoriya sharhi boshqaruv paneli.

- Sayt: https://adminmrobo.github.io/timeseries-trilogy/00_answers.uz.html
- Mundarija: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.uz.html) · Testlar javoblari to‘plami: [00_answers.html](https://adminmrobo.github.io/timeseries-trilogy/00_answers.uz.html)
- Muallif · Ahn Sangsun (M-Robo kompaniyasi rahbari) · AI yordamida tayyorlangan

## Tillar

Hozir faqat **koreyscha nashr** mavjud. 2026-11-11 dagi so‘nggi laboratoriya mahorati bo‘yicha to‘liq qayta yozilganda oldingi xorijiy nashrlar (ingliz, xitoy, yapon, oʻzbek, rus, vyetnam tillari) olib tashlandi, koreyscha nashr tekshiruvdan o‘tgach qayta tayyorlanadi.

<!-- i18n:langtable -->
| Tillar | Fayl nomi | Ochish |
|---|---|---|
| 한국어 | `00_index.html` | [Ochish](https://adminmrobo.github.io/timeseries-trilogy/00_index.html) |
<!-- /i18n:langtable -->

## Nimalarni o‘rganasiz

| qism | Mavzu | Sahifa | Bellashuv natijasi (tekshiruv MAE, ming so‘m) |
|---|---|---|---|
| 1-qism | Necha kunga qarash — lookback·window, o‘qitish·tekshiruv·test bo‘lish, AR(14) qadam-baqadam, bir zumda vs siljib, uchta nomzod 7·14·30, o‘qitish namunalari soni | 1-1 ~ 1-7 | AR(14) 3.16 vs AR(30) 2.74 → AbaBot gʻolib |
| 2-qism | Bir xil deraza, boshqa g‘oya — hisoblagich turi vs o‘qish turi, LSTM eshiklari, vaznli yig‘indi vs chiziqsiz birikma, tekis yuza vs egilgan yuza, ifodalovchi o‘rganish, xususiyat muhandisligi | 2-1 ~ 2-7 | AR 2.89 vs LSTM 0.82 → AbaBot gʻolib |
| 3-qism | Yashirin holat, yuqori o‘lcham va “neyron” nomining kinoyasi — HMM va LSTM, yadro hiylasi, avval asosiy chiziq, ifodalilik va qidiruv, haddan tashqari moslashish va cheklash, konnektom | 3-1 ~ 3-7 | AR 3.08 vs LSTM 2.97 → durang (farq 5% ichida) |

3-qism oxirida yashirgan 50 kunlik testni bir marta ochamiz (LSTM 2.06, AR(30) 2.37). Hukm oldindan belgilangan qoida (tekshiruv mezoni) bo‘yicha o‘zgartirilmaydi.

## Sahifada nimalar bor

- Har sahifada: asl suhbatni saqlagan suhbat daftari, sahifaning o‘zida ishga tushiriladigan hisoblar (AR moslash, siljuvchi bashorat, kichik LSTM va MLP), atamalar pufakchalari, tekshiruv testlari (jami 178 savol)
- Har qismning oxirgi sahifasida bellashuv: stajyor Sia hakam bayrog‘ini ko‘taradi, stajyor Moa va tomoshabinlardan ba’zilari kuzatadi
- Bilimlar indeksi: 799 ta tushuncha, 1,126 ta munosabat (21 sahifa jami) · Ontologiya va bibliografiya to‘plami: JSON-LD, Turtle, CSV, CSL-JSON, BibTeX, RIS
- Har qismda Python kodi (numpy·statsmodels·PyTorch) — sahifadagi raqamlarni aynan qayta hosil qiladi
- Savdo yozuvi maʼlumotlari tushuntirish uchun yaratilgan model bo‘lib, haqiqiy maʼlumot emas.

## Qahramonlar

| Nomi | Vazifasi |
|---|---|
| Doktor | Tushuntirish va hukm. Hukm raqamlar bo‘yicha chiqariladi |
| Yordamchi (Haru) | Tajriba jarayoni va raqamlarni e’lon qilish. Hukm chiqarmaydi |
| Meva pashshasi tadqiqotchisi | Shubhalanuvchi tomon. Avval asosiy chiziq va tekshiruvga qaraydi |
| AbaBot | Ishonuvchi tomon. Yuqori raqamga tikadi |
| Stajyor Sia | Bellashuv hakami. Start signali va hukm tasdiqlash bayrog‘i |
| Stajyor Moa | Tomoshabinlar uchun qo‘llab-quvvatlash va yo‘riqnoma. Bellashuv tugagach choy taklif qiladi |
| Sir X1·X2·X3 | Tomoshabinlardan kimdir (siluet). Mundarijadagi “Sir do‘stlarni ko‘rish” tugmasini bosganda ko‘rinadi |

## Fayllar tarkibi

| Fayllar | Mazmun |
|---|---|
| `index.html` | Bosh sahifa (mundarijaga o‘tadi) |
| `00_index.html` | Mundarija, savdo yozuvlari ro‘yxati, bellashuv qoidalari, ma’ruzachi to‘plami, qahramonlar |
| `00_answers.html` | 178 test savolining javoblari va izohlari (bosma uchun) |
| `1_1_…html` ~ `3_7_…html` | 21 sahifali asosiy matn (barcha rasmlar bitta faylda) |
| `cover_manifest.json` | Muqova, ontologiya va tarjima holati ro‘yxati (holat paneli uchun) |
| `docs/` | Sahifalar bo‘yicha tasvir spetsifikatsiyasi, muqova ko‘rsatmalari (`COVER_PROMPTS_timeseries.md`), mundarija sarlavhasi va miniatyura ko‘rsatmalari (`THUMB_PROMPTS_timeseries.md`), bilimlar indeksiga kiritilganlar |
| `assets/img/` | 4 ta muqova rasmi (mundarija, 1-3 qismlar, 1600·960 WebP), mundarija sarlavha foni, 21 ta miniatyura, ulashish oldindan ko‘rinishi, `src/` ichidagi asl PNG fayllar |

Rasmlar Genspark yordamida yaratilgan (2026-11-11).

## Adabiyotlar

1. Box & Jenkins (1970), Time Series Analysis: Forecasting and Control
2. Hyndman & Athanasopoulos (2021), Forecasting: Principles and Practice (3rd ed.)
3. Hochreiter & Schmidhuber (1997), Long Short-Term Memory, Neural Computation
4. Gers, Schmidhuber & Cummins (2000), Learning to Forget: Continual Prediction with LSTM, Neural Computation
5. Rabiner (1989), A Tutorial on Hidden Markov Models and Selected Applications in Speech Recognition, Proceedings of the IEEE
6. Cortes & Vapnik (1995), Support-Vector Networks, Machine Learning
7. Aizerman, Braverman & Rozonoer (1964), Theoretical Foundations of the Potential Function Method in Pattern Recognition Learning
8. Rumelhart, Hinton & Williams (1986), Learning Representations by Back-Propagating Errors, Nature
9. Makridakis, Spiliotis & Assimakopoulos (2018), The M4 Competition: Results, Findings, Conclusion and Way Forward, IJF
10. Makridakis, Spiliotis & Assimakopoulos (2020), The M4 Competition: 100,000 Time Series and 61 Forecasting Methods, IJF
11. Smyl va boshqalar (2018), M4 Forecasting Competition: Introducing a New Hybrid ES-RNN Model, Uber Engineering Blog
12. Dorkenwald va boshqalar (2024), Neuronal Wiring Diagram of an Adult Brain, Nature
13. Balasubramanian (2021), Brain Power, PNAS

## Litsenziya

- Matn: [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/deed.zh-hans)
- Qahramonlar (Doktor · yordamchi Haru · meva pashshasi tadqiqotchisi · AbaBot · stajyor Sia · stajyor Moa · sir X1~X3) nomi, tavsifi va rasmlari muallif Ahn Sangsunga tegishli va ruxsatsiz ishlatib bo‘lmaydi.

## Yaratish vositalari

- Tushuntirish boshqaruv paneli: [ahnboat_lab_explainer](https://github.com/adminmrobo/ahnboat_lab_explainer) (ai-lab-explainer, qahramon to‘plami 1.4)
- Qahramon rasmlari: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (86d04ac)

---

<a id="en"></a>

# Time-Series Trilogy — ARIMA and LSTM

Is a 14-day lookback the same thing as a 14-day window? A lab explainer dashboard in 3 parts and 21 pages, from how many days to look back to hidden states, higher dimensions and the irony of the name "neural".

Only the **Korean edition** is available right now. The series was fully rewritten on 2026-11-11 with the latest lab skill; the earlier translated editions were taken down and will be rebuilt after the Korean edition is reviewed. Start here: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.uz.html).

Characters: Professor, Assistant (Haru), Fruit Fly Researcher, AbaBot, intern Sia (duel referee), intern Moa (audience, guide) and three unrevealed silhouettes X1–X3 (audience). Text: CC BY-NC 4.0. Character names, settings and artwork © Ahn Sangsun; not to be used without permission.

---

<a id="zh"></a>

# 时间序列三部曲 — ARIMA 与 LSTM

回看 14 天的 lookback 和 14 天的 window 是一回事吗？这是一套分 3 部、共 21 页的研究室讲解仪表板。

目前只有**韩语版**。本系列已于 2026-11-11 用最新的研究室技能全面重写，原有外语版已下架，韩语版审阅完成后会重新制作。入口：[00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.uz.html)。

登场人物：博士、助手（Haru）、果蝇研究员、算盘宝、实习生 西娅（对决裁判）、实习生 茉雅（观众席·引导），以及未公开的剪影 X1~X3（观众）。文字：CC BY-NC 4.0。角色名称、设定和图画的著作权属于 Ahn Sangsun，未经许可不得使用。

---

<a id="ja"></a>

# 時系列三部作 — ARIMA と LSTM

14日の lookback と 14日の window は同じものでしょうか。3部21ページでたどる研究室の解説ダッシュボードです。

現在は**韓国語版のみ**です。2026-11-11 に最新の研究室スキルで全面的に書き直し、以前の外国語版は取り下げました。韓国語版の確認が終わってから作り直します。入口：[00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.uz.html)。

登場人物：博士、助手（Haru）、ショウジョウバエ研究員、アバボット、インターンのシア（対決の審判）、インターンのモア（観客席・案内）、未公開のシルエット X1〜X3（観客）。文章：CC BY-NC 4.0。キャラクターの名前・設定・絵の著作権は Ahn Sangsun にあり、許可なく使うことはできません。

---

<a id="uz"></a>

# Vaqt qatorlari trilogiyasi — ARIMA va LSTM

14 kunlik lookback bilan 14 kunlik window bir narsami? 3 qism, 21 sahifadan iborat laboratoriya tushuntirish paneli.

Hozircha faqat **koreyscha nusxa** mavjud. Seriya 2026-11-11 da eng yangi laboratoriya koʻnikmasi bilan toʻliq qayta yozildi; avvalgi tarjimalar olib tashlandi va koreyscha nusxa koʻrib chiqilgach qayta tayyorlanadi. Boshlash: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.uz.html).

Qahramonlar: Professor, Yordamchi (Haru), Meva pashshasi tadqiqotchi, AbaBot, stajyor Sia (bellashuv hakami), stajyor Moa (tomoshabinlar, yoʻl koʻrsatuvchi) va oshkor qilinmagan uchta siluet X1–X3 (tomoshabinlar). Matn: CC BY-NC 4.0. Qahramonlar nomlari, tavsiflari va rasmlariga mualliflik huquqi Ahn Sangsunga tegishli; ruxsatsiz foydalanish mumkin emas.

---

<a id="ru"></a>

# Трилогия о временных рядах — ARIMA и LSTM

Ретроспектива (lookback) в 14 дней и окно (window) в 14 дней — это одно и то же? Учебная панель лаборатории из 3 частей и 21 страницы.

Сейчас доступна только **корейская версия**. 2026-11-11 серия полностью переписана по новейшему навыку лаборатории; прежние переводы сняты и будут сделаны заново после проверки корейской версии. Начать: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.uz.html).

Персонажи: Профессор, Ассистент (Хару), Исследователь Дрозофила, АбаБот, стажёр Сия (судья поединка), стажёр Моа (зрители, гид) и три нераскрытых силуэта X1–X3 (зрители). Текст: CC BY-NC 4.0. Имена, описания и рисунки персонажей принадлежат правообладателю Ahn Sangsun; использование без разрешения запрещено.

---

<a id="vi"></a>

# Bộ ba chuỗi thời gian — ARIMA và LSTM

Lookback 14 ngày và window 14 ngày có phải là một? Bảng điều khiển giải thích của phòng thí nghiệm gồm 3 phần, 21 trang.

Hiện chỉ có **bản tiếng Hàn**. Ngày 2026-11-11 bộ bài đã được viết lại toàn bộ theo kỹ năng phòng thí nghiệm mới nhất; các bản dịch cũ đã được gỡ xuống và sẽ được làm lại sau khi bản tiếng Hàn được duyệt. Bắt đầu: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.uz.html).

Nhân vật: Giáo sư, Trợ lý (Haru), Nhà nghiên cứu Ruồi giấm, AbaBot, thực tập sinh Sia (trọng tài cuộc đấu), thực tập sinh Moa (khán đài, hướng dẫn) và ba bóng đen chưa công bố X1–X3 (khán giả). Văn bản: CC BY-NC 4.0. Tên, thiết lập và hình vẽ các nhân vật thuộc quyền tác giả của Ahn Sangsun; không được sử dụng khi chưa được phép.

---

<a id="ru"></a>

![Обложка трилогии о временных рядах](assets/img/cover_index.webp)

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Трилогия о временных рядах — ARIMA и LSTM

Lookback 14 дней и window 14 дней — одно и то же? На одном и том же окне ARIMA ищет взвешенное среднее, а LSTM — комбинацию. От вопроса «сколько дней назад оглянуться» до скрытых состояний, многомерности и иронии слова «нейронный» — панель исследовательской лаборатории на 21 странице в трёх частях.

- Сайт: https://adminmrobo.github.io/timeseries-trilogy/00_answers.ru.html
- Оглавление: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.ru.html) · Ответы на квизы: [00_answers.html](https://adminmrobo.github.io/timeseries-trilogy/00_answers.ru.html)
- Автор: Ahn Sangsun (генеральный директор M-Robo) · создано с помощью ИИ

## Языки

Сейчас доступна **только корейская версия**. С переработкой лабораторным навыком от 2026-11-11 прежние иноязычные версии (английская, китайская, японская, узбекская, русская, вьетнамская) сняты; будут созданы заново после проверки корейского текста.

<!-- i18n:langtable -->
| Языки | Имя файла | Открыть |
|---|---|---|
| 한국어 | `00_index.html` | [Открыть](https://adminmrobo.github.io/timeseries-trilogy/00_index.html) |
<!-- /i18n:langtable -->

## Чему учит

| Часть | Тема | стр. | Итоги поединков (MAE валидации, тыс. вон) |
|---|---|---|---|
| Часть 1 | Сколько дней оглянуться — lookback и window, разделение на обучение/валидацию/тест, AR(14) шаг за шагом, одним разом против скользящего, три игрока 7·14·30, число обучающих примеров | 1-1 ~ 1-7 | AR(14) 3.16 против AR(30) 2.74 → победа Бота |
| Часть 2 | Одно окно, разные идеи — счётный и читательский подход, ворота LSTM, взвешенная сумма против нелинейной комбинации, плоская и изогнутая поверхность, обучение представлений, инженерия признаков | 2-1 ~ 2-7 | AR 2.89 против LSTM 0.82 → победа Бота |
| Часть 3 | Скрытые состояния, многомерность и ирония слова «нейронный» — HMM и LSTM, трюк ядра, сначала базовая линия, выразительность и поиск, переобучение и сдержанность, коннектом | 3-1 ~ 3-7 | AR 3.08 против LSTM 2.97 → ничья (разрыв в пределах 5%) |

В конце части 3 запечатанный тест за 50 дней открывается один раз (LSTM 2.06, AR(30) 2.37). Вердикт по заранее установленному правилу (по валидации) не меняется.

## Что есть на страницах

- На каждой странице: заметки разговора с сохранением исходных реплик, расчёты, которые можно запустить прямо на странице (подгонка AR, скользящий прогноз, маленькие LSTM и MLP), всплывающие подсказки терминов, квизы для проверки (всего 178 вопросов)
- В конце каждой части — поединок: ассистентка-стажёрка Сия держит флажок судьи, а стажёрка Моа и кто-то из зрителей наблюдают
- Указатель знаний: 799 понятий, 1 126 связей (всего по 21 странице) · Пакет онтологии и библиографии: JSON-LD, Turtle, CSV, CSL-JSON, BibTeX, RIS
- В каждой части — код на Python (numpy, statsmodels, PyTorch), который повторяет числа со страницы
- Данные ряда продаж — учебная модель, а не реальные данные.

## Персонажи

| Название | Роль |
|---|---|
| Доктор | Объяснения и вердикты. Вердикт выносится по цифрам |
| Ассистент (Хару) | Ведёт опыты и объявляет цифры. Вердикты не выносит |
| Исследователь-дрозофила | Тот, кто сомневается. Смотрит сначала на базовую линию и валидацию |
| АбаБот | Тот, кто уверен. Ставит на высокую цифру |
| Стажёрка Сия | Судья поединка. Даёт старт и поднимает флажок с вердиктом |
| Стажёрка Моа | Поддерживает зрителей и ведёт их. По окончании поединка предлагает чай |
| Секрет X1·X2·X3 | Кто-то из зрителей (силуэт). Появляется по кнопке «Посмотреть секретных гостей» в оглавлении |

## Состав файлов

| Файлы | Содержание |
|---|---|
| `index.html` | Первый экран (переход к оглавлению) |
| `00_index.html` | Оглавление, список рядов продаж, правила поединка, набор для ведущего, персонажи |
| `00_answers.html` | Квизы: 178 вопросов с ответами и разбором (для печати) |
| `1_1_…html` ~ `3_7_…html` | Текст на 21 странице (один файл со всеми картинками) |
| `cover_manifest.json` | Обложки, онтология и статус переводов (для панели статуса) |
| `docs/` | Спецификация изображений по страницам, указания по обложке (`COVER_PROMPTS_timeseries.md`), указания по заголовку оглавления и миниатюрам (`THUMB_PROMPTS_timeseries.md`), записи индекса знаний |
| `assets/img/` | 4 обложки (оглавление и части 1–3, WebP 1600·960), фон заголовка оглавления, 21 миниатюра, превью для соцсетей, исходные PNG в `src/` |

Картинки созданы в Genspark (2026-11-11).

## Литература

1. Box & Jenkins (1970), Time Series Analysis: Forecasting and Control
2. Hyndman & Athanasopoulos (2021), Forecasting: Principles and Practice (3rd ed.)
3. Hochreiter & Schmidhuber (1997), Long Short-Term Memory, Neural Computation
4. Gers, Schmidhuber & Cummins (2000), Learning to Forget: Continual Prediction with LSTM, Neural Computation
5. Rabiner (1989), A Tutorial on Hidden Markov Models and Selected Applications in Speech Recognition, Proceedings of the IEEE
6. Cortes & Vapnik (1995), Support-Vector Networks, Machine Learning
7. Aizerman, Braverman & Rozonoer (1964), Theoretical Foundations of the Potential Function Method in Pattern Recognition Learning
8. Rumelhart, Hinton & Williams (1986), Learning Representations by Back-Propagating Errors, Nature
9. Makridakis, Spiliotis & Assimakopoulos (2018), The M4 Competition: Results, Findings, Conclusion and Way Forward, IJF
10. Makridakis, Spiliotis & Assimakopoulos (2020), The M4 Competition: 100,000 Time Series and 61 Forecasting Methods, IJF
11. Smyl et al. (2018), M4 Forecasting Competition: Introducing a New Hybrid ES-RNN Model, Uber Engineering Blog
12. Dorkenwald et al. (2024), Neuronal Wiring Diagram of an Adult Brain, Nature
13. Balasubramanian (2021), Brain Power, PNAS

## Лицензия

- Текст: [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/deed.zh-hans)
- Персонажи (Доктор · ассистент Хару · Исследователь-дрозофила · АбаБот · стажёрка Сия · стажёрка Моа · секретные X1–X3): имена, описания и изображения принадлежат автору Ahn Sangsun и не могут использоваться без разрешения.

## Инструменты

- Панель объяснений: [ahnboat_lab_explainer](https://github.com/adminmrobo/ahnboat_lab_explainer) (ai-lab-explainer, пакет персонажей 1.4)
- Изображения персонажей: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (86d04ac)

---

<a id="en"></a>

# Time-Series Trilogy — ARIMA and LSTM

Is a 14-day lookback the same thing as a 14-day window? A lab explainer dashboard in 3 parts and 21 pages, from how many days to look back to hidden states, higher dimensions and the irony of the name "neural".

Only the **Korean edition** is available right now. The series was fully rewritten on 2026-11-11 with the latest lab skill; the earlier translated editions were taken down and will be rebuilt after the Korean edition is reviewed. Start here: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.ru.html).

Characters: Professor, Assistant (Haru), Fruit Fly Researcher, AbaBot, intern Sia (duel referee), intern Moa (audience, guide) and three unrevealed silhouettes X1–X3 (audience). Text: CC BY-NC 4.0. Character names, settings and artwork © Ahn Sangsun; not to be used without permission.

---

<a id="zh"></a>

# 时间序列三部曲 — ARIMA 与 LSTM

回看 14 天的 lookback 和 14 天的 window 是一回事吗？这是一套分 3 部、共 21 页的研究室讲解仪表板。

目前只有**韩语版**。本系列已于 2026-11-11 用最新的研究室技能全面重写，原有外语版已下架，韩语版审阅完成后会重新制作。入口：[00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.ru.html)。

登场人物：博士、助手（Haru）、果蝇研究员、算盘宝、实习生 西娅（对决裁判）、实习生 茉雅（观众席·引导），以及未公开的剪影 X1~X3（观众）。文字：CC BY-NC 4.0。角色名称、设定和图画的著作权属于 Ahn Sangsun，未经许可不得使用。

---

<a id="ja"></a>

# 時系列三部作 — ARIMA と LSTM

14日の lookback と 14日の window は同じものでしょうか。3部21ページでたどる研究室の解説ダッシュボードです。

現在は**韓国語版のみ**です。2026-11-11 に最新の研究室スキルで全面的に書き直し、以前の外国語版は取り下げました。韓国語版の確認が終わってから作り直します。入口：[00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.ru.html)。

登場人物：博士、助手（Haru）、ショウジョウバエ研究員、アバボット、インターンのシア（対決の審判）、インターンのモア（観客席・案内）、未公開のシルエット X1〜X3（観客）。文章：CC BY-NC 4.0。キャラクターの名前・設定・絵の著作権は Ahn Sangsun にあり、許可なく使うことはできません。

---

<a id="uz"></a>

# Vaqt qatorlari trilogiyasi — ARIMA va LSTM

14 kunlik lookback bilan 14 kunlik window bir narsami? 3 qism, 21 sahifadan iborat laboratoriya tushuntirish paneli.

Hozircha faqat **koreyscha nusxa** mavjud. Seriya 2026-11-11 da eng yangi laboratoriya koʻnikmasi bilan toʻliq qayta yozildi; avvalgi tarjimalar olib tashlandi va koreyscha nusxa koʻrib chiqilgach qayta tayyorlanadi. Boshlash: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.ru.html).

Qahramonlar: Professor, Yordamchi (Haru), Meva pashshasi tadqiqotchi, AbaBot, stajyor Sia (bellashuv hakami), stajyor Moa (tomoshabinlar, yoʻl koʻrsatuvchi) va oshkor qilinmagan uchta siluet X1–X3 (tomoshabinlar). Matn: CC BY-NC 4.0. Qahramonlar nomlari, tavsiflari va rasmlariga mualliflik huquqi Ahn Sangsunga tegishli; ruxsatsiz foydalanish mumkin emas.

---

<a id="ru"></a>

# Трилогия о временных рядах — ARIMA и LSTM

Ретроспектива (lookback) в 14 дней и окно (window) в 14 дней — это одно и то же? Учебная панель лаборатории из 3 частей и 21 страницы.

Сейчас доступна только **корейская версия**. 2026-11-11 серия полностью переписана по новейшему навыку лаборатории; прежние переводы сняты и будут сделаны заново после проверки корейской версии. Начать: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.ru.html).

Персонажи: Профессор, Ассистент (Хару), Исследователь Дрозофила, АбаБот, стажёр Сия (судья поединка), стажёр Моа (зрители, гид) и три нераскрытых силуэта X1–X3 (зрители). Текст: CC BY-NC 4.0. Имена, описания и рисунки персонажей принадлежат правообладателю Ahn Sangsun; использование без разрешения запрещено.

---

<a id="vi"></a>

# Bộ ba chuỗi thời gian — ARIMA và LSTM

Lookback 14 ngày và window 14 ngày có phải là một? Bảng điều khiển giải thích của phòng thí nghiệm gồm 3 phần, 21 trang.

Hiện chỉ có **bản tiếng Hàn**. Ngày 2026-11-11 bộ bài đã được viết lại toàn bộ theo kỹ năng phòng thí nghiệm mới nhất; các bản dịch cũ đã được gỡ xuống và sẽ được làm lại sau khi bản tiếng Hàn được duyệt. Bắt đầu: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.ru.html).

Nhân vật: Giáo sư, Trợ lý (Haru), Nhà nghiên cứu Ruồi giấm, AbaBot, thực tập sinh Sia (trọng tài cuộc đấu), thực tập sinh Moa (khán đài, hướng dẫn) và ba bóng đen chưa công bố X1–X3 (khán giả). Văn bản: CC BY-NC 4.0. Tên, thiết lập và hình vẽ các nhân vật thuộc quyền tác giả của Ahn Sangsun; không được sử dụng khi chưa được phép.

---

<a id="vi"></a>

![Bìa bộ ba chuỗi thời gian](assets/img/cover_index.webp)

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Bộ ba chuỗi thời gian — ARIMA và LSTM

Lookback 14 ngày và cửa sổ 14 ngày có phải là một? Trên cùng một cửa sổ, ARIMA tìm trung bình có trọng số còn LSTM tìm cách kết hợp. Từ việc chọn xem bao nhiêu ngày quay lại, qua trạng thái ẩn, không gian chiều cao, cho đến cái nghịch lý của cái tên "thần kinh", đây là bảng điều khiển giải thích của phòng nghiên cứu theo 21 trang Phần 3.

- Trang web: https://adminmrobo.github.io/timeseries-trilogy/00_answers.vi.html
- Mục lục: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.vi.html) · Đáp án quiz: [00_answers.html](https://adminmrobo.github.io/timeseries-trilogy/00_answers.vi.html)
- Bài viết · Ahn Sangsun (Giám đốc điều hành M-Robo) · Có sự hỗ trợ của AI

## Ngôn ngữ

Hiện chỉ có **bản tiếng Hàn**. Ngày 2026-11-11, khi viết lại toàn bộ theo kỹ năng mới nhất của phòng nghiên cứu, các bản ngoại ngữ cũ (tiếng Anh, Trung, Nhật, Uzbek, Nga, Việt) đã được gỡ xuống; sẽ làm lại khi bản tiếng Hàn được duyệt xong.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `00_index.html` | [Xem ngay](https://adminmrobo.github.io/timeseries-trilogy/00_index.html) |
<!-- /i18n:langtable -->

## Sẽ học được gì

| Phần | Chủ đề | Trang | Kết quả trận đấu (MAE kiểm định, vạn won) |
|---|---|---|---|
| Phần 1 | Cần quay lại bao nhiêu ngày — lookback·cửa sổ, chia huấn luyện·kiểm định·kiểm tra, AR(14) từng bước, một lần vs trượt dần, ba tuyển thủ 7·14·30, số mẫu huấn luyện | 1-1 ~ 1-7 | AR(14) 3,16 vs AR(30) 2,74 → AbaBot thắng |
| Phần 2 | Cùng một cửa sổ, khác cách nghĩ — kiểu máy tính vs kiểu đọc hiểu, cổng LSTM, kết hợp có trọng số vs phi tuyến, mặt phẳng vs mặt cong, học biểu diễn, kỹ thuật đặc trưng | 2-1 ~ 2-7 | AR 2,89 vs LSTM 0,82 → AbaBot thắng |
| Phần 3 | Trạng thái ẩn, không gian cao chiều, và nghịch lý của cái tên "thần kinh" — HMM và LSTM, thủ thuật nhân, đường cơ sở trước, biểu đạt và thăm dò, quá khớp và tiết chế, connectome | 3-1 ~ 3-7 | AR 3,08 vs LSTM 2,97 → hòa (chênh lệch trong 5%) |

Ở cuối Phần 3, bài kiểm tra 50 ngày đã niêm phong sẽ được mở đúng một lần (LSTM 2,06, AR(30) 2,37). Phán quyết không thay đổi theo quy tắc đặt trước (tiêu chí kiểm định).

## Những gì có trong trang

- Mỗi trang: ghi chú hội thoại giữ lại lời thoại gốc, phép tính chạy trực tiếp trong trang (khớp AR, dự đoán trượt, LSTM·MLP nhỏ), bong bóng giải thích thuật ngữ, quiz kiểm tra (tổng 178 câu)
- Mỗi phần kết thúc bằng một trận đấu: thực tập sinh Sia cầm cờ trọng tài, thực tập sinh Moa và những người trên khán đài theo dõi
- Chỉ mục tri thức: 799 khái niệm, 1.126 quan hệ (tổng 21 trang) · Gói bản thể học·thư mục: JSON-LD, Turtle, CSV, CSL-JSON, BibTeX, RIS
- Mỗi phần có mã Python (numpy·statsmodels·PyTorch) — tái tạo đúng các con số trên trang
- Dữ liệu chuỗi doanh thu là mô hình minh họa, không phải dữ liệu thực.

## Nhân vật

| Tên | Vai trò |
|---|---|
| Tiến sĩ | Giải thích và phán quyết. Phán quyết theo con số |
| Trợ lý (Haru) | Tiến hành thí nghiệm và công bố số liệu. Không phán quyết |
| Nhà nghiên cứu Ruồi giấm | Bên hoài nghi. Luôn xem đường cơ sở và kiểm định trước |
| AbaBot | Bên tự tin. Đặt cược vào con số cao |
| Thực tập sinh Sia | Trọng tài trận đấu. Cầm cờ ra hiệu bắt đầu và xác nhận phán quyết |
| Thực tập sinh Moa | Cổ vũ và hướng dẫn trên khán đài. Sau trận mời trà |
| Bí mật X1·X2·X3 | Ai đó trên khán đài (bóng đen). Phải bấm nút "Xem thành viên bí mật" ở mục lục mới thấy |

## Cấu trúc tệp

| Tệp | Nội dung |
|---|---|
| `index.html` | Trang đầu (chuyển sang mục lục) |
| `00_index.html` | Mục lục, danh sách chuỗi doanh thu, quy tắc trận đấu, bộ công cụ giảng viên, nhân vật |
| `00_answers.html` | Đáp án quiz 178 câu (bản in) |
| `1_1_…html` ~ `3_7_…html` | Nội dung chính 21 trang (tệp đơn chứa toàn bộ hình ảnh) |
| `cover_manifest.json` | Bìa·gói ontology·danh sách trạng thái dịch (cho bảng trạng thái) |
| `docs/` | Đặc tả hình ảnh từng trang, chỉ dẫn bìa (`COVER_PROMPTS_timeseries.md`), chỉ dẫn đầu mục lục và ảnh thu nhỏ (`THUMB_PROMPTS_timeseries.md`), mục đăng ký chỉ mục tri thức |
| `assets/img/` | 4 ảnh bìa (mục lục, Phần 1~3, WebP 1600·960), nền đầu mục lục, 21 ảnh thu nhỏ, ảnh xem trước chia sẻ, bản PNG gốc trong `src/` |

Hình ảnh được tạo bằng Genspark (2026-11-11).

## Tài liệu tham khảo

1. Box & Jenkins (1970), Time Series Analysis: Forecasting and Control
2. Hyndman & Athanasopoulos (2021), Forecasting: Principles and Practice (3rd ed.)
3. Hochreiter & Schmidhuber (1997), Long Short-Term Memory, Neural Computation
4. Gers, Schmidhuber & Cummins (2000), Learning to Forget: Continual Prediction with LSTM, Neural Computation
5. Rabiner (1989), A Tutorial on Hidden Markov Models and Selected Applications in Speech Recognition, Proceedings of the IEEE
6. Cortes & Vapnik (1995), Support-Vector Networks, Machine Learning
7. Aizerman, Braverman & Rozonoer (1964), Theoretical Foundations of the Potential Function Method in Pattern Recognition Learning
8. Rumelhart, Hinton & Williams (1986), Learning Representations by Back-Propagating Errors, Nature
9. Makridakis, Spiliotis & Assimakopoulos (2018), The M4 Competition: Results, Findings, Conclusion and Way Forward, IJF
10. Makridakis, Spiliotis & Assimakopoulos (2020), The M4 Competition: 100,000 Time Series and 61 Forecasting Methods, IJF
11. Smyl et al. (2018), M4 Forecasting Competition: Introducing a New Hybrid ES-RNN Model, Uber Engineering Blog
12. Dorkenwald et al. (2024), Neuronal Wiring Diagram of an Adult Brain, Nature
13. Balasubramanian (2021), Brain Power, PNAS

## Giấy phép

- Bài viết: [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/deed.zh-hans)
- Nhân vật (Tiến sĩ · Trợ lý Haru · Nhà nghiên cứu Ruồi giấm · AbaBot · Thực tập sinh Sia · Thực tập sinh Moa · Bí mật X1~X3) thuộc quyền của tác giả Ahn Sangsun về tên gọi, thiết lập và hình vẽ; không được sử dụng khi chưa có sự cho phép.

## Công cụ đã dùng

- Bảng điều khiển giải thích: [ahnboat_lab_explainer](https://github.com/adminmrobo/ahnboat_lab_explainer) (ai-lab-explainer, bộ nhân vật 1.4)
- Hình nhân vật: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (86d04ac)

---

<a id="en"></a>

# Time-Series Trilogy — ARIMA and LSTM

Is a 14-day lookback the same thing as a 14-day window? A lab explainer dashboard in 3 parts and 21 pages, from how many days to look back to hidden states, higher dimensions and the irony of the name "neural".

Only the **Korean edition** is available right now. The series was fully rewritten on 2026-11-11 with the latest lab skill; the earlier translated editions were taken down and will be rebuilt after the Korean edition is reviewed. Start here: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.vi.html).

Characters: Professor, Assistant (Haru), Fruit Fly Researcher, AbaBot, intern Sia (duel referee), intern Moa (audience, guide) and three unrevealed silhouettes X1–X3 (audience). Text: CC BY-NC 4.0. Character names, settings and artwork © Ahn Sangsun; not to be used without permission.

---

<a id="zh"></a>

# 时间序列三部曲 — ARIMA 与 LSTM

回看 14 天的 lookback 和 14 天的 window 是一回事吗？这是一套分 3 部、共 21 页的研究室讲解仪表板。

目前只有**韩语版**。本系列已于 2026-11-11 用最新的研究室技能全面重写，原有外语版已下架，韩语版审阅完成后会重新制作。入口：[00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.vi.html)。

登场人物：博士、助手（Haru）、果蝇研究员、算盘宝、实习生 西娅（对决裁判）、实习生 茉雅（观众席·引导），以及未公开的剪影 X1~X3（观众）。文字：CC BY-NC 4.0。角色名称、设定和图画的著作权属于 Ahn Sangsun，未经许可不得使用。

---

<a id="ja"></a>

# 時系列三部作 — ARIMA と LSTM

14日の lookback と 14日の window は同じものでしょうか。3部21ページでたどる研究室の解説ダッシュボードです。

現在は**韓国語版のみ**です。2026-11-11 に最新の研究室スキルで全面的に書き直し、以前の外国語版は取り下げました。韓国語版の確認が終わってから作り直します。入口：[00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.vi.html)。

登場人物：博士、助手（Haru）、ショウジョウバエ研究員、アバボット、インターンのシア（対決の審判）、インターンのモア（観客席・案内）、未公開のシルエット X1〜X3（観客）。文章：CC BY-NC 4.0。キャラクターの名前・設定・絵の著作権は Ahn Sangsun にあり、許可なく使うことはできません。

---

<a id="uz"></a>

# Vaqt qatorlari trilogiyasi — ARIMA va LSTM

14 kunlik lookback bilan 14 kunlik window bir narsami? 3 qism, 21 sahifadan iborat laboratoriya tushuntirish paneli.

Hozircha faqat **koreyscha nusxa** mavjud. Seriya 2026-11-11 da eng yangi laboratoriya koʻnikmasi bilan toʻliq qayta yozildi; avvalgi tarjimalar olib tashlandi va koreyscha nusxa koʻrib chiqilgach qayta tayyorlanadi. Boshlash: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.vi.html).

Qahramonlar: Professor, Yordamchi (Haru), Meva pashshasi tadqiqotchi, AbaBot, stajyor Sia (bellashuv hakami), stajyor Moa (tomoshabinlar, yoʻl koʻrsatuvchi) va oshkor qilinmagan uchta siluet X1–X3 (tomoshabinlar). Matn: CC BY-NC 4.0. Qahramonlar nomlari, tavsiflari va rasmlariga mualliflik huquqi Ahn Sangsunga tegishli; ruxsatsiz foydalanish mumkin emas.

---

<a id="ru"></a>

# Трилогия о временных рядах — ARIMA и LSTM

Ретроспектива (lookback) в 14 дней и окно (window) в 14 дней — это одно и то же? Учебная панель лаборатории из 3 частей и 21 страницы.

Сейчас доступна только **корейская версия**. 2026-11-11 серия полностью переписана по новейшему навыку лаборатории; прежние переводы сняты и будут сделаны заново после проверки корейской версии. Начать: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.vi.html).

Персонажи: Профессор, Ассистент (Хару), Исследователь Дрозофила, АбаБот, стажёр Сия (судья поединка), стажёр Моа (зрители, гид) и три нераскрытых силуэта X1–X3 (зрители). Текст: CC BY-NC 4.0. Имена, описания и рисунки персонажей принадлежат правообладателю Ahn Sangsun; использование без разрешения запрещено.

---

<a id="vi"></a>

# Bộ ba chuỗi thời gian — ARIMA và LSTM

Lookback 14 ngày và window 14 ngày có phải là một? Bảng điều khiển giải thích của phòng thí nghiệm gồm 3 phần, 21 trang.

Hiện chỉ có **bản tiếng Hàn**. Ngày 2026-11-11 bộ bài đã được viết lại toàn bộ theo kỹ năng phòng thí nghiệm mới nhất; các bản dịch cũ đã được gỡ xuống và sẽ được làm lại sau khi bản tiếng Hàn được duyệt. Bắt đầu: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.vi.html).

Nhân vật: Giáo sư, Trợ lý (Haru), Nhà nghiên cứu Ruồi giấm, AbaBot, thực tập sinh Sia (trọng tài cuộc đấu), thực tập sinh Moa (khán đài, hướng dẫn) và ba bóng đen chưa công bố X1–X3 (khán giả). Văn bản: CC BY-NC 4.0. Tên, thiết lập và hình vẽ các nhân vật thuộc quyền tác giả của Ahn Sangsun; không được sử dụng khi chưa được phép.

---

<a id="ja"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

![Time Series Trilogy cover](assets/img/cover_index.webp)

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# 時系列3部作 — ARIMAとLSTM

Is the lookback of 14 days the same as the window of 14 days? Looking at the same window, ARIMA finds a weighted average while the LSTM finds a combination. Starting from how many days to look back, through hidden states and high dimensions to the irony of the name “neural,” this is a lab-explainer dashboard that follows the 21 pages of Part 3.

- Site: https://adminmrobo.github.io/timeseries-trilogy/00_answers.ja.html
- Index: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.ja.html) · Quiz answer collection: [00_answers.html](https://adminmrobo.github.io/timeseries-trilogy/00_answers.ja.html)
- Written by Ahn Sangsun (M-Robo Inc. CEO) · Made with AI assistance

## Languages

Right now there is **only the Korean edition**. With the full rewrite using the latest lab skill on 2026-11-11, the earlier foreign-language editions (English, Chinese, Japanese, Uzbek, Russian, Vietnamese) were taken down, and they will be rebuilt once the Korean edition review is done.

<!-- i18n:langtable -->
| Languages | File name | Open directly |
|---|---|---|
| 한국어 | `00_index.html` | [Open directly](https://adminmrobo.github.io/timeseries-trilogy/00_index.html) |
<!-- /i18n:langtable -->

## What you will learn

| 部 | Topic | ページ | 対決結果（検証MAE、万ウォン） |
|---|---|---|---|
| 第1部 | How many days to look back — lookback and window, splitting training/validation/test, AR(14) one step at a time, all-at-once vs rolling, three contenders 7·14·30, number of training samples | 1-1 ~ 1-7 | AR(14) 3.16 vs AR(30) 2.74 → Abacus-bot wins |
| 第2部 | Same window, different thinking — calculator-type vs reader-type, LSTM gates, weighted sum vs nonlinear combination, flat surface vs curved surface, representation learning, feature engineering | 2-1 ~ 2-7 | AR 2.89 vs LSTM 0.82 → Abacus-bot wins |
| 第3部 | Hidden states, high dimensions, and the irony of “neural” — HMM and LSTM, kernel trick, baseline first, expressiveness and search, overfitting and restraint, connectome | 3-1 ~ 3-7 | AR 3.08 vs LSTM 2.97 → draw (gap within 5%) |

At the end of Part 3, the sealed 50-day test is opened once (LSTM 2.06, AR(30) 2.37). The verdict is not changed from the pre-set rule (validation basis).

## What the pages contain

- Each page: conversation notes that keep the original dialogue, calculations you can run right on the page (AR fitting, rolling forecast, small LSTM and MLP), term speech bubbles, check quizzes (178 questions in total)
- Each part ends with a match: intern Sia raises the referee flag, while intern Moa and someone in the audience watch
- 知識索引：概念799件、関係1,126件（21ページ合計）· オントロジー・書誌パッケージ：JSON-LD、Turtle、CSV、CSL-JSON、BibTeX、RIS
- Python code for each part (numpy · statsmodels · PyTorch) — recreates the page's numbers as-is
- The sales record data is a model made for explanation and is not real data.

## 登場人物

| 名前 | Role |
|---|---|
| Doctor | Explanation and verdicts. Verdicts follow the numbers |
| Assistant (Haru) | Runs experiments and announces numbers. Does not give verdicts |
| Fruit fly researcher | The skeptic. Checks the baseline and validation first |
| Abacus-bot | The confident one. Bets on high numbers |
| Intern Sia | Match referee. Start signal and verdict-check flag |
| Intern Moa | Audience cheering and guidance. Offers tea when the match ends |
| Unreleased X1·X2·X3 | Someone in the audience (silhouette). Appears after pressing the "View unreleased family" button on the index |

## File layout

| ファイル | 内容 |
|---|---|
| `index.html` | Front page (moves to index) |
| `00_index.html` | Index, sales record list, match rules, instructor kit, characters |
| `00_answers.html` | Quiz 178 questions with answers and explanations (for printing) |
| `1_1_…html` ~ `3_7_…html` | Main text 21 pages (single file with all figures) |
| `cover_manifest.json` | Cover, ontology, translation status list (for the status board) |
| `docs/` | Per-page image specs, cover prompts (`COVER_PROMPTS_timeseries.md`), index head and thumbnail prompts (`THUMB_PROMPTS_timeseries.md`), knowledge index entries |
| `assets/img/` | 4 covers (index, Parts 1–3, 1600·960 WebP), index head background, 21 thumbnails, share preview, original PNGs received in `src/` |

Figures were made with Genspark (2026-11-11).

## References

1. Box & Jenkins (1970), Time Series Analysis: Forecasting and Control
2. Hyndman & Athanasopoulos (2021), Forecasting: Principles and Practice (3rd ed.)
3. Hochreiter & Schmidhuber (1997), Long Short-Term Memory, Neural Computation
4. Gers, Schmidhuber & Cummins (2000), Learning to Forget: Continual Prediction with LSTM, Neural Computation
5. Rabiner (1989), A Tutorial on Hidden Markov Models and Selected Applications in Speech Recognition, Proceedings of the IEEE
6. Cortes & Vapnik (1995), Support-Vector Networks, Machine Learning
7. Aizerman, Braverman & Rozonoer (1964), Theoretical Foundations of the Potential Function Method in Pattern Recognition Learning
8. Rumelhart, Hinton & Williams (1986), Learning Representations by Back-Propagating Errors, Nature
9. Makridakis, Spiliotis & Assimakopoulos (2018), The M4 Competition: Results, Findings, Conclusion and Way Forward, IJF
10. Makridakis, Spiliotis & Assimakopoulos (2020), The M4 Competition: 100,000 Time Series and 61 Forecasting Methods, IJF
11. Smyl et al. (2018), M4 Forecasting Competition: Introducing a New Hybrid ES-RNN Model, Uber Engineering Blog
12. Dorkenwald et al. (2024), Neuronal Wiring Diagram of an Adult Brain, Nature
13. Balasubramanian (2021), Brain Power, PNAS

## License

- Text: [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/deed.ja)
- The characters (Doctor · Assistant Haru · Fruit fly researcher · Abacus-bot · Intern Sia · Intern Moa · Unreleased X1–X3) — their names, settings, and art are owned by the rights holder Ahn Sangsun and may not be used without permission.

## Tools used

- Explainer dashboard: [ahnboat_lab_explainer](https://github.com/adminmrobo/ahnboat_lab_explainer) (ai-lab-explainer, character pack 1.4)
- Character art: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (86d04ac)

---

<a id="en"></a>

# Time-Series Trilogy — ARIMA and LSTM

Is a 14-day lookback the same thing as a 14-day window? A lab explainer dashboard in 3 parts and 21 pages, from how many days to look back to hidden states, higher dimensions and the irony of the name "neural".

Only the **Korean edition** is available right now. The series was fully rewritten on 2026-11-11 with the latest lab skill; the earlier translated editions were taken down and will be rebuilt after the Korean edition is reviewed. Start here: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.ja.html).

Characters: Professor, Assistant (Haru), Fruit Fly Researcher, AbaBot, intern Sia (duel referee), intern Moa (audience, guide) and three unrevealed silhouettes X1–X3 (audience). Text: CC BY-NC 4.0. Character names, settings and artwork © Ahn Sangsun; not to be used without permission.

---

<a id="zh"></a>

# 时间序列三部曲 — ARIMA 与 LSTM

回看 14 天的 lookback 和 14 天的 window 是一回事吗？这是一套分 3 部、共 21 页的研究室讲解仪表板。

目前只有**韩语版**。本系列已于 2026-11-11 用最新的研究室技能全面重写，原有外语版已下架，韩语版审阅完成后会重新制作。入口：[00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.ja.html)。

登场人物：博士、助手（Haru）、果蝇研究员、算盘宝、实习生 西娅（对决裁判）、实习生 茉雅（观众席·引导），以及未公开的剪影 X1~X3（观众）。文字：CC BY-NC 4.0。角色名称、设定和图画的著作权属于 Ahn Sangsun，未经许可不得使用。

---

<a id="ja"></a>

# 時系列三部作 — ARIMA と LSTM

14日の lookback と 14日の window は同じものでしょうか。3部21ページでたどる研究室の解説ダッシュボードです。

現在は**韓国語版のみ**です。2026-11-11 に最新の研究室スキルで全面的に書き直し、以前の外国語版は取り下げました。韓国語版の確認が終わってから作り直します。入口：[00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.ja.html)。

登場人物：博士、助手（Haru）、ショウジョウバエ研究員、アバボット、インターンのシア（対決の審判）、インターンのモア（観客席・案内）、未公開のシルエット X1〜X3（観客）。文章：CC BY-NC 4.0。キャラクターの名前・設定・絵の著作権は Ahn Sangsun にあり、許可なく使うことはできません。

---

<a id="uz"></a>

# Vaqt qatorlari trilogiyasi — ARIMA va LSTM

14 kunlik lookback bilan 14 kunlik window bir narsami? 3 qism, 21 sahifadan iborat laboratoriya tushuntirish paneli.

Hozircha faqat **koreyscha nusxa** mavjud. Seriya 2026-11-11 da eng yangi laboratoriya koʻnikmasi bilan toʻliq qayta yozildi; avvalgi tarjimalar olib tashlandi va koreyscha nusxa koʻrib chiqilgach qayta tayyorlanadi. Boshlash: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.ja.html).

Qahramonlar: Professor, Yordamchi (Haru), Meva pashshasi tadqiqotchi, AbaBot, stajyor Sia (bellashuv hakami), stajyor Moa (tomoshabinlar, yoʻl koʻrsatuvchi) va oshkor qilinmagan uchta siluet X1–X3 (tomoshabinlar). Matn: CC BY-NC 4.0. Qahramonlar nomlari, tavsiflari va rasmlariga mualliflik huquqi Ahn Sangsunga tegishli; ruxsatsiz foydalanish mumkin emas.

---

<a id="ru"></a>

# Трилогия о временных рядах — ARIMA и LSTM

Ретроспектива (lookback) в 14 дней и окно (window) в 14 дней — это одно и то же? Учебная панель лаборатории из 3 частей и 21 страницы.

Сейчас доступна только **корейская версия**. 2026-11-11 серия полностью переписана по новейшему навыку лаборатории; прежние переводы сняты и будут сделаны заново после проверки корейской версии. Начать: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.ja.html).

Персонажи: Профессор, Ассистент (Хару), Исследователь Дрозофила, АбаБот, стажёр Сия (судья поединка), стажёр Моа (зрители, гид) и три нераскрытых силуэта X1–X3 (зрители). Текст: CC BY-NC 4.0. Имена, описания и рисунки персонажей принадлежат правообладателю Ahn Sangsun; использование без разрешения запрещено.

---

<a id="vi"></a>

# Bộ ba chuỗi thời gian — ARIMA và LSTM

Lookback 14 ngày và window 14 ngày có phải là một? Bảng điều khiển giải thích của phòng thí nghiệm gồm 3 phần, 21 trang.

Hiện chỉ có **bản tiếng Hàn**. Ngày 2026-11-11 bộ bài đã được viết lại toàn bộ theo kỹ năng phòng thí nghiệm mới nhất; các bản dịch cũ đã được gỡ xuống và sẽ được làm lại sau khi bản tiếng Hàn được duyệt. Bắt đầu: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.ja.html).

Nhân vật: Giáo sư, Trợ lý (Haru), Nhà nghiên cứu Ruồi giấm, AbaBot, thực tập sinh Sia (trọng tài cuộc đấu), thực tập sinh Moa (khán đài, hướng dẫn) và ba bóng đen chưa công bố X1–X3 (khán giả). Văn bản: CC BY-NC 4.0. Tên, thiết lập và hình vẽ các nhân vật thuộc quyền tác giả của Ahn Sangsun; không được sử dụng khi chưa được phép.

---

<a id="en"></a>

![Time Series Trilogy cover](assets/img/cover_index.webp)

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Time Series Trilogy — ARIMA and LSTM

Is lookback 14 days the same as window 14 days? On the same window, ARIMA finds a weighted average while the LSTM finds combinations. Starting from how many past days to look back, through hidden states and high dimensions, to the irony of the name "neural," this is a lab explainer dashboard that follows the 21 pages of Part 3.

- Site: https://adminmrobo.github.io/timeseries-trilogy/00_answers.en.html
- Index: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.en.html) · Quiz answer key: [00_answers.html](https://adminmrobo.github.io/timeseries-trilogy/00_answers.en.html)
- Article · Ahn Sangsun (CEO, M-Robo Inc.) · Drafted with AI assistance

## Language

Only the **Korean edition** exists for now. With the latest lab skill of 2026-11-11 the whole series was rewritten, and the earlier foreign-language editions (English, Chinese, Japanese, Uzbek, Russian, Vietnamese) were taken down. They will be rebuilt after the Korean edition is reviewed.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `00_index.html` | [Open](https://adminmrobo.github.io/timeseries-trilogy/00_index.html) |
<!-- /i18n:langtable -->

## What you will learn

| Part | Topic | Pages | Showdown result (validation MAE, 10,000 won) |
|---|---|---|---|
| Part 1 | How many past days to look back — lookback and window, splitting train/validation/test, AR(14) one step at a time, all at once vs rolling, three contenders 7·14·30, training sample count | 1-1 ~ 1-7 | AR(14) 3.16 vs AR(30) 2.74 → AbaBot wins |
| Part 2 | Same window, different thinking — calculator vs reader, LSTM gates, weighted sum vs nonlinear combination, flat vs curved surface, representation learning, feature engineering | 2-1 ~ 2-7 | AR 2.89 vs LSTM 0.82 → AbaBot wins |
| Part 3 | Hidden states, high dimensions, and the irony of "neural" — HMM and LSTM, the kernel trick, baseline first, expressiveness and search, overfitting and restraint, connectome | 3-1 ~ 3-7 | AR 3.08 vs LSTM 2.97 → tie (gap within 5%) |

At the end of Part 3 the sealed 50-day test is opened once (LSTM 2.06, AR(30) 2.37). The verdict is not changed from the pre-set rule (validation criterion).

## What the pages contain

- Each page: conversation notes that keep the original dialogue, calculations you run right on the page (AR fitting, rolling forecast, small LSTM and MLP), term callouts, check quizzes (178 questions in total)
- Each part ends with a showdown: Intern Sia holds the referee flag, Intern Moa and some people in the gallery watch
- Knowledge index: 799 concepts, 1,126 relations (21 pages total) · Ontology & bibliography package: JSON-LD, Turtle, CSV, CSL-JSON, BibTeX, RIS
- Python code for each part (numpy · statsmodels · PyTorch) — rebuilds the numbers on the pages as they are
- The sales-record data is a model made for explanation and is not real data.

## Characters

| Name | Role |
|---|---|
| Doctor | Explanation and verdicts. Verdicts follow the numbers |
| Assistant (Haru) | Runs the experiments and announces numbers. Does not judge |
| Fruit Fly Researcher | The skeptic. Looks at baselines and validation first |
| AbaBot | The confident one. Bets on high numbers |
| Intern Sia | Showdown referee. Gives the start signal and raises the verdict flag |
| Intern Moa | Gallery cheers and guidance. Offers tea when the showdown ends |
| Secret X1·X2·X3 | Someone in the gallery (silhouette). Appears after pressing the "View secret family" button on the index |

## File layout

| Files | Content |
|---|---|
| `index.html` | Front page (moves to the index) |
| `00_index.html` | Index, sales-record list, showdown rules, lecturer kit, characters |
| `00_answers.html` | Quiz answers with explanations for all 178 questions (for printing) |
| `1_1_…html` ~ `3_7_…html` | Main text, 21 pages (single file with all figures) |
| `cover_manifest.json` | Cover, ontology, translation status list (for the status board) |
| `docs/` | Per-page image specs, cover prompts (`COVER_PROMPTS_timeseries.md`), index head and thumbnail prompts (`THUMB_PROMPTS_timeseries.md`), knowledge-index entries |
| `assets/img/` | Four covers (index, Parts 1–3; 1600·960 WebP), index head background, 21 thumbnails, share preview, and the original PNGs in `src/` |

Images were made with Genspark (2026-11-11).

## References

1. Box & Jenkins (1970), Time Series Analysis: Forecasting and Control
2. Hyndman & Athanasopoulos (2021), Forecasting: Principles and Practice (3rd ed.)
3. Hochreiter & Schmidhuber (1997), Long Short-Term Memory, Neural Computation
4. Gers, Schmidhuber & Cummins (2000), Learning to Forget: Continual Prediction with LSTM, Neural Computation
5. Rabiner (1989), A Tutorial on Hidden Markov Models and Selected Applications in Speech Recognition, Proceedings of the IEEE
6. Cortes & Vapnik (1995), Support-Vector Networks, Machine Learning
7. Aizerman, Braverman & Rozonoer (1964), Theoretical Foundations of the Potential Function Method in Pattern Recognition Learning
8. Rumelhart, Hinton & Williams (1986), Learning Representations by Back-Propagating Errors, Nature
9. Makridakis, Spiliotis & Assimakopoulos (2018), The M4 Competition: Results, Findings, Conclusion and Way Forward, IJF
10. Makridakis, Spiliotis & Assimakopoulos (2020), The M4 Competition: 100,000 Time Series and 61 Forecasting Methods, IJF
11. Smyl et al. (2018), M4 Forecasting Competition: Introducing a New Hybrid ES-RNN Model, Uber Engineering Blog
12. Dorkenwald et al. (2024), Neuronal Wiring Diagram of an Adult Brain, Nature
13. Balasubramanian (2021), Brain Power, PNAS

## License

- Text: [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/deed.ja)
- The names, settings, and artwork of the characters (Doctor · Assistant Haru · Fruit Fly Researcher · AbaBot · Intern Sia · Intern Moa · Secret X1–X3) belong to the author, Ahn Sangsun, and may not be used without permission.

## Tools used

- Explainer dashboard: [ahnboat_lab_explainer](https://github.com/adminmrobo/ahnboat_lab_explainer) (ai-lab-explainer, character pack 1.4)
- Character art: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (86d04ac)

---

<a id="en"></a>

# Time-Series Trilogy — ARIMA and LSTM

Is a 14-day lookback the same thing as a 14-day window? A lab explainer dashboard in 3 parts and 21 pages, from how many days to look back to hidden states, higher dimensions and the irony of the name "neural".

Only the **Korean edition** is available right now. The series was fully rewritten on 2026-11-11 with the latest lab skill; the earlier translated editions were taken down and will be rebuilt after the Korean edition is reviewed. Start here: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.en.html).

Characters: Professor, Assistant (Haru), Fruit Fly Researcher, AbaBot, intern Sia (duel referee), intern Moa (audience, guide) and three unrevealed silhouettes X1–X3 (audience). Text: CC BY-NC 4.0. Character names, settings and artwork © Ahn Sangsun; not to be used without permission.

---

<a id="zh"></a>

# 时间序列三部曲 — ARIMA 与 LSTM

回看 14 天的 lookback 和 14 天的 window 是一回事吗？这是一套分 3 部、共 21 页的研究室讲解仪表板。

目前只有**韩语版**。本系列已于 2026-11-11 用最新的研究室技能全面重写，原有外语版已下架，韩语版审阅完成后会重新制作。入口：[00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.en.html)。

登场人物：博士、助手（Haru）、果蝇研究员、算盘宝、实习生 西娅（对决裁判）、实习生 茉雅（观众席·引导），以及未公开的剪影 X1~X3（观众）。文字：CC BY-NC 4.0。角色名称、设定和图画的著作权属于 Ahn Sangsun，未经许可不得使用。

---

<a id="ja"></a>

# 時系列三部作 — ARIMA と LSTM

14日の lookback と 14日の window は同じものでしょうか。3部21ページでたどる研究室の解説ダッシュボードです。

現在は**韓国語版のみ**です。2026-11-11 に最新の研究室スキルで全面的に書き直し、以前の外国語版は取り下げました。韓国語版の確認が終わってから作り直します。入口：[00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.en.html)。

登場人物：博士、助手（Haru）、ショウジョウバエ研究員、アバボット、インターンのシア（対決の審判）、インターンのモア（観客席・案内）、未公開のシルエット X1〜X3（観客）。文章：CC BY-NC 4.0。キャラクターの名前・設定・絵の著作権は Ahn Sangsun にあり、許可なく使うことはできません。

---

<a id="uz"></a>

# Vaqt qatorlari trilogiyasi — ARIMA va LSTM

14 kunlik lookback bilan 14 kunlik window bir narsami? 3 qism, 21 sahifadan iborat laboratoriya tushuntirish paneli.

Hozircha faqat **koreyscha nusxa** mavjud. Seriya 2026-11-11 da eng yangi laboratoriya koʻnikmasi bilan toʻliq qayta yozildi; avvalgi tarjimalar olib tashlandi va koreyscha nusxa koʻrib chiqilgach qayta tayyorlanadi. Boshlash: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.en.html).

Qahramonlar: Professor, Yordamchi (Haru), Meva pashshasi tadqiqotchi, AbaBot, stajyor Sia (bellashuv hakami), stajyor Moa (tomoshabinlar, yoʻl koʻrsatuvchi) va oshkor qilinmagan uchta siluet X1–X3 (tomoshabinlar). Matn: CC BY-NC 4.0. Qahramonlar nomlari, tavsiflari va rasmlariga mualliflik huquqi Ahn Sangsunga tegishli; ruxsatsiz foydalanish mumkin emas.

---

<a id="ru"></a>

# Трилогия о временных рядах — ARIMA и LSTM

Ретроспектива (lookback) в 14 дней и окно (window) в 14 дней — это одно и то же? Учебная панель лаборатории из 3 частей и 21 страницы.

Сейчас доступна только **корейская версия**. 2026-11-11 серия полностью переписана по новейшему навыку лаборатории; прежние переводы сняты и будут сделаны заново после проверки корейской версии. Начать: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.en.html).

Персонажи: Профессор, Ассистент (Хару), Исследователь Дрозофила, АбаБот, стажёр Сия (судья поединка), стажёр Моа (зрители, гид) и три нераскрытых силуэта X1–X3 (зрители). Текст: CC BY-NC 4.0. Имена, описания и рисунки персонажей принадлежат правообладателю Ahn Sangsun; использование без разрешения запрещено.

---

<a id="vi"></a>

# Bộ ba chuỗi thời gian — ARIMA và LSTM

Lookback 14 ngày và window 14 ngày có phải là một? Bảng điều khiển giải thích của phòng thí nghiệm gồm 3 phần, 21 trang.

Hiện chỉ có **bản tiếng Hàn**. Ngày 2026-11-11 bộ bài đã được viết lại toàn bộ theo kỹ năng phòng thí nghiệm mới nhất; các bản dịch cũ đã được gỡ xuống và sẽ được làm lại sau khi bản tiếng Hàn được duyệt. Bắt đầu: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.en.html).

Nhân vật: Giáo sư, Trợ lý (Haru), Nhà nghiên cứu Ruồi giấm, AbaBot, thực tập sinh Sia (trọng tài cuộc đấu), thực tập sinh Moa (khán đài, hướng dẫn) và ba bóng đen chưa công bố X1–X3 (khán giả). Văn bản: CC BY-NC 4.0. Tên, thiết lập và hình vẽ các nhân vật thuộc quyền tác giả của Ahn Sangsun; không được sử dụng khi chưa được phép.

---

<a id="zh"></a>

![时间序列三部曲封面](assets/img/cover_index.webp)

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# 时间序列三部曲 —— ARIMA 与 LSTM

lookback 14 天和 window 14 天是同一回事吗？同一个窗口里，ARIMA 求加权平均，LSTM 寻找组合。从要回看多少天开始，一直讲到隐藏状态、高维，以及“神经”这个名字的讽刺，是一份 21 页第三部分的实验室解说仪表盘。

- 站点：https://adminmrobo.github.io/timeseries-trilogy/00_answers.zh.html
- 目录：[00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.zh.html) · 测验答案汇总：[00_answers.html](https://adminmrobo.github.io/timeseries-trilogy/00_answers.zh.html)
- 文 · 安尚善（M-Robo 公司 CEO）· AI 辅助制作

## 语言

目前**仅提供韩文版**。2026-11-11 用最新实验室技能全面重写，之前的外文版（英、中、日、乌兹别克、俄、越南）已下线，韩文版审阅完成后会重新制作。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `00_index.html` | [直接查看](https://adminmrobo.github.io/timeseries-trilogy/00_index.html) |
<!-- /i18n:langtable -->

## 将学到什么

| 部分 | 主题 | 页 | 对决结果（验证 MAE，万元） |
|---|---|---|---|
| 第 1 部分 | 要回看多少天 —— lookback·window、训练·验证·测试划分、AR(14) 逐步、一次性 vs 滚动、三位选手 7·14·30、训练样本数 | 1-1 ~ 1-7 | AR(14) 3.16 vs AR(30) 2.74 → 算盘宝胜 |
| 第 2 部分 | 同一个窗口，不同的想法 —— 计算器型 vs 阅读型、LSTM 门、加权和 vs 非线性组合、平坦的面 vs 弯曲的面、表示学习、特征工程 | 2-1 ~ 2-7 | AR 2.89 vs LSTM 0.82 → 算盘宝胜 |
| 第 3 部分 | 隐藏状态、高维，以及神经的讽刺 —— HMM 与 LSTM、核技巧、先设基线、表达力与探索、过拟合与节制、连接组 | 3-1 ~ 3-7 | AR 3.08 vs LSTM 2.97 → 平局（差距在 5% 以内） |

在第 3 部分结尾打开一次曾经封存的 50 天测试（LSTM 2.06，AR(30) 2.37）。判定不按结果改，仍遵循事先定好的规则（验证标准）。

## 页面包含的内容

- 每页：保留原始对话的对话笔记、页面内可直接运行的计算（AR 拟合、滚动预测、小型 LSTM·MLP）、术语气泡、确认测验（共 178 题）
- 每部分末页有对决：实习生西娅举着裁判旗，实习生茉雅和观众席上的人们观战
- 知识索引：概念799个，关系1,126条（21页合计） · 本体·文献包：JSON-LD, Turtle, CSV, CSL-JSON, BibTeX, RIS
- 每部分都有 Python 代码（numpy·statsmodels·PyTorch）——能原样重现页面上的数字
- 销售记录数据是为说明而制作的模拟数据，并非真实数据。

## 登场人物

| 名字 | 角色 |
|---|---|
| 博士 | 讲解与判定。判定以数字为准 |
| 助手（Haru） | 实验进行与公布数字。不做判定 |
| 果蝇研究员 | 持怀疑态度。先看基线和验证 |
| 算盘宝 | 充满自信。押注高分数 |
| 实习生西娅 | 对决裁判。发出开始信号与判定确认旗 |
| 实习生茉雅 | 观众席的应援与引导。对决结束后请大家喝茶 |
| 未公开 X1·X2·X3 | 观众席上的某人（剪影）。需点击目录中的“查看未公开家人”按钮才能看到 |

## 文件构成

| 文件 | 内容 |
|---|---|
| `index.html` | 首页（跳转到目录） |
| `00_index.html` | 目录、销售记录列表、对决规则、讲师套件、登场人物 |
| `00_answers.html` | 测验 178 题的答案与解析（打印版） |
| `1_1_…html` ~ `3_7_…html` | 正文 21 页（包含全部图片的单一文件） |
| `cover_manifest.json` | 封面·本体·翻译现状列表（用于现状看板） |
| `docs/` | 各页图片说明书、封面提示词（`COVER_PROMPTS_timeseries.md`）、目录头图与缩略图提示词（`THUMB_PROMPTS_timeseries.md`）、知识索引登记项 |
| `assets/img/` | 封面 4 张（目录·第 1~3 部分，1600·960 WebP）、目录头图背景、缩略图 21 张、分享预览图、`src/` 中保存的原始 PNG |

图片由 Genspark 生成（2026-11-11）。

## 参考文献

1. Box & Jenkins (1970), Time Series Analysis: Forecasting and Control
2. Hyndman & Athanasopoulos (2021), Forecasting: Principles and Practice (3rd ed.)
3. Hochreiter & Schmidhuber (1997), Long Short-Term Memory, Neural Computation
4. Gers, Schmidhuber & Cummins (2000), Learning to Forget: Continual Prediction with LSTM, Neural Computation
5. Rabiner (1989), A Tutorial on Hidden Markov Models and Selected Applications in Speech Recognition, Proceedings of the IEEE
6. Cortes & Vapnik (1995), Support-Vector Networks, Machine Learning
7. Aizerman, Braverman & Rozonoer (1964), Theoretical Foundations of the Potential Function Method in Pattern Recognition Learning
8. Rumelhart, Hinton & Williams (1986), Learning Representations by Back-Propagating Errors, Nature
9. Makridakis, Spiliotis & Assimakopoulos (2018), The M4 Competition: Results, Findings, Conclusion and Way Forward, IJF
10. Makridakis, Spiliotis & Assimakopoulos (2020), The M4 Competition: 100,000 Time Series and 61 Forecasting Methods, IJF
11. Smyl 等 (2018), M4 Forecasting Competition: Introducing a New Hybrid ES-RNN Model, Uber Engineering Blog
12. Dorkenwald 等 (2024), Neuronal Wiring Diagram of an Adult Brain, Nature
13. Balasubramanian (2021), Brain Power, PNAS

## 许可协议

- 文字：[CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/deed.ja)
- 角色（博士 · 助手 Haru · 果蝇研究员 · 算盘宝 · 实习生西娅 · 实习生茉雅 · 未公开 X1~X3）的名字、设定与插图版权归作者安尚善所有，未经许可不得使用。

## 制作工具

- 解说仪表盘：[ahnboat_lab_explainer](https://github.com/adminmrobo/ahnboat_lab_explainer)（ai-lab-explainer，角色包 1.4）
- 角色插图：[fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)（86d04ac）

---

<a id="en"></a>

# Time-Series Trilogy — ARIMA and LSTM

Is a 14-day lookback the same thing as a 14-day window? A lab explainer dashboard in 3 parts and 21 pages, from how many days to look back to hidden states, higher dimensions and the irony of the name "neural".

Only the **Korean edition** is available right now. The series was fully rewritten on 2026-11-11 with the latest lab skill; the earlier translated editions were taken down and will be rebuilt after the Korean edition is reviewed. Start here: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.zh.html).

Characters: Professor, Assistant (Haru), Fruit Fly Researcher, AbaBot, intern Sia (duel referee), intern Moa (audience, guide) and three unrevealed silhouettes X1–X3 (audience). Text: CC BY-NC 4.0. Character names, settings and artwork © Ahn Sangsun; not to be used without permission.

---

<a id="zh"></a>

# 时间序列三部曲 — ARIMA 与 LSTM

回看 14 天的 lookback 和 14 天的 window 是一回事吗？这是一套分 3 部、共 21 页的研究室讲解仪表板。

目前只有**韩语版**。本系列已于 2026-11-11 用最新的研究室技能全面重写，原有外语版已下架，韩语版审阅完成后会重新制作。入口：[00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.zh.html)。

登场人物：博士、助手（Haru）、果蝇研究员、算盘宝、实习生 西娅（对决裁判）、实习生 茉雅（观众席·引导），以及未公开的剪影 X1~X3（观众）。文字：CC BY-NC 4.0。角色名称、设定和图画的著作权属于 Ahn Sangsun，未经许可不得使用。

---

<a id="ja"></a>

# 時系列三部作 — ARIMA と LSTM

14日の lookback と 14日の window は同じものでしょうか。3部21ページでたどる研究室の解説ダッシュボードです。

現在は**韓国語版のみ**です。2026-11-11 に最新の研究室スキルで全面的に書き直し、以前の外国語版は取り下げました。韓国語版の確認が終わってから作り直します。入口：[00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.zh.html)。

登場人物：博士、助手（Haru）、ショウジョウバエ研究員、アバボット、インターンのシア（対決の審判）、インターンのモア（観客席・案内）、未公開のシルエット X1〜X3（観客）。文章：CC BY-NC 4.0。キャラクターの名前・設定・絵の著作権は Ahn Sangsun にあり、許可なく使うことはできません。

---

<a id="uz"></a>

# Vaqt qatorlari trilogiyasi — ARIMA va LSTM

14 kunlik lookback bilan 14 kunlik window bir narsami? 3 qism, 21 sahifadan iborat laboratoriya tushuntirish paneli.

Hozircha faqat **koreyscha nusxa** mavjud. Seriya 2026-11-11 da eng yangi laboratoriya koʻnikmasi bilan toʻliq qayta yozildi; avvalgi tarjimalar olib tashlandi va koreyscha nusxa koʻrib chiqilgach qayta tayyorlanadi. Boshlash: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.zh.html).

Qahramonlar: Professor, Yordamchi (Haru), Meva pashshasi tadqiqotchi, AbaBot, stajyor Sia (bellashuv hakami), stajyor Moa (tomoshabinlar, yoʻl koʻrsatuvchi) va oshkor qilinmagan uchta siluet X1–X3 (tomoshabinlar). Matn: CC BY-NC 4.0. Qahramonlar nomlari, tavsiflari va rasmlariga mualliflik huquqi Ahn Sangsunga tegishli; ruxsatsiz foydalanish mumkin emas.

---

<a id="ru"></a>

# Трилогия о временных рядах — ARIMA и LSTM

Ретроспектива (lookback) в 14 дней и окно (window) в 14 дней — это одно и то же? Учебная панель лаборатории из 3 частей и 21 страницы.

Сейчас доступна только **корейская версия**. 2026-11-11 серия полностью переписана по новейшему навыку лаборатории; прежние переводы сняты и будут сделаны заново после проверки корейской версии. Начать: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.zh.html).

Персонажи: Профессор, Ассистент (Хару), Исследователь Дрозофила, АбаБот, стажёр Сия (судья поединка), стажёр Моа (зрители, гид) и три нераскрытых силуэта X1–X3 (зрители). Текст: CC BY-NC 4.0. Имена, описания и рисунки персонажей принадлежат правообладателю Ahn Sangsun; использование без разрешения запрещено.

---

<a id="vi"></a>

# Bộ ba chuỗi thời gian — ARIMA và LSTM

Lookback 14 ngày và window 14 ngày có phải là một? Bảng điều khiển giải thích của phòng thí nghiệm gồm 3 phần, 21 trang.

Hiện chỉ có **bản tiếng Hàn**. Ngày 2026-11-11 bộ bài đã được viết lại toàn bộ theo kỹ năng phòng thí nghiệm mới nhất; các bản dịch cũ đã được gỡ xuống và sẽ được làm lại sau khi bản tiếng Hàn được duyệt. Bắt đầu: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.zh.html).

Nhân vật: Giáo sư, Trợ lý (Haru), Nhà nghiên cứu Ruồi giấm, AbaBot, thực tập sinh Sia (trọng tài cuộc đấu), thực tập sinh Moa (khán đài, hướng dẫn) và ba bóng đen chưa công bố X1–X3 (khán giả). Văn bản: CC BY-NC 4.0. Tên, thiết lập và hình vẽ các nhân vật thuộc quyền tác giả của Ahn Sangsun; không được sử dụng khi chưa được phép.

---

<a id="ja"></a>

![Time Series Trilogy cover](assets/img/cover_index.webp)

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# 時系列3部作 — ARIMAとLSTM

Is the lookback of 14 days the same as the window of 14 days? Looking at the same window, ARIMA finds a weighted average while the LSTM finds a combination. Starting from how many days to look back, through hidden states and high dimensions to the irony of the name “neural,” this is a lab-explainer dashboard that follows the 21 pages of Part 3.

- Site: https://adminmrobo.github.io/timeseries-trilogy/00_answers.ja.html
- Index: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.ja.html) · Quiz answer collection: [00_answers.html](https://adminmrobo.github.io/timeseries-trilogy/00_answers.ja.html)
- Written by Ahn Sangsun (M-Robo Inc. CEO) · Made with AI assistance

## Languages

Right now there is **only the Korean edition**. With the full rewrite using the latest lab skill on 2026-11-11, the earlier foreign-language editions (English, Chinese, Japanese, Uzbek, Russian, Vietnamese) were taken down, and they will be rebuilt once the Korean edition review is done.

<!-- i18n:langtable -->
| Languages | File name | Open directly |
|---|---|---|
| 한국어 | `00_index.html` | [Open directly](https://adminmrobo.github.io/timeseries-trilogy/00_index.html) |
<!-- /i18n:langtable -->

## What you will learn

| 部 | Topic | ページ | 対決結果（検証MAE、万ウォン） |
|---|---|---|---|
| 第1部 | How many days to look back — lookback and window, splitting training/validation/test, AR(14) one step at a time, all-at-once vs rolling, three contenders 7·14·30, number of training samples | 1-1 ~ 1-7 | AR(14) 3.16 vs AR(30) 2.74 → Abacus-bot wins |
| 第2部 | Same window, different thinking — calculator-type vs reader-type, LSTM gates, weighted sum vs nonlinear combination, flat surface vs curved surface, representation learning, feature engineering | 2-1 ~ 2-7 | AR 2.89 vs LSTM 0.82 → Abacus-bot wins |
| 第3部 | Hidden states, high dimensions, and the irony of “neural” — HMM and LSTM, kernel trick, baseline first, expressiveness and search, overfitting and restraint, connectome | 3-1 ~ 3-7 | AR 3.08 vs LSTM 2.97 → draw (gap within 5%) |

At the end of Part 3, the sealed 50-day test is opened once (LSTM 2.06, AR(30) 2.37). The verdict is not changed from the pre-set rule (validation basis).

## What the pages contain

- Each page: conversation notes that keep the original dialogue, calculations you can run right on the page (AR fitting, rolling forecast, small LSTM and MLP), term speech bubbles, check quizzes (178 questions in total)
- Each part ends with a match: intern Sia raises the referee flag, while intern Moa and someone in the audience watch
- 知識索引：概念799件、関係1,126件（21ページ合計）· オントロジー・書誌パッケージ：JSON-LD、Turtle、CSV、CSL-JSON、BibTeX、RIS
- Python code for each part (numpy · statsmodels · PyTorch) — recreates the page's numbers as-is
- The sales record data is a model made for explanation and is not real data.

## 登場人物

| 名前 | Role |
|---|---|
| Doctor | Explanation and verdicts. Verdicts follow the numbers |
| Assistant (Haru) | Runs experiments and announces numbers. Does not give verdicts |
| Fruit fly researcher | The skeptic. Checks the baseline and validation first |
| Abacus-bot | The confident one. Bets on high numbers |
| Intern Sia | Match referee. Start signal and verdict-check flag |
| Intern Moa | Audience cheering and guidance. Offers tea when the match ends |
| Unreleased X1·X2·X3 | Someone in the audience (silhouette). Appears after pressing the "View unreleased family" button on the index |

## File layout

| ファイル | 内容 |
|---|---|
| `index.html` | Front page (moves to index) |
| `00_index.html` | Index, sales record list, match rules, instructor kit, characters |
| `00_answers.html` | Quiz 178 questions with answers and explanations (for printing) |
| `1_1_…html` ~ `3_7_…html` | Main text 21 pages (single file with all figures) |
| `cover_manifest.json` | Cover, ontology, translation status list (for the status board) |
| `docs/` | Per-page image specs, cover prompts (`COVER_PROMPTS_timeseries.md`), index head and thumbnail prompts (`THUMB_PROMPTS_timeseries.md`), knowledge index entries |
| `assets/img/` | 4 covers (index, Parts 1–3, 1600·960 WebP), index head background, 21 thumbnails, share preview, original PNGs received in `src/` |

Figures were made with Genspark (2026-11-11).

## References

1. Box & Jenkins (1970), Time Series Analysis: Forecasting and Control
2. Hyndman & Athanasopoulos (2021), Forecasting: Principles and Practice (3rd ed.)
3. Hochreiter & Schmidhuber (1997), Long Short-Term Memory, Neural Computation
4. Gers, Schmidhuber & Cummins (2000), Learning to Forget: Continual Prediction with LSTM, Neural Computation
5. Rabiner (1989), A Tutorial on Hidden Markov Models and Selected Applications in Speech Recognition, Proceedings of the IEEE
6. Cortes & Vapnik (1995), Support-Vector Networks, Machine Learning
7. Aizerman, Braverman & Rozonoer (1964), Theoretical Foundations of the Potential Function Method in Pattern Recognition Learning
8. Rumelhart, Hinton & Williams (1986), Learning Representations by Back-Propagating Errors, Nature
9. Makridakis, Spiliotis & Assimakopoulos (2018), The M4 Competition: Results, Findings, Conclusion and Way Forward, IJF
10. Makridakis, Spiliotis & Assimakopoulos (2020), The M4 Competition: 100,000 Time Series and 61 Forecasting Methods, IJF
11. Smyl et al. (2018), M4 Forecasting Competition: Introducing a New Hybrid ES-RNN Model, Uber Engineering Blog
12. Dorkenwald et al. (2024), Neuronal Wiring Diagram of an Adult Brain, Nature
13. Balasubramanian (2021), Brain Power, PNAS

## License

- Text: [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/deed.ja)
- The characters (Doctor · Assistant Haru · Fruit fly researcher · Abacus-bot · Intern Sia · Intern Moa · Unreleased X1–X3) — their names, settings, and art are owned by the rights holder Ahn Sangsun and may not be used without permission.

## Tools used

- Explainer dashboard: [ahnboat_lab_explainer](https://github.com/adminmrobo/ahnboat_lab_explainer) (ai-lab-explainer, character pack 1.4)
- Character art: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (86d04ac)

---

<a id="en"></a>

# Time-Series Trilogy — ARIMA and LSTM

Is a 14-day lookback the same thing as a 14-day window? A lab explainer dashboard in 3 parts and 21 pages, from how many days to look back to hidden states, higher dimensions and the irony of the name "neural".

Only the **Korean edition** is available right now. The series was fully rewritten on 2026-11-11 with the latest lab skill; the earlier translated editions were taken down and will be rebuilt after the Korean edition is reviewed. Start here: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.ja.html).

Characters: Professor, Assistant (Haru), Fruit Fly Researcher, AbaBot, intern Sia (duel referee), intern Moa (audience, guide) and three unrevealed silhouettes X1–X3 (audience). Text: CC BY-NC 4.0. Character names, settings and artwork © Ahn Sangsun; not to be used without permission.

---

<a id="zh"></a>

# 时间序列三部曲 — ARIMA 与 LSTM

回看 14 天的 lookback 和 14 天的 window 是一回事吗？这是一套分 3 部、共 21 页的研究室讲解仪表板。

目前只有**韩语版**。本系列已于 2026-11-11 用最新的研究室技能全面重写，原有外语版已下架，韩语版审阅完成后会重新制作。入口：[00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.ja.html)。

登场人物：博士、助手（Haru）、果蝇研究员、算盘宝、实习生 西娅（对决裁判）、实习生 茉雅（观众席·引导），以及未公开的剪影 X1~X3（观众）。文字：CC BY-NC 4.0。角色名称、设定和图画的著作权属于 Ahn Sangsun，未经许可不得使用。

---

<a id="ja"></a>

# 時系列三部作 — ARIMA と LSTM

14日の lookback と 14日の window は同じものでしょうか。3部21ページでたどる研究室の解説ダッシュボードです。

現在は**韓国語版のみ**です。2026-11-11 に最新の研究室スキルで全面的に書き直し、以前の外国語版は取り下げました。韓国語版の確認が終わってから作り直します。入口：[00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.ja.html)。

登場人物：博士、助手（Haru）、ショウジョウバエ研究員、アバボット、インターンのシア（対決の審判）、インターンのモア（観客席・案内）、未公開のシルエット X1〜X3（観客）。文章：CC BY-NC 4.0。キャラクターの名前・設定・絵の著作権は Ahn Sangsun にあり、許可なく使うことはできません。

---

<a id="uz"></a>

# Vaqt qatorlari trilogiyasi — ARIMA va LSTM

14 kunlik lookback bilan 14 kunlik window bir narsami? 3 qism, 21 sahifadan iborat laboratoriya tushuntirish paneli.

Hozircha faqat **koreyscha nusxa** mavjud. Seriya 2026-11-11 da eng yangi laboratoriya koʻnikmasi bilan toʻliq qayta yozildi; avvalgi tarjimalar olib tashlandi va koreyscha nusxa koʻrib chiqilgach qayta tayyorlanadi. Boshlash: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.ja.html).

Qahramonlar: Professor, Yordamchi (Haru), Meva pashshasi tadqiqotchi, AbaBot, stajyor Sia (bellashuv hakami), stajyor Moa (tomoshabinlar, yoʻl koʻrsatuvchi) va oshkor qilinmagan uchta siluet X1–X3 (tomoshabinlar). Matn: CC BY-NC 4.0. Qahramonlar nomlari, tavsiflari va rasmlariga mualliflik huquqi Ahn Sangsunga tegishli; ruxsatsiz foydalanish mumkin emas.

---

<a id="ru"></a>

# Трилогия о временных рядах — ARIMA и LSTM

Ретроспектива (lookback) в 14 дней и окно (window) в 14 дней — это одно и то же? Учебная панель лаборатории из 3 частей и 21 страницы.

Сейчас доступна только **корейская версия**. 2026-11-11 серия полностью переписана по новейшему навыку лаборатории; прежние переводы сняты и будут сделаны заново после проверки корейской версии. Начать: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.ja.html).

Персонажи: Профессор, Ассистент (Хару), Исследователь Дрозофила, АбаБот, стажёр Сия (судья поединка), стажёр Моа (зрители, гид) и три нераскрытых силуэта X1–X3 (зрители). Текст: CC BY-NC 4.0. Имена, описания и рисунки персонажей принадлежат правообладателю Ahn Sangsun; использование без разрешения запрещено.

---

<a id="vi"></a>

# Bộ ba chuỗi thời gian — ARIMA và LSTM

Lookback 14 ngày và window 14 ngày có phải là một? Bảng điều khiển giải thích của phòng thí nghiệm gồm 3 phần, 21 trang.

Hiện chỉ có **bản tiếng Hàn**. Ngày 2026-11-11 bộ bài đã được viết lại toàn bộ theo kỹ năng phòng thí nghiệm mới nhất; các bản dịch cũ đã được gỡ xuống và sẽ được làm lại sau khi bản tiếng Hàn được duyệt. Bắt đầu: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.ja.html).

Nhân vật: Giáo sư, Trợ lý (Haru), Nhà nghiên cứu Ruồi giấm, AbaBot, thực tập sinh Sia (trọng tài cuộc đấu), thực tập sinh Moa (khán đài, hướng dẫn) và ba bóng đen chưa công bố X1–X3 (khán giả). Văn bản: CC BY-NC 4.0. Tên, thiết lập và hình vẽ các nhân vật thuộc quyền tác giả của Ahn Sangsun; không được sử dụng khi chưa được phép.

---

<a id="uz"></a>

![Vaqt qatorlari trilogiyasi muqovasi](assets/img/cover_index.webp)

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Vaqt qatorlari uch qismlik seriyasi — ARIMA va LSTM

Lookback 14 kun va window 14 kun bir narsami? Bir xil derazaga qarab ham ARIMA vaznli o‘rtacha, LSTM esa birikmani qidiradi. Necha kunga qaralishidan boshlab yashirin holat, yuqori o‘lcham va “neyron” nomining kinoyasigacha 3-qismning 21 sahifasi bo‘ylab boradigan laboratoriya sharhi boshqaruv paneli.

- Sayt: https://adminmrobo.github.io/timeseries-trilogy/00_answers.uz.html
- Mundarija: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.uz.html) · Testlar javoblari to‘plami: [00_answers.html](https://adminmrobo.github.io/timeseries-trilogy/00_answers.uz.html)
- Muallif · Ahn Sangsun (M-Robo kompaniyasi rahbari) · AI yordamida tayyorlangan

## Tillar

Hozir faqat **koreyscha nashr** mavjud. 2026-11-11 dagi so‘nggi laboratoriya mahorati bo‘yicha to‘liq qayta yozilganda oldingi xorijiy nashrlar (ingliz, xitoy, yapon, oʻzbek, rus, vyetnam tillari) olib tashlandi, koreyscha nashr tekshiruvdan o‘tgach qayta tayyorlanadi.

<!-- i18n:langtable -->
| Tillar | Fayl nomi | Ochish |
|---|---|---|
| 한국어 | `00_index.html` | [Ochish](https://adminmrobo.github.io/timeseries-trilogy/00_index.html) |
<!-- /i18n:langtable -->

## Nimalarni o‘rganasiz

| qism | Mavzu | Sahifa | Bellashuv natijasi (tekshiruv MAE, ming so‘m) |
|---|---|---|---|
| 1-qism | Necha kunga qarash — lookback·window, o‘qitish·tekshiruv·test bo‘lish, AR(14) qadam-baqadam, bir zumda vs siljib, uchta nomzod 7·14·30, o‘qitish namunalari soni | 1-1 ~ 1-7 | AR(14) 3.16 vs AR(30) 2.74 → AbaBot gʻolib |
| 2-qism | Bir xil deraza, boshqa g‘oya — hisoblagich turi vs o‘qish turi, LSTM eshiklari, vaznli yig‘indi vs chiziqsiz birikma, tekis yuza vs egilgan yuza, ifodalovchi o‘rganish, xususiyat muhandisligi | 2-1 ~ 2-7 | AR 2.89 vs LSTM 0.82 → AbaBot gʻolib |
| 3-qism | Yashirin holat, yuqori o‘lcham va “neyron” nomining kinoyasi — HMM va LSTM, yadro hiylasi, avval asosiy chiziq, ifodalilik va qidiruv, haddan tashqari moslashish va cheklash, konnektom | 3-1 ~ 3-7 | AR 3.08 vs LSTM 2.97 → durang (farq 5% ichida) |

3-qism oxirida yashirgan 50 kunlik testni bir marta ochamiz (LSTM 2.06, AR(30) 2.37). Hukm oldindan belgilangan qoida (tekshiruv mezoni) bo‘yicha o‘zgartirilmaydi.

## Sahifada nimalar bor

- Har sahifada: asl suhbatni saqlagan suhbat daftari, sahifaning o‘zida ishga tushiriladigan hisoblar (AR moslash, siljuvchi bashorat, kichik LSTM va MLP), atamalar pufakchalari, tekshiruv testlari (jami 178 savol)
- Har qismning oxirgi sahifasida bellashuv: stajyor Sia hakam bayrog‘ini ko‘taradi, stajyor Moa va tomoshabinlardan ba’zilari kuzatadi
- Bilimlar indeksi: 799 ta tushuncha, 1,126 ta munosabat (21 sahifa jami) · Ontologiya va bibliografiya to‘plami: JSON-LD, Turtle, CSV, CSL-JSON, BibTeX, RIS
- Har qismda Python kodi (numpy·statsmodels·PyTorch) — sahifadagi raqamlarni aynan qayta hosil qiladi
- Savdo yozuvi maʼlumotlari tushuntirish uchun yaratilgan model bo‘lib, haqiqiy maʼlumot emas.

## Qahramonlar

| Nomi | Vazifasi |
|---|---|
| Doktor | Tushuntirish va hukm. Hukm raqamlar bo‘yicha chiqariladi |
| Yordamchi (Haru) | Tajriba jarayoni va raqamlarni e’lon qilish. Hukm chiqarmaydi |
| Meva pashshasi tadqiqotchisi | Shubhalanuvchi tomon. Avval asosiy chiziq va tekshiruvga qaraydi |
| AbaBot | Ishonuvchi tomon. Yuqori raqamga tikadi |
| Stajyor Sia | Bellashuv hakami. Start signali va hukm tasdiqlash bayrog‘i |
| Stajyor Moa | Tomoshabinlar uchun qo‘llab-quvvatlash va yo‘riqnoma. Bellashuv tugagach choy taklif qiladi |
| Sir X1·X2·X3 | Tomoshabinlardan kimdir (siluet). Mundarijadagi “Sir do‘stlarni ko‘rish” tugmasini bosganda ko‘rinadi |

## Fayllar tarkibi

| Fayllar | Mazmun |
|---|---|
| `index.html` | Bosh sahifa (mundarijaga o‘tadi) |
| `00_index.html` | Mundarija, savdo yozuvlari ro‘yxati, bellashuv qoidalari, ma’ruzachi to‘plami, qahramonlar |
| `00_answers.html` | 178 test savolining javoblari va izohlari (bosma uchun) |
| `1_1_…html` ~ `3_7_…html` | 21 sahifali asosiy matn (barcha rasmlar bitta faylda) |
| `cover_manifest.json` | Muqova, ontologiya va tarjima holati ro‘yxati (holat paneli uchun) |
| `docs/` | Sahifalar bo‘yicha tasvir spetsifikatsiyasi, muqova ko‘rsatmalari (`COVER_PROMPTS_timeseries.md`), mundarija sarlavhasi va miniatyura ko‘rsatmalari (`THUMB_PROMPTS_timeseries.md`), bilimlar indeksiga kiritilganlar |
| `assets/img/` | 4 ta muqova rasmi (mundarija, 1-3 qismlar, 1600·960 WebP), mundarija sarlavha foni, 21 ta miniatyura, ulashish oldindan ko‘rinishi, `src/` ichidagi asl PNG fayllar |

Rasmlar Genspark yordamida yaratilgan (2026-11-11).

## Adabiyotlar

1. Box & Jenkins (1970), Time Series Analysis: Forecasting and Control
2. Hyndman & Athanasopoulos (2021), Forecasting: Principles and Practice (3rd ed.)
3. Hochreiter & Schmidhuber (1997), Long Short-Term Memory, Neural Computation
4. Gers, Schmidhuber & Cummins (2000), Learning to Forget: Continual Prediction with LSTM, Neural Computation
5. Rabiner (1989), A Tutorial on Hidden Markov Models and Selected Applications in Speech Recognition, Proceedings of the IEEE
6. Cortes & Vapnik (1995), Support-Vector Networks, Machine Learning
7. Aizerman, Braverman & Rozonoer (1964), Theoretical Foundations of the Potential Function Method in Pattern Recognition Learning
8. Rumelhart, Hinton & Williams (1986), Learning Representations by Back-Propagating Errors, Nature
9. Makridakis, Spiliotis & Assimakopoulos (2018), The M4 Competition: Results, Findings, Conclusion and Way Forward, IJF
10. Makridakis, Spiliotis & Assimakopoulos (2020), The M4 Competition: 100,000 Time Series and 61 Forecasting Methods, IJF
11. Smyl va boshqalar (2018), M4 Forecasting Competition: Introducing a New Hybrid ES-RNN Model, Uber Engineering Blog
12. Dorkenwald va boshqalar (2024), Neuronal Wiring Diagram of an Adult Brain, Nature
13. Balasubramanian (2021), Brain Power, PNAS

## Litsenziya

- Matn: [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/deed.ja)
- Qahramonlar (Doktor · yordamchi Haru · meva pashshasi tadqiqotchisi · AbaBot · stajyor Sia · stajyor Moa · sir X1~X3) nomi, tavsifi va rasmlari muallif Ahn Sangsunga tegishli va ruxsatsiz ishlatib bo‘lmaydi.

## Yaratish vositalari

- Tushuntirish boshqaruv paneli: [ahnboat_lab_explainer](https://github.com/adminmrobo/ahnboat_lab_explainer) (ai-lab-explainer, qahramon to‘plami 1.4)
- Qahramon rasmlari: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (86d04ac)

---

<a id="en"></a>

# Time-Series Trilogy — ARIMA and LSTM

Is a 14-day lookback the same thing as a 14-day window? A lab explainer dashboard in 3 parts and 21 pages, from how many days to look back to hidden states, higher dimensions and the irony of the name "neural".

Only the **Korean edition** is available right now. The series was fully rewritten on 2026-11-11 with the latest lab skill; the earlier translated editions were taken down and will be rebuilt after the Korean edition is reviewed. Start here: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.uz.html).

Characters: Professor, Assistant (Haru), Fruit Fly Researcher, AbaBot, intern Sia (duel referee), intern Moa (audience, guide) and three unrevealed silhouettes X1–X3 (audience). Text: CC BY-NC 4.0. Character names, settings and artwork © Ahn Sangsun; not to be used without permission.

---

<a id="zh"></a>

# 时间序列三部曲 — ARIMA 与 LSTM

回看 14 天的 lookback 和 14 天的 window 是一回事吗？这是一套分 3 部、共 21 页的研究室讲解仪表板。

目前只有**韩语版**。本系列已于 2026-11-11 用最新的研究室技能全面重写，原有外语版已下架，韩语版审阅完成后会重新制作。入口：[00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.uz.html)。

登场人物：博士、助手（Haru）、果蝇研究员、算盘宝、实习生 西娅（对决裁判）、实习生 茉雅（观众席·引导），以及未公开的剪影 X1~X3（观众）。文字：CC BY-NC 4.0。角色名称、设定和图画的著作权属于 Ahn Sangsun，未经许可不得使用。

---

<a id="ja"></a>

# 時系列三部作 — ARIMA と LSTM

14日の lookback と 14日の window は同じものでしょうか。3部21ページでたどる研究室の解説ダッシュボードです。

現在は**韓国語版のみ**です。2026-11-11 に最新の研究室スキルで全面的に書き直し、以前の外国語版は取り下げました。韓国語版の確認が終わってから作り直します。入口：[00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.uz.html)。

登場人物：博士、助手（Haru）、ショウジョウバエ研究員、アバボット、インターンのシア（対決の審判）、インターンのモア（観客席・案内）、未公開のシルエット X1〜X3（観客）。文章：CC BY-NC 4.0。キャラクターの名前・設定・絵の著作権は Ahn Sangsun にあり、許可なく使うことはできません。

---

<a id="uz"></a>

# Vaqt qatorlari trilogiyasi — ARIMA va LSTM

14 kunlik lookback bilan 14 kunlik window bir narsami? 3 qism, 21 sahifadan iborat laboratoriya tushuntirish paneli.

Hozircha faqat **koreyscha nusxa** mavjud. Seriya 2026-11-11 da eng yangi laboratoriya koʻnikmasi bilan toʻliq qayta yozildi; avvalgi tarjimalar olib tashlandi va koreyscha nusxa koʻrib chiqilgach qayta tayyorlanadi. Boshlash: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.uz.html).

Qahramonlar: Professor, Yordamchi (Haru), Meva pashshasi tadqiqotchi, AbaBot, stajyor Sia (bellashuv hakami), stajyor Moa (tomoshabinlar, yoʻl koʻrsatuvchi) va oshkor qilinmagan uchta siluet X1–X3 (tomoshabinlar). Matn: CC BY-NC 4.0. Qahramonlar nomlari, tavsiflari va rasmlariga mualliflik huquqi Ahn Sangsunga tegishli; ruxsatsiz foydalanish mumkin emas.

---

<a id="ru"></a>

# Трилогия о временных рядах — ARIMA и LSTM

Ретроспектива (lookback) в 14 дней и окно (window) в 14 дней — это одно и то же? Учебная панель лаборатории из 3 частей и 21 страницы.

Сейчас доступна только **корейская версия**. 2026-11-11 серия полностью переписана по новейшему навыку лаборатории; прежние переводы сняты и будут сделаны заново после проверки корейской версии. Начать: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.uz.html).

Персонажи: Профессор, Ассистент (Хару), Исследователь Дрозофила, АбаБот, стажёр Сия (судья поединка), стажёр Моа (зрители, гид) и три нераскрытых силуэта X1–X3 (зрители). Текст: CC BY-NC 4.0. Имена, описания и рисунки персонажей принадлежат правообладателю Ahn Sangsun; использование без разрешения запрещено.

---

<a id="vi"></a>

# Bộ ba chuỗi thời gian — ARIMA và LSTM

Lookback 14 ngày và window 14 ngày có phải là một? Bảng điều khiển giải thích của phòng thí nghiệm gồm 3 phần, 21 trang.

Hiện chỉ có **bản tiếng Hàn**. Ngày 2026-11-11 bộ bài đã được viết lại toàn bộ theo kỹ năng phòng thí nghiệm mới nhất; các bản dịch cũ đã được gỡ xuống và sẽ được làm lại sau khi bản tiếng Hàn được duyệt. Bắt đầu: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.uz.html).

Nhân vật: Giáo sư, Trợ lý (Haru), Nhà nghiên cứu Ruồi giấm, AbaBot, thực tập sinh Sia (trọng tài cuộc đấu), thực tập sinh Moa (khán đài, hướng dẫn) và ba bóng đen chưa công bố X1–X3 (khán giả). Văn bản: CC BY-NC 4.0. Tên, thiết lập và hình vẽ các nhân vật thuộc quyền tác giả của Ahn Sangsun; không được sử dụng khi chưa được phép.

---

<a id="ru"></a>

![Обложка трилогии о временных рядах](assets/img/cover_index.webp)

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Трилогия о временных рядах — ARIMA и LSTM

Lookback 14 дней и window 14 дней — одно и то же? На одном и том же окне ARIMA ищет взвешенное среднее, а LSTM — комбинацию. От вопроса «сколько дней назад оглянуться» до скрытых состояний, многомерности и иронии слова «нейронный» — панель исследовательской лаборатории на 21 странице в трёх частях.

- Сайт: https://adminmrobo.github.io/timeseries-trilogy/00_answers.ru.html
- Оглавление: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.ru.html) · Ответы на квизы: [00_answers.html](https://adminmrobo.github.io/timeseries-trilogy/00_answers.ru.html)
- Автор: Ahn Sangsun (генеральный директор M-Robo) · создано с помощью ИИ

## Языки

Сейчас доступна **только корейская версия**. С переработкой лабораторным навыком от 2026-11-11 прежние иноязычные версии (английская, китайская, японская, узбекская, русская, вьетнамская) сняты; будут созданы заново после проверки корейского текста.

<!-- i18n:langtable -->
| Языки | Имя файла | Открыть |
|---|---|---|
| 한국어 | `00_index.html` | [Открыть](https://adminmrobo.github.io/timeseries-trilogy/00_index.html) |
<!-- /i18n:langtable -->

## Чему учит

| Часть | Тема | стр. | Итоги поединков (MAE валидации, тыс. вон) |
|---|---|---|---|
| Часть 1 | Сколько дней оглянуться — lookback и window, разделение на обучение/валидацию/тест, AR(14) шаг за шагом, одним разом против скользящего, три игрока 7·14·30, число обучающих примеров | 1-1 ~ 1-7 | AR(14) 3.16 против AR(30) 2.74 → победа Бота |
| Часть 2 | Одно окно, разные идеи — счётный и читательский подход, ворота LSTM, взвешенная сумма против нелинейной комбинации, плоская и изогнутая поверхность, обучение представлений, инженерия признаков | 2-1 ~ 2-7 | AR 2.89 против LSTM 0.82 → победа Бота |
| Часть 3 | Скрытые состояния, многомерность и ирония слова «нейронный» — HMM и LSTM, трюк ядра, сначала базовая линия, выразительность и поиск, переобучение и сдержанность, коннектом | 3-1 ~ 3-7 | AR 3.08 против LSTM 2.97 → ничья (разрыв в пределах 5%) |

В конце части 3 запечатанный тест за 50 дней открывается один раз (LSTM 2.06, AR(30) 2.37). Вердикт по заранее установленному правилу (по валидации) не меняется.

## Что есть на страницах

- На каждой странице: заметки разговора с сохранением исходных реплик, расчёты, которые можно запустить прямо на странице (подгонка AR, скользящий прогноз, маленькие LSTM и MLP), всплывающие подсказки терминов, квизы для проверки (всего 178 вопросов)
- В конце каждой части — поединок: ассистентка-стажёрка Сия держит флажок судьи, а стажёрка Моа и кто-то из зрителей наблюдают
- Указатель знаний: 799 понятий, 1 126 связей (всего по 21 странице) · Пакет онтологии и библиографии: JSON-LD, Turtle, CSV, CSL-JSON, BibTeX, RIS
- В каждой части — код на Python (numpy, statsmodels, PyTorch), который повторяет числа со страницы
- Данные ряда продаж — учебная модель, а не реальные данные.

## Персонажи

| Название | Роль |
|---|---|
| Доктор | Объяснения и вердикты. Вердикт выносится по цифрам |
| Ассистент (Хару) | Ведёт опыты и объявляет цифры. Вердикты не выносит |
| Исследователь-дрозофила | Тот, кто сомневается. Смотрит сначала на базовую линию и валидацию |
| АбаБот | Тот, кто уверен. Ставит на высокую цифру |
| Стажёрка Сия | Судья поединка. Даёт старт и поднимает флажок с вердиктом |
| Стажёрка Моа | Поддерживает зрителей и ведёт их. По окончании поединка предлагает чай |
| Секрет X1·X2·X3 | Кто-то из зрителей (силуэт). Появляется по кнопке «Посмотреть секретных гостей» в оглавлении |

## Состав файлов

| Файлы | Содержание |
|---|---|
| `index.html` | Первый экран (переход к оглавлению) |
| `00_index.html` | Оглавление, список рядов продаж, правила поединка, набор для ведущего, персонажи |
| `00_answers.html` | Квизы: 178 вопросов с ответами и разбором (для печати) |
| `1_1_…html` ~ `3_7_…html` | Текст на 21 странице (один файл со всеми картинками) |
| `cover_manifest.json` | Обложки, онтология и статус переводов (для панели статуса) |
| `docs/` | Спецификация изображений по страницам, указания по обложке (`COVER_PROMPTS_timeseries.md`), указания по заголовку оглавления и миниатюрам (`THUMB_PROMPTS_timeseries.md`), записи индекса знаний |
| `assets/img/` | 4 обложки (оглавление и части 1–3, WebP 1600·960), фон заголовка оглавления, 21 миниатюра, превью для соцсетей, исходные PNG в `src/` |

Картинки созданы в Genspark (2026-11-11).

## Литература

1. Box & Jenkins (1970), Time Series Analysis: Forecasting and Control
2. Hyndman & Athanasopoulos (2021), Forecasting: Principles and Practice (3rd ed.)
3. Hochreiter & Schmidhuber (1997), Long Short-Term Memory, Neural Computation
4. Gers, Schmidhuber & Cummins (2000), Learning to Forget: Continual Prediction with LSTM, Neural Computation
5. Rabiner (1989), A Tutorial on Hidden Markov Models and Selected Applications in Speech Recognition, Proceedings of the IEEE
6. Cortes & Vapnik (1995), Support-Vector Networks, Machine Learning
7. Aizerman, Braverman & Rozonoer (1964), Theoretical Foundations of the Potential Function Method in Pattern Recognition Learning
8. Rumelhart, Hinton & Williams (1986), Learning Representations by Back-Propagating Errors, Nature
9. Makridakis, Spiliotis & Assimakopoulos (2018), The M4 Competition: Results, Findings, Conclusion and Way Forward, IJF
10. Makridakis, Spiliotis & Assimakopoulos (2020), The M4 Competition: 100,000 Time Series and 61 Forecasting Methods, IJF
11. Smyl et al. (2018), M4 Forecasting Competition: Introducing a New Hybrid ES-RNN Model, Uber Engineering Blog
12. Dorkenwald et al. (2024), Neuronal Wiring Diagram of an Adult Brain, Nature
13. Balasubramanian (2021), Brain Power, PNAS

## Лицензия

- Текст: [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/deed.ja)
- Персонажи (Доктор · ассистент Хару · Исследователь-дрозофила · АбаБот · стажёрка Сия · стажёрка Моа · секретные X1–X3): имена, описания и изображения принадлежат автору Ahn Sangsun и не могут использоваться без разрешения.

## Инструменты

- Панель объяснений: [ahnboat_lab_explainer](https://github.com/adminmrobo/ahnboat_lab_explainer) (ai-lab-explainer, пакет персонажей 1.4)
- Изображения персонажей: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (86d04ac)

---

<a id="en"></a>

# Time-Series Trilogy — ARIMA and LSTM

Is a 14-day lookback the same thing as a 14-day window? A lab explainer dashboard in 3 parts and 21 pages, from how many days to look back to hidden states, higher dimensions and the irony of the name "neural".

Only the **Korean edition** is available right now. The series was fully rewritten on 2026-11-11 with the latest lab skill; the earlier translated editions were taken down and will be rebuilt after the Korean edition is reviewed. Start here: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.ru.html).

Characters: Professor, Assistant (Haru), Fruit Fly Researcher, AbaBot, intern Sia (duel referee), intern Moa (audience, guide) and three unrevealed silhouettes X1–X3 (audience). Text: CC BY-NC 4.0. Character names, settings and artwork © Ahn Sangsun; not to be used without permission.

---

<a id="zh"></a>

# 时间序列三部曲 — ARIMA 与 LSTM

回看 14 天的 lookback 和 14 天的 window 是一回事吗？这是一套分 3 部、共 21 页的研究室讲解仪表板。

目前只有**韩语版**。本系列已于 2026-11-11 用最新的研究室技能全面重写，原有外语版已下架，韩语版审阅完成后会重新制作。入口：[00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.ru.html)。

登场人物：博士、助手（Haru）、果蝇研究员、算盘宝、实习生 西娅（对决裁判）、实习生 茉雅（观众席·引导），以及未公开的剪影 X1~X3（观众）。文字：CC BY-NC 4.0。角色名称、设定和图画的著作权属于 Ahn Sangsun，未经许可不得使用。

---

<a id="ja"></a>

# 時系列三部作 — ARIMA と LSTM

14日の lookback と 14日の window は同じものでしょうか。3部21ページでたどる研究室の解説ダッシュボードです。

現在は**韓国語版のみ**です。2026-11-11 に最新の研究室スキルで全面的に書き直し、以前の外国語版は取り下げました。韓国語版の確認が終わってから作り直します。入口：[00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.ru.html)。

登場人物：博士、助手（Haru）、ショウジョウバエ研究員、アバボット、インターンのシア（対決の審判）、インターンのモア（観客席・案内）、未公開のシルエット X1〜X3（観客）。文章：CC BY-NC 4.0。キャラクターの名前・設定・絵の著作権は Ahn Sangsun にあり、許可なく使うことはできません。

---

<a id="uz"></a>

# Vaqt qatorlari trilogiyasi — ARIMA va LSTM

14 kunlik lookback bilan 14 kunlik window bir narsami? 3 qism, 21 sahifadan iborat laboratoriya tushuntirish paneli.

Hozircha faqat **koreyscha nusxa** mavjud. Seriya 2026-11-11 da eng yangi laboratoriya koʻnikmasi bilan toʻliq qayta yozildi; avvalgi tarjimalar olib tashlandi va koreyscha nusxa koʻrib chiqilgach qayta tayyorlanadi. Boshlash: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.ru.html).

Qahramonlar: Professor, Yordamchi (Haru), Meva pashshasi tadqiqotchi, AbaBot, stajyor Sia (bellashuv hakami), stajyor Moa (tomoshabinlar, yoʻl koʻrsatuvchi) va oshkor qilinmagan uchta siluet X1–X3 (tomoshabinlar). Matn: CC BY-NC 4.0. Qahramonlar nomlari, tavsiflari va rasmlariga mualliflik huquqi Ahn Sangsunga tegishli; ruxsatsiz foydalanish mumkin emas.

---

<a id="ru"></a>

# Трилогия о временных рядах — ARIMA и LSTM

Ретроспектива (lookback) в 14 дней и окно (window) в 14 дней — это одно и то же? Учебная панель лаборатории из 3 частей и 21 страницы.

Сейчас доступна только **корейская версия**. 2026-11-11 серия полностью переписана по новейшему навыку лаборатории; прежние переводы сняты и будут сделаны заново после проверки корейской версии. Начать: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.ru.html).

Персонажи: Профессор, Ассистент (Хару), Исследователь Дрозофила, АбаБот, стажёр Сия (судья поединка), стажёр Моа (зрители, гид) и три нераскрытых силуэта X1–X3 (зрители). Текст: CC BY-NC 4.0. Имена, описания и рисунки персонажей принадлежат правообладателю Ahn Sangsun; использование без разрешения запрещено.

---

<a id="vi"></a>

# Bộ ba chuỗi thời gian — ARIMA và LSTM

Lookback 14 ngày và window 14 ngày có phải là một? Bảng điều khiển giải thích của phòng thí nghiệm gồm 3 phần, 21 trang.

Hiện chỉ có **bản tiếng Hàn**. Ngày 2026-11-11 bộ bài đã được viết lại toàn bộ theo kỹ năng phòng thí nghiệm mới nhất; các bản dịch cũ đã được gỡ xuống và sẽ được làm lại sau khi bản tiếng Hàn được duyệt. Bắt đầu: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.ru.html).

Nhân vật: Giáo sư, Trợ lý (Haru), Nhà nghiên cứu Ruồi giấm, AbaBot, thực tập sinh Sia (trọng tài cuộc đấu), thực tập sinh Moa (khán đài, hướng dẫn) và ba bóng đen chưa công bố X1–X3 (khán giả). Văn bản: CC BY-NC 4.0. Tên, thiết lập và hình vẽ các nhân vật thuộc quyền tác giả của Ahn Sangsun; không được sử dụng khi chưa được phép.

---

<a id="vi"></a>

![Bìa bộ ba chuỗi thời gian](assets/img/cover_index.webp)

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Bộ ba chuỗi thời gian — ARIMA và LSTM

Lookback 14 ngày và cửa sổ 14 ngày có phải là một? Trên cùng một cửa sổ, ARIMA tìm trung bình có trọng số còn LSTM tìm cách kết hợp. Từ việc chọn xem bao nhiêu ngày quay lại, qua trạng thái ẩn, không gian chiều cao, cho đến cái nghịch lý của cái tên "thần kinh", đây là bảng điều khiển giải thích của phòng nghiên cứu theo 21 trang Phần 3.

- Trang web: https://adminmrobo.github.io/timeseries-trilogy/00_answers.vi.html
- Mục lục: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.vi.html) · Đáp án quiz: [00_answers.html](https://adminmrobo.github.io/timeseries-trilogy/00_answers.vi.html)
- Bài viết · Ahn Sangsun (Giám đốc điều hành M-Robo) · Có sự hỗ trợ của AI

## Ngôn ngữ

Hiện chỉ có **bản tiếng Hàn**. Ngày 2026-11-11, khi viết lại toàn bộ theo kỹ năng mới nhất của phòng nghiên cứu, các bản ngoại ngữ cũ (tiếng Anh, Trung, Nhật, Uzbek, Nga, Việt) đã được gỡ xuống; sẽ làm lại khi bản tiếng Hàn được duyệt xong.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `00_index.html` | [Xem ngay](https://adminmrobo.github.io/timeseries-trilogy/00_index.html) |
<!-- /i18n:langtable -->

## Sẽ học được gì

| Phần | Chủ đề | Trang | Kết quả trận đấu (MAE kiểm định, vạn won) |
|---|---|---|---|
| Phần 1 | Cần quay lại bao nhiêu ngày — lookback·cửa sổ, chia huấn luyện·kiểm định·kiểm tra, AR(14) từng bước, một lần vs trượt dần, ba tuyển thủ 7·14·30, số mẫu huấn luyện | 1-1 ~ 1-7 | AR(14) 3,16 vs AR(30) 2,74 → AbaBot thắng |
| Phần 2 | Cùng một cửa sổ, khác cách nghĩ — kiểu máy tính vs kiểu đọc hiểu, cổng LSTM, kết hợp có trọng số vs phi tuyến, mặt phẳng vs mặt cong, học biểu diễn, kỹ thuật đặc trưng | 2-1 ~ 2-7 | AR 2,89 vs LSTM 0,82 → AbaBot thắng |
| Phần 3 | Trạng thái ẩn, không gian cao chiều, và nghịch lý của cái tên "thần kinh" — HMM và LSTM, thủ thuật nhân, đường cơ sở trước, biểu đạt và thăm dò, quá khớp và tiết chế, connectome | 3-1 ~ 3-7 | AR 3,08 vs LSTM 2,97 → hòa (chênh lệch trong 5%) |

Ở cuối Phần 3, bài kiểm tra 50 ngày đã niêm phong sẽ được mở đúng một lần (LSTM 2,06, AR(30) 2,37). Phán quyết không thay đổi theo quy tắc đặt trước (tiêu chí kiểm định).

## Những gì có trong trang

- Mỗi trang: ghi chú hội thoại giữ lại lời thoại gốc, phép tính chạy trực tiếp trong trang (khớp AR, dự đoán trượt, LSTM·MLP nhỏ), bong bóng giải thích thuật ngữ, quiz kiểm tra (tổng 178 câu)
- Mỗi phần kết thúc bằng một trận đấu: thực tập sinh Sia cầm cờ trọng tài, thực tập sinh Moa và những người trên khán đài theo dõi
- Chỉ mục tri thức: 799 khái niệm, 1.126 quan hệ (tổng 21 trang) · Gói bản thể học·thư mục: JSON-LD, Turtle, CSV, CSL-JSON, BibTeX, RIS
- Mỗi phần có mã Python (numpy·statsmodels·PyTorch) — tái tạo đúng các con số trên trang
- Dữ liệu chuỗi doanh thu là mô hình minh họa, không phải dữ liệu thực.

## Nhân vật

| Tên | Vai trò |
|---|---|
| Tiến sĩ | Giải thích và phán quyết. Phán quyết theo con số |
| Trợ lý (Haru) | Tiến hành thí nghiệm và công bố số liệu. Không phán quyết |
| Nhà nghiên cứu Ruồi giấm | Bên hoài nghi. Luôn xem đường cơ sở và kiểm định trước |
| AbaBot | Bên tự tin. Đặt cược vào con số cao |
| Thực tập sinh Sia | Trọng tài trận đấu. Cầm cờ ra hiệu bắt đầu và xác nhận phán quyết |
| Thực tập sinh Moa | Cổ vũ và hướng dẫn trên khán đài. Sau trận mời trà |
| Bí mật X1·X2·X3 | Ai đó trên khán đài (bóng đen). Phải bấm nút "Xem thành viên bí mật" ở mục lục mới thấy |

## Cấu trúc tệp

| Tệp | Nội dung |
|---|---|
| `index.html` | Trang đầu (chuyển sang mục lục) |
| `00_index.html` | Mục lục, danh sách chuỗi doanh thu, quy tắc trận đấu, bộ công cụ giảng viên, nhân vật |
| `00_answers.html` | Đáp án quiz 178 câu (bản in) |
| `1_1_…html` ~ `3_7_…html` | Nội dung chính 21 trang (tệp đơn chứa toàn bộ hình ảnh) |
| `cover_manifest.json` | Bìa·gói ontology·danh sách trạng thái dịch (cho bảng trạng thái) |
| `docs/` | Đặc tả hình ảnh từng trang, chỉ dẫn bìa (`COVER_PROMPTS_timeseries.md`), chỉ dẫn đầu mục lục và ảnh thu nhỏ (`THUMB_PROMPTS_timeseries.md`), mục đăng ký chỉ mục tri thức |
| `assets/img/` | 4 ảnh bìa (mục lục, Phần 1~3, WebP 1600·960), nền đầu mục lục, 21 ảnh thu nhỏ, ảnh xem trước chia sẻ, bản PNG gốc trong `src/` |

Hình ảnh được tạo bằng Genspark (2026-11-11).

## Tài liệu tham khảo

1. Box & Jenkins (1970), Time Series Analysis: Forecasting and Control
2. Hyndman & Athanasopoulos (2021), Forecasting: Principles and Practice (3rd ed.)
3. Hochreiter & Schmidhuber (1997), Long Short-Term Memory, Neural Computation
4. Gers, Schmidhuber & Cummins (2000), Learning to Forget: Continual Prediction with LSTM, Neural Computation
5. Rabiner (1989), A Tutorial on Hidden Markov Models and Selected Applications in Speech Recognition, Proceedings of the IEEE
6. Cortes & Vapnik (1995), Support-Vector Networks, Machine Learning
7. Aizerman, Braverman & Rozonoer (1964), Theoretical Foundations of the Potential Function Method in Pattern Recognition Learning
8. Rumelhart, Hinton & Williams (1986), Learning Representations by Back-Propagating Errors, Nature
9. Makridakis, Spiliotis & Assimakopoulos (2018), The M4 Competition: Results, Findings, Conclusion and Way Forward, IJF
10. Makridakis, Spiliotis & Assimakopoulos (2020), The M4 Competition: 100,000 Time Series and 61 Forecasting Methods, IJF
11. Smyl et al. (2018), M4 Forecasting Competition: Introducing a New Hybrid ES-RNN Model, Uber Engineering Blog
12. Dorkenwald et al. (2024), Neuronal Wiring Diagram of an Adult Brain, Nature
13. Balasubramanian (2021), Brain Power, PNAS

## Giấy phép

- Bài viết: [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/deed.ja)
- Nhân vật (Tiến sĩ · Trợ lý Haru · Nhà nghiên cứu Ruồi giấm · AbaBot · Thực tập sinh Sia · Thực tập sinh Moa · Bí mật X1~X3) thuộc quyền của tác giả Ahn Sangsun về tên gọi, thiết lập và hình vẽ; không được sử dụng khi chưa có sự cho phép.

## Công cụ đã dùng

- Bảng điều khiển giải thích: [ahnboat_lab_explainer](https://github.com/adminmrobo/ahnboat_lab_explainer) (ai-lab-explainer, bộ nhân vật 1.4)
- Hình nhân vật: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (86d04ac)

---

<a id="en"></a>

# Time-Series Trilogy — ARIMA and LSTM

Is a 14-day lookback the same thing as a 14-day window? A lab explainer dashboard in 3 parts and 21 pages, from how many days to look back to hidden states, higher dimensions and the irony of the name "neural".

Only the **Korean edition** is available right now. The series was fully rewritten on 2026-11-11 with the latest lab skill; the earlier translated editions were taken down and will be rebuilt after the Korean edition is reviewed. Start here: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.vi.html).

Characters: Professor, Assistant (Haru), Fruit Fly Researcher, AbaBot, intern Sia (duel referee), intern Moa (audience, guide) and three unrevealed silhouettes X1–X3 (audience). Text: CC BY-NC 4.0. Character names, settings and artwork © Ahn Sangsun; not to be used without permission.

---

<a id="zh"></a>

# 时间序列三部曲 — ARIMA 与 LSTM

回看 14 天的 lookback 和 14 天的 window 是一回事吗？这是一套分 3 部、共 21 页的研究室讲解仪表板。

目前只有**韩语版**。本系列已于 2026-11-11 用最新的研究室技能全面重写，原有外语版已下架，韩语版审阅完成后会重新制作。入口：[00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.vi.html)。

登场人物：博士、助手（Haru）、果蝇研究员、算盘宝、实习生 西娅（对决裁判）、实习生 茉雅（观众席·引导），以及未公开的剪影 X1~X3（观众）。文字：CC BY-NC 4.0。角色名称、设定和图画的著作权属于 Ahn Sangsun，未经许可不得使用。

---

<a id="ja"></a>

# 時系列三部作 — ARIMA と LSTM

14日の lookback と 14日の window は同じものでしょうか。3部21ページでたどる研究室の解説ダッシュボードです。

現在は**韓国語版のみ**です。2026-11-11 に最新の研究室スキルで全面的に書き直し、以前の外国語版は取り下げました。韓国語版の確認が終わってから作り直します。入口：[00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.vi.html)。

登場人物：博士、助手（Haru）、ショウジョウバエ研究員、アバボット、インターンのシア（対決の審判）、インターンのモア（観客席・案内）、未公開のシルエット X1〜X3（観客）。文章：CC BY-NC 4.0。キャラクターの名前・設定・絵の著作権は Ahn Sangsun にあり、許可なく使うことはできません。

---

<a id="uz"></a>

# Vaqt qatorlari trilogiyasi — ARIMA va LSTM

14 kunlik lookback bilan 14 kunlik window bir narsami? 3 qism, 21 sahifadan iborat laboratoriya tushuntirish paneli.

Hozircha faqat **koreyscha nusxa** mavjud. Seriya 2026-11-11 da eng yangi laboratoriya koʻnikmasi bilan toʻliq qayta yozildi; avvalgi tarjimalar olib tashlandi va koreyscha nusxa koʻrib chiqilgach qayta tayyorlanadi. Boshlash: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.vi.html).

Qahramonlar: Professor, Yordamchi (Haru), Meva pashshasi tadqiqotchi, AbaBot, stajyor Sia (bellashuv hakami), stajyor Moa (tomoshabinlar, yoʻl koʻrsatuvchi) va oshkor qilinmagan uchta siluet X1–X3 (tomoshabinlar). Matn: CC BY-NC 4.0. Qahramonlar nomlari, tavsiflari va rasmlariga mualliflik huquqi Ahn Sangsunga tegishli; ruxsatsiz foydalanish mumkin emas.

---

<a id="ru"></a>

# Трилогия о временных рядах — ARIMA и LSTM

Ретроспектива (lookback) в 14 дней и окно (window) в 14 дней — это одно и то же? Учебная панель лаборатории из 3 частей и 21 страницы.

Сейчас доступна только **корейская версия**. 2026-11-11 серия полностью переписана по новейшему навыку лаборатории; прежние переводы сняты и будут сделаны заново после проверки корейской версии. Начать: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.vi.html).

Персонажи: Профессор, Ассистент (Хару), Исследователь Дрозофила, АбаБот, стажёр Сия (судья поединка), стажёр Моа (зрители, гид) и три нераскрытых силуэта X1–X3 (зрители). Текст: CC BY-NC 4.0. Имена, описания и рисунки персонажей принадлежат правообладателю Ahn Sangsun; использование без разрешения запрещено.

---

<a id="vi"></a>

# Bộ ba chuỗi thời gian — ARIMA và LSTM

Lookback 14 ngày và window 14 ngày có phải là một? Bảng điều khiển giải thích của phòng thí nghiệm gồm 3 phần, 21 trang.

Hiện chỉ có **bản tiếng Hàn**. Ngày 2026-11-11 bộ bài đã được viết lại toàn bộ theo kỹ năng phòng thí nghiệm mới nhất; các bản dịch cũ đã được gỡ xuống và sẽ được làm lại sau khi bản tiếng Hàn được duyệt. Bắt đầu: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.vi.html).

Nhân vật: Giáo sư, Trợ lý (Haru), Nhà nghiên cứu Ruồi giấm, AbaBot, thực tập sinh Sia (trọng tài cuộc đấu), thực tập sinh Moa (khán đài, hướng dẫn) và ba bóng đen chưa công bố X1–X3 (khán giả). Văn bản: CC BY-NC 4.0. Tên, thiết lập và hình vẽ các nhân vật thuộc quyền tác giả của Ahn Sangsun; không được sử dụng khi chưa được phép.

---

<a id="uz"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

![Vaqt qatorlari trilogiyasi muqovasi](assets/img/cover_index.webp)

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Vaqt qatorlari uch qismlik seriyasi — ARIMA va LSTM

Lookback 14 kun va window 14 kun bir narsami? Bir xil derazaga qarab ham ARIMA vaznli o‘rtacha, LSTM esa birikmani qidiradi. Necha kunga qaralishidan boshlab yashirin holat, yuqori o‘lcham va “neyron” nomining kinoyasigacha 3-qismning 21 sahifasi bo‘ylab boradigan laboratoriya sharhi boshqaruv paneli.

- Sayt: https://adminmrobo.github.io/timeseries-trilogy/00_answers.uz.html
- Mundarija: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.uz.html) · Testlar javoblari to‘plami: [00_answers.html](https://adminmrobo.github.io/timeseries-trilogy/00_answers.uz.html)
- Muallif · Ahn Sangsun (M-Robo kompaniyasi rahbari) · AI yordamida tayyorlangan

## Tillar

Hozir faqat **koreyscha nashr** mavjud. 2026-11-11 dagi so‘nggi laboratoriya mahorati bo‘yicha to‘liq qayta yozilganda oldingi xorijiy nashrlar (ingliz, xitoy, yapon, oʻzbek, rus, vyetnam tillari) olib tashlandi, koreyscha nashr tekshiruvdan o‘tgach qayta tayyorlanadi.

<!-- i18n:langtable -->
| Tillar | Fayl nomi | Ochish |
|---|---|---|
| 한국어 | `00_index.html` | [Ochish](https://adminmrobo.github.io/timeseries-trilogy/00_index.html) |
<!-- /i18n:langtable -->

## Nimalarni o‘rganasiz

| qism | Mavzu | Sahifa | Bellashuv natijasi (tekshiruv MAE, ming so‘m) |
|---|---|---|---|
| 1-qism | Necha kunga qarash — lookback·window, o‘qitish·tekshiruv·test bo‘lish, AR(14) qadam-baqadam, bir zumda vs siljib, uchta nomzod 7·14·30, o‘qitish namunalari soni | 1-1 ~ 1-7 | AR(14) 3.16 vs AR(30) 2.74 → AbaBot gʻolib |
| 2-qism | Bir xil deraza, boshqa g‘oya — hisoblagich turi vs o‘qish turi, LSTM eshiklari, vaznli yig‘indi vs chiziqsiz birikma, tekis yuza vs egilgan yuza, ifodalovchi o‘rganish, xususiyat muhandisligi | 2-1 ~ 2-7 | AR 2.89 vs LSTM 0.82 → AbaBot gʻolib |
| 3-qism | Yashirin holat, yuqori o‘lcham va “neyron” nomining kinoyasi — HMM va LSTM, yadro hiylasi, avval asosiy chiziq, ifodalilik va qidiruv, haddan tashqari moslashish va cheklash, konnektom | 3-1 ~ 3-7 | AR 3.08 vs LSTM 2.97 → durang (farq 5% ichida) |

3-qism oxirida yashirgan 50 kunlik testni bir marta ochamiz (LSTM 2.06, AR(30) 2.37). Hukm oldindan belgilangan qoida (tekshiruv mezoni) bo‘yicha o‘zgartirilmaydi.

## Sahifada nimalar bor

- Har sahifada: asl suhbatni saqlagan suhbat daftari, sahifaning o‘zida ishga tushiriladigan hisoblar (AR moslash, siljuvchi bashorat, kichik LSTM va MLP), atamalar pufakchalari, tekshiruv testlari (jami 178 savol)
- Har qismning oxirgi sahifasida bellashuv: stajyor Sia hakam bayrog‘ini ko‘taradi, stajyor Moa va tomoshabinlardan ba’zilari kuzatadi
- Bilimlar indeksi: 799 ta tushuncha, 1,126 ta munosabat (21 sahifa jami) · Ontologiya va bibliografiya to‘plami: JSON-LD, Turtle, CSV, CSL-JSON, BibTeX, RIS
- Har qismda Python kodi (numpy·statsmodels·PyTorch) — sahifadagi raqamlarni aynan qayta hosil qiladi
- Savdo yozuvi maʼlumotlari tushuntirish uchun yaratilgan model bo‘lib, haqiqiy maʼlumot emas.

## Qahramonlar

| Nomi | Vazifasi |
|---|---|
| Doktor | Tushuntirish va hukm. Hukm raqamlar bo‘yicha chiqariladi |
| Yordamchi (Haru) | Tajriba jarayoni va raqamlarni e’lon qilish. Hukm chiqarmaydi |
| Meva pashshasi tadqiqotchisi | Shubhalanuvchi tomon. Avval asosiy chiziq va tekshiruvga qaraydi |
| AbaBot | Ishonuvchi tomon. Yuqori raqamga tikadi |
| Stajyor Sia | Bellashuv hakami. Start signali va hukm tasdiqlash bayrog‘i |
| Stajyor Moa | Tomoshabinlar uchun qo‘llab-quvvatlash va yo‘riqnoma. Bellashuv tugagach choy taklif qiladi |
| Sir X1·X2·X3 | Tomoshabinlardan kimdir (siluet). Mundarijadagi “Sir do‘stlarni ko‘rish” tugmasini bosganda ko‘rinadi |

## Fayllar tarkibi

| Fayllar | Mazmun |
|---|---|
| `index.html` | Bosh sahifa (mundarijaga o‘tadi) |
| `00_index.html` | Mundarija, savdo yozuvlari ro‘yxati, bellashuv qoidalari, ma’ruzachi to‘plami, qahramonlar |
| `00_answers.html` | 178 test savolining javoblari va izohlari (bosma uchun) |
| `1_1_…html` ~ `3_7_…html` | 21 sahifali asosiy matn (barcha rasmlar bitta faylda) |
| `cover_manifest.json` | Muqova, ontologiya va tarjima holati ro‘yxati (holat paneli uchun) |
| `docs/` | Sahifalar bo‘yicha tasvir spetsifikatsiyasi, muqova ko‘rsatmalari (`COVER_PROMPTS_timeseries.md`), mundarija sarlavhasi va miniatyura ko‘rsatmalari (`THUMB_PROMPTS_timeseries.md`), bilimlar indeksiga kiritilganlar |
| `assets/img/` | 4 ta muqova rasmi (mundarija, 1-3 qismlar, 1600·960 WebP), mundarija sarlavha foni, 21 ta miniatyura, ulashish oldindan ko‘rinishi, `src/` ichidagi asl PNG fayllar |

Rasmlar Genspark yordamida yaratilgan (2026-11-11).

## Adabiyotlar

1. Box & Jenkins (1970), Time Series Analysis: Forecasting and Control
2. Hyndman & Athanasopoulos (2021), Forecasting: Principles and Practice (3rd ed.)
3. Hochreiter & Schmidhuber (1997), Long Short-Term Memory, Neural Computation
4. Gers, Schmidhuber & Cummins (2000), Learning to Forget: Continual Prediction with LSTM, Neural Computation
5. Rabiner (1989), A Tutorial on Hidden Markov Models and Selected Applications in Speech Recognition, Proceedings of the IEEE
6. Cortes & Vapnik (1995), Support-Vector Networks, Machine Learning
7. Aizerman, Braverman & Rozonoer (1964), Theoretical Foundations of the Potential Function Method in Pattern Recognition Learning
8. Rumelhart, Hinton & Williams (1986), Learning Representations by Back-Propagating Errors, Nature
9. Makridakis, Spiliotis & Assimakopoulos (2018), The M4 Competition: Results, Findings, Conclusion and Way Forward, IJF
10. Makridakis, Spiliotis & Assimakopoulos (2020), The M4 Competition: 100,000 Time Series and 61 Forecasting Methods, IJF
11. Smyl va boshqalar (2018), M4 Forecasting Competition: Introducing a New Hybrid ES-RNN Model, Uber Engineering Blog
12. Dorkenwald va boshqalar (2024), Neuronal Wiring Diagram of an Adult Brain, Nature
13. Balasubramanian (2021), Brain Power, PNAS

## Litsenziya

- Matn: [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/deed.en)
- Qahramonlar (Doktor · yordamchi Haru · meva pashshasi tadqiqotchisi · AbaBot · stajyor Sia · stajyor Moa · sir X1~X3) nomi, tavsifi va rasmlari muallif Ahn Sangsunga tegishli va ruxsatsiz ishlatib bo‘lmaydi.

## Yaratish vositalari

- Tushuntirish boshqaruv paneli: [ahnboat_lab_explainer](https://github.com/adminmrobo/ahnboat_lab_explainer) (ai-lab-explainer, qahramon to‘plami 1.4)
- Qahramon rasmlari: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (86d04ac)

---

<a id="en"></a>

# Time-Series Trilogy — ARIMA and LSTM

Is a 14-day lookback the same thing as a 14-day window? A lab explainer dashboard in 3 parts and 21 pages, from how many days to look back to hidden states, higher dimensions and the irony of the name "neural".

Only the **Korean edition** is available right now. The series was fully rewritten on 2026-11-11 with the latest lab skill; the earlier translated editions were taken down and will be rebuilt after the Korean edition is reviewed. Start here: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.uz.html).

Characters: Professor, Assistant (Haru), Fruit Fly Researcher, AbaBot, intern Sia (duel referee), intern Moa (audience, guide) and three unrevealed silhouettes X1–X3 (audience). Text: CC BY-NC 4.0. Character names, settings and artwork © Ahn Sangsun; not to be used without permission.

---

<a id="zh"></a>

# 时间序列三部曲 — ARIMA 与 LSTM

回看 14 天的 lookback 和 14 天的 window 是一回事吗？这是一套分 3 部、共 21 页的研究室讲解仪表板。

目前只有**韩语版**。本系列已于 2026-11-11 用最新的研究室技能全面重写，原有外语版已下架，韩语版审阅完成后会重新制作。入口：[00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.uz.html)。

登场人物：博士、助手（Haru）、果蝇研究员、算盘宝、实习生 西娅（对决裁判）、实习生 茉雅（观众席·引导），以及未公开的剪影 X1~X3（观众）。文字：CC BY-NC 4.0。角色名称、设定和图画的著作权属于 Ahn Sangsun，未经许可不得使用。

---

<a id="ja"></a>

# 時系列三部作 — ARIMA と LSTM

14日の lookback と 14日の window は同じものでしょうか。3部21ページでたどる研究室の解説ダッシュボードです。

現在は**韓国語版のみ**です。2026-11-11 に最新の研究室スキルで全面的に書き直し、以前の外国語版は取り下げました。韓国語版の確認が終わってから作り直します。入口：[00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.uz.html)。

登場人物：博士、助手（Haru）、ショウジョウバエ研究員、アバボット、インターンのシア（対決の審判）、インターンのモア（観客席・案内）、未公開のシルエット X1〜X3（観客）。文章：CC BY-NC 4.0。キャラクターの名前・設定・絵の著作権は Ahn Sangsun にあり、許可なく使うことはできません。

---

<a id="uz"></a>

# Vaqt qatorlari trilogiyasi — ARIMA va LSTM

14 kunlik lookback bilan 14 kunlik window bir narsami? 3 qism, 21 sahifadan iborat laboratoriya tushuntirish paneli.

Hozircha faqat **koreyscha nusxa** mavjud. Seriya 2026-11-11 da eng yangi laboratoriya koʻnikmasi bilan toʻliq qayta yozildi; avvalgi tarjimalar olib tashlandi va koreyscha nusxa koʻrib chiqilgach qayta tayyorlanadi. Boshlash: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.uz.html).

Qahramonlar: Professor, Yordamchi (Haru), Meva pashshasi tadqiqotchi, AbaBot, stajyor Sia (bellashuv hakami), stajyor Moa (tomoshabinlar, yoʻl koʻrsatuvchi) va oshkor qilinmagan uchta siluet X1–X3 (tomoshabinlar). Matn: CC BY-NC 4.0. Qahramonlar nomlari, tavsiflari va rasmlariga mualliflik huquqi Ahn Sangsunga tegishli; ruxsatsiz foydalanish mumkin emas.

---

<a id="ru"></a>

# Трилогия о временных рядах — ARIMA и LSTM

Ретроспектива (lookback) в 14 дней и окно (window) в 14 дней — это одно и то же? Учебная панель лаборатории из 3 частей и 21 страницы.

Сейчас доступна только **корейская версия**. 2026-11-11 серия полностью переписана по новейшему навыку лаборатории; прежние переводы сняты и будут сделаны заново после проверки корейской версии. Начать: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.uz.html).

Персонажи: Профессор, Ассистент (Хару), Исследователь Дрозофила, АбаБот, стажёр Сия (судья поединка), стажёр Моа (зрители, гид) и три нераскрытых силуэта X1–X3 (зрители). Текст: CC BY-NC 4.0. Имена, описания и рисунки персонажей принадлежат правообладателю Ahn Sangsun; использование без разрешения запрещено.

---

<a id="vi"></a>

# Bộ ba chuỗi thời gian — ARIMA và LSTM

Lookback 14 ngày và window 14 ngày có phải là một? Bảng điều khiển giải thích của phòng thí nghiệm gồm 3 phần, 21 trang.

Hiện chỉ có **bản tiếng Hàn**. Ngày 2026-11-11 bộ bài đã được viết lại toàn bộ theo kỹ năng phòng thí nghiệm mới nhất; các bản dịch cũ đã được gỡ xuống và sẽ được làm lại sau khi bản tiếng Hàn được duyệt. Bắt đầu: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.uz.html).

Nhân vật: Giáo sư, Trợ lý (Haru), Nhà nghiên cứu Ruồi giấm, AbaBot, thực tập sinh Sia (trọng tài cuộc đấu), thực tập sinh Moa (khán đài, hướng dẫn) và ba bóng đen chưa công bố X1–X3 (khán giả). Văn bản: CC BY-NC 4.0. Tên, thiết lập và hình vẽ các nhân vật thuộc quyền tác giả của Ahn Sangsun; không được sử dụng khi chưa được phép.

---

<a id="en"></a>

![Time Series Trilogy cover](assets/img/cover_index.webp)

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Time Series Trilogy — ARIMA and LSTM

Is lookback 14 days the same as window 14 days? On the same window, ARIMA finds a weighted average while the LSTM finds combinations. Starting from how many past days to look back, through hidden states and high dimensions, to the irony of the name "neural," this is a lab explainer dashboard that follows the 21 pages of Part 3.

- Site: https://adminmrobo.github.io/timeseries-trilogy/00_answers.en.html
- Index: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.en.html) · Quiz answer key: [00_answers.html](https://adminmrobo.github.io/timeseries-trilogy/00_answers.en.html)
- Article · Ahn Sangsun (CEO, M-Robo Inc.) · Drafted with AI assistance

## Language

Only the **Korean edition** exists for now. With the latest lab skill of 2026-11-11 the whole series was rewritten, and the earlier foreign-language editions (English, Chinese, Japanese, Uzbek, Russian, Vietnamese) were taken down. They will be rebuilt after the Korean edition is reviewed.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `00_index.html` | [Open](https://adminmrobo.github.io/timeseries-trilogy/00_index.html) |
<!-- /i18n:langtable -->

## What you will learn

| Part | Topic | Pages | Showdown result (validation MAE, 10,000 won) |
|---|---|---|---|
| Part 1 | How many past days to look back — lookback and window, splitting train/validation/test, AR(14) one step at a time, all at once vs rolling, three contenders 7·14·30, training sample count | 1-1 ~ 1-7 | AR(14) 3.16 vs AR(30) 2.74 → AbaBot wins |
| Part 2 | Same window, different thinking — calculator vs reader, LSTM gates, weighted sum vs nonlinear combination, flat vs curved surface, representation learning, feature engineering | 2-1 ~ 2-7 | AR 2.89 vs LSTM 0.82 → AbaBot wins |
| Part 3 | Hidden states, high dimensions, and the irony of "neural" — HMM and LSTM, the kernel trick, baseline first, expressiveness and search, overfitting and restraint, connectome | 3-1 ~ 3-7 | AR 3.08 vs LSTM 2.97 → tie (gap within 5%) |

At the end of Part 3 the sealed 50-day test is opened once (LSTM 2.06, AR(30) 2.37). The verdict is not changed from the pre-set rule (validation criterion).

## What the pages contain

- Each page: conversation notes that keep the original dialogue, calculations you run right on the page (AR fitting, rolling forecast, small LSTM and MLP), term callouts, check quizzes (178 questions in total)
- Each part ends with a showdown: Intern Sia holds the referee flag, Intern Moa and some people in the gallery watch
- Knowledge index: 799 concepts, 1,126 relations (21 pages total) · Ontology & bibliography package: JSON-LD, Turtle, CSV, CSL-JSON, BibTeX, RIS
- Python code for each part (numpy · statsmodels · PyTorch) — rebuilds the numbers on the pages as they are
- The sales-record data is a model made for explanation and is not real data.

## Characters

| Name | Role |
|---|---|
| Doctor | Explanation and verdicts. Verdicts follow the numbers |
| Assistant (Haru) | Runs the experiments and announces numbers. Does not judge |
| Fruit Fly Researcher | The skeptic. Looks at baselines and validation first |
| AbaBot | The confident one. Bets on high numbers |
| Intern Sia | Showdown referee. Gives the start signal and raises the verdict flag |
| Intern Moa | Gallery cheers and guidance. Offers tea when the showdown ends |
| Secret X1·X2·X3 | Someone in the gallery (silhouette). Appears after pressing the "View secret family" button on the index |

## File layout

| Files | Content |
|---|---|
| `index.html` | Front page (moves to the index) |
| `00_index.html` | Index, sales-record list, showdown rules, lecturer kit, characters |
| `00_answers.html` | Quiz answers with explanations for all 178 questions (for printing) |
| `1_1_…html` ~ `3_7_…html` | Main text, 21 pages (single file with all figures) |
| `cover_manifest.json` | Cover, ontology, translation status list (for the status board) |
| `docs/` | Per-page image specs, cover prompts (`COVER_PROMPTS_timeseries.md`), index head and thumbnail prompts (`THUMB_PROMPTS_timeseries.md`), knowledge-index entries |
| `assets/img/` | Four covers (index, Parts 1–3; 1600·960 WebP), index head background, 21 thumbnails, share preview, and the original PNGs in `src/` |

Images were made with Genspark (2026-11-11).

## References

1. Box & Jenkins (1970), Time Series Analysis: Forecasting and Control
2. Hyndman & Athanasopoulos (2021), Forecasting: Principles and Practice (3rd ed.)
3. Hochreiter & Schmidhuber (1997), Long Short-Term Memory, Neural Computation
4. Gers, Schmidhuber & Cummins (2000), Learning to Forget: Continual Prediction with LSTM, Neural Computation
5. Rabiner (1989), A Tutorial on Hidden Markov Models and Selected Applications in Speech Recognition, Proceedings of the IEEE
6. Cortes & Vapnik (1995), Support-Vector Networks, Machine Learning
7. Aizerman, Braverman & Rozonoer (1964), Theoretical Foundations of the Potential Function Method in Pattern Recognition Learning
8. Rumelhart, Hinton & Williams (1986), Learning Representations by Back-Propagating Errors, Nature
9. Makridakis, Spiliotis & Assimakopoulos (2018), The M4 Competition: Results, Findings, Conclusion and Way Forward, IJF
10. Makridakis, Spiliotis & Assimakopoulos (2020), The M4 Competition: 100,000 Time Series and 61 Forecasting Methods, IJF
11. Smyl et al. (2018), M4 Forecasting Competition: Introducing a New Hybrid ES-RNN Model, Uber Engineering Blog
12. Dorkenwald et al. (2024), Neuronal Wiring Diagram of an Adult Brain, Nature
13. Balasubramanian (2021), Brain Power, PNAS

## License

- Text: [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/deed.en)
- The names, settings, and artwork of the characters (Doctor · Assistant Haru · Fruit Fly Researcher · AbaBot · Intern Sia · Intern Moa · Secret X1–X3) belong to the author, Ahn Sangsun, and may not be used without permission.

## Tools used

- Explainer dashboard: [ahnboat_lab_explainer](https://github.com/adminmrobo/ahnboat_lab_explainer) (ai-lab-explainer, character pack 1.4)
- Character art: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (86d04ac)

---

<a id="en"></a>

# Time-Series Trilogy — ARIMA and LSTM

Is a 14-day lookback the same thing as a 14-day window? A lab explainer dashboard in 3 parts and 21 pages, from how many days to look back to hidden states, higher dimensions and the irony of the name "neural".

Only the **Korean edition** is available right now. The series was fully rewritten on 2026-11-11 with the latest lab skill; the earlier translated editions were taken down and will be rebuilt after the Korean edition is reviewed. Start here: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.en.html).

Characters: Professor, Assistant (Haru), Fruit Fly Researcher, AbaBot, intern Sia (duel referee), intern Moa (audience, guide) and three unrevealed silhouettes X1–X3 (audience). Text: CC BY-NC 4.0. Character names, settings and artwork © Ahn Sangsun; not to be used without permission.

---

<a id="zh"></a>

# 时间序列三部曲 — ARIMA 与 LSTM

回看 14 天的 lookback 和 14 天的 window 是一回事吗？这是一套分 3 部、共 21 页的研究室讲解仪表板。

目前只有**韩语版**。本系列已于 2026-11-11 用最新的研究室技能全面重写，原有外语版已下架，韩语版审阅完成后会重新制作。入口：[00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.en.html)。

登场人物：博士、助手（Haru）、果蝇研究员、算盘宝、实习生 西娅（对决裁判）、实习生 茉雅（观众席·引导），以及未公开的剪影 X1~X3（观众）。文字：CC BY-NC 4.0。角色名称、设定和图画的著作权属于 Ahn Sangsun，未经许可不得使用。

---

<a id="ja"></a>

# 時系列三部作 — ARIMA と LSTM

14日の lookback と 14日の window は同じものでしょうか。3部21ページでたどる研究室の解説ダッシュボードです。

現在は**韓国語版のみ**です。2026-11-11 に最新の研究室スキルで全面的に書き直し、以前の外国語版は取り下げました。韓国語版の確認が終わってから作り直します。入口：[00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.en.html)。

登場人物：博士、助手（Haru）、ショウジョウバエ研究員、アバボット、インターンのシア（対決の審判）、インターンのモア（観客席・案内）、未公開のシルエット X1〜X3（観客）。文章：CC BY-NC 4.0。キャラクターの名前・設定・絵の著作権は Ahn Sangsun にあり、許可なく使うことはできません。

---

<a id="uz"></a>

# Vaqt qatorlari trilogiyasi — ARIMA va LSTM

14 kunlik lookback bilan 14 kunlik window bir narsami? 3 qism, 21 sahifadan iborat laboratoriya tushuntirish paneli.

Hozircha faqat **koreyscha nusxa** mavjud. Seriya 2026-11-11 da eng yangi laboratoriya koʻnikmasi bilan toʻliq qayta yozildi; avvalgi tarjimalar olib tashlandi va koreyscha nusxa koʻrib chiqilgach qayta tayyorlanadi. Boshlash: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.en.html).

Qahramonlar: Professor, Yordamchi (Haru), Meva pashshasi tadqiqotchi, AbaBot, stajyor Sia (bellashuv hakami), stajyor Moa (tomoshabinlar, yoʻl koʻrsatuvchi) va oshkor qilinmagan uchta siluet X1–X3 (tomoshabinlar). Matn: CC BY-NC 4.0. Qahramonlar nomlari, tavsiflari va rasmlariga mualliflik huquqi Ahn Sangsunga tegishli; ruxsatsiz foydalanish mumkin emas.

---

<a id="ru"></a>

# Трилогия о временных рядах — ARIMA и LSTM

Ретроспектива (lookback) в 14 дней и окно (window) в 14 дней — это одно и то же? Учебная панель лаборатории из 3 частей и 21 страницы.

Сейчас доступна только **корейская версия**. 2026-11-11 серия полностью переписана по новейшему навыку лаборатории; прежние переводы сняты и будут сделаны заново после проверки корейской версии. Начать: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.en.html).

Персонажи: Профессор, Ассистент (Хару), Исследователь Дрозофила, АбаБот, стажёр Сия (судья поединка), стажёр Моа (зрители, гид) и три нераскрытых силуэта X1–X3 (зрители). Текст: CC BY-NC 4.0. Имена, описания и рисунки персонажей принадлежат правообладателю Ahn Sangsun; использование без разрешения запрещено.

---

<a id="vi"></a>

# Bộ ba chuỗi thời gian — ARIMA và LSTM

Lookback 14 ngày và window 14 ngày có phải là một? Bảng điều khiển giải thích của phòng thí nghiệm gồm 3 phần, 21 trang.

Hiện chỉ có **bản tiếng Hàn**. Ngày 2026-11-11 bộ bài đã được viết lại toàn bộ theo kỹ năng phòng thí nghiệm mới nhất; các bản dịch cũ đã được gỡ xuống và sẽ được làm lại sau khi bản tiếng Hàn được duyệt. Bắt đầu: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.en.html).

Nhân vật: Giáo sư, Trợ lý (Haru), Nhà nghiên cứu Ruồi giấm, AbaBot, thực tập sinh Sia (trọng tài cuộc đấu), thực tập sinh Moa (khán đài, hướng dẫn) và ba bóng đen chưa công bố X1–X3 (khán giả). Văn bản: CC BY-NC 4.0. Tên, thiết lập và hình vẽ các nhân vật thuộc quyền tác giả của Ahn Sangsun; không được sử dụng khi chưa được phép.

---

<a id="zh"></a>

![时间序列三部曲封面](assets/img/cover_index.webp)

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# 时间序列三部曲 —— ARIMA 与 LSTM

lookback 14 天和 window 14 天是同一回事吗？同一个窗口里，ARIMA 求加权平均，LSTM 寻找组合。从要回看多少天开始，一直讲到隐藏状态、高维，以及“神经”这个名字的讽刺，是一份 21 页第三部分的实验室解说仪表盘。

- 站点：https://adminmrobo.github.io/timeseries-trilogy/00_answers.zh.html
- 目录：[00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.zh.html) · 测验答案汇总：[00_answers.html](https://adminmrobo.github.io/timeseries-trilogy/00_answers.zh.html)
- 文 · 安尚善（M-Robo 公司 CEO）· AI 辅助制作

## 语言

目前**仅提供韩文版**。2026-11-11 用最新实验室技能全面重写，之前的外文版（英、中、日、乌兹别克、俄、越南）已下线，韩文版审阅完成后会重新制作。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `00_index.html` | [直接查看](https://adminmrobo.github.io/timeseries-trilogy/00_index.html) |
<!-- /i18n:langtable -->

## 将学到什么

| 部分 | 主题 | 页 | 对决结果（验证 MAE，万元） |
|---|---|---|---|
| 第 1 部分 | 要回看多少天 —— lookback·window、训练·验证·测试划分、AR(14) 逐步、一次性 vs 滚动、三位选手 7·14·30、训练样本数 | 1-1 ~ 1-7 | AR(14) 3.16 vs AR(30) 2.74 → 算盘宝胜 |
| 第 2 部分 | 同一个窗口，不同的想法 —— 计算器型 vs 阅读型、LSTM 门、加权和 vs 非线性组合、平坦的面 vs 弯曲的面、表示学习、特征工程 | 2-1 ~ 2-7 | AR 2.89 vs LSTM 0.82 → 算盘宝胜 |
| 第 3 部分 | 隐藏状态、高维，以及神经的讽刺 —— HMM 与 LSTM、核技巧、先设基线、表达力与探索、过拟合与节制、连接组 | 3-1 ~ 3-7 | AR 3.08 vs LSTM 2.97 → 平局（差距在 5% 以内） |

在第 3 部分结尾打开一次曾经封存的 50 天测试（LSTM 2.06，AR(30) 2.37）。判定不按结果改，仍遵循事先定好的规则（验证标准）。

## 页面包含的内容

- 每页：保留原始对话的对话笔记、页面内可直接运行的计算（AR 拟合、滚动预测、小型 LSTM·MLP）、术语气泡、确认测验（共 178 题）
- 每部分末页有对决：实习生西娅举着裁判旗，实习生茉雅和观众席上的人们观战
- 知识索引：概念799个，关系1,126条（21页合计） · 本体·文献包：JSON-LD, Turtle, CSV, CSL-JSON, BibTeX, RIS
- 每部分都有 Python 代码（numpy·statsmodels·PyTorch）——能原样重现页面上的数字
- 销售记录数据是为说明而制作的模拟数据，并非真实数据。

## 登场人物

| 名字 | 角色 |
|---|---|
| 博士 | 讲解与判定。判定以数字为准 |
| 助手（Haru） | 实验进行与公布数字。不做判定 |
| 果蝇研究员 | 持怀疑态度。先看基线和验证 |
| 算盘宝 | 充满自信。押注高分数 |
| 实习生西娅 | 对决裁判。发出开始信号与判定确认旗 |
| 实习生茉雅 | 观众席的应援与引导。对决结束后请大家喝茶 |
| 未公开 X1·X2·X3 | 观众席上的某人（剪影）。需点击目录中的“查看未公开家人”按钮才能看到 |

## 文件构成

| 文件 | 内容 |
|---|---|
| `index.html` | 首页（跳转到目录） |
| `00_index.html` | 目录、销售记录列表、对决规则、讲师套件、登场人物 |
| `00_answers.html` | 测验 178 题的答案与解析（打印版） |
| `1_1_…html` ~ `3_7_…html` | 正文 21 页（包含全部图片的单一文件） |
| `cover_manifest.json` | 封面·本体·翻译现状列表（用于现状看板） |
| `docs/` | 各页图片说明书、封面提示词（`COVER_PROMPTS_timeseries.md`）、目录头图与缩略图提示词（`THUMB_PROMPTS_timeseries.md`）、知识索引登记项 |
| `assets/img/` | 封面 4 张（目录·第 1~3 部分，1600·960 WebP）、目录头图背景、缩略图 21 张、分享预览图、`src/` 中保存的原始 PNG |

图片由 Genspark 生成（2026-11-11）。

## 参考文献

1. Box & Jenkins (1970), Time Series Analysis: Forecasting and Control
2. Hyndman & Athanasopoulos (2021), Forecasting: Principles and Practice (3rd ed.)
3. Hochreiter & Schmidhuber (1997), Long Short-Term Memory, Neural Computation
4. Gers, Schmidhuber & Cummins (2000), Learning to Forget: Continual Prediction with LSTM, Neural Computation
5. Rabiner (1989), A Tutorial on Hidden Markov Models and Selected Applications in Speech Recognition, Proceedings of the IEEE
6. Cortes & Vapnik (1995), Support-Vector Networks, Machine Learning
7. Aizerman, Braverman & Rozonoer (1964), Theoretical Foundations of the Potential Function Method in Pattern Recognition Learning
8. Rumelhart, Hinton & Williams (1986), Learning Representations by Back-Propagating Errors, Nature
9. Makridakis, Spiliotis & Assimakopoulos (2018), The M4 Competition: Results, Findings, Conclusion and Way Forward, IJF
10. Makridakis, Spiliotis & Assimakopoulos (2020), The M4 Competition: 100,000 Time Series and 61 Forecasting Methods, IJF
11. Smyl 等 (2018), M4 Forecasting Competition: Introducing a New Hybrid ES-RNN Model, Uber Engineering Blog
12. Dorkenwald 等 (2024), Neuronal Wiring Diagram of an Adult Brain, Nature
13. Balasubramanian (2021), Brain Power, PNAS

## 许可协议

- 文字：[CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/deed.en)
- 角色（博士 · 助手 Haru · 果蝇研究员 · 算盘宝 · 实习生西娅 · 实习生茉雅 · 未公开 X1~X3）的名字、设定与插图版权归作者安尚善所有，未经许可不得使用。

## 制作工具

- 解说仪表盘：[ahnboat_lab_explainer](https://github.com/adminmrobo/ahnboat_lab_explainer)（ai-lab-explainer，角色包 1.4）
- 角色插图：[fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)（86d04ac）

---

<a id="en"></a>

# Time-Series Trilogy — ARIMA and LSTM

Is a 14-day lookback the same thing as a 14-day window? A lab explainer dashboard in 3 parts and 21 pages, from how many days to look back to hidden states, higher dimensions and the irony of the name "neural".

Only the **Korean edition** is available right now. The series was fully rewritten on 2026-11-11 with the latest lab skill; the earlier translated editions were taken down and will be rebuilt after the Korean edition is reviewed. Start here: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.zh.html).

Characters: Professor, Assistant (Haru), Fruit Fly Researcher, AbaBot, intern Sia (duel referee), intern Moa (audience, guide) and three unrevealed silhouettes X1–X3 (audience). Text: CC BY-NC 4.0. Character names, settings and artwork © Ahn Sangsun; not to be used without permission.

---

<a id="zh"></a>

# 时间序列三部曲 — ARIMA 与 LSTM

回看 14 天的 lookback 和 14 天的 window 是一回事吗？这是一套分 3 部、共 21 页的研究室讲解仪表板。

目前只有**韩语版**。本系列已于 2026-11-11 用最新的研究室技能全面重写，原有外语版已下架，韩语版审阅完成后会重新制作。入口：[00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.zh.html)。

登场人物：博士、助手（Haru）、果蝇研究员、算盘宝、实习生 西娅（对决裁判）、实习生 茉雅（观众席·引导），以及未公开的剪影 X1~X3（观众）。文字：CC BY-NC 4.0。角色名称、设定和图画的著作权属于 Ahn Sangsun，未经许可不得使用。

---

<a id="ja"></a>

# 時系列三部作 — ARIMA と LSTM

14日の lookback と 14日の window は同じものでしょうか。3部21ページでたどる研究室の解説ダッシュボードです。

現在は**韓国語版のみ**です。2026-11-11 に最新の研究室スキルで全面的に書き直し、以前の外国語版は取り下げました。韓国語版の確認が終わってから作り直します。入口：[00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.zh.html)。

登場人物：博士、助手（Haru）、ショウジョウバエ研究員、アバボット、インターンのシア（対決の審判）、インターンのモア（観客席・案内）、未公開のシルエット X1〜X3（観客）。文章：CC BY-NC 4.0。キャラクターの名前・設定・絵の著作権は Ahn Sangsun にあり、許可なく使うことはできません。

---

<a id="uz"></a>

# Vaqt qatorlari trilogiyasi — ARIMA va LSTM

14 kunlik lookback bilan 14 kunlik window bir narsami? 3 qism, 21 sahifadan iborat laboratoriya tushuntirish paneli.

Hozircha faqat **koreyscha nusxa** mavjud. Seriya 2026-11-11 da eng yangi laboratoriya koʻnikmasi bilan toʻliq qayta yozildi; avvalgi tarjimalar olib tashlandi va koreyscha nusxa koʻrib chiqilgach qayta tayyorlanadi. Boshlash: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.zh.html).

Qahramonlar: Professor, Yordamchi (Haru), Meva pashshasi tadqiqotchi, AbaBot, stajyor Sia (bellashuv hakami), stajyor Moa (tomoshabinlar, yoʻl koʻrsatuvchi) va oshkor qilinmagan uchta siluet X1–X3 (tomoshabinlar). Matn: CC BY-NC 4.0. Qahramonlar nomlari, tavsiflari va rasmlariga mualliflik huquqi Ahn Sangsunga tegishli; ruxsatsiz foydalanish mumkin emas.

---

<a id="ru"></a>

# Трилогия о временных рядах — ARIMA и LSTM

Ретроспектива (lookback) в 14 дней и окно (window) в 14 дней — это одно и то же? Учебная панель лаборатории из 3 частей и 21 страницы.

Сейчас доступна только **корейская версия**. 2026-11-11 серия полностью переписана по новейшему навыку лаборатории; прежние переводы сняты и будут сделаны заново после проверки корейской версии. Начать: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.zh.html).

Персонажи: Профессор, Ассистент (Хару), Исследователь Дрозофила, АбаБот, стажёр Сия (судья поединка), стажёр Моа (зрители, гид) и три нераскрытых силуэта X1–X3 (зрители). Текст: CC BY-NC 4.0. Имена, описания и рисунки персонажей принадлежат правообладателю Ahn Sangsun; использование без разрешения запрещено.

---

<a id="vi"></a>

# Bộ ba chuỗi thời gian — ARIMA và LSTM

Lookback 14 ngày và window 14 ngày có phải là một? Bảng điều khiển giải thích của phòng thí nghiệm gồm 3 phần, 21 trang.

Hiện chỉ có **bản tiếng Hàn**. Ngày 2026-11-11 bộ bài đã được viết lại toàn bộ theo kỹ năng phòng thí nghiệm mới nhất; các bản dịch cũ đã được gỡ xuống và sẽ được làm lại sau khi bản tiếng Hàn được duyệt. Bắt đầu: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.zh.html).

Nhân vật: Giáo sư, Trợ lý (Haru), Nhà nghiên cứu Ruồi giấm, AbaBot, thực tập sinh Sia (trọng tài cuộc đấu), thực tập sinh Moa (khán đài, hướng dẫn) và ba bóng đen chưa công bố X1–X3 (khán giả). Văn bản: CC BY-NC 4.0. Tên, thiết lập và hình vẽ các nhân vật thuộc quyền tác giả của Ahn Sangsun; không được sử dụng khi chưa được phép.

---

<a id="ja"></a>

![Time Series Trilogy cover](assets/img/cover_index.webp)

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# 時系列3部作 — ARIMAとLSTM

Is the lookback of 14 days the same as the window of 14 days? Looking at the same window, ARIMA finds a weighted average while the LSTM finds a combination. Starting from how many days to look back, through hidden states and high dimensions to the irony of the name “neural,” this is a lab-explainer dashboard that follows the 21 pages of Part 3.

- Site: https://adminmrobo.github.io/timeseries-trilogy/00_answers.ja.html
- Index: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.ja.html) · Quiz answer collection: [00_answers.html](https://adminmrobo.github.io/timeseries-trilogy/00_answers.ja.html)
- Written by Ahn Sangsun (M-Robo Inc. CEO) · Made with AI assistance

## Languages

Right now there is **only the Korean edition**. With the full rewrite using the latest lab skill on 2026-11-11, the earlier foreign-language editions (English, Chinese, Japanese, Uzbek, Russian, Vietnamese) were taken down, and they will be rebuilt once the Korean edition review is done.

<!-- i18n:langtable -->
| Languages | File name | Open directly |
|---|---|---|
| 한국어 | `00_index.html` | [Open directly](https://adminmrobo.github.io/timeseries-trilogy/00_index.html) |
<!-- /i18n:langtable -->

## What you will learn

| 部 | Topic | ページ | 対決結果（検証MAE、万ウォン） |
|---|---|---|---|
| 第1部 | How many days to look back — lookback and window, splitting training/validation/test, AR(14) one step at a time, all-at-once vs rolling, three contenders 7·14·30, number of training samples | 1-1 ~ 1-7 | AR(14) 3.16 vs AR(30) 2.74 → Abacus-bot wins |
| 第2部 | Same window, different thinking — calculator-type vs reader-type, LSTM gates, weighted sum vs nonlinear combination, flat surface vs curved surface, representation learning, feature engineering | 2-1 ~ 2-7 | AR 2.89 vs LSTM 0.82 → Abacus-bot wins |
| 第3部 | Hidden states, high dimensions, and the irony of “neural” — HMM and LSTM, kernel trick, baseline first, expressiveness and search, overfitting and restraint, connectome | 3-1 ~ 3-7 | AR 3.08 vs LSTM 2.97 → draw (gap within 5%) |

At the end of Part 3, the sealed 50-day test is opened once (LSTM 2.06, AR(30) 2.37). The verdict is not changed from the pre-set rule (validation basis).

## What the pages contain

- Each page: conversation notes that keep the original dialogue, calculations you can run right on the page (AR fitting, rolling forecast, small LSTM and MLP), term speech bubbles, check quizzes (178 questions in total)
- Each part ends with a match: intern Sia raises the referee flag, while intern Moa and someone in the audience watch
- 知識索引：概念799件、関係1,126件（21ページ合計）· オントロジー・書誌パッケージ：JSON-LD、Turtle、CSV、CSL-JSON、BibTeX、RIS
- Python code for each part (numpy · statsmodels · PyTorch) — recreates the page's numbers as-is
- The sales record data is a model made for explanation and is not real data.

## 登場人物

| 名前 | Role |
|---|---|
| Doctor | Explanation and verdicts. Verdicts follow the numbers |
| Assistant (Haru) | Runs experiments and announces numbers. Does not give verdicts |
| Fruit fly researcher | The skeptic. Checks the baseline and validation first |
| Abacus-bot | The confident one. Bets on high numbers |
| Intern Sia | Match referee. Start signal and verdict-check flag |
| Intern Moa | Audience cheering and guidance. Offers tea when the match ends |
| Unreleased X1·X2·X3 | Someone in the audience (silhouette). Appears after pressing the "View unreleased family" button on the index |

## File layout

| ファイル | 内容 |
|---|---|
| `index.html` | Front page (moves to index) |
| `00_index.html` | Index, sales record list, match rules, instructor kit, characters |
| `00_answers.html` | Quiz 178 questions with answers and explanations (for printing) |
| `1_1_…html` ~ `3_7_…html` | Main text 21 pages (single file with all figures) |
| `cover_manifest.json` | Cover, ontology, translation status list (for the status board) |
| `docs/` | Per-page image specs, cover prompts (`COVER_PROMPTS_timeseries.md`), index head and thumbnail prompts (`THUMB_PROMPTS_timeseries.md`), knowledge index entries |
| `assets/img/` | 4 covers (index, Parts 1–3, 1600·960 WebP), index head background, 21 thumbnails, share preview, original PNGs received in `src/` |

Figures were made with Genspark (2026-11-11).

## References

1. Box & Jenkins (1970), Time Series Analysis: Forecasting and Control
2. Hyndman & Athanasopoulos (2021), Forecasting: Principles and Practice (3rd ed.)
3. Hochreiter & Schmidhuber (1997), Long Short-Term Memory, Neural Computation
4. Gers, Schmidhuber & Cummins (2000), Learning to Forget: Continual Prediction with LSTM, Neural Computation
5. Rabiner (1989), A Tutorial on Hidden Markov Models and Selected Applications in Speech Recognition, Proceedings of the IEEE
6. Cortes & Vapnik (1995), Support-Vector Networks, Machine Learning
7. Aizerman, Braverman & Rozonoer (1964), Theoretical Foundations of the Potential Function Method in Pattern Recognition Learning
8. Rumelhart, Hinton & Williams (1986), Learning Representations by Back-Propagating Errors, Nature
9. Makridakis, Spiliotis & Assimakopoulos (2018), The M4 Competition: Results, Findings, Conclusion and Way Forward, IJF
10. Makridakis, Spiliotis & Assimakopoulos (2020), The M4 Competition: 100,000 Time Series and 61 Forecasting Methods, IJF
11. Smyl et al. (2018), M4 Forecasting Competition: Introducing a New Hybrid ES-RNN Model, Uber Engineering Blog
12. Dorkenwald et al. (2024), Neuronal Wiring Diagram of an Adult Brain, Nature
13. Balasubramanian (2021), Brain Power, PNAS

## License

- Text: [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/deed.en)
- The characters (Doctor · Assistant Haru · Fruit fly researcher · Abacus-bot · Intern Sia · Intern Moa · Unreleased X1–X3) — their names, settings, and art are owned by the rights holder Ahn Sangsun and may not be used without permission.

## Tools used

- Explainer dashboard: [ahnboat_lab_explainer](https://github.com/adminmrobo/ahnboat_lab_explainer) (ai-lab-explainer, character pack 1.4)
- Character art: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (86d04ac)

---

<a id="en"></a>

# Time-Series Trilogy — ARIMA and LSTM

Is a 14-day lookback the same thing as a 14-day window? A lab explainer dashboard in 3 parts and 21 pages, from how many days to look back to hidden states, higher dimensions and the irony of the name "neural".

Only the **Korean edition** is available right now. The series was fully rewritten on 2026-11-11 with the latest lab skill; the earlier translated editions were taken down and will be rebuilt after the Korean edition is reviewed. Start here: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.ja.html).

Characters: Professor, Assistant (Haru), Fruit Fly Researcher, AbaBot, intern Sia (duel referee), intern Moa (audience, guide) and three unrevealed silhouettes X1–X3 (audience). Text: CC BY-NC 4.0. Character names, settings and artwork © Ahn Sangsun; not to be used without permission.

---

<a id="zh"></a>

# 时间序列三部曲 — ARIMA 与 LSTM

回看 14 天的 lookback 和 14 天的 window 是一回事吗？这是一套分 3 部、共 21 页的研究室讲解仪表板。

目前只有**韩语版**。本系列已于 2026-11-11 用最新的研究室技能全面重写，原有外语版已下架，韩语版审阅完成后会重新制作。入口：[00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.ja.html)。

登场人物：博士、助手（Haru）、果蝇研究员、算盘宝、实习生 西娅（对决裁判）、实习生 茉雅（观众席·引导），以及未公开的剪影 X1~X3（观众）。文字：CC BY-NC 4.0。角色名称、设定和图画的著作权属于 Ahn Sangsun，未经许可不得使用。

---

<a id="ja"></a>

# 時系列三部作 — ARIMA と LSTM

14日の lookback と 14日の window は同じものでしょうか。3部21ページでたどる研究室の解説ダッシュボードです。

現在は**韓国語版のみ**です。2026-11-11 に最新の研究室スキルで全面的に書き直し、以前の外国語版は取り下げました。韓国語版の確認が終わってから作り直します。入口：[00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.ja.html)。

登場人物：博士、助手（Haru）、ショウジョウバエ研究員、アバボット、インターンのシア（対決の審判）、インターンのモア（観客席・案内）、未公開のシルエット X1〜X3（観客）。文章：CC BY-NC 4.0。キャラクターの名前・設定・絵の著作権は Ahn Sangsun にあり、許可なく使うことはできません。

---

<a id="uz"></a>

# Vaqt qatorlari trilogiyasi — ARIMA va LSTM

14 kunlik lookback bilan 14 kunlik window bir narsami? 3 qism, 21 sahifadan iborat laboratoriya tushuntirish paneli.

Hozircha faqat **koreyscha nusxa** mavjud. Seriya 2026-11-11 da eng yangi laboratoriya koʻnikmasi bilan toʻliq qayta yozildi; avvalgi tarjimalar olib tashlandi va koreyscha nusxa koʻrib chiqilgach qayta tayyorlanadi. Boshlash: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.ja.html).

Qahramonlar: Professor, Yordamchi (Haru), Meva pashshasi tadqiqotchi, AbaBot, stajyor Sia (bellashuv hakami), stajyor Moa (tomoshabinlar, yoʻl koʻrsatuvchi) va oshkor qilinmagan uchta siluet X1–X3 (tomoshabinlar). Matn: CC BY-NC 4.0. Qahramonlar nomlari, tavsiflari va rasmlariga mualliflik huquqi Ahn Sangsunga tegishli; ruxsatsiz foydalanish mumkin emas.

---

<a id="ru"></a>

# Трилогия о временных рядах — ARIMA и LSTM

Ретроспектива (lookback) в 14 дней и окно (window) в 14 дней — это одно и то же? Учебная панель лаборатории из 3 частей и 21 страницы.

Сейчас доступна только **корейская версия**. 2026-11-11 серия полностью переписана по новейшему навыку лаборатории; прежние переводы сняты и будут сделаны заново после проверки корейской версии. Начать: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.ja.html).

Персонажи: Профессор, Ассистент (Хару), Исследователь Дрозофила, АбаБот, стажёр Сия (судья поединка), стажёр Моа (зрители, гид) и три нераскрытых силуэта X1–X3 (зрители). Текст: CC BY-NC 4.0. Имена, описания и рисунки персонажей принадлежат правообладателю Ahn Sangsun; использование без разрешения запрещено.

---

<a id="vi"></a>

# Bộ ba chuỗi thời gian — ARIMA và LSTM

Lookback 14 ngày và window 14 ngày có phải là một? Bảng điều khiển giải thích của phòng thí nghiệm gồm 3 phần, 21 trang.

Hiện chỉ có **bản tiếng Hàn**. Ngày 2026-11-11 bộ bài đã được viết lại toàn bộ theo kỹ năng phòng thí nghiệm mới nhất; các bản dịch cũ đã được gỡ xuống và sẽ được làm lại sau khi bản tiếng Hàn được duyệt. Bắt đầu: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.ja.html).

Nhân vật: Giáo sư, Trợ lý (Haru), Nhà nghiên cứu Ruồi giấm, AbaBot, thực tập sinh Sia (trọng tài cuộc đấu), thực tập sinh Moa (khán đài, hướng dẫn) và ba bóng đen chưa công bố X1–X3 (khán giả). Văn bản: CC BY-NC 4.0. Tên, thiết lập và hình vẽ các nhân vật thuộc quyền tác giả của Ahn Sangsun; không được sử dụng khi chưa được phép.

---

<a id="uz"></a>

![Vaqt qatorlari trilogiyasi muqovasi](assets/img/cover_index.webp)

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Vaqt qatorlari uch qismlik seriyasi — ARIMA va LSTM

Lookback 14 kun va window 14 kun bir narsami? Bir xil derazaga qarab ham ARIMA vaznli o‘rtacha, LSTM esa birikmani qidiradi. Necha kunga qaralishidan boshlab yashirin holat, yuqori o‘lcham va “neyron” nomining kinoyasigacha 3-qismning 21 sahifasi bo‘ylab boradigan laboratoriya sharhi boshqaruv paneli.

- Sayt: https://adminmrobo.github.io/timeseries-trilogy/00_answers.uz.html
- Mundarija: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.uz.html) · Testlar javoblari to‘plami: [00_answers.html](https://adminmrobo.github.io/timeseries-trilogy/00_answers.uz.html)
- Muallif · Ahn Sangsun (M-Robo kompaniyasi rahbari) · AI yordamida tayyorlangan

## Tillar

Hozir faqat **koreyscha nashr** mavjud. 2026-11-11 dagi so‘nggi laboratoriya mahorati bo‘yicha to‘liq qayta yozilganda oldingi xorijiy nashrlar (ingliz, xitoy, yapon, oʻzbek, rus, vyetnam tillari) olib tashlandi, koreyscha nashr tekshiruvdan o‘tgach qayta tayyorlanadi.

<!-- i18n:langtable -->
| Tillar | Fayl nomi | Ochish |
|---|---|---|
| 한국어 | `00_index.html` | [Ochish](https://adminmrobo.github.io/timeseries-trilogy/00_index.html) |
<!-- /i18n:langtable -->

## Nimalarni o‘rganasiz

| qism | Mavzu | Sahifa | Bellashuv natijasi (tekshiruv MAE, ming so‘m) |
|---|---|---|---|
| 1-qism | Necha kunga qarash — lookback·window, o‘qitish·tekshiruv·test bo‘lish, AR(14) qadam-baqadam, bir zumda vs siljib, uchta nomzod 7·14·30, o‘qitish namunalari soni | 1-1 ~ 1-7 | AR(14) 3.16 vs AR(30) 2.74 → AbaBot gʻolib |
| 2-qism | Bir xil deraza, boshqa g‘oya — hisoblagich turi vs o‘qish turi, LSTM eshiklari, vaznli yig‘indi vs chiziqsiz birikma, tekis yuza vs egilgan yuza, ifodalovchi o‘rganish, xususiyat muhandisligi | 2-1 ~ 2-7 | AR 2.89 vs LSTM 0.82 → AbaBot gʻolib |
| 3-qism | Yashirin holat, yuqori o‘lcham va “neyron” nomining kinoyasi — HMM va LSTM, yadro hiylasi, avval asosiy chiziq, ifodalilik va qidiruv, haddan tashqari moslashish va cheklash, konnektom | 3-1 ~ 3-7 | AR 3.08 vs LSTM 2.97 → durang (farq 5% ichida) |

3-qism oxirida yashirgan 50 kunlik testni bir marta ochamiz (LSTM 2.06, AR(30) 2.37). Hukm oldindan belgilangan qoida (tekshiruv mezoni) bo‘yicha o‘zgartirilmaydi.

## Sahifada nimalar bor

- Har sahifada: asl suhbatni saqlagan suhbat daftari, sahifaning o‘zida ishga tushiriladigan hisoblar (AR moslash, siljuvchi bashorat, kichik LSTM va MLP), atamalar pufakchalari, tekshiruv testlari (jami 178 savol)
- Har qismning oxirgi sahifasida bellashuv: stajyor Sia hakam bayrog‘ini ko‘taradi, stajyor Moa va tomoshabinlardan ba’zilari kuzatadi
- Bilimlar indeksi: 799 ta tushuncha, 1,126 ta munosabat (21 sahifa jami) · Ontologiya va bibliografiya to‘plami: JSON-LD, Turtle, CSV, CSL-JSON, BibTeX, RIS
- Har qismda Python kodi (numpy·statsmodels·PyTorch) — sahifadagi raqamlarni aynan qayta hosil qiladi
- Savdo yozuvi maʼlumotlari tushuntirish uchun yaratilgan model bo‘lib, haqiqiy maʼlumot emas.

## Qahramonlar

| Nomi | Vazifasi |
|---|---|
| Doktor | Tushuntirish va hukm. Hukm raqamlar bo‘yicha chiqariladi |
| Yordamchi (Haru) | Tajriba jarayoni va raqamlarni e’lon qilish. Hukm chiqarmaydi |
| Meva pashshasi tadqiqotchisi | Shubhalanuvchi tomon. Avval asosiy chiziq va tekshiruvga qaraydi |
| AbaBot | Ishonuvchi tomon. Yuqori raqamga tikadi |
| Stajyor Sia | Bellashuv hakami. Start signali va hukm tasdiqlash bayrog‘i |
| Stajyor Moa | Tomoshabinlar uchun qo‘llab-quvvatlash va yo‘riqnoma. Bellashuv tugagach choy taklif qiladi |
| Sir X1·X2·X3 | Tomoshabinlardan kimdir (siluet). Mundarijadagi “Sir do‘stlarni ko‘rish” tugmasini bosganda ko‘rinadi |

## Fayllar tarkibi

| Fayllar | Mazmun |
|---|---|
| `index.html` | Bosh sahifa (mundarijaga o‘tadi) |
| `00_index.html` | Mundarija, savdo yozuvlari ro‘yxati, bellashuv qoidalari, ma’ruzachi to‘plami, qahramonlar |
| `00_answers.html` | 178 test savolining javoblari va izohlari (bosma uchun) |
| `1_1_…html` ~ `3_7_…html` | 21 sahifali asosiy matn (barcha rasmlar bitta faylda) |
| `cover_manifest.json` | Muqova, ontologiya va tarjima holati ro‘yxati (holat paneli uchun) |
| `docs/` | Sahifalar bo‘yicha tasvir spetsifikatsiyasi, muqova ko‘rsatmalari (`COVER_PROMPTS_timeseries.md`), mundarija sarlavhasi va miniatyura ko‘rsatmalari (`THUMB_PROMPTS_timeseries.md`), bilimlar indeksiga kiritilganlar |
| `assets/img/` | 4 ta muqova rasmi (mundarija, 1-3 qismlar, 1600·960 WebP), mundarija sarlavha foni, 21 ta miniatyura, ulashish oldindan ko‘rinishi, `src/` ichidagi asl PNG fayllar |

Rasmlar Genspark yordamida yaratilgan (2026-11-11).

## Adabiyotlar

1. Box & Jenkins (1970), Time Series Analysis: Forecasting and Control
2. Hyndman & Athanasopoulos (2021), Forecasting: Principles and Practice (3rd ed.)
3. Hochreiter & Schmidhuber (1997), Long Short-Term Memory, Neural Computation
4. Gers, Schmidhuber & Cummins (2000), Learning to Forget: Continual Prediction with LSTM, Neural Computation
5. Rabiner (1989), A Tutorial on Hidden Markov Models and Selected Applications in Speech Recognition, Proceedings of the IEEE
6. Cortes & Vapnik (1995), Support-Vector Networks, Machine Learning
7. Aizerman, Braverman & Rozonoer (1964), Theoretical Foundations of the Potential Function Method in Pattern Recognition Learning
8. Rumelhart, Hinton & Williams (1986), Learning Representations by Back-Propagating Errors, Nature
9. Makridakis, Spiliotis & Assimakopoulos (2018), The M4 Competition: Results, Findings, Conclusion and Way Forward, IJF
10. Makridakis, Spiliotis & Assimakopoulos (2020), The M4 Competition: 100,000 Time Series and 61 Forecasting Methods, IJF
11. Smyl va boshqalar (2018), M4 Forecasting Competition: Introducing a New Hybrid ES-RNN Model, Uber Engineering Blog
12. Dorkenwald va boshqalar (2024), Neuronal Wiring Diagram of an Adult Brain, Nature
13. Balasubramanian (2021), Brain Power, PNAS

## Litsenziya

- Matn: [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/deed.en)
- Qahramonlar (Doktor · yordamchi Haru · meva pashshasi tadqiqotchisi · AbaBot · stajyor Sia · stajyor Moa · sir X1~X3) nomi, tavsifi va rasmlari muallif Ahn Sangsunga tegishli va ruxsatsiz ishlatib bo‘lmaydi.

## Yaratish vositalari

- Tushuntirish boshqaruv paneli: [ahnboat_lab_explainer](https://github.com/adminmrobo/ahnboat_lab_explainer) (ai-lab-explainer, qahramon to‘plami 1.4)
- Qahramon rasmlari: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (86d04ac)

---

<a id="en"></a>

# Time-Series Trilogy — ARIMA and LSTM

Is a 14-day lookback the same thing as a 14-day window? A lab explainer dashboard in 3 parts and 21 pages, from how many days to look back to hidden states, higher dimensions and the irony of the name "neural".

Only the **Korean edition** is available right now. The series was fully rewritten on 2026-11-11 with the latest lab skill; the earlier translated editions were taken down and will be rebuilt after the Korean edition is reviewed. Start here: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.uz.html).

Characters: Professor, Assistant (Haru), Fruit Fly Researcher, AbaBot, intern Sia (duel referee), intern Moa (audience, guide) and three unrevealed silhouettes X1–X3 (audience). Text: CC BY-NC 4.0. Character names, settings and artwork © Ahn Sangsun; not to be used without permission.

---

<a id="zh"></a>

# 时间序列三部曲 — ARIMA 与 LSTM

回看 14 天的 lookback 和 14 天的 window 是一回事吗？这是一套分 3 部、共 21 页的研究室讲解仪表板。

目前只有**韩语版**。本系列已于 2026-11-11 用最新的研究室技能全面重写，原有外语版已下架，韩语版审阅完成后会重新制作。入口：[00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.uz.html)。

登场人物：博士、助手（Haru）、果蝇研究员、算盘宝、实习生 西娅（对决裁判）、实习生 茉雅（观众席·引导），以及未公开的剪影 X1~X3（观众）。文字：CC BY-NC 4.0。角色名称、设定和图画的著作权属于 Ahn Sangsun，未经许可不得使用。

---

<a id="ja"></a>

# 時系列三部作 — ARIMA と LSTM

14日の lookback と 14日の window は同じものでしょうか。3部21ページでたどる研究室の解説ダッシュボードです。

現在は**韓国語版のみ**です。2026-11-11 に最新の研究室スキルで全面的に書き直し、以前の外国語版は取り下げました。韓国語版の確認が終わってから作り直します。入口：[00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.uz.html)。

登場人物：博士、助手（Haru）、ショウジョウバエ研究員、アバボット、インターンのシア（対決の審判）、インターンのモア（観客席・案内）、未公開のシルエット X1〜X3（観客）。文章：CC BY-NC 4.0。キャラクターの名前・設定・絵の著作権は Ahn Sangsun にあり、許可なく使うことはできません。

---

<a id="uz"></a>

# Vaqt qatorlari trilogiyasi — ARIMA va LSTM

14 kunlik lookback bilan 14 kunlik window bir narsami? 3 qism, 21 sahifadan iborat laboratoriya tushuntirish paneli.

Hozircha faqat **koreyscha nusxa** mavjud. Seriya 2026-11-11 da eng yangi laboratoriya koʻnikmasi bilan toʻliq qayta yozildi; avvalgi tarjimalar olib tashlandi va koreyscha nusxa koʻrib chiqilgach qayta tayyorlanadi. Boshlash: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.uz.html).

Qahramonlar: Professor, Yordamchi (Haru), Meva pashshasi tadqiqotchi, AbaBot, stajyor Sia (bellashuv hakami), stajyor Moa (tomoshabinlar, yoʻl koʻrsatuvchi) va oshkor qilinmagan uchta siluet X1–X3 (tomoshabinlar). Matn: CC BY-NC 4.0. Qahramonlar nomlari, tavsiflari va rasmlariga mualliflik huquqi Ahn Sangsunga tegishli; ruxsatsiz foydalanish mumkin emas.

---

<a id="ru"></a>

# Трилогия о временных рядах — ARIMA и LSTM

Ретроспектива (lookback) в 14 дней и окно (window) в 14 дней — это одно и то же? Учебная панель лаборатории из 3 частей и 21 страницы.

Сейчас доступна только **корейская версия**. 2026-11-11 серия полностью переписана по новейшему навыку лаборатории; прежние переводы сняты и будут сделаны заново после проверки корейской версии. Начать: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.uz.html).

Персонажи: Профессор, Ассистент (Хару), Исследователь Дрозофила, АбаБот, стажёр Сия (судья поединка), стажёр Моа (зрители, гид) и три нераскрытых силуэта X1–X3 (зрители). Текст: CC BY-NC 4.0. Имена, описания и рисунки персонажей принадлежат правообладателю Ahn Sangsun; использование без разрешения запрещено.

---

<a id="vi"></a>

# Bộ ba chuỗi thời gian — ARIMA và LSTM

Lookback 14 ngày và window 14 ngày có phải là một? Bảng điều khiển giải thích của phòng thí nghiệm gồm 3 phần, 21 trang.

Hiện chỉ có **bản tiếng Hàn**. Ngày 2026-11-11 bộ bài đã được viết lại toàn bộ theo kỹ năng phòng thí nghiệm mới nhất; các bản dịch cũ đã được gỡ xuống và sẽ được làm lại sau khi bản tiếng Hàn được duyệt. Bắt đầu: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.uz.html).

Nhân vật: Giáo sư, Trợ lý (Haru), Nhà nghiên cứu Ruồi giấm, AbaBot, thực tập sinh Sia (trọng tài cuộc đấu), thực tập sinh Moa (khán đài, hướng dẫn) và ba bóng đen chưa công bố X1–X3 (khán giả). Văn bản: CC BY-NC 4.0. Tên, thiết lập và hình vẽ các nhân vật thuộc quyền tác giả của Ahn Sangsun; không được sử dụng khi chưa được phép.

---

<a id="ru"></a>

![Обложка трилогии о временных рядах](assets/img/cover_index.webp)

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Трилогия о временных рядах — ARIMA и LSTM

Lookback 14 дней и window 14 дней — одно и то же? На одном и том же окне ARIMA ищет взвешенное среднее, а LSTM — комбинацию. От вопроса «сколько дней назад оглянуться» до скрытых состояний, многомерности и иронии слова «нейронный» — панель исследовательской лаборатории на 21 странице в трёх частях.

- Сайт: https://adminmrobo.github.io/timeseries-trilogy/00_answers.ru.html
- Оглавление: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.ru.html) · Ответы на квизы: [00_answers.html](https://adminmrobo.github.io/timeseries-trilogy/00_answers.ru.html)
- Автор: Ahn Sangsun (генеральный директор M-Robo) · создано с помощью ИИ

## Языки

Сейчас доступна **только корейская версия**. С переработкой лабораторным навыком от 2026-11-11 прежние иноязычные версии (английская, китайская, японская, узбекская, русская, вьетнамская) сняты; будут созданы заново после проверки корейского текста.

<!-- i18n:langtable -->
| Языки | Имя файла | Открыть |
|---|---|---|
| 한국어 | `00_index.html` | [Открыть](https://adminmrobo.github.io/timeseries-trilogy/00_index.html) |
<!-- /i18n:langtable -->

## Чему учит

| Часть | Тема | стр. | Итоги поединков (MAE валидации, тыс. вон) |
|---|---|---|---|
| Часть 1 | Сколько дней оглянуться — lookback и window, разделение на обучение/валидацию/тест, AR(14) шаг за шагом, одним разом против скользящего, три игрока 7·14·30, число обучающих примеров | 1-1 ~ 1-7 | AR(14) 3.16 против AR(30) 2.74 → победа Бота |
| Часть 2 | Одно окно, разные идеи — счётный и читательский подход, ворота LSTM, взвешенная сумма против нелинейной комбинации, плоская и изогнутая поверхность, обучение представлений, инженерия признаков | 2-1 ~ 2-7 | AR 2.89 против LSTM 0.82 → победа Бота |
| Часть 3 | Скрытые состояния, многомерность и ирония слова «нейронный» — HMM и LSTM, трюк ядра, сначала базовая линия, выразительность и поиск, переобучение и сдержанность, коннектом | 3-1 ~ 3-7 | AR 3.08 против LSTM 2.97 → ничья (разрыв в пределах 5%) |

В конце части 3 запечатанный тест за 50 дней открывается один раз (LSTM 2.06, AR(30) 2.37). Вердикт по заранее установленному правилу (по валидации) не меняется.

## Что есть на страницах

- На каждой странице: заметки разговора с сохранением исходных реплик, расчёты, которые можно запустить прямо на странице (подгонка AR, скользящий прогноз, маленькие LSTM и MLP), всплывающие подсказки терминов, квизы для проверки (всего 178 вопросов)
- В конце каждой части — поединок: ассистентка-стажёрка Сия держит флажок судьи, а стажёрка Моа и кто-то из зрителей наблюдают
- Указатель знаний: 799 понятий, 1 126 связей (всего по 21 странице) · Пакет онтологии и библиографии: JSON-LD, Turtle, CSV, CSL-JSON, BibTeX, RIS
- В каждой части — код на Python (numpy, statsmodels, PyTorch), который повторяет числа со страницы
- Данные ряда продаж — учебная модель, а не реальные данные.

## Персонажи

| Название | Роль |
|---|---|
| Доктор | Объяснения и вердикты. Вердикт выносится по цифрам |
| Ассистент (Хару) | Ведёт опыты и объявляет цифры. Вердикты не выносит |
| Исследователь-дрозофила | Тот, кто сомневается. Смотрит сначала на базовую линию и валидацию |
| АбаБот | Тот, кто уверен. Ставит на высокую цифру |
| Стажёрка Сия | Судья поединка. Даёт старт и поднимает флажок с вердиктом |
| Стажёрка Моа | Поддерживает зрителей и ведёт их. По окончании поединка предлагает чай |
| Секрет X1·X2·X3 | Кто-то из зрителей (силуэт). Появляется по кнопке «Посмотреть секретных гостей» в оглавлении |

## Состав файлов

| Файлы | Содержание |
|---|---|
| `index.html` | Первый экран (переход к оглавлению) |
| `00_index.html` | Оглавление, список рядов продаж, правила поединка, набор для ведущего, персонажи |
| `00_answers.html` | Квизы: 178 вопросов с ответами и разбором (для печати) |
| `1_1_…html` ~ `3_7_…html` | Текст на 21 странице (один файл со всеми картинками) |
| `cover_manifest.json` | Обложки, онтология и статус переводов (для панели статуса) |
| `docs/` | Спецификация изображений по страницам, указания по обложке (`COVER_PROMPTS_timeseries.md`), указания по заголовку оглавления и миниатюрам (`THUMB_PROMPTS_timeseries.md`), записи индекса знаний |
| `assets/img/` | 4 обложки (оглавление и части 1–3, WebP 1600·960), фон заголовка оглавления, 21 миниатюра, превью для соцсетей, исходные PNG в `src/` |

Картинки созданы в Genspark (2026-11-11).

## Литература

1. Box & Jenkins (1970), Time Series Analysis: Forecasting and Control
2. Hyndman & Athanasopoulos (2021), Forecasting: Principles and Practice (3rd ed.)
3. Hochreiter & Schmidhuber (1997), Long Short-Term Memory, Neural Computation
4. Gers, Schmidhuber & Cummins (2000), Learning to Forget: Continual Prediction with LSTM, Neural Computation
5. Rabiner (1989), A Tutorial on Hidden Markov Models and Selected Applications in Speech Recognition, Proceedings of the IEEE
6. Cortes & Vapnik (1995), Support-Vector Networks, Machine Learning
7. Aizerman, Braverman & Rozonoer (1964), Theoretical Foundations of the Potential Function Method in Pattern Recognition Learning
8. Rumelhart, Hinton & Williams (1986), Learning Representations by Back-Propagating Errors, Nature
9. Makridakis, Spiliotis & Assimakopoulos (2018), The M4 Competition: Results, Findings, Conclusion and Way Forward, IJF
10. Makridakis, Spiliotis & Assimakopoulos (2020), The M4 Competition: 100,000 Time Series and 61 Forecasting Methods, IJF
11. Smyl et al. (2018), M4 Forecasting Competition: Introducing a New Hybrid ES-RNN Model, Uber Engineering Blog
12. Dorkenwald et al. (2024), Neuronal Wiring Diagram of an Adult Brain, Nature
13. Balasubramanian (2021), Brain Power, PNAS

## Лицензия

- Текст: [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/deed.en)
- Персонажи (Доктор · ассистент Хару · Исследователь-дрозофила · АбаБот · стажёрка Сия · стажёрка Моа · секретные X1–X3): имена, описания и изображения принадлежат автору Ahn Sangsun и не могут использоваться без разрешения.

## Инструменты

- Панель объяснений: [ahnboat_lab_explainer](https://github.com/adminmrobo/ahnboat_lab_explainer) (ai-lab-explainer, пакет персонажей 1.4)
- Изображения персонажей: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (86d04ac)

---

<a id="en"></a>

# Time-Series Trilogy — ARIMA and LSTM

Is a 14-day lookback the same thing as a 14-day window? A lab explainer dashboard in 3 parts and 21 pages, from how many days to look back to hidden states, higher dimensions and the irony of the name "neural".

Only the **Korean edition** is available right now. The series was fully rewritten on 2026-11-11 with the latest lab skill; the earlier translated editions were taken down and will be rebuilt after the Korean edition is reviewed. Start here: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.ru.html).

Characters: Professor, Assistant (Haru), Fruit Fly Researcher, AbaBot, intern Sia (duel referee), intern Moa (audience, guide) and three unrevealed silhouettes X1–X3 (audience). Text: CC BY-NC 4.0. Character names, settings and artwork © Ahn Sangsun; not to be used without permission.

---

<a id="zh"></a>

# 时间序列三部曲 — ARIMA 与 LSTM

回看 14 天的 lookback 和 14 天的 window 是一回事吗？这是一套分 3 部、共 21 页的研究室讲解仪表板。

目前只有**韩语版**。本系列已于 2026-11-11 用最新的研究室技能全面重写，原有外语版已下架，韩语版审阅完成后会重新制作。入口：[00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.ru.html)。

登场人物：博士、助手（Haru）、果蝇研究员、算盘宝、实习生 西娅（对决裁判）、实习生 茉雅（观众席·引导），以及未公开的剪影 X1~X3（观众）。文字：CC BY-NC 4.0。角色名称、设定和图画的著作权属于 Ahn Sangsun，未经许可不得使用。

---

<a id="ja"></a>

# 時系列三部作 — ARIMA と LSTM

14日の lookback と 14日の window は同じものでしょうか。3部21ページでたどる研究室の解説ダッシュボードです。

現在は**韓国語版のみ**です。2026-11-11 に最新の研究室スキルで全面的に書き直し、以前の外国語版は取り下げました。韓国語版の確認が終わってから作り直します。入口：[00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.ru.html)。

登場人物：博士、助手（Haru）、ショウジョウバエ研究員、アバボット、インターンのシア（対決の審判）、インターンのモア（観客席・案内）、未公開のシルエット X1〜X3（観客）。文章：CC BY-NC 4.0。キャラクターの名前・設定・絵の著作権は Ahn Sangsun にあり、許可なく使うことはできません。

---

<a id="uz"></a>

# Vaqt qatorlari trilogiyasi — ARIMA va LSTM

14 kunlik lookback bilan 14 kunlik window bir narsami? 3 qism, 21 sahifadan iborat laboratoriya tushuntirish paneli.

Hozircha faqat **koreyscha nusxa** mavjud. Seriya 2026-11-11 da eng yangi laboratoriya koʻnikmasi bilan toʻliq qayta yozildi; avvalgi tarjimalar olib tashlandi va koreyscha nusxa koʻrib chiqilgach qayta tayyorlanadi. Boshlash: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.ru.html).

Qahramonlar: Professor, Yordamchi (Haru), Meva pashshasi tadqiqotchi, AbaBot, stajyor Sia (bellashuv hakami), stajyor Moa (tomoshabinlar, yoʻl koʻrsatuvchi) va oshkor qilinmagan uchta siluet X1–X3 (tomoshabinlar). Matn: CC BY-NC 4.0. Qahramonlar nomlari, tavsiflari va rasmlariga mualliflik huquqi Ahn Sangsunga tegishli; ruxsatsiz foydalanish mumkin emas.

---

<a id="ru"></a>

# Трилогия о временных рядах — ARIMA и LSTM

Ретроспектива (lookback) в 14 дней и окно (window) в 14 дней — это одно и то же? Учебная панель лаборатории из 3 частей и 21 страницы.

Сейчас доступна только **корейская версия**. 2026-11-11 серия полностью переписана по новейшему навыку лаборатории; прежние переводы сняты и будут сделаны заново после проверки корейской версии. Начать: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.ru.html).

Персонажи: Профессор, Ассистент (Хару), Исследователь Дрозофила, АбаБот, стажёр Сия (судья поединка), стажёр Моа (зрители, гид) и три нераскрытых силуэта X1–X3 (зрители). Текст: CC BY-NC 4.0. Имена, описания и рисунки персонажей принадлежат правообладателю Ahn Sangsun; использование без разрешения запрещено.

---

<a id="vi"></a>

# Bộ ba chuỗi thời gian — ARIMA và LSTM

Lookback 14 ngày và window 14 ngày có phải là một? Bảng điều khiển giải thích của phòng thí nghiệm gồm 3 phần, 21 trang.

Hiện chỉ có **bản tiếng Hàn**. Ngày 2026-11-11 bộ bài đã được viết lại toàn bộ theo kỹ năng phòng thí nghiệm mới nhất; các bản dịch cũ đã được gỡ xuống và sẽ được làm lại sau khi bản tiếng Hàn được duyệt. Bắt đầu: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.ru.html).

Nhân vật: Giáo sư, Trợ lý (Haru), Nhà nghiên cứu Ruồi giấm, AbaBot, thực tập sinh Sia (trọng tài cuộc đấu), thực tập sinh Moa (khán đài, hướng dẫn) và ba bóng đen chưa công bố X1–X3 (khán giả). Văn bản: CC BY-NC 4.0. Tên, thiết lập và hình vẽ các nhân vật thuộc quyền tác giả của Ahn Sangsun; không được sử dụng khi chưa được phép.

---

<a id="vi"></a>

![Bìa bộ ba chuỗi thời gian](assets/img/cover_index.webp)

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Bộ ba chuỗi thời gian — ARIMA và LSTM

Lookback 14 ngày và cửa sổ 14 ngày có phải là một? Trên cùng một cửa sổ, ARIMA tìm trung bình có trọng số còn LSTM tìm cách kết hợp. Từ việc chọn xem bao nhiêu ngày quay lại, qua trạng thái ẩn, không gian chiều cao, cho đến cái nghịch lý của cái tên "thần kinh", đây là bảng điều khiển giải thích của phòng nghiên cứu theo 21 trang Phần 3.

- Trang web: https://adminmrobo.github.io/timeseries-trilogy/00_answers.vi.html
- Mục lục: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.vi.html) · Đáp án quiz: [00_answers.html](https://adminmrobo.github.io/timeseries-trilogy/00_answers.vi.html)
- Bài viết · Ahn Sangsun (Giám đốc điều hành M-Robo) · Có sự hỗ trợ của AI

## Ngôn ngữ

Hiện chỉ có **bản tiếng Hàn**. Ngày 2026-11-11, khi viết lại toàn bộ theo kỹ năng mới nhất của phòng nghiên cứu, các bản ngoại ngữ cũ (tiếng Anh, Trung, Nhật, Uzbek, Nga, Việt) đã được gỡ xuống; sẽ làm lại khi bản tiếng Hàn được duyệt xong.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `00_index.html` | [Xem ngay](https://adminmrobo.github.io/timeseries-trilogy/00_index.html) |
<!-- /i18n:langtable -->

## Sẽ học được gì

| Phần | Chủ đề | Trang | Kết quả trận đấu (MAE kiểm định, vạn won) |
|---|---|---|---|
| Phần 1 | Cần quay lại bao nhiêu ngày — lookback·cửa sổ, chia huấn luyện·kiểm định·kiểm tra, AR(14) từng bước, một lần vs trượt dần, ba tuyển thủ 7·14·30, số mẫu huấn luyện | 1-1 ~ 1-7 | AR(14) 3,16 vs AR(30) 2,74 → AbaBot thắng |
| Phần 2 | Cùng một cửa sổ, khác cách nghĩ — kiểu máy tính vs kiểu đọc hiểu, cổng LSTM, kết hợp có trọng số vs phi tuyến, mặt phẳng vs mặt cong, học biểu diễn, kỹ thuật đặc trưng | 2-1 ~ 2-7 | AR 2,89 vs LSTM 0,82 → AbaBot thắng |
| Phần 3 | Trạng thái ẩn, không gian cao chiều, và nghịch lý của cái tên "thần kinh" — HMM và LSTM, thủ thuật nhân, đường cơ sở trước, biểu đạt và thăm dò, quá khớp và tiết chế, connectome | 3-1 ~ 3-7 | AR 3,08 vs LSTM 2,97 → hòa (chênh lệch trong 5%) |

Ở cuối Phần 3, bài kiểm tra 50 ngày đã niêm phong sẽ được mở đúng một lần (LSTM 2,06, AR(30) 2,37). Phán quyết không thay đổi theo quy tắc đặt trước (tiêu chí kiểm định).

## Những gì có trong trang

- Mỗi trang: ghi chú hội thoại giữ lại lời thoại gốc, phép tính chạy trực tiếp trong trang (khớp AR, dự đoán trượt, LSTM·MLP nhỏ), bong bóng giải thích thuật ngữ, quiz kiểm tra (tổng 178 câu)
- Mỗi phần kết thúc bằng một trận đấu: thực tập sinh Sia cầm cờ trọng tài, thực tập sinh Moa và những người trên khán đài theo dõi
- Chỉ mục tri thức: 799 khái niệm, 1.126 quan hệ (tổng 21 trang) · Gói bản thể học·thư mục: JSON-LD, Turtle, CSV, CSL-JSON, BibTeX, RIS
- Mỗi phần có mã Python (numpy·statsmodels·PyTorch) — tái tạo đúng các con số trên trang
- Dữ liệu chuỗi doanh thu là mô hình minh họa, không phải dữ liệu thực.

## Nhân vật

| Tên | Vai trò |
|---|---|
| Tiến sĩ | Giải thích và phán quyết. Phán quyết theo con số |
| Trợ lý (Haru) | Tiến hành thí nghiệm và công bố số liệu. Không phán quyết |
| Nhà nghiên cứu Ruồi giấm | Bên hoài nghi. Luôn xem đường cơ sở và kiểm định trước |
| AbaBot | Bên tự tin. Đặt cược vào con số cao |
| Thực tập sinh Sia | Trọng tài trận đấu. Cầm cờ ra hiệu bắt đầu và xác nhận phán quyết |
| Thực tập sinh Moa | Cổ vũ và hướng dẫn trên khán đài. Sau trận mời trà |
| Bí mật X1·X2·X3 | Ai đó trên khán đài (bóng đen). Phải bấm nút "Xem thành viên bí mật" ở mục lục mới thấy |

## Cấu trúc tệp

| Tệp | Nội dung |
|---|---|
| `index.html` | Trang đầu (chuyển sang mục lục) |
| `00_index.html` | Mục lục, danh sách chuỗi doanh thu, quy tắc trận đấu, bộ công cụ giảng viên, nhân vật |
| `00_answers.html` | Đáp án quiz 178 câu (bản in) |
| `1_1_…html` ~ `3_7_…html` | Nội dung chính 21 trang (tệp đơn chứa toàn bộ hình ảnh) |
| `cover_manifest.json` | Bìa·gói ontology·danh sách trạng thái dịch (cho bảng trạng thái) |
| `docs/` | Đặc tả hình ảnh từng trang, chỉ dẫn bìa (`COVER_PROMPTS_timeseries.md`), chỉ dẫn đầu mục lục và ảnh thu nhỏ (`THUMB_PROMPTS_timeseries.md`), mục đăng ký chỉ mục tri thức |
| `assets/img/` | 4 ảnh bìa (mục lục, Phần 1~3, WebP 1600·960), nền đầu mục lục, 21 ảnh thu nhỏ, ảnh xem trước chia sẻ, bản PNG gốc trong `src/` |

Hình ảnh được tạo bằng Genspark (2026-11-11).

## Tài liệu tham khảo

1. Box & Jenkins (1970), Time Series Analysis: Forecasting and Control
2. Hyndman & Athanasopoulos (2021), Forecasting: Principles and Practice (3rd ed.)
3. Hochreiter & Schmidhuber (1997), Long Short-Term Memory, Neural Computation
4. Gers, Schmidhuber & Cummins (2000), Learning to Forget: Continual Prediction with LSTM, Neural Computation
5. Rabiner (1989), A Tutorial on Hidden Markov Models and Selected Applications in Speech Recognition, Proceedings of the IEEE
6. Cortes & Vapnik (1995), Support-Vector Networks, Machine Learning
7. Aizerman, Braverman & Rozonoer (1964), Theoretical Foundations of the Potential Function Method in Pattern Recognition Learning
8. Rumelhart, Hinton & Williams (1986), Learning Representations by Back-Propagating Errors, Nature
9. Makridakis, Spiliotis & Assimakopoulos (2018), The M4 Competition: Results, Findings, Conclusion and Way Forward, IJF
10. Makridakis, Spiliotis & Assimakopoulos (2020), The M4 Competition: 100,000 Time Series and 61 Forecasting Methods, IJF
11. Smyl et al. (2018), M4 Forecasting Competition: Introducing a New Hybrid ES-RNN Model, Uber Engineering Blog
12. Dorkenwald et al. (2024), Neuronal Wiring Diagram of an Adult Brain, Nature
13. Balasubramanian (2021), Brain Power, PNAS

## Giấy phép

- Bài viết: [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/deed.en)
- Nhân vật (Tiến sĩ · Trợ lý Haru · Nhà nghiên cứu Ruồi giấm · AbaBot · Thực tập sinh Sia · Thực tập sinh Moa · Bí mật X1~X3) thuộc quyền của tác giả Ahn Sangsun về tên gọi, thiết lập và hình vẽ; không được sử dụng khi chưa có sự cho phép.

## Công cụ đã dùng

- Bảng điều khiển giải thích: [ahnboat_lab_explainer](https://github.com/adminmrobo/ahnboat_lab_explainer) (ai-lab-explainer, bộ nhân vật 1.4)
- Hình nhân vật: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (86d04ac)

---

<a id="en"></a>

# Time-Series Trilogy — ARIMA and LSTM

Is a 14-day lookback the same thing as a 14-day window? A lab explainer dashboard in 3 parts and 21 pages, from how many days to look back to hidden states, higher dimensions and the irony of the name "neural".

Only the **Korean edition** is available right now. The series was fully rewritten on 2026-11-11 with the latest lab skill; the earlier translated editions were taken down and will be rebuilt after the Korean edition is reviewed. Start here: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.vi.html).

Characters: Professor, Assistant (Haru), Fruit Fly Researcher, AbaBot, intern Sia (duel referee), intern Moa (audience, guide) and three unrevealed silhouettes X1–X3 (audience). Text: CC BY-NC 4.0. Character names, settings and artwork © Ahn Sangsun; not to be used without permission.

---

<a id="zh"></a>

# 时间序列三部曲 — ARIMA 与 LSTM

回看 14 天的 lookback 和 14 天的 window 是一回事吗？这是一套分 3 部、共 21 页的研究室讲解仪表板。

目前只有**韩语版**。本系列已于 2026-11-11 用最新的研究室技能全面重写，原有外语版已下架，韩语版审阅完成后会重新制作。入口：[00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.vi.html)。

登场人物：博士、助手（Haru）、果蝇研究员、算盘宝、实习生 西娅（对决裁判）、实习生 茉雅（观众席·引导），以及未公开的剪影 X1~X3（观众）。文字：CC BY-NC 4.0。角色名称、设定和图画的著作权属于 Ahn Sangsun，未经许可不得使用。

---

<a id="ja"></a>

# 時系列三部作 — ARIMA と LSTM

14日の lookback と 14日の window は同じものでしょうか。3部21ページでたどる研究室の解説ダッシュボードです。

現在は**韓国語版のみ**です。2026-11-11 に最新の研究室スキルで全面的に書き直し、以前の外国語版は取り下げました。韓国語版の確認が終わってから作り直します。入口：[00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.vi.html)。

登場人物：博士、助手（Haru）、ショウジョウバエ研究員、アバボット、インターンのシア（対決の審判）、インターンのモア（観客席・案内）、未公開のシルエット X1〜X3（観客）。文章：CC BY-NC 4.0。キャラクターの名前・設定・絵の著作権は Ahn Sangsun にあり、許可なく使うことはできません。

---

<a id="uz"></a>

# Vaqt qatorlari trilogiyasi — ARIMA va LSTM

14 kunlik lookback bilan 14 kunlik window bir narsami? 3 qism, 21 sahifadan iborat laboratoriya tushuntirish paneli.

Hozircha faqat **koreyscha nusxa** mavjud. Seriya 2026-11-11 da eng yangi laboratoriya koʻnikmasi bilan toʻliq qayta yozildi; avvalgi tarjimalar olib tashlandi va koreyscha nusxa koʻrib chiqilgach qayta tayyorlanadi. Boshlash: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.vi.html).

Qahramonlar: Professor, Yordamchi (Haru), Meva pashshasi tadqiqotchi, AbaBot, stajyor Sia (bellashuv hakami), stajyor Moa (tomoshabinlar, yoʻl koʻrsatuvchi) va oshkor qilinmagan uchta siluet X1–X3 (tomoshabinlar). Matn: CC BY-NC 4.0. Qahramonlar nomlari, tavsiflari va rasmlariga mualliflik huquqi Ahn Sangsunga tegishli; ruxsatsiz foydalanish mumkin emas.

---

<a id="ru"></a>

# Трилогия о временных рядах — ARIMA и LSTM

Ретроспектива (lookback) в 14 дней и окно (window) в 14 дней — это одно и то же? Учебная панель лаборатории из 3 частей и 21 страницы.

Сейчас доступна только **корейская версия**. 2026-11-11 серия полностью переписана по новейшему навыку лаборатории; прежние переводы сняты и будут сделаны заново после проверки корейской версии. Начать: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.vi.html).

Персонажи: Профессор, Ассистент (Хару), Исследователь Дрозофила, АбаБот, стажёр Сия (судья поединка), стажёр Моа (зрители, гид) и три нераскрытых силуэта X1–X3 (зрители). Текст: CC BY-NC 4.0. Имена, описания и рисунки персонажей принадлежат правообладателю Ahn Sangsun; использование без разрешения запрещено.

---

<a id="vi"></a>

# Bộ ba chuỗi thời gian — ARIMA và LSTM

Lookback 14 ngày và window 14 ngày có phải là một? Bảng điều khiển giải thích của phòng thí nghiệm gồm 3 phần, 21 trang.

Hiện chỉ có **bản tiếng Hàn**. Ngày 2026-11-11 bộ bài đã được viết lại toàn bộ theo kỹ năng phòng thí nghiệm mới nhất; các bản dịch cũ đã được gỡ xuống và sẽ được làm lại sau khi bản tiếng Hàn được duyệt. Bắt đầu: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.vi.html).

Nhân vật: Giáo sư, Trợ lý (Haru), Nhà nghiên cứu Ruồi giấm, AbaBot, thực tập sinh Sia (trọng tài cuộc đấu), thực tập sinh Moa (khán đài, hướng dẫn) và ba bóng đen chưa công bố X1–X3 (khán giả). Văn bản: CC BY-NC 4.0. Tên, thiết lập và hình vẽ các nhân vật thuộc quyền tác giả của Ahn Sangsun; không được sử dụng khi chưa được phép.

---

<a id="ru"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

![Обложка трилогии о временных рядах](assets/img/cover_index.webp)

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Трилогия о временных рядах — ARIMA и LSTM

Lookback 14 дней и window 14 дней — одно и то же? На одном и том же окне ARIMA ищет взвешенное среднее, а LSTM — комбинацию. От вопроса «сколько дней назад оглянуться» до скрытых состояний, многомерности и иронии слова «нейронный» — панель исследовательской лаборатории на 21 странице в трёх частях.

- Сайт: https://adminmrobo.github.io/timeseries-trilogy/00_answers.ru.html
- Оглавление: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.ru.html) · Ответы на квизы: [00_answers.html](https://adminmrobo.github.io/timeseries-trilogy/00_answers.ru.html)
- Автор: Ahn Sangsun (генеральный директор M-Robo) · создано с помощью ИИ

## Языки

Сейчас доступна **только корейская версия**. С переработкой лабораторным навыком от 2026-11-11 прежние иноязычные версии (английская, китайская, японская, узбекская, русская, вьетнамская) сняты; будут созданы заново после проверки корейского текста.

<!-- i18n:langtable -->
| Языки | Имя файла | Открыть |
|---|---|---|
| 한국어 | `00_index.html` | [Открыть](https://adminmrobo.github.io/timeseries-trilogy/00_index.html) |
<!-- /i18n:langtable -->

## Чему учит

| Часть | Тема | стр. | Итоги поединков (MAE валидации, тыс. вон) |
|---|---|---|---|
| Часть 1 | Сколько дней оглянуться — lookback и window, разделение на обучение/валидацию/тест, AR(14) шаг за шагом, одним разом против скользящего, три игрока 7·14·30, число обучающих примеров | 1-1 ~ 1-7 | AR(14) 3.16 против AR(30) 2.74 → победа Бота |
| Часть 2 | Одно окно, разные идеи — счётный и читательский подход, ворота LSTM, взвешенная сумма против нелинейной комбинации, плоская и изогнутая поверхность, обучение представлений, инженерия признаков | 2-1 ~ 2-7 | AR 2.89 против LSTM 0.82 → победа Бота |
| Часть 3 | Скрытые состояния, многомерность и ирония слова «нейронный» — HMM и LSTM, трюк ядра, сначала базовая линия, выразительность и поиск, переобучение и сдержанность, коннектом | 3-1 ~ 3-7 | AR 3.08 против LSTM 2.97 → ничья (разрыв в пределах 5%) |

В конце части 3 запечатанный тест за 50 дней открывается один раз (LSTM 2.06, AR(30) 2.37). Вердикт по заранее установленному правилу (по валидации) не меняется.

## Что есть на страницах

- На каждой странице: заметки разговора с сохранением исходных реплик, расчёты, которые можно запустить прямо на странице (подгонка AR, скользящий прогноз, маленькие LSTM и MLP), всплывающие подсказки терминов, квизы для проверки (всего 178 вопросов)
- В конце каждой части — поединок: ассистентка-стажёрка Сия держит флажок судьи, а стажёрка Моа и кто-то из зрителей наблюдают
- Указатель знаний: 799 понятий, 1 126 связей (всего по 21 странице) · Пакет онтологии и библиографии: JSON-LD, Turtle, CSV, CSL-JSON, BibTeX, RIS
- В каждой части — код на Python (numpy, statsmodels, PyTorch), который повторяет числа со страницы
- Данные ряда продаж — учебная модель, а не реальные данные.

## Персонажи

| Название | Роль |
|---|---|
| Доктор | Объяснения и вердикты. Вердикт выносится по цифрам |
| Ассистент (Хару) | Ведёт опыты и объявляет цифры. Вердикты не выносит |
| Исследователь-дрозофила | Тот, кто сомневается. Смотрит сначала на базовую линию и валидацию |
| АбаБот | Тот, кто уверен. Ставит на высокую цифру |
| Стажёрка Сия | Судья поединка. Даёт старт и поднимает флажок с вердиктом |
| Стажёрка Моа | Поддерживает зрителей и ведёт их. По окончании поединка предлагает чай |
| Секрет X1·X2·X3 | Кто-то из зрителей (силуэт). Появляется по кнопке «Посмотреть секретных гостей» в оглавлении |

## Состав файлов

| Файлы | Содержание |
|---|---|
| `index.html` | Первый экран (переход к оглавлению) |
| `00_index.html` | Оглавление, список рядов продаж, правила поединка, набор для ведущего, персонажи |
| `00_answers.html` | Квизы: 178 вопросов с ответами и разбором (для печати) |
| `1_1_…html` ~ `3_7_…html` | Текст на 21 странице (один файл со всеми картинками) |
| `cover_manifest.json` | Обложки, онтология и статус переводов (для панели статуса) |
| `docs/` | Спецификация изображений по страницам, указания по обложке (`COVER_PROMPTS_timeseries.md`), указания по заголовку оглавления и миниатюрам (`THUMB_PROMPTS_timeseries.md`), записи индекса знаний |
| `assets/img/` | 4 обложки (оглавление и части 1–3, WebP 1600·960), фон заголовка оглавления, 21 миниатюра, превью для соцсетей, исходные PNG в `src/` |

Картинки созданы в Genspark (2026-11-11).

## Литература

1. Box & Jenkins (1970), Time Series Analysis: Forecasting and Control
2. Hyndman & Athanasopoulos (2021), Forecasting: Principles and Practice (3rd ed.)
3. Hochreiter & Schmidhuber (1997), Long Short-Term Memory, Neural Computation
4. Gers, Schmidhuber & Cummins (2000), Learning to Forget: Continual Prediction with LSTM, Neural Computation
5. Rabiner (1989), A Tutorial on Hidden Markov Models and Selected Applications in Speech Recognition, Proceedings of the IEEE
6. Cortes & Vapnik (1995), Support-Vector Networks, Machine Learning
7. Aizerman, Braverman & Rozonoer (1964), Theoretical Foundations of the Potential Function Method in Pattern Recognition Learning
8. Rumelhart, Hinton & Williams (1986), Learning Representations by Back-Propagating Errors, Nature
9. Makridakis, Spiliotis & Assimakopoulos (2018), The M4 Competition: Results, Findings, Conclusion and Way Forward, IJF
10. Makridakis, Spiliotis & Assimakopoulos (2020), The M4 Competition: 100,000 Time Series and 61 Forecasting Methods, IJF
11. Smyl et al. (2018), M4 Forecasting Competition: Introducing a New Hybrid ES-RNN Model, Uber Engineering Blog
12. Dorkenwald et al. (2024), Neuronal Wiring Diagram of an Adult Brain, Nature
13. Balasubramanian (2021), Brain Power, PNAS

## Лицензия

- Текст: [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/deed.ru)
- Персонажи (Доктор · ассистент Хару · Исследователь-дрозофила · АбаБот · стажёрка Сия · стажёрка Моа · секретные X1–X3): имена, описания и изображения принадлежат автору Ahn Sangsun и не могут использоваться без разрешения.

## Инструменты

- Панель объяснений: [ahnboat_lab_explainer](https://github.com/adminmrobo/ahnboat_lab_explainer) (ai-lab-explainer, пакет персонажей 1.4)
- Изображения персонажей: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (86d04ac)

---

<a id="en"></a>

# Time-Series Trilogy — ARIMA and LSTM

Is a 14-day lookback the same thing as a 14-day window? A lab explainer dashboard in 3 parts and 21 pages, from how many days to look back to hidden states, higher dimensions and the irony of the name "neural".

Only the **Korean edition** is available right now. The series was fully rewritten on 2026-11-11 with the latest lab skill; the earlier translated editions were taken down and will be rebuilt after the Korean edition is reviewed. Start here: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.ru.html).

Characters: Professor, Assistant (Haru), Fruit Fly Researcher, AbaBot, intern Sia (duel referee), intern Moa (audience, guide) and three unrevealed silhouettes X1–X3 (audience). Text: CC BY-NC 4.0. Character names, settings and artwork © Ahn Sangsun; not to be used without permission.

---

<a id="zh"></a>

# 时间序列三部曲 — ARIMA 与 LSTM

回看 14 天的 lookback 和 14 天的 window 是一回事吗？这是一套分 3 部、共 21 页的研究室讲解仪表板。

目前只有**韩语版**。本系列已于 2026-11-11 用最新的研究室技能全面重写，原有外语版已下架，韩语版审阅完成后会重新制作。入口：[00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.ru.html)。

登场人物：博士、助手（Haru）、果蝇研究员、算盘宝、实习生 西娅（对决裁判）、实习生 茉雅（观众席·引导），以及未公开的剪影 X1~X3（观众）。文字：CC BY-NC 4.0。角色名称、设定和图画的著作权属于 Ahn Sangsun，未经许可不得使用。

---

<a id="ja"></a>

# 時系列三部作 — ARIMA と LSTM

14日の lookback と 14日の window は同じものでしょうか。3部21ページでたどる研究室の解説ダッシュボードです。

現在は**韓国語版のみ**です。2026-11-11 に最新の研究室スキルで全面的に書き直し、以前の外国語版は取り下げました。韓国語版の確認が終わってから作り直します。入口：[00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.ru.html)。

登場人物：博士、助手（Haru）、ショウジョウバエ研究員、アバボット、インターンのシア（対決の審判）、インターンのモア（観客席・案内）、未公開のシルエット X1〜X3（観客）。文章：CC BY-NC 4.0。キャラクターの名前・設定・絵の著作権は Ahn Sangsun にあり、許可なく使うことはできません。

---

<a id="uz"></a>

# Vaqt qatorlari trilogiyasi — ARIMA va LSTM

14 kunlik lookback bilan 14 kunlik window bir narsami? 3 qism, 21 sahifadan iborat laboratoriya tushuntirish paneli.

Hozircha faqat **koreyscha nusxa** mavjud. Seriya 2026-11-11 da eng yangi laboratoriya koʻnikmasi bilan toʻliq qayta yozildi; avvalgi tarjimalar olib tashlandi va koreyscha nusxa koʻrib chiqilgach qayta tayyorlanadi. Boshlash: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.ru.html).

Qahramonlar: Professor, Yordamchi (Haru), Meva pashshasi tadqiqotchi, AbaBot, stajyor Sia (bellashuv hakami), stajyor Moa (tomoshabinlar, yoʻl koʻrsatuvchi) va oshkor qilinmagan uchta siluet X1–X3 (tomoshabinlar). Matn: CC BY-NC 4.0. Qahramonlar nomlari, tavsiflari va rasmlariga mualliflik huquqi Ahn Sangsunga tegishli; ruxsatsiz foydalanish mumkin emas.

---

<a id="ru"></a>

# Трилогия о временных рядах — ARIMA и LSTM

Ретроспектива (lookback) в 14 дней и окно (window) в 14 дней — это одно и то же? Учебная панель лаборатории из 3 частей и 21 страницы.

Сейчас доступна только **корейская версия**. 2026-11-11 серия полностью переписана по новейшему навыку лаборатории; прежние переводы сняты и будут сделаны заново после проверки корейской версии. Начать: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.ru.html).

Персонажи: Профессор, Ассистент (Хару), Исследователь Дрозофила, АбаБот, стажёр Сия (судья поединка), стажёр Моа (зрители, гид) и три нераскрытых силуэта X1–X3 (зрители). Текст: CC BY-NC 4.0. Имена, описания и рисунки персонажей принадлежат правообладателю Ahn Sangsun; использование без разрешения запрещено.

---

<a id="vi"></a>

# Bộ ba chuỗi thời gian — ARIMA và LSTM

Lookback 14 ngày và window 14 ngày có phải là một? Bảng điều khiển giải thích của phòng thí nghiệm gồm 3 phần, 21 trang.

Hiện chỉ có **bản tiếng Hàn**. Ngày 2026-11-11 bộ bài đã được viết lại toàn bộ theo kỹ năng phòng thí nghiệm mới nhất; các bản dịch cũ đã được gỡ xuống và sẽ được làm lại sau khi bản tiếng Hàn được duyệt. Bắt đầu: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.ru.html).

Nhân vật: Giáo sư, Trợ lý (Haru), Nhà nghiên cứu Ruồi giấm, AbaBot, thực tập sinh Sia (trọng tài cuộc đấu), thực tập sinh Moa (khán đài, hướng dẫn) và ba bóng đen chưa công bố X1–X3 (khán giả). Văn bản: CC BY-NC 4.0. Tên, thiết lập và hình vẽ các nhân vật thuộc quyền tác giả của Ahn Sangsun; không được sử dụng khi chưa được phép.

---

<a id="en"></a>

![Time Series Trilogy cover](assets/img/cover_index.webp)

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Time Series Trilogy — ARIMA and LSTM

Is lookback 14 days the same as window 14 days? On the same window, ARIMA finds a weighted average while the LSTM finds combinations. Starting from how many past days to look back, through hidden states and high dimensions, to the irony of the name "neural," this is a lab explainer dashboard that follows the 21 pages of Part 3.

- Site: https://adminmrobo.github.io/timeseries-trilogy/00_answers.en.html
- Index: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.en.html) · Quiz answer key: [00_answers.html](https://adminmrobo.github.io/timeseries-trilogy/00_answers.en.html)
- Article · Ahn Sangsun (CEO, M-Robo Inc.) · Drafted with AI assistance

## Language

Only the **Korean edition** exists for now. With the latest lab skill of 2026-11-11 the whole series was rewritten, and the earlier foreign-language editions (English, Chinese, Japanese, Uzbek, Russian, Vietnamese) were taken down. They will be rebuilt after the Korean edition is reviewed.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `00_index.html` | [Open](https://adminmrobo.github.io/timeseries-trilogy/00_index.html) |
<!-- /i18n:langtable -->

## What you will learn

| Part | Topic | Pages | Showdown result (validation MAE, 10,000 won) |
|---|---|---|---|
| Part 1 | How many past days to look back — lookback and window, splitting train/validation/test, AR(14) one step at a time, all at once vs rolling, three contenders 7·14·30, training sample count | 1-1 ~ 1-7 | AR(14) 3.16 vs AR(30) 2.74 → AbaBot wins |
| Part 2 | Same window, different thinking — calculator vs reader, LSTM gates, weighted sum vs nonlinear combination, flat vs curved surface, representation learning, feature engineering | 2-1 ~ 2-7 | AR 2.89 vs LSTM 0.82 → AbaBot wins |
| Part 3 | Hidden states, high dimensions, and the irony of "neural" — HMM and LSTM, the kernel trick, baseline first, expressiveness and search, overfitting and restraint, connectome | 3-1 ~ 3-7 | AR 3.08 vs LSTM 2.97 → tie (gap within 5%) |

At the end of Part 3 the sealed 50-day test is opened once (LSTM 2.06, AR(30) 2.37). The verdict is not changed from the pre-set rule (validation criterion).

## What the pages contain

- Each page: conversation notes that keep the original dialogue, calculations you run right on the page (AR fitting, rolling forecast, small LSTM and MLP), term callouts, check quizzes (178 questions in total)
- Each part ends with a showdown: Intern Sia holds the referee flag, Intern Moa and some people in the gallery watch
- Knowledge index: 799 concepts, 1,126 relations (21 pages total) · Ontology & bibliography package: JSON-LD, Turtle, CSV, CSL-JSON, BibTeX, RIS
- Python code for each part (numpy · statsmodels · PyTorch) — rebuilds the numbers on the pages as they are
- The sales-record data is a model made for explanation and is not real data.

## Characters

| Name | Role |
|---|---|
| Doctor | Explanation and verdicts. Verdicts follow the numbers |
| Assistant (Haru) | Runs the experiments and announces numbers. Does not judge |
| Fruit Fly Researcher | The skeptic. Looks at baselines and validation first |
| AbaBot | The confident one. Bets on high numbers |
| Intern Sia | Showdown referee. Gives the start signal and raises the verdict flag |
| Intern Moa | Gallery cheers and guidance. Offers tea when the showdown ends |
| Secret X1·X2·X3 | Someone in the gallery (silhouette). Appears after pressing the "View secret family" button on the index |

## File layout

| Files | Content |
|---|---|
| `index.html` | Front page (moves to the index) |
| `00_index.html` | Index, sales-record list, showdown rules, lecturer kit, characters |
| `00_answers.html` | Quiz answers with explanations for all 178 questions (for printing) |
| `1_1_…html` ~ `3_7_…html` | Main text, 21 pages (single file with all figures) |
| `cover_manifest.json` | Cover, ontology, translation status list (for the status board) |
| `docs/` | Per-page image specs, cover prompts (`COVER_PROMPTS_timeseries.md`), index head and thumbnail prompts (`THUMB_PROMPTS_timeseries.md`), knowledge-index entries |
| `assets/img/` | Four covers (index, Parts 1–3; 1600·960 WebP), index head background, 21 thumbnails, share preview, and the original PNGs in `src/` |

Images were made with Genspark (2026-11-11).

## References

1. Box & Jenkins (1970), Time Series Analysis: Forecasting and Control
2. Hyndman & Athanasopoulos (2021), Forecasting: Principles and Practice (3rd ed.)
3. Hochreiter & Schmidhuber (1997), Long Short-Term Memory, Neural Computation
4. Gers, Schmidhuber & Cummins (2000), Learning to Forget: Continual Prediction with LSTM, Neural Computation
5. Rabiner (1989), A Tutorial on Hidden Markov Models and Selected Applications in Speech Recognition, Proceedings of the IEEE
6. Cortes & Vapnik (1995), Support-Vector Networks, Machine Learning
7. Aizerman, Braverman & Rozonoer (1964), Theoretical Foundations of the Potential Function Method in Pattern Recognition Learning
8. Rumelhart, Hinton & Williams (1986), Learning Representations by Back-Propagating Errors, Nature
9. Makridakis, Spiliotis & Assimakopoulos (2018), The M4 Competition: Results, Findings, Conclusion and Way Forward, IJF
10. Makridakis, Spiliotis & Assimakopoulos (2020), The M4 Competition: 100,000 Time Series and 61 Forecasting Methods, IJF
11. Smyl et al. (2018), M4 Forecasting Competition: Introducing a New Hybrid ES-RNN Model, Uber Engineering Blog
12. Dorkenwald et al. (2024), Neuronal Wiring Diagram of an Adult Brain, Nature
13. Balasubramanian (2021), Brain Power, PNAS

## License

- Text: [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/deed.ru)
- The names, settings, and artwork of the characters (Doctor · Assistant Haru · Fruit Fly Researcher · AbaBot · Intern Sia · Intern Moa · Secret X1–X3) belong to the author, Ahn Sangsun, and may not be used without permission.

## Tools used

- Explainer dashboard: [ahnboat_lab_explainer](https://github.com/adminmrobo/ahnboat_lab_explainer) (ai-lab-explainer, character pack 1.4)
- Character art: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (86d04ac)

---

<a id="en"></a>

# Time-Series Trilogy — ARIMA and LSTM

Is a 14-day lookback the same thing as a 14-day window? A lab explainer dashboard in 3 parts and 21 pages, from how many days to look back to hidden states, higher dimensions and the irony of the name "neural".

Only the **Korean edition** is available right now. The series was fully rewritten on 2026-11-11 with the latest lab skill; the earlier translated editions were taken down and will be rebuilt after the Korean edition is reviewed. Start here: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.en.html).

Characters: Professor, Assistant (Haru), Fruit Fly Researcher, AbaBot, intern Sia (duel referee), intern Moa (audience, guide) and three unrevealed silhouettes X1–X3 (audience). Text: CC BY-NC 4.0. Character names, settings and artwork © Ahn Sangsun; not to be used without permission.

---

<a id="zh"></a>

# 时间序列三部曲 — ARIMA 与 LSTM

回看 14 天的 lookback 和 14 天的 window 是一回事吗？这是一套分 3 部、共 21 页的研究室讲解仪表板。

目前只有**韩语版**。本系列已于 2026-11-11 用最新的研究室技能全面重写，原有外语版已下架，韩语版审阅完成后会重新制作。入口：[00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.en.html)。

登场人物：博士、助手（Haru）、果蝇研究员、算盘宝、实习生 西娅（对决裁判）、实习生 茉雅（观众席·引导），以及未公开的剪影 X1~X3（观众）。文字：CC BY-NC 4.0。角色名称、设定和图画的著作权属于 Ahn Sangsun，未经许可不得使用。

---

<a id="ja"></a>

# 時系列三部作 — ARIMA と LSTM

14日の lookback と 14日の window は同じものでしょうか。3部21ページでたどる研究室の解説ダッシュボードです。

現在は**韓国語版のみ**です。2026-11-11 に最新の研究室スキルで全面的に書き直し、以前の外国語版は取り下げました。韓国語版の確認が終わってから作り直します。入口：[00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.en.html)。

登場人物：博士、助手（Haru）、ショウジョウバエ研究員、アバボット、インターンのシア（対決の審判）、インターンのモア（観客席・案内）、未公開のシルエット X1〜X3（観客）。文章：CC BY-NC 4.0。キャラクターの名前・設定・絵の著作権は Ahn Sangsun にあり、許可なく使うことはできません。

---

<a id="uz"></a>

# Vaqt qatorlari trilogiyasi — ARIMA va LSTM

14 kunlik lookback bilan 14 kunlik window bir narsami? 3 qism, 21 sahifadan iborat laboratoriya tushuntirish paneli.

Hozircha faqat **koreyscha nusxa** mavjud. Seriya 2026-11-11 da eng yangi laboratoriya koʻnikmasi bilan toʻliq qayta yozildi; avvalgi tarjimalar olib tashlandi va koreyscha nusxa koʻrib chiqilgach qayta tayyorlanadi. Boshlash: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.en.html).

Qahramonlar: Professor, Yordamchi (Haru), Meva pashshasi tadqiqotchi, AbaBot, stajyor Sia (bellashuv hakami), stajyor Moa (tomoshabinlar, yoʻl koʻrsatuvchi) va oshkor qilinmagan uchta siluet X1–X3 (tomoshabinlar). Matn: CC BY-NC 4.0. Qahramonlar nomlari, tavsiflari va rasmlariga mualliflik huquqi Ahn Sangsunga tegishli; ruxsatsiz foydalanish mumkin emas.

---

<a id="ru"></a>

# Трилогия о временных рядах — ARIMA и LSTM

Ретроспектива (lookback) в 14 дней и окно (window) в 14 дней — это одно и то же? Учебная панель лаборатории из 3 частей и 21 страницы.

Сейчас доступна только **корейская версия**. 2026-11-11 серия полностью переписана по новейшему навыку лаборатории; прежние переводы сняты и будут сделаны заново после проверки корейской версии. Начать: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.en.html).

Персонажи: Профессор, Ассистент (Хару), Исследователь Дрозофила, АбаБот, стажёр Сия (судья поединка), стажёр Моа (зрители, гид) и три нераскрытых силуэта X1–X3 (зрители). Текст: CC BY-NC 4.0. Имена, описания и рисунки персонажей принадлежат правообладателю Ahn Sangsun; использование без разрешения запрещено.

---

<a id="vi"></a>

# Bộ ba chuỗi thời gian — ARIMA và LSTM

Lookback 14 ngày và window 14 ngày có phải là một? Bảng điều khiển giải thích của phòng thí nghiệm gồm 3 phần, 21 trang.

Hiện chỉ có **bản tiếng Hàn**. Ngày 2026-11-11 bộ bài đã được viết lại toàn bộ theo kỹ năng phòng thí nghiệm mới nhất; các bản dịch cũ đã được gỡ xuống và sẽ được làm lại sau khi bản tiếng Hàn được duyệt. Bắt đầu: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.en.html).

Nhân vật: Giáo sư, Trợ lý (Haru), Nhà nghiên cứu Ruồi giấm, AbaBot, thực tập sinh Sia (trọng tài cuộc đấu), thực tập sinh Moa (khán đài, hướng dẫn) và ba bóng đen chưa công bố X1–X3 (khán giả). Văn bản: CC BY-NC 4.0. Tên, thiết lập và hình vẽ các nhân vật thuộc quyền tác giả của Ahn Sangsun; không được sử dụng khi chưa được phép.

---

<a id="zh"></a>

![时间序列三部曲封面](assets/img/cover_index.webp)

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# 时间序列三部曲 —— ARIMA 与 LSTM

lookback 14 天和 window 14 天是同一回事吗？同一个窗口里，ARIMA 求加权平均，LSTM 寻找组合。从要回看多少天开始，一直讲到隐藏状态、高维，以及“神经”这个名字的讽刺，是一份 21 页第三部分的实验室解说仪表盘。

- 站点：https://adminmrobo.github.io/timeseries-trilogy/00_answers.zh.html
- 目录：[00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.zh.html) · 测验答案汇总：[00_answers.html](https://adminmrobo.github.io/timeseries-trilogy/00_answers.zh.html)
- 文 · 安尚善（M-Robo 公司 CEO）· AI 辅助制作

## 语言

目前**仅提供韩文版**。2026-11-11 用最新实验室技能全面重写，之前的外文版（英、中、日、乌兹别克、俄、越南）已下线，韩文版审阅完成后会重新制作。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `00_index.html` | [直接查看](https://adminmrobo.github.io/timeseries-trilogy/00_index.html) |
<!-- /i18n:langtable -->

## 将学到什么

| 部分 | 主题 | 页 | 对决结果（验证 MAE，万元） |
|---|---|---|---|
| 第 1 部分 | 要回看多少天 —— lookback·window、训练·验证·测试划分、AR(14) 逐步、一次性 vs 滚动、三位选手 7·14·30、训练样本数 | 1-1 ~ 1-7 | AR(14) 3.16 vs AR(30) 2.74 → 算盘宝胜 |
| 第 2 部分 | 同一个窗口，不同的想法 —— 计算器型 vs 阅读型、LSTM 门、加权和 vs 非线性组合、平坦的面 vs 弯曲的面、表示学习、特征工程 | 2-1 ~ 2-7 | AR 2.89 vs LSTM 0.82 → 算盘宝胜 |
| 第 3 部分 | 隐藏状态、高维，以及神经的讽刺 —— HMM 与 LSTM、核技巧、先设基线、表达力与探索、过拟合与节制、连接组 | 3-1 ~ 3-7 | AR 3.08 vs LSTM 2.97 → 平局（差距在 5% 以内） |

在第 3 部分结尾打开一次曾经封存的 50 天测试（LSTM 2.06，AR(30) 2.37）。判定不按结果改，仍遵循事先定好的规则（验证标准）。

## 页面包含的内容

- 每页：保留原始对话的对话笔记、页面内可直接运行的计算（AR 拟合、滚动预测、小型 LSTM·MLP）、术语气泡、确认测验（共 178 题）
- 每部分末页有对决：实习生西娅举着裁判旗，实习生茉雅和观众席上的人们观战
- 知识索引：概念799个，关系1,126条（21页合计） · 本体·文献包：JSON-LD, Turtle, CSV, CSL-JSON, BibTeX, RIS
- 每部分都有 Python 代码（numpy·statsmodels·PyTorch）——能原样重现页面上的数字
- 销售记录数据是为说明而制作的模拟数据，并非真实数据。

## 登场人物

| 名字 | 角色 |
|---|---|
| 博士 | 讲解与判定。判定以数字为准 |
| 助手（Haru） | 实验进行与公布数字。不做判定 |
| 果蝇研究员 | 持怀疑态度。先看基线和验证 |
| 算盘宝 | 充满自信。押注高分数 |
| 实习生西娅 | 对决裁判。发出开始信号与判定确认旗 |
| 实习生茉雅 | 观众席的应援与引导。对决结束后请大家喝茶 |
| 未公开 X1·X2·X3 | 观众席上的某人（剪影）。需点击目录中的“查看未公开家人”按钮才能看到 |

## 文件构成

| 文件 | 内容 |
|---|---|
| `index.html` | 首页（跳转到目录） |
| `00_index.html` | 目录、销售记录列表、对决规则、讲师套件、登场人物 |
| `00_answers.html` | 测验 178 题的答案与解析（打印版） |
| `1_1_…html` ~ `3_7_…html` | 正文 21 页（包含全部图片的单一文件） |
| `cover_manifest.json` | 封面·本体·翻译现状列表（用于现状看板） |
| `docs/` | 各页图片说明书、封面提示词（`COVER_PROMPTS_timeseries.md`）、目录头图与缩略图提示词（`THUMB_PROMPTS_timeseries.md`）、知识索引登记项 |
| `assets/img/` | 封面 4 张（目录·第 1~3 部分，1600·960 WebP）、目录头图背景、缩略图 21 张、分享预览图、`src/` 中保存的原始 PNG |

图片由 Genspark 生成（2026-11-11）。

## 参考文献

1. Box & Jenkins (1970), Time Series Analysis: Forecasting and Control
2. Hyndman & Athanasopoulos (2021), Forecasting: Principles and Practice (3rd ed.)
3. Hochreiter & Schmidhuber (1997), Long Short-Term Memory, Neural Computation
4. Gers, Schmidhuber & Cummins (2000), Learning to Forget: Continual Prediction with LSTM, Neural Computation
5. Rabiner (1989), A Tutorial on Hidden Markov Models and Selected Applications in Speech Recognition, Proceedings of the IEEE
6. Cortes & Vapnik (1995), Support-Vector Networks, Machine Learning
7. Aizerman, Braverman & Rozonoer (1964), Theoretical Foundations of the Potential Function Method in Pattern Recognition Learning
8. Rumelhart, Hinton & Williams (1986), Learning Representations by Back-Propagating Errors, Nature
9. Makridakis, Spiliotis & Assimakopoulos (2018), The M4 Competition: Results, Findings, Conclusion and Way Forward, IJF
10. Makridakis, Spiliotis & Assimakopoulos (2020), The M4 Competition: 100,000 Time Series and 61 Forecasting Methods, IJF
11. Smyl 等 (2018), M4 Forecasting Competition: Introducing a New Hybrid ES-RNN Model, Uber Engineering Blog
12. Dorkenwald 等 (2024), Neuronal Wiring Diagram of an Adult Brain, Nature
13. Balasubramanian (2021), Brain Power, PNAS

## 许可协议

- 文字：[CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/deed.ru)
- 角色（博士 · 助手 Haru · 果蝇研究员 · 算盘宝 · 实习生西娅 · 实习生茉雅 · 未公开 X1~X3）的名字、设定与插图版权归作者安尚善所有，未经许可不得使用。

## 制作工具

- 解说仪表盘：[ahnboat_lab_explainer](https://github.com/adminmrobo/ahnboat_lab_explainer)（ai-lab-explainer，角色包 1.4）
- 角色插图：[fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)（86d04ac）

---

<a id="en"></a>

# Time-Series Trilogy — ARIMA and LSTM

Is a 14-day lookback the same thing as a 14-day window? A lab explainer dashboard in 3 parts and 21 pages, from how many days to look back to hidden states, higher dimensions and the irony of the name "neural".

Only the **Korean edition** is available right now. The series was fully rewritten on 2026-11-11 with the latest lab skill; the earlier translated editions were taken down and will be rebuilt after the Korean edition is reviewed. Start here: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.zh.html).

Characters: Professor, Assistant (Haru), Fruit Fly Researcher, AbaBot, intern Sia (duel referee), intern Moa (audience, guide) and three unrevealed silhouettes X1–X3 (audience). Text: CC BY-NC 4.0. Character names, settings and artwork © Ahn Sangsun; not to be used without permission.

---

<a id="zh"></a>

# 时间序列三部曲 — ARIMA 与 LSTM

回看 14 天的 lookback 和 14 天的 window 是一回事吗？这是一套分 3 部、共 21 页的研究室讲解仪表板。

目前只有**韩语版**。本系列已于 2026-11-11 用最新的研究室技能全面重写，原有外语版已下架，韩语版审阅完成后会重新制作。入口：[00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.zh.html)。

登场人物：博士、助手（Haru）、果蝇研究员、算盘宝、实习生 西娅（对决裁判）、实习生 茉雅（观众席·引导），以及未公开的剪影 X1~X3（观众）。文字：CC BY-NC 4.0。角色名称、设定和图画的著作权属于 Ahn Sangsun，未经许可不得使用。

---

<a id="ja"></a>

# 時系列三部作 — ARIMA と LSTM

14日の lookback と 14日の window は同じものでしょうか。3部21ページでたどる研究室の解説ダッシュボードです。

現在は**韓国語版のみ**です。2026-11-11 に最新の研究室スキルで全面的に書き直し、以前の外国語版は取り下げました。韓国語版の確認が終わってから作り直します。入口：[00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.zh.html)。

登場人物：博士、助手（Haru）、ショウジョウバエ研究員、アバボット、インターンのシア（対決の審判）、インターンのモア（観客席・案内）、未公開のシルエット X1〜X3（観客）。文章：CC BY-NC 4.0。キャラクターの名前・設定・絵の著作権は Ahn Sangsun にあり、許可なく使うことはできません。

---

<a id="uz"></a>

# Vaqt qatorlari trilogiyasi — ARIMA va LSTM

14 kunlik lookback bilan 14 kunlik window bir narsami? 3 qism, 21 sahifadan iborat laboratoriya tushuntirish paneli.

Hozircha faqat **koreyscha nusxa** mavjud. Seriya 2026-11-11 da eng yangi laboratoriya koʻnikmasi bilan toʻliq qayta yozildi; avvalgi tarjimalar olib tashlandi va koreyscha nusxa koʻrib chiqilgach qayta tayyorlanadi. Boshlash: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.zh.html).

Qahramonlar: Professor, Yordamchi (Haru), Meva pashshasi tadqiqotchi, AbaBot, stajyor Sia (bellashuv hakami), stajyor Moa (tomoshabinlar, yoʻl koʻrsatuvchi) va oshkor qilinmagan uchta siluet X1–X3 (tomoshabinlar). Matn: CC BY-NC 4.0. Qahramonlar nomlari, tavsiflari va rasmlariga mualliflik huquqi Ahn Sangsunga tegishli; ruxsatsiz foydalanish mumkin emas.

---

<a id="ru"></a>

# Трилогия о временных рядах — ARIMA и LSTM

Ретроспектива (lookback) в 14 дней и окно (window) в 14 дней — это одно и то же? Учебная панель лаборатории из 3 частей и 21 страницы.

Сейчас доступна только **корейская версия**. 2026-11-11 серия полностью переписана по новейшему навыку лаборатории; прежние переводы сняты и будут сделаны заново после проверки корейской версии. Начать: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.zh.html).

Персонажи: Профессор, Ассистент (Хару), Исследователь Дрозофила, АбаБот, стажёр Сия (судья поединка), стажёр Моа (зрители, гид) и три нераскрытых силуэта X1–X3 (зрители). Текст: CC BY-NC 4.0. Имена, описания и рисунки персонажей принадлежат правообладателю Ahn Sangsun; использование без разрешения запрещено.

---

<a id="vi"></a>

# Bộ ba chuỗi thời gian — ARIMA và LSTM

Lookback 14 ngày và window 14 ngày có phải là một? Bảng điều khiển giải thích của phòng thí nghiệm gồm 3 phần, 21 trang.

Hiện chỉ có **bản tiếng Hàn**. Ngày 2026-11-11 bộ bài đã được viết lại toàn bộ theo kỹ năng phòng thí nghiệm mới nhất; các bản dịch cũ đã được gỡ xuống và sẽ được làm lại sau khi bản tiếng Hàn được duyệt. Bắt đầu: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.zh.html).

Nhân vật: Giáo sư, Trợ lý (Haru), Nhà nghiên cứu Ruồi giấm, AbaBot, thực tập sinh Sia (trọng tài cuộc đấu), thực tập sinh Moa (khán đài, hướng dẫn) và ba bóng đen chưa công bố X1–X3 (khán giả). Văn bản: CC BY-NC 4.0. Tên, thiết lập và hình vẽ các nhân vật thuộc quyền tác giả của Ahn Sangsun; không được sử dụng khi chưa được phép.

---

<a id="ja"></a>

![Time Series Trilogy cover](assets/img/cover_index.webp)

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# 時系列3部作 — ARIMAとLSTM

Is the lookback of 14 days the same as the window of 14 days? Looking at the same window, ARIMA finds a weighted average while the LSTM finds a combination. Starting from how many days to look back, through hidden states and high dimensions to the irony of the name “neural,” this is a lab-explainer dashboard that follows the 21 pages of Part 3.

- Site: https://adminmrobo.github.io/timeseries-trilogy/00_answers.ja.html
- Index: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.ja.html) · Quiz answer collection: [00_answers.html](https://adminmrobo.github.io/timeseries-trilogy/00_answers.ja.html)
- Written by Ahn Sangsun (M-Robo Inc. CEO) · Made with AI assistance

## Languages

Right now there is **only the Korean edition**. With the full rewrite using the latest lab skill on 2026-11-11, the earlier foreign-language editions (English, Chinese, Japanese, Uzbek, Russian, Vietnamese) were taken down, and they will be rebuilt once the Korean edition review is done.

<!-- i18n:langtable -->
| Languages | File name | Open directly |
|---|---|---|
| 한국어 | `00_index.html` | [Open directly](https://adminmrobo.github.io/timeseries-trilogy/00_index.html) |
<!-- /i18n:langtable -->

## What you will learn

| 部 | Topic | ページ | 対決結果（検証MAE、万ウォン） |
|---|---|---|---|
| 第1部 | How many days to look back — lookback and window, splitting training/validation/test, AR(14) one step at a time, all-at-once vs rolling, three contenders 7·14·30, number of training samples | 1-1 ~ 1-7 | AR(14) 3.16 vs AR(30) 2.74 → Abacus-bot wins |
| 第2部 | Same window, different thinking — calculator-type vs reader-type, LSTM gates, weighted sum vs nonlinear combination, flat surface vs curved surface, representation learning, feature engineering | 2-1 ~ 2-7 | AR 2.89 vs LSTM 0.82 → Abacus-bot wins |
| 第3部 | Hidden states, high dimensions, and the irony of “neural” — HMM and LSTM, kernel trick, baseline first, expressiveness and search, overfitting and restraint, connectome | 3-1 ~ 3-7 | AR 3.08 vs LSTM 2.97 → draw (gap within 5%) |

At the end of Part 3, the sealed 50-day test is opened once (LSTM 2.06, AR(30) 2.37). The verdict is not changed from the pre-set rule (validation basis).

## What the pages contain

- Each page: conversation notes that keep the original dialogue, calculations you can run right on the page (AR fitting, rolling forecast, small LSTM and MLP), term speech bubbles, check quizzes (178 questions in total)
- Each part ends with a match: intern Sia raises the referee flag, while intern Moa and someone in the audience watch
- 知識索引：概念799件、関係1,126件（21ページ合計）· オントロジー・書誌パッケージ：JSON-LD、Turtle、CSV、CSL-JSON、BibTeX、RIS
- Python code for each part (numpy · statsmodels · PyTorch) — recreates the page's numbers as-is
- The sales record data is a model made for explanation and is not real data.

## 登場人物

| 名前 | Role |
|---|---|
| Doctor | Explanation and verdicts. Verdicts follow the numbers |
| Assistant (Haru) | Runs experiments and announces numbers. Does not give verdicts |
| Fruit fly researcher | The skeptic. Checks the baseline and validation first |
| Abacus-bot | The confident one. Bets on high numbers |
| Intern Sia | Match referee. Start signal and verdict-check flag |
| Intern Moa | Audience cheering and guidance. Offers tea when the match ends |
| Unreleased X1·X2·X3 | Someone in the audience (silhouette). Appears after pressing the "View unreleased family" button on the index |

## File layout

| ファイル | 内容 |
|---|---|
| `index.html` | Front page (moves to index) |
| `00_index.html` | Index, sales record list, match rules, instructor kit, characters |
| `00_answers.html` | Quiz 178 questions with answers and explanations (for printing) |
| `1_1_…html` ~ `3_7_…html` | Main text 21 pages (single file with all figures) |
| `cover_manifest.json` | Cover, ontology, translation status list (for the status board) |
| `docs/` | Per-page image specs, cover prompts (`COVER_PROMPTS_timeseries.md`), index head and thumbnail prompts (`THUMB_PROMPTS_timeseries.md`), knowledge index entries |
| `assets/img/` | 4 covers (index, Parts 1–3, 1600·960 WebP), index head background, 21 thumbnails, share preview, original PNGs received in `src/` |

Figures were made with Genspark (2026-11-11).

## References

1. Box & Jenkins (1970), Time Series Analysis: Forecasting and Control
2. Hyndman & Athanasopoulos (2021), Forecasting: Principles and Practice (3rd ed.)
3. Hochreiter & Schmidhuber (1997), Long Short-Term Memory, Neural Computation
4. Gers, Schmidhuber & Cummins (2000), Learning to Forget: Continual Prediction with LSTM, Neural Computation
5. Rabiner (1989), A Tutorial on Hidden Markov Models and Selected Applications in Speech Recognition, Proceedings of the IEEE
6. Cortes & Vapnik (1995), Support-Vector Networks, Machine Learning
7. Aizerman, Braverman & Rozonoer (1964), Theoretical Foundations of the Potential Function Method in Pattern Recognition Learning
8. Rumelhart, Hinton & Williams (1986), Learning Representations by Back-Propagating Errors, Nature
9. Makridakis, Spiliotis & Assimakopoulos (2018), The M4 Competition: Results, Findings, Conclusion and Way Forward, IJF
10. Makridakis, Spiliotis & Assimakopoulos (2020), The M4 Competition: 100,000 Time Series and 61 Forecasting Methods, IJF
11. Smyl et al. (2018), M4 Forecasting Competition: Introducing a New Hybrid ES-RNN Model, Uber Engineering Blog
12. Dorkenwald et al. (2024), Neuronal Wiring Diagram of an Adult Brain, Nature
13. Balasubramanian (2021), Brain Power, PNAS

## License

- Text: [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/deed.ru)
- The characters (Doctor · Assistant Haru · Fruit fly researcher · Abacus-bot · Intern Sia · Intern Moa · Unreleased X1–X3) — their names, settings, and art are owned by the rights holder Ahn Sangsun and may not be used without permission.

## Tools used

- Explainer dashboard: [ahnboat_lab_explainer](https://github.com/adminmrobo/ahnboat_lab_explainer) (ai-lab-explainer, character pack 1.4)
- Character art: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (86d04ac)

---

<a id="en"></a>

# Time-Series Trilogy — ARIMA and LSTM

Is a 14-day lookback the same thing as a 14-day window? A lab explainer dashboard in 3 parts and 21 pages, from how many days to look back to hidden states, higher dimensions and the irony of the name "neural".

Only the **Korean edition** is available right now. The series was fully rewritten on 2026-11-11 with the latest lab skill; the earlier translated editions were taken down and will be rebuilt after the Korean edition is reviewed. Start here: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.ja.html).

Characters: Professor, Assistant (Haru), Fruit Fly Researcher, AbaBot, intern Sia (duel referee), intern Moa (audience, guide) and three unrevealed silhouettes X1–X3 (audience). Text: CC BY-NC 4.0. Character names, settings and artwork © Ahn Sangsun; not to be used without permission.

---

<a id="zh"></a>

# 时间序列三部曲 — ARIMA 与 LSTM

回看 14 天的 lookback 和 14 天的 window 是一回事吗？这是一套分 3 部、共 21 页的研究室讲解仪表板。

目前只有**韩语版**。本系列已于 2026-11-11 用最新的研究室技能全面重写，原有外语版已下架，韩语版审阅完成后会重新制作。入口：[00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.ja.html)。

登场人物：博士、助手（Haru）、果蝇研究员、算盘宝、实习生 西娅（对决裁判）、实习生 茉雅（观众席·引导），以及未公开的剪影 X1~X3（观众）。文字：CC BY-NC 4.0。角色名称、设定和图画的著作权属于 Ahn Sangsun，未经许可不得使用。

---

<a id="ja"></a>

# 時系列三部作 — ARIMA と LSTM

14日の lookback と 14日の window は同じものでしょうか。3部21ページでたどる研究室の解説ダッシュボードです。

現在は**韓国語版のみ**です。2026-11-11 に最新の研究室スキルで全面的に書き直し、以前の外国語版は取り下げました。韓国語版の確認が終わってから作り直します。入口：[00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.ja.html)。

登場人物：博士、助手（Haru）、ショウジョウバエ研究員、アバボット、インターンのシア（対決の審判）、インターンのモア（観客席・案内）、未公開のシルエット X1〜X3（観客）。文章：CC BY-NC 4.0。キャラクターの名前・設定・絵の著作権は Ahn Sangsun にあり、許可なく使うことはできません。

---

<a id="uz"></a>

# Vaqt qatorlari trilogiyasi — ARIMA va LSTM

14 kunlik lookback bilan 14 kunlik window bir narsami? 3 qism, 21 sahifadan iborat laboratoriya tushuntirish paneli.

Hozircha faqat **koreyscha nusxa** mavjud. Seriya 2026-11-11 da eng yangi laboratoriya koʻnikmasi bilan toʻliq qayta yozildi; avvalgi tarjimalar olib tashlandi va koreyscha nusxa koʻrib chiqilgach qayta tayyorlanadi. Boshlash: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.ja.html).

Qahramonlar: Professor, Yordamchi (Haru), Meva pashshasi tadqiqotchi, AbaBot, stajyor Sia (bellashuv hakami), stajyor Moa (tomoshabinlar, yoʻl koʻrsatuvchi) va oshkor qilinmagan uchta siluet X1–X3 (tomoshabinlar). Matn: CC BY-NC 4.0. Qahramonlar nomlari, tavsiflari va rasmlariga mualliflik huquqi Ahn Sangsunga tegishli; ruxsatsiz foydalanish mumkin emas.

---

<a id="ru"></a>

# Трилогия о временных рядах — ARIMA и LSTM

Ретроспектива (lookback) в 14 дней и окно (window) в 14 дней — это одно и то же? Учебная панель лаборатории из 3 частей и 21 страницы.

Сейчас доступна только **корейская версия**. 2026-11-11 серия полностью переписана по новейшему навыку лаборатории; прежние переводы сняты и будут сделаны заново после проверки корейской версии. Начать: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.ja.html).

Персонажи: Профессор, Ассистент (Хару), Исследователь Дрозофила, АбаБот, стажёр Сия (судья поединка), стажёр Моа (зрители, гид) и три нераскрытых силуэта X1–X3 (зрители). Текст: CC BY-NC 4.0. Имена, описания и рисунки персонажей принадлежат правообладателю Ahn Sangsun; использование без разрешения запрещено.

---

<a id="vi"></a>

# Bộ ba chuỗi thời gian — ARIMA và LSTM

Lookback 14 ngày và window 14 ngày có phải là một? Bảng điều khiển giải thích của phòng thí nghiệm gồm 3 phần, 21 trang.

Hiện chỉ có **bản tiếng Hàn**. Ngày 2026-11-11 bộ bài đã được viết lại toàn bộ theo kỹ năng phòng thí nghiệm mới nhất; các bản dịch cũ đã được gỡ xuống và sẽ được làm lại sau khi bản tiếng Hàn được duyệt. Bắt đầu: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.ja.html).

Nhân vật: Giáo sư, Trợ lý (Haru), Nhà nghiên cứu Ruồi giấm, AbaBot, thực tập sinh Sia (trọng tài cuộc đấu), thực tập sinh Moa (khán đài, hướng dẫn) và ba bóng đen chưa công bố X1–X3 (khán giả). Văn bản: CC BY-NC 4.0. Tên, thiết lập và hình vẽ các nhân vật thuộc quyền tác giả của Ahn Sangsun; không được sử dụng khi chưa được phép.

---

<a id="uz"></a>

![Vaqt qatorlari trilogiyasi muqovasi](assets/img/cover_index.webp)

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Vaqt qatorlari uch qismlik seriyasi — ARIMA va LSTM

Lookback 14 kun va window 14 kun bir narsami? Bir xil derazaga qarab ham ARIMA vaznli o‘rtacha, LSTM esa birikmani qidiradi. Necha kunga qaralishidan boshlab yashirin holat, yuqori o‘lcham va “neyron” nomining kinoyasigacha 3-qismning 21 sahifasi bo‘ylab boradigan laboratoriya sharhi boshqaruv paneli.

- Sayt: https://adminmrobo.github.io/timeseries-trilogy/00_answers.uz.html
- Mundarija: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.uz.html) · Testlar javoblari to‘plami: [00_answers.html](https://adminmrobo.github.io/timeseries-trilogy/00_answers.uz.html)
- Muallif · Ahn Sangsun (M-Robo kompaniyasi rahbari) · AI yordamida tayyorlangan

## Tillar

Hozir faqat **koreyscha nashr** mavjud. 2026-11-11 dagi so‘nggi laboratoriya mahorati bo‘yicha to‘liq qayta yozilganda oldingi xorijiy nashrlar (ingliz, xitoy, yapon, oʻzbek, rus, vyetnam tillari) olib tashlandi, koreyscha nashr tekshiruvdan o‘tgach qayta tayyorlanadi.

<!-- i18n:langtable -->
| Tillar | Fayl nomi | Ochish |
|---|---|---|
| 한국어 | `00_index.html` | [Ochish](https://adminmrobo.github.io/timeseries-trilogy/00_index.html) |
<!-- /i18n:langtable -->

## Nimalarni o‘rganasiz

| qism | Mavzu | Sahifa | Bellashuv natijasi (tekshiruv MAE, ming so‘m) |
|---|---|---|---|
| 1-qism | Necha kunga qarash — lookback·window, o‘qitish·tekshiruv·test bo‘lish, AR(14) qadam-baqadam, bir zumda vs siljib, uchta nomzod 7·14·30, o‘qitish namunalari soni | 1-1 ~ 1-7 | AR(14) 3.16 vs AR(30) 2.74 → AbaBot gʻolib |
| 2-qism | Bir xil deraza, boshqa g‘oya — hisoblagich turi vs o‘qish turi, LSTM eshiklari, vaznli yig‘indi vs chiziqsiz birikma, tekis yuza vs egilgan yuza, ifodalovchi o‘rganish, xususiyat muhandisligi | 2-1 ~ 2-7 | AR 2.89 vs LSTM 0.82 → AbaBot gʻolib |
| 3-qism | Yashirin holat, yuqori o‘lcham va “neyron” nomining kinoyasi — HMM va LSTM, yadro hiylasi, avval asosiy chiziq, ifodalilik va qidiruv, haddan tashqari moslashish va cheklash, konnektom | 3-1 ~ 3-7 | AR 3.08 vs LSTM 2.97 → durang (farq 5% ichida) |

3-qism oxirida yashirgan 50 kunlik testni bir marta ochamiz (LSTM 2.06, AR(30) 2.37). Hukm oldindan belgilangan qoida (tekshiruv mezoni) bo‘yicha o‘zgartirilmaydi.

## Sahifada nimalar bor

- Har sahifada: asl suhbatni saqlagan suhbat daftari, sahifaning o‘zida ishga tushiriladigan hisoblar (AR moslash, siljuvchi bashorat, kichik LSTM va MLP), atamalar pufakchalari, tekshiruv testlari (jami 178 savol)
- Har qismning oxirgi sahifasida bellashuv: stajyor Sia hakam bayrog‘ini ko‘taradi, stajyor Moa va tomoshabinlardan ba’zilari kuzatadi
- Bilimlar indeksi: 799 ta tushuncha, 1,126 ta munosabat (21 sahifa jami) · Ontologiya va bibliografiya to‘plami: JSON-LD, Turtle, CSV, CSL-JSON, BibTeX, RIS
- Har qismda Python kodi (numpy·statsmodels·PyTorch) — sahifadagi raqamlarni aynan qayta hosil qiladi
- Savdo yozuvi maʼlumotlari tushuntirish uchun yaratilgan model bo‘lib, haqiqiy maʼlumot emas.

## Qahramonlar

| Nomi | Vazifasi |
|---|---|
| Doktor | Tushuntirish va hukm. Hukm raqamlar bo‘yicha chiqariladi |
| Yordamchi (Haru) | Tajriba jarayoni va raqamlarni e’lon qilish. Hukm chiqarmaydi |
| Meva pashshasi tadqiqotchisi | Shubhalanuvchi tomon. Avval asosiy chiziq va tekshiruvga qaraydi |
| AbaBot | Ishonuvchi tomon. Yuqori raqamga tikadi |
| Stajyor Sia | Bellashuv hakami. Start signali va hukm tasdiqlash bayrog‘i |
| Stajyor Moa | Tomoshabinlar uchun qo‘llab-quvvatlash va yo‘riqnoma. Bellashuv tugagach choy taklif qiladi |
| Sir X1·X2·X3 | Tomoshabinlardan kimdir (siluet). Mundarijadagi “Sir do‘stlarni ko‘rish” tugmasini bosganda ko‘rinadi |

## Fayllar tarkibi

| Fayllar | Mazmun |
|---|---|
| `index.html` | Bosh sahifa (mundarijaga o‘tadi) |
| `00_index.html` | Mundarija, savdo yozuvlari ro‘yxati, bellashuv qoidalari, ma’ruzachi to‘plami, qahramonlar |
| `00_answers.html` | 178 test savolining javoblari va izohlari (bosma uchun) |
| `1_1_…html` ~ `3_7_…html` | 21 sahifali asosiy matn (barcha rasmlar bitta faylda) |
| `cover_manifest.json` | Muqova, ontologiya va tarjima holati ro‘yxati (holat paneli uchun) |
| `docs/` | Sahifalar bo‘yicha tasvir spetsifikatsiyasi, muqova ko‘rsatmalari (`COVER_PROMPTS_timeseries.md`), mundarija sarlavhasi va miniatyura ko‘rsatmalari (`THUMB_PROMPTS_timeseries.md`), bilimlar indeksiga kiritilganlar |
| `assets/img/` | 4 ta muqova rasmi (mundarija, 1-3 qismlar, 1600·960 WebP), mundarija sarlavha foni, 21 ta miniatyura, ulashish oldindan ko‘rinishi, `src/` ichidagi asl PNG fayllar |

Rasmlar Genspark yordamida yaratilgan (2026-11-11).

## Adabiyotlar

1. Box & Jenkins (1970), Time Series Analysis: Forecasting and Control
2. Hyndman & Athanasopoulos (2021), Forecasting: Principles and Practice (3rd ed.)
3. Hochreiter & Schmidhuber (1997), Long Short-Term Memory, Neural Computation
4. Gers, Schmidhuber & Cummins (2000), Learning to Forget: Continual Prediction with LSTM, Neural Computation
5. Rabiner (1989), A Tutorial on Hidden Markov Models and Selected Applications in Speech Recognition, Proceedings of the IEEE
6. Cortes & Vapnik (1995), Support-Vector Networks, Machine Learning
7. Aizerman, Braverman & Rozonoer (1964), Theoretical Foundations of the Potential Function Method in Pattern Recognition Learning
8. Rumelhart, Hinton & Williams (1986), Learning Representations by Back-Propagating Errors, Nature
9. Makridakis, Spiliotis & Assimakopoulos (2018), The M4 Competition: Results, Findings, Conclusion and Way Forward, IJF
10. Makridakis, Spiliotis & Assimakopoulos (2020), The M4 Competition: 100,000 Time Series and 61 Forecasting Methods, IJF
11. Smyl va boshqalar (2018), M4 Forecasting Competition: Introducing a New Hybrid ES-RNN Model, Uber Engineering Blog
12. Dorkenwald va boshqalar (2024), Neuronal Wiring Diagram of an Adult Brain, Nature
13. Balasubramanian (2021), Brain Power, PNAS

## Litsenziya

- Matn: [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/deed.ru)
- Qahramonlar (Doktor · yordamchi Haru · meva pashshasi tadqiqotchisi · AbaBot · stajyor Sia · stajyor Moa · sir X1~X3) nomi, tavsifi va rasmlari muallif Ahn Sangsunga tegishli va ruxsatsiz ishlatib bo‘lmaydi.

## Yaratish vositalari

- Tushuntirish boshqaruv paneli: [ahnboat_lab_explainer](https://github.com/adminmrobo/ahnboat_lab_explainer) (ai-lab-explainer, qahramon to‘plami 1.4)
- Qahramon rasmlari: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (86d04ac)

---

<a id="en"></a>

# Time-Series Trilogy — ARIMA and LSTM

Is a 14-day lookback the same thing as a 14-day window? A lab explainer dashboard in 3 parts and 21 pages, from how many days to look back to hidden states, higher dimensions and the irony of the name "neural".

Only the **Korean edition** is available right now. The series was fully rewritten on 2026-11-11 with the latest lab skill; the earlier translated editions were taken down and will be rebuilt after the Korean edition is reviewed. Start here: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.uz.html).

Characters: Professor, Assistant (Haru), Fruit Fly Researcher, AbaBot, intern Sia (duel referee), intern Moa (audience, guide) and three unrevealed silhouettes X1–X3 (audience). Text: CC BY-NC 4.0. Character names, settings and artwork © Ahn Sangsun; not to be used without permission.

---

<a id="zh"></a>

# 时间序列三部曲 — ARIMA 与 LSTM

回看 14 天的 lookback 和 14 天的 window 是一回事吗？这是一套分 3 部、共 21 页的研究室讲解仪表板。

目前只有**韩语版**。本系列已于 2026-11-11 用最新的研究室技能全面重写，原有外语版已下架，韩语版审阅完成后会重新制作。入口：[00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.uz.html)。

登场人物：博士、助手（Haru）、果蝇研究员、算盘宝、实习生 西娅（对决裁判）、实习生 茉雅（观众席·引导），以及未公开的剪影 X1~X3（观众）。文字：CC BY-NC 4.0。角色名称、设定和图画的著作权属于 Ahn Sangsun，未经许可不得使用。

---

<a id="ja"></a>

# 時系列三部作 — ARIMA と LSTM

14日の lookback と 14日の window は同じものでしょうか。3部21ページでたどる研究室の解説ダッシュボードです。

現在は**韓国語版のみ**です。2026-11-11 に最新の研究室スキルで全面的に書き直し、以前の外国語版は取り下げました。韓国語版の確認が終わってから作り直します。入口：[00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.uz.html)。

登場人物：博士、助手（Haru）、ショウジョウバエ研究員、アバボット、インターンのシア（対決の審判）、インターンのモア（観客席・案内）、未公開のシルエット X1〜X3（観客）。文章：CC BY-NC 4.0。キャラクターの名前・設定・絵の著作権は Ahn Sangsun にあり、許可なく使うことはできません。

---

<a id="uz"></a>

# Vaqt qatorlari trilogiyasi — ARIMA va LSTM

14 kunlik lookback bilan 14 kunlik window bir narsami? 3 qism, 21 sahifadan iborat laboratoriya tushuntirish paneli.

Hozircha faqat **koreyscha nusxa** mavjud. Seriya 2026-11-11 da eng yangi laboratoriya koʻnikmasi bilan toʻliq qayta yozildi; avvalgi tarjimalar olib tashlandi va koreyscha nusxa koʻrib chiqilgach qayta tayyorlanadi. Boshlash: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.uz.html).

Qahramonlar: Professor, Yordamchi (Haru), Meva pashshasi tadqiqotchi, AbaBot, stajyor Sia (bellashuv hakami), stajyor Moa (tomoshabinlar, yoʻl koʻrsatuvchi) va oshkor qilinmagan uchta siluet X1–X3 (tomoshabinlar). Matn: CC BY-NC 4.0. Qahramonlar nomlari, tavsiflari va rasmlariga mualliflik huquqi Ahn Sangsunga tegishli; ruxsatsiz foydalanish mumkin emas.

---

<a id="ru"></a>

# Трилогия о временных рядах — ARIMA и LSTM

Ретроспектива (lookback) в 14 дней и окно (window) в 14 дней — это одно и то же? Учебная панель лаборатории из 3 частей и 21 страницы.

Сейчас доступна только **корейская версия**. 2026-11-11 серия полностью переписана по новейшему навыку лаборатории; прежние переводы сняты и будут сделаны заново после проверки корейской версии. Начать: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.uz.html).

Персонажи: Профессор, Ассистент (Хару), Исследователь Дрозофила, АбаБот, стажёр Сия (судья поединка), стажёр Моа (зрители, гид) и три нераскрытых силуэта X1–X3 (зрители). Текст: CC BY-NC 4.0. Имена, описания и рисунки персонажей принадлежат правообладателю Ahn Sangsun; использование без разрешения запрещено.

---

<a id="vi"></a>

# Bộ ba chuỗi thời gian — ARIMA và LSTM

Lookback 14 ngày và window 14 ngày có phải là một? Bảng điều khiển giải thích của phòng thí nghiệm gồm 3 phần, 21 trang.

Hiện chỉ có **bản tiếng Hàn**. Ngày 2026-11-11 bộ bài đã được viết lại toàn bộ theo kỹ năng phòng thí nghiệm mới nhất; các bản dịch cũ đã được gỡ xuống và sẽ được làm lại sau khi bản tiếng Hàn được duyệt. Bắt đầu: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.uz.html).

Nhân vật: Giáo sư, Trợ lý (Haru), Nhà nghiên cứu Ruồi giấm, AbaBot, thực tập sinh Sia (trọng tài cuộc đấu), thực tập sinh Moa (khán đài, hướng dẫn) và ba bóng đen chưa công bố X1–X3 (khán giả). Văn bản: CC BY-NC 4.0. Tên, thiết lập và hình vẽ các nhân vật thuộc quyền tác giả của Ahn Sangsun; không được sử dụng khi chưa được phép.

---

<a id="ru"></a>

![Обложка трилогии о временных рядах](assets/img/cover_index.webp)

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Трилогия о временных рядах — ARIMA и LSTM

Lookback 14 дней и window 14 дней — одно и то же? На одном и том же окне ARIMA ищет взвешенное среднее, а LSTM — комбинацию. От вопроса «сколько дней назад оглянуться» до скрытых состояний, многомерности и иронии слова «нейронный» — панель исследовательской лаборатории на 21 странице в трёх частях.

- Сайт: https://adminmrobo.github.io/timeseries-trilogy/00_answers.ru.html
- Оглавление: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.ru.html) · Ответы на квизы: [00_answers.html](https://adminmrobo.github.io/timeseries-trilogy/00_answers.ru.html)
- Автор: Ahn Sangsun (генеральный директор M-Robo) · создано с помощью ИИ

## Языки

Сейчас доступна **только корейская версия**. С переработкой лабораторным навыком от 2026-11-11 прежние иноязычные версии (английская, китайская, японская, узбекская, русская, вьетнамская) сняты; будут созданы заново после проверки корейского текста.

<!-- i18n:langtable -->
| Языки | Имя файла | Открыть |
|---|---|---|
| 한국어 | `00_index.html` | [Открыть](https://adminmrobo.github.io/timeseries-trilogy/00_index.html) |
<!-- /i18n:langtable -->

## Чему учит

| Часть | Тема | стр. | Итоги поединков (MAE валидации, тыс. вон) |
|---|---|---|---|
| Часть 1 | Сколько дней оглянуться — lookback и window, разделение на обучение/валидацию/тест, AR(14) шаг за шагом, одним разом против скользящего, три игрока 7·14·30, число обучающих примеров | 1-1 ~ 1-7 | AR(14) 3.16 против AR(30) 2.74 → победа Бота |
| Часть 2 | Одно окно, разные идеи — счётный и читательский подход, ворота LSTM, взвешенная сумма против нелинейной комбинации, плоская и изогнутая поверхность, обучение представлений, инженерия признаков | 2-1 ~ 2-7 | AR 2.89 против LSTM 0.82 → победа Бота |
| Часть 3 | Скрытые состояния, многомерность и ирония слова «нейронный» — HMM и LSTM, трюк ядра, сначала базовая линия, выразительность и поиск, переобучение и сдержанность, коннектом | 3-1 ~ 3-7 | AR 3.08 против LSTM 2.97 → ничья (разрыв в пределах 5%) |

В конце части 3 запечатанный тест за 50 дней открывается один раз (LSTM 2.06, AR(30) 2.37). Вердикт по заранее установленному правилу (по валидации) не меняется.

## Что есть на страницах

- На каждой странице: заметки разговора с сохранением исходных реплик, расчёты, которые можно запустить прямо на странице (подгонка AR, скользящий прогноз, маленькие LSTM и MLP), всплывающие подсказки терминов, квизы для проверки (всего 178 вопросов)
- В конце каждой части — поединок: ассистентка-стажёрка Сия держит флажок судьи, а стажёрка Моа и кто-то из зрителей наблюдают
- Указатель знаний: 799 понятий, 1 126 связей (всего по 21 странице) · Пакет онтологии и библиографии: JSON-LD, Turtle, CSV, CSL-JSON, BibTeX, RIS
- В каждой части — код на Python (numpy, statsmodels, PyTorch), который повторяет числа со страницы
- Данные ряда продаж — учебная модель, а не реальные данные.

## Персонажи

| Название | Роль |
|---|---|
| Доктор | Объяснения и вердикты. Вердикт выносится по цифрам |
| Ассистент (Хару) | Ведёт опыты и объявляет цифры. Вердикты не выносит |
| Исследователь-дрозофила | Тот, кто сомневается. Смотрит сначала на базовую линию и валидацию |
| АбаБот | Тот, кто уверен. Ставит на высокую цифру |
| Стажёрка Сия | Судья поединка. Даёт старт и поднимает флажок с вердиктом |
| Стажёрка Моа | Поддерживает зрителей и ведёт их. По окончании поединка предлагает чай |
| Секрет X1·X2·X3 | Кто-то из зрителей (силуэт). Появляется по кнопке «Посмотреть секретных гостей» в оглавлении |

## Состав файлов

| Файлы | Содержание |
|---|---|
| `index.html` | Первый экран (переход к оглавлению) |
| `00_index.html` | Оглавление, список рядов продаж, правила поединка, набор для ведущего, персонажи |
| `00_answers.html` | Квизы: 178 вопросов с ответами и разбором (для печати) |
| `1_1_…html` ~ `3_7_…html` | Текст на 21 странице (один файл со всеми картинками) |
| `cover_manifest.json` | Обложки, онтология и статус переводов (для панели статуса) |
| `docs/` | Спецификация изображений по страницам, указания по обложке (`COVER_PROMPTS_timeseries.md`), указания по заголовку оглавления и миниатюрам (`THUMB_PROMPTS_timeseries.md`), записи индекса знаний |
| `assets/img/` | 4 обложки (оглавление и части 1–3, WebP 1600·960), фон заголовка оглавления, 21 миниатюра, превью для соцсетей, исходные PNG в `src/` |

Картинки созданы в Genspark (2026-11-11).

## Литература

1. Box & Jenkins (1970), Time Series Analysis: Forecasting and Control
2. Hyndman & Athanasopoulos (2021), Forecasting: Principles and Practice (3rd ed.)
3. Hochreiter & Schmidhuber (1997), Long Short-Term Memory, Neural Computation
4. Gers, Schmidhuber & Cummins (2000), Learning to Forget: Continual Prediction with LSTM, Neural Computation
5. Rabiner (1989), A Tutorial on Hidden Markov Models and Selected Applications in Speech Recognition, Proceedings of the IEEE
6. Cortes & Vapnik (1995), Support-Vector Networks, Machine Learning
7. Aizerman, Braverman & Rozonoer (1964), Theoretical Foundations of the Potential Function Method in Pattern Recognition Learning
8. Rumelhart, Hinton & Williams (1986), Learning Representations by Back-Propagating Errors, Nature
9. Makridakis, Spiliotis & Assimakopoulos (2018), The M4 Competition: Results, Findings, Conclusion and Way Forward, IJF
10. Makridakis, Spiliotis & Assimakopoulos (2020), The M4 Competition: 100,000 Time Series and 61 Forecasting Methods, IJF
11. Smyl et al. (2018), M4 Forecasting Competition: Introducing a New Hybrid ES-RNN Model, Uber Engineering Blog
12. Dorkenwald et al. (2024), Neuronal Wiring Diagram of an Adult Brain, Nature
13. Balasubramanian (2021), Brain Power, PNAS

## Лицензия

- Текст: [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/deed.ru)
- Персонажи (Доктор · ассистент Хару · Исследователь-дрозофила · АбаБот · стажёрка Сия · стажёрка Моа · секретные X1–X3): имена, описания и изображения принадлежат автору Ahn Sangsun и не могут использоваться без разрешения.

## Инструменты

- Панель объяснений: [ahnboat_lab_explainer](https://github.com/adminmrobo/ahnboat_lab_explainer) (ai-lab-explainer, пакет персонажей 1.4)
- Изображения персонажей: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (86d04ac)

---

<a id="en"></a>

# Time-Series Trilogy — ARIMA and LSTM

Is a 14-day lookback the same thing as a 14-day window? A lab explainer dashboard in 3 parts and 21 pages, from how many days to look back to hidden states, higher dimensions and the irony of the name "neural".

Only the **Korean edition** is available right now. The series was fully rewritten on 2026-11-11 with the latest lab skill; the earlier translated editions were taken down and will be rebuilt after the Korean edition is reviewed. Start here: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.ru.html).

Characters: Professor, Assistant (Haru), Fruit Fly Researcher, AbaBot, intern Sia (duel referee), intern Moa (audience, guide) and three unrevealed silhouettes X1–X3 (audience). Text: CC BY-NC 4.0. Character names, settings and artwork © Ahn Sangsun; not to be used without permission.

---

<a id="zh"></a>

# 时间序列三部曲 — ARIMA 与 LSTM

回看 14 天的 lookback 和 14 天的 window 是一回事吗？这是一套分 3 部、共 21 页的研究室讲解仪表板。

目前只有**韩语版**。本系列已于 2026-11-11 用最新的研究室技能全面重写，原有外语版已下架，韩语版审阅完成后会重新制作。入口：[00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.ru.html)。

登场人物：博士、助手（Haru）、果蝇研究员、算盘宝、实习生 西娅（对决裁判）、实习生 茉雅（观众席·引导），以及未公开的剪影 X1~X3（观众）。文字：CC BY-NC 4.0。角色名称、设定和图画的著作权属于 Ahn Sangsun，未经许可不得使用。

---

<a id="ja"></a>

# 時系列三部作 — ARIMA と LSTM

14日の lookback と 14日の window は同じものでしょうか。3部21ページでたどる研究室の解説ダッシュボードです。

現在は**韓国語版のみ**です。2026-11-11 に最新の研究室スキルで全面的に書き直し、以前の外国語版は取り下げました。韓国語版の確認が終わってから作り直します。入口：[00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.ru.html)。

登場人物：博士、助手（Haru）、ショウジョウバエ研究員、アバボット、インターンのシア（対決の審判）、インターンのモア（観客席・案内）、未公開のシルエット X1〜X3（観客）。文章：CC BY-NC 4.0。キャラクターの名前・設定・絵の著作権は Ahn Sangsun にあり、許可なく使うことはできません。

---

<a id="uz"></a>

# Vaqt qatorlari trilogiyasi — ARIMA va LSTM

14 kunlik lookback bilan 14 kunlik window bir narsami? 3 qism, 21 sahifadan iborat laboratoriya tushuntirish paneli.

Hozircha faqat **koreyscha nusxa** mavjud. Seriya 2026-11-11 da eng yangi laboratoriya koʻnikmasi bilan toʻliq qayta yozildi; avvalgi tarjimalar olib tashlandi va koreyscha nusxa koʻrib chiqilgach qayta tayyorlanadi. Boshlash: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.ru.html).

Qahramonlar: Professor, Yordamchi (Haru), Meva pashshasi tadqiqotchi, AbaBot, stajyor Sia (bellashuv hakami), stajyor Moa (tomoshabinlar, yoʻl koʻrsatuvchi) va oshkor qilinmagan uchta siluet X1–X3 (tomoshabinlar). Matn: CC BY-NC 4.0. Qahramonlar nomlari, tavsiflari va rasmlariga mualliflik huquqi Ahn Sangsunga tegishli; ruxsatsiz foydalanish mumkin emas.

---

<a id="ru"></a>

# Трилогия о временных рядах — ARIMA и LSTM

Ретроспектива (lookback) в 14 дней и окно (window) в 14 дней — это одно и то же? Учебная панель лаборатории из 3 частей и 21 страницы.

Сейчас доступна только **корейская версия**. 2026-11-11 серия полностью переписана по новейшему навыку лаборатории; прежние переводы сняты и будут сделаны заново после проверки корейской версии. Начать: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.ru.html).

Персонажи: Профессор, Ассистент (Хару), Исследователь Дрозофила, АбаБот, стажёр Сия (судья поединка), стажёр Моа (зрители, гид) и три нераскрытых силуэта X1–X3 (зрители). Текст: CC BY-NC 4.0. Имена, описания и рисунки персонажей принадлежат правообладателю Ahn Sangsun; использование без разрешения запрещено.

---

<a id="vi"></a>

# Bộ ba chuỗi thời gian — ARIMA và LSTM

Lookback 14 ngày và window 14 ngày có phải là một? Bảng điều khiển giải thích của phòng thí nghiệm gồm 3 phần, 21 trang.

Hiện chỉ có **bản tiếng Hàn**. Ngày 2026-11-11 bộ bài đã được viết lại toàn bộ theo kỹ năng phòng thí nghiệm mới nhất; các bản dịch cũ đã được gỡ xuống và sẽ được làm lại sau khi bản tiếng Hàn được duyệt. Bắt đầu: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.ru.html).

Nhân vật: Giáo sư, Trợ lý (Haru), Nhà nghiên cứu Ruồi giấm, AbaBot, thực tập sinh Sia (trọng tài cuộc đấu), thực tập sinh Moa (khán đài, hướng dẫn) và ba bóng đen chưa công bố X1–X3 (khán giả). Văn bản: CC BY-NC 4.0. Tên, thiết lập và hình vẽ các nhân vật thuộc quyền tác giả của Ahn Sangsun; không được sử dụng khi chưa được phép.

---

<a id="vi"></a>

![Bìa bộ ba chuỗi thời gian](assets/img/cover_index.webp)

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Bộ ba chuỗi thời gian — ARIMA và LSTM

Lookback 14 ngày và cửa sổ 14 ngày có phải là một? Trên cùng một cửa sổ, ARIMA tìm trung bình có trọng số còn LSTM tìm cách kết hợp. Từ việc chọn xem bao nhiêu ngày quay lại, qua trạng thái ẩn, không gian chiều cao, cho đến cái nghịch lý của cái tên "thần kinh", đây là bảng điều khiển giải thích của phòng nghiên cứu theo 21 trang Phần 3.

- Trang web: https://adminmrobo.github.io/timeseries-trilogy/00_answers.vi.html
- Mục lục: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.vi.html) · Đáp án quiz: [00_answers.html](https://adminmrobo.github.io/timeseries-trilogy/00_answers.vi.html)
- Bài viết · Ahn Sangsun (Giám đốc điều hành M-Robo) · Có sự hỗ trợ của AI

## Ngôn ngữ

Hiện chỉ có **bản tiếng Hàn**. Ngày 2026-11-11, khi viết lại toàn bộ theo kỹ năng mới nhất của phòng nghiên cứu, các bản ngoại ngữ cũ (tiếng Anh, Trung, Nhật, Uzbek, Nga, Việt) đã được gỡ xuống; sẽ làm lại khi bản tiếng Hàn được duyệt xong.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `00_index.html` | [Xem ngay](https://adminmrobo.github.io/timeseries-trilogy/00_index.html) |
<!-- /i18n:langtable -->

## Sẽ học được gì

| Phần | Chủ đề | Trang | Kết quả trận đấu (MAE kiểm định, vạn won) |
|---|---|---|---|
| Phần 1 | Cần quay lại bao nhiêu ngày — lookback·cửa sổ, chia huấn luyện·kiểm định·kiểm tra, AR(14) từng bước, một lần vs trượt dần, ba tuyển thủ 7·14·30, số mẫu huấn luyện | 1-1 ~ 1-7 | AR(14) 3,16 vs AR(30) 2,74 → AbaBot thắng |
| Phần 2 | Cùng một cửa sổ, khác cách nghĩ — kiểu máy tính vs kiểu đọc hiểu, cổng LSTM, kết hợp có trọng số vs phi tuyến, mặt phẳng vs mặt cong, học biểu diễn, kỹ thuật đặc trưng | 2-1 ~ 2-7 | AR 2,89 vs LSTM 0,82 → AbaBot thắng |
| Phần 3 | Trạng thái ẩn, không gian cao chiều, và nghịch lý của cái tên "thần kinh" — HMM và LSTM, thủ thuật nhân, đường cơ sở trước, biểu đạt và thăm dò, quá khớp và tiết chế, connectome | 3-1 ~ 3-7 | AR 3,08 vs LSTM 2,97 → hòa (chênh lệch trong 5%) |

Ở cuối Phần 3, bài kiểm tra 50 ngày đã niêm phong sẽ được mở đúng một lần (LSTM 2,06, AR(30) 2,37). Phán quyết không thay đổi theo quy tắc đặt trước (tiêu chí kiểm định).

## Những gì có trong trang

- Mỗi trang: ghi chú hội thoại giữ lại lời thoại gốc, phép tính chạy trực tiếp trong trang (khớp AR, dự đoán trượt, LSTM·MLP nhỏ), bong bóng giải thích thuật ngữ, quiz kiểm tra (tổng 178 câu)
- Mỗi phần kết thúc bằng một trận đấu: thực tập sinh Sia cầm cờ trọng tài, thực tập sinh Moa và những người trên khán đài theo dõi
- Chỉ mục tri thức: 799 khái niệm, 1.126 quan hệ (tổng 21 trang) · Gói bản thể học·thư mục: JSON-LD, Turtle, CSV, CSL-JSON, BibTeX, RIS
- Mỗi phần có mã Python (numpy·statsmodels·PyTorch) — tái tạo đúng các con số trên trang
- Dữ liệu chuỗi doanh thu là mô hình minh họa, không phải dữ liệu thực.

## Nhân vật

| Tên | Vai trò |
|---|---|
| Tiến sĩ | Giải thích và phán quyết. Phán quyết theo con số |
| Trợ lý (Haru) | Tiến hành thí nghiệm và công bố số liệu. Không phán quyết |
| Nhà nghiên cứu Ruồi giấm | Bên hoài nghi. Luôn xem đường cơ sở và kiểm định trước |
| AbaBot | Bên tự tin. Đặt cược vào con số cao |
| Thực tập sinh Sia | Trọng tài trận đấu. Cầm cờ ra hiệu bắt đầu và xác nhận phán quyết |
| Thực tập sinh Moa | Cổ vũ và hướng dẫn trên khán đài. Sau trận mời trà |
| Bí mật X1·X2·X3 | Ai đó trên khán đài (bóng đen). Phải bấm nút "Xem thành viên bí mật" ở mục lục mới thấy |

## Cấu trúc tệp

| Tệp | Nội dung |
|---|---|
| `index.html` | Trang đầu (chuyển sang mục lục) |
| `00_index.html` | Mục lục, danh sách chuỗi doanh thu, quy tắc trận đấu, bộ công cụ giảng viên, nhân vật |
| `00_answers.html` | Đáp án quiz 178 câu (bản in) |
| `1_1_…html` ~ `3_7_…html` | Nội dung chính 21 trang (tệp đơn chứa toàn bộ hình ảnh) |
| `cover_manifest.json` | Bìa·gói ontology·danh sách trạng thái dịch (cho bảng trạng thái) |
| `docs/` | Đặc tả hình ảnh từng trang, chỉ dẫn bìa (`COVER_PROMPTS_timeseries.md`), chỉ dẫn đầu mục lục và ảnh thu nhỏ (`THUMB_PROMPTS_timeseries.md`), mục đăng ký chỉ mục tri thức |
| `assets/img/` | 4 ảnh bìa (mục lục, Phần 1~3, WebP 1600·960), nền đầu mục lục, 21 ảnh thu nhỏ, ảnh xem trước chia sẻ, bản PNG gốc trong `src/` |

Hình ảnh được tạo bằng Genspark (2026-11-11).

## Tài liệu tham khảo

1. Box & Jenkins (1970), Time Series Analysis: Forecasting and Control
2. Hyndman & Athanasopoulos (2021), Forecasting: Principles and Practice (3rd ed.)
3. Hochreiter & Schmidhuber (1997), Long Short-Term Memory, Neural Computation
4. Gers, Schmidhuber & Cummins (2000), Learning to Forget: Continual Prediction with LSTM, Neural Computation
5. Rabiner (1989), A Tutorial on Hidden Markov Models and Selected Applications in Speech Recognition, Proceedings of the IEEE
6. Cortes & Vapnik (1995), Support-Vector Networks, Machine Learning
7. Aizerman, Braverman & Rozonoer (1964), Theoretical Foundations of the Potential Function Method in Pattern Recognition Learning
8. Rumelhart, Hinton & Williams (1986), Learning Representations by Back-Propagating Errors, Nature
9. Makridakis, Spiliotis & Assimakopoulos (2018), The M4 Competition: Results, Findings, Conclusion and Way Forward, IJF
10. Makridakis, Spiliotis & Assimakopoulos (2020), The M4 Competition: 100,000 Time Series and 61 Forecasting Methods, IJF
11. Smyl et al. (2018), M4 Forecasting Competition: Introducing a New Hybrid ES-RNN Model, Uber Engineering Blog
12. Dorkenwald et al. (2024), Neuronal Wiring Diagram of an Adult Brain, Nature
13. Balasubramanian (2021), Brain Power, PNAS

## Giấy phép

- Bài viết: [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/deed.ru)
- Nhân vật (Tiến sĩ · Trợ lý Haru · Nhà nghiên cứu Ruồi giấm · AbaBot · Thực tập sinh Sia · Thực tập sinh Moa · Bí mật X1~X3) thuộc quyền của tác giả Ahn Sangsun về tên gọi, thiết lập và hình vẽ; không được sử dụng khi chưa có sự cho phép.

## Công cụ đã dùng

- Bảng điều khiển giải thích: [ahnboat_lab_explainer](https://github.com/adminmrobo/ahnboat_lab_explainer) (ai-lab-explainer, bộ nhân vật 1.4)
- Hình nhân vật: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (86d04ac)

---

<a id="en"></a>

# Time-Series Trilogy — ARIMA and LSTM

Is a 14-day lookback the same thing as a 14-day window? A lab explainer dashboard in 3 parts and 21 pages, from how many days to look back to hidden states, higher dimensions and the irony of the name "neural".

Only the **Korean edition** is available right now. The series was fully rewritten on 2026-11-11 with the latest lab skill; the earlier translated editions were taken down and will be rebuilt after the Korean edition is reviewed. Start here: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.vi.html).

Characters: Professor, Assistant (Haru), Fruit Fly Researcher, AbaBot, intern Sia (duel referee), intern Moa (audience, guide) and three unrevealed silhouettes X1–X3 (audience). Text: CC BY-NC 4.0. Character names, settings and artwork © Ahn Sangsun; not to be used without permission.

---

<a id="zh"></a>

# 时间序列三部曲 — ARIMA 与 LSTM

回看 14 天的 lookback 和 14 天的 window 是一回事吗？这是一套分 3 部、共 21 页的研究室讲解仪表板。

目前只有**韩语版**。本系列已于 2026-11-11 用最新的研究室技能全面重写，原有外语版已下架，韩语版审阅完成后会重新制作。入口：[00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.vi.html)。

登场人物：博士、助手（Haru）、果蝇研究员、算盘宝、实习生 西娅（对决裁判）、实习生 茉雅（观众席·引导），以及未公开的剪影 X1~X3（观众）。文字：CC BY-NC 4.0。角色名称、设定和图画的著作权属于 Ahn Sangsun，未经许可不得使用。

---

<a id="ja"></a>

# 時系列三部作 — ARIMA と LSTM

14日の lookback と 14日の window は同じものでしょうか。3部21ページでたどる研究室の解説ダッシュボードです。

現在は**韓国語版のみ**です。2026-11-11 に最新の研究室スキルで全面的に書き直し、以前の外国語版は取り下げました。韓国語版の確認が終わってから作り直します。入口：[00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.vi.html)。

登場人物：博士、助手（Haru）、ショウジョウバエ研究員、アバボット、インターンのシア（対決の審判）、インターンのモア（観客席・案内）、未公開のシルエット X1〜X3（観客）。文章：CC BY-NC 4.0。キャラクターの名前・設定・絵の著作権は Ahn Sangsun にあり、許可なく使うことはできません。

---

<a id="uz"></a>

# Vaqt qatorlari trilogiyasi — ARIMA va LSTM

14 kunlik lookback bilan 14 kunlik window bir narsami? 3 qism, 21 sahifadan iborat laboratoriya tushuntirish paneli.

Hozircha faqat **koreyscha nusxa** mavjud. Seriya 2026-11-11 da eng yangi laboratoriya koʻnikmasi bilan toʻliq qayta yozildi; avvalgi tarjimalar olib tashlandi va koreyscha nusxa koʻrib chiqilgach qayta tayyorlanadi. Boshlash: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.vi.html).

Qahramonlar: Professor, Yordamchi (Haru), Meva pashshasi tadqiqotchi, AbaBot, stajyor Sia (bellashuv hakami), stajyor Moa (tomoshabinlar, yoʻl koʻrsatuvchi) va oshkor qilinmagan uchta siluet X1–X3 (tomoshabinlar). Matn: CC BY-NC 4.0. Qahramonlar nomlari, tavsiflari va rasmlariga mualliflik huquqi Ahn Sangsunga tegishli; ruxsatsiz foydalanish mumkin emas.

---

<a id="ru"></a>

# Трилогия о временных рядах — ARIMA и LSTM

Ретроспектива (lookback) в 14 дней и окно (window) в 14 дней — это одно и то же? Учебная панель лаборатории из 3 частей и 21 страницы.

Сейчас доступна только **корейская версия**. 2026-11-11 серия полностью переписана по новейшему навыку лаборатории; прежние переводы сняты и будут сделаны заново после проверки корейской версии. Начать: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.vi.html).

Персонажи: Профессор, Ассистент (Хару), Исследователь Дрозофила, АбаБот, стажёр Сия (судья поединка), стажёр Моа (зрители, гид) и три нераскрытых силуэта X1–X3 (зрители). Текст: CC BY-NC 4.0. Имена, описания и рисунки персонажей принадлежат правообладателю Ahn Sangsun; использование без разрешения запрещено.

---

<a id="vi"></a>

# Bộ ba chuỗi thời gian — ARIMA và LSTM

Lookback 14 ngày và window 14 ngày có phải là một? Bảng điều khiển giải thích của phòng thí nghiệm gồm 3 phần, 21 trang.

Hiện chỉ có **bản tiếng Hàn**. Ngày 2026-11-11 bộ bài đã được viết lại toàn bộ theo kỹ năng phòng thí nghiệm mới nhất; các bản dịch cũ đã được gỡ xuống và sẽ được làm lại sau khi bản tiếng Hàn được duyệt. Bắt đầu: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.vi.html).

Nhân vật: Giáo sư, Trợ lý (Haru), Nhà nghiên cứu Ruồi giấm, AbaBot, thực tập sinh Sia (trọng tài cuộc đấu), thực tập sinh Moa (khán đài, hướng dẫn) và ba bóng đen chưa công bố X1–X3 (khán giả). Văn bản: CC BY-NC 4.0. Tên, thiết lập và hình vẽ các nhân vật thuộc quyền tác giả của Ahn Sangsun; không được sử dụng khi chưa được phép.

---

<a id="vi"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

![Bìa bộ ba chuỗi thời gian](assets/img/cover_index.webp)

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Bộ ba chuỗi thời gian — ARIMA và LSTM

Lookback 14 ngày và cửa sổ 14 ngày có phải là một? Trên cùng một cửa sổ, ARIMA tìm trung bình có trọng số còn LSTM tìm cách kết hợp. Từ việc chọn xem bao nhiêu ngày quay lại, qua trạng thái ẩn, không gian chiều cao, cho đến cái nghịch lý của cái tên "thần kinh", đây là bảng điều khiển giải thích của phòng nghiên cứu theo 21 trang Phần 3.

- Trang web: https://adminmrobo.github.io/timeseries-trilogy/00_answers.vi.html
- Mục lục: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.vi.html) · Đáp án quiz: [00_answers.html](https://adminmrobo.github.io/timeseries-trilogy/00_answers.vi.html)
- Bài viết · Ahn Sangsun (Giám đốc điều hành M-Robo) · Có sự hỗ trợ của AI

## Ngôn ngữ

Hiện chỉ có **bản tiếng Hàn**. Ngày 2026-11-11, khi viết lại toàn bộ theo kỹ năng mới nhất của phòng nghiên cứu, các bản ngoại ngữ cũ (tiếng Anh, Trung, Nhật, Uzbek, Nga, Việt) đã được gỡ xuống; sẽ làm lại khi bản tiếng Hàn được duyệt xong.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `00_index.html` | [Xem ngay](https://adminmrobo.github.io/timeseries-trilogy/00_index.html) |
<!-- /i18n:langtable -->

## Sẽ học được gì

| Phần | Chủ đề | Trang | Kết quả trận đấu (MAE kiểm định, vạn won) |
|---|---|---|---|
| Phần 1 | Cần quay lại bao nhiêu ngày — lookback·cửa sổ, chia huấn luyện·kiểm định·kiểm tra, AR(14) từng bước, một lần vs trượt dần, ba tuyển thủ 7·14·30, số mẫu huấn luyện | 1-1 ~ 1-7 | AR(14) 3,16 vs AR(30) 2,74 → AbaBot thắng |
| Phần 2 | Cùng một cửa sổ, khác cách nghĩ — kiểu máy tính vs kiểu đọc hiểu, cổng LSTM, kết hợp có trọng số vs phi tuyến, mặt phẳng vs mặt cong, học biểu diễn, kỹ thuật đặc trưng | 2-1 ~ 2-7 | AR 2,89 vs LSTM 0,82 → AbaBot thắng |
| Phần 3 | Trạng thái ẩn, không gian cao chiều, và nghịch lý của cái tên "thần kinh" — HMM và LSTM, thủ thuật nhân, đường cơ sở trước, biểu đạt và thăm dò, quá khớp và tiết chế, connectome | 3-1 ~ 3-7 | AR 3,08 vs LSTM 2,97 → hòa (chênh lệch trong 5%) |

Ở cuối Phần 3, bài kiểm tra 50 ngày đã niêm phong sẽ được mở đúng một lần (LSTM 2,06, AR(30) 2,37). Phán quyết không thay đổi theo quy tắc đặt trước (tiêu chí kiểm định).

## Những gì có trong trang

- Mỗi trang: ghi chú hội thoại giữ lại lời thoại gốc, phép tính chạy trực tiếp trong trang (khớp AR, dự đoán trượt, LSTM·MLP nhỏ), bong bóng giải thích thuật ngữ, quiz kiểm tra (tổng 178 câu)
- Mỗi phần kết thúc bằng một trận đấu: thực tập sinh Sia cầm cờ trọng tài, thực tập sinh Moa và những người trên khán đài theo dõi
- Chỉ mục tri thức: 799 khái niệm, 1.126 quan hệ (tổng 21 trang) · Gói bản thể học·thư mục: JSON-LD, Turtle, CSV, CSL-JSON, BibTeX, RIS
- Mỗi phần có mã Python (numpy·statsmodels·PyTorch) — tái tạo đúng các con số trên trang
- Dữ liệu chuỗi doanh thu là mô hình minh họa, không phải dữ liệu thực.

## Nhân vật

| Tên | Vai trò |
|---|---|
| Tiến sĩ | Giải thích và phán quyết. Phán quyết theo con số |
| Trợ lý (Haru) | Tiến hành thí nghiệm và công bố số liệu. Không phán quyết |
| Nhà nghiên cứu Ruồi giấm | Bên hoài nghi. Luôn xem đường cơ sở và kiểm định trước |
| AbaBot | Bên tự tin. Đặt cược vào con số cao |
| Thực tập sinh Sia | Trọng tài trận đấu. Cầm cờ ra hiệu bắt đầu và xác nhận phán quyết |
| Thực tập sinh Moa | Cổ vũ và hướng dẫn trên khán đài. Sau trận mời trà |
| Bí mật X1·X2·X3 | Ai đó trên khán đài (bóng đen). Phải bấm nút "Xem thành viên bí mật" ở mục lục mới thấy |

## Cấu trúc tệp

| Tệp | Nội dung |
|---|---|
| `index.html` | Trang đầu (chuyển sang mục lục) |
| `00_index.html` | Mục lục, danh sách chuỗi doanh thu, quy tắc trận đấu, bộ công cụ giảng viên, nhân vật |
| `00_answers.html` | Đáp án quiz 178 câu (bản in) |
| `1_1_…html` ~ `3_7_…html` | Nội dung chính 21 trang (tệp đơn chứa toàn bộ hình ảnh) |
| `cover_manifest.json` | Bìa·gói ontology·danh sách trạng thái dịch (cho bảng trạng thái) |
| `docs/` | Đặc tả hình ảnh từng trang, chỉ dẫn bìa (`COVER_PROMPTS_timeseries.md`), chỉ dẫn đầu mục lục và ảnh thu nhỏ (`THUMB_PROMPTS_timeseries.md`), mục đăng ký chỉ mục tri thức |
| `assets/img/` | 4 ảnh bìa (mục lục, Phần 1~3, WebP 1600·960), nền đầu mục lục, 21 ảnh thu nhỏ, ảnh xem trước chia sẻ, bản PNG gốc trong `src/` |

Hình ảnh được tạo bằng Genspark (2026-11-11).

## Tài liệu tham khảo

1. Box & Jenkins (1970), Time Series Analysis: Forecasting and Control
2. Hyndman & Athanasopoulos (2021), Forecasting: Principles and Practice (3rd ed.)
3. Hochreiter & Schmidhuber (1997), Long Short-Term Memory, Neural Computation
4. Gers, Schmidhuber & Cummins (2000), Learning to Forget: Continual Prediction with LSTM, Neural Computation
5. Rabiner (1989), A Tutorial on Hidden Markov Models and Selected Applications in Speech Recognition, Proceedings of the IEEE
6. Cortes & Vapnik (1995), Support-Vector Networks, Machine Learning
7. Aizerman, Braverman & Rozonoer (1964), Theoretical Foundations of the Potential Function Method in Pattern Recognition Learning
8. Rumelhart, Hinton & Williams (1986), Learning Representations by Back-Propagating Errors, Nature
9. Makridakis, Spiliotis & Assimakopoulos (2018), The M4 Competition: Results, Findings, Conclusion and Way Forward, IJF
10. Makridakis, Spiliotis & Assimakopoulos (2020), The M4 Competition: 100,000 Time Series and 61 Forecasting Methods, IJF
11. Smyl et al. (2018), M4 Forecasting Competition: Introducing a New Hybrid ES-RNN Model, Uber Engineering Blog
12. Dorkenwald et al. (2024), Neuronal Wiring Diagram of an Adult Brain, Nature
13. Balasubramanian (2021), Brain Power, PNAS

## Giấy phép

- Bài viết: [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/deed.vi)
- Nhân vật (Tiến sĩ · Trợ lý Haru · Nhà nghiên cứu Ruồi giấm · AbaBot · Thực tập sinh Sia · Thực tập sinh Moa · Bí mật X1~X3) thuộc quyền của tác giả Ahn Sangsun về tên gọi, thiết lập và hình vẽ; không được sử dụng khi chưa có sự cho phép.

## Công cụ đã dùng

- Bảng điều khiển giải thích: [ahnboat_lab_explainer](https://github.com/adminmrobo/ahnboat_lab_explainer) (ai-lab-explainer, bộ nhân vật 1.4)
- Hình nhân vật: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (86d04ac)

---

<a id="en"></a>

# Time-Series Trilogy — ARIMA and LSTM

Is a 14-day lookback the same thing as a 14-day window? A lab explainer dashboard in 3 parts and 21 pages, from how many days to look back to hidden states, higher dimensions and the irony of the name "neural".

Only the **Korean edition** is available right now. The series was fully rewritten on 2026-11-11 with the latest lab skill; the earlier translated editions were taken down and will be rebuilt after the Korean edition is reviewed. Start here: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.vi.html).

Characters: Professor, Assistant (Haru), Fruit Fly Researcher, AbaBot, intern Sia (duel referee), intern Moa (audience, guide) and three unrevealed silhouettes X1–X3 (audience). Text: CC BY-NC 4.0. Character names, settings and artwork © Ahn Sangsun; not to be used without permission.

---

<a id="zh"></a>

# 时间序列三部曲 — ARIMA 与 LSTM

回看 14 天的 lookback 和 14 天的 window 是一回事吗？这是一套分 3 部、共 21 页的研究室讲解仪表板。

目前只有**韩语版**。本系列已于 2026-11-11 用最新的研究室技能全面重写，原有外语版已下架，韩语版审阅完成后会重新制作。入口：[00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.vi.html)。

登场人物：博士、助手（Haru）、果蝇研究员、算盘宝、实习生 西娅（对决裁判）、实习生 茉雅（观众席·引导），以及未公开的剪影 X1~X3（观众）。文字：CC BY-NC 4.0。角色名称、设定和图画的著作权属于 Ahn Sangsun，未经许可不得使用。

---

<a id="ja"></a>

# 時系列三部作 — ARIMA と LSTM

14日の lookback と 14日の window は同じものでしょうか。3部21ページでたどる研究室の解説ダッシュボードです。

現在は**韓国語版のみ**です。2026-11-11 に最新の研究室スキルで全面的に書き直し、以前の外国語版は取り下げました。韓国語版の確認が終わってから作り直します。入口：[00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.vi.html)。

登場人物：博士、助手（Haru）、ショウジョウバエ研究員、アバボット、インターンのシア（対決の審判）、インターンのモア（観客席・案内）、未公開のシルエット X1〜X3（観客）。文章：CC BY-NC 4.0。キャラクターの名前・設定・絵の著作権は Ahn Sangsun にあり、許可なく使うことはできません。

---

<a id="uz"></a>

# Vaqt qatorlari trilogiyasi — ARIMA va LSTM

14 kunlik lookback bilan 14 kunlik window bir narsami? 3 qism, 21 sahifadan iborat laboratoriya tushuntirish paneli.

Hozircha faqat **koreyscha nusxa** mavjud. Seriya 2026-11-11 da eng yangi laboratoriya koʻnikmasi bilan toʻliq qayta yozildi; avvalgi tarjimalar olib tashlandi va koreyscha nusxa koʻrib chiqilgach qayta tayyorlanadi. Boshlash: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.vi.html).

Qahramonlar: Professor, Yordamchi (Haru), Meva pashshasi tadqiqotchi, AbaBot, stajyor Sia (bellashuv hakami), stajyor Moa (tomoshabinlar, yoʻl koʻrsatuvchi) va oshkor qilinmagan uchta siluet X1–X3 (tomoshabinlar). Matn: CC BY-NC 4.0. Qahramonlar nomlari, tavsiflari va rasmlariga mualliflik huquqi Ahn Sangsunga tegishli; ruxsatsiz foydalanish mumkin emas.

---

<a id="ru"></a>

# Трилогия о временных рядах — ARIMA и LSTM

Ретроспектива (lookback) в 14 дней и окно (window) в 14 дней — это одно и то же? Учебная панель лаборатории из 3 частей и 21 страницы.

Сейчас доступна только **корейская версия**. 2026-11-11 серия полностью переписана по новейшему навыку лаборатории; прежние переводы сняты и будут сделаны заново после проверки корейской версии. Начать: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.vi.html).

Персонажи: Профессор, Ассистент (Хару), Исследователь Дрозофила, АбаБот, стажёр Сия (судья поединка), стажёр Моа (зрители, гид) и три нераскрытых силуэта X1–X3 (зрители). Текст: CC BY-NC 4.0. Имена, описания и рисунки персонажей принадлежат правообладателю Ahn Sangsun; использование без разрешения запрещено.

---

<a id="vi"></a>

# Bộ ba chuỗi thời gian — ARIMA và LSTM

Lookback 14 ngày và window 14 ngày có phải là một? Bảng điều khiển giải thích của phòng thí nghiệm gồm 3 phần, 21 trang.

Hiện chỉ có **bản tiếng Hàn**. Ngày 2026-11-11 bộ bài đã được viết lại toàn bộ theo kỹ năng phòng thí nghiệm mới nhất; các bản dịch cũ đã được gỡ xuống và sẽ được làm lại sau khi bản tiếng Hàn được duyệt. Bắt đầu: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.vi.html).

Nhân vật: Giáo sư, Trợ lý (Haru), Nhà nghiên cứu Ruồi giấm, AbaBot, thực tập sinh Sia (trọng tài cuộc đấu), thực tập sinh Moa (khán đài, hướng dẫn) và ba bóng đen chưa công bố X1–X3 (khán giả). Văn bản: CC BY-NC 4.0. Tên, thiết lập và hình vẽ các nhân vật thuộc quyền tác giả của Ahn Sangsun; không được sử dụng khi chưa được phép.

---

<a id="en"></a>

![Time Series Trilogy cover](assets/img/cover_index.webp)

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Time Series Trilogy — ARIMA and LSTM

Is lookback 14 days the same as window 14 days? On the same window, ARIMA finds a weighted average while the LSTM finds combinations. Starting from how many past days to look back, through hidden states and high dimensions, to the irony of the name "neural," this is a lab explainer dashboard that follows the 21 pages of Part 3.

- Site: https://adminmrobo.github.io/timeseries-trilogy/00_answers.en.html
- Index: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.en.html) · Quiz answer key: [00_answers.html](https://adminmrobo.github.io/timeseries-trilogy/00_answers.en.html)
- Article · Ahn Sangsun (CEO, M-Robo Inc.) · Drafted with AI assistance

## Language

Only the **Korean edition** exists for now. With the latest lab skill of 2026-11-11 the whole series was rewritten, and the earlier foreign-language editions (English, Chinese, Japanese, Uzbek, Russian, Vietnamese) were taken down. They will be rebuilt after the Korean edition is reviewed.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `00_index.html` | [Open](https://adminmrobo.github.io/timeseries-trilogy/00_index.html) |
<!-- /i18n:langtable -->

## What you will learn

| Part | Topic | Pages | Showdown result (validation MAE, 10,000 won) |
|---|---|---|---|
| Part 1 | How many past days to look back — lookback and window, splitting train/validation/test, AR(14) one step at a time, all at once vs rolling, three contenders 7·14·30, training sample count | 1-1 ~ 1-7 | AR(14) 3.16 vs AR(30) 2.74 → AbaBot wins |
| Part 2 | Same window, different thinking — calculator vs reader, LSTM gates, weighted sum vs nonlinear combination, flat vs curved surface, representation learning, feature engineering | 2-1 ~ 2-7 | AR 2.89 vs LSTM 0.82 → AbaBot wins |
| Part 3 | Hidden states, high dimensions, and the irony of "neural" — HMM and LSTM, the kernel trick, baseline first, expressiveness and search, overfitting and restraint, connectome | 3-1 ~ 3-7 | AR 3.08 vs LSTM 2.97 → tie (gap within 5%) |

At the end of Part 3 the sealed 50-day test is opened once (LSTM 2.06, AR(30) 2.37). The verdict is not changed from the pre-set rule (validation criterion).

## What the pages contain

- Each page: conversation notes that keep the original dialogue, calculations you run right on the page (AR fitting, rolling forecast, small LSTM and MLP), term callouts, check quizzes (178 questions in total)
- Each part ends with a showdown: Intern Sia holds the referee flag, Intern Moa and some people in the gallery watch
- Knowledge index: 799 concepts, 1,126 relations (21 pages total) · Ontology & bibliography package: JSON-LD, Turtle, CSV, CSL-JSON, BibTeX, RIS
- Python code for each part (numpy · statsmodels · PyTorch) — rebuilds the numbers on the pages as they are
- The sales-record data is a model made for explanation and is not real data.

## Characters

| Name | Role |
|---|---|
| Doctor | Explanation and verdicts. Verdicts follow the numbers |
| Assistant (Haru) | Runs the experiments and announces numbers. Does not judge |
| Fruit Fly Researcher | The skeptic. Looks at baselines and validation first |
| AbaBot | The confident one. Bets on high numbers |
| Intern Sia | Showdown referee. Gives the start signal and raises the verdict flag |
| Intern Moa | Gallery cheers and guidance. Offers tea when the showdown ends |
| Secret X1·X2·X3 | Someone in the gallery (silhouette). Appears after pressing the "View secret family" button on the index |

## File layout

| Files | Content |
|---|---|
| `index.html` | Front page (moves to the index) |
| `00_index.html` | Index, sales-record list, showdown rules, lecturer kit, characters |
| `00_answers.html` | Quiz answers with explanations for all 178 questions (for printing) |
| `1_1_…html` ~ `3_7_…html` | Main text, 21 pages (single file with all figures) |
| `cover_manifest.json` | Cover, ontology, translation status list (for the status board) |
| `docs/` | Per-page image specs, cover prompts (`COVER_PROMPTS_timeseries.md`), index head and thumbnail prompts (`THUMB_PROMPTS_timeseries.md`), knowledge-index entries |
| `assets/img/` | Four covers (index, Parts 1–3; 1600·960 WebP), index head background, 21 thumbnails, share preview, and the original PNGs in `src/` |

Images were made with Genspark (2026-11-11).

## References

1. Box & Jenkins (1970), Time Series Analysis: Forecasting and Control
2. Hyndman & Athanasopoulos (2021), Forecasting: Principles and Practice (3rd ed.)
3. Hochreiter & Schmidhuber (1997), Long Short-Term Memory, Neural Computation
4. Gers, Schmidhuber & Cummins (2000), Learning to Forget: Continual Prediction with LSTM, Neural Computation
5. Rabiner (1989), A Tutorial on Hidden Markov Models and Selected Applications in Speech Recognition, Proceedings of the IEEE
6. Cortes & Vapnik (1995), Support-Vector Networks, Machine Learning
7. Aizerman, Braverman & Rozonoer (1964), Theoretical Foundations of the Potential Function Method in Pattern Recognition Learning
8. Rumelhart, Hinton & Williams (1986), Learning Representations by Back-Propagating Errors, Nature
9. Makridakis, Spiliotis & Assimakopoulos (2018), The M4 Competition: Results, Findings, Conclusion and Way Forward, IJF
10. Makridakis, Spiliotis & Assimakopoulos (2020), The M4 Competition: 100,000 Time Series and 61 Forecasting Methods, IJF
11. Smyl et al. (2018), M4 Forecasting Competition: Introducing a New Hybrid ES-RNN Model, Uber Engineering Blog
12. Dorkenwald et al. (2024), Neuronal Wiring Diagram of an Adult Brain, Nature
13. Balasubramanian (2021), Brain Power, PNAS

## License

- Text: [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/deed.vi)
- The names, settings, and artwork of the characters (Doctor · Assistant Haru · Fruit Fly Researcher · AbaBot · Intern Sia · Intern Moa · Secret X1–X3) belong to the author, Ahn Sangsun, and may not be used without permission.

## Tools used

- Explainer dashboard: [ahnboat_lab_explainer](https://github.com/adminmrobo/ahnboat_lab_explainer) (ai-lab-explainer, character pack 1.4)
- Character art: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (86d04ac)

---

<a id="en"></a>

# Time-Series Trilogy — ARIMA and LSTM

Is a 14-day lookback the same thing as a 14-day window? A lab explainer dashboard in 3 parts and 21 pages, from how many days to look back to hidden states, higher dimensions and the irony of the name "neural".

Only the **Korean edition** is available right now. The series was fully rewritten on 2026-11-11 with the latest lab skill; the earlier translated editions were taken down and will be rebuilt after the Korean edition is reviewed. Start here: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.en.html).

Characters: Professor, Assistant (Haru), Fruit Fly Researcher, AbaBot, intern Sia (duel referee), intern Moa (audience, guide) and three unrevealed silhouettes X1–X3 (audience). Text: CC BY-NC 4.0. Character names, settings and artwork © Ahn Sangsun; not to be used without permission.

---

<a id="zh"></a>

# 时间序列三部曲 — ARIMA 与 LSTM

回看 14 天的 lookback 和 14 天的 window 是一回事吗？这是一套分 3 部、共 21 页的研究室讲解仪表板。

目前只有**韩语版**。本系列已于 2026-11-11 用最新的研究室技能全面重写，原有外语版已下架，韩语版审阅完成后会重新制作。入口：[00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.en.html)。

登场人物：博士、助手（Haru）、果蝇研究员、算盘宝、实习生 西娅（对决裁判）、实习生 茉雅（观众席·引导），以及未公开的剪影 X1~X3（观众）。文字：CC BY-NC 4.0。角色名称、设定和图画的著作权属于 Ahn Sangsun，未经许可不得使用。

---

<a id="ja"></a>

# 時系列三部作 — ARIMA と LSTM

14日の lookback と 14日の window は同じものでしょうか。3部21ページでたどる研究室の解説ダッシュボードです。

現在は**韓国語版のみ**です。2026-11-11 に最新の研究室スキルで全面的に書き直し、以前の外国語版は取り下げました。韓国語版の確認が終わってから作り直します。入口：[00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.en.html)。

登場人物：博士、助手（Haru）、ショウジョウバエ研究員、アバボット、インターンのシア（対決の審判）、インターンのモア（観客席・案内）、未公開のシルエット X1〜X3（観客）。文章：CC BY-NC 4.0。キャラクターの名前・設定・絵の著作権は Ahn Sangsun にあり、許可なく使うことはできません。

---

<a id="uz"></a>

# Vaqt qatorlari trilogiyasi — ARIMA va LSTM

14 kunlik lookback bilan 14 kunlik window bir narsami? 3 qism, 21 sahifadan iborat laboratoriya tushuntirish paneli.

Hozircha faqat **koreyscha nusxa** mavjud. Seriya 2026-11-11 da eng yangi laboratoriya koʻnikmasi bilan toʻliq qayta yozildi; avvalgi tarjimalar olib tashlandi va koreyscha nusxa koʻrib chiqilgach qayta tayyorlanadi. Boshlash: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.en.html).

Qahramonlar: Professor, Yordamchi (Haru), Meva pashshasi tadqiqotchi, AbaBot, stajyor Sia (bellashuv hakami), stajyor Moa (tomoshabinlar, yoʻl koʻrsatuvchi) va oshkor qilinmagan uchta siluet X1–X3 (tomoshabinlar). Matn: CC BY-NC 4.0. Qahramonlar nomlari, tavsiflari va rasmlariga mualliflik huquqi Ahn Sangsunga tegishli; ruxsatsiz foydalanish mumkin emas.

---

<a id="ru"></a>

# Трилогия о временных рядах — ARIMA и LSTM

Ретроспектива (lookback) в 14 дней и окно (window) в 14 дней — это одно и то же? Учебная панель лаборатории из 3 частей и 21 страницы.

Сейчас доступна только **корейская версия**. 2026-11-11 серия полностью переписана по новейшему навыку лаборатории; прежние переводы сняты и будут сделаны заново после проверки корейской версии. Начать: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.en.html).

Персонажи: Профессор, Ассистент (Хару), Исследователь Дрозофила, АбаБот, стажёр Сия (судья поединка), стажёр Моа (зрители, гид) и три нераскрытых силуэта X1–X3 (зрители). Текст: CC BY-NC 4.0. Имена, описания и рисунки персонажей принадлежат правообладателю Ahn Sangsun; использование без разрешения запрещено.

---

<a id="vi"></a>

# Bộ ba chuỗi thời gian — ARIMA và LSTM

Lookback 14 ngày và window 14 ngày có phải là một? Bảng điều khiển giải thích của phòng thí nghiệm gồm 3 phần, 21 trang.

Hiện chỉ có **bản tiếng Hàn**. Ngày 2026-11-11 bộ bài đã được viết lại toàn bộ theo kỹ năng phòng thí nghiệm mới nhất; các bản dịch cũ đã được gỡ xuống và sẽ được làm lại sau khi bản tiếng Hàn được duyệt. Bắt đầu: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.en.html).

Nhân vật: Giáo sư, Trợ lý (Haru), Nhà nghiên cứu Ruồi giấm, AbaBot, thực tập sinh Sia (trọng tài cuộc đấu), thực tập sinh Moa (khán đài, hướng dẫn) và ba bóng đen chưa công bố X1–X3 (khán giả). Văn bản: CC BY-NC 4.0. Tên, thiết lập và hình vẽ các nhân vật thuộc quyền tác giả của Ahn Sangsun; không được sử dụng khi chưa được phép.

---

<a id="zh"></a>

![时间序列三部曲封面](assets/img/cover_index.webp)

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# 时间序列三部曲 —— ARIMA 与 LSTM

lookback 14 天和 window 14 天是同一回事吗？同一个窗口里，ARIMA 求加权平均，LSTM 寻找组合。从要回看多少天开始，一直讲到隐藏状态、高维，以及“神经”这个名字的讽刺，是一份 21 页第三部分的实验室解说仪表盘。

- 站点：https://adminmrobo.github.io/timeseries-trilogy/00_answers.zh.html
- 目录：[00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.zh.html) · 测验答案汇总：[00_answers.html](https://adminmrobo.github.io/timeseries-trilogy/00_answers.zh.html)
- 文 · 安尚善（M-Robo 公司 CEO）· AI 辅助制作

## 语言

目前**仅提供韩文版**。2026-11-11 用最新实验室技能全面重写，之前的外文版（英、中、日、乌兹别克、俄、越南）已下线，韩文版审阅完成后会重新制作。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `00_index.html` | [直接查看](https://adminmrobo.github.io/timeseries-trilogy/00_index.html) |
<!-- /i18n:langtable -->

## 将学到什么

| 部分 | 主题 | 页 | 对决结果（验证 MAE，万元） |
|---|---|---|---|
| 第 1 部分 | 要回看多少天 —— lookback·window、训练·验证·测试划分、AR(14) 逐步、一次性 vs 滚动、三位选手 7·14·30、训练样本数 | 1-1 ~ 1-7 | AR(14) 3.16 vs AR(30) 2.74 → 算盘宝胜 |
| 第 2 部分 | 同一个窗口，不同的想法 —— 计算器型 vs 阅读型、LSTM 门、加权和 vs 非线性组合、平坦的面 vs 弯曲的面、表示学习、特征工程 | 2-1 ~ 2-7 | AR 2.89 vs LSTM 0.82 → 算盘宝胜 |
| 第 3 部分 | 隐藏状态、高维，以及神经的讽刺 —— HMM 与 LSTM、核技巧、先设基线、表达力与探索、过拟合与节制、连接组 | 3-1 ~ 3-7 | AR 3.08 vs LSTM 2.97 → 平局（差距在 5% 以内） |

在第 3 部分结尾打开一次曾经封存的 50 天测试（LSTM 2.06，AR(30) 2.37）。判定不按结果改，仍遵循事先定好的规则（验证标准）。

## 页面包含的内容

- 每页：保留原始对话的对话笔记、页面内可直接运行的计算（AR 拟合、滚动预测、小型 LSTM·MLP）、术语气泡、确认测验（共 178 题）
- 每部分末页有对决：实习生西娅举着裁判旗，实习生茉雅和观众席上的人们观战
- 知识索引：概念799个，关系1,126条（21页合计） · 本体·文献包：JSON-LD, Turtle, CSV, CSL-JSON, BibTeX, RIS
- 每部分都有 Python 代码（numpy·statsmodels·PyTorch）——能原样重现页面上的数字
- 销售记录数据是为说明而制作的模拟数据，并非真实数据。

## 登场人物

| 名字 | 角色 |
|---|---|
| 博士 | 讲解与判定。判定以数字为准 |
| 助手（Haru） | 实验进行与公布数字。不做判定 |
| 果蝇研究员 | 持怀疑态度。先看基线和验证 |
| 算盘宝 | 充满自信。押注高分数 |
| 实习生西娅 | 对决裁判。发出开始信号与判定确认旗 |
| 实习生茉雅 | 观众席的应援与引导。对决结束后请大家喝茶 |
| 未公开 X1·X2·X3 | 观众席上的某人（剪影）。需点击目录中的“查看未公开家人”按钮才能看到 |

## 文件构成

| 文件 | 内容 |
|---|---|
| `index.html` | 首页（跳转到目录） |
| `00_index.html` | 目录、销售记录列表、对决规则、讲师套件、登场人物 |
| `00_answers.html` | 测验 178 题的答案与解析（打印版） |
| `1_1_…html` ~ `3_7_…html` | 正文 21 页（包含全部图片的单一文件） |
| `cover_manifest.json` | 封面·本体·翻译现状列表（用于现状看板） |
| `docs/` | 各页图片说明书、封面提示词（`COVER_PROMPTS_timeseries.md`）、目录头图与缩略图提示词（`THUMB_PROMPTS_timeseries.md`）、知识索引登记项 |
| `assets/img/` | 封面 4 张（目录·第 1~3 部分，1600·960 WebP）、目录头图背景、缩略图 21 张、分享预览图、`src/` 中保存的原始 PNG |

图片由 Genspark 生成（2026-11-11）。

## 参考文献

1. Box & Jenkins (1970), Time Series Analysis: Forecasting and Control
2. Hyndman & Athanasopoulos (2021), Forecasting: Principles and Practice (3rd ed.)
3. Hochreiter & Schmidhuber (1997), Long Short-Term Memory, Neural Computation
4. Gers, Schmidhuber & Cummins (2000), Learning to Forget: Continual Prediction with LSTM, Neural Computation
5. Rabiner (1989), A Tutorial on Hidden Markov Models and Selected Applications in Speech Recognition, Proceedings of the IEEE
6. Cortes & Vapnik (1995), Support-Vector Networks, Machine Learning
7. Aizerman, Braverman & Rozonoer (1964), Theoretical Foundations of the Potential Function Method in Pattern Recognition Learning
8. Rumelhart, Hinton & Williams (1986), Learning Representations by Back-Propagating Errors, Nature
9. Makridakis, Spiliotis & Assimakopoulos (2018), The M4 Competition: Results, Findings, Conclusion and Way Forward, IJF
10. Makridakis, Spiliotis & Assimakopoulos (2020), The M4 Competition: 100,000 Time Series and 61 Forecasting Methods, IJF
11. Smyl 等 (2018), M4 Forecasting Competition: Introducing a New Hybrid ES-RNN Model, Uber Engineering Blog
12. Dorkenwald 等 (2024), Neuronal Wiring Diagram of an Adult Brain, Nature
13. Balasubramanian (2021), Brain Power, PNAS

## 许可协议

- 文字：[CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/deed.vi)
- 角色（博士 · 助手 Haru · 果蝇研究员 · 算盘宝 · 实习生西娅 · 实习生茉雅 · 未公开 X1~X3）的名字、设定与插图版权归作者安尚善所有，未经许可不得使用。

## 制作工具

- 解说仪表盘：[ahnboat_lab_explainer](https://github.com/adminmrobo/ahnboat_lab_explainer)（ai-lab-explainer，角色包 1.4）
- 角色插图：[fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)（86d04ac）

---

<a id="en"></a>

# Time-Series Trilogy — ARIMA and LSTM

Is a 14-day lookback the same thing as a 14-day window? A lab explainer dashboard in 3 parts and 21 pages, from how many days to look back to hidden states, higher dimensions and the irony of the name "neural".

Only the **Korean edition** is available right now. The series was fully rewritten on 2026-11-11 with the latest lab skill; the earlier translated editions were taken down and will be rebuilt after the Korean edition is reviewed. Start here: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.zh.html).

Characters: Professor, Assistant (Haru), Fruit Fly Researcher, AbaBot, intern Sia (duel referee), intern Moa (audience, guide) and three unrevealed silhouettes X1–X3 (audience). Text: CC BY-NC 4.0. Character names, settings and artwork © Ahn Sangsun; not to be used without permission.

---

<a id="zh"></a>

# 时间序列三部曲 — ARIMA 与 LSTM

回看 14 天的 lookback 和 14 天的 window 是一回事吗？这是一套分 3 部、共 21 页的研究室讲解仪表板。

目前只有**韩语版**。本系列已于 2026-11-11 用最新的研究室技能全面重写，原有外语版已下架，韩语版审阅完成后会重新制作。入口：[00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.zh.html)。

登场人物：博士、助手（Haru）、果蝇研究员、算盘宝、实习生 西娅（对决裁判）、实习生 茉雅（观众席·引导），以及未公开的剪影 X1~X3（观众）。文字：CC BY-NC 4.0。角色名称、设定和图画的著作权属于 Ahn Sangsun，未经许可不得使用。

---

<a id="ja"></a>

# 時系列三部作 — ARIMA と LSTM

14日の lookback と 14日の window は同じものでしょうか。3部21ページでたどる研究室の解説ダッシュボードです。

現在は**韓国語版のみ**です。2026-11-11 に最新の研究室スキルで全面的に書き直し、以前の外国語版は取り下げました。韓国語版の確認が終わってから作り直します。入口：[00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.zh.html)。

登場人物：博士、助手（Haru）、ショウジョウバエ研究員、アバボット、インターンのシア（対決の審判）、インターンのモア（観客席・案内）、未公開のシルエット X1〜X3（観客）。文章：CC BY-NC 4.0。キャラクターの名前・設定・絵の著作権は Ahn Sangsun にあり、許可なく使うことはできません。

---

<a id="uz"></a>

# Vaqt qatorlari trilogiyasi — ARIMA va LSTM

14 kunlik lookback bilan 14 kunlik window bir narsami? 3 qism, 21 sahifadan iborat laboratoriya tushuntirish paneli.

Hozircha faqat **koreyscha nusxa** mavjud. Seriya 2026-11-11 da eng yangi laboratoriya koʻnikmasi bilan toʻliq qayta yozildi; avvalgi tarjimalar olib tashlandi va koreyscha nusxa koʻrib chiqilgach qayta tayyorlanadi. Boshlash: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.zh.html).

Qahramonlar: Professor, Yordamchi (Haru), Meva pashshasi tadqiqotchi, AbaBot, stajyor Sia (bellashuv hakami), stajyor Moa (tomoshabinlar, yoʻl koʻrsatuvchi) va oshkor qilinmagan uchta siluet X1–X3 (tomoshabinlar). Matn: CC BY-NC 4.0. Qahramonlar nomlari, tavsiflari va rasmlariga mualliflik huquqi Ahn Sangsunga tegishli; ruxsatsiz foydalanish mumkin emas.

---

<a id="ru"></a>

# Трилогия о временных рядах — ARIMA и LSTM

Ретроспектива (lookback) в 14 дней и окно (window) в 14 дней — это одно и то же? Учебная панель лаборатории из 3 частей и 21 страницы.

Сейчас доступна только **корейская версия**. 2026-11-11 серия полностью переписана по новейшему навыку лаборатории; прежние переводы сняты и будут сделаны заново после проверки корейской версии. Начать: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.zh.html).

Персонажи: Профессор, Ассистент (Хару), Исследователь Дрозофила, АбаБот, стажёр Сия (судья поединка), стажёр Моа (зрители, гид) и три нераскрытых силуэта X1–X3 (зрители). Текст: CC BY-NC 4.0. Имена, описания и рисунки персонажей принадлежат правообладателю Ahn Sangsun; использование без разрешения запрещено.

---

<a id="vi"></a>

# Bộ ba chuỗi thời gian — ARIMA và LSTM

Lookback 14 ngày và window 14 ngày có phải là một? Bảng điều khiển giải thích của phòng thí nghiệm gồm 3 phần, 21 trang.

Hiện chỉ có **bản tiếng Hàn**. Ngày 2026-11-11 bộ bài đã được viết lại toàn bộ theo kỹ năng phòng thí nghiệm mới nhất; các bản dịch cũ đã được gỡ xuống và sẽ được làm lại sau khi bản tiếng Hàn được duyệt. Bắt đầu: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.zh.html).

Nhân vật: Giáo sư, Trợ lý (Haru), Nhà nghiên cứu Ruồi giấm, AbaBot, thực tập sinh Sia (trọng tài cuộc đấu), thực tập sinh Moa (khán đài, hướng dẫn) và ba bóng đen chưa công bố X1–X3 (khán giả). Văn bản: CC BY-NC 4.0. Tên, thiết lập và hình vẽ các nhân vật thuộc quyền tác giả của Ahn Sangsun; không được sử dụng khi chưa được phép.

---

<a id="ja"></a>

![Time Series Trilogy cover](assets/img/cover_index.webp)

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# 時系列3部作 — ARIMAとLSTM

Is the lookback of 14 days the same as the window of 14 days? Looking at the same window, ARIMA finds a weighted average while the LSTM finds a combination. Starting from how many days to look back, through hidden states and high dimensions to the irony of the name “neural,” this is a lab-explainer dashboard that follows the 21 pages of Part 3.

- Site: https://adminmrobo.github.io/timeseries-trilogy/00_answers.ja.html
- Index: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.ja.html) · Quiz answer collection: [00_answers.html](https://adminmrobo.github.io/timeseries-trilogy/00_answers.ja.html)
- Written by Ahn Sangsun (M-Robo Inc. CEO) · Made with AI assistance

## Languages

Right now there is **only the Korean edition**. With the full rewrite using the latest lab skill on 2026-11-11, the earlier foreign-language editions (English, Chinese, Japanese, Uzbek, Russian, Vietnamese) were taken down, and they will be rebuilt once the Korean edition review is done.

<!-- i18n:langtable -->
| Languages | File name | Open directly |
|---|---|---|
| 한국어 | `00_index.html` | [Open directly](https://adminmrobo.github.io/timeseries-trilogy/00_index.html) |
<!-- /i18n:langtable -->

## What you will learn

| 部 | Topic | ページ | 対決結果（検証MAE、万ウォン） |
|---|---|---|---|
| 第1部 | How many days to look back — lookback and window, splitting training/validation/test, AR(14) one step at a time, all-at-once vs rolling, three contenders 7·14·30, number of training samples | 1-1 ~ 1-7 | AR(14) 3.16 vs AR(30) 2.74 → Abacus-bot wins |
| 第2部 | Same window, different thinking — calculator-type vs reader-type, LSTM gates, weighted sum vs nonlinear combination, flat surface vs curved surface, representation learning, feature engineering | 2-1 ~ 2-7 | AR 2.89 vs LSTM 0.82 → Abacus-bot wins |
| 第3部 | Hidden states, high dimensions, and the irony of “neural” — HMM and LSTM, kernel trick, baseline first, expressiveness and search, overfitting and restraint, connectome | 3-1 ~ 3-7 | AR 3.08 vs LSTM 2.97 → draw (gap within 5%) |

At the end of Part 3, the sealed 50-day test is opened once (LSTM 2.06, AR(30) 2.37). The verdict is not changed from the pre-set rule (validation basis).

## What the pages contain

- Each page: conversation notes that keep the original dialogue, calculations you can run right on the page (AR fitting, rolling forecast, small LSTM and MLP), term speech bubbles, check quizzes (178 questions in total)
- Each part ends with a match: intern Sia raises the referee flag, while intern Moa and someone in the audience watch
- 知識索引：概念799件、関係1,126件（21ページ合計）· オントロジー・書誌パッケージ：JSON-LD、Turtle、CSV、CSL-JSON、BibTeX、RIS
- Python code for each part (numpy · statsmodels · PyTorch) — recreates the page's numbers as-is
- The sales record data is a model made for explanation and is not real data.

## 登場人物

| 名前 | Role |
|---|---|
| Doctor | Explanation and verdicts. Verdicts follow the numbers |
| Assistant (Haru) | Runs experiments and announces numbers. Does not give verdicts |
| Fruit fly researcher | The skeptic. Checks the baseline and validation first |
| Abacus-bot | The confident one. Bets on high numbers |
| Intern Sia | Match referee. Start signal and verdict-check flag |
| Intern Moa | Audience cheering and guidance. Offers tea when the match ends |
| Unreleased X1·X2·X3 | Someone in the audience (silhouette). Appears after pressing the "View unreleased family" button on the index |

## File layout

| ファイル | 内容 |
|---|---|
| `index.html` | Front page (moves to index) |
| `00_index.html` | Index, sales record list, match rules, instructor kit, characters |
| `00_answers.html` | Quiz 178 questions with answers and explanations (for printing) |
| `1_1_…html` ~ `3_7_…html` | Main text 21 pages (single file with all figures) |
| `cover_manifest.json` | Cover, ontology, translation status list (for the status board) |
| `docs/` | Per-page image specs, cover prompts (`COVER_PROMPTS_timeseries.md`), index head and thumbnail prompts (`THUMB_PROMPTS_timeseries.md`), knowledge index entries |
| `assets/img/` | 4 covers (index, Parts 1–3, 1600·960 WebP), index head background, 21 thumbnails, share preview, original PNGs received in `src/` |

Figures were made with Genspark (2026-11-11).

## References

1. Box & Jenkins (1970), Time Series Analysis: Forecasting and Control
2. Hyndman & Athanasopoulos (2021), Forecasting: Principles and Practice (3rd ed.)
3. Hochreiter & Schmidhuber (1997), Long Short-Term Memory, Neural Computation
4. Gers, Schmidhuber & Cummins (2000), Learning to Forget: Continual Prediction with LSTM, Neural Computation
5. Rabiner (1989), A Tutorial on Hidden Markov Models and Selected Applications in Speech Recognition, Proceedings of the IEEE
6. Cortes & Vapnik (1995), Support-Vector Networks, Machine Learning
7. Aizerman, Braverman & Rozonoer (1964), Theoretical Foundations of the Potential Function Method in Pattern Recognition Learning
8. Rumelhart, Hinton & Williams (1986), Learning Representations by Back-Propagating Errors, Nature
9. Makridakis, Spiliotis & Assimakopoulos (2018), The M4 Competition: Results, Findings, Conclusion and Way Forward, IJF
10. Makridakis, Spiliotis & Assimakopoulos (2020), The M4 Competition: 100,000 Time Series and 61 Forecasting Methods, IJF
11. Smyl et al. (2018), M4 Forecasting Competition: Introducing a New Hybrid ES-RNN Model, Uber Engineering Blog
12. Dorkenwald et al. (2024), Neuronal Wiring Diagram of an Adult Brain, Nature
13. Balasubramanian (2021), Brain Power, PNAS

## License

- Text: [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/deed.vi)
- The characters (Doctor · Assistant Haru · Fruit fly researcher · Abacus-bot · Intern Sia · Intern Moa · Unreleased X1–X3) — their names, settings, and art are owned by the rights holder Ahn Sangsun and may not be used without permission.

## Tools used

- Explainer dashboard: [ahnboat_lab_explainer](https://github.com/adminmrobo/ahnboat_lab_explainer) (ai-lab-explainer, character pack 1.4)
- Character art: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (86d04ac)

---

<a id="en"></a>

# Time-Series Trilogy — ARIMA and LSTM

Is a 14-day lookback the same thing as a 14-day window? A lab explainer dashboard in 3 parts and 21 pages, from how many days to look back to hidden states, higher dimensions and the irony of the name "neural".

Only the **Korean edition** is available right now. The series was fully rewritten on 2026-11-11 with the latest lab skill; the earlier translated editions were taken down and will be rebuilt after the Korean edition is reviewed. Start here: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.ja.html).

Characters: Professor, Assistant (Haru), Fruit Fly Researcher, AbaBot, intern Sia (duel referee), intern Moa (audience, guide) and three unrevealed silhouettes X1–X3 (audience). Text: CC BY-NC 4.0. Character names, settings and artwork © Ahn Sangsun; not to be used without permission.

---

<a id="zh"></a>

# 时间序列三部曲 — ARIMA 与 LSTM

回看 14 天的 lookback 和 14 天的 window 是一回事吗？这是一套分 3 部、共 21 页的研究室讲解仪表板。

目前只有**韩语版**。本系列已于 2026-11-11 用最新的研究室技能全面重写，原有外语版已下架，韩语版审阅完成后会重新制作。入口：[00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.ja.html)。

登场人物：博士、助手（Haru）、果蝇研究员、算盘宝、实习生 西娅（对决裁判）、实习生 茉雅（观众席·引导），以及未公开的剪影 X1~X3（观众）。文字：CC BY-NC 4.0。角色名称、设定和图画的著作权属于 Ahn Sangsun，未经许可不得使用。

---

<a id="ja"></a>

# 時系列三部作 — ARIMA と LSTM

14日の lookback と 14日の window は同じものでしょうか。3部21ページでたどる研究室の解説ダッシュボードです。

現在は**韓国語版のみ**です。2026-11-11 に最新の研究室スキルで全面的に書き直し、以前の外国語版は取り下げました。韓国語版の確認が終わってから作り直します。入口：[00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.ja.html)。

登場人物：博士、助手（Haru）、ショウジョウバエ研究員、アバボット、インターンのシア（対決の審判）、インターンのモア（観客席・案内）、未公開のシルエット X1〜X3（観客）。文章：CC BY-NC 4.0。キャラクターの名前・設定・絵の著作権は Ahn Sangsun にあり、許可なく使うことはできません。

---

<a id="uz"></a>

# Vaqt qatorlari trilogiyasi — ARIMA va LSTM

14 kunlik lookback bilan 14 kunlik window bir narsami? 3 qism, 21 sahifadan iborat laboratoriya tushuntirish paneli.

Hozircha faqat **koreyscha nusxa** mavjud. Seriya 2026-11-11 da eng yangi laboratoriya koʻnikmasi bilan toʻliq qayta yozildi; avvalgi tarjimalar olib tashlandi va koreyscha nusxa koʻrib chiqilgach qayta tayyorlanadi. Boshlash: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.ja.html).

Qahramonlar: Professor, Yordamchi (Haru), Meva pashshasi tadqiqotchi, AbaBot, stajyor Sia (bellashuv hakami), stajyor Moa (tomoshabinlar, yoʻl koʻrsatuvchi) va oshkor qilinmagan uchta siluet X1–X3 (tomoshabinlar). Matn: CC BY-NC 4.0. Qahramonlar nomlari, tavsiflari va rasmlariga mualliflik huquqi Ahn Sangsunga tegishli; ruxsatsiz foydalanish mumkin emas.

---

<a id="ru"></a>

# Трилогия о временных рядах — ARIMA и LSTM

Ретроспектива (lookback) в 14 дней и окно (window) в 14 дней — это одно и то же? Учебная панель лаборатории из 3 частей и 21 страницы.

Сейчас доступна только **корейская версия**. 2026-11-11 серия полностью переписана по новейшему навыку лаборатории; прежние переводы сняты и будут сделаны заново после проверки корейской версии. Начать: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.ja.html).

Персонажи: Профессор, Ассистент (Хару), Исследователь Дрозофила, АбаБот, стажёр Сия (судья поединка), стажёр Моа (зрители, гид) и три нераскрытых силуэта X1–X3 (зрители). Текст: CC BY-NC 4.0. Имена, описания и рисунки персонажей принадлежат правообладателю Ahn Sangsun; использование без разрешения запрещено.

---

<a id="vi"></a>

# Bộ ba chuỗi thời gian — ARIMA và LSTM

Lookback 14 ngày và window 14 ngày có phải là một? Bảng điều khiển giải thích của phòng thí nghiệm gồm 3 phần, 21 trang.

Hiện chỉ có **bản tiếng Hàn**. Ngày 2026-11-11 bộ bài đã được viết lại toàn bộ theo kỹ năng phòng thí nghiệm mới nhất; các bản dịch cũ đã được gỡ xuống và sẽ được làm lại sau khi bản tiếng Hàn được duyệt. Bắt đầu: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.ja.html).

Nhân vật: Giáo sư, Trợ lý (Haru), Nhà nghiên cứu Ruồi giấm, AbaBot, thực tập sinh Sia (trọng tài cuộc đấu), thực tập sinh Moa (khán đài, hướng dẫn) và ba bóng đen chưa công bố X1–X3 (khán giả). Văn bản: CC BY-NC 4.0. Tên, thiết lập và hình vẽ các nhân vật thuộc quyền tác giả của Ahn Sangsun; không được sử dụng khi chưa được phép.

---

<a id="uz"></a>

![Vaqt qatorlari trilogiyasi muqovasi](assets/img/cover_index.webp)

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Vaqt qatorlari uch qismlik seriyasi — ARIMA va LSTM

Lookback 14 kun va window 14 kun bir narsami? Bir xil derazaga qarab ham ARIMA vaznli o‘rtacha, LSTM esa birikmani qidiradi. Necha kunga qaralishidan boshlab yashirin holat, yuqori o‘lcham va “neyron” nomining kinoyasigacha 3-qismning 21 sahifasi bo‘ylab boradigan laboratoriya sharhi boshqaruv paneli.

- Sayt: https://adminmrobo.github.io/timeseries-trilogy/00_answers.uz.html
- Mundarija: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.uz.html) · Testlar javoblari to‘plami: [00_answers.html](https://adminmrobo.github.io/timeseries-trilogy/00_answers.uz.html)
- Muallif · Ahn Sangsun (M-Robo kompaniyasi rahbari) · AI yordamida tayyorlangan

## Tillar

Hozir faqat **koreyscha nashr** mavjud. 2026-11-11 dagi so‘nggi laboratoriya mahorati bo‘yicha to‘liq qayta yozilganda oldingi xorijiy nashrlar (ingliz, xitoy, yapon, oʻzbek, rus, vyetnam tillari) olib tashlandi, koreyscha nashr tekshiruvdan o‘tgach qayta tayyorlanadi.

<!-- i18n:langtable -->
| Tillar | Fayl nomi | Ochish |
|---|---|---|
| 한국어 | `00_index.html` | [Ochish](https://adminmrobo.github.io/timeseries-trilogy/00_index.html) |
<!-- /i18n:langtable -->

## Nimalarni o‘rganasiz

| qism | Mavzu | Sahifa | Bellashuv natijasi (tekshiruv MAE, ming so‘m) |
|---|---|---|---|
| 1-qism | Necha kunga qarash — lookback·window, o‘qitish·tekshiruv·test bo‘lish, AR(14) qadam-baqadam, bir zumda vs siljib, uchta nomzod 7·14·30, o‘qitish namunalari soni | 1-1 ~ 1-7 | AR(14) 3.16 vs AR(30) 2.74 → AbaBot gʻolib |
| 2-qism | Bir xil deraza, boshqa g‘oya — hisoblagich turi vs o‘qish turi, LSTM eshiklari, vaznli yig‘indi vs chiziqsiz birikma, tekis yuza vs egilgan yuza, ifodalovchi o‘rganish, xususiyat muhandisligi | 2-1 ~ 2-7 | AR 2.89 vs LSTM 0.82 → AbaBot gʻolib |
| 3-qism | Yashirin holat, yuqori o‘lcham va “neyron” nomining kinoyasi — HMM va LSTM, yadro hiylasi, avval asosiy chiziq, ifodalilik va qidiruv, haddan tashqari moslashish va cheklash, konnektom | 3-1 ~ 3-7 | AR 3.08 vs LSTM 2.97 → durang (farq 5% ichida) |

3-qism oxirida yashirgan 50 kunlik testni bir marta ochamiz (LSTM 2.06, AR(30) 2.37). Hukm oldindan belgilangan qoida (tekshiruv mezoni) bo‘yicha o‘zgartirilmaydi.

## Sahifada nimalar bor

- Har sahifada: asl suhbatni saqlagan suhbat daftari, sahifaning o‘zida ishga tushiriladigan hisoblar (AR moslash, siljuvchi bashorat, kichik LSTM va MLP), atamalar pufakchalari, tekshiruv testlari (jami 178 savol)
- Har qismning oxirgi sahifasida bellashuv: stajyor Sia hakam bayrog‘ini ko‘taradi, stajyor Moa va tomoshabinlardan ba’zilari kuzatadi
- Bilimlar indeksi: 799 ta tushuncha, 1,126 ta munosabat (21 sahifa jami) · Ontologiya va bibliografiya to‘plami: JSON-LD, Turtle, CSV, CSL-JSON, BibTeX, RIS
- Har qismda Python kodi (numpy·statsmodels·PyTorch) — sahifadagi raqamlarni aynan qayta hosil qiladi
- Savdo yozuvi maʼlumotlari tushuntirish uchun yaratilgan model bo‘lib, haqiqiy maʼlumot emas.

## Qahramonlar

| Nomi | Vazifasi |
|---|---|
| Doktor | Tushuntirish va hukm. Hukm raqamlar bo‘yicha chiqariladi |
| Yordamchi (Haru) | Tajriba jarayoni va raqamlarni e’lon qilish. Hukm chiqarmaydi |
| Meva pashshasi tadqiqotchisi | Shubhalanuvchi tomon. Avval asosiy chiziq va tekshiruvga qaraydi |
| AbaBot | Ishonuvchi tomon. Yuqori raqamga tikadi |
| Stajyor Sia | Bellashuv hakami. Start signali va hukm tasdiqlash bayrog‘i |
| Stajyor Moa | Tomoshabinlar uchun qo‘llab-quvvatlash va yo‘riqnoma. Bellashuv tugagach choy taklif qiladi |
| Sir X1·X2·X3 | Tomoshabinlardan kimdir (siluet). Mundarijadagi “Sir do‘stlarni ko‘rish” tugmasini bosganda ko‘rinadi |

## Fayllar tarkibi

| Fayllar | Mazmun |
|---|---|
| `index.html` | Bosh sahifa (mundarijaga o‘tadi) |
| `00_index.html` | Mundarija, savdo yozuvlari ro‘yxati, bellashuv qoidalari, ma’ruzachi to‘plami, qahramonlar |
| `00_answers.html` | 178 test savolining javoblari va izohlari (bosma uchun) |
| `1_1_…html` ~ `3_7_…html` | 21 sahifali asosiy matn (barcha rasmlar bitta faylda) |
| `cover_manifest.json` | Muqova, ontologiya va tarjima holati ro‘yxati (holat paneli uchun) |
| `docs/` | Sahifalar bo‘yicha tasvir spetsifikatsiyasi, muqova ko‘rsatmalari (`COVER_PROMPTS_timeseries.md`), mundarija sarlavhasi va miniatyura ko‘rsatmalari (`THUMB_PROMPTS_timeseries.md`), bilimlar indeksiga kiritilganlar |
| `assets/img/` | 4 ta muqova rasmi (mundarija, 1-3 qismlar, 1600·960 WebP), mundarija sarlavha foni, 21 ta miniatyura, ulashish oldindan ko‘rinishi, `src/` ichidagi asl PNG fayllar |

Rasmlar Genspark yordamida yaratilgan (2026-11-11).

## Adabiyotlar

1. Box & Jenkins (1970), Time Series Analysis: Forecasting and Control
2. Hyndman & Athanasopoulos (2021), Forecasting: Principles and Practice (3rd ed.)
3. Hochreiter & Schmidhuber (1997), Long Short-Term Memory, Neural Computation
4. Gers, Schmidhuber & Cummins (2000), Learning to Forget: Continual Prediction with LSTM, Neural Computation
5. Rabiner (1989), A Tutorial on Hidden Markov Models and Selected Applications in Speech Recognition, Proceedings of the IEEE
6. Cortes & Vapnik (1995), Support-Vector Networks, Machine Learning
7. Aizerman, Braverman & Rozonoer (1964), Theoretical Foundations of the Potential Function Method in Pattern Recognition Learning
8. Rumelhart, Hinton & Williams (1986), Learning Representations by Back-Propagating Errors, Nature
9. Makridakis, Spiliotis & Assimakopoulos (2018), The M4 Competition: Results, Findings, Conclusion and Way Forward, IJF
10. Makridakis, Spiliotis & Assimakopoulos (2020), The M4 Competition: 100,000 Time Series and 61 Forecasting Methods, IJF
11. Smyl va boshqalar (2018), M4 Forecasting Competition: Introducing a New Hybrid ES-RNN Model, Uber Engineering Blog
12. Dorkenwald va boshqalar (2024), Neuronal Wiring Diagram of an Adult Brain, Nature
13. Balasubramanian (2021), Brain Power, PNAS

## Litsenziya

- Matn: [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/deed.vi)
- Qahramonlar (Doktor · yordamchi Haru · meva pashshasi tadqiqotchisi · AbaBot · stajyor Sia · stajyor Moa · sir X1~X3) nomi, tavsifi va rasmlari muallif Ahn Sangsunga tegishli va ruxsatsiz ishlatib bo‘lmaydi.

## Yaratish vositalari

- Tushuntirish boshqaruv paneli: [ahnboat_lab_explainer](https://github.com/adminmrobo/ahnboat_lab_explainer) (ai-lab-explainer, qahramon to‘plami 1.4)
- Qahramon rasmlari: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (86d04ac)

---

<a id="en"></a>

# Time-Series Trilogy — ARIMA and LSTM

Is a 14-day lookback the same thing as a 14-day window? A lab explainer dashboard in 3 parts and 21 pages, from how many days to look back to hidden states, higher dimensions and the irony of the name "neural".

Only the **Korean edition** is available right now. The series was fully rewritten on 2026-11-11 with the latest lab skill; the earlier translated editions were taken down and will be rebuilt after the Korean edition is reviewed. Start here: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.uz.html).

Characters: Professor, Assistant (Haru), Fruit Fly Researcher, AbaBot, intern Sia (duel referee), intern Moa (audience, guide) and three unrevealed silhouettes X1–X3 (audience). Text: CC BY-NC 4.0. Character names, settings and artwork © Ahn Sangsun; not to be used without permission.

---

<a id="zh"></a>

# 时间序列三部曲 — ARIMA 与 LSTM

回看 14 天的 lookback 和 14 天的 window 是一回事吗？这是一套分 3 部、共 21 页的研究室讲解仪表板。

目前只有**韩语版**。本系列已于 2026-11-11 用最新的研究室技能全面重写，原有外语版已下架，韩语版审阅完成后会重新制作。入口：[00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.uz.html)。

登场人物：博士、助手（Haru）、果蝇研究员、算盘宝、实习生 西娅（对决裁判）、实习生 茉雅（观众席·引导），以及未公开的剪影 X1~X3（观众）。文字：CC BY-NC 4.0。角色名称、设定和图画的著作权属于 Ahn Sangsun，未经许可不得使用。

---

<a id="ja"></a>

# 時系列三部作 — ARIMA と LSTM

14日の lookback と 14日の window は同じものでしょうか。3部21ページでたどる研究室の解説ダッシュボードです。

現在は**韓国語版のみ**です。2026-11-11 に最新の研究室スキルで全面的に書き直し、以前の外国語版は取り下げました。韓国語版の確認が終わってから作り直します。入口：[00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.uz.html)。

登場人物：博士、助手（Haru）、ショウジョウバエ研究員、アバボット、インターンのシア（対決の審判）、インターンのモア（観客席・案内）、未公開のシルエット X1〜X3（観客）。文章：CC BY-NC 4.0。キャラクターの名前・設定・絵の著作権は Ahn Sangsun にあり、許可なく使うことはできません。

---

<a id="uz"></a>

# Vaqt qatorlari trilogiyasi — ARIMA va LSTM

14 kunlik lookback bilan 14 kunlik window bir narsami? 3 qism, 21 sahifadan iborat laboratoriya tushuntirish paneli.

Hozircha faqat **koreyscha nusxa** mavjud. Seriya 2026-11-11 da eng yangi laboratoriya koʻnikmasi bilan toʻliq qayta yozildi; avvalgi tarjimalar olib tashlandi va koreyscha nusxa koʻrib chiqilgach qayta tayyorlanadi. Boshlash: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.uz.html).

Qahramonlar: Professor, Yordamchi (Haru), Meva pashshasi tadqiqotchi, AbaBot, stajyor Sia (bellashuv hakami), stajyor Moa (tomoshabinlar, yoʻl koʻrsatuvchi) va oshkor qilinmagan uchta siluet X1–X3 (tomoshabinlar). Matn: CC BY-NC 4.0. Qahramonlar nomlari, tavsiflari va rasmlariga mualliflik huquqi Ahn Sangsunga tegishli; ruxsatsiz foydalanish mumkin emas.

---

<a id="ru"></a>

# Трилогия о временных рядах — ARIMA и LSTM

Ретроспектива (lookback) в 14 дней и окно (window) в 14 дней — это одно и то же? Учебная панель лаборатории из 3 частей и 21 страницы.

Сейчас доступна только **корейская версия**. 2026-11-11 серия полностью переписана по новейшему навыку лаборатории; прежние переводы сняты и будут сделаны заново после проверки корейской версии. Начать: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.uz.html).

Персонажи: Профессор, Ассистент (Хару), Исследователь Дрозофила, АбаБот, стажёр Сия (судья поединка), стажёр Моа (зрители, гид) и три нераскрытых силуэта X1–X3 (зрители). Текст: CC BY-NC 4.0. Имена, описания и рисунки персонажей принадлежат правообладателю Ahn Sangsun; использование без разрешения запрещено.

---

<a id="vi"></a>

# Bộ ba chuỗi thời gian — ARIMA và LSTM

Lookback 14 ngày và window 14 ngày có phải là một? Bảng điều khiển giải thích của phòng thí nghiệm gồm 3 phần, 21 trang.

Hiện chỉ có **bản tiếng Hàn**. Ngày 2026-11-11 bộ bài đã được viết lại toàn bộ theo kỹ năng phòng thí nghiệm mới nhất; các bản dịch cũ đã được gỡ xuống và sẽ được làm lại sau khi bản tiếng Hàn được duyệt. Bắt đầu: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.uz.html).

Nhân vật: Giáo sư, Trợ lý (Haru), Nhà nghiên cứu Ruồi giấm, AbaBot, thực tập sinh Sia (trọng tài cuộc đấu), thực tập sinh Moa (khán đài, hướng dẫn) và ba bóng đen chưa công bố X1–X3 (khán giả). Văn bản: CC BY-NC 4.0. Tên, thiết lập và hình vẽ các nhân vật thuộc quyền tác giả của Ahn Sangsun; không được sử dụng khi chưa được phép.

---

<a id="ru"></a>

![Обложка трилогии о временных рядах](assets/img/cover_index.webp)

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Трилогия о временных рядах — ARIMA и LSTM

Lookback 14 дней и window 14 дней — одно и то же? На одном и том же окне ARIMA ищет взвешенное среднее, а LSTM — комбинацию. От вопроса «сколько дней назад оглянуться» до скрытых состояний, многомерности и иронии слова «нейронный» — панель исследовательской лаборатории на 21 странице в трёх частях.

- Сайт: https://adminmrobo.github.io/timeseries-trilogy/00_answers.ru.html
- Оглавление: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.ru.html) · Ответы на квизы: [00_answers.html](https://adminmrobo.github.io/timeseries-trilogy/00_answers.ru.html)
- Автор: Ahn Sangsun (генеральный директор M-Robo) · создано с помощью ИИ

## Языки

Сейчас доступна **только корейская версия**. С переработкой лабораторным навыком от 2026-11-11 прежние иноязычные версии (английская, китайская, японская, узбекская, русская, вьетнамская) сняты; будут созданы заново после проверки корейского текста.

<!-- i18n:langtable -->
| Языки | Имя файла | Открыть |
|---|---|---|
| 한국어 | `00_index.html` | [Открыть](https://adminmrobo.github.io/timeseries-trilogy/00_index.html) |
<!-- /i18n:langtable -->

## Чему учит

| Часть | Тема | стр. | Итоги поединков (MAE валидации, тыс. вон) |
|---|---|---|---|
| Часть 1 | Сколько дней оглянуться — lookback и window, разделение на обучение/валидацию/тест, AR(14) шаг за шагом, одним разом против скользящего, три игрока 7·14·30, число обучающих примеров | 1-1 ~ 1-7 | AR(14) 3.16 против AR(30) 2.74 → победа Бота |
| Часть 2 | Одно окно, разные идеи — счётный и читательский подход, ворота LSTM, взвешенная сумма против нелинейной комбинации, плоская и изогнутая поверхность, обучение представлений, инженерия признаков | 2-1 ~ 2-7 | AR 2.89 против LSTM 0.82 → победа Бота |
| Часть 3 | Скрытые состояния, многомерность и ирония слова «нейронный» — HMM и LSTM, трюк ядра, сначала базовая линия, выразительность и поиск, переобучение и сдержанность, коннектом | 3-1 ~ 3-7 | AR 3.08 против LSTM 2.97 → ничья (разрыв в пределах 5%) |

В конце части 3 запечатанный тест за 50 дней открывается один раз (LSTM 2.06, AR(30) 2.37). Вердикт по заранее установленному правилу (по валидации) не меняется.

## Что есть на страницах

- На каждой странице: заметки разговора с сохранением исходных реплик, расчёты, которые можно запустить прямо на странице (подгонка AR, скользящий прогноз, маленькие LSTM и MLP), всплывающие подсказки терминов, квизы для проверки (всего 178 вопросов)
- В конце каждой части — поединок: ассистентка-стажёрка Сия держит флажок судьи, а стажёрка Моа и кто-то из зрителей наблюдают
- Указатель знаний: 799 понятий, 1 126 связей (всего по 21 странице) · Пакет онтологии и библиографии: JSON-LD, Turtle, CSV, CSL-JSON, BibTeX, RIS
- В каждой части — код на Python (numpy, statsmodels, PyTorch), который повторяет числа со страницы
- Данные ряда продаж — учебная модель, а не реальные данные.

## Персонажи

| Название | Роль |
|---|---|
| Доктор | Объяснения и вердикты. Вердикт выносится по цифрам |
| Ассистент (Хару) | Ведёт опыты и объявляет цифры. Вердикты не выносит |
| Исследователь-дрозофила | Тот, кто сомневается. Смотрит сначала на базовую линию и валидацию |
| АбаБот | Тот, кто уверен. Ставит на высокую цифру |
| Стажёрка Сия | Судья поединка. Даёт старт и поднимает флажок с вердиктом |
| Стажёрка Моа | Поддерживает зрителей и ведёт их. По окончании поединка предлагает чай |
| Секрет X1·X2·X3 | Кто-то из зрителей (силуэт). Появляется по кнопке «Посмотреть секретных гостей» в оглавлении |

## Состав файлов

| Файлы | Содержание |
|---|---|
| `index.html` | Первый экран (переход к оглавлению) |
| `00_index.html` | Оглавление, список рядов продаж, правила поединка, набор для ведущего, персонажи |
| `00_answers.html` | Квизы: 178 вопросов с ответами и разбором (для печати) |
| `1_1_…html` ~ `3_7_…html` | Текст на 21 странице (один файл со всеми картинками) |
| `cover_manifest.json` | Обложки, онтология и статус переводов (для панели статуса) |
| `docs/` | Спецификация изображений по страницам, указания по обложке (`COVER_PROMPTS_timeseries.md`), указания по заголовку оглавления и миниатюрам (`THUMB_PROMPTS_timeseries.md`), записи индекса знаний |
| `assets/img/` | 4 обложки (оглавление и части 1–3, WebP 1600·960), фон заголовка оглавления, 21 миниатюра, превью для соцсетей, исходные PNG в `src/` |

Картинки созданы в Genspark (2026-11-11).

## Литература

1. Box & Jenkins (1970), Time Series Analysis: Forecasting and Control
2. Hyndman & Athanasopoulos (2021), Forecasting: Principles and Practice (3rd ed.)
3. Hochreiter & Schmidhuber (1997), Long Short-Term Memory, Neural Computation
4. Gers, Schmidhuber & Cummins (2000), Learning to Forget: Continual Prediction with LSTM, Neural Computation
5. Rabiner (1989), A Tutorial on Hidden Markov Models and Selected Applications in Speech Recognition, Proceedings of the IEEE
6. Cortes & Vapnik (1995), Support-Vector Networks, Machine Learning
7. Aizerman, Braverman & Rozonoer (1964), Theoretical Foundations of the Potential Function Method in Pattern Recognition Learning
8. Rumelhart, Hinton & Williams (1986), Learning Representations by Back-Propagating Errors, Nature
9. Makridakis, Spiliotis & Assimakopoulos (2018), The M4 Competition: Results, Findings, Conclusion and Way Forward, IJF
10. Makridakis, Spiliotis & Assimakopoulos (2020), The M4 Competition: 100,000 Time Series and 61 Forecasting Methods, IJF
11. Smyl et al. (2018), M4 Forecasting Competition: Introducing a New Hybrid ES-RNN Model, Uber Engineering Blog
12. Dorkenwald et al. (2024), Neuronal Wiring Diagram of an Adult Brain, Nature
13. Balasubramanian (2021), Brain Power, PNAS

## Лицензия

- Текст: [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/deed.vi)
- Персонажи (Доктор · ассистент Хару · Исследователь-дрозофила · АбаБот · стажёрка Сия · стажёрка Моа · секретные X1–X3): имена, описания и изображения принадлежат автору Ahn Sangsun и не могут использоваться без разрешения.

## Инструменты

- Панель объяснений: [ahnboat_lab_explainer](https://github.com/adminmrobo/ahnboat_lab_explainer) (ai-lab-explainer, пакет персонажей 1.4)
- Изображения персонажей: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (86d04ac)

---

<a id="en"></a>

# Time-Series Trilogy — ARIMA and LSTM

Is a 14-day lookback the same thing as a 14-day window? A lab explainer dashboard in 3 parts and 21 pages, from how many days to look back to hidden states, higher dimensions and the irony of the name "neural".

Only the **Korean edition** is available right now. The series was fully rewritten on 2026-11-11 with the latest lab skill; the earlier translated editions were taken down and will be rebuilt after the Korean edition is reviewed. Start here: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.ru.html).

Characters: Professor, Assistant (Haru), Fruit Fly Researcher, AbaBot, intern Sia (duel referee), intern Moa (audience, guide) and three unrevealed silhouettes X1–X3 (audience). Text: CC BY-NC 4.0. Character names, settings and artwork © Ahn Sangsun; not to be used without permission.

---

<a id="zh"></a>

# 时间序列三部曲 — ARIMA 与 LSTM

回看 14 天的 lookback 和 14 天的 window 是一回事吗？这是一套分 3 部、共 21 页的研究室讲解仪表板。

目前只有**韩语版**。本系列已于 2026-11-11 用最新的研究室技能全面重写，原有外语版已下架，韩语版审阅完成后会重新制作。入口：[00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.ru.html)。

登场人物：博士、助手（Haru）、果蝇研究员、算盘宝、实习生 西娅（对决裁判）、实习生 茉雅（观众席·引导），以及未公开的剪影 X1~X3（观众）。文字：CC BY-NC 4.0。角色名称、设定和图画的著作权属于 Ahn Sangsun，未经许可不得使用。

---

<a id="ja"></a>

# 時系列三部作 — ARIMA と LSTM

14日の lookback と 14日の window は同じものでしょうか。3部21ページでたどる研究室の解説ダッシュボードです。

現在は**韓国語版のみ**です。2026-11-11 に最新の研究室スキルで全面的に書き直し、以前の外国語版は取り下げました。韓国語版の確認が終わってから作り直します。入口：[00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.ru.html)。

登場人物：博士、助手（Haru）、ショウジョウバエ研究員、アバボット、インターンのシア（対決の審判）、インターンのモア（観客席・案内）、未公開のシルエット X1〜X3（観客）。文章：CC BY-NC 4.0。キャラクターの名前・設定・絵の著作権は Ahn Sangsun にあり、許可なく使うことはできません。

---

<a id="uz"></a>

# Vaqt qatorlari trilogiyasi — ARIMA va LSTM

14 kunlik lookback bilan 14 kunlik window bir narsami? 3 qism, 21 sahifadan iborat laboratoriya tushuntirish paneli.

Hozircha faqat **koreyscha nusxa** mavjud. Seriya 2026-11-11 da eng yangi laboratoriya koʻnikmasi bilan toʻliq qayta yozildi; avvalgi tarjimalar olib tashlandi va koreyscha nusxa koʻrib chiqilgach qayta tayyorlanadi. Boshlash: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.ru.html).

Qahramonlar: Professor, Yordamchi (Haru), Meva pashshasi tadqiqotchi, AbaBot, stajyor Sia (bellashuv hakami), stajyor Moa (tomoshabinlar, yoʻl koʻrsatuvchi) va oshkor qilinmagan uchta siluet X1–X3 (tomoshabinlar). Matn: CC BY-NC 4.0. Qahramonlar nomlari, tavsiflari va rasmlariga mualliflik huquqi Ahn Sangsunga tegishli; ruxsatsiz foydalanish mumkin emas.

---

<a id="ru"></a>

# Трилогия о временных рядах — ARIMA и LSTM

Ретроспектива (lookback) в 14 дней и окно (window) в 14 дней — это одно и то же? Учебная панель лаборатории из 3 частей и 21 страницы.

Сейчас доступна только **корейская версия**. 2026-11-11 серия полностью переписана по новейшему навыку лаборатории; прежние переводы сняты и будут сделаны заново после проверки корейской версии. Начать: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.ru.html).

Персонажи: Профессор, Ассистент (Хару), Исследователь Дрозофила, АбаБот, стажёр Сия (судья поединка), стажёр Моа (зрители, гид) и три нераскрытых силуэта X1–X3 (зрители). Текст: CC BY-NC 4.0. Имена, описания и рисунки персонажей принадлежат правообладателю Ahn Sangsun; использование без разрешения запрещено.

---

<a id="vi"></a>

# Bộ ba chuỗi thời gian — ARIMA và LSTM

Lookback 14 ngày và window 14 ngày có phải là một? Bảng điều khiển giải thích của phòng thí nghiệm gồm 3 phần, 21 trang.

Hiện chỉ có **bản tiếng Hàn**. Ngày 2026-11-11 bộ bài đã được viết lại toàn bộ theo kỹ năng phòng thí nghiệm mới nhất; các bản dịch cũ đã được gỡ xuống và sẽ được làm lại sau khi bản tiếng Hàn được duyệt. Bắt đầu: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.ru.html).

Nhân vật: Giáo sư, Trợ lý (Haru), Nhà nghiên cứu Ruồi giấm, AbaBot, thực tập sinh Sia (trọng tài cuộc đấu), thực tập sinh Moa (khán đài, hướng dẫn) và ba bóng đen chưa công bố X1–X3 (khán giả). Văn bản: CC BY-NC 4.0. Tên, thiết lập và hình vẽ các nhân vật thuộc quyền tác giả của Ahn Sangsun; không được sử dụng khi chưa được phép.

---

<a id="vi"></a>

![Bìa bộ ba chuỗi thời gian](assets/img/cover_index.webp)

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Bộ ba chuỗi thời gian — ARIMA và LSTM

Lookback 14 ngày và cửa sổ 14 ngày có phải là một? Trên cùng một cửa sổ, ARIMA tìm trung bình có trọng số còn LSTM tìm cách kết hợp. Từ việc chọn xem bao nhiêu ngày quay lại, qua trạng thái ẩn, không gian chiều cao, cho đến cái nghịch lý của cái tên "thần kinh", đây là bảng điều khiển giải thích của phòng nghiên cứu theo 21 trang Phần 3.

- Trang web: https://adminmrobo.github.io/timeseries-trilogy/00_answers.vi.html
- Mục lục: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.vi.html) · Đáp án quiz: [00_answers.html](https://adminmrobo.github.io/timeseries-trilogy/00_answers.vi.html)
- Bài viết · Ahn Sangsun (Giám đốc điều hành M-Robo) · Có sự hỗ trợ của AI

## Ngôn ngữ

Hiện chỉ có **bản tiếng Hàn**. Ngày 2026-11-11, khi viết lại toàn bộ theo kỹ năng mới nhất của phòng nghiên cứu, các bản ngoại ngữ cũ (tiếng Anh, Trung, Nhật, Uzbek, Nga, Việt) đã được gỡ xuống; sẽ làm lại khi bản tiếng Hàn được duyệt xong.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `00_index.html` | [Xem ngay](https://adminmrobo.github.io/timeseries-trilogy/00_index.html) |
<!-- /i18n:langtable -->

## Sẽ học được gì

| Phần | Chủ đề | Trang | Kết quả trận đấu (MAE kiểm định, vạn won) |
|---|---|---|---|
| Phần 1 | Cần quay lại bao nhiêu ngày — lookback·cửa sổ, chia huấn luyện·kiểm định·kiểm tra, AR(14) từng bước, một lần vs trượt dần, ba tuyển thủ 7·14·30, số mẫu huấn luyện | 1-1 ~ 1-7 | AR(14) 3,16 vs AR(30) 2,74 → AbaBot thắng |
| Phần 2 | Cùng một cửa sổ, khác cách nghĩ — kiểu máy tính vs kiểu đọc hiểu, cổng LSTM, kết hợp có trọng số vs phi tuyến, mặt phẳng vs mặt cong, học biểu diễn, kỹ thuật đặc trưng | 2-1 ~ 2-7 | AR 2,89 vs LSTM 0,82 → AbaBot thắng |
| Phần 3 | Trạng thái ẩn, không gian cao chiều, và nghịch lý của cái tên "thần kinh" — HMM và LSTM, thủ thuật nhân, đường cơ sở trước, biểu đạt và thăm dò, quá khớp và tiết chế, connectome | 3-1 ~ 3-7 | AR 3,08 vs LSTM 2,97 → hòa (chênh lệch trong 5%) |

Ở cuối Phần 3, bài kiểm tra 50 ngày đã niêm phong sẽ được mở đúng một lần (LSTM 2,06, AR(30) 2,37). Phán quyết không thay đổi theo quy tắc đặt trước (tiêu chí kiểm định).

## Những gì có trong trang

- Mỗi trang: ghi chú hội thoại giữ lại lời thoại gốc, phép tính chạy trực tiếp trong trang (khớp AR, dự đoán trượt, LSTM·MLP nhỏ), bong bóng giải thích thuật ngữ, quiz kiểm tra (tổng 178 câu)
- Mỗi phần kết thúc bằng một trận đấu: thực tập sinh Sia cầm cờ trọng tài, thực tập sinh Moa và những người trên khán đài theo dõi
- Chỉ mục tri thức: 799 khái niệm, 1.126 quan hệ (tổng 21 trang) · Gói bản thể học·thư mục: JSON-LD, Turtle, CSV, CSL-JSON, BibTeX, RIS
- Mỗi phần có mã Python (numpy·statsmodels·PyTorch) — tái tạo đúng các con số trên trang
- Dữ liệu chuỗi doanh thu là mô hình minh họa, không phải dữ liệu thực.

## Nhân vật

| Tên | Vai trò |
|---|---|
| Tiến sĩ | Giải thích và phán quyết. Phán quyết theo con số |
| Trợ lý (Haru) | Tiến hành thí nghiệm và công bố số liệu. Không phán quyết |
| Nhà nghiên cứu Ruồi giấm | Bên hoài nghi. Luôn xem đường cơ sở và kiểm định trước |
| AbaBot | Bên tự tin. Đặt cược vào con số cao |
| Thực tập sinh Sia | Trọng tài trận đấu. Cầm cờ ra hiệu bắt đầu và xác nhận phán quyết |
| Thực tập sinh Moa | Cổ vũ và hướng dẫn trên khán đài. Sau trận mời trà |
| Bí mật X1·X2·X3 | Ai đó trên khán đài (bóng đen). Phải bấm nút "Xem thành viên bí mật" ở mục lục mới thấy |

## Cấu trúc tệp

| Tệp | Nội dung |
|---|---|
| `index.html` | Trang đầu (chuyển sang mục lục) |
| `00_index.html` | Mục lục, danh sách chuỗi doanh thu, quy tắc trận đấu, bộ công cụ giảng viên, nhân vật |
| `00_answers.html` | Đáp án quiz 178 câu (bản in) |
| `1_1_…html` ~ `3_7_…html` | Nội dung chính 21 trang (tệp đơn chứa toàn bộ hình ảnh) |
| `cover_manifest.json` | Bìa·gói ontology·danh sách trạng thái dịch (cho bảng trạng thái) |
| `docs/` | Đặc tả hình ảnh từng trang, chỉ dẫn bìa (`COVER_PROMPTS_timeseries.md`), chỉ dẫn đầu mục lục và ảnh thu nhỏ (`THUMB_PROMPTS_timeseries.md`), mục đăng ký chỉ mục tri thức |
| `assets/img/` | 4 ảnh bìa (mục lục, Phần 1~3, WebP 1600·960), nền đầu mục lục, 21 ảnh thu nhỏ, ảnh xem trước chia sẻ, bản PNG gốc trong `src/` |

Hình ảnh được tạo bằng Genspark (2026-11-11).

## Tài liệu tham khảo

1. Box & Jenkins (1970), Time Series Analysis: Forecasting and Control
2. Hyndman & Athanasopoulos (2021), Forecasting: Principles and Practice (3rd ed.)
3. Hochreiter & Schmidhuber (1997), Long Short-Term Memory, Neural Computation
4. Gers, Schmidhuber & Cummins (2000), Learning to Forget: Continual Prediction with LSTM, Neural Computation
5. Rabiner (1989), A Tutorial on Hidden Markov Models and Selected Applications in Speech Recognition, Proceedings of the IEEE
6. Cortes & Vapnik (1995), Support-Vector Networks, Machine Learning
7. Aizerman, Braverman & Rozonoer (1964), Theoretical Foundations of the Potential Function Method in Pattern Recognition Learning
8. Rumelhart, Hinton & Williams (1986), Learning Representations by Back-Propagating Errors, Nature
9. Makridakis, Spiliotis & Assimakopoulos (2018), The M4 Competition: Results, Findings, Conclusion and Way Forward, IJF
10. Makridakis, Spiliotis & Assimakopoulos (2020), The M4 Competition: 100,000 Time Series and 61 Forecasting Methods, IJF
11. Smyl et al. (2018), M4 Forecasting Competition: Introducing a New Hybrid ES-RNN Model, Uber Engineering Blog
12. Dorkenwald et al. (2024), Neuronal Wiring Diagram of an Adult Brain, Nature
13. Balasubramanian (2021), Brain Power, PNAS

## Giấy phép

- Bài viết: [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/deed.vi)
- Nhân vật (Tiến sĩ · Trợ lý Haru · Nhà nghiên cứu Ruồi giấm · AbaBot · Thực tập sinh Sia · Thực tập sinh Moa · Bí mật X1~X3) thuộc quyền của tác giả Ahn Sangsun về tên gọi, thiết lập và hình vẽ; không được sử dụng khi chưa có sự cho phép.

## Công cụ đã dùng

- Bảng điều khiển giải thích: [ahnboat_lab_explainer](https://github.com/adminmrobo/ahnboat_lab_explainer) (ai-lab-explainer, bộ nhân vật 1.4)
- Hình nhân vật: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (86d04ac)

---

<a id="en"></a>

# Time-Series Trilogy — ARIMA and LSTM

Is a 14-day lookback the same thing as a 14-day window? A lab explainer dashboard in 3 parts and 21 pages, from how many days to look back to hidden states, higher dimensions and the irony of the name "neural".

Only the **Korean edition** is available right now. The series was fully rewritten on 2026-11-11 with the latest lab skill; the earlier translated editions were taken down and will be rebuilt after the Korean edition is reviewed. Start here: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.vi.html).

Characters: Professor, Assistant (Haru), Fruit Fly Researcher, AbaBot, intern Sia (duel referee), intern Moa (audience, guide) and three unrevealed silhouettes X1–X3 (audience). Text: CC BY-NC 4.0. Character names, settings and artwork © Ahn Sangsun; not to be used without permission.

---

<a id="zh"></a>

# 时间序列三部曲 — ARIMA 与 LSTM

回看 14 天的 lookback 和 14 天的 window 是一回事吗？这是一套分 3 部、共 21 页的研究室讲解仪表板。

目前只有**韩语版**。本系列已于 2026-11-11 用最新的研究室技能全面重写，原有外语版已下架，韩语版审阅完成后会重新制作。入口：[00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.vi.html)。

登场人物：博士、助手（Haru）、果蝇研究员、算盘宝、实习生 西娅（对决裁判）、实习生 茉雅（观众席·引导），以及未公开的剪影 X1~X3（观众）。文字：CC BY-NC 4.0。角色名称、设定和图画的著作权属于 Ahn Sangsun，未经许可不得使用。

---

<a id="ja"></a>

# 時系列三部作 — ARIMA と LSTM

14日の lookback と 14日の window は同じものでしょうか。3部21ページでたどる研究室の解説ダッシュボードです。

現在は**韓国語版のみ**です。2026-11-11 に最新の研究室スキルで全面的に書き直し、以前の外国語版は取り下げました。韓国語版の確認が終わってから作り直します。入口：[00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.vi.html)。

登場人物：博士、助手（Haru）、ショウジョウバエ研究員、アバボット、インターンのシア（対決の審判）、インターンのモア（観客席・案内）、未公開のシルエット X1〜X3（観客）。文章：CC BY-NC 4.0。キャラクターの名前・設定・絵の著作権は Ahn Sangsun にあり、許可なく使うことはできません。

---

<a id="uz"></a>

# Vaqt qatorlari trilogiyasi — ARIMA va LSTM

14 kunlik lookback bilan 14 kunlik window bir narsami? 3 qism, 21 sahifadan iborat laboratoriya tushuntirish paneli.

Hozircha faqat **koreyscha nusxa** mavjud. Seriya 2026-11-11 da eng yangi laboratoriya koʻnikmasi bilan toʻliq qayta yozildi; avvalgi tarjimalar olib tashlandi va koreyscha nusxa koʻrib chiqilgach qayta tayyorlanadi. Boshlash: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.vi.html).

Qahramonlar: Professor, Yordamchi (Haru), Meva pashshasi tadqiqotchi, AbaBot, stajyor Sia (bellashuv hakami), stajyor Moa (tomoshabinlar, yoʻl koʻrsatuvchi) va oshkor qilinmagan uchta siluet X1–X3 (tomoshabinlar). Matn: CC BY-NC 4.0. Qahramonlar nomlari, tavsiflari va rasmlariga mualliflik huquqi Ahn Sangsunga tegishli; ruxsatsiz foydalanish mumkin emas.

---

<a id="ru"></a>

# Трилогия о временных рядах — ARIMA и LSTM

Ретроспектива (lookback) в 14 дней и окно (window) в 14 дней — это одно и то же? Учебная панель лаборатории из 3 частей и 21 страницы.

Сейчас доступна только **корейская версия**. 2026-11-11 серия полностью переписана по новейшему навыку лаборатории; прежние переводы сняты и будут сделаны заново после проверки корейской версии. Начать: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.vi.html).

Персонажи: Профессор, Ассистент (Хару), Исследователь Дрозофила, АбаБот, стажёр Сия (судья поединка), стажёр Моа (зрители, гид) и три нераскрытых силуэта X1–X3 (зрители). Текст: CC BY-NC 4.0. Имена, описания и рисунки персонажей принадлежат правообладателю Ahn Sangsun; использование без разрешения запрещено.

---

<a id="vi"></a>

# Bộ ba chuỗi thời gian — ARIMA và LSTM

Lookback 14 ngày và window 14 ngày có phải là một? Bảng điều khiển giải thích của phòng thí nghiệm gồm 3 phần, 21 trang.

Hiện chỉ có **bản tiếng Hàn**. Ngày 2026-11-11 bộ bài đã được viết lại toàn bộ theo kỹ năng phòng thí nghiệm mới nhất; các bản dịch cũ đã được gỡ xuống và sẽ được làm lại sau khi bản tiếng Hàn được duyệt. Bắt đầu: [00_index.html](https://adminmrobo.github.io/timeseries-trilogy/00_index.vi.html).

Nhân vật: Giáo sư, Trợ lý (Haru), Nhà nghiên cứu Ruồi giấm, AbaBot, thực tập sinh Sia (trọng tài cuộc đấu), thực tập sinh Moa (khán đài, hướng dẫn) và ba bóng đen chưa công bố X1–X3 (khán giả). Văn bản: CC BY-NC 4.0. Tên, thiết lập và hình vẽ các nhân vật thuộc quyền tác giả của Ahn Sangsun; không được sử dụng khi chưa được phép.
