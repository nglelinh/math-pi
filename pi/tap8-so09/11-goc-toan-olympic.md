---
layout: pi_article
issue_slug: "tap8-so09"
section: "Các kỳ thi Toán"
title: "Góc toán Olympic"
pages: "43–44"
lang: vi
permalink: /pi/tap8-so09/goc-toan-olympic/
---

Trong chuyên mục *Góc toán Olympic* kỳ này, chúng tôi gửi đến bạn đọc lời giải các bài toán **OC70–OC72** (tuyển chọn từ kỳ thi **SAFEST 2023**, đã đăng trên *Tạp chí Pi* Tập 8, Số 5/2024) và giới thiệu ba bài toán mới **OC79–OC81** từ vòng sơ tuyển kỳ thi Olympic Toán học Hồng Kông năm học 2023–2024.

---

## Lời giải các bài toán kỳ trước (SAFEST 2023)

### Bài toán OC70

Tìm tất cả các hàm số $$f : \mathbb{Z} \to \mathbb{Z}$$ thỏa mãn $$f(1) \ne f(-1)$$ và

$$f(m + n)^2 \mid f(m) - f(n)$$

với mọi $$m, n \in \mathbb{Z}$$.

**Lời giải.**

Trước hết, cho $$m = n$$ ta được $$f(2m)^2 \mid 0$$, điều này hiển nhiên đúng. Nếu tồn tại $$k \in \mathbb{Z}$$ sao cho $$f(k) = 0$$ thì với mọi $$m \in \mathbb{Z}$$, chọn $$n = k - m$$ ta có $$0 = f(k)^2 \mid f(m) - f(k - m)$$, suy ra $$f(m) = f(k - m)$$ với mọi $$m \in \mathbb{Z}$$. Đặc biệt, nếu $$f(0) = 0$$ thì $$f(m) = f(-m)$$ với mọi $$m$$, mâu thuẫn với $$f(1) \ne f(-1)$$.

Do đó $$f(0) \ne 0$$. Thay $$n = -m$$ vào giả thiết, ta thu được

$$f(0)^2 \mid f(m) - f(-m) \quad \forall m \in \mathbb{Z}.$$

Mặt khác, chọn $$m = 1, n = -1$$ ta có $$f(0)^2 \mid f(1) - f(-1)$$. Vì $$f(1) \ne f(-1)$$ nên $$\lvert f(1) - f(-1) \rvert \ge f(0)^2 \ge 1$$.

Xét giá trị lớn nhất của $$\lvert f(m) \rvert$$ hoặc đặt $$d = \min \{ \lvert f(m) \rvert : m \in \mathbb{Z}, \, f(m) \ne 0 \}$$. Bằng phép biến đổi với các cặp $$(m, n)$$ có tổng cố định, ta chứng minh được hàm $$f$$ chỉ nhận các giá trị trong $$\{-1, 1\}$$ hoặc $$\{-2, 2\}$$:

- **Trường hợp 1:** $$f(m) \in \{-1, 1\}$$ với mọi $$m \in \mathbb{Z}$$ và $$f(1) \ne f(-1)$$. Khi đó $$f(m + n)^2 = 1$$ luôn là ước của $$f(m) - f(n)$$.
- **Trường hợp 2:** $$f(m) \in \{-2, 2\}$$ với mọi $$m \in \mathbb{Z}$$ và $$f(1) \ne f(-1)$$. Khi đó $$f(m + n)^2 = 4$$, còn $$f(m) - f(n) \in \{-4, 0, 4\}$$ luôn chia hết cho $$4$$.

Thử lại, cả hai họ hàm số trên đều thỏa mãn yêu cầu bài toán.

**Đáp số:** Tất cả các hàm $$f : \mathbb{Z} \to \mathbb{Z}$$ thỏa mãn $$f(1) \ne f(-1)$$ và hoặc $$f(m) \in \{-1, 1\}$$ với mọi $$m \in \mathbb{Z}$$, hoặc $$f(m) \in \{-2, 2\}$$ với mọi $$m \in \mathbb{Z}$$.

---

### Bài toán OC71

