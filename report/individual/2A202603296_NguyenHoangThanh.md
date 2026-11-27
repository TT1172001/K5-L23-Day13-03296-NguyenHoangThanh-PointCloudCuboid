# Báo cáo Day 13 — Nguyễn Hoàng Thành, 2A202603296

## 1. Kết luận trước

Task cá nhân: `D13-2A202603296`; 10 frame: `s01f08`, `s01f46`, `s02f12`, `s02f28`, `s03f14`, `s03f44`, `s04f03`, `s04f59`, `s05f02`, `s05f17`. Bảng A có **79 cuboid**; `s03f44` ít nhất với 5 cuboid. Phiếu tự kiểm gắn cờ **12/79 cuboid**. Phần tôi tin nhất là các xe ở gần có cụm điểm rõ; phần còn yếu là vật xa, chiều rộng hộp xe và một số đáy khó xác định do thiếu điểm mặt đường. Thông tin hệ điều hành, trình duyệt/phiên bản CVAT: Hệ điều hành windows 11, cvat 2.83

Trong CVAT, tôi xoay bằng kéo chuột trái, dời góc nhìn bằng kéo chuột phải, phóng to/thu nhỏ bằng con lăn. Tạo cuboid bằng Shape; nháy đúp để về góc mặc định, rồi kiểm và chỉnh hộp ở Top, Side, Front. Bật `Cuboid orientation` để xem mũi tên hướng; để đối chiếu hộp với ảnh camera, dùng `preview` theo hướng dẫn của lab.

## 2. Đọc frame (Bước 2)

Ảnh: `T1-s01f08-3d.jpg`, `T1-s01f08-top.png`, `T1-s01f46-3d.jpg`, `T1-s01f46-top.png`.

| Frame | Phía trước xe / hướng trục trên ảnh từ trên xuống | Mặt đường (độ cao tương đối LiDAR) | Vật xa nhất đọc được | Loại vật thấy | Phía sau / hai bên | Cụm chưa đọc được |
|---|---|---|---|---|---|---|
| `s01f08` | Phía trước là hướng `−y`; `+x` sang trái xe, `+y` về sau. Trên ảnh nhìn từ trên xuống, phía trước nằm phía dưới vùng quét. | Gần như phẳng; z mặt đường xấp xỉ −1,7 m. | Khoảng 35 m còn thấy hình xe; cụm xa hơn thưa nên khó nhận dạng chắc. | Chủ yếu xe con, có một xe tải. | Có xe ở phía sau và hai bên xe thu dữ liệu. | Các cụm rất xa và các điểm rời ngoài đường xe chạy. |
| `s01f46` | Phía trước là hướng `−y`; `+x` sang trái, `+y` về sau. Phía trước nằm phía dưới ảnh nhìn từ trên xuống. | Gần như phẳng; z mặt đường xấp xỉ −1,7 m. | Khoảng 20 m còn đọc được xe; xa hơn thấy ít điểm. | Chủ yếu xe con. | Xe xuất hiện phía trước, phía sau và hai bên. | Cụm xa hoặc bị che, không đủ hình dạng để phân loại. |

Chỉ camera cho biết màu sắc/kiểu dáng để phân biệt một số loại xe; nhìn được đầu hay đuôi xe; và cho biết ngữ cảnh ảnh mà đám mây điểm không thể hiện rõ. Chỉ LiDAR cho biết khoảng cách và vị trí 3D theo mét; hình dạng/kích thước không gian của cụm điểm; và cấu trúc điểm phía sau, hai bên hoặc ngoài vùng nhìn của camera.

| Frame | Phía trước ở cạnh nào của ảnh nhìn từ trên xuống | Điều lạ (nếu có) |
|---|---|---|
| `s01f08` | Cạnh dưới | Xe phân bố ở nhiều phía, điểm thưa dần theo khoảng cách. |
| `s01f46` | Cạnh dưới | Xe gần tạo cụm rõ; một vài hộp xa khó đánh giá đáy. |
| `s02f12` | Cạnh dưới, theo `−y` | Chưa ghi chú hiện tượng riêng. |
| `s02f28` | Cạnh dưới, theo `−y` | Có các xe xa, cụm điểm thưa. |
| `s03f14` | Cạnh dưới, theo `−y` | Nhiều xe xếp thành cụm. |
| `s03f44` | Cạnh dưới, theo `−y` | Ít cuboid nhất trong 10 frame. |
| `s04f03` | Cạnh dưới, theo `−y` | Một số xe ở rìa vùng quan sát. |
| `s04f59` | Cạnh dưới, theo `−y` | Có xe buýt xa và vật nhỏ, thưa điểm. |

