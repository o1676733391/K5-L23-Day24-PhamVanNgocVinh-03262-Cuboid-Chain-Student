# Guideline v0 · Day 24 Dây chuyền cuboid

1. Phạm vi chấm: các cuboid có tâm trong bán kính ≤ 50 m quanh cảm biến LiDAR.
2. 5 lớp nhãn: `Car`, `Truck`, `Bus`, `Cyclist`, `Pedestrian`.
3. `R-DAY-01`: Đáy cuboid (`z - h/2`) phải bám mặt đất địa phương trong ±0.30 m.
4. `R-SIZE-01`: Kích thước `(l, w, h)` nằm trong khoảng chuẩn ±15% theo từng lớp.
5. `R-YAW-01`: Mũi tên hướng đầu (`yaw`) chỉ đúng đầu xe, đối chiếu ảnh camera (đèn hậu = đuôi).
6. `R-PTS-01`: Cuboid có < 5 điểm LiDAR phải kiểm tra `E6` (nhãn thừa hay vật bị che thật).
