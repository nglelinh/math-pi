---
layout: pi_article
issue_slug: "tap7-so10"
volume: 7
issue: "10"
year: 2023
slug: "05-mot-bo-toc-ky-la"
section: "Toán của Bi"
title: "Một bộ tộc kỳ lạ"
author: "Gia Dương"
pages: "22"
lang: vi
permalink: /pi/tap7-so10/05-mot-bo-toc-ky-la/
---

*Gia Dương*

Thám tử Xuân Phong có một lần bị lạc trên một hòn đảo xa tít tắp giữa đại dương sau một vụ đắm tàu. Khi tỉnh dậy, thám tử biết mình đã được cứu sống bởi một bộ tộc khá kỳ lạ. Người dân của bộ tộc được chia thành $$3$$ loại người – người Thật thà, người Nói dối và người Phụ hoạ, hơn nữa ai cũng biết rõ về tất cả những người còn lại, ai là thuộc loại người nào. Sau khi Xuân Phong được chiêu đãi no nê bởi vị thủ lĩnh bộ lạc và được thay quần áo tinh tươm, tất cả $$500$$ thổ dân bộ tộc đứng thành hàng ngang trước mặt Xuân Phong để ra mắt chào mừng vị thám tử. Xuân Phong đưa ra câu hỏi sau cho họ: *“Trên hòn đảo này có phải là số người Thật thà nhiều hơn số người Nói dối hay không?”*. Các thổ dân lần lượt trả lời một cách dõng dạc “Không” hoặc “Có” để tất cả mọi người còn lại đều nghe thấy.

Người Thật thà thì luôn nói thật, người Nói dối thì luôn nói dối, còn một người Phụ hoạ thì trả lời như đa số những người đã trả lời trước anh ta, còn nếu như số câu trả lời “Có” và “Không” trước đó mà bằng nhau thì người Phụ hoạ sẽ trả lời “Có” hoặc “Không” tuỳ ý.

Sau khi cả $$500$$ thổ dân đã trả lời xong, Xuân Phong thấy số câu trả lời “Có” là $$250$$. Hỏi trong bộ tộc đó có nhiều nhất bao nhiêu người Phụ hoạ?

---

### Lời giải, đáp án

*(Đăng tại trang 15 và trang 56)*

Ta sẽ gọi chung những người Thật thà và những người Nói dối của bộ tộc đó là những người sống theo nguyên tắc. Tiếp theo ta có $$2$$ cách lập luận.

**Cách 1:** Có $$250$$ câu trả lời “Có”, $$250$$ câu trả lời “Không”. Mỗi một người Phụ hoạ không thể làm tăng số câu trả lời thiểu số trong số “Có” hoặc “Không” tính đến trước anh ta, trong khi người “nguyên tắc” mới tạo ra sự thay đổi của số câu trả lời thiểu số này. Do số câu trả lời thiểu số tăng dần từ $$0$$ tới $$250$$, và với mỗi một câu trả lời mới, số câu trả lời thiểu số thay đổi không quá $$1$$, nên số những người sống theo nguyên tắc của bộ tộc phải ít nhất là $$250$$ người. Do đó số người Phụ hoạ tối đa là $$250$$ người.

**Cách 2:** Ta sẽ dõi theo các *Đối trọng* – đó là hiệu số giữa số lượng câu trả lời “Có” và “Không” tại từng thời điểm. Quy ước tại thời điểm trước khi người đứng đầu dãy trả lời, Đối trọng bằng $$0$$. Do tổng cộng có $$250$$ câu trả lời “Có”, $$250$$ câu trả lời “Không”, tại thời điểm ban đầu và thời điểm cuối (sau khi người cuối dãy trả lời), các Đối trọng này đều bằng $$0$$. Với mỗi câu trả lời mới, Đối trọng sẽ thay đổi thêm hoặc bớt đúng $$1$$ đơn vị. Các Đối trọng bằng $$0$$ sẽ chia dãy $$500$$ thổ dân thành các nhóm. Trong mỗi nhóm các Đối trọng có dấu không đổi.

Những người Phụ hoạ luôn làm tăng giá trị tuyệt đối của các Đối trọng. Như vậy, để làm Đối trọng quay về $$0$$, số các thổ dân sống theo nguyên tắc ở trong mỗi nhóm phải nhiều hơn hoặc bằng số những người Phụ hoạ. Điều này đúng cho mỗi nhóm, do đó cũng đúng cho toàn bộ cả $$500$$ thổ dân của bộ lạc.

Sau đây ta đưa ra tình huống mà có đúng $$250$$ người Phụ hoạ. Giả sử bộ lạc có $$250$$ người theo nguyên tắc, gồm $$k$$ người Thật thà và $$250 - k$$ người Nói dối ($$k$$ tuỳ ý sao cho $$125 < k < 250$$), còn lại là $$250$$ người Phụ hoạ.

Ta xếp $$k$$ người Phụ hoạ đứng đầu tiên, với giả sử người đầu tiên trả lời “Không”, $$k$$ người này sẽ trả lời như nhau là “Không”. Tiếp theo ta xếp $$k$$ người Thật thà, họ đều trả lời là “Có”. Bây giờ số trả lời “Không” và “Có” bằng nhau, nên $$250 - k$$ người Phụ hoạ sẽ được xếp tiếp theo đó với câu trả lời “Có” như nhau (giả sử người đầu tiên trong số $$250 - k$$ người này trả lời “Có”). Còn lại $$250 - k$$ người Nói dối với trả lời “Không” được xếp cuối hàng.

**Đáp số:** $$250$$ người Phụ hoạ.
