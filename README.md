
<img width="1100" height="1092" alt="image" src="https://github.com/user-attachments/assets/6950436e-fafc-4916-9a6f-086470b2a5f1" />

<img width="1440" height="1712" alt="image" src="https://github.com/user-attachments/assets/8c12dba7-91ee-49d1-8e74-99b4d3ec4091" />


Evaluation overview (Decision view): build spec

Ye document Devin (ya kisi bhi developer) ke liye hai, taaki wo WIMT Evaluation Studio ka Evaluation overview page bilkul design jaisa bana sake. Is folder ka code hi source of truth hai. Ye document batata hai ki code me kya hai, har number kahan se aata hai, aur kaise check karna hai ki result design se match karta hai ya nahi.

Rule no. 1: design ko "improve" mat karna. Har colour, size, gap, text aur animation is document aur docs/screens/ ke screenshots ke hisaab se hi hona chahiye. Agar kuch badalna zaroori lage, to pehle poochna.

1. Page ka structure (upar se neeche)
#	Section	Component	Kya dikhata hai
1	Header	EvaluationOverview.tsx	Title, 3 navigation links, 24h/7d/30d toggle, Refresh button
2	Evaluation pipeline	Pipeline.tsx + Pipeline.css	Batch Prompt Evaluation (steps 01–03) aur LLM as a Judge (steps 04–06)
3	Health scorecard	HealthScorecard.tsx + HealthScorecard.css + scorecard.ts	3 cards: Coverage, Quality, Reliability
4	Runs and activity	ActiveRuns.tsx	Hourly runs chart aur abhi chal raha run
—	Background	SilkWavesBackground.tsx	Poore page ke peeche chalti hui silk lines (canvas)

Reference screenshots docs/screens/ me hain: desktop-1440.png, tablet-1000.png, phone-430.png. Teeno sample data (sampleData.ts) se bane hain.

2. Files
src/components/evaluation/
  EvaluationOverview.tsx   page shell: header + sections ka order, count-up, refresh
  Pipeline.tsx             dark pipeline section (zones, steps, connectors)
  Pipeline.css             pipeline ka responsive layout (container queries + subgrid)
  HealthScorecard.tsx      3 scorecard cards ka markup
  HealthScorecard.css      scorecard grid (3 columns ya 1) + shared subgrid rows
  scorecard.ts             scorecard ke saare numbers, status aur "Next step" sentences (pure functions)
  ActiveRuns.tsx           "Active runs" card
  SilkWavesBackground.tsx  animated canvas background
  ui.tsx                   Icons, GlassCard, SectionLabel, SegmentBar aur chhote helpers
  useCountUp.ts            0 → 1 eased progress, numbers ke count-up ke liye
  types.ts                 data contract (EvaluationOverviewData, EvaluationOverviewLinks)
  sampleData.ts            screenshot wale numbers, local development ke liye
  wimt.preset.ts           Tailwind preset: colours, fonts, keyframes, animations
  index.ts                 exports
scripts/check-scorecard.ts scorecard maths ka check (npm run check:scorecard)
docs/screens/*.png         reference screenshots
3. Setup

Versions jin par ye bana aur test hua: React 19, Vite 8, TypeScript 7, Tailwind CSS v3.4 (v4 nahi), Node 22.

bash
npm install
npm run dev               # local page, sample data ke saath
npm run build             # type-check + production build
npm run check:scorecard   # scorecard ke numbers design se match karte hain ya nahi

Apne app me lagana ho to:

src/components/evaluation/ folder copy karo.
tailwind.config me preset jodo, kyunki saare colours, fonts aur animations usi me hain:
js
import wimtPreset from './src/components/evaluation/wimt.preset';
export default { presets: [wimtPreset], content: ['./index.html', './src/**/*.{ts,tsx}'] };
Inter (400, 500, 600, 700, 800) aur JetBrains Mono (500, 600) load karo. index.html me Google Fonts ka link hai.
Page ka background #FAF7F2 rakho (src/index.css).
Render karo:
tsx
<EvaluationOverview data={overview} links={links} range={range} onRangeChange={setRange} onRefresh={refetch} />

