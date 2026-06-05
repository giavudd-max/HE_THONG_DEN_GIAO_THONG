# Hệ thống đèn giao thông hai hướng sử dụng PLC Siemens S7-1200

## Giới thiệu

Đây là dự án học tập mô phỏng hệ thống đèn giao thông hai hướng A và B, được lập trình bằng PLC Siemens S7-1200 trên phần mềm TIA Portal V19.

## Chức năng chính

- Khởi động và dừng toàn bộ hệ thống.
- Sử dụng mạch tự giữ cho nút Start/Stop.
- Khởi tạo thời gian đèn đỏ và đèn xanh khi PLC bắt đầu hoạt động.
- Tạo bộ đếm thời gian từ xung clock 1 Hz.
- Điều khiển đèn đỏ, vàng và xanh theo chu kỳ.
- Phối hợp hai hướng A và B để tránh cùng bật đèn xanh.
- Tự động đặt lại bộ đếm sau khi kết thúc một chu kỳ.
- Tính toán và hiển thị thời gian còn lại của từng trạng thái đèn.

## Thiết bị và phần mềm

- PLC: Siemens S7-1200
- Phần mềm: TIA Portal V19
- Ngôn ngữ lập trình: Ladder Logic
- Lệnh sử dụng: MOVE, ADD, SUB, INC, so sánh và P_TRIG

## Nguyên lý hoạt động

Khi nhấn Start, hệ thống bắt đầu đếm thời gian theo xung 1 Hz. Dựa vào các mốc thời gian đã thiết lập, PLC điều khiển đèn đỏ, vàng và xanh của hai hướng A và B hoạt động luân phiên.

Khi một hướng được phép bật đèn xanh, hướng còn lại sẽ bật đèn đỏ. Sau khi hết thời gian xanh, đèn vàng được bật trước khi chuyển trạng thái. Khi kết thúc toàn bộ chu kỳ, bộ đếm được đưa về 0 và chu kỳ mới bắt đầu.

## Mở dự án

1. Cài đặt TIA Portal V19.
2. Tải file `Project28_Traffic_Light.zap19`.
3. Mở TIA Portal.
4. Chọn `Project → Retrieve`.
5. Chọn file dự án và giải nén.

## Lưu ý

Dự án được thực hiện nhằm mục đích học tập và mô phỏng, chưa được triển khai trên hệ thống giao thông thực tế.