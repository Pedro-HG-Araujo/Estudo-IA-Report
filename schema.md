# Gerando Report HTML com IA

## Contextualizando sobre a base de dados
###  About the Dataset

As Generative AI tools like ChatGPT, Copilot, and Gemini become deeply embedded in academic life, understanding their **true impact on students** has never been more critical. This dataset provides a rich, multi-dimensional snapshot of student interactions with AI — spanning academic outcomes, behavioral patterns, institutional context, and psychological well-being.

Whether you're a researcher, educator, data scientist, or policymaker, this dataset offers fertile ground for exploring the **benefits and risks of AI adoption in higher education**.

---

###  Dataset Overview

|Property|Details|
|---|---|
|**Rows**|50,000 students|
|**Columns**|16 features|
|**Missing Values**|None (fully complete dataset)|
|**File Format**|CSV|
|**Target Variables**|`Post_Semester_GPA`, `Skill_Retention_Score`, `Burnout_Risk_Level`|

---

###  Column Descriptions

####  Identifier

|Column|Type|Description|
|---|---|---|
|`Student_ID`|Integer|Unique numeric identifier for each student (100001–150000)|

---

####  Academic Profile

|Column|Type|Description|
|---|---|---|
|`Major_Category`|Categorical|Student's field of study — `STEM`, `Business`, `Humanities`, `Medical`, `Arts`|
|`Year_of_Study`|Categorical|Academic standing — `Freshman`, `Sophomore`, `Junior`, `Senior`, `Graduate`|
|`Pre_Semester_GPA`|Float|GPA at the start of the semester (range: ~1.18 – 4.00)|
|`Post_Semester_GPA`|Float|GPA at the end of the semester (range: ~1.00 – 4.00) — **primary outcome variable**|

---

####  AI Usage Behaviour

|Column|Type|Description|
|---|---|---|
|`Weekly_GenAI_Hours`|Float|Average hours per week spent using Generative AI tools (0 – 40 hrs)|
|`Primary_Use_Case`|Categorical|Main purpose for which the student uses AI — `Copywriting/Drafting`, `Summarizing_Reading`, `Debugging/Troubleshooting`, `Ideation`, `Direct_Answer_Generation`|
|`Prompt_Engineering_Skill`|Categorical|Self-assessed proficiency in crafting effective prompts — `Beginner`, `Intermediate`, `Advanced`|
|`Tool_Diversity`|Integer|Number of distinct AI tools used (1–5)|
|`Paid_Subscription`|Boolean|Whether the student has a paid AI subscription (`True` / `False`)|

---

####  Study Behaviour

|Column|Type|Description|
|---|---|---|
|`Traditional_Study_Hours`|Float|Weekly hours devoted to traditional (non-AI) study methods (1 – ~36 hrs)|
|`Perceived_AI_Dependency`|Integer|Student's self-rated dependency on AI tools, on a scale of 1 (low) to 10 (high)|

---

####  Institutional Context

|Column|Type|Description|
|---|---|---|
|`Institutional_Policy`|Categorical|The institution's official stance on AI usage — `Allowed_With_Citation`, `Strictly_Ban`, `Actively_Encouraged`|

---

####  Mental Health & Well-being

|Column|Type|Description|
|---|---|---|
|`Anxiety_Level_During_Exams`|Integer|Self-reported exam anxiety score from 1 (minimal) to 10 (severe)|
|`Skill_Retention_Score`|Float|Score (0–100) measuring how well students retained learned skills post-semester|
|`Burnout_Risk_Level`|Categorical|Assessed burnout risk — `Low`, `Medium`, `High`|

---

###  Key Statistics

|Feature|Min|Mean|Max|
|---|---|---|---|
|Pre-Semester GPA|1.18|3.15|4.00|
|Post-Semester GPA|1.00|3.35|4.00|
|Weekly GenAI Hours|0.00|8.43|40.00|
|Traditional Study Hours|1.00|11.21|35.86|
|Skill Retention Score|10.78|75.80|100.00|
|Perceived AI Dependency|1|3.51|10|
|Anxiety Level|1|4.27|10|

---

### Potential Use Cases

This dataset supports a wide range of analysis and modelling tasks:

- **GPA Change Analysis** — How does AI usage correlate with academic improvement or decline?
-  **Burnout Prediction** — Build a classifier to predict `Burnout_Risk_Level` from study and AI habits.
-  **Skill Retention Modelling** — Does heavy AI reliance hurt long-term knowledge retention?
-  **Policy Impact Study** — Compare student outcomes under different institutional AI policies.
-  **Mental Health Insights** — Explore links between AI dependency, anxiety, and burnout.
-  **Major & Year-wise Trends** — Which disciplines benefit most (or suffer most) from AI adoption?

### - **Prompt Skill Premium** — Do students with advanced prompt engineering skills outperform others?

### Suggested Target Variables

|Goal|Target Column|
|---|---|
|Regression|`Post_Semester_GPA`, `Skill_Retention_Score`|
|Classification|`Burnout_Risk_Level`|
|Analysis|`Perceived_AI_Dependency`, `Anxiety_Level_During_Exams`|

---

### Feature Categories at a Glance

```asciidoc
AI_Student_Impact_Dataset
├── Identifier          → Student_ID
├── Academic Profile    → Major_Category, Year_of_Study, Pre/Post GPA
├── AI Behaviour        → Weekly_GenAI_Hours, Primary_Use_Case,
│                            Prompt_Engineering_Skill, Tool_Diversity,
│                            Paid_Subscription
├── Study Habits        → Traditional_Study_Hours, Perceived_AI_Dependency
├── Institutional       → Institutional_Policy
└── Well-being          → Anxiety_Level, Skill_Retention_Score,
                             Burnout_Risk_Level
```

---

### Data Quality

- **No missing values** across all 50,000 rows and 16 columns
- **Consistent encoding** for all categorical variables
- **Balanced representation** across majors, year levels, and policies

___

## As Respostas e Funcionalidades que o relatório deve possuir

- Realize uma análise cruzada e identifique grupos que mais sofrem por causa de uso da IA e os que menos sofrem
- Identifique pontos de atenção
- Avalie opções de filtros de segmentação para análise
- Adicione recursos visuais que auxiliem a identificar o contexto e o conteúdo tratado no relatório
- Leve respostas que sejam úteis para estudantes de psicologia

# Requisitos Importantes
-  Todo o conteúdo deve sem em português (pt-br)
-  Você deve gerar um arquivo que será aberto em navegador (HTML)
-  Os dados devem ser mantidos no arquivo csv e não no HTML, o HTML apenas irá consumir o csv, com o objetivo de não deixar os dados expostos diretamente no HTML.