---
type: index
updated: 2026-12-17
---

# ☕ The Tea Party

Pull up a chair, girl. This is a curated library of **women in tech today**: the builders, researchers, and advocates shaping the conversation right now. Each guest has her stories, a short quote or two, and **🔮 how I think she thinks**, my perceived profile of her public work. Every line is tagged 🟢 *she said it* or 🟡 *my read*.

You'll find them all through the research, too. Whenever a theme or a tree node touches someone's work, she's linked by name.

## Who's at the table

| Seat | Guest | Known for | Shows up at |
|---|---|---|---|
| 🛠️ builder | [[tanya-reilly\|Tanya Reilly]] | Naming "glue work" | [[evidence-gap]] |
| 🛠️ builder | [[lara-hogan\|Lara Hogan]] | What sponsorship actually looks like | [[sponsorship-gap]] |
| 📣 advocate | [[reshma-saujani\|Reshma Saujani]] | Girls Who Code, "bravery, not perfection" | [[pipeline-and-education]], [[evidence-gap]] |
| 📣 advocate | [[brenda-darden-wilkerson\|Brenda Darden Wilkerson]] | President & CEO of AnitaB.org; Computer Science for All | [[pipeline-and-education]], [[exposure-gap]], [[sponsorship-gap]] |
| 🔬 researcher | [[anjalie-field\|Anjalie Field]] | Studying how AI performs for different people | [[ai-and-the-future-of-women-in-tech]], [[hiring-and-promotion-bias]] |
| 🔬 researcher | [[lissa-matyas\|Lissa Matyas]] | ICTC; AI exposure is concentrated in women's jobs | [[ai-and-the-future-of-women-in-tech]], [[pipeline-and-education]] |
| 📣 advocate | [[julie-chatterjee\|Julie Chatterjee]] | Group CEO of Northmill Bank; breaking down technical gatekeeping | [[ai-and-the-future-of-women-in-tech]], [[exposure-gap]], [[sponsorship-gap]] |
| 📣 advocate | [[vanessa-vallely\|Vanessa Vallely]] | Co-founder of WeAreTechWomen; co-author of the Lovelace Report; "It's not about fixing women" | [[pipeline-and-education]], [[ai-and-the-future-of-women-in-tech]], [[exposure-gap]], [[hiring-and-promotion-bias]], [[sponsorship-gap]] |
| 📣 advocate | [[anne-marie-imafidon\|Anne-Marie Imafidon]] | Women in Tech Envoy; Stemettes co-founder; changing the whole pipeline | [[workplace-policy]], [[pipeline-and-education]] |
| 📣 advocate | [[tara-chklovski\|Tara Chklovski]] | Founder and CEO of Technovation; teaching girls to build technology | [[ai-and-the-future-of-women-in-tech]], [[pipeline-and-education]] |
| 🔬 researcher | [[mary-anne-williams\|Mary-Anne Williams]] | AI researcher — UNSW chair, founder of the UNSW Business AI Lab; first Chief AI Scientist at Commonwealth Bank | [[ai-and-the-future-of-women-in-tech]] |
| 🔬 researcher | [[beatrice-magistro\|Beatrice Magistro]] | Assistant professor of AI governance; the peer-reviewed test of why women are more skeptical of AI | [[ai-and-the-future-of-women-in-tech]], [[evidence-gap]] |
| 📣 advocate | [[freada-kapor-klein\|Freada Kapor Klein]] | Founding partner, Kapor Capital; fifty years of naming what tech's power protects | [[hiring-and-promotion-bias]] |
| 🔬 researcher | [[kenza-elass\|Kenza Elass]] | The PNAS audit: AI resume tools penalise women in male-dominated jobs — on average, not at all | [[ai-and-the-future-of-women-in-tech]], [[hiring-and-promotion-bias]] |
| 🔬 researcher | [[nadja-born\|Nadja Born]] | The audit: AI negotiation coaches tell women to ask for less — $5,820 less | [[ai-and-the-future-of-women-in-tech]], [[hiring-and-promotion-bias]] |
| 🔬 researcher | [[elena-doldor\|Elena Doldor]] | The sponsorship report: less than a quarter of sponsorship relationships are the reciprocal kind that moves promotions | [[sponsorship-gap]] |
| 🔬 researcher | [[zehra-chatoo\|Zehra Chatoo]] | The AI judgment penalty: same CV, only the name changed — her competence doubted twice as often | [[ai-and-the-future-of-women-in-tech]], [[hiring-and-promotion-bias]] |
| 📣 advocate | [[karen-blake\|Karen Blake]] | Lovelace Report co-author; "warm jumpers for a cold climate" | [[hiring-and-promotion-bias]], [[ai-and-the-future-of-women-in-tech]] |
| 🛠️ builder | [[thenmozhi-radhakrishnan\|Thenmozhi Radhakrishnan]] | Cognizant D&I India lead; Shakti lifecycle framework — "Mentorship offers guidance; sponsorship creates opportunity" | [[sponsorship-gap]] |
| 🔬 researcher | [[judy-wajcman\|Judy Wajcman]] | Sociologist of gender and technology; the familiarity mechanism behind VC's gender gap — "bet on the jockey, not on the horse" | [[organizational-measurement]] |
| 🔬 researcher | [[feryal-erhun\|Feryal Erhun]] | Co-author of the Women in Finance Charter Blueprint's "gender-intentional AI" pillar; AI deployment as a non-delegable CEO decision | [[ai-and-the-future-of-women-in-tech]], [[hiring-and-promotion-bias]] |
| 📣 advocate | [[martha-lane-fox\|Martha Lane Fox]] | Co-founder of lastminute.com; former UK Digital Champion; founder of Doteveryone — "deeply, deeply dishonest" | [[hiring-and-promotion-bias]] |
| 🔬 researcher | [[ulrika-sultan\|Ulrika Sultan]] | Competence must be recognised to count — engineers watching girls work | [[pipeline-and-education]], [[evidence-gap]] |
| 🛠️ builder | [[samantha-wong\|Samantha Wong]] | Blackbird first employee to co-CEO; credit, recorded | [[sponsorship-gap]], [[organizational-measurement]] |
| 🔬 researcher | [[wendy-cukier\|Wendy Cukier]] | Academic Director, Women Entrepreneurship Knowledge Hub; professor, TMU — women-owned businesses "outperform businesses owned by men in profitability" | [[organizational-measurement]] |

