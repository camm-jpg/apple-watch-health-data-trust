# methods and limits

## sample

124 paraphrased items from 16 reddit threads, 2023 to 2026, from r/applewatch, r/privacy, r/apple, and r/applewatchfitness. posts and top comments. no usernames recorded, no verbatim quotes. items from 2021 and 2022 were cut, since they predate advanced data protection in december 2022.

this is a pilot sample. it is a starting point for themes, not an estimate of how common a view is among apple watch users.

## tags and themes

each item was tagged beliefs, decisions, or trust, based on the project sub-questions. counts: beliefs 48, decisions 34, trust 42.

themes were grouped by reading the paraphrases. seven themes, one ungrouped item about anxiety from health monitoring. an item could fit two themes, it was placed in one primary theme.

## python cross-check

original coursework script: scikit-learn tf-idf on the paraphrase text, top 200 words, then kmeans for k = 5 to 10, seed 42, 10 starts per k. silhouette scores 0.023 to 0.028.

a silhouette near 1 means clean separate groups. near 0 means groups overlap. these scores are near 0, so clusters were used as a cross-check only. themes were not changed to match clusters.

the k = 6 run is the one summarised in `data/processed/cluster_summary.csv`. cluster sizes: 7, 20, 30, 26, 29, 12. the 20 item cluster was mostly blood pressure items from theme 4. the 26 item cluster included 10 listening items from theme 7. the 30 item cluster included 13 items from themes 3 and 6.

the notebook in this repo does not rerun the 124 items. it works from the aggregated counts, and uses three made-up sentences to show the tf-idf idea in plain steps.

## what is not in this repo

the paraphrased dataset, thread urls, and interview material stay out. aggregated counts only.

## limits

- small sample, 16 threads, two large threads carry whole themes.
- reddit is a self-selected sample. strong experiences get posted, ordinary use does not.
- paraphrasing is interpretation. another reader might group some items differently.
- top comments only on some threads. collapsed replies were not expanded, and a few comments were truncated in page view.
- themes describe this sample. frequency in the sample is not importance in the population.
- clustering on short paraphrases with shared vocabulary gives weak separation. weak clusters do not prove the themes are wrong, and clean clusters would not prove them right.

## next steps

bigger sample with the same rules, more subreddits, then comparison against interviews and survey responses. the group project already began the cross-source comparison.