Cho tam giác $$ABC$$ không cân có tâm đường tròn nội tiếp $$I$$. Tia $$AI$$ cắt cạnh $$BC$$ tại $$D$$. Lấy điểm $$E$$ trên cạnh $$AC$$ sao cho $$CD = CE$$ và điểm $$F$$ trên cạnh $$AB$$ sao cho $$BF = BD$$. Đường tròn ngoại tiếp các tam giác $$CEI$$ và $$DFI$$ cắt nhau tại điểm thứ hai $$P$$ (khác $$I$$). Đường tròn ngoại tiếp các tam giác $$BFI$$ và $$DEI$$ cắt nhau tại điểm thứ hai $$Q$$ (khác $$I$$). Chứng minh rằng $$PQ \perp BC$$.

<figure class="pi-figure">
  <img src="/public/pi/tap8-so09/figures/fig10-oc71-tam-noi-tiep.svg" alt="Hình minh họa bài toán OC71: tam giác ABC với tâm nội tiếp I, các điểm D, E, F và giao điểm P, Q thỏa mãn PQ vuông góc BC">
  <figcaption>Hình minh họa bài toán OC71.</figcaption>
</figure>

**Lời giải.**

Ta sẽ chứng minh $$IP \perp BC$$; hoàn toàn tương tự ta có $$IQ \perp BC$$, từ đó suy ra $$I, P, Q$$ thẳng hàng và $$PQ \perp BC$$.

Vì $$CI$$ là tia phân giác của $$\angle ACB$$ và $$CD = CE$$ nên $$\triangle CDI = \triangle CEI$$ (c.g.c), suy ra $$ID = IE$$. Tương tự, vì $$BI$$ là tia phân giác của $$\angle ABC$$ và $$BD = BF$$ nên $$\triangle BDI = \triangle BFI$$, suy ra $$ID = IF$$. Vậy $$ID = IE = IF$$.

Do tứ giác $$CEIP$$ nội tiếp nên

$$\angle IPE = \angle ICE = \frac{\angle C}{2}.$$

Mặt khác, tứ giác $$FIDP$$ nội tiếp nên $$\angle IPD = \angle IFD$$. Vì $$ID = IF$$ nên $$\triangle IDF$$ cân tại $$I$$, suy ra $$\angle IFD = \angle IDF$$. Hơn nữa, $$\triangle BDF$$ cân tại $$B$$ nên $$\angle FDB = 90^\circ - \frac{\angle B}{2}$$, và $$\angle ADB = \frac{\angle A}{2} + \angle C$$. Do đó

$$\begin{aligned}
\angle IDF &= \angle ADB - \angle FDB \\
&= \frac{\angle A}{2} + \angle C - \left(90^\circ - \frac{\angle B}{2}\right) \\
&= \frac{\angle C}{2}.
\end{aligned}$$

Ta suy ra $$\angle IPD = \frac{\angle C}{2}$$ và như vậy $$\angle IPD = \angle IPE$$, tức là ba điểm $$P, D, E$$ thẳng hàng.

Cuối cùng, vì $$\triangle CDE$$ cân tại $$C$$ nên $$\angle BDP = \angle EDC = 90^\circ - \frac{\angle C}{2}$$, kết hợp với $$\angle IPD = \frac{\angle C}{2}$$ ta thu được

$$\angle BDP + \angle IPD = \left(90^\circ - \frac{\angle C}{2}\right) + \frac{\angle C}{2} = 90^\circ,$$

tức là $$IP \perp BC$$. Hoàn toàn tương tự, ta chứng minh được $$IQ \perp BC$$. Vậy $$PQ \perp BC$$.

---

### Bài toán OC72

Trong mặt phẳng, cho $$2022$$ điểm sao cho không có ba điểm nào cùng nằm trên một đường thẳng. Mỗi điểm được tô màu đỏ hoặc xanh sao cho mỗi tam giác được tạo bởi ba điểm đỏ phân biệt chứa ít nhất một điểm xanh. Hỏi số điểm đỏ lớn nhất có thể là bao nhiêu?

**Lời giải.**

Ta sẽ chứng minh số điểm đỏ lớn nhất là $$1012$$.

