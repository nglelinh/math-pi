---
layout: pi_article
issue_slug: "tap7-so11"
section: "Học cùng Pi"
title: "Lý thuyết đồ thị và các cấu trúc đáng chú ý (Phần II)"
author: "Hà Trung (Giáo viên Toán trường THPT chuyên Lê Hồng Phong, Nam Định)"
pages: "24–27"
lang: vi
permalink: /pi/tap7-so11/ly-thuyet-do-thi-va-cac-cau-truc-dang-chu-y-phan-2/
---

## 4. Đồ thị cây

Trong một số tình huống, ta có thể gặp những đồ thị mà số cạnh rất ít (còn gọi là đồ thị thưa). Khi đó, cấu trúc *đồ thị cây* thường sẽ xuất hiện. Ta có định nghĩa về đồ thị cây như sau.

**Định nghĩa 4.1 (Cây).** Một đồ thị được gọi là một *cây* nếu nó liên thông và không chứa một chu trình nào.

![Minh họa đồ thị cây](/public/pi/tap7-so11/figures/fig13-hinh5-do-thi-cay.svg)

*Hình 5. Minh họa đồ thị cây.*

Lưu ý rằng, một đồ thị cây không chứa chu trình, do đó nó không thể chứa một chu trình lẻ cạnh, hay một đồ thị cây cũng đồng thời là một đồ thị lưỡng phân. Nếu đồ thị $$\mathcal{G}$$ gồm một số thành phần liên thông, mà mỗi thành phần liên thông là một cây, thì $$\mathcal{G}$$ còn được gọi là một *rừng*. Ta có định lý sau:

**Định lý 4.1 (Các đặc trưng tương đương của cây).** Cho $$\mathcal{G}$$ là một đồ thị có $$n$$ đỉnh. Khi đó, các phát biểu sau là tương đương:
1. $$\mathcal{G}$$ là một cây;
2. $$\mathcal{G}$$ không có chu trình và có $$n - 1$$ cạnh;
3. $$\mathcal{G}$$ liên thông và có $$n - 1$$ cạnh;
4. $$\mathcal{G}$$ không có chu trình và nếu bổ sung vào một cạnh nối hai đỉnh không kề nhau thì xuất hiện một chu trình duy nhất;
5. $$\mathcal{G}$$ liên thông và nếu bỏ đi một cạnh bất kỳ thì $$\mathcal{G}$$ mất tính liên thông;
6. Mỗi cặp đỉnh trong $$\mathcal{G}$$ được nối với nhau bằng một đường đi duy nhất.

Việc chứng minh định lý trên không khó. Bạn đọc quan tâm có thể tìm hiểu chi tiết chứng minh trong [4]. Để minh họa, chúng ta hãy cùng xét hai ví dụ sau.

**Ví dụ 4.1 (Bài toán dự tuyển thi IMO năm 2019, Croatia đề xuất).** Trong một mạng xã hội, có $$2019$$ người dùng, một số họ là bạn của nhau (quan hệ bạn bè là quan hệ 2 chiều). Ban đầu, có $$1010$$ người mà mỗi người có đúng $$1009$$ bạn và có $$1009$$ người mà mỗi người có đúng $$1010$$ bạn. Tuy nhiên, quan hệ bạn bè trong mạng này không bền vững, những sự kiện tương tự như sự kiện sau có thể lần lượt xảy ra (mỗi thời điểm chỉ có đúng một sự kiện xảy ra):

Ký hiệu $$A, B, C$$ là ba người dùng sao cho $$A$$ là bạn của cả $$B$$ và $$C$$, nhưng $$B$$ và $$C$$ không phải là bạn của nhau. Khi đó $$B$$ và $$C$$ sẽ trở thành bạn, đồng thời $$A$$ không còn là bạn của cả $$B$$ và $$C$$.

Chứng minh rằng, với mọi cấu hình ban đầu, tồn tại một dãy các sự kiện như sự kiện trên mà sau đó, mỗi người dùng chỉ còn tối đa một người bạn.

*Nhận xét.* Bài toán trên rõ ràng có thể phát biểu lại bằng ngôn ngữ của lý thuyết đồ thị như sau. Cho một đồ thị $$\mathcal{G}$$ có $$2019$$ đỉnh. Trong đó, $$1010$$ đỉnh có bậc $$1009$$ và $$1009$$ đỉnh có bậc $$1010$$. Ở mỗi bước, ta có thể: “Chọn ra ba đỉnh $$A, B, C$$ mà $$A$$ nối với cả $$B$$ và $$C$$; còn $$B, C$$ không nối với nhau. Sau đó, xóa hai cạnh $$AB, AC$$ và thêm cạnh $$BC$$ vào đồ thị $$\mathcal{G}$$.”

