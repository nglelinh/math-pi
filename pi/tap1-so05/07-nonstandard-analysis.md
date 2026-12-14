---
layout: pi_article
issue_slug: "tap1-so05"
volume: 1
issue: 5
year: 2017
slug: nonstandard-analysis
section: "Đường vào toán học"
title: "A radically elementary introduction to nonstandard analysis"
author: "Bruno Dinis"
pages: "34–37"
lang: vi
permalink: /pi/tap1-so05/nonstandard-analysis/
---

**Vũ Hà Văn:** *Các độc giả của Pi, từ bé, đã quá quen với việc giải toán. Giải toán là làm bài tập, từ bài tập về nhà, đến bài thi học sinh giỏi các thể loại. Bạn ngồi xuống, đọc đầu bài, a ha bài này là hình tổ hợp, bài này lượng giác, bài này là bất đẳng thức, làm đúng làm hay vừa cảm thấy thú vị sung sướng, vừa có huy chương vàng, bạc, đồng về treo đầy nhà.*

*Nghiên cứu toán thì khác. Nó là một quá trình, một chặng đường. Câu hỏi đầu tiên đặt ra không phải là giải bài toán này thế nào, mà tại sao lại phải giải nó. Nhiều trường hợp, xác định được bài toán để giải cũng đã là một phần lớn của vấn đề. Bài toán cần được đặt vào trong một bức tranh lớn hơn, có ý nghĩa cụ thể, cũng như một bộ phận quan trọng của động cơ trong một cỗ xe lớn. Có được bước đó, việc làm toán mới có ý nghĩa.*

*Mục đích của "Đường vào Toán học" là giúp bạn bước những bước khởi đầu trên con đường này. Ở cuối đường sẽ không có huy chương, mà phần thưởng lớn nhất cho bạn là cảm nhận về thông điệp đích thực của Toán học.*

*Đề tài nghiên cứu của Chuyên mục kỳ này được đề xuất bởi Bruno Dinis, Đại học Lisbon, nghiên cứu sinh sau tiến sĩ tại Đại học Thăng Long, email: bmdinis@fc.ul.pt.*

Around 30 years have passed since Edward theory in the conventional way, i.e. th Nelson published his book on probability measure theory, Nelson proposes elem theory [REPT]. In that book, instead finite probability spaces and a "tiny of giving the foundations of probability nonstandard analysis". The main goal 

34 Tap chi Pi Tap 1865 Thang £

paper is to motivate and explain this “tiny bit”. Let us start with some historical context. Nonstandard Analysis was founded by Abraham Robinson in [RobinonNSA; Robinsonbook] giving, for the first time, a correct treatment of infinitesimals. This was indeed a great achievement because infinitesimals had been present in mathematics in one way or the other since Archimedes’s The Method of Mechanical Theorems, without having a proper and rigorous formulation. Nevertheless, Robinson’s original treatment of infinitesimals seemed overcomplicated. For this reason, Robinson and Elias Zakon later gave a purely settheoretical approach using model theory and superstructures [RobinsonZakon]. In the same book, Georg Kreisel [kreisel] raised the following questions!: 1. Is there a simple formal system (in the usual sense, that is, with a recursive, preferably finite, list of rules and axiom schemata) in which existing practice of nonstandard analysis can be codified? And if the answer is positive: 2. Is this formal system a conservative extension of current systems of analysis (in which existing practice of standard analysis has been codified)? It turns out that the answer to both questions is positive and several set theories that axiomatize the nonstandard methods have been made since. However, none is so radically elementary as Nelson’s axiomatics described below. This axiomatics is indeed a weaker and simpler fragment of another axiomatics, called JST that the same author had proposed 10 years earlier in the seminal paper [IST]. This weak version of nonstandard analysis is, not without surprise, enough to develop a basic graduate course in stochastic processes. In his review of Nelson’s book [Pitt], Loren Pitt wrote: This book shows that Nelson’s suggestions have much to offer probability. A plausible explanation for this is that in probability the intuition and conceptual foundations are often essentially finite and combinatorial and are usually much simpler than the elaborate technical theorems which result. The necessary nonstandard concepts are ruled by a simple set of axioms that we will describe next. Add to the language of conventional mathematics a new predicate st. One should read “x is standard” for st(x). A formula is said to be internal if it does not involve the predicate st (i.e. it is a formula of conventional mathematics) and external otherwise. The axioms are the following: Axiom. 1. $$\mathrm{st}(0)$$; 2. Wn € N(st(a) > st(n+ 1)); 3. J@(-st(@)); 4. (B(0) A Vn(®(n) > B(n + 1))) > 5. If V'ndx@(n,x), then there exists a sequence (x;,) such that V"'n ®(n,.x,). Where © is an arbitrary formula, internal or external, and V°'7@(n) is an abbreviation of Yn(st(n) + (n)). The first two axioms state ' Kreisel [kreisel] says that the first question posed itself as soon as Robinson published [RobinonNSA]. As for entar the second question he says that Robinson posed a related question, concerning nonstandard arithmetic, at a i ‘ ‘ meeting in London in 1965. it Oo! Sa preaen - * ' * thi The interested reader can consult for example {Dienernsaip; IVDB] for applications of of this nonstandard methods, in the framework of IST, to several areas of mathematics. ). 2017 Tap 16 5 Thang 5. 2017 Tap chi Pi 35

