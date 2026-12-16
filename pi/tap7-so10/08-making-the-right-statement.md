---
layout: pi_article
issue_slug: "tap7-so10"
volume: 7
issue: "10"
year: 2023
slug: "08-making-the-right-statement"
section: "Toán của Bi"
title: "Making the right statement"
author: "Nghia Doan"
pages: "26-27"
lang: vi
permalink: /pi/tap7-so10/08-making-the-right-statement/
---

*Nghia Doan*[^1]

[^1]: Ottawa, Canada.

**Example (Angels and Demons).** On the Island of Knights and Liars, there are two types of people: the Knights, who always tell the truth, and the Liars, who always tell lies. On the day of the Festival of Life, some angels and demons visited the Island of Knights and Liars. It is known that the angels always tell the truth and the demons always lie.

It was a coincidence that Lan visited the island on that same day. She met someone who made a statement from which she could deduce that he was an angel (perhaps because he is really handsome).

What was the statement?

*Solution.* The statement is *I am not a Knight*. Neither a Liar, a Knight, nor a demon could make such statement. Thus the one who made the statement must be an angel.

**Example (Three-word question).** Four brothers named An, Binh, Chi, and Danh are quadruplets indistinguishable in appearance.

- An is an *accurate truth-teller*.
- Binh is an *inaccurate truth-teller*, meaning he is totally deluded in all his beliefs but always states honestly what he does believe.
- Chi is an *accurate liar*, meaning all of his beliefs are correct, but he lies about every one of them.
- Danh is an *inaccurate liar*, he is both deluded and dishonest, meaning he will try to give you false information but is unable to.

An and Binh are both married; the other two brothers are not. An and Chi are both rich; the other two brothers are not. One day you meet one of the brothers.

Your task to find out whether he is married by asking a three-word question. *For example, “Are you married?” would be such a question.*

*Solution.* One of the solutions would be *Are you rich?* Note that An and Binh both answer it with *Yes*, while Chi and Danh would answer with *No*. So if the answer is *Yes*, then that brother is married, otherwise he is unmarried.

Now, let’s modify the situation a little bit to make it more challenging. Let’s assume that on the Island of Knights and Liars, there are exactly three types of people: the Knights, who always tell the truth, the Liars, who always lie, and normals, who sometimes lie and sometimes tell the truth.

**Example (Marrying the right prince).** Mai visited the island and met three handsome princes. It is known that *one of them is a Knight, one of them is a normal, and one of them is a Liar*. It is known that the normal one is a *werewolf*, who used to devour people at full moon. It is also known that *the Liar is younger than the normal, and the normal is younger than the Knight*.

All three princes ask for Mai’s hand. She would agree for the Knight or even the Liar, but she wants to avoid the normal one at any cost. She can **only ask a single question** from *only one of the princes* who she can freely choose among the three, and the question can only be answered with *Yes* or *No*.

What would be her question?

*Solution.* First, let sort the princes by age,

$$\text{Knight} > \text{normal} > \text{Liar}.$$

Now, Mai can ask any of the princes, let say $$A$$, by pointing to the two princes, indicating them $$B$$ and $$C$$,

> Is $$B$$ older than $$C$$?

*Case 1:* if $$A$$ is a Knight. The answer is *Yes* if $$B$$ is normal, $$C$$ is a Liar; *No* if $$B$$ is a Liar, $$C$$ is normal.

*Case 2:* if $$A$$ is a Liar. The answer is *Yes* if $$B$$ is normal, $$C$$ is a Knight; *No* if $$B$$ is a Knight, $$C$$ is normal.

From the analysis of the answers in the first two cases, Mai can safely marry $$C$$ if the answer is *Yes*, and marry $$B$$ if the answer is *No*.

*Case 3:* if $$A$$ is a normal. It does not matter what he said. Mai can marry any of the other two.

**Example (Vampires in Transylvania).** In Transylvania, about half of the inhabitants are humans and the other half are vampires. An ongoing infection made some of the inhabitants insane. The rest are still sane. All inhabitants look pretty much alike. The only difference is the distinct behavior in belief and truth-telling:

1. sane humans make only true statements,
2. insane humans uncontrollably lie,
3. sane vampires always lie, and
4. insane vampires always tell the truth.

For example, if you ask the inhabitants whether the earth is round, a sane human knows the earth is round and truthfully says so, an insane human believes the earth is not round and says it is not round, a sane vampire knows the earth is round, but then lies and says it isn’t, and an insane vampire believes the earth is not round and then lies and says it is round.

Detective Benny goes to Transylvania. What question should he ask a Transylvanian to be answered with a *Yes* regardless of the type the inhabitant is?

*Solution.* The question *Do you believe you are a human?* will have *Yes* as an answer.

1. a sane human makes only true statements, so the answer must be *Yes*.
2. an insane human uncontrollably lies, he thought that he is not a human, so he lies, thus the answer must be *Yes*.
3. a sane vampire always lies, he knew that he is not a human, so he lies, thus the answer must be *Yes*.
4. an insane vampire always tells the truth, he thought that he is not a vampire, he tells the truth, hence the answer must be *Yes*.

Another cool solution is to ask *Are you truthful?*. It is interesting, but all of them will answer this question with a *Yes*.

### Vocabulary

- **angel** (n): thiên thần
- **demon** (n): quỷ dữ
- **lie** (n): lời nói dối
- **lie** (v): nói dối
- **liar** (n): kẻ nói dối
- **truth** (n): sự thật
- **truthful** (adj): trung thực
- **coincidence** (n): sự trùng hợp
- **knight** (n): hiệp sĩ
- **accurate** (adj): chính xác
- **sane** (adj): bình thường
- **insane** (adj): điên rồ
- **werewolf** (n): ma sói
- **vampire** (n): ma cà rồng
