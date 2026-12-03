# Bonus Day 19 — lần chạy CUDA hiện tại

## 1. C: đêm giả so với A và B

C thêm 60 ảnh `lam_toi` từ khung train ban ngày của v1, bằng số khung pool được gán cho B. Ảnh sinh thêm chỉ vào train và có ID khung cha. A, B và C được đo trên cùng test niêm phong SHA `85e9b4cdf96ce75e9e0e6f5239948e64212eb5ab91a491a5a683ef5fd8235e60`. C train 15 epoch; checkpoint SHA `c576132d861d21445ddbb77566f525b1e6aa645c29bfbd16e1b7bf4e58a2da0e`.

| Mô hình | mAP50 toàn test | mAP50 lát tối | Recall lát tối | Recall người tối | Người tối | Phiên tối có người |
|---|---:|---:|---:|---:|---:|---:|
| A · D19-v1 | 0.293 | 0.280 | 0.331 | 0.288 | 847 | 10 |
| B · D19-v2 | 0.297 | 0.299 | 0.345 | 0.272 | 847 | 10 |
| C · v1 + đêm giả | 0.293 | 0.281 | 0.354 | 0.319 | 847 | 10 |

Recall người tối của C cao hơn A khoảng +0.031 và cao hơn B khoảng +0.047 trong lần đo này. Điều đó chưa đủ để kết luận đêm giả thay thế đêm thật: test chỉ có 10 phiên tối có người, chưa có khoảng tin cậy ghép cặp cho chênh lệch C–B, và `lam_toi` không tái tạo được đèn cục bộ, vùng lóa, bóng sâu, chuyển động hay bối cảnh đêm. Cần thêm phiên đêm độc lập trước khi chọn cách triển khai.

## 2. Bài tập về nhà số 2: hàng chờ theo độ sáng

Chính sách S xếp ảnh pool theo độ sáng HSV tăng dần và lấy tối đa 4 khung mỗi phiên. S không dùng hộp dự đoán của M0. So với chính sách K ở cùng 60 suất:

| Chính sách | Khung | Phiên | Khung từ phiên tối | Phiên tối | Khung M0 không đề xuất người | Tối đa khung/phiên |
|---|---:|---:|---:|---:|---:|---:|
| K · kết hợp | 60 | 19 | 25 | 8 | 4 | 4 |
| S · ưu tiên ảnh tối | 60 | 20 | 34 | 9 | 20 | 4 |

S phủ +1 phiên tối và +9 khung từ phiên tối so với K; số khung M0 không đề xuất người tăng từ 4 lên 20. Đổi lại, ưu tiên ảnh tối có thể bỏ qua khung sáng khó hoặc tập trung vào một kiểu cảnh. Đây chỉ là so sánh độ phủ hàng chờ; S chưa được gán nhãn và train nên chưa thể kết luận sẽ cải thiện recall.
