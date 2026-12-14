---
layout: pi_article
issue_slug: "tap2-so09"
volume: 2
issue: 9
year: 2018
slug: "domino-va-triomino-phan-cuoi"
section: "Toán của Bi"
title: "Domino và Triomino (phần cuối)"
author: "Đào Thị Thu Hà"
pages: "53–57"
lang: vi
permalink: /pi/tap2-so09/domino-va-triomino-phan-cuoi/
---

# DOMINO VÀ TRIOMINO *(tiếp theo và hết)*

Ở phần trước (xem Tạp chí Pi tập 2, số tháng 8.2018, trang 56 – 58), chúng mình đã tìm hiểu về luật chơi Triomino và đôi điều nho nhỏ liên quan đến luật chơi ấy. Trong phần cuối này, chúng mình sẽ cùng nhau đếm xem mỗi bộ Triomino có tất cả bao nhiêu quân, cùng nhau tính xem sau nước đi đầu tiên của một ván triomino sẽ có thể có bao nhiêu phương án đi nước thứ hai, và cuối cùng, tiếp tục tìm hiểu xem luật chơi Triomino còn có những gì nữa, ngoài những điều các em đã biết ở phần trước.

Hẳn các em còn nhớ, để đếm xem một bộ Domino có bao nhiêu quân, chúng mình đã dựa vào sự so sánh số chấm ở hai đầu của quân domino để phân chia chúng thành các loại (loại "bò" và loại không "bò"), rồi đếm xem có bao nhiêu quân mỗi loại. Bây giờ, chúng mình cũng sẽ làm tương tự thế, để đếm xem một bộ Triomino có bao nhiêu quân, các em nhé.

Trên mặt của mỗi quân triomino có ba số. Vì thế, dựa vào sự so sánh các số trên mặt của quân triomino, chúng mình có thể phân chia các quân của một bộ triomino thành ba loại:

– Loại 1: Gồm các quân triomino có ba số bằng nhau (như quân $$(4, 4, 4)$$ ở Hình 1, chẳng hạn);

![Hình 1 quân triomino (4, 4, 4)](/public/pi/tap2-so09/figures/triomino-hinh1.svg)

– Loại 2: Gồm các quân triomino mà trong ba số, có đúng hai số bằng nhau (như quân $$(1, 4, 4)$$ ở Hình 2, chẳng hạn);

![Hình 2 quân triomino (1, 4, 4)](/public/pi/tap2-so09/figures/triomino-hinh2.svg)

– Loại 3: Gồm các quân triomino có ba số đôi một khác nhau (như quân $$(1, 3, 4)$$ ở Hình 3, chẳng hạn).

![Hình 3 quân triomino (1, 3, 4)](/public/pi/tap2-so09/figures/triomino-hinh3.svg)

Để có thể đếm xem có bao nhiêu quân triomino mỗi loại, trước hết, chúng mình cần biết thế nào là hai quân triomino khác nhau.

Người ta coi *hai quân triomino là khác nhau nếu không thể chồng khít quân này lên quân kia sao cho hai số ở mỗi cặp góc chồng lên nhau bằng nhau*. (Chồng có nghĩa là đặt quân này lên trên quân kia, đảm bảo lưng của quân ở trên áp vào mặt của quân ở dưới). Ví dụ, xét hai quân triomino ở Hình 4:

![Hình 4 hai quân triomino (0, 1, 4)](/public/pi/tap2-so09/figures/triomino-hinh4.svg)

Quan sát kỹ hình các em sẽ thấy, không thể chồng khít quân này lên quân kia sao cho hai số ở mỗi cặp góc chồng lên nhau bằng nhau. Vì thế, hai quân triomino trong Hình 4 là hai quân khác nhau.

**Câu hỏi 6:** Có bao nhiêu quân triomino loại 1?

Một câu hỏi thật dễ, phải không các em?

