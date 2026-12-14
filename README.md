# Xây Tòa Noel · Tiktak Co-working Space

Chơi: https://vngroup23.github.io/tiktak-xay-toa-noel/

Bản demo mini-game Giáng sinh 2026 cho chuỗi Tiktak Co-working Space, thể loại xếp tầng căn nhịp chạm: một tầng nhà trượt ngang trên đỉnh tòa, chạm đúng lúc để thả, phần thò ra ngoài bị cắt nên tòa hẹp dần, thả trượt hẳn là dừng. Mỗi ván khoảng 10–25 giây (đo bằng bot chơi giả lập người, chưa đo với người thật), điểm là số tầng xây được, quà theo mốc tầng và ai chơi xong một ván cũng có quà (không bốc thăm, không quay số).

> **Bản thử nghiệm:** đang bật chơi không giới hạn lượt (`CONFIG.unlimitedTurns = true` trong `index.html`). Khi chạy thật đổi thành `false` để quay lại 3 lượt mỗi ngày.

## Chạy thử

Không cần build: mở trực tiếp `index.html` trên trình duyệt, hoặc chạy:

```bash
python3 -m http.server 8765
# rồi mở http://127.0.0.1:8765/?cs=TT3
```

Game tối ưu cho điện thoại (dọc). Chạm màn hình để thả tầng. Trên máy tính: bấm chuột trái ở bất kỳ đâu trong màn chơi (kể cả hai bên cột chơi) hoặc phím Space (Enter, mũi tên xuống cũng được). Phím P hoặc Esc để tạm dừng và tiếp tục, phím M để bật hoặc tắt âm thanh (mặc định tắt).

Tham số URL: `?cs=TT1|TT2|TT3|TT5|TT8` giả lập quét QR của cơ sở (đặt cơ sở và +1 lượt, 1 lần/ngày), `?vs=Tên&t=18` giả lập mở lời thách của bạn bè (`t=0` là lời mời khi người gửi chưa có tầng nào), `?debug=1` bật hook kiểm thử tự động (`window.__dbg`).

## Cơ chế

Thế giới rộng 360 đơn vị (u), mỗi tầng cao 24u, móng rộng 200u. Tầng đang trượt có bề rộng bằng tầng trên cùng, tâm chạy qua lại giữa 30 và 330.

| Tình huống | Điều kiện (lệch `dx` so với tầng dưới) | Kết quả |
|---|---|---|
| Hoàn hảo | `abs(dx)` ≤ 4u | Đặt khít tuyệt đối, giữ nguyên bề rộng, combo +1. Hiện viền sáng, vòng sóng, kim tuyến và chữ "HOÀN HẢO x{combo}" nổi phía trên tầng đang trượt kế tiếp (không che chỗ người chơi canh). |
| Nới rộng | Cứ đủ 3 lần Hoàn hảo liên tiếp (combo 3, 6, 9…) | Tầng vừa đặt rộng thêm +6u (tối đa 200u), hiện chữ "+ Nới rộng". |
| Thường | `abs(dx)` > 5u và phần giao nhau ≥ 4u | Tầng mới chỉ còn phần giao nhau, phần thò bị cắt thành mảnh vỡ rơi xuống (tối đa 12 mảnh), combo về 0. |
| Trượt | Phần giao nhau < 4u | Cả tầng rơi, ván kết thúc. Camera thu nhỏ, hiện mũ ông già Noel (từ 25 tầng là ngôi sao vàng), sau 1,6 giây sang màn kết quả. |

- **Tốc độ** theo số tầng đã xây `n`: nếu n ≤ 30 thì `min(180 + 24n, 440)` u/s (đạt trần từ tầng 11), nếu n > 30 thì `min(440 + 6(n−30), 480)` u/s. Mọi chuyển động nhân với delta-time (chặn 0,05 giây) nên máy 60Hz và 120Hz chạy giống nhau.
- **Pha xuất phát:** tầng lẻ xuất phát từ trái, tầng chẵn từ phải. Từ tầng 12, pha xuất phát ngẫu nhiên để người chơi không chơi theo nhịp đếm.
- **Tự thả:** 6 giây không chạm kể từ khi tầng xuất hiện thì tầng tự thả (chống treo máy).
- Bỏ qua chạm trong 150 ms đầu sau đếm ngược và sau mỗi lần thả.
- Mọi tham số nằm trong `CONFIG` ở đầu phần script để chỉnh sau khi chơi thử nội bộ. Mục tiêu độ khó là khoảng 60% đạt 8 tầng, 25% đạt 15 tầng, dưới 10% đạt 25 tầng. Bot giả lập người chạm lệch 35–90 ms (60 ván chạy thật trên trình duyệt) cho: khoảng 92% đạt 8 tầng, 25% đạt 15 tầng, dưới 1% đạt 25 tầng, trung vị 13 tầng. Mốc 15 và 25 tầng đã sát mục tiêu; mốc 8 tầng vẫn cao hơn mục tiêu vì tăng độ khó ở những tầng đầu sẽ làm ván đầu quá gắt. Cần chỉnh lại sau khi chơi thử với người thật.

## Quà theo mốc tầng (ai chơi cũng có quà)

Đề xuất, cần Tiktak duyệt.

| Mốc | Quà | Kho demo | Hạn dùng |
|---|---|---|---|
| 0+ tầng | Giảm 20% một ly đồ uống tại quầy Tiktak | 1000 | 31/12/2026 |
| 8+ tầng | 1 ly đồ uống miễn phí | 300 | 31/12/2026 |
| 15+ tầng | Chọn 1 trong 2: 1 giờ phòng họp miễn phí (kho 60) hoặc giảm 10% gói thuê tháng 01/2027 (kho 100) | 60 / 100 | 31/01/2027 |
| 25+ tầng | 1 Day Pass | 40 | 31/01/2027 |

- Mỗi số điện thoại nhận 1 phần quà mỗi ngày, giữ mốc cao nhất trong ngày.
- Đạt mốc cao hơn khi quà hôm nay chưa dùng: được "Nâng cấp quà". Mã cũ chuyển sang "Đã nâng cấp", không dùng được nữa (bản demo hoàn lại 1 phần vào kho).
- Quà hôm nay đã dùng: hiện "Quà hôm nay đã được dùng, hẹn bạn ngày mai."
- Kho của mốc đã hết: tự hạ xuống mốc thấp hơn còn quà. Ngay trên màn kết quả đã báo "Quà mốc {x} hôm nay đã hết, bạn nhận {y}." và nút ghi đúng phần quà sẽ nhận.
- Quà chưa nhận không bị mất: kết quả ván được giữ lại trên máy trong ngày (`S.pending`, theo số điện thoại). Bấm "Xây lại" hoặc "Về trang chủ" khi chưa nhận quà thì hiện hỏi "Bạn chưa nhận quà, nhận ngay?". Chọn "Để sau" thì trang chủ hiện "Chờ nhận" cùng nút nhận quà, kể cả sau khi tải lại trang. Nếu ván sau thấp hơn thì vẫn nhận theo mốc cao nhất trong ngày.
- Bỏ lượt (từ màn tạm dừng) thì không ghi điểm và không có quà.
- Mã quà có dạng `TK{số cơ sở}-XXXX-XXXX`.
- Chương trình kết thúc 17:00 ngày 24/12/2026 (`CONFIG.programEnd`): sau mốc này nút chơi bị khoá và hiện "Chương trình đã kết thúc", ván mới không bắt đầu được, bảng xếp hạng chốt (ghi chú trên bảng). Ván đã bắt đầu trước 17:00 vẫn được ghi điểm và nhận quà. Trước 16/12 vẫn chơi được để chạy thử.

**Giải xếp hạng** (đề xuất, cần Tiktak duyệt; là thi kỹ năng nhưng cần pháp chế xác nhận), chốt lúc 17:00 ngày 24/12/2026:

- Top 3 toàn chuỗi: mỗi người 1 tháng chỗ ngồi linh hoạt, dùng trong tháng 01/2027 (kho 3).
- Top 3 mỗi cơ sở (không tính người đã vào top toàn chuỗi): bộ quà Noel Tiktak, trao tại tiệc chiều 24/12/2026.
- Bằng tầng thì xét số lần Hoàn hảo, rồi đến người đạt trước.

## Lượt chơi

- 3 lượt mỗi ngày, trừ lượt khi bấm "Bắt đầu". Hủy đếm ngược (ẩn tab) thì không mất lượt, bỏ lượt khi đang chơi thì vẫn mất lượt.
- +1 lượt khi quét QR cơ sở (mở trang với `?cs=TTx`), 1 lần/ngày.
- +1 lượt khi chia sẻ hoặc gửi lời thách (sau khi chia sẻ thành công, chép lời mời hoặc tải ảnh), 1 lần/ngày.
- +1 lượt cho ván đầu tiên khi mở lời thách của bạn bè (`?vs=`), 1 lần trong suốt chương trình.
- Chia sẻ: tạo thẻ ảnh 1080×1350 vẽ đúng tòa của người chơi, gọi `navigator.share` kèm ảnh nếu máy hỗ trợ, nếu không thì chia sẻ link hoặc chép lời mời, luôn có sheet "Ảnh của bạn" để tải ảnh. Link thách đấu luôn có dạng `?vs={tên}&t={số tầng}` (không gắn `cs`); khi người gửi chưa có tầng nào thì `t=0`, người nhận thấy thẻ "{tên} mời bạn xây Tòa Noel" và vẫn được +1 lượt ván đầu.

## Giới hạn của bản demo

- Dữ liệu (lượt chơi, điểm, mã quà, kho) chỉ lưu trong `localStorage` của trình duyệt, không gửi đi đâu.
- Bảng xếp hạng dùng tên mẫu.
- Điểm tính ở máy khách nên có thể gian lận.
- PIN lễ tân 2412 cố định.
- Nút "Giả lập quét QR cơ sở" chỉ giả lập.
- Link thách đấu không ký, điểm trong link chỉ để hiển thị, không dùng để cấp quà.
- Khi mở bằng `file://`, trình duyệt coi ảnh logo là khác nguồn nên không xuất được thẻ ảnh có logo: thẻ sẽ vẽ chữ TIKTAK thay logo. Chạy qua `http.server` hoặc khi đưa lên hosting thì thẻ có logo.
- Mốc độ khó chưa chơi thử với người thật (mới đo bằng bot giả lập).
- Việc khoá sau 17:00 ngày 24/12 dựa vào đồng hồ của máy người chơi, nên chỉ có tính chất hiển thị; bản chạy thật phải khoá ở máy chủ.

## Việc cần làm để chạy thật

1. **Backend:** cấp lượt chơi, nhận điểm kèm nhật ký thả tầng để kiểm tra phía server, cấp và đối soát mã quà, quản lý kho.
2. **Xác thực số điện thoại** bằng OTP hoặc Zalo, gắn Zalo OA để gửi và nhắc mã quà.
3. **QR riêng từng cơ sở** có token theo ngày.
4. **PIN lễ tân theo từng người.**
5. **Pháp lý:** game kỹ năng với quà theo mốc ai cũng có, không có yếu tố may rủi. Vẫn là khuyến mại nên có thể phải thông báo Sở Công Thương Hà Nội trước khi chạy (Nghị định 81/2018, sửa bởi Nghị định 128/2024 và Nghị định 239/2026). Giải cho top xếp hạng cần pháp chế xác nhận cách phân loại. Bản này đã bỏ hộp quà ngẫu nhiên của game cũ.

## Công nghệ

Một file HTML duy nhất: HTML, CSS và JavaScript thuần, Canvas 2D, WebAudio. Font Baloo 2 và Be Vietnam Pro lấy từ Google Fonts. Ngoài ra chỉ dùng `logo-white.png` cùng thư mục. Không có dependency.
