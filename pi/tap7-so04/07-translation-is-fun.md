---
layout: pi_article
issue_slug: "tap7-so04"
volume: 7
issue: "4"
year: 2023
slug: "translation-is-fun"
section: "Toán của Bi"
title: "Translation is fun"
author: "Nghia Doan"
pages: "25-27"
lang: vi
permalink: /pi/tap7-so04/translation-is-fun/
---

*Nghia Doan*[^1]

In this article, we introduce an application of graph theory to pattern recognition.

**Exercise (Phrase matching).** Match the Vietnamese phrases in the left column to their English translations in the right column of the table below.

| # | Vietnamese | Letter | English |
| :--- | :--- | :--- | :--- |
| 1 | băng | A | bouquet (a bunch of flowers) |
| 2 | bó | B | chalk |
| 3 | bó hoa | C | circle |
| 4 | cánh hoa | D | cluster |
| 5 | đá | E | detour |
| 6 | đá lửa | F | fire |
| 7 | đá phấn | G | flint (a stone used to make sparks) |
| 8 | đường | H | flower |
| 9 | đường vòng | I | ice |
| 10 | hoa | J | iceberg |
| 11 | lửa | K | mountain |
| 12 | mở | L | petal |
| 13 | mở đường | M | pollen |
| 14 | mở mắt | N | powder |
| 15 | núi | O | road |
| 16 | núi băng | P | rock |
| 17 | núi lửa | Q | tear (as in teardrop) |
| 18 | nước đá | R | to make aware |
| 19 | nước mắt | S | to open |
| 20 | phấn | T | to pave the way |
| 21 | phấn hoa | U | volcano |
| 22 | vòng | V | wreath |
| 23 | vòng hoa | | |

*Solution.* We use a graph theory approach from the point of view of an English speaker to solve the problem.

First, notice that the Vietnamese phrases above are single-word and double-word phrases. We construct a graph as follows: each phrase is represented by a vertex; an edge connects a single-word phrase and a double-word phrase where the latter contains the former. See the graph below.

![Graph of Vietnamese phrases](/public/pi/tap7-so04/figures/fig13-graph-vietnamese.svg)

*Graph of Vietnamese phrases*

In plain words, the graph of Vietnamese phrases represents connections in *shared meaning* between the connected phrases. Similarly, we connect the English phrases such that, in each connected phrases, the meaning of one phrase is contained in the meaning of the other. We obtain the graph of English phrases below.

![Graph of English phrases](/public/pi/tap7-so04/figures/fig14-graph-english.svg)

*Graph of English phrases*

Comparing the resulting graphs, only the $$5$$-vertex subgraphs (*phấn hoa, vòng hoa, cánh hoa, bó hoa, hoa*) and (*bouquet, petal, pollen, wreath, flower*), are *isomorphic* (that is to say, they are the same graphs). Therefore, *hoa* = *flower*. Observe that the relation between *pollen* and *powder* implies that *powder* is *phấn*. The rest of the vertices can then be paired up *petal* – *cánh hoa*, *bouquet* – *bó hoa*, *pollen* – *phấn hoa*, *wreath* – *vòng hoa*. Thus *bó* – *cluster* and *chalk* – *đá phấn*. Similarly, the paths (*băng – núi băng – núi – núi lửa – lửa – đá lửa – đá – nước đá*) and (*ice – iceberg – mountain – volcano – fire – flint – rock*) are very much alike. In addition, the relation of *đá – đá phấn* is similar to *rock – chalk*, and so both *nước đá* and *đá* mean *ice*. Similarly, the paths (*vòng – đường vòng – đường – mở đường – mở*) and (*to open – to pave the way – road – detour – circle*) are very much alike.

Following the same arguments, we can fill up the table below.

| # | Vietnamese | Literal meaning | Answer | English |
| :--- | :--- | :--- | :---: | :--- |
| 1 | băng | ice | I | ice |
| 2 | bó | cluster | D | cluster |
| 3 | bó hoa | flower cluster | A | bouquet |
| 4 | cánh hoa | flower wing | L | petal |
| 5 | đá | rock | P | rock |
| 6 | đá lửa | fire rock | G | flint |
| 7 | đá phấn | powder rock | B | chalk |
| 8 | đường | road | O | road |
| 9 | đường vòng | circle road | E | detour |
| 10 | hoa | flower | H | flower |
| 11 | lửa | fire | F | fire |
| 12 | mở | to open | S | to open |
| 13 | mở đường | to open a road | T | to pave a way |
| 14 | mở mắt | to open eyes | R | to make aware |
| 15 | núi | mountain | K | mountain |
| 16 | núi băng | ice mountain | J | iceberg |
| 17 | núi lửa | fire mountain | U | volcano |
| 18 | nước đá | rock water | I | ice |
| 19 | nước mắt | eye water | Q | tear |
| 20 | phấn | powder | N | powder |
| 21 | phấn hoa | flower powder | M | pollen |
| 22 | vòng | circle | C | circle |
| 23 | vòng hoa | flower circle | V | wreath |

---

### Vocabulary

- **Approach**: (dt) cách tiếp cận (cách làm)
- **Connect**: (đt) kết nối
- **Connection**: (dt) mối liên hệ
- **Graph**: (dt) đồ thị
- **Introduce**: (đt) giới thiệu
- **Pattern**: (dt) quy luật
- **Phrase**: (dt) cụm từ
- **Recognition**: (dt) sự phát hiện
- **Share**: (đt) chia sẻ
- **Vertex**: (dt) đỉnh

[^1]: Ottawa, Canada.