Để có được một quân triomino loại này, ta cần lấy một số nằm trong phạm vi từ $$0$$ đến $$5$$, rồi ghi số đó vào ba góc của một hình tam giác đều. Ta biết rằng, từ $$0$$ đến $$5$$ có $$6$$ số, nên sẽ có $$6$$ cách lấy một số từ các số đó, và vì thế số quân triomino loại 1 sẽ là $$6$$.

**Câu hỏi 7:** Có bao nhiêu quân triomino loại 2?

Câu hỏi này đã không còn dễ như câu hỏi trước nữa rồi.

Trong Hình 2 là một quân triomino mà trên mặt của nó có ghi ba số $$1, 4$$ và $$4$$. Các em hãy quan sát hình đó và nghĩ xem, liệu có hay không một quân triomino, khác với quân ở trong hình và trên mặt cũng có ghi ba số $$1, 4, 4$$? Và nếu có thì là mấy quân? Trả lời xong những câu hỏi này là em đã tính được số quân triomino đôi một khác nhau, mà trên mặt của chúng cùng ghi một nhóm ba số, gồm hai số bằng nhau và số thứ ba khác với hai số ấy. (Em có biết vì sao không?). Tính được con số ấy rồi, để trả lời được câu hỏi 7, em cần làm gì tiếp theo nhỉ? Đúng rồi, điều cần làm tiếp theo là tính xem từ các số $$0, 1, 2, 3, 4, 5$$, ta tạo ra được bao nhiêu nhóm ba số, mà trong mỗi nhóm có đúng hai số bằng nhau.

Thế là các em đã biết cách tìm ra câu trả lời cho câu hỏi 7 rồi; việc bây giờ chỉ còn là thực hiện các tính toán cụ thể nữa thôi.

Chúng mình chuyển sang đếm số quân triomino loại 3 nhé.

Hiểu cách đếm số quân triomino loại 2 rồi thì việc tìm ra cách đếm số quân triomino loại 3 chẳng còn gì là khó với chúng mình nữa, phải không các em?

**Câu hỏi 8:** Trong Hình 4 là hai quân triomino khác nhau và trên mặt của chúng cùng có các số $$0, 1, 4$$. Theo em, còn hay không một quân triomino, mà trên mặt cũng có ghi các số $$0, 1, 4$$, và đồng thời, khác cả hai quân trong hình đó?

**Câu hỏi 9:** Với ba số đôi một khác nhau cho trước, có bao nhiêu quân triomino đôi một khác nhau và trên mặt của quân nào cũng có ghi ba số đó?

**Câu hỏi 10:** Từ các số $$0, 1, 2, 3, 4, 5$$, ta tạo ra được bao nhiêu nhóm ba số đôi một khác nhau?

Để trả lời câu hỏi trên, cách đơn giản nhất, dễ thấy nhất là liệt kê ra tất cả các nhóm ba số đôi một khác nhau có thể tạo ra được từ các số $$0, 1, 2, 3, 4, 5$$, rồi đếm. Làm theo cách này, tuy mộc mạc, đơn giản, nhưng nếu chủ quan, trước khi làm không chịu suy tính các "sự cố" có thể xảy ra thì rất dễ nhầm lẫn đấy, vì rất có thể trong quá trình liệt kê, có những nhóm ba số bị liệt kê lặp đi lặp lại mà mình không nhận ra (do hoa mắt, chẳng hạn). Vì thế, trước khi liệt kê, các em nên đề ra một nguyên tắc, đảm bảo chắc chắn mỗi nhóm được ghi sau không trùng với bất cứ nhóm nào đã được ghi ra trước đó. Chẳng hạn, có một nguyên tắc, mà nếu liệt kê lần lượt các nhóm ba số theo nguyên tắc đó, ta sẽ có dãy các nhóm ba số sau đây (để thể hiện nhóm gồm ba số $$a, b, c$$, ta viết $$\{a, b, c\}$$ nhé):

