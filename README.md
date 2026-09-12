# Healthy-Diet-Plan-for-Week-RTCFR-Prompt
Healthy Diet Plan for Week using RTCFR prompt to get the better from LLM models.
Healthy-Diet-Plan-for-Week-RTCFR-Prompt

A prompt engineering exercise using the RTCFR framework to generate a structured, week-long healthy meal plan from an LLM.

The point of the exercise is not the meal plan itself — it is demonstrating that a well-structured prompt produces consistent, well-formatted, usable output on the first attempt, instead of the vague paragraph you get from a one-line request like "give me a healthy diet plan".

What is RTCFR?

RTCFR is a prompt structuring framework. Each letter is a section you deliberately write into the prompt:

Letter	Section	Purpose
R	Role	Tell the model who it should be — e.g. a registered dietitian specialising in South Indian cuisine
T	Task	State the single, specific job to be done
C	Context	Supply the background the model needs — cuisine, dietary restrictions, goals, constraints
F	Format	Specify exactly how the output should be shaped — table, columns, word limits
R	Rules	Set the boundaries — what to include, what to avoid, tone, length

Skipping any one of these is usually what causes a disappointing answer. Format in particular is what turns a wall of prose into a table you can print and stick on the fridge.

The prompt
<!-- TODO: paste the actual RTCFR prompt used to generate the plan -->
text
Role:
Task:
Context:
Format:
Rules:
The output

Healthy_Meal_Planner_RTCFR__Assignment.pdf contains the generated plan as a single table with seven rows, one per day, and five columns:

Breakfast
Lunch
Evening Snack
Dinner
Health Benefit — a one-line rationale for that day's combination
Sample rows
Day	Breakfast	Lunch	Evening Snack	Dinner	Health Benefit
Monday	2 Idlis with Sambar	Brown Rice, Sambar & Vegetable Poriyal	Sprouts Salad	Vegetable Soup with 2 Chapatis	High protein and fiber for better digestion and weight loss
Wednesday	Oats Vegetable Porridge	Red Rice, Spinach Dal & Cabbage Poriyal	Apple	Vegetable Khichdi with Cucumber Salad	Rich in fiber, vitamins, and minerals
Sunday	Pongal with Sambar	Chapati with Channa Masala	Buttermilk & Cucumber Slices	Ragi Balls with Vegetable Kurma	High protein and fiber to support healthy weight loss

The plan is South Indian vegetarian throughout, leaning on millets, ragi, red and brown rice, dals, and traditional preparations — idli, dosa, upma, poha, poriyal, khichdi, kurma.

What the framework produced

Reading the output back against the framework shows what each section bought:

Role gave it the regional food vocabulary — poriyal, kurma, chilla, pongal — rather than generic "grilled chicken and quinoa" filler
Context kept every meal vegetarian and South Indian without needing a correction pass
Format produced a clean, uniform table with the same five fields for all seven days
Rules kept the Health Benefit column to a single tight line instead of a paragraph per day
Project structure
Healthy-Diet-Plan-for-Week-RTCFR-Prompt/
├── Healthy_Meal_Planner_RTCFR__Assignment.pdf   # Generated 7-day plan
└── README.md
Possible next steps
Add the prompt itself as prompt.md so the exercise is reproducible
Run the same prompt across several models and compare the outputs side by side
Add a "before" version — the same request as a one-line prompt — to show the contrast
Vary one section at a time (drop Format, drop Role) to isolate what each contributes
Convert the plan to a machine-readable format such as CSV or JSON.

Disclaimer

This meal plan is LLM-generated output from a prompt engineering exercise. It is not nutritional or medical advice, and it has not been reviewed by a dietitian. Anyone with specific dietary needs or health conditions should consult a qualified professional.
