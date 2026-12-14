---
layout: pi_article
issue_slug: "tap3-so04"
volume: 3
issue: 4
year: 2019
slug: "nghe-thuat-rung-chuong-nha-tho"
section: "Toán học và Đời sống"
title: "Nghệ thuật rung chuông nhà thờ"
author: "Burkard Polster, Marty Ross"
pages: "3–9"
lang: vi
permalink: /pi/tap3-so04/nghe-thuat-rung-chuong-nha-tho/
---

*(Phó Nhật An dịch từ nguyên bản tiếng Anh)*

## Các quy tắc rung chuông

Tại nhà thờ Thánh Paul ở Melbourne (Australia) có 12 chuông chính, đánh số từ chuông nhỏ nhất (chuông 1, nốt cao nhất) đến chuông lớn nhất (chuông 12, nốt trầm nhất). Mỗi lần rung tất cả các chuông theo một thứ tự gọi là một **biến đổi** — về mặt toán học chính là một **hoán vị** của các chiếc chuông (ví dụ `3214` với 4 chuông).

Một dãy các biến đổi phải tuân theo ba quy tắc:

1. Dãy bắt đầu và kết thúc bằng biến đổi `1234` (gọi là một *vòng* — *round*).
2. Ngoại trừ biến đổi `1234` ở đầu và cuối, không có biến đổi nào được lặp lại trong dãy.
3. Từ một biến đổi sang biến đổi kế tiếp, mỗi chiếc chuông chỉ được dịch chuyển tối đa **một vị trí** trong thứ tự rung chuông của nó (tức chỉ đổi chỗ với chuông kề bên hoặc giữ nguyên).

Ví dụ cho 4 chuông là khúc **Plain Bob Minimus**, gồm đủ $$4! = 24$$ biến đổi khác nhau — gọi là một **khúc hoàn chỉnh**.

![Khúc Plain Bob Minimus với tất cả 24 hoán vị của bốn chiếc chuông](/public/pi/tap3-so04/figures/plain-bob-minimus-chuong.svg)

## Thêm nhiều biến đổi nữa...

Để chuyển từ một khúc hoàn chỉnh với $$n - 1$$ chuông sang $$n$$ chuông, ta viết mỗi biến đổi của $$n - 1$$ chuông lặp lại $$n$$ lần rồi chèn chữ số $$n$$ dao động từ phải sang trái và ngược lại. Tổng quát, một khúc hoàn chỉnh cho $$n$$ chuông gồm $$n!$$ biến đổi (với mỗi biến đổi mất khoảng 2 giây):

| Số chuông | Tên khúc | Số biến đổi | Thời gian |
|---|---|---|---|
| 3 | Singles | 6 | 12 giây |
| 4 | Minimus | 24 | 48 giây |
| 5 | Doubles | 120 | 4 phút |
| 6 | Minor | 720 | 24 phút |
| 7 | Triples | 5.040 | 2 tiếng 48 phút |
| 8 | Major | 40.320 | 22 tiếng 24 phút |
| 9 | Caters | 362.880 | 8 ngày 10 tiếng |
| 10 | Royal | 3.628.800 | 84 ngày |
| 11 | Cinques | 39.916.800 | 2 năm 194 ngày |
| 12 | Maximus | 479.001.600 | 30 năm 138 ngày |
| 16 | — | 20.922.789.888.000 | 1.326.914 năm |

Khúc hoàn chỉnh dài nhất từng được thực hiện bởi sức người cho 8 chuông (khúc Major, 40.320 biến đổi) diễn ra tại xưởng đúc chuông Loughborough năm 1963 trong 17 giờ 58 phút.

## Giải thích bằng toán học

- **Lý thuyết nhóm:** 8 hoán vị ở cột thứ nhất của *Plain Bob Minimus* tương ứng với 8 phép đối xứng của hình vuông (nhóm nhị diện $$D_4$$). Việc tách *Plain Bob Minimus* thành ba cột chính là sự phân hoạch nhóm đối xứng $$S_4$$ thành các lớp kề của nhóm đối xứng hình vuông.
- **Lý thuyết đồ thị:** Nếu coi mỗi hoán vị là một đỉnh của đồ thị và nối hai đỉnh có thể chuyển tiếp hợp lệ bằng một cạnh, thì một khúc hoàn chỉnh chính là một **chu trình Hamilton** trên đồ thị đó. Với 4 chiếc chuông, có tất cả $$10.792$$ khúc *Minimus* khác nhau có thể tạo ra.

Lý do cơ học dẫn đến quy tắc thứ ba là vì các chiếc chuông nhà thờ rất nặng (tới 1,5 tấn ở nhà thờ Thánh Paul), một khi đã lắc thì rất khó thay đổi nhịp độ đột ngột, nên mỗi lượt chỉ có thể dịch chuyển tối đa một vị trí.