Pipeline.css aur HealthScorecard.css components ke andar se import hoti hain, isliye unhe alag se import nahi karna padta. Inme container queries aur grid-template-rows: subgrid hain. Ye Chrome/Edge 117+, Safari 16+ aur Firefox 71+ me chalte hain.

4. Data contract (types.ts)

Page par jo bhi dikhta hai, wo sirf EvaluationOverviewData se aata hai. Koi bhi number component ke andar hard-coded nahi hai.

Field	Matlab	Sample
batch.supervisorResponses	Supervisor tak bheje gaye prompts (step 02)	48
batch.tracesMatched	Tachyon Overwatch me mile traces (step 03)	21
batch.datasetsCreated	null ho to "— not tracked" dikhta hai	null
judge.exportPulls	Overwatch export pulls (step 04)	2
judge.spansFetched	Pull kiye gaye spans	36
judge.factorCodes	Step 04 ke code chips	14 codes
judge.verdicts	passed / review / failed (step 05)	10 / 4 / 3
judge.storedResults	Stored test results (step 06)	24
judge.outcomes	evaluated / failedEvaluation / skipped / unprocessed	78 / 4 / 13 / 3
judge.yieldDeltaPp	Yield ka change, percentage points me	−8.1
judge.avgScore, avgScoreDelta	Average judge score (0–1) aur uska change	0.779, +0.042
judge.qualityTrend	Window ka pehla aur aakhri daily score	Dec 9 0.705 → Dec 10 0.779
judge.factors	Har evaluator ka mean score	4 factors
judge.runs	succeeded / failed / cancelled / inProgress	7 / 1 / 1 / 1
judge.unitsEvaluated, unitsDeltaPct	Judge kiye gaye units aur % change	82, +26
judge.latencyP50s, latencyDeltaPct	Median run time (seconds) aur % change	3.22, −18
activity.hourly	Har ghante ke runs: judge / kit / harness	24 entries
activity.activeRun	Abhi chal raha run (optional)	Regression trace checks, 2/4

EvaluationOverviewLinks: aiEvaluation, customEvaluation, testHarness, batchPromptEvaluation, llmAsAJudge, judgeRuns. judgeRuns na ho to "View judge runs" button llmAsAJudge par jaata hai.

Dhyan do: sampleData.ts me hourly runs ka split placeholder hai, kyunki screenshot me sirf totals the (Judge 9, Kit 1, Test Harness 0). Asli ghante-wise data API se aana chahiye.

5. Design tokens
Colours (wimt.preset.ts, Tailwind me wimt-*)
Token	Hex	Kahan
cream	#FAF7F2	page background
ink	#2A2119	main text, selected range button
ink2	#4A3D31	secondary text
muted	#6E6255	captions, axis, legends
sand	#F5EDE1	icon tiles, neutral chips
track	#F1EBE1	bar aur ring ka khaali hissa
bronze	#8A5A2B	eyebrows, icons, middle factor
bronzeDark	#5E3B19	Refresh text, neutral chip text
espresso	#33281F	"Next step" button
pass / passText / passBg	#2D6A57 / #1F5444 / #E6F0EC	good
review / reviewText / reviewBg	#D4A63A / #7A5A0C / #FBF1DA	review
fail / failText / failBg	#B5523A / #8E3A26 / #F8E4DE	bad
grey	#A89A8A	unprocessed, cancelled
copper	#E0956A	Batch Prompt Evaluation zone
node / nodeHi	#3E3127 / #45372A	pipeline steps

Kuch extra fixed colours (code me hi likhe hain):