**Chứng minh chặn trên.** Giả sử $$N$$ là số điểm đỏ và $$v$$ là một điểm đỏ. Khi đó $$v$$ là đỉnh của ít nhất $$N - 2$$ tam giác được tạo thành bởi các điểm đỏ có phần bên trong không giao nhau (chẳng hạn bằng cách nối $$v$$ với tất cả các điểm đỏ còn lại theo thứ tự góc xung quanh $$v$$, hoặc lấy một phép tam giác phân tập $$N$$ điểm đỏ). Mỗi tam giác này phải chứa ít nhất một điểm xanh ở bên trong, tức là có ít nhất $$N - 2$$ điểm xanh. Do đó

$$N + (N - 2) = 2N - 2 \le 2022 \implies N \le 1012.$$

**Chỉ ra ví dụ trường hợp $$N = 1012$$.** Lấy các điểm đỏ là các đỉnh của một đa giác lồi $$1012$$ cạnh. Ta vẽ tất cả các đường thẳng nối các đỉnh đa giác để chia đa giác thành một số miền. Chọn một cạnh $$s$$ của đa giác nối hai đỉnh $$v_1, v_2$$. Đối với mỗi đỉnh $$v$$ không nằm trên $$s$$, đặt một điểm xanh trong miền có một đỉnh là $$v$$ và nằm trong tam giác $$v_1 v_2 v$$. Như vậy ta có $$1012$$ điểm đỏ và $$1010$$ điểm xanh, tổng cộng $$2022$$ điểm.

Ta chứng tỏ rằng các điểm này thỏa mãn đầu bài. Giả sử $$t_1, t_2, t_3$$ là ba đỉnh bất kỳ của đa giác. Ta chứng minh rằng $$\triangle t_1 t_2 t_3$$ chứa một điểm màu xanh:

- Nếu $$s$$ là một cạnh của tam giác này thì kết luận hiển nhiên đúng theo cách dựng.
- Bây giờ, bằng cách thay đổi cách đánh số nếu cần, giả sử $$t_1$$ và $$t_2$$ không phải là các đỉnh của $$s$$, các đỉnh $$v_1, v_2, t_1, t_2$$ nằm lần lượt theo chiều kim đồng hồ và $$t_1, t_2, t_3$$ nằm lần lượt theo chiều kim đồng hồ. Khi đó $$t_3$$ nằm giữa $$t_2$$ và $$v_2$$ hoặc giữa $$v_1$$ và $$t_1$$.
  - Trong trường hợp đầu tiên, $$\triangle t_1 t_2 t_3$$ chứa điểm màu xanh đặt trong $$\triangle t_2 v_1 v_2$$ (tại miền gần đỉnh $$t_2$$).
  - Trong trường hợp thứ hai, $$\triangle t_1 t_2 t_3$$ chứa điểm màu xanh đặt trong $$\triangle t_1 v_1 v_2$$ (tại miền gần đỉnh $$t_1$$).

Vậy số điểm đỏ lớn nhất có thể là $$1012$$.

---

## Đề ra kỳ này (Olympic Toán học Hồng Kông 2023–2024)

Trong phần cuối của chuyên mục kỳ này, chúng tôi giới thiệu với bạn đọc ba bài toán trong vòng sơ tuyển kỳ thi Olympic Toán học của Hồng Kông năm học 2023–2024. Các bài toán này phù hợp với trình độ học sinh lớp 9–10.

**OC79.** Tìm số nguyên dương $$n$$ lớn nhất thỏa mãn $$1^3 + 2^3 + \dots + n^3$$ chia hết cho $$n + 3$$.

**OC80.** Tìm nghiệm thực lớn nhất của phương trình

$$\sqrt[3]{x^3 + 3x^2 - 4} - x = \sqrt[3]{x^3 - 3x + 2} - 1.$$

**OC81.** Có $$12$$ người, mỗi người đứng tại một đỉnh của một đa giác đều $$12$$ đỉnh. Mỗi người có một lá cờ xanh và một lá cờ đỏ, và cùng giơ lên ngẫu nhiên một trong hai lá cờ tại cùng một thời điểm. Tìm xác suất để không có $$4$$ lá cờ cùng màu được giơ lên tại bốn vị trí lập thành bốn đỉnh của một hình chữ nhật.