$$\{0, 1, 2\}, \{0, 1, 3\}, \{0, 1, 4\}, \{0, 1, 5\}, \{0, 2, 3\},$$

$$\{0, 2, 4\}, \{0, 2, 5\}, \{0, 3, 4\}, \{0, 3, 5\}, \{0, 4, 5\},$$

$$\{1, 2, 3\}, \{1, 2, 4\}, \{1, 2, 5\}, \{1, 3, 4\}, \{1, 3, 5\},$$

$$\{1, 4, 5\}, \{2, 3, 4\}, \{2, 3, 5\}, \{2, 4, 5\}, \{3, 4, 5\}.$$

**Câu hỏi 10.1:** Em có thể nêu nguyên tắc liệt kê của dãy trên?

**Câu hỏi 10.2:** Từ nguyên tắc em tìm ra khi trả lời câu hỏi trên, em có thấy một cách làm nào khác để trả lời câu hỏi 10, mà không cần liệt kê cụ thể các nhóm ba số?

**Câu hỏi 11:** Có tất cả bao nhiêu quân triomino loại 3?

Đã biết câu trả lời của các câu hỏi 9 và 10 thì việc trả lời câu hỏi 11 là dễ ợt, các em nhỉ? Chỉ một phép nhân!

**Câu hỏi 12:** Một bộ triomino có tất cả bao nhiêu quân?

Tất nhiên, khi đã trả lời xong các câu hỏi 6, 7 và 11 thì để trả lời câu hỏi trên, chỉ cần làm một phép cộng. Nếu tính đúng, các em sẽ phải ra đáp số là $$76$$ quân đấy nhé.

Qua việc đếm trên đây, ngoài việc biết được một bộ triomino có tất cả bao nhiêu quân, chúng mình còn biết, trong bộ có những quân triomino như thế nào. Để củng cố điều này, các em hãy trả lời các câu hỏi sau nhé.

**Câu hỏi 13:** Có thể dùng bao nhiêu quân triomino để ghép hợp lệ với quân trong Hình 5?

![Hình 5 quân triomino (4, 4, 4)](/public/pi/tap2-so09/figures/triomino-hinh5.svg)

**Câu hỏi 14:** Có thể dùng bao nhiêu quân triomino để ghép hợp lệ với quân trong Hình 6, với điều kiện nơi ghép phải là cạnh được khoanh đỏ?

![Hình 6 quân triomino (1, 4, 4) khoanh cạnh (4, 4)](/public/pi/tap2-so09/figures/triomino-hinh6.svg)

**Câu hỏi 15:** Có thể dùng bao nhiêu quân triomino để ghép hợp lệ với quân trong Hình 7, với điều kiện nơi ghép phải là cạnh được khoanh đỏ?

![Hình 7 quân triomino (1, 4, 4) khoanh cạnh (1, 4)](/public/pi/tap2-so09/figures/triomino-hinh7.svg)

**Câu hỏi 16:** Có thể dùng bao nhiêu quân triomino để ghép hợp lệ với quân trong Hình 8, với điều kiện nơi ghép phải là cạnh được khoanh đỏ?

![Hình 8 quân triomino (0, 1, 4) khoanh cạnh (1, 4)](/public/pi/tap2-so09/figures/triomino-hinh8.svg)

**Câu hỏi 17:** Có thể dùng bao nhiêu quân triomino để đi tiếp nước thứ hai, nếu quân triomino được dùng để đi nước đầu tiên của ván chơi là:

a. Quân triomino loại 1?

b. Quân triomino loại 2?

c. Quân triomino loại 3?

Tới giờ, chúng mình đã biết những điều cần thiết về bộ triomino, đã thành thạo các nước đi. Vì thế, đã tới lúc có thể ngồi với nhau sau những giờ học bài mệt mỏi, để cùng thư giãn với triomino được rồi đấy. Nhưng cơ mà, luật chơi là thế nào ấy nhỉ? Nhớ lại phần trước, chỉ mới thấy cách tính điểm, thưởng điểm trong quá trình chơi; còn bao điều cần biết mà chưa thấy. Ví dụ như bao nhiêu người được tham gia chơi, bắt đầu chơi thế nào, lúc nào thì kết thúc ván chơi, ...? Các em đọc tiếp phần dưới đây để biết thêm về luật chơi nhé.