Gọi mỗi thao tác trên là một thao tác *đảo cạnh*. Ta cần chứng minh rằng, thông qua một dãy các thao tác đảo cạnh, ta có thể tạo ra một đồ thị mà mỗi đỉnh của đồ thị có bậc không vượt quá $$1$$. Không khó để nhận ra, đây chính là một đồ thị rừng.

*Lời giải.* Chú ý rằng một thao tác đảo cạnh bảo toàn tính chất: đồ thị $$\mathcal{G}$$ có ít nhất một đỉnh bậc lẻ và không phải là một đồ thị đầy đủ (tính chất này là hiển nhiên). Ta cũng chú ý rằng, đồ thị ban đầu là liên thông (chứng minh được dành cho bạn đọc như một bài tập). Bây giờ, ta mô tả một thuật toán gồm hai bước để chuyển đồ thị ban đầu về một đồ thị mà bậc của mỗi đỉnh không vượt quá $$1$$.

*Bước 1: Tồn tại một dãy các thao tác đảo cạnh để chuyển đồ thị ban đầu về một đồ thị dạng cây.*

*Chứng minh.* Vì số cạnh của đồ thị giảm đi $$1$$ sau mỗi thao tác đảo cạnh, ta chỉ cần chứng minh: chừng nào đồ thị $$\mathcal{G}$$ còn chứa một chu trình, thì tồn tại một thao tác đảo cạnh sao cho đồ thị mới được tạo ra vẫn liên thông. Ta đi chứng minh đồ thị chứa một chu trình $$\mathcal{Z}$$ và các đỉnh $$A, B, C$$ sao cho hai đỉnh $$A$$ và $$B$$ kề nhau trong chu trình $$\mathcal{Z}$$, đỉnh $$C$$ không nằm trong chu trình $$\mathcal{Z}$$ và kề với đỉnh $$A$$ nhưng không kề với đỉnh $$B$$. Bỏ hai cạnh $$AB, AC$$ và thêm cạnh $$BC$$ sẽ bảo toàn tính liên thông của đồ thị và khẳng định được chứng minh.

![Hình 6: Chu trình Z và ba đỉnh A, B, C](/public/pi/tap7-so11/figures/fig14-hinh6-chu-trinh-z.svg)

*Hình 6. Nếu đồ thị $$\mathcal{G}$$ chứa chu trình $$\mathcal{Z}$$, thì ta vẫn có thể giảm số cạnh của nó.*

Để tìm chu trình $$\mathcal{Z}$$ và các đỉnh $$A, B, C$$; ta sử dụng hai chiến lược sau. Nếu đồ thị $$\mathcal{G}$$ chứa một tam giác, ta xét một đồ thị con đầy đủ lớn nhất $$K$$. Rõ ràng $$K$$ chứa ít nhất ba đỉnh. Vì đồ thị $$\mathcal{G}$$ không là đồ thị đầy đủ, tồn tại một đỉnh $$C$$ không thuộc $$K$$ và kề với một đỉnh $$A$$ thuộc $$K$$. Do tính lớn nhất của $$K$$, có một đỉnh $$B$$ thuộc $$K$$ không kề với đỉnh $$C$$, và do đó ta có thể chọn chu trình $$\mathcal{Z}$$ trong $$K$$ và đi qua cạnh $$AB$$.

Nếu đồ thị $$\mathcal{G}$$ không chứa tam giác, ta xét một chu trình ngắn nhất $$\mathcal{Z}$$ trong đồ thị $$\mathcal{G}$$. Chu trình này không thể là một chu trình Hamilton (tức là chu trình đi qua tất cả các đỉnh của đồ thị, mỗi đỉnh đúng một lần). Thật vậy, nếu không, do tính nhỏ nhất của $$\mathcal{Z}$$, đồ thị $$\mathcal{G}$$ sẽ không chứa thêm một cạnh nào nữa, dẫn đến mỗi đỉnh của đồ thị $$\mathcal{G}$$ đều có bậc bằng $$2$$, mâu thuẫn với việc đồ thị luôn có đỉnh bậc lẻ. Như vậy, $$\mathcal{Z}$$ không là một chu trình Hamilton và vì thế có thể tìm được một đỉnh $$C$$ không thuộc $$\mathcal{Z}$$ và kề với một đỉnh $$A$$ thuộc $$\mathcal{Z}$$. Do đồ thị $$\mathcal{G}$$ không chứa tam giác, đỉnh $$C$$ sẽ không kề với bất kỳ đỉnh $$B$$ nào kề với $$A$$ trong $$\mathcal{Z}$$ và ta chọn được chu trình $$\mathcal{Z}$$ và ba đỉnh $$A, B, C$$.

