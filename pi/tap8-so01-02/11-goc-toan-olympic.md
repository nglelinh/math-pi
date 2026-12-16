---
layout: pi_article
issue_slug: "tap8-so01-02"
volume: 8
issue: "1-2"
year: 2024
slug: "goc-toan-olympic"
section: "Các kỳ thi Toán"
title: "Góc Toán Olympic"
pages: "43–45"
lang: vi
permalink: /pi/tap8-so01-02/goc-toan-olympic/
---

Trong phần đầu chuyên mục, chúng tôi sẽ trình bày lời giải của các bài toán trong cuộc thi Cúp Toán học Châu Âu năm 2022 đăng trong số báo 10/2023.

## Lời giải các bài toán Cúp Toán học Châu Âu 2022 (OC52–OC54)

**OC52.** Tìm tất cả các số nguyên dương $$n$$ thỏa mãn: tồn tại ba ước dương $$a, b, c$$ của $$n$$, với $$a > b > c$$, sao cho ba số $$a^2 - b^2, b^2 - c^2, a^2 - c^2$$ cũng là các ước của $$n$$.

*Lời giải.* Đáp án là tất cả các số nguyên dương $$n$$ chia hết cho $$60$$.

Giả sử $$n$$ chia hết cho $$60$$. Đặt $$a = 4, b = 2, c = 1$$. Khi đó $$a^2 - b^2 = 12, b^2 - c^2 = 3, a^2 - c^2 = 15$$. Cả sáu số đó đều là ước của $$60$$, nên chúng cũng là ước của $$n$$. Như vậy $$n$$ thỏa mãn điều kiện đầu bài.

Giả sử $$n$$ là một số thỏa mãn điều kiện trong đầu bài. Luôn có hai số trong $$a, b, c$$ có cùng tính chẵn lẻ. Không mất tính tổng quát, cho $$a$$ và $$b$$ là các số như vậy. Khi đó $$a - b$$ và $$a + b$$ đều là số chẵn nên $$4$$ là ước của $$a^2 - b^2$$. Như vậy $$n$$ chia hết cho $$4$$.

Nếu bất kỳ số nào trong $$a, b, c$$ chia hết cho $$3$$ thì $$n$$ cũng chia hết cho $$3$$. Nếu trái lại, hai số trong $$a, b, c$$ cho cùng một số dư khi chia cho $$3$$. Không mất tính tổng quát, giả sử $$a$$ và $$b$$ là các số như vậy. Khi đó $$3$$ là ước của $$a^2 - b^2$$, ta suy ra $$n$$ chia hết cho $$3$$.

Nếu bất kỳ số nào trong $$a, b, c$$ chia hết cho $$5$$ thì $$n$$ cũng chia hết cho $$5$$. Giả sử trái lại, không có số nào trong $$a, b, c$$ chia hết cho $$5$$. Khi đó bình phương của một số không chia hết cho $$5$$ chỉ có thể cho số dư $$1$$ hoặc $$4$$ khi chia cho $$5$$. Như vậy, trong số $$a^2, b^2, c^2$$ có hai số có cùng số dư khi chia cho $$5$$ nên hiệu của chúng chia hết cho $$5$$. Ta nhận được $$n$$ chia hết cho $$5$$.

Như vậy $$n$$ thỏa mãn đầu bài khi và chỉ khi $$n$$ chia hết cho $$60$$.

---

**OC53.** Cho tam giác nhọn $$ABC$$ với $$BC < AC$$. Giả sử đường tròn $$\tau$$ nội tiếp tam giác $$ABC$$ có tâm $$I$$ và tiếp xúc với $$BC, AC$$ lần lượt tại $$D, E$$. Lấy điểm $$M$$ nằm trên đường tròn $$\tau$$ sao cho $$BM$$ song song với $$DE$$ và hai điểm $$M, B$$ nằm về cùng một phía của đường phân giác góc $$BCA$$. Gọi $$F$$ và $$H$$ lần lượt là giao điểm (khác $$M$$) của $$\tau$$ với $$BM$$ và $$CM$$. Gọi $$J$$ là một điểm trên đường thẳng $$AC$$ sao cho $$JM$$ song song với $$EH$$. Gọi $$K$$ là giao điểm (khác $$F$$) của $$JF$$ với $$\tau$$. Chứng minh hai đường thẳng $$ME$$ và $$KH$$ song song.

