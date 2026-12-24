# Final report — [Project title]

**Team** [Names]  
**Research question** [What question will your analysis answer?]  
**Video** [Link or embed your five-minute presentation for the decision maker.]

> Use this README as your team's final report. Replace the prompts and sample graphics with your own work. Check Canvas for the assignment instructions, rubric, and deadlines. The report is due before the video.

## Project requirements

The report is worth **80 points**. GitHub collaboration and repository functionality are worth **20 points**. The two draft checkpoints are ungraded opportunities for feedback. Check Canvas for presentation grading and submission details.

### Choose a topic and submit it on Canvas for approval

- **Original question.** Identify a real decision, propose a focused question, and explain which data sources you will merge, how they fit together, and which course tools you plan to use.
- **Course data.** Choose a question from the assignment annex. Combine Iowa liquor sales from 2012–2016 with American Community Survey data at the appropriate geographic level. Check for places that appear in only one source before deciding how to handle them.

### Plan your submissions

Use your team’s public GitHub repository for both drafts and the final report. Replace `#` in the checkpoint names with your team number.

| Milestone | What to submit |
| --- | --- |
| Checkpoint 1 · `Team_#Checkpoint_1.0` | Push the latest working files and a Markdown update covering the eight tasks below. Describe each member’s contributions, what worked well on GitHub, and any challenges. |
| Checkpoint 2 · `Team_#Checkpoint_2.0` | Update the first checkpoint materials. Show substantial progress on the research question and include preliminary results for your excursion. |
| Final report | Create a named final branch. Publish the completed Markdown report with the data, code, and figures needed to reproduce the analysis. |
| Video | Record a five-minute briefing for the decision maker. Explain the question, show the most important evidence, and present your recommendation. Add the video link above when ready. |

### Eight tasks to track

For each checkpoint, mark completed tasks and briefly describe progress or next steps for those still underway.

- [ ] Propose the research topic.
- [ ] Set up the team repository and agree on a GitHub workflow.
- [ ] Merge multiple data sources and demonstrate how the merge works.
- [ ] Visualize the data in Tableau, R, Python, or a combination.
- [ ] Calculate meaningful summary statistics or key performance indicators (KPIs).
- [ ] Submit both progress drafts on their assigned dates.
- [ ] Record the five-minute presentation.
- [ ] Publish the final Markdown report on GitHub.

> **Template tip** — Keep the checklist in your checkpoint drafts. Remove these instructions and sample graphics from the final report.

![Sample GIF to replace before submission](images/doge-i-see-you.gif)

## Introduction (5 points)

Identify the decision maker, the organization, and the decision they face. Explain why the question matters now and how the available choices could affect the organization and the broader community.

## Data summary (5 points)

Describe the source, time period, and population covered by the data. Explain what one row represents. Summarize the variables that matter to your question and explain how features such as missing values or uneven group sizes shaped your analysis.

### How the datasets fit together

Identify the fields used to match records and the unit of observation after the merge. A useful check is to compare row counts before and after joining. Explain any unmatched records or duplicated values that could affect your results.

| Measure | Definition and units | Result | Why it matters |
| --- | --- | ---: | --- |
| [KPI] | [Include the denominator for a rate] | [Value] | [Connection to the question] |

## Data analytics (50 points)

Organize this section around your findings. For each finding, describe the method, show the evidence, and explain what the result tells the decision maker. Use descriptive headings, label axes and units, and discuss what the aggregate results reveal or obscure.

### [Main finding]

Report the size of the difference or trend. Give readers a baseline so they can judge whether the result matters.

![Example chart for the main finding](images/ttest_vol-01.png)

*Figure 1. Replace this caption with the key comparison and its magnitude.*

### [Excursion — what changes under a different assumption?]

Choose one change to the baseline analysis, such as a different time period or subgroup. Explain why you chose it, repeat the analysis, and compare the results. Does your answer change?

For example, if you ranked Iowa counties by total sales, rank them again by sales per resident. Identify which counties moved the most and explain why the decision maker might care. This is one possible excursion. Choose a comparison that fits your question.

![Example chart for the excursion](images/ttest_bach_new-01.png)

*Figure 2. Explain how this result compares with Figure 1.*

### Software and visualization

Discuss one advantage and one challenge of using your chosen software for this analysis. If you use Tableau, include both a dashboard link and screenshots so readers can see the relevant views directly in the report.

[Example Tableau dashboard](https://public.tableau.com/app/profile/marc.chale/viz/tableauclassactivityextractconnection/Dashboard1)

## Conclusion (10 points)

Briefly summarize your approach and answer the research question using your strongest evidence. Save policy recommendations for the next section.

### Limitations

Identify the most important limitation of your data or method. Explain how it affects the conclusions you can draw.

### Future work

Describe a follow-up analysis or new data source that would address that limitation.

## Policy recommendation (10 points)

Recommend a specific action to the decision maker. Cite the finding that supports it, describe the immediate and downstream effects, and weigh the expected benefits against the risks.

## Reproducing the analysis

### Repository functionality (10 points)

Include all analysis code and supporting files your team used. Fill in the steps below so a teammate can reproduce your results from a fresh clone without renaming files or editing local paths.

1. **Set up the software.** List the software versions, packages, and installation commands.
2. **Locate the inputs.** Identify the data files and their paths relative to the repository root.
3. **Run the analysis.** Give the exact commands or notebook execution order, starting from the repository root.
4. **Check the results.** Name the expected outputs and give one value or figure a reader can verify against the report.

Use clear file and directory names. Include the required data and supporting files in the repository. Before submission, have a teammate try these instructions from a fresh clone and check that the figures display on GitHub.

### Version control (10 points)

Commit meaningful changes frequently throughout the project. Preserve the two checkpoint branches and a named final branch. Summarize each member’s contributions and describe a success and a challenge your team encountered while collaborating on GitHub.

Write commit messages that explain each change. For example, `Compare subgroup estimates with the full sample` tells a reviewer what changed more clearly than `Update notebook`.