Theo luật, tham gia một ván chơi triomino, được phép có từ hai đến sáu người (không phân biệt tuổi tác, giới tính, nghề nghiệp). Những người chơi ngồi đối diện nhau (nếu là hai người) hoặc ngồi thành một vòng tròn, cùng quay mặt vào nhau (nếu số người chơi từ ba đến sáu).

Để bắt đầu chơi, người ta lấy bộ triomino ra, đặt úp tất cả các quân triomino xuống mặt bàn (hay mặt sàn, mặt giường, mặt ghế, ...). Tiếp theo, mỗi người chơi sẽ tự lấy từ đó một số quân cho mình, theo quy định:

– Nếu có hai người chơi thì mỗi người lấy $$9$$ quân;

– Nếu có ba hoặc bốn người chơi thì mỗi người lấy $$7$$ quân;

– Nếu có năm hoặc sáu người chơi thì mỗi người lấy $$6$$ quân.

Vì bộ triomino có $$76$$ quân nên với quy định trên, sau khi mọi người chơi đã lấy đủ số quân cho mình, trên mặt bàn vẫn còn ít nhất $$40$$ quân, để mọi người tiếp tục bốc trong quá trình chơi.

Như mọi trò chơi khác, một trong những điều cần làm để khai cuộc là xác định người sẽ đi nước đầu tiên. Nếu như trong bóng đá hay quần vợt, người ta dùng cách tung đồng xu để tìm ra đội đưa bóng vào cuộc hay người bắt đầu giao bóng trước, thì ở trò chơi triomino, việc xác định người đi nước đầu tiên hoàn toàn do những người chơi tự quyết định. Có thể dùng cách oẳn tù tì, hay dùng cách bắt thăm (một trong những cách bắt thăm là mỗi người nhặt một quân trong những quân đang nằm sấp trên mặt bàn và tính tổng các số ghi trên mặt của quân ấy, ai có tổng lớn nhất (hoặc bé nhất) thì được đi nước đầu tiên), hay nếu trong những người chơi chỉ có một bạn nữ thì nhường cho bạn nữ đi nước đầu tiên, ....

Nếu chỉ có hai người chơi thì hai người sẽ luân phiên nhau thực hiện các nước đi. Nếu có từ ba đến sáu người chơi, sau khi nước đầu tiên được đi thì người ngồi ngay bên tay phải người đi nước đầu tiên sẽ đi nước thứ hai, người ngồi ngay bên tay phải người đi nước thứ hai sẽ đi nước thứ ba, ...; cứ như thế, theo chiều ngược chiều kim đồng hồ, mọi người chơi lần lượt đi các nước của mình.

Nếu một người nào đó, ở lượt của mình không muốn dùng quân triomino đang có trên tay để thực hiện nước đi hoặc không thể thực hiện nước đi do trên tay không có quân triomino phù hợp thì phải bốc một quân trong số các quân đang nằm sấp trên mặt bàn (nếu có). Sau khi bốc xong, nếu người đó vẫn không muốn thực hiện nước đi hoặc vẫn không thực hiện được nước đi thì gõ "cạch" một nhát xuống mặt bàn để chuyển tiếp lượt chơi cho người tiếp theo. Trường hợp cần bốc nhưng trên mặt bàn không còn quân nằm sấp nào, chỉ cần gõ "cạch" để chuyển tiếp lượt chơi. Mỗi lần bốc một quân triomino như thế, người bốc bị trừ $$5$$ điểm.

Trong quá trình chơi, sẽ có một thời điểm xảy ra một trong hai tình huống sau:

