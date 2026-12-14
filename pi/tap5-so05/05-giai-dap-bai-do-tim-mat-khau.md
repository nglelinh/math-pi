---
layout: pi_article
issue_slug: "tap5-so05"
volume: 5
issue: "5"
year: 2021
slug: "giai-dap-bai-do-tim-mat-khau"
section: "Quán Toán"
title: "Giải đáp bài Dò tìm mật khẩu (Pi số tháng 3/2019)"
pages: "20–21"
lang: vi
permalink: /pi/tap5-so05/giai-dap-bai-do-tim-mat-khau/
---

*(Xem Tạp chí Pi tập 3, số 3 tháng 3/2019, trang 55)*

Vừa thấy Vinh, Phong đã chạy đến hỏi:

– Cậu đã đọc xong truyện chưa? Hay lắm đúng không?

Vinh buồn bã:

– Hic, tớ đang đọc thì bị chị tớ tịch thu cho vào vali khóa lại rồi.

– Sao lại thế?

– Tại tớ trêu chị ấy nên chị ấy tức, lấy truyện cho vào cái vali của chị ấy và khóa lại. Vali có mật khẩu nên vẫn chưa lấy lại được.

– Thế có cách nào mò được mật khẩu không?

– Mật khẩu gồm 6 chữ số cơ đấy. Làm sao mò được.

– Uh, thử lần lượt thì biết đến bao giờ mới ra! Thế không dò chị ấy được à? Ví dụ hỏi những câu liên quan đến mật khẩu ấy.

– Tớ cũng thỉnh thoảng giả vờ hỏi nhưng chị ấy cảnh giác lắm. Ngày đầu, hỏi gì cũng không nói; đến ngày hôm sau chắc nguôi nguôi nên lại bảo tớ: *"Thôi, cho một đặc ân nhé. Chị cho hỏi một lần duy nhất, thích hỏi gì cũng được nhưng không được quá 20 câu, với mỗi câu bắt chị chỉ trả lời Đúng hoặc Sai. Đấy nghĩ đi, nếu ra được mật khẩu thì trả truyện cho mà đọc. Thế thôi, không được ý kiến ý cò gì thêm, lèo nhèo nữa là cắt luôn."*

– Hic, đặc ân thế thì khác gì không cho, một triệu phương án, mà chỉ cho hỏi tối đa 20 câu, với câu trả lời kiểu Đúng/Sai thì thấm vào đâu. Nhưng thôi, để tớ về nghĩ xem có cách nào không nhé.

Ngày hôm sau đến lớp, vừa thấy Vinh, Phong đã chạy ngay lại, đưa cho Vinh một tờ giấy:

– Tớ đã tìm được một cách hỏi rồi. Cậu về hỏi chị cậu 20 câu được ghi trong tờ giấy này và ghi cho tớ câu trả lời nhé. Tớ sẽ tìm ra được mật khẩu.

Mấy hôm sau, giờ ra chơi thấy Vinh mặt hớn hở, cầm cuốn truyện đưa cho Phong:

– Nó đây rồi. Hi hi.

Thế nghĩa là các bạn ấy đã tìm được mật khẩu. Không biết Phong đã bày cho Vinh những câu hỏi gì, và cậu ta đã làm thế nào để tìm ra được mật khẩu, nhờ những câu trả lời nhỉ? Tò mò quá. Các bạn biết cách thì nói ngay cho Pi với nhé.

---

### Lời giải

Có một vài cách để giải quyết tình huống của hai bạn Vinh và Phong. Một trong những cách đó là ta có thể làm đơn giản theo cách dưới đây.

Ví dụ, mật mã là $$843712$$. Ta sẽ hỏi những câu kiểu như sau:

- **Câu hỏi 1:** Nếu đem số đó chia cho $$2$$ thì có dư không? — Trả lời: *Không*.
- **Câu hỏi 2:** Nếu đem thương chia cho $$2$$ thì có dư không? — Trả lời: *Không*.
- **Câu hỏi 3:** Nếu tiếp tục đem thương chia cho $$2$$ thì có dư không? — Trả lời: *Không*.

Hai mươi câu hỏi được hỏi giống nhau như trên. Câu trả lời *Không* thì được ký hiệu là $$0$$ và câu trả lời *Có* được ký hiệu là $$1$$. Dãy kết quả được đặt từ phải sang trái. Chẳng hạn với mật khẩu là $$843712$$ như trên thì dãy kết quả sẽ là:

$$11001101111111000000_2.$$

Đây chính là cách viết trong hệ nhị phân của số $$843712$$ (vì $$2^{20} = 1\,048\,576 > 999\,999$$ nên 20 bit hoàn toàn biểu diễn được mọi số có 6 chữ số).

Có thể bạn Phong đã tìm được cách làm này và bày cho Vinh nên hai bạn đã nhanh chóng tìm được mật khẩu để lấy lại được quyển truyện mà mình yêu thích. Giỏi toán cũng có lợi quá các bạn nhỉ!