## 3. Ba cuboid có hướng dẫn (Bước 3)

Ảnh: `T2-a-car.png`, `T2-b-bus-truck.png`, `T2-c-ped-cyclist.png`.

| Vật | Frame, idx | Class | Mũi tên yaw đúng hướng? | Đáy chạm đường? | Đã kiểm Top/Side/Front + ảnh? | Kích thước so bảng 4.3 |
|---|---|---|---|---|---|---|
| (a) Xe con gần | `s01f08`, 4 | Car | Có, khoảng 270° | Có; z đáy = −1,760 m | Có theo ảnh minh họa | 4,599 × 1,826 × 1,468 m, trong khoảng sedan/hatchback. |
| (b) Xe buýt hoặc xe tải | `s01f08`, 3 | Truck | Có, khoảng 90° | Có; z đáy = −2,050 m, cần xem lại độ cao so với mặt đường | Có theo ảnh minh họa | 5,082 × 1,997 × 2,435 m; gần ngưỡng loại xe tải nhẹ, cần xác nhận loại thân xe. |
| (c) Người đi bộ hoặc xe hai bánh | `s03f44`, 2 | Cyclist | Có, khoảng 273° | Có; z đáy = −1,735 m | Có theo ảnh minh họa | 1,924 × 1,456 × 1,741 m; chiều rộng vượt khoảng Cyclist trong phiếu tự kiểm, cần xem lại hộp. |

## 4. Bốn hiện tượng chất lượng (Bước 4)

Nguyên nhân dưới đây là giả thuyết. Ảnh trong thư mục hiện có chưa đủ để khẳng định đầy đủ cả bốn trường hợp; phần thiếu được nêu rõ để đối chiếu ảnh CVAT gốc.

| Hiện tượng | Frame / tên ảnh / nguồn | Nguyên nhân (giả thuyết) | Thấy gì trên point cloud | Hệ quả khi gán (theo guideline) |
|---|---|---|---|---|
| 1. Bóng che | `s04f12`, `t4-1-bong-che.png.png`, task chung `D13-HC485087` | Vật chắn gần có thể che phía sau nó vì tia LiDAR không đi xuyên vật. | Sau xe buýt/xe tải có vùng ít điểm nhưng hai bên vẫn có điểm. | Đây là vùng **occluded** và cuboid cần bao phần suy luận được, không coi vùng trống là vật. |
| 2. Thưa ở xa | `s04f36`, `t4-2-thua-o-xa.png.png`, task chung `D13-HC485087` | Tỉ lệ điểm giảm do vật xa, góc quét và vật che. | Xe nhỏ, chỉ còn cụm điểm thưa ở khoảng xa trong khung Top. | Chỉ vẽ khi nhận ra khoảng 15–20% thể tích hoặc có cơ sở từ ảnh; không đủ thì ghi `LOW_VISIBILITY` và bỏ qua. |
| 3. Phản xạ thấp / ít điểm bất thường | `s01f35`, `t4-3-phan-xa-thap.png.png`, task chung `D13-HC485087` | Giả thuyết: kính tối, bề mặt ít phản xạ hoặc góc mặt trời chiếu làm vật phát điểm ít hơn. | Vật có điểm ít hơn, cụm không liên tục, không thể kết luận chỉ từ intensity. | Giữ kích thước theo hình dạng và điểm, không suy rộng theo quầng điểm; ghi cẩn thận là giả thuyết. |
| 4. Điểm lạ | `s01f04`, `t4-4-diem-la.png.png`, task chung `D13-HC485087` | Có thể do nhiễu sensor hoặc điểm lơ lửng ngoài vật; nguyên nhân chưa thể khẳng định. | Một cụm điểm nằm xa các vật, rõ ràng không liên kết thành hình dạng xe hoặc người. | Không gán cụm này thành vật mới theo guideline. |

## 5. Số từ cuboid của tôi (Bước 5)

