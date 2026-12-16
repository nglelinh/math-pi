---
layout: pi_article
issue_slug: "tap8-so07-08"
section: "Đố vui & Đáp án"
title: "Đố vui & Lời giải, đáp án"
authors: "Quế Chi (st)"
pages: "10, 62, Bìa 4"
lang: vi
permalink: /pi/tap8-so07-08/15-do-vui-va-loi-giai-dap-an/
---

## Đố vui *(Bìa 4)*

*Quế Chi (st)*

Trong một dãy phố có $$4$$ căn nhà xếp thành một hàng, có một con chuột và một con mèo sinh sống. Mỗi đêm, chuột di chuyển từ căn nhà mà nó ở tối hôm trước sang một căn nhà bên cạnh và ở đó suốt đêm. Mỗi đêm, mèo chỉ được phép chọn một căn nhà bất kỳ và tìm kiếm chuột ở đó: nếu căn nhà có chuột, nó sẽ bắt được chuột. Hỏi mèo có cách nào chắc chắn bắt được chuột hay không?

---

## Lời giải, đáp án

### 1. Lời giải *Cuộc điều tra thú vị* *(trang 10)*

Với câu hỏi thứ $$4$$, cả người luôn nói thật và người luôn nói dối đều trả lời *"có"*. Do đó ở địa phương đó có tất cả $$100$$ người dân.

Ở ba câu hỏi đầu, tổng số câu trả lời *"có"* là $$40 + 50 + 70 = 160$$. Với mỗi người trung thực, trong $$3$$ câu hỏi đầu họ chỉ trả lời *"có"* đúng $$1$$ lần (vì mỗi người chỉ thuộc đúng $$1$$ trong $$3$$ phe). Ngược lại, mỗi người luôn nói dối sẽ trả lời *"có"* đúng $$2$$ lần trong $$3$$ câu hỏi đầu.

- **Cách 1:** Giả sử có $$x$$ người luôn nói thật thì có $$100 - x$$ người luôn nói dối. Tổng số câu trả lời *"có"* ở $$3$$ câu hỏi đầu là:

$$x + 2(100 - x) = 160 \implies 200 - x = 160 \implies x = 40.$$

- **Cách 2:** Nếu cả $$100$$ người đều nói dối thì tổng số câu trả lời *"có"* ở $$3$$ câu hỏi đầu là $$200$$. Mỗi khi thay $$1$$ người nói dối bằng $$1$$ người nói thật thì tổng số câu trả lời *"có"* giảm đi $$1$$. Vì thực tế chỉ có $$160$$ câu trả lời *"có"* (ít hơn $$40$$ câu) nên có đúng $$40$$ người dân luôn nói thật.

*Đáp số:* $$40$$ người dân luôn nói thật.

### 2. Lời giải *Đố vui* *(trang 62)*

Mèo có thể sử dụng chiến lược sau để chắc chắn bắt được chuột. Trước tiên, đánh số $$1, 2, 3, 4$$ các căn nhà từ trái qua phải.

Đầu tiên, mèo lần lượt tìm chuột ở các căn nhà: ngày đầu ở căn $$1$$, ngày $$2$$ ở căn $$2$$, ngày $$3$$ ở căn $$3$$ và ngày $$4$$ ở căn $$4$$. Nếu mèo chưa bắt được chuột sau khi tìm ở căn $$4$$ thì có nghĩa là trong $$4$$ đêm đó, mèo và chuột đã không gặp nhau mà chỉ có thể di chuyển ngược chiều nhau giữa hai căn nhà liền kề. Vì vậy trong $$4$$ đêm đó, số thứ tự của căn nhà mèo ở và căn nhà chuột ở luôn khác tính chẵn lẻ với nhau: khi mèo ở căn nhà số chẵn thì chuột ở căn nhà số lẻ và ngược lại.

Sau khi không tìm được chuột ở căn nhà số $$4$$, mèo sẽ ở lại đó thêm $$1$$ tối nữa (ngày $$5$$ vẫn tìm ở căn $$4$$); khi này số thứ tự căn nhà có mèo và căn nhà có chuột sẽ có cùng tính chẵn lẻ. Bây giờ, mèo di chuyển theo chiều ngược lại, tìm chuột lần lượt ở các căn nhà $$4, 3, 2, 1$$. Với cách này, mèo và chuột chắc chắn sẽ ở cùng một căn nhà vào một đêm nào đó, vì thế mèo sẽ bắt được chuột.
