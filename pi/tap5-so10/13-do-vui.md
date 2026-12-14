---
layout: pi_article
issue_slug: "tap5-so10"
volume: 5
issue: "10"
year: 2021
slug: "do-vui"
section: "Đố vui"
title: "Đố vui"
author: "Hoàng Dũng"
pages: "64"
lang: vi
permalink: /pi/tap5-so10/do-vui/
---

Một công ty vận tải nhận được một đơn hàng yêu cầu vận chuyển một số thùng hàng với tổng khối lượng là $$10$$ tấn, và mỗi thùng hàng có khối lượng không quá $$1$$ tấn nhưng không rõ số lượng các thùng hàng là bao nhiêu. Mỗi chiếc xe của công ty vận tải có thể chở được không quá $$3$$ tấn hàng. Hỏi công ty phải điều động bao nhiêu chiếc xe để đảm bảo có thể chở hết được số hàng trong một lần.

---

**Lời giải** *(Tạp chí Pi số này, trang 61).*

Tổng khối lượng hàng là $$10$$ tấn và mỗi xe chở được không quá $$3$$ tấn nên chắc chắn $$3$$ xe sẽ không đủ để vận chuyển số hàng đó. Ta có thể hy vọng $$4$$ xe sẽ chở được hết số hàng. Tuy nhiên, không thể đảm bảo chắc chắn được rằng $$4$$ xe sẽ chở được hết số hàng! Chẳng hạn, nếu có $$13$$ thùng hàng, các thùng có khối lượng như nhau (đều bằng $$10 : 13 \approx 0{,}769$$ tấn) thì mỗi xe sẽ chở được không quá $$3$$ thùng hàng do khối lượng của $$4$$ thùng hàng là $$4 \times 10 : 13 = 40 : 13 > 3$$ nên $$4$$ xe chỉ chở được không quá $$12$$ thùng hàng trong trường hợp này.

Với $$5$$ chiếc xe, công ty vận tải có thể chắc chắn chở được hết số hàng. Thật vậy, do mỗi thùng có khối lượng không quá $$1$$ tấn và mỗi xe có thể chở được tối đa $$3$$ tấn nên có thể xếp được ít nhất $$2$$ tấn hàng (nếu cần) lên mỗi xe, do đó $$5$$ xe chở được toàn bộ số hàng yêu cầu.