| 🛠️ builder | [[dawn-dobras\|Dawn Dobras]] | Co-founder/GP of Capital F; $17M fund, over 80% women LPs | [[organizational-measurement]] |
| 📣 advocate | [[dinah-davis\|Dinah Davis]] | Founder of Code Like A Girl; Women Rising weekly count, Rising list 13 → 34 women | [[exposure-gap]] |
| 🛠️ builder | [[valeria-de-brito\|Valéria de Brito]] | SAP Brasil innovation/AI executive, Latin America and Caribbean; intern to regional AI agenda | [[hiring-and-promotion-bias]], [[ai-and-the-future-of-women-in-tech]] |

```dataview
TABLE seat AS "Seat", known_for AS "Known for", why_ids AS "Tree nodes"
FROM "wiki/the-tea-party"
WHERE type = "guest"
SORT seat ASC, file.name ASC
```

## The seats
- 🛠️ **Builders** are women working in tech.
- 🔬 **Researchers** are women in tech who study gender, careers, and sponsorship in tech.
- 📣 **Advocates** founded or lead women-in-tech orgs and movements.

Historical women and pioneers don't get a seat. They're well documented elsewhere. But their stories still teach us, so they live in [[case-studies]], alongside any other woman whose story the research uses as an example.

## 🆕 Just arrived
New voices that the learning bot spots in recent news and events arrive with `status: brewing`, and the curator decides whether they keep their seat.

```dataview
LIST known_for
FROM "wiki/the-tea-party"
WHERE type = "guest" AND status = "brewing"
SORT file.ctime DESC
```

## Who's next?
Know a woman who belongs at this table? Open an issue or PR with a link to her interview, talk, or writing.