![Hình 7: Minh họa cách tìm chu trình Z và ba điểm A, B, C](/public/pi/tap7-so11/figures/fig15-hinh7-tim-chu-trinh.svg)

*Hình 7. Minh họa cách tìm chu trình $$\mathcal{Z}$$ và ba điểm $$A, B, C$$.*

*Bước 2: Mọi đồ thị dạng cây đều có thể chuyển về một đồ thị có bậc mỗi đỉnh không vượt quá $$1$$ thông qua một dãy các thao tác đảo cạnh.*

*Chứng minh.* Để ý rằng thao tác đảo cạnh bảo toàn tính chất không chứa chu trình. Do đó, kể từ một cây, sau các thao tác đảo cạnh, ta luôn có một đồ thị không chứa chu trình. Ngoài ra, mỗi thao tác đảo cạnh sẽ giảm số cạnh của đồ thị đi $$1$$ nên đến một lúc nào đó ta không thể thực hiện thêm một thao tác đảo cạnh nào nữa. Khi này bậc của mỗi đỉnh của đồ thị này không vượt quá $$1$$. Thật vậy, nếu có một đỉnh $$A$$ kề với hai đỉnh $$B, C$$ nào đó (khi đó $$B, C$$ không kề nhau vì đồ thị đang xét không chứa chu trình) thì ta có thể thực hiện thêm một thao tác đảo cạnh.

**Ví dụ 4.2 (Kỳ thi chọn đội tuyển Mỹ tham dự EGMO 2020).** Cho $$\mathcal{G} = (V, E)$$ là một đồ thị đơn có $$n$$ đỉnh. Một cạnh $$e$$ của nó được gọi là một *cạnh cổ chai* nếu có thể phân hoạch $$V$$ thành hai tập $$A, B$$ thỏa mãn:
1. Có tối đa $$100$$ cạnh của $$\mathcal{G}$$ có một đầu mút thuộc $$A$$ và đầu mút còn lại thuộc $$B$$;
2. Cạnh $$e$$ là một trong số các cạnh như vậy.

Chứng minh rằng đồ thị $$\mathcal{G}$$ có tối đa $$100(n - 1)$$ cạnh cổ chai.

*Nhận xét.* Con số $$100(n - 1)$$ ít nhiều gợi ý cho ta $$100$$ cấu trúc cây trong đồ thị $$\mathcal{G}$$.

*Lời giải.* Gọi $$F_1$$ là một rừng lớn nhất trong $$\mathcal{G}$$ (nếu $$\mathcal{G}$$ liên thông thì $$F_1$$ chính là một cây). Xóa đi các cạnh của $$F_1$$ và gọi $$F_2$$ là rừng lớn nhất trong đồ thị mới nhận được (vẫn có $$n$$ đỉnh). Cứ tiếp tục như vậy, cho đến $$F_{100}$$ là rừng lớn nhất trong đồ thị nhận được khi xóa đi các cạnh của $$F_1 \cup F_2 \cup \dots \cup F_{99}$$. Giả sử ngược lại, $$\mathcal{G}$$ có nhiều hơn $$100(n - 1)$$ cạnh cổ chai. Mỗi rừng $$F_i$$ (với $$i = 1, \dots, 100$$) (có $$n$$ đỉnh) có tối đa $$n - 1$$ cạnh. Do vậy, tổng số các cạnh trong $$F_1 \cup F_2 \cup \dots \cup F_{100}$$ không vượt quá $$100(n - 1)$$. Vì vậy, vẫn tồn tại một cạnh cổ chai không nằm trong bất kỳ $$F_i, i = 1, 2, \dots, 100$$ nào. Gọi $$x - y$$ là một cạnh như vậy ($$x, y$$ là hai đỉnh của đồ thị). Rõ ràng, trong mỗi $$F_i$$, có một đường đi từ $$x$$ đến $$y$$ vì nếu không, thêm cạnh $$x - y$$ vào $$F_i$$ ta vẫn có một rừng (mâu thuẫn với cách chọn $$F_i$$ lớn nhất). Vì vậy, trong $$\mathcal{G}$$ có ít nhất $$101$$ đường đi từ $$x$$ đến $$y$$, hơn nữa hai đường đi bất kỳ đều không có cạnh chung. Tuy nhiên, khi đó cạnh $$x - y$$ không thể là cạnh cổ chai. Thật vậy, gọi $$A, B$$ là phân hoạch của $$V$$ tương ứng với cạnh cổ chai $$x - y$$. Với mỗi $$i$$, đường đi trong $$F_i$$ từ $$x$$ đến $$y$$ phải chứa một cạnh nối một đỉnh thuộc $$A$$ và một đỉnh thuộc $$B$$. Tóm lại, ta tìm được $$101$$ cạnh của $$\mathcal{G}$$ mà một đầu mút thuộc $$A$$ và đầu mút còn lại thuộc $$B$$ (mâu thuẫn với điều kiện (1)).

