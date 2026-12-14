---
layout: pi_article
issue_slug: "tap1-so12"
volume: 1
issue: 12
year: 2017
slug: "so-p-adic-mien-dat-hua"
section: "Toán học từ cổ điển đến hiện đại"
title: "Số p-adic - miền đất hứa"
author: "Hà Huy Khoái"
pages: "8-12"
lang: vi
permalink: /pi/tap1-so12/so-p-adic-mien-dat-hua/
---

Sách *Ai và Ky ở xứ sở những con số tàng hình* (Ngô Bảo Châu – Nguyễn Phương Văn, xem giới thiệu về cuốn sách trong số này) kết thúc với lời hẹn sẽ dẫn bạn đọc đến miền đất mới:

> *"Vua Ka Cơ nhảy cả hai chân lên ghế hét toáng: 'Phán quyết cuối cùng, sáng suốt và nhân ái: lưu đày Elaci về xứ $$p$$-adic!' Trong giây lát, luồng khói lửa cuốn Elaci đi mất."*

Và đây là một đoạn trong bức thư của Elaci:

> *"Chào Ai và Ky, khi hai em nhận được lá thư này thì anh và Jim đang rong ruổi trên con đường đến xứ $$p$$-adic... Đừng lo cho anh nhé, xứ sở của những con số $$p$$-adic cũng tuyệt diệu không kém xứ sở những con số thực của ông Chico. Anh sẽ viết thư và nhờ hải âu mang đến cho hai em những gì lý thú ở đó."*

Từ lúc Ai và Ky nhận thư của anh Elaci đến nay đã 6 năm rồi, mà hải âu chưa thấy mang thư tới. Sốt ruột quá, Ai và Ky tìm đến Pi để hỏi xem xứ sở $$p$$-adic diệu kỳ thế nào mà anh Elaci say sưa đến nỗi quên cả gửi thư.

## Số nguyên

Muốn biết miền $$p$$-adic có gì lạ, phải đi lại con đường qua những miền số. Tất nhiên bắt đầu là các số tự nhiên.

Thực ra, khi nói "số tự nhiên", cũng có hai quan niệm khác nhau: có người xem số tự nhiên dùng để đếm $$1, 2, 3, \dots$$ (không cần số $$0$$); cũng có người xem số $$0$$ thuộc tập hợp các số tự nhiên (đại diện cho tập rỗng). Rõ ràng tập hợp $$\mathbb{N}$$ các số tự nhiên đóng đối với phép cộng và phép nhân, nhưng không đóng đối với phép trừ: không thể thực hiện được "$$1 - 2$$".

Theo nguyên tắc "thiếu cái gì, ta thêm cái đó", ta thêm số $$-1$$ và các số âm để có tập hợp $$\mathbb{Z}$$ các số nguyên, đóng với các phép toán cộng, nhân, trừ.

## Số hữu tỷ và số thực

Vì trong $$\mathbb{Z}$$ không phải lúc nào cũng chia được, ta cần thêm vào các số dạng $$\frac{a}{b}$$ với $$b \ne 0$$ để được trường các số hữu tỷ $$\mathbb{Q}$$, đóng đối với cộng, trừ, nhân, chia.

Nhưng đường chéo hình vuông có cạnh bằng 1 lại không thể đo được nếu chỉ dùng số hữu tỷ! Các số đo chính xác dần: $$1{,}4;\; 1{,}41;\; 1{,}414;\; \dots$$ tạo thành một dãy số hữu tỷ $$\{a_n\}$$ có tính chất: với mọi số $$\varepsilon > 0$$ nhỏ tuỳ ý, tồn tại $$N$$ sao cho với mọi $$n, m > N$$, $$\lvert a_n - a_m \rvert < \varepsilon$$. Dãy số hữu tỷ có tính chất vừa nêu gọi là **dãy Cauchy**.

Để đo được các độ dài như thế, ta xem mỗi dãy Cauchy các số hữu tỷ (chính xác hơn, lớp tương đương của chúng, trong đó hai dãy $$\{a_n\}, \{b_n\}$$ tương đương nếu $$\lvert a_n - b_n \rvert$$ nhỏ tuỳ ý khi $$n$$ đủ lớn) là một số. Thay $$\mathbb{Q}$$ bởi tập hợp các lớp tương đương những dãy Cauchy đó, ta thu được trường số thực $$\mathbb{R}$$.

Thế nhưng trong $$\mathbb{R}$$, phương trình $$x^2 + 1 = 0$$ lại vô nghiệm! Ta thêm vào nghiệm $$i$$ (với $$i^2 = -1$$, *imaginarium*) để được trường số phức $$\mathbb{C} = \{a + bi \mid a, b \in \mathbb{R}\}$$. Theo **Định lý cơ bản của đại số** (Gauss), $$\mathbb{C}$$ là đóng đại số (mọi phương trình đại số hệ số thực hoặc phức đều có nghiệm trong $$\mathbb{C}$$) và cũng là không gian tô-pô đầy đủ (mọi dãy Cauchy trong $$\mathbb{C}$$ đều hội tụ trong $$\mathbb{C}$$).

## Số $$p$$-adic

Hãy nhìn lại con đường từ số tự nhiên đến số phức: trên đường đi, liệu ta đã bỏ qua vài chỗ rẽ cũng dẫn đến những xứ tuyệt vời không?