<figure class="pi-fig">
  <img src="/public/pi/tap8-so01-02/figures/fig23-oc53-incircle.svg" alt="Hình minh họa bài OC53" loading="lazy"/>
  <figcaption>Hình minh họa lời giải bài toán OC53.</figcaption>
</figure>

*Lời giải.* Gọi $$t$$ là số đo của $$\angle JCF$$, và $$z$$ là số đo của $$\angle EFC$$. Chúng ta sẽ chứng minh rằng hai tam giác $$CJF$$ và $$CDH$$ đồng dạng.

Đầu tiên nhận xét rằng do tính chất của tiếp tuyến nên $$CI$$ là đường trung trực của $$ED$$. Do $$FM$$ là dây cung song song với $$ED$$ nên $$CI$$ cũng là trung trực của $$FM$$. Từ đó ta suy ra $$\angle JCF = \angle DCM = t$$, $$CD = CE$$ và $$CM = CF$$.

Theo giả thiết $$JM \parallel EH$$, hai tam giác $$JMC$$ và $$EHC$$ đồng dạng, ta có $$\frac{CJ}{CM} = \frac{CE}{CH}$$. Do đó $$\frac{CJ}{CF} = \frac{CD}{CH}$$ và từ đó suy ra hai tam giác $$CJF$$ và $$CDH$$ đồng dạng.

Mặt khác, trong đường tròn $$\tau$$ chúng ta có $$\angle HDC = \angle HMD$$. Hơn nữa do $$D, E$$ cũng như $$F, M$$ đối xứng qua đường trung trực $$CI$$ nên ta có $$\angle EFC = \angle HMD$$. Do sự đồng dạng của hai tam giác vừa chứng minh ở trên, chúng ta cũng có $$\angle HDC = \angle CJF$$, do đó chúng ta thu được $$\angle HDC = \angle CJF = \angle EFC = z$$.

Xét tam giác $$JCF$$ ta có

$$\angle KHE = \angle JFE = \pi - \angle CJF - \angle JEF = \pi - z - \angle ECF - \angle EFC = \pi - 2z - t.$$

Xét tam giác $$CDM$$ ta có

$$\angle MDH = \pi - \angle DMH - \angle DHM = \pi - z - \angle DCH - \angle HDC = \pi - 2z - t.$$

Do đó, $$\angle MDH = \angle KHE$$, và ta suy ra hai cung $$EH$$ và $$MK$$ bằng nhau. Do đó $$EMKH$$ là hình thang cân nên $$ME \parallel KH$$ như mong muốn.

---

**OC54.** Cho $$n \ge 3$$ là số nguyên dương. Alice và Bob chơi một trò chơi trong đó họ thay phiên nhau tô màu các đỉnh của đa giác đều $$n$$ cạnh. Alice đi đầu tiên. Cả hai người chơi bắt đầu trò chơi với $$0$$ điểm. Trong mỗi lượt, người chơi chọn một đỉnh $$V$$ chưa được tô màu và tô màu nó. Sau đó, họ cộng $$k$$ điểm vào tổng số điểm của mình, trong đó $$k$$ là số đỉnh nằm cạnh $$V$$ đã được tô màu. (Như vậy, $$k$$ sẽ có giá trị $$0, 1$$ hoặc $$2$$.) Trò chơi kết thúc khi tất cả các đỉnh đã được tô màu và người chơi nào có nhiều điểm hơn sẽ thắng. Xác định người chơi nào có chiến lược để luôn chiến thắng.

*Lời giải.* Chúng ta sẽ chứng minh rằng Alice thắng khi $$n$$ lẻ và Bob thắng khi $$n$$ chẵn.

*Trường hợp 1: $$n$$ chẵn.* Chiến lược của Bob như sau. Anh ta chọn một đường thẳng $$\ell$$ đi qua trung điểm của hai cạnh đối diện của $$n$$-giác. Đường thẳng $$\ell$$ chia $$n$$-giác thành hai nửa. Sau đó, đối với bất kỳ nước đi nào Alice thực hiện, Bob sẽ thực hiện một nước đi đối xứng với nước đi của Alice qua $$\ell$$.