- *Tình huống 1: Lần đầu tiên trong quá trình chơi, có một người, ngay sau khi thực hiện xong nước đi của mình, trên tay không còn một quân triomino nào nữa.*
- *Tình huống 2: Mọi người chơi đều còn quân trên tay, nhưng không một người nào có thể thực hiện nước đi, và đồng thời, trên mặt bàn không còn một quân nằm sấp nào.*

Nếu tình huống 2 xảy ra thì ván chơi được kết thúc ngay tại thời điểm xảy ra tình huống đó.

Nếu xảy ra tình huống 1 thì cuộc chơi sẽ được kết thúc ngay tại thời điểm đó, nếu người hết quân trên tay (được nói đến trong tình huống) là người ngồi ngay bên tay trái người đi nước đầu tiên (hoặc là người đi nước thứ hai, nếu chỉ có hai người chơi); trường hợp ngược lại, cuộc chơi được tiếp tục cho đến khi người ngồi ngay bên tay trái người đi nước đầu tiên thực hiện xong nước đi của mình ở vòng chơi đó. Ví dụ, có ba (và chỉ ba) bạn Bi, Phi, Pi cùng chơi; Phi ngồi ngay bên tay phải Bi và Pi ngồi ngay bên tay phải Phi. Giả sử, Bi là người thực hiện nước đi đầu tiên. Khi đó:

– Nếu Pi là người đầu tiên không còn quân nào trên tay, thì cuộc chơi kết thúc ngay sau nước đi "hết quân" của Pi.

– Nếu Phi là người đầu tiên không còn quân nào trên tay, thì ngay sau nước đi "hết quân" của Phi, Pi được đi thêm một nước nữa, rồi cuộc chơi kết thúc.

– Nếu Bi là người đầu tiên không còn quân nào trên tay, thì ngay sau nước đi "hết quân" của Bi, Phi và Pi, mỗi bạn được đi thêm một nước nữa, rồi cuộc chơi kết thúc.

Lưu ý rằng, trong quá trình chơi tiếp (nếu có) sau khi có người đầu tiên hết quân trên tay, có thể có những người khác cũng hết quân trên tay ngay sau khi thực hiện nước đi cuối cùng của mình. Luật chơi quy định: mỗi người hết quân trên tay đều được thưởng $$25$$ điểm.

Sau khi ván chơi kết thúc, điểm số của mỗi người chơi được tính như sau: Điểm số của ván chơi bằng số điểm đã tích lũy được trong quá trình chơi trừ đi tổng tất cả các số được ghi trên mặt của tất cả các quân mà người đó còn giữ trên tay (khi ván chơi kết thúc). Việc xét "giải" cho người chơi được thực hiện theo nguyên tắc xét theo điểm của ván chơi, từ cao xuống thấp. Chẳng hạn, người cao điểm nhất được Huy chương Vàng, người cao điểm thứ hai được Huy chương Bạc, người điểm cao thứ ba được Huy chương Đồng, người điểm cao thứ tư được Bằng khen, ...

Cuối cùng là một câu hỏi dành cho các em:

**Câu hỏi 17:** Hai bạn Pi và Bi cùng chơi một ván triomino. Có một thời điểm mà "trận đồ" triomino trên bàn chơi như ở Hình 9:

![Hình 9 trận đồ triomino trên bàn chơi](/public/pi/tap2-so09/figures/triomino-hinh9.svg)

Biết rằng, trong số các quân triomino mà Pi cầm trên tay có quân $$(0, 0, 0)$$, còn trong số các quân triomino mà Bi cầm trên tay có quân $$(1, 1, 1)$$ (xem Hình 10).

![Hình 10 hai quân (0, 0, 0) và (1, 1, 1)](/public/pi/tap2-so09/figures/triomino-hinh10.svg)

Hỏi ván chơi nói trên của Pi và Bi sẽ kết thúc theo kiểu tình huống nào (1 hay 2)? Vì sao?