that the usual natural numbers are standard. The third axiom however states that there are nonstandard natural numbers. Axiom 4 is indeed an axiom scheme and is called external induction. External induction is a form of induction that allows to conclude that some property is true for all standard natural numbers. Of course, the usual form of induction is still valid. However, one should be aware that (internal) induction is a principle from conventional mathematics and is therefore only applicable to internal formulas. Let us illustrate this with an example. Let (1) := st(n). If we could apply internal induction to ® the conclusion would be that Vrst(7), in contradiction with Axiom 3. Induction is applicable to subsets of natural numbers, so we are forced to conclude that S = {n: st(7)} is nota set.! Nelson called this illegal set formation. Axiom 5 is a form of countable saturation. This principle is barely used by Nelson. In fact, he made sure to mark every result using that Axiom 5 with a star.” The following is an easy exercise.

Exercise 1. 1. Let n,m be standard. Show that n+ m, nm and n” are also standard.

2. Prove that there is no smallest nonstandard natural number.

3. Show that the natural numbers are an end extension of the natural numbers from conventional mathematics.

Nelson’s framework allows to define different orders of magnitude.

Definition 2. A real number x is said to t

1. limited, if there exists st(n) € N ( a € NAst(n)) such that $$\lvert x\rvert \le n$$.

2. ilimited, or infinitely large if x is

limited.

3. infinitesimal, or infinitely small if any st(n) € Ny one has $$\lvert x\rvert$$ < }.

4. appreciable if x is limited but

infinitesimal.

5. Two real numbers whose distanc

infinitesimal are said to be infin

close.

It is not difficult to show that the so-ca Leibniz’s rules hold. Leibniz’s rules are r for orders of magnitude. For example, th and product of infinitesimals is infinites the sum and product of appreciable num is appreciable, the product of an infini large number with an appreciable numbe infinitely large, etc.>

We mentioned above that Nelson’s book d with finite probability spaces. The notio finite that he uses is crucial to understand: continuous processes can be dealt with finite manner but it can lead to s confusion. Take for example the set 7 {0,1,2,...,@}, where @ is a fixed nons dard natural number. This set is finite it contains an infinitely large (i.e. nons dard) number of elements. The expres power of the axioms described above co precisely from the fact that one has at disposal finite sets with unlimited cardina and finite subsets of the real numbers wl

! This kind of classes are sometimes called external sets.

? In fact Benno van den Berg, Eyvind Briseid and Pavol Safarik showed in [CSAT} that this principle is very vs i.e. interpretable, in intuitionistic logic but very strong in classic logic. “Very strong” here means that if one this principle to a certain (nonstandard) theory of first-order arithmetic then one obtains a theory as powe as full second-order arithmetic. This might help to explain Nelson’s reluctance in using this axiom.