Nếu trong một nước đi nào đó, Alice chọn một đỉnh không phải là điểm cuối của cạnh mà $$\ell$$ đi qua, thì Bob nhận được số điểm bằng của cô trong bước đi tiếp theo của anh ấy, bởi vì mỗi nửa của $$n$$-giác có các đỉnh được tô màu giống nhau ở bước trước đó. Nếu Alice chọn một đỉnh là điểm cuối của cạnh mà $$\ell$$ đi qua thì Bob nhận được nhiều hơn Alice một điểm vì điểm đối xứng với điểm Alice vừa chọn chính là đỉnh nằm trên cùng một cạnh với nó. Vì Bob phải chọn một đỉnh như vậy hai lần nên cuối cùng Bob thắng với cách biệt hai điểm.

*Trường hợp 2: $$n$$ lẻ.* Chiến lược của Alice như sau. Cô ấy thực hiện một nước đi đầu tiên tùy ý, sau đó xét một đường thẳng $$\ell$$ đi qua đỉnh cô ấy đã chọn và điểm giữa của cạnh đối diện của $$n$$-giác. Sau đó, cô ấy sử dụng chiến lược tương tự như Bob ở trường hợp $$n$$ chẵn. Lý luận tương tự như trong trường hợp trước, cuối cùng Alice thắng cách biệt một điểm.

## Đề thi Olympic Toán học Zhautykov năm 2023 (OC61–OC63)

Trong phần cuối của chuyên mục kỳ này, chúng tôi sẽ giới thiệu với bạn đọc ba bài toán trong kỳ thi Olympic Toán học Zhautykov năm 2023 do Kazakhstan tổ chức. Đây là cuộc thi mang tên nhà toán học Zhautykov người Kazakhstan.

**OC61.** Có một bộ bài gồm $$1001$$ quân bài với các số $$1, 2, \dots, 1001$$ được viết trên một mặt của những quân bài đó bằng bút xanh, mỗi quân một số. Ta sắp xếp các quân bài thành một vòng tròn, với những số màu xanh ở mặt bên dưới, theo thứ tự bất kỳ. Sau đó, với mỗi quân bài $$C$$, ta đếm số $$f(C)$$ những quân bài có số màu xanh lớn hơn số màu xanh của $$C$$ trong số $$500$$ quân bài xếp ngay sau nó theo chiều kim đồng hồ. Ta viết số $$f(C)$$ ở mặt trên của $$C$$ bằng bút đỏ. Chứng minh rằng nếu nhìn thấy tất cả các số màu đỏ trên các quân bài, có thể xác định được số màu xanh trên mỗi quân bài.

**OC62.** Gọi $$\Omega$$ là đường tròn ngoại tiếp tam giác không cân $$ABC$$. Tiếp tuyến tại $$C$$ với $$\Omega$$ cắt đường thẳng $$AB$$ tại điểm $$D$$. Một đường thẳng đi qua $$D$$ cắt các đoạn $$AC$$ và $$BC$$ lần lượt tại $$K$$ và $$L$$. Chọn điểm $$M$$ và $$N$$ trên đoạn $$AB$$ sao cho $$AC \parallel NL$$ và $$BC \parallel KM$$. Cho $$NL$$ và $$KM$$ cắt nhau tại điểm $$P$$ bên trong tam giác $$ABC$$. Đường thẳng $$CP$$ cắt lại đường tròn ngoại tiếp $$\omega$$ của tam giác $$MNP$$ tại điểm $$Q$$ (khác $$P$$). Chứng minh rằng đường thẳng $$DQ$$ tiếp xúc với $$\omega$$.

**OC63.** Cho $$n > 2$$ số thực khác $$0$$, không nhất thiết phân biệt, có tổng bằng $$0$$. Với mỗi một trong số $$2^n - 1$$ cách chọn ra một vài số (ít nhất một) trong đó, ta tính tổng của các số đã được chọn và viết tất cả các tổng tính được thành một hàng theo thứ tự không tăng. Biết số đầu tiên trong hàng bằng $$S$$. Xác định giá trị nhỏ nhất có thể của số thứ hai trong hàng.