Mặt đường tham chiếu khoảng −1,7 m. Giá trị và điểm lấy từ hai CSV trong `submission/`.

| Cuboid (frame, idx, class) | z (m) | h (m) | z đáy = z − h/2 (m) | dist_m (m) | r = √(x²+y²+z²) (m) | yaw (°) | Nhận xét |
|---|---:|---:|---:|---:|---:|---:|---|
| `s01f08`, 4, Car | −1,026 | 1,468 | −1,760 | 3,86 | 4,00 | 270,4 | Gần mặt đường. |
| `s03f44`, 2, Cyclist | −0,864 | 1,741 | −1,735 | 12,79 | 12,82 | 272,6 | Gần mặt đường; cảnh báo chiều rộng và điểm sát mép. |
| `s04f59`, 7, Bus | −0,261 | 3,462 | −1,992 | 59,30 | 59,31 | 249,8 | Xa hơn 50 m; đáy thấp hơn mặt đường ước lượng khoảng 0,29 m. |

(a) Gần nhất: `s01f46`, idx 2, Car — `dist_m` 3,16 m; r ≈ 3,25 m. Xa nhất: `s04f59`, idx 7, Bus — `dist_m` 59,30 m; r ≈ 59,31 m. (b) Người đi bộ không có ví dụ thuận tiện trong danh sách; Cyclist `s03f44`, idx 2 có kích thước 1,924 × 1,456 × 1,741 m, chiều rộng nằm ngoài khoảng 0,50–0,95 m của xe máy có người và 0,50–0,70 m của xe đạp có người. Xe con `s01f08`, idx 4 có kích thước 4,599 × 1,826 × 1,468 m, nằm trong khoảng sedan/hatchback ở bảng 4.3. Chiều rộng Cyclist có thể gồm cả người và xe hoặc hộp bị chạm vật kế bên; cần kiểm lại trên point cloud. (c) Ví dụ xe cùng chiều: `s01f08`, idx 1, Car, yaw 269,6°; ví dụ xe ngược chiều: `s01f08`, idx 5, Car, yaw 90,9°. Hai nhóm gần 270° và 90° như dự kiến.

| Cuboid (frame, idx, class) | dist_m (m) | Số điểm (`points_in`) |
|---|---:|---:|
| `s01f08`, 4, Car | 3,86 | 3141 |
| `s01f08`, 5, Car | 12,34 | 1125 |
| `s01f08`, 1, Car | 21,17 | 341 |
| `s01f08`, 8, Car | 34,68 | 257 |

Trong các mẫu này, xa khoảng 3 lần thì số điểm còn khoảng 8% (257 so với 3141); xu hướng giảm phù hợp đường cong bài giảng, dù từng hộp còn phụ thuộc kích thước, che khuất và góc phản xạ. Chưa có nhật ký lưu hai cuboid đã sửa sau `preview`/`selfcheck`; cần ghi frame, idx và thay đổi thực tế. Các cảnh báo đang còn trong phiếu tự kiểm gồm chiều rộng/chiều cao ngoài khoảng, đáy lơ lửng/chìm và hộp Cyclist quá chật; đây là cảnh báo cần đối chiếu, không tự xem là lỗi chắc chắn. Đổi kiểm: repo không có MSSV bạn kiểm chéo, hai số đối chiếu hoặc kết quả; cần bổ sung theo ghi chú thực tế.

## 6. Ý nghĩa của nhãn, cách dùng AI và điều còn chưa chắc

Model cần nhãn 3D theo mét vì phải học vị trí và kích thước vật trong không gian thực, còn pixel thay đổi theo góc nhìn và khoảng cách camera. Vật thưa điểm cần quy tắc riêng vì thiếu phản hồi không đồng nghĩa vật không tồn tại, nhưng cũng không đủ căn cứ để đoán một hộp đầy đủ.

Dùng AI: Không dùng

Điều còn chưa chắc: các hộp xa và một số hộp xe có chiều rộng/đáy bị cảnh báo; cần xem lại ảnh CVAT và điểm quanh hộp. Một số chi tiết cá nhân của buổi học (thiết bị, vòng hiệu chuẩn, hai hộp đã sửa, đổi kiểm) không có trong dữ liệu được lưu nên chưa thể xác nhận từ repo.
