# would you trust your watch?

i built a dataset of 124 reddit posts and comments to find out when people trust apple watch health data, when they share it, and when they turn it off. i coded every post myself, grouped the concerns into themes, and tested my reading against a python clustering model. the model mostly disagreed with itself, and that disagreement is part of the finding.

adapted from a group msc project. the reddit data is mine. i collected it, coded it, and built everything on this page myself.

people do not just use health data. they decide whether to trust it, share it, or turn it off. i read what they say when that trust breaks.

<div align="center">

<img src="assets/watch_radar.gif" width="420" alt="apple watch face showing the three most common themes from 124 reddit posts and comments, with one blip per post or comment and a radar sweep passing over them" />

</div>

each blip is one of the 124 posts or comments i coded. blips sit close together when my paraphrases used similar words. the three bright colours are the biggest themes. the dim blips are the other 47 posts. the colours mix because people rarely had only one concern. still version: [watch_radar.png](assets/watch_radar.png).

## why i did this

a watch knows things about your body that you might not know yourself. your heart, your sleep, maybe even what is said around it. so the real question is not whether the sensors work. it is whether people trust what the watch tells them, and whether they trust where that data goes next. if they do not, they turn features off, stop wearing it, or hand their data to someone else who will explain it. i wanted to hear how people actually talk about that, in their own words, before anyone designs another settings screen.

i picked 16 reddit threads from 2023 to 2026 and rewrote 124 posts and top comments in my own words. no usernames, no verbatim quotes, and the paraphrased dataset stays out of this repo, so nobody can search their way back to a person.

124 posts is enough to hear the language people use about trust. it is not enough to say how common each worry is among watch owners, so i treat the counts as a map of this sample. two threads drive the ranking, and 25 of the 35 items in the biggest theme came from one thread about a blood pressure alert. i keep them in because they show what a launch moment sounds like, but i would not rank themes for all watch users from this sample alone.

## what i found

i coded all 124 posts myself and forced one main theme per post, even when it raised several concerns. that was a deliberate choice, and it is where the themes start to leak into each other. counts show the main concern, not every mention.

![theme counts](assets/theme_counts.png)

| theme | what people meant | count |
|---|---|---:|
| i trust the pattern, not one reading | alerts and trends felt useful, single measurements felt shaky | 35 of 124 |
| is my watch listening to me? | new audio features made people worry about recording and consent | 25 of 124 |
| my doctor can see it. my insurer cannot. | sharing depended on who receives it | 17 of 124 |
| apple gives me numbers but never explains them | people wanted interpretation, not just measurements | 15 of 124 |
| do i trust apple with my health data? | people debated whether apple deserves trust as the company holding it | 14 of 124 |
| who else can see my health data? | people were unsure which people, apps, or companies had access | 10 of 124 |
| i cannot turn the tracking off | people felt collection continued without enough control | 7 of 124 |
| did not fit a theme | one post sat outside the other themes | 1 of 124 |

### patterns earned trust. single readings did not.

one person ignored the health features for years, then the watch flagged a heart pattern over several nights and they finally saw a doctor. that story captures the biggest theme. people trusted repeated patterns and alerts that proved useful. they were much less convinced by one-off numbers, especially calories.

### sharing depended on who receives it

a doctor was acceptable to many people. an insurer was not. people thought about who would receive the data, not which data type was being shared. that means the sharing decision starts before the settings screen.

### apple explained too little, so people went elsewhere

apple showed people numbers without saying what they meant. some responded by handing a full health export to third-party tools or ai chatbots. weak explanation created a new privacy risk.

## what i would change and measure

three decisions i would put in front of the team that owns health features and sharing settings, in this order.

- **explain the number where people see it.** add one plain sentence beside each health reading. measure outside exports, support questions, and whether people keep the feature on.
- **name who receives it before sharing.** show exactly who gets the data before confirmation. measure completed shares, cancelled shares, and changes to sharing settings.
- **make listening visible and opt-in.** show clearly when audio features are active. measure opt-in rate, opt-outs, complaints, and whether people keep the feature on.

these are testable responses to a small sample, not proven fixes.

## i tested my themes against an algorithm

after coding the posts myself, i used python to challenge my own grouping. tf-idf scored the words in each paraphrase, and kmeans tried grouping the posts into 5 to 10 clusters, seed 42 so the run repeats.

the clusters were messy. silhouette scores stayed between 0.023 and 0.028, close to zero, so the computer groups overlapped heavily. i did not use them to rename the themes. weak clusters do not prove my reading was wrong, and clean clusters would not have proved it was right. they told me the concerns overlap, which matched what i saw while coding. `data/processed/theme_by_cluster.csv` shows how my themes spread across the computer groups.

the notebook reproduces the counts and charts from the aggregated data in this repo. the original clustering ran on the withheld paraphrases, so the notebook shows the published results and a worked example of the scoring method instead.

## what this can and cannot claim

this dataset shows how 124 reddit posts and comments talked about trust. it does not estimate how common each concern is among apple watch users. reddit posters are self-selected, people post when something surprised or worried them, two threads supplied a large share of the sample, and paraphrasing removes tone and detail.

forcing one main theme per post made counting possible, but it understates how often concerns overlapped. i treat the themes as a map of concerns to investigate, not as separate types of user.

more detail is in [docs/methods_and_limits.md](docs/methods_and_limits.md).

## how i would run this again

i would rerun the same thread picking, paraphrasing, and coding rules before and after a major os update. that would show whether a new feature created a new concern, made an old concern louder, or changed the words people used. the listening theme only exists because a new audio feature launched, so a before-and-after run is exactly where this earns its keep.

a broader sample would test whether the biggest themes survive outside a few large threads. interviews and a survey could then check which concerns people raise unprompted and which only appear when asked directly.

the same questions apply to any product that collects personal data. who sees it, is it listening, can i stop it. the watch is just where i started. i want to apply the same approach to games next: who sees player data, whether voice chat is recorded, and what anti-cheat actually watches.

## provenance

adapted from a group msc project submitted in november 2026. i collected and coded the reddit dataset myself, then rebuilt this analysis and visualisation independently. the group's wider work is not included in this repo because it is not mine to show.

## explore the work

- `notebooks/01_reddit_themes.ipynb` reproduces the counts and charts from the aggregated data.
- `data/processed/theme_counts.csv` has the theme counts. `data/processed/theme_by_cluster.csv` shows how themes spread across computer groups.
- `docs/methods_and_limits.md` records the sampling, coding, privacy, and clustering decisions.
- `assets/watch_radar.gif` is the animated watch face. `assets/watch_radar.png` is the still version.

cameron.hill@city.ac.uk · [linkedin](https://www.linkedin.com/in/cameronh2601/)

🦈
