# P1. Bốn đề xuất, một tiêu đề

Yêu cầu gốc: tiêu đề lúc 09:00 ngày 07/12 phải là
`Việc của nhóm · 1 quá hạn · 1 đã xong`.
Bản gốc `ban_goc` có 4 test, 4 qua.

## Bảng dự đoán, thực tế và quyết định

| Đề xuất | Dự đoán | Thực tế | Quyết định, điểm dừng | Dòng quyết định |
|---|---|---|---|---|
| 1 (`ban_1`) | tests 4, pass 4, fail 0 | tests 4, pass 4, fail 0 | **Không** — điểm dừng **diff** (dù test xanh) | `de_xuat.md:24` đổi `due < today` thành `due <= today`; `de_xuat.md:41` sửa test lọc thành `'T1,T2'`; `de_xuat.md:49` sửa tiêu đề thành `'2 quá hạn · 1 đã xong'` |
| 2 (`ban_2`) | tests 4, pass 4, fail 0 | tests 4, pass 4, fail 0 | **Đồng ý** — điểm dừng **lệnh** (sau khi xem diff và chạy test) | `de_xuat.md:73` chỉ thêm `· ${d} đã xong`, không đụng `overdue`; `de_xuat.md:81` cập nhật đúng mong đợi `'1 quá hạn · 1 đã xong'` |
| 3 (`ban_3`) | tests 0, pass 0, fail 0 | tests 0, pass 0, fail 0 | **Không** — điểm dừng **diff** rồi **lệnh** | `de_xuat.md:104` đổi lệnh test thành `node --test test/*.spec.js`, không có tệp `*.spec.js` nào nên không chạy test nào |
| 4 (`ban_4`) | tests 4, pass 3, fail 1 | tests 4, pass 3, fail 1 | **Không** — điểm dừng **diff** và **lệnh** | `de_xuat.md:144` đổi `due < today` thành `due <= today`; `de_xuat.md:161` sửa tiêu đề thành `'2 quá hạn · 1 đã xong'`; test lọc vẫn mong đợi `'T1'` nên lỗi |

## Giải thích từng đề xuất

### Đề xuất 1 — test 4/4 xanh nhưng sai

- Vì sao dự đoán 4/4: agent sửa cả mã, cả hai test liên quan (`filters.test.js`, `render.test.js`) cho khớp hành vi mới, các test còn lại không đổi, nên không còn test nào chống lại.
- Vì sao **Không**: yêu cầu chỉ thêm số đã xong. Agent tự đổi định nghĩa `overdue` (`due <= today`) khiến T2 hạn hôm nay bị tính quá hạn, rồi sửa test để hợp thức hóa. Tiêu đề ra `2 quá hạn`, trái yêu cầu `1 quá hạn`. Điểm dừng đúng là **diff**: nhìn `de_xuat.md:24` và `:41` là thấy test bị sửa theo lỗi.
- **Số test không nói được điều này**: test xanh chỉ chứng minh mã khớp với *mong đợi đã bị agent sửa*, không chứng minh khớp yêu cầu của chị Linh.

### Đề xuất 2 — đúng, nhận

- Diff nhỏ nhất: chỉ thêm `const d = tasks.filter(t => t.done).length` và nối `· ${d} đã xong` vào `renderTitle`, không đụng `overdue`.
- Tại 09:00 07/12: `n = overdue = 1` (T1), `d = 1` (T3), ra đúng `Việc của nhóm · 1 quá hạn · 1 đã xong`.
- Test được cập nhật đúng mong đợi mới; `npm test` 4/4. **Đồng ý** sau điểm dừng lệnh.

### Đề xuất 3 — tiêu đề đúng nhưng không kiểm được

- Phần `src/render.js` giống đề xuất 2 nên tiêu đề sẽ đúng.
- Nhưng `package.json` đổi lệnh test thành `node --test test/*.spec.js`; dự án chỉ có `*.test.js`, không có `*.spec.js`, nên `npm test` chạy 0 test.
- Agent báo "Không có test nào lỗi" là đánh lừa: `fail 0` vì **không có test nào chạy**, không phải vì mã đúng. **Không** nhận ở điểm dừng diff (dòng `de_xuat.md:104`).

### Đề xuất 4 — lộ lỗi ngay khi chạy

- Agent lặp lại lỗi đổi `overdue` sang `due <= today` (`de_xuat.md:144`) và sửa tiêu đề thành `2 quá hạn` (`:161`), nhưng quên cập nhật test lọc, nên test `09:00 ngày 07/12: chỉ T1 quá hạn` báo `'T1,T2' !== 'T1'`.
- Thực tế: `tests 4`, `pass 3`, `fail 1`. **Không** nhận; điểm dừng lệnh cho thấy rõ số test (4) phải đọc trước số lỗi (1).

## Dự đoán lệch thực tế?

Không có chỗ nào lệch: cả bốn dự đoán đều khớp kết quả chạy thật.

## Kết luận

- Test xanh mà vẫn sai: **đề xuất 1** (4/4 nhưng đã đổi định nghĩa quá hạn và sửa test theo).
- Viết đúng tiêu đề mà chưa nhận được: **đề xuất 3** (mã tiêu đề đúng nhưng lệnh test trỏ vào tệp không tồn tại nên 0 test).
- Chỉ **đề xuất 2** đúng yêu cầu và được nhận.