Card border rgba(226,214,196,.85).
Divider lines #F0E8DC.
"Previous" bar #CDBFAD.
Batch eyebrow #B4683C.
Judge eyebrows #8C6A0F.
Next-step box rgba(251,246,238,.8).
Pipeline section rgba(51,40,31,.93).
Glass surface (har light card)

background: rgba(255,255,255,.76) (scorecard cards par .78), backdrop-filter: blur(8px), border: 1px solid rgba(226,214,196,.85), border-radius: 18px. Hover par translateY(-2px) aur shadow 0 20px 44px -24px rgba(74,48,22,.38), transition .35s.

Typography
Cheez	Font	Size / weight
Page title	Inter	clamp(26px, 3vw, 34px), 800, letter-spacing −.02em
Health scorecard heading	Inter	20px, 700
Pipeline heading	Inter	18px, 700, #FFF7E8
Card question	Inter	16px, 700, line-height 1.3
Eyebrow	Inter	10.5px, 700, UPPERCASE, letter-spacing .1em
Section label ("Runs and activity")	Inter	11px, 700, UPPERCASE, .12em, #A9582A
Headline number	JetBrains Mono	38px, 600, letter-spacing −.04em
Pipeline step number	JetBrains Mono	26px, 600
Body / support rows	Inter	13px
Captions, bar labels	Inter	12.5px
Legends	Inter	11.5px
Chips	JetBrains Mono	11.5px, 600
Status pills	Inter	11.5px, 700
Layout
main: max-width 1360px, side padding clamp(16px, 3vw, 40px), top 32px, bottom 56px, sections ke beech 24px.
Radius: page cards 18px, pipeline section 20px, zones 16px, steps 14px, buttons 10–12px.
6. Header
Left side:
Pehli line me 40×40 tile hai (bg #2A2119, chart icon #E3B94B 20px) aur title "Evaluation overview".
Neeche 3 glass links: "AI Evaluation ↗", "Custom Evaluation ↗", "Test Harness ↗". Har link 36px ka hai, radius 10, 13px/600 text.
Right side:
Range group: glass, padding 3px, buttons 40px tall, 16px side padding, radius 9. Selected button #2A2119 bg aur #FFF8EC text ke saath, baaki #6E6255.
Refresh button: 46px tall, white bg, border #D9C9B2, text #5E3B19. Count-up chalte waqt icon ghoomta hai.
Refresh dabane par saare numbers 0 se dobara count-up hote hain aur animations replay hoti hain. Range badalne par bhi yahi hota hai.
7. Evaluation pipeline

Steps:

Batch Prompt Evaluation (copper): 01 Create datasets, 02 Sending to Supervisor, 03 Traces in Tachyon Overwatch.
LLM as a Judge (gold): 04 Overwatch pull + factors, 05 Verdict, 06 Storage.

Har step ki banawat ek jaisi hai:

Title aur step number.
Bada number aur uske saath ek line me label, jaise "48 Supervisor responses" ya "21 traces matched".
01 me data na ho to "— not tracked" dikhta hai.
04 me spans line aur factor code chips hote hain.
05 me verdict bar aur legend hote hain.
06 me database icon hota hai.

Connectors: steps ke beech dashed line hoti hai, jis par 2 chamakte dots flow karte hain. 02→03 connector par missing traces ka badge hota hai (−27). Do zones ke beech 40px ka gold connector hota hai.

Zone header: zone ka naam aur "Open … ↗" link.

Layout Pipeline.css me hai. Ye pipeline ki apni chaudai dekhta hai (container query), screen ki nahi, aur kabhi horizontal scroll nahi aata:

Pipeline ki chaudai	Layout
≥ 1100px	Dono zones side by side, har zone ke steps ek line me, header me naam left aur link right.
560–1099px	Dono zones side by side, steps upar-neeche. Dono zones ek subgrid share karte hain, isliye 01↔04, 02↔05, 03↔06 ek hi line me aur barabar height ke rehte hain. Header me naam ke neeche link aata hai, dono zones me same jagah. Connectors 90° ghoom kar vertical ho jaate hain, aur verdict legend ek line me aa jaata hai.
< 560px	Zones bhi upar-neeche ho jaate hain, kyunki itni jagah me side by side padha nahi jaata.
8. Health scorecard
Grid
Chaudai 880px ya usse zyada ho to 3 equal columns hote hain. Usse kam me 1 column hota hai. 2 columns kabhi nahi, kyunki tab teesra card akela bach jaata hai.
Har card subgrid ki 5 rows span karta hai. Isliye teeno cards me har row ek hi line par shuru hoti hai, chahe content kitna bhi ho:
Head: 30px icon tile, eyebrow (card ka naam), status pill (right), aur neeche sawal (h3).
Headline: bada number, chip, ek line ka caption, aur right me micro chart.
Visual: number aisa kyun hai, ye dikhane wale 2 chhote charts.
Support: 2 supporting numbers (label, value, chip). Upar ek divider line hoti hai.
Next step: eyebrow, ek sentence aur dark CTA button. Background rgba(251,246,238,.8) hai.
Section ke header me "Health scorecard" aur summary pills hote hain ("2 need action", "1 needs review"). Agar sab theek ho to "All healthy".
Status pills (scorecard.ts)

Status sirf data se banta hai. Koi target ya threshold khud se nahi banaya gaya:

Card	Rule	Label
Coverage	koi prompt trace ke bina hai ya koi fetched unit judge nahi hua	Action needed (bad)
	warna, yield gir raha hai	Watch (review)
	warna	Healthy (good)
Quality	koi verdict review ya failed hai	Review needed (review)
	warna, score gir raha hai	Watch (review)
	warna	Healthy (good)
Reliability	koi run failed hai	Action needed (bad)
	warna, koi run cancelled hai	Watch (review)
	warna	Healthy (good)

Tone ke colours: bad #F8E4DE/#8E3A26 (dot #B5523A), review #FBF1DA/#7A5A0C (dot #D4A63A), good #E6F0EC/#1F5444 (dot #2D6A57), neutral #F5EDE1/#5E3B19.

Coverage: "Is every prompt reaching the judge?"
Jagah	Value	Formula
Headline	43.8%	tracesMatched / supervisorResponses
Chip	"27 lost" (bad)	supervisorResponses − tracesMatched. 0 ho to "none lost" (good)
Caption	"of fired prompts reached Tachyon Overwatch"	fixed
Ring	21/48	ring me wahi fraction (dekho §9)
Visual 1	eyebrow "Batch Prompt Evaluation" (#B4683C). Bar "Traced in Overwatch · 21 of 48 · −27": green 43.75%, baaki hatched red. Legend: "21 traced", "27 without a trace"	
Visual 2	eyebrow "LLM as a Judge" (#8C6A0F). Bar "Evaluated · 78 of 98 · −20": evaluated green, skipped #D4A63A, failed #B5523A, unprocessed #A89A8A, isi order me. Legend me charon counts	fetched = evaluated + failedEvaluation + skipped + unprocessed
Support 1	Evaluation yield 79.6%, chip "↓ 8.1 pp"	evaluated / fetched. Chip yieldDeltaPp se: negative ho to bad, warna good
Support 2	Spans fetched 36, chip "2 pulls"	spansFetched, exportPulls
Next step	"Re-send the 27 prompts that have no trace, then clear the 13 skipped units."	missing aur sabse bada leak (skipped / failed / unprocessed me se)
CTA	"Open Batch Prompt Evaluation ↗"	links.batchPromptEvaluation
Quality: "Are the answers good enough?"
Jagah	Value	Formula
Headline	0.779	avgScore
Chip	"↑ +0.042"	avgScoreDelta: positive ho to good, warna bad
Caption	"average judge score, 0 to 1"	fixed
Micro chart	2-point trend line, Dec 9 0.705 → Dec 10 0.779	§9
Visual 1	eyebrow "Factor scores", right me "best 0.79 · weakest 0.77". Dot plot: score ke hisaab se upar se neeche sorted; best green, weakest red, baaki bronze. Axis 0.75–0.80	§9
Visual 2	eyebrow "Verdicts". Bar passed / review / failed. Legend "10 passed", "4 review", "3 failed"	
Support 1	Clean pass rate 58.8%, chip "10 of 17"	passed / (passed + review + failed)
Support 2	Test results stored 24, chip "this period"	storedResults
Next step	"Review the 4 flagged verdicts and fix the 3 failures, starting with Faithfulness and Tool selection."	weakest score wale saare factors ke naam
CTA	"Open LLM as a Judge ↗"	links.llmAsAJudge
Reliability: "Is the evaluation engine healthy?"
Jagah	Value	Formula
Headline	70%	succeeded / total runs
Chip	"1 failed" (bad)	0 ho to "none failed" (good)
Caption	"of LLM as a Judge runs succeeded"	fixed
Ring	7/10	§9
Visual 1	eyebrow "Runs this period". Har run ka ek square (max 10 per line), order: succeeded, failed, cancelled, in progress. In-progress square par ring pulse hota hai. Legend me charon counts	
Visual 2	eyebrow "Speed vs previous period". "Units judged 65 → 82 ↑ 26%" aur "Run time p50 3.93s → 3.22s ↓ 18%". Har ek me 2 bars: previous #CDBFAD, now green. Legend: previous, now	previous = now / (1 + delta% / 100). Bars bade value ke hisaab se scale hote hain
Support 1	Runs started 10, chip "1 running" (review)	total. Chip tabhi dikhta hai jab inProgress > 0
Support 2	Regression trace checks 2 / 4	activity.activeRun
Next step	"Find out why 1 run failed and 1 was cancelled before the next batch starts."	failed aur cancelled counts
CTA	"View judge runs ↗"	links.judgeRuns, nahi ho to links.llmAsAJudge

Sentences me singular aur plural apne-aap aate hain ("1 run failed" / "2 runs failed").

9. Chart maths
Ring (64×64):
Track circle r=26, stroke 8, #F1EBE1.
Arc 12 baje se clockwise jaata hai: M32 6 A26 26 0 {large} 1 x y, jahan x = 32 + 26·sin(2πf) aur y = 32 − 26·cos(2πf). large = 1 jab f > 0.5.
Beech me "part/whole" likha hota hai (mono 11px, 600).
Trend line: SVG 112×65 (viewBox 124×72), points x=16 aur x=108.
y = 56 − (v − lo)/(hi − lo)·44, jahan lo = floor((min − 0.02)·50)/50 aur hi = ceil((max + 0.01)·50)/50.
Score badha ho to line green #2D6A57, ghata ho to red #B5523A.
Factor axis: lo = floor((worst − 0.02)·20)/20, hi = ceil((best + 0.01)·20)/20. Sample me 0.75–0.80 aata hai, isliye 0.02 ka farak bhi saaf dikhta hai.
Hatched "no trace" segment: repeating-linear-gradient(135deg, rgba(181,82,58,.6) 0 3px, rgba(181,82,58,.14) 3px 6px).

Sample data par ye sab npm run check:scorecard check karta hai.

10. Runs and activity
Section label: copper bar (22×3px) aur "Runs and activity".
Card "Active runs":
Header: "Your runs started, hourly (UTC)" aur legend me totals: Judge #D4A63A, Kit #8A5A2B, Test Harness #CDBFAD.
Chart: 104px bar area, 1 run = 104 / peak px (peak kam se kam 2). Gridlines 0, peak/2, peak par hain. Bar radius 6px upar aur 2px neeche. Khaali ghante par 3px ki #EFE7DB bar. Har teesre ghante ka label dikhta hai.
Chalta hua run: naam, source, "Running" pill (spinner ke saath), progress bar (bronze aur sheen), aur checks ke chips.
11. Animations

Saari keyframes wimt.preset.ts me hain. Count-up useCountUp se hota hai: 300ms delay, 1.5s, ease-out cubic.

Kya	Animation	Time
Cards aate waqt	wimt-fade-up .8s	pipeline .06s, scorecard cards .12 / .18 / .24s
Bars	wimt-grow-x 1s	Coverage .4s aur .55s, Verdicts .7s, segments +.12s each
Rings aur trend line	wimt-draw 1.2s	.4s (ring), .5s (trend)
Factor dots	wimt-pop .45s	.9s + .1s per row
Run squares	wimt-pop	.85s + .07s each. In-progress par wimt-ring 2s ke baad repeat
Pipeline dots	wimt-flow 2.2s	lagataar
Hourly bars	wimt-grow-y .9s	.8s + .03s per hour

"Reduce motion" setting par count-up seedha final value dikhata hai, aur background ek still frame dikhata hai.

12. Silk waves background

Fixed canvas (pointer-events: none, z-0), aur content z-[1] par rehta hai. Ye 30 fps par chalta hai, devicePixelRatio max 2 leta hai, aur tab chhupne par ruk jaata hai.

Do ribbons:

{center .30, amplitude .16, lines 22, gap 7, speed .22, opacity 1}
{center .74, amplitude .10, lines 16, gap 8, speed −.17, opacity .7}

Har thread ke liye har 10px par y nikalta hai (u = x / width):

centre = H·(center + amplitude·sin(5.2u + 2·speed·t + 2.1·ri))
spread = (i − lines/2)·gap·(1 + .85·sin(3.1u − .35t + .12i + ri))
y = centre + spread + 4·sin(14u + .9t + .3i)
Mouse ya ungli ke paas y −= 26·exp(−dx²/30000 − dy²/26000)

Rang: har 5th thread (i % 5 === 2) gold rgba(196,146,40,.42·opacity) hai aur 1.5px moti hai. Baaki bronze rgba(138,90,43,.12·opacity) hain aur 1px moti hain.

13. Accessibility
Har section ka aria-label hai, aur rings aur trend line par role="img" aur aria-label diya gaya hai.
Range buttons par aria-pressed laga hai.
Har bar segment, square aur dot par title tooltip hai.
Colour ke saath hamesha text bhi diya gaya hai (legend, chip, pill), isliye sirf colour par depend nahi karna padta.
14. Done hone ka checklist (Devin ke liye)
npm run build bina error ke chale.
npm run check:scorecard "all checks passed" dikhaye.
Page ko 1440, 1000 aur 430px width par kholo, aur docs/screens/ ke screenshots se side by side milao:
Header, pipeline, 3 scorecard cards aur Active runs usi order me hain.
1000px par pipeline ke dono zones side by side hain, 01↔04, 02↔05, 03↔06 ek line me hain, aur kahin horizontal scroll nahi hai.
Scorecard 1440 aur 1000 par 3 columns me hai, aur 430 par 1 column me.
Teeno cards me head, headline, visual, support aur next step ki rows ek hi line par shuru hoti hain.
Data badal kar dekho ki text aur status khud badalte hain:
tracesMatched = 48 karo. Coverage me "none lost" aana chahiye, aur next step me sirf skipped units ki baat honi chahiye.
runs.failed = 0 karo. Reliability "Watch" ho jaana chahiye (kyunki 1 run cancelled hai), summary pills "1 needs action" aur "2 need review" ho jaane chahiye, aur next step "Find out why 1 run was cancelled before the next batch starts." ho jaana chahiye.
verdicts = {passed: 17, review: 0, failed: 0} karo. Quality "Healthy" ho jaana chahiye.
Refresh dabao: saare numbers 0 se count-up hone chahiye.



[Evaluation overview Decision view.zip](https://github.com/user-attachments/files/36283485/Evaluation.overview.Decision.view.zip)



