---
layout: pi_article
issue_slug: "tap6-so06"
volume: 6
issue: "6"
year: 2022
slug: "quy-nap"
section: "Quán Toán"
title: "Quy nạp"
author: "Phùng Hồ Hải"
pages: "21–22"
lang: vi
permalink: /pi/tap6-so06/quy-nap/
---

*Phùng Hồ Hải*[^1]

Quy nạp là một phương pháp chứng minh toán học. Một cách nôm na là "chứng minh dần dần". Có thể so sánh phép quy nạp của các nhà toán học với việc xây một tòa nhà. Ta sẽ đặt viên gạch đầu tiên, rồi viên gạch thứ hai, v.v., cho đến khi ngôi nhà được xây xong. Tất nhiên, để đơn giản (như các nhà toán học luôn làm), ta sẽ không xét tới các chi tiết râu ria như hoàn thiện, vôi ve, v.v.

So với xây nhà thì quy nạp toán học có hai điểm khác biệt. Thứ nhất là các nhà toán học sẽ giống người thiết kế hơn là người thi công. Cụ thể hơn, họ sẽ thiết lập một quy trình để xây, làm thế nào để đặt viên gạch thứ hai lên trên viên thứ nhất, viên thứ ba lên trên hai viên đã đặt, vân vân. Khi quy trình đã rõ, thì cứ thế mà làm. Tất nhiên để đơn giản hóa, chúng ta tiếp tục giả thiết công nhân nghiêm túc.

Khác biệt thứ hai quan trọng hơn. Đó là, tận dụng quy trình đã thiết lập, các nhà toán học "chém luôn", rằng có thể xây dựng được ngôi nhà với *vô hạn* viên gạch. Để so sánh, các bạn có thể tìm hiểu về việc xây tháp Babel. Đây thực sự là "chém", vì lấy đâu ra đất để nung vô hạn viên gạch. Tuy nhiên ý tưởng từ trong đầu sinh ra, không cần đất.

"Nhiều" có thể gây rắc rối, còn "vô hạn" nói chung nguy hiểm. Ta hãy so sánh hai cách tư duy, chẳng hạn, để chứng minh rằng bình phương một số tự nhiên rồi thêm $$1$$ không bao giờ chia hết cho $$3$$.

Hãy cho tôi một số tự nhiên, tôi sẽ chứng minh bình phương của nó rồi thêm $$1$$ không chia hết cho $$3$$!

Đây giống như một lời thách thức của những nhà ảo thuật. Đưa thế nào là việc của bạn, chứng minh là việc của tôi.

Quy nạp không như thế. Khi quy nạp tôi sẽ chỉ cho bạn thấy từng số, từng số một, khi bình phương lên, rồi thêm $$1$$ sẽ không thể chia hết cho $$3$$.

Điểm mấu chốt ở đây là, có vô hạn số tự nhiên, làm từng bước từng bước thế thì đến bao giờ?! Tới chỗ này, các nhà toán học quay lại lập luận "cùn" nêu ở trên: cứ như thế, thì thế nào tôi cũng sẽ đi đến đó. Đây chính là cách các nhà toán học đối phó với vô hạn từ hữu hạn: tất cả là vô hạn nhưng từng cá thể là hữu hạn.

Ta hãy thử nhìn vấn đề từ một góc độ khác. Bây giờ sẽ không ai thách thức ai, mà chỉ có tôi và bạn, chúng ta sẽ cùng suy nghĩ và sử dụng phép chứng minh phản chứng. Phản chứng nghĩa là thay vì chứng minh nó đúng, ta sẽ chứng minh nó không thể sai – như các bạn biết đó, toán học luôn đơn giản hóa mọi vấn đề, chỉ có thể đúng hoặc sai, chứ không có khả năng nửa đúng nữa sai.

Để chứng minh nó không thể sai, ta đặt ra vấn đề nếu nó sai thì sao. Nếu mệnh đề nói trên sai, nghĩa là có số tự nhiên mà khi bình phương lên rồi thêm $$1$$ thì chia hết cho $$3$$.

Nếu có số như thế, thì sẽ có *số nhỏ nhất* trong chúng. Nếu "số nhỏ nhất" đó lớn hơn $$3$$, ta trừ nó đi $$3$$ đơn vị, số mới bình phương lên thêm $$1$$ vẫn chia hết cho $$3$$, vô lý vì số mới vẫn là số tự nhiên, lại bé hơn "số nhỏ nhất"! Vậy "số nhỏ nhất" không quá $$3$$, nghĩa là $$0, 1$$, hoặc $$2$$. Rõ ràng cả ba số này, khi bình phương lên thêm $$1$$ không chia hết cho $$3$$. Vô lý!

Vô lý nghĩa khẳng định của chúng ta không thể sai. Vì không thể sai nên nó phải đúng. Nhắc lại là chỉ trong toán học, điều không sai mới là điều đúng các bạn nhé.

Bản chất của vấn đề ở đây là gì? Các bạn hãy liên hệ với bài viết trước về tập hợp[^2]. Ở đây ta xét tập hợp những số tự nhiên mà khẳng định "bình phương thêm $$1$$ chia hết cho $$3$$" đối với nó là SAI. Ta giả thiết phản chứng rằng tồn tại số như vậy, nghĩa là tập hợp đó khác *rỗng*. Từ đó ta chọn số nhỏ nhất trong nó. Bản chất của vấn đề là sự tồn tại của số nhỏ nhất đó. Đây cũng là bản chất của phép quy nạp, và rộng hơn là bản chất của tập số tự nhiên: mọi tập hợp con khác rỗng của nó đều chứa số nhỏ nhất.

[^1]: Viện Toán học.
[^2]: Xem "Tự do trong Toán học", *Pi* Tập 6, Số 5, 2022.