3 Sometimes it is not necessary to know precisely the value of a number to know its order of magnitude. This of view was taken by Imme van den Berg and Fouad Koudjeti in [1K] and later developed in [DvdB1].

4 For this reason some authors use the term hyperfinite instead.

36 Tap chi Pi Tap 186 5 Thang 5. 2

distance is at most infinitesimal from every point in some non-empty open interval.! More recently, this radically elementary framework regained some attention with the works of Geyer [Geyer; Geyer2] and Herzberg [Herzberg]. The following is a generic open problem. Problem 3. Is the framework des in this paper suitable to give radically elementary versions of other areas of mathematics? As mentioned above, there are other more complicated and powerful approaches to nonstandard analysis. These other approaches have been successful in settling existence questions in probability theory. For example, hyperfinite Loeb spaces allow for several constructions that cannot be done on standard probability spaces. I would like to stress that, since nonstandard frameworks are usually conservative extensions of standard frameworks, nonstandard analysis not really necessary. However it is a rather powerful and useful tool. So, “nonstandard methods” is possibly a better description. The reader can consult Part IV of [Loeb] for an overview of what nonstandard methods can do for probability theory, mainly the theory of stochastic process complicated Robins s, in the far nian framework. References (1] B. van den Berg, E. Briseid, P. Safarik, The strength of countable ration, preprint. Available from https://arxiv.org/pdf/1605.02534.pdf LP. van den Berg, Nonstandard Asymptotic Analysis, Springer Lecture Notes in Mathematics 1249 (1987). F. and M. Diener (eds.), Nonstandard Analysis in Practice, Springer Universitext (1995). 4] B. Dinis, I. P. van den Berg, Algebraic properties of external numbers, J. Logic and Analysis 3:9 (2011) 1-30. 5] _C, Geyer, Radically Elementary Probability and Statistics, Technical Report No. 657, School of Statistics University of Minnesota, April 16 6] C. Geyer, B. Andrade Near Equivalence on Metric Spaces and a Nonstandard Central Limit Theorem, Journal of Logic and Analysis, 7:3 (2015) 1a€*20. 7\ FE. Herzberg, Stochastic Calculus with Infinitesimals, Lecture notes in Mathematics 2067, Springer Berlin Heidelberg 2013. 8) G. Kreisel, Axiomatizations of nonstandard analysis that are conservative extensions of forinal systems for classical standard analysis, in: Applications of Model Theory to Algebra, Analysis, and Probability W. A. J. Luxemburg, (ed.), Holt, Rinehart and Winston (1969) 93-106 [9] F. Koudjeti, LP. van den Berg, Neutrices, external numbers and external calculus, in [Dienernsaip] p. 145-170. 10] P. Loeb, M. Wolff (eds.) Nonstandard Analysis for the Working Mathematician, Springer Netherlands (2015). 11] B. Nelson, Internal Set Theory, an axiomatric approach to nonstandard analysis, Bull. Am. Math. Soc., 83:6 (1977) 1165-1198. 12] E. Nelson, Radically elementary probability theory, Annals of Mathematical Studies, vol. 117, Princeton University Press, Princeton, N. J., 1987. 13] L. Pitt, Review of [REPT], Bulletin (New Series) of the American Mathematical Society, Volume 20, Number 2, April 1989. 14] A. Robinson, Non-standard analysis, Proc. Roy. Acad. Sci., Amsterdam, A 64 (1961) 432-440. 15] A. Robinson, Non-standard analysis, NorthHolland Publishing Co., Amsterdam (1966). 16] A. Robinson, E. Zakon, A set-theoretical characterization of enlargements, in: Applications of Model Theory to Algebra, Analysis, and Probability W. A. J. Luxemburg, (ed.), Holt, Rinehart and Winston (1969) 109-122. In fact, every real number is infinitely close to a unique standard real number called its shadow.
