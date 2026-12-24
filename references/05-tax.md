# 05 — Thuế cho doanh nghiệp một người

> **as_of: 28/10/2026 — rà soát một phần thuế/kế toán; đợt 24/12/2026 bổ sung Luật 33/2026, NĐ398/2026, NĐ441/2026, NQ63/2026**, không xác nhận toàn bộ hiệu lực hay số phải nộp. Dùng lại bằng chứng nguồn chính thức ghi trong [08 — Nguồn](<08-sources.md>); trước tư vấn/kê khai kiểm văn bản gốc, sửa đổi và hồ sơ cụ thể. Các phép so sánh dưới đây **luôn trước miễn/giảm/ưu đãi**.

**Hộ kinh doanh/cá nhân kinh doanh, xuất hoặc sửa hóa đơn:** đọc [09 — HKD và hóa đơn](<09-hkd-tax-invoices.md>). Bảng và CLI TNDN ở đây không áp dụng để tính TNCN HKD.

## 0. Kỳ nào dùng quy định nào?

Hỏi **kỳ tính thuế** trước. Mục 1 đến 3 viết cho **kỳ 2026**. Từ kỳ 2027 có thay đổi theo [Luật 33/2026/QH16](https://xaydungchinhsach.chinhphu.vn/gioi-thieu-luat-so-33-2026-qh16-sua-doi-bo-sung-mot-so-dieu-cua-luat-thue-thu-nhap-doanh-nghiep-luat-thue-su-dung-dat-phi-nong-nghiep-luat-thue-thu-nhap-ca-nhan-119261220102718305.htm), thông qua 20/11/2026, hiệu lực **01/01/2027**.

| Nội dung | Kỳ 2026 | Kỳ 2027 |
|---|---|---|
| TNDN theo % doanh thu | Doanh thu năm ≤ 3 tỷ **và** không xác định được chi phí, thu nhập | Doanh thu năm **≤ 10 tỷ: được lựa chọn** tính trên thu nhập hoặc theo % doanh thu, bỏ điều kiện "không xác định được chi phí" (Điều 1 khoản 3 Luật 33; Điều 4 khoản 2) |
| DNNVV mới được cấp giấy chứng nhận **lần đầu** | Miễn theo NQ198 Điều 10 khoản 4 và NĐ20/2026 | Miễn **03 năm** kể từ khi được cấp giấy chứng nhận lần đầu, khoản 14b Điều 4 Luật TNDN (Điều 1 khoản 1 Luật 33). Khoản 4, 5 Điều 10 NQ198 bị bãi bỏ (Điều 4 khoản 5) |
| Doanh thu ≤ 1 tỷ | Rà miễn theo NĐ141 | Vẫn rà; kiểm hướng dẫn mới |
| Giảm 30% số thuế (NQ43) | Có, theo [NĐ 398/2026](https://xaydungchinhsach.chinhphu.vn/toan-van-nghi-dinh-398-2026-nd-cp-ve-giam-thue-thu-nhap-ca-nhan-thue-thu-nhap-doanh-nghiep-doi-voi-ca-nhan-va-doanh-nghiep-119261031044659307.htm) | Có |
| Ưu đãi Điều 13 đến 15 Luật TNDN | | Phải theo chế độ kế toán, hóa đơn và nộp thuế theo kê khai (Điều 1 khoản 5 Luật 33): **chọn % doanh thu có thể mất ưu đãi này** |

**Chưa khóa được tại 24/12/2026, không tự suy:**

- Nghị định hướng dẫn Luật 33: cách đăng ký, thời gian giữ ổn định phương pháp, công ty con hoặc liên kết. Dự thảo của Bộ Tài chính công bố đầu tháng 12; chưa thấy bản ký.
- Công ty **đang** hưởng miễn theo NQ198 khoản 4 chuyển sang quy định mới thế nào: phần nguồn đã đọc không có câu chuyển tiếp riêng. Xin kế toán hoặc cơ quan thuế xác nhận bằng văn bản.
- Tỷ lệ % theo ngành ở mục 2 lấy từ NĐ320, có thể đổi khi có nghị định mới.

So phương án cho kỳ 2027 thì so **cả hai vế sau miễn, giảm**. Nếu công ty đang được miễn 3 năm, chọn % doanh thu không mang lại lợi ích thuế TNDN trước mắt. Lãi thấp hoặc lỗ thường nghiêng về cách tính trên thu nhập, vì theo % doanh thu vẫn phải nộp khi lỗ.

[NĐ 441/2026/NĐ-CP](https://xaydungchinhsach.chinhphu.vn/nghi-dinh-so-441-2026-nd-cp-sua-doi-bo-sung-ve-thue-thu-nhap-doanh-nghiep-119261217103910713.htm) sửa NĐ320, hiệu lực 14/12/2026 và áp dụng từ kỳ 2026: trong đó khoản mua của hộ, cá nhân **từ 5 triệu đồng/ngày** phải thanh toán không dùng tiền mặt mới được tính chi phí được trừ, trừ tiền lương và vài trường hợp vùng khó khăn. Đọc Điều 9 đã sửa trước khi chốt chi phí năm 2026.

## 1. Cổng TNDN kỳ 2026: điều kiện trước phép tính

Chốt chủ thể DN Việt Nam, kỳ tính thuế, hoạt động/ngành, doanh thu kỳ hiện tại, doanh thu làm căn cứ kỳ trước đã xác định đúng, khả năng xác định chi phí/thu nhập, quan hệ liên kết/công ty con và thu nhập đặc biệt. **HKD/cá nhân kinh doanh không dùng bảng TNDN DN này để tính TNCN kinh doanh.**

### Doanh thu căn cứ khác doanh thu hiện tại

[Luật67/2025/QH15 Điều 10](https://congbao.chinhphu.vn/van-ban/luat-so-67-2025-qh15-45557.htm), [NĐ320/2025/NĐ-CP Điều 11 khoản 4](https://congbao.chinhphu.vn/van-ban/nghi-dinh-so-320-2025-nd-cp-46841.htm): căn cứ 15%/17% là tổng doanh thu **kỳ tính thuế trước liền kề** theo phụ lục kết quả SXKD kèm quyết toán: bán hàng/cung cấp dịch vụ không bao gồm giảm trừ, doanh thu tài chính và thu nhập khác. Không lấy riêng tiền thực nhận hoặc doanh thu bán hàng năm nay.

- Điều 11 khoản 4 điểm a: kỳ trước dưới 12 tháng, doanh thu thực tế chia số tháng hoạt động rồi nhân 12; tháng thành lập/chuyển đổi/hợp nhất/sáp nhập/chia/tách tính đủ tháng theo văn bản.
- Điểm b: DN mới có quy tắc dự kiến để tạm nộp 15%/17%, cuối kỳ đối chiếu thực tế và xử lý thiếu tạm nộp. Công cụ không tự tính quy tắc DN mới/annualize; đầu vào căn cứ phải được xác định hợp lệ trước.
- Luật67 Điều 18 khoản 4, NĐ320 Điều 11 khoản 4 điểm c: ngoại lệ công ty con/liên kết có mệnh đề về DN trong liên kết **không đáp ứng điều kiện**. Không rút gọn thành mọi liên kết đều bị loại; cũng không suy một chủ là không có liên kết. CLI dùng cổng bảo thủ: có vấn đề liên kết/đặc thù cần thẩm định hoặc chưa biết thì không đánh giá tự động.

### Thuế suất luật định trên thu nhập tính thuế — không phải số thực nộp

| Doanh thu căn cứ đúng quy định | Mức cơ sở, nếu đáp ứng điều kiện và trước ưu đãi |
|---|---:|
| ≤3 tỷ | 15% |
| >3 tỷ đến ≤50 tỷ | 17% |
| >50 tỷ | 20% mức chung |

Nguồn: Luật67 Điều 10 khoản 1–3, Điều 18 khoản 4; NĐ320 Điều 11 khoản 1–4. **≤1 tỷ phải rà miễn trước**, không áp máy móc 15%. Ngoại lệ/ngành thu nhập đặc biệt hoặc ưu đãi có thể làm bảng này không đủ dùng.

Thu nhập tính thuế không đồng nhất lợi nhuận kế toán: theo Luật67 Điều 7, xác định từ thu nhập chịu thuế, thu nhập được miễn và lỗ được kết chuyển; doanh thu − chi phí được trừ + thu nhập khác chỉ là một bước. CLI nhận **thu nhập tính thuế giả định trước ưu đãi**, không tự điều chỉnh chi phí, miễn thu nhập/chuyển lỗ hay quyết toán. Hóa đơn/chứng từ và mục đích kinh doanh là điều kiện cần xem xét, không bảo đảm mọi khoản chi đều được trừ.

### Miễn ≤1 tỷ và các ưu đãi phải kiểm riêng

[Luật09/2026/QH16 Điều 3, Điều 5 khoản 2](https://congbao.chinhphu.vn/van-ban/luat-so-09-2026-qh16-469536.htm); [NĐ141/2026/NĐ-CP Điều 2](https://congbao.chinhphu.vn/van-ban/nghi-dinh-so-141-2026-nd-cp-469455.htm) bổ sung khoản 15 Điều 4 NĐ320: thu nhập DN/tổ chức Việt Nam có tổng doanh thu năm **≤1 tỷ** thuộc diện miễn có điều kiện, áp dụng từ 01/01/2026 (NĐ141 Điều 3–4).

- Khoản 15 điểm a–b: doanh thu kỳ trước, thành phần và annualize theo văn bản.
- Điểm c: DN mới dự kiến ≤1 tỷ không tạm nộp; cuối năm thực tế vượt phải kê khai/quyết toán, không tính tiền chậm nộp theo chính nhánh này. Không trộn với quy tắc DN mới 15%/17%.
- Điểm d: ngoại lệ công ty con/liên kết theo điều kiện cụ thể.
- Ngoài ra, NQ198 Điều 10 khoản 4 và NĐ20/2026 có miễn TNDN DNNVV đăng ký lần đầu; phải thẩm định riêng. Công cụ không chứng nhận miễn thuế, không trả số 0 như nghĩa vụ đã xác nhận.

### Kỳ 2026–2027: NQ43 giảm số thuế, không sửa thuế suất

[NQ43/2026/QH16 toàn văn Cổng Chính phủ](https://xaydungchinhsach.chinhphu.vn/toan-van-nghi-quyet-so-43-2026-qh16-ve-giam-thue-thu-nhap-ca-nhan-thue-thu-nhap-doanh-nghiep-119260830184758301.htm), **Điều 1 khoản 2, Điều 2**: giảm **30% số TNDN phải nộp sau ưu đãi khác** cho đối tượng Việt Nam có doanh thu hằng năm **của năm 2026/2027 ≤10 tỷ**, có ngoại lệ DN hình thành chia/tách sau ngày hiệu lực với tổng doanh thu các DN sau chia/tách >10 tỷ. Hiệu lực 24/08/2026, áp dụng kỳ 2026–2027.

Doanh thu hiện tại để rà giảm này **khác** doanh thu kỳ trước xác định thuế suất. CLI chỉ cảnh báo khi doanh thu hiện tại ≤10 tỷ để kiểm kỳ/điều kiện, không tự giảm.

**Hướng dẫn: [NĐ 398/2026/NĐ-CP](https://xaydungchinhsach.chinhphu.vn/toan-van-nghi-dinh-398-2026-nd-cp-ve-giam-thue-thu-nhap-ca-nhan-thue-thu-nhap-doanh-nghiep-doi-voi-ca-nhan-va-doanh-nghiep-119261031044659307.htm) Điều 3**, hiệu lực 29/10/2026:

- Doanh thu xét mức 10 tỷ gồm bán hàng, cung cấp dịch vụ, **cộng doanh thu tài chính và thu nhập khác**, tính cả đơn vị phụ thuộc.
- Dự kiến cả năm ≤ 10 tỷ: **tự xác định số được giảm khi tạm nộp quý**. Hết năm vượt 10 tỷ: nộp đủ phần đã giảm và tiền chậm nộp theo quy định.
- Áp dụng cho cả hai phương pháp tính thuế, sau khi trừ các ưu đãi khác.
- Kỳ đầu hoặc kỳ cuối ngắn có quy tắc quy đổi riêng: đọc nguyên văn, không tự nhân chia.

Không gọi 15% ×70% là “thuế suất luật định 10,5%”, hay 17% ×70% là “11,9%”.

## 2. TNDN theo tỷ lệ doanh thu, kỳ 2026: nhánh điều kiện, không phải quyền chọn rẻ nhất

**Từ kỳ 2027** mức là 10 tỷ và doanh nghiệp được chọn: xem mục 0.

[Luật67 Điều 11 khoản 2 điểm b](https://congbao.chinhphu.vn/van-ban/luat-so-67-2025-qh15-45557.htm), [NĐ320 Điều 12 khoản 4](https://congbao.chinhphu.vn/van-ban/nghi-dinh-so-320-2025-nd-cp-46841.htm): nhánh DN đang xét cần **xác định được doanh thu**, tổng doanh thu năm **không quá 3 tỷ theo Điều 11**, **không xác định được chi phí, thu nhập của hoạt động SXKD**. Chi phí thấp, thiếu một hóa đơn, muốn đơn giản hay có lợi số học không tự tạo điều kiện áp dụng. Nếu thực sự đã xác định được chi phí/thu nhập thì không dùng nhánh này để đề xuất tự chọn.

| `--nganh` | Hoạt động NĐ320 Điều 12 khoản 4 | Tỷ lệ TNDN trên doanh thu |
|---|---|---:|
| `hang-hoa` | Điểm a: phân phối/cung cấp hàng hóa | 0,3% |
| `san-xuat` | Điểm b: sản xuất, vận tải, dịch vụ gắn hàng hóa, xây dựng có vật liệu | 1,2% |
| `dich-vu` | Điểm c: dịch vụ (gồm lãi tiền gửi/lãi cho vay), xây dựng không vật liệu, trừ nhóm riêng | 1,5% |
| `cho-thue-dai-ly` | Câu riêng điểm c: cho thuê tài sản, đại lý bảo hiểm/xổ số/bán hàng đa cấp | 4% |
| `noi-dung-so` | Điểm d: nội dung thông tin số giải trí, trò chơi, phim/ảnh/nhạc số, quảng cáo số | 4% |
| `khac` | Điểm đ: hoạt động khác | 0,5% |

Không mặc định mọi phần mềm/AI là nội dung giải trí 4%, cũng không mặc định mọi dịch vụ số là 1,5%. Doanh thu đa ngành cần phân loại và kiểm quy tắc từng hoạt động; CLI một ngành không thay thẩm định hồ sơ đa ngành.

## 3. Hợp đồng CLI: đánh giá điều kiện hoặc mô phỏng thuần số học

Công cụ: [so_sanh_thue.py](<../scripts/so_sanh_thue.py>). Phạm vi đánh giá tự động hẹp: **DN Việt Nam, kỳ 2026 (mặc định) hoặc kỳ 2027 với `--ky 2027`**, không HKD; kỳ khác cần kiểm luật riêng. `--json` và `--self-test` được duy trì. Tất cả số phải hữu hạn; doanh thu hiện tại **>0**, doanh thu căn cứ/thu nhập giả định **≥0**; tỷ lệ **chỉ dạng thập phân lớn hơn 0 và nhỏ hơn 1**, ví dụ `0.015`, `0.17`, không nhận `1.5`, `17`, `1.5%`, NaN/Infinity. `tinh()` chỉ trả phép tính; lời khuyến nghị luôn có nhãn **có điều kiện** hoặc **mô phỏng**, không chứng minh quyền áp dụng và không gắn với GTGT.

### Mặc định `--che-do danh-gia`

| Đầu vào | Ý nghĩa |
|---|---|
| `--doanh-thu` | Doanh thu kỳ hiện tại dùng vế số học; cũng để cảnh báo NQ43 nếu ≤10 tỷ |
| `--doanh-thu-can-cu` | Tổng doanh thu kỳ trước xác định đúng, đã annualize nếu cần; không tự thay bằng doanh thu hiện tại |
| `--loi-nhuan` (alias `--thu-nhap-tinh-thue`) | **Thu nhập tính thuế giả định trước ưu đãi**, không phải mặc nhiên lợi nhuận sổ sách |
| `--ky {2026,2027}` | Kỳ tính thuế, mặc định 2026. Kỳ 2027 dùng mức 10 tỷ và quyền lựa chọn của Luật 33/2026 |
| `--nganh` | Một trong sáu giá trị ở bảng ngành |
| `--xac-dinh-chi-phi {co,khong}` | `khong` xác nhận trường hợp không xác định được chi phí/thu nhập; thu nhập nhập vào chỉ là kịch bản phản thực để so sánh |
| `--ngoai-le {co,khong}` | Phải khai rõ; `co` khi có vấn đề liên kết/thu nhập đặc thù cần kiểm; chưa biết thì để thiếu và nhận “chưa đủ dữ kiện”, không đoán `khong` |

Cổng kết quả kỳ 2026:

1. Thiếu dữ kiện điều kiện, hoặc `--ngoai-le co`: **không so sánh/không khuyến nghị phương pháp**, chuyển kiểm thủ công.
2. Căn cứ ≤1 tỷ: **không so sánh**, gắn cờ **rà điều kiện miễn**, không kết luận được miễn.
3. Căn cứ >3 tỷ: **không đủ nhánh % doanh thu** đang xét, không so sánh; 17%/20% vẫn cần kiểm riêng, không trả số thực nộp.
4. Xác định được chi phí/thu nhập (`co`): **không so sánh nhánh này**.
5. Căn cứ >1 tỷ và ≤3 tỷ, `khong` xác định chi phí/thu nhập, `khong` ngoại lệ, đã chọn ngành: chỉ **so sánh có điều kiện trước ưu đãi** theo tỷ lệ ngành và mức luật định cơ sở (15% trong nhánh này). Nếu chưa nhập thu nhập giả định thì có thể trả cổng điều kiện, **không có phép tính**.

**Kỳ 2027 (`--ky 2027`):** mức xét là căn cứ ≤ 10 tỷ thay cho 3 tỷ, và `--xac-dinh-chi-phi` không còn là cổng loại, có thể bỏ trống. Căn cứ từ trên 1 tỷ đến 10 tỷ, không ngoại lệ, đã chọn ngành thì so sánh hai cách trước miễn, giảm. Tỷ lệ ngành vẫn lấy từ NĐ320 và phải kiểm lại khi có nghị định hướng dẫn Luật 33.

Ví dụ kỳ 2026, **kịch bản phản thực**, không khẳng định có hai phương pháp tự do để chọn:

```bash
python3 scripts/so_sanh_thue.py --che-do danh-gia \
  --doanh-thu 2000000000 --doanh-thu-can-cu 2000000000 \
  --loi-nhuan 300000000 --nganh dich-vu \
  --xac-dinh-chi-phi khong --ngoai-le khong --json
```

Số học trước ưu đãi: 30 triệu (% doanh thu) so với 45 triệu (thu nhập giả định ×15%); hòa vốn 10%. **Thu nhập 300 triệu là giả định phân tích**, không chứng minh đã xác định được chi phí thực tế. Doanh thu hiện tại ≤10 tỷ cần kiểm NQ43 cho kỳ 2026/2027; không chỉ áp giảm lên một vế.

### `--che-do mo-phong`: phải nhập tỷ lệ và thuế suất tường minh

Chế độ này **không đánh giá điều kiện pháp lý**, yêu cầu rõ cả `--ty-le` và `--thue-suat`, cùng doanh thu và thu nhập giả định. Không có mặc định 1,5% hoặc 20%; không tự chuyển đánh giá thất bại sang mô phỏng.

```bash
python3 scripts/so_sanh_thue.py --che-do mo-phong \
  --doanh-thu 8000000000 --loi-nhuan 1200000000 \
  --ty-le 0.015 --thue-suat 0.17 --json
```

Chỉ là mô phỏng: 120 triệu so với **204 triệu**, hòa vốn **8,823529…% (≈8,82%)**, chênh 84 triệu, **trước ưu đãi**. Ví dụ 8 tỷ **không phải khuyến nghị chọn phương pháp thực tế cho kỳ 2026**: nếu 8 tỷ là căn cứ thì vượt nhánh ≤3 tỷ; nếu chỉ là hiện tại thì chưa biết căn cứ. 204 triệu không phải số quyết toán và CLI không tự áp NQ43.

### Chiều hòa vốn

Với doanh thu dương, `r` tỷ lệ doanh thu, `t` thuế suất và `m` biên thu nhập giả định:

- Hòa vốn khi `m = r / t`.
- `m > r/t`: số học thuế trên thu nhập **cao hơn**, vế % doanh thu thấp hơn.
- `m < r/t`: số học thuế trên thu nhập **thấp hơn**.
- Bằng nhau: hai vế bằng nhau. CLI từ chối doanh thu hiện tại bằng 0 vì biên không xác định; không chia cho 0.

Chiều số học không tạo quyền áp dụng, không tính GTGT và không tính miễn/giảm thực tế.

## 4. GTGT: đánh giá độc lập với TNDN

Luật GTGT48/2024/QH15, Điều 11 khoản 2 về điều kiện khấu trừ cần đối chiếu văn bản gốc và bản sửa đổi của kỳ liên quan; nguồn đã có trong bằng chứng là [Bộ Tài chính trả lời 21/04/2026, trích điều khoản này](https://portal.mof.gov.vn/hoidapcstc/home/cthoidap/161261), tách điều kiện GTGT khỏi TNDN. Đây là **hướng dẫn/giải thích**, chưa phải kiểm trực tiếp đầy đủ luật GTGT và không thay văn bản quy phạm.

- TNDN theo % doanh thu **không tự động** làm mất quyền khấu trừ GTGT.
- Khấu trừ: thuế GTGT đầu ra trừ đầu vào đủ điều kiện; trực tiếp: theo căn cứ/tỷ lệ GTGT riêng. Không lấy tỷ lệ TNDN trong bảng ngành làm tỷ lệ GTGT.
- Kiểm đối tượng, sổ sách/hóa đơn, đăng ký, doanh thu, giao dịch và điều kiện GTGT hiện hành riêng. Chưa audit toàn bộ GTGT/HKD 2026; không suy từ cổng calculator sang kết luận GTGT.
- **Mức 8% hết hạn 31/12/2026** ([NQ204/2025/QH15, NĐ174/2025/NĐ-CP](https://thoibaotaichinhvietnam.vn/tiep-tuc-giam-2-thue-gia-tri-gia-tang-tu-ngay-172025-den-31122026-178428.html)). Tới 24/12/2026 chưa tìm thấy văn bản gia hạn. Nếu không có văn bản mới, từ 01/01/2027 hàng hóa, dịch vụ đang 8% trở lại 10%: kiểm lại và sửa cấu hình hóa đơn, báo giá, hợp đồng ghi giá đã gồm thuế.

## 5. Môn bài và thuế của chủ

### Môn bài chấm dứt từ 2026

[NQ198/2025/QH15 Điều 10 khoản 7](https://xaydungchinhsach.chinhphu.vn/nghi-quyet-198-2025-qh15-ve-mot-so-co-che-chinh-sach-dac-biet-phat-trien-kinh-te-tu-nhan-119250517191622422.htm): **chấm dứt thu, nộp lệ phí môn bài từ 01/01/2026**. Không lập lịch nộp 30/01 hay dự trù 1–3 triệu/năm cho kỳ 2026 trở đi. Rà nghĩa vụ/tờ khai/tồn đọng trước 2026 riêng; không coi chấm dứt thu là tự xóa nợ cũ.

[NQ 63/2026/QH16](https://xaydungchinhsach.chinhphu.vn/nghi-quyet-63-2026-qh16-ve-chinh-sach-dac-thu-xu-ly-no-le-phi-mon-bai-va-tien-cham-nop-de-thao-go-kho-khan-cho-nguoi-nop-thue-119261204160628781.htm) (21/11/2026 đến 30/06/2028) xóa nợ môn bài và tiền chậm nộp môn bài **chỉ cho** người nộp thuế mà đến 23/10/2026 đã ngừng hoạt động nhưng chưa xong thủ tục chấm dứt mã số thuế, hoặc không hoạt động tại địa chỉ đã đăng ký. Tiền chậm nộp các khoản thuế khác chỉ được xóa khi đã nộp đủ gốc, tiền phạt và có hồ sơ khôi phục hoặc chấm dứt mã số thuế được chấp nhận. Doanh nghiệp đang hoạt động bình thường **không** được xóa nợ theo nghị quyết này.

### Chủ TNHH MTV là cá nhân: hai khoản khác nhau

- **Tiền lương/tiền công của chủ:** [Luật67 Điều 9 khoản 2 điểm h](https://congbao.chinhphu.vn/van-ban/luat-so-67-2025-qh15-45557.htm), đối chiếu [113/VBHN-VPQH](https://xdcs.cdnchinhphu.vn/446259493575335936/2026/6/4/2026-303-113-vbhn-vpqh-17805650488621806185580.pdf): **không được trừ khi tính TNDN**; có hợp đồng/chứng từ không đảo ngược ngoại lệ này. Nghĩa vụ TNCN/BHXH của khoản trả phải phân loại riêng, không kết luận chỉ từ tên “lương”.
- **Thu nhập chủ DNTN/cá nhân chủ TNHH MTV Việt Nam nhận sau khi DN hoàn thành nghĩa vụ TNDN:** [NĐ253/2026/NĐ-CP Điều 39; Điều 69](https://congbao.chinhphu.vn/van-ban/nghi-dinh-so-253-2026-nd-cp-469959.htm), hiệu lực 01/07/2026: **được miễn TNCN theo điều kiện của điều này**. Không áp chung 5% đầu tư vốn cho đúng đối tượng này; không mở rộng sang cổ tức công ty khác/tiền lương/lợi tức chưa đủ điều kiện.
- Tiền rút công ty vẫn phải có căn cứ, quyết định phân phối và sổ sách; miễn thuế không biến mọi khoản chuyển tiền thành lợi nhuận sau TNDN.

## 6. Kê khai và việc cần làm

GTGT/TNCN theo kỳ tháng/quý tùy điều kiện; TNDN có tạm nộp quý và quyết toán năm. **Chưa rà toàn bộ hạn kê khai 2026**, vì vậy xác định hạn theo Luật Quản lý thuế/văn bản hướng dẫn và ngày nghỉ hiện hành, không dùng mặc định “90 ngày” hay lịch môn bài cũ. Hóa đơn phải phản ánh giao dịch thật, xuất đúng thời điểm và theo quy định điện tử hiện hành.

- [ ] Chốt chủ thể, kỳ, doanh thu hiện tại/căn cứ, ngành, chi phí/thu nhập và ngoại lệ.
- [ ] Kỳ 2027: nếu doanh thu ≤10 tỷ, lập bảng so hai cách tính sau miễn, giảm; chờ nghị định về cách đăng ký.
- [ ] Kiểm miễn ≤1 tỷ, miễn DN mới/DNNVV, ưu đãi chuyên ngành và NQ43; không lấy kết quả trước ưu đãi làm số phải nộp.
- [ ] Xác định phương pháp/điều kiện GTGT độc lập; đăng ký thuế/hóa đơn/chữ ký số.
- [ ] Môn bài: chỉ rà tồn đọng trước 2026, không tạo nghĩa vụ mới từ 2026.
- [ ] Lưu chứng từ, lập lịch kê khai, kiểm nghĩa vụ lao động/TNCN/BHXH riêng.
- [ ] Chuyển người hành nghề khi có liên kết, đa ngành, ưu đãi đặc thù, thanh tra, tranh chấp hoặc dữ liệu chưa đối soát.

Từ chối che giấu doanh thu, hóa đơn khống, chi phí giả hay chia/tách để né điều kiện. Thông tin tham khảo, không phải tư vấn pháp lý/thuế/kế toán; kiểm văn bản gốc và hỏi người hành nghề trước quyết định/kê khai.