Hy vọng rằng qua một số lý thuyết và bài tập minh họa, bạn đọc đã ít nhiều thấy được tiềm năng, sự phong phú và mối liên hệ của lý thuyết đồ thị với nhiều mảng kiến thức khác. Rõ ràng, khi mô hình hóa được một bài toán dưới dạng ngôn ngữ đồ thị, ta có thể tìm ra định hướng tốt trong việc tìm kiếm lời giải. Cụ thể hơn, khi gặp một mô hình đồ thị có nhiều cạnh, ta có thể liên tưởng đến cấu trúc đồ thị lưỡng phân; ngược lại, một mô hình đồ thị ít cạnh làm chúng ta liên tưởng đến đồ thị dạng cây, rừng. Phần cuối của bài viết này là một số bài tập giúp rèn luyện thêm kỹ năng phát hiện và sử dụng các cấu trúc đồ thị lưỡng phân và cây.

## 5. Một số bài toán tự rèn luyện

**Bài 1 (Olympic Canada năm 2020).** Cho đồ thị $$\mathcal{G}$$ có $$19998$$ đỉnh. Mỗi đồ thị con gồm $$9999$$ đỉnh của $$\mathcal{G}$$ đều chứa ít nhất $$9999$$ cạnh. Hỏi $$\mathcal{G}$$ có ít nhất bao nhiêu cạnh?

**Bài 2 (Mở rộng Bài 1).** Cho đồ thị $$\mathcal{G}$$ có $$2n$$ đỉnh. Mỗi đồ thị con $$n$$ đỉnh của $$\mathcal{G}$$ đều có ít nhất $$n$$ cạnh. Chứng minh rằng $$\mathcal{G}$$ có ít nhất $$5n$$ cạnh.

**Bài 3 (Olympic Liên bang Nga năm 2004).** Một quốc gia có $$1001$$ thành phố. Hai thành phố bất kỳ được nối với nhau bằng một con đường một chiều. Mỗi thành phố có $$500$$ con đường đi ra và $$500$$ con đường đi vào. Có một tổ chức ly khai xuất hiện và chiếm đóng $$668$$ thành phố. Chứng minh rằng, trong khu vực ly khai này, từ mỗi thành phố đều có thể đi đến một thành phố khác.

**Bài 4.** Cho đồ thị $$\mathcal{G} = (V, E)$$ thỏa mãn $$\lvert E\rvert = \lvert V\rvert + 4$$. Chứng minh rằng, trong $$\mathcal{G}$$ có hai chu trình không có cạnh chung.

### Tài liệu tham khảo

- [1] Đỗ Đức Thái, *Chuyên đề học tập toán 11*, NXB Đại học Sư phạm Hà Nội.
- [2] Hà Huy Khoái, *Chuyên đề học tập toán 11*, NXB Giáo dục Việt Nam.
- [3] Asratian, Armen S.; Denley, Tristan M. J.; Häggkvist, Roland, *Bipartite Graphs and their Applications*, Cambridge University Press, 1998.
- [4] Bender, Edward A.; Williamson, S. Gill, *Lists, Decisions and Graphs With an Introduction to Probability*, 2010.
- [5] Titu Andreescu, Bogdan Enescu, *Mathematical Olympiad Treasures*, Springer, 2011.
- [6] Website https://artofproblemsolving.com.
