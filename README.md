# would you trust your watch?

group msc project. my part was reading 124 reddit posts and comments about apple watch health data, grouping them into themes, then checking those themes with python.

people do not just use health data. they decide whether to trust it, share it, or turn it off. i read what they say when that trust breaks.

<div align="center">

<img src="assets/watch_radar.gif" width="420" alt="apple watch face showing the three most common themes from 124 reddit posts and comments, with one blip per post or comment and a radar sweep passing over them" />

</div>

each blip is one post or comment. blips that sit close together use similar words. bright colours match the three themes on the watch face. the colours mix together instead of sitting in separate groups, because most people were worried about more than one thing at once. the sweep is just the radar look, it does not encode anything. still version: [watch_radar.png](assets/watch_radar.png).

## why i did this

a watch knows things about your body that you might not know yourself. your heart, your sleep, maybe even what is said around it. so the real question is not whether the sensors work. it is whether people trust what the watch tells them, and whether they trust where that data goes next. if they do not, they turn features off, stop wearing it, or hand their data to someone else who will explain it. i wanted to hear how people actually talk about that, in their own words, before anyone designs another settings screen.

i read 16 reddit threads from 2023 to 2026 and paraphrased 124 posts and top comments in my own words. no usernames, no verbatim quotes, and the paraphrased dataset is not in this repo, so nobody can search their way back to a person.

124 is a starting point. this is a pilot sample, not a survey of apple watch users. counts below describe this sample only, and some themes lean on one or two big threads. all 25 listening items came from two threads, and 25 of the 35 items in the biggest theme came from one thread about a blood pressure alert.

## themes from reading

i grouped the items into themes by reading them. each item got one main theme, even when it touched several. that forced choice is part of why the blips above mix.

![theme counts](assets/theme_counts.png)

| theme | count |
|---|---:|
| one number lies. a whole week doesn't. | 35 of 124 |
| wait, is it listening to me? | 25 of 124 |
| i'll share it. but i choose who. | 17 of 124 |
| apple shows the number, not what it means | 15 of 124 |
| is apple actually the safe one? | 14 of 124 |
| who can even see this stuff? | 10 of 124 |
| i can't stop it collecting | 7 of 124 |
| ungrouped | 1 of 124 |

one person ignored the health features for years, then the watch flagged a heart pattern over several nights and they finally saw a doctor. that is the biggest theme in one story. trust comes from the pattern and the alert being right, not from any single number being exact. calories get much less trust than sleep or heart patterns.

sharing works the same way. a doctor is fine for a lot of people. an insurer is not. people think in recipients, not data types, and the settings screen is not where that decision really happens.

there is also a meaning gap. apple shows numbers without saying what they mean, so people hand a full health export to third-party tools or ai chatbots to get an explanation. that trade is its own privacy problem.

## what i would test next

these are hypotheses from a pilot, not findings. if i worked on this product, these are the decisions i would put in front of the team that owns health features and sharing settings.

- put a plain sentence next to every health number, then measure whether people export their data to outside tools less often.
- when someone shares health data, show exactly who gets it before they confirm. measure completed shares and cancelled shares.
- make it obvious when audio features are active, and opt in rather than opt out. measure opt-outs and whether people keep the feature on.

## python cross-check

after the themes, i ran a python check. tf-idf turned the words in each paraphrase into scores. kmeans grouped items by those scores, trying 5 to 10 groups, seed 42 so the run repeats.

the groups were weak. silhouette scores were 0.023 to 0.028, close to zero, which means the clusters overlap a lot. weak clusters do not prove the themes are wrong, and clean clusters would not prove them right. so the clusters did not change the themes. they were a check on the reading, and the reading held up better.

![cluster map](assets/cluster_map.png)

this map colours the same 124 items by cluster instead of theme, which is why the colours mean something different here. if the clusters were clean, each colour would sit in its own patch. they do not. one cluster did line up with the blood pressure items, and one with the audio and listening items. the rest were loose. `data/processed/theme_by_cluster.csv` has the counts behind that.

the notebook in this repo is a simplified redo from the aggregated counts. it shows the theme maths and a tiny made-up example of how tf-idf scoring works. the original coursework script used scikit-learn on the paraphrases.

## my part and the group part

group project, submitted 22 november 2026 as msc coursework. my contribution was leading the reddit analysis, paraphrasing and tagging the 124 items, grouping the themes, running the python clustering check, interviewing one participant, and comparing themes across the reddit, interview, and survey material. the listening theme only showed up on reddit, not in interviews, which is worth knowing before anyone builds on it. the wider project, including the other interviews, survey, and design work, was the group's.

the same trust questions show up in games. who sees my telemetry, is voice chat recorded, what does anti-cheat actually watch. that is the research i want to do next.

## limits

- 124 items from 16 threads is small, and big threads weigh heavy, as noted above.
- reddit posters are not apple watch users in general. people post when something surprised or worried them.
- paraphrases lose tone and detail. themes are one reading of the items, grouped by hand, one main theme per item.
- this part is secondary data only. nobody was asked anything directly in the reddit analysis.
- clusters were weak, so no claim rests on them.

more detail is in [docs/methods_and_limits.md](docs/methods_and_limits.md).

## how this scales

the method is the repeatable part. paraphrase, tag, group into themes, check with python. the same steps could run again after every os update or new health feature, and the themes could be compared over time instead of described once. the listening theme only exists because a new audio feature launched, so a before-and-after run is exactly where this earns its keep.

a bigger sample, more threads and more subreddits with the same rules, would let a team decide which themes are stable and which were one loud thread. checking against interviews and a survey would show which concerns people raise unprompted and which only appear when asked.

the same questions apply to any product that collects personal data. who sees it, is it listening, can i stop it. the watch is just where i started.

## files in this repo

- `README.md` is this page.
- `notebooks/01_reddit_themes.ipynb` redoes the counts and charts in beginner python, plus a small tf-idf example.
- `assets/watch_radar.gif` is the watch face at the top. `assets/watch_radar.png` is a still frame.
- `assets/theme_counts.png` is the theme chart. `assets/cluster_map.png` is the cluster map in the python section.
- `data/processed/theme_counts.csv` has theme counts and shares.
- `data/processed/cluster_summary.csv` has the k = 6 cluster sizes.
- `data/processed/theme_by_cluster.csv` shows how themes spread across clusters.
- `docs/methods_and_limits.md` explains method choices and limits.
- `requirements.txt` lists the python packages the notebook needs.
- `.gitignore` keeps raw data and local files out of git.

## say hi

cameron.hill@city.ac.uk · [linkedin](https://www.linkedin.com/in/cameronh2601/)

🦈