Từ $$\mathbb{N}$$ đến $$\mathbb{Z}$$, và từ $$\mathbb{Z}$$ đến $$\mathbb{Q}$$ là "độc đạo". Nhưng từ $$\mathbb{Q}$$ sang $$\mathbb{R}$$, ta đã dùng "trị tuyệt đối" thông thường $$\lvert a - b \rvert$$ để định nghĩa khoảng cách và dãy Cauchy. Với một số nguyên tố $$p$$ cố định, dễ thấy mọi số hữu tỷ $$x \ne 0$$ đều viết được duy nhất dưới dạng:

$$x = p^\alpha \frac{a}{b},$$

trong đó $$\alpha$$ là số nguyên (âm, dương hoặc bằng $$0$$), và $$a, b$$ không chia hết cho $$p$$. Ta định nghĩa **trị tuyệt đối $$p$$-adic** của $$x$$ là:

$$\lvert x \rvert_p = p^{-\alpha}, \qquad \lvert 0 \rvert_p = 0.$$

**Bài tập 1:** Chứng minh rằng, nếu đặt $$d_p(a, b) = \lvert a - b \rvert_p$$ thì $$d_p$$ là một khoảng cách trên trường các số hữu tỷ.

**Bài tập 2:** Chứng minh rằng, khoảng cách $$d_p$$ trên trường số hữu tỷ thoả mãn điều kiện sau đây:

$$3'/\quad \forall a, b, c \in \mathbb{Q}, \quad d_p(a, c) \le \max\{d_p(a, b), d_p(b, c)\}.$$

Những khoảng cách nào thoả mãn điều kiện $$3'/$$ được gọi là *khoảng cách không Acsimet* (không thoả mãn tiên đề Acsimet). Với mỗi số nguyên tố $$p$$ cố định, khoảng cách $$d_p$$ gọi là *khoảng cách $$p$$-adic*.

Dãy $$\{a_n\}$$ các số hữu tỷ gọi là *dãy Cauchy theo trị tuyệt đối $$p$$-adic* nếu với mọi $$\varepsilon > 0$$, tồn tại $$N$$ sao cho với mọi $$n, m > N$$ ta có $$\lvert a_n - a_m \rvert_p < \varepsilon$$. "Làm đầy" trường $$\mathbb{Q}$$ bằng các lớp tương đương những dãy Cauchy theo trị tuyệt đối $$p$$-adic, ta thu được **trường các số $$p$$-adic $$\mathbb{Q}_p$$**.

Như vậy, với mỗi số nguyên tố $$p$$, ta có một ngã rẽ để đến với trường các số $$p$$-adic $$\mathbb{Q}_p$$! Nhà toán học J.-P. Serre từng cho rằng miền $$p$$-adic hoàn toàn bình đẳng như miền thực, và cần dạy giải tích ở đại học đồng thời trên miền thực và miền $$p$$-adic.

Tuy nhiên, trong miền $$p$$-adic có một chút nhọc nhằn hơn miền thực: nếu lấy bao đóng đại số của $$\mathbb{Q}_p$$, ta được $$\overline{\mathbb{Q}}_p$$ là không gian vô hạn chiều trên $$\mathbb{Q}_p$$ (thay vì 2 chiều như $$\mathbb{C}$$ trên $$\mathbb{R}$$). Hơn nữa trong $$\overline{\mathbb{Q}}_p$$, dãy Cauchy có thể không hội tụ! Lại phải "làm đầy" $$\overline{\mathbb{Q}}_p$$ để được $$\mathbb{C}_p$$; may thay $$\mathbb{C}_p$$ vẫn giữ được tính đóng đại số và có đủ các tính chất "đẹp" như trường số phức.

## Miền đất hứa

Với Elaci — người thích số học — miền $$p$$-adic quả là miền đất hứa, bởi tính chia hết là cốt lõi của số học. Số $$0$$ chia hết cho luỹ thừa lớn tuỳ ý của mọi số nguyên tố! Xét theo tiêu chuẩn chia hết cho luỹ thừa đủ lớn của $$p$$, số nào chia hết cho luỹ thừa càng cao của $$p$$ thì càng gần $$0$$: nếu $$x = p^\alpha \cdot y$$ với $$y$$ không chia hết cho $$p$$, thì $$\alpha$$ càng lớn kéo theo $$\lvert x \rvert_p = p^{-\alpha}$$ càng nhỏ.

Liệu còn miền đất nào ngoài miền số thực và các miền $$p$$-adic nữa không? Câu trả lời là không, nhờ **Định lý Ostrowski**:

> **Định lý.** *Nếu trên trường số hữu tỷ, ta trang bị một trị tuyệt đối không tầm thường, thì trị tuyệt đối đó phải hoặc là tương đương với trị tuyệt đối thông thường, hoặc là trị tuyệt đối $$p$$-adic với số nguyên tố $$p$$ nào đó.*

*(Hai trị tuyệt đối gọi là tương đương nếu một dãy là Cauchy theo trị tuyệt đối này thì cũng Cauchy theo trị tuyệt đối kia, và ngược lại. Trị tuyệt đối "tầm thường" cho giá trị $$0$$ tại $$0$$ và $$1$$ tại mọi số khác.)*

Lên đường thôi! Đến miền đất hứa $$p$$-adic, nơi Elaci đang chờ đợi bạn.
