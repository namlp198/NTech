# Interfaces

## External interfaces

| Đối tác | Chiều | Mục đích | Spec |
| --- | --- | --- | --- |
| Ứng dụng nhúng | gọi thư viện | C ABI | `native/abi` |
| Runtime và Engine Host | hai chiều | điều khiển thực thi | `native/host/proto/nvision_engine_host.proto` |
| Camera file, hệ thống file | vào | khung hình | |

Camera thật và PLC chưa làm.

## Protocols

C ABI có version; gRPC `EngineHost` (GetCapabilities, PreparePackage, ActivatePackage, Inspect, Cancel, GetState, ...), mới có hợp đồng.

## Ports and addresses

N/A: chưa có dịch vụ mạng nào chạy.

## Data formats

`.nvision` là nguồn soạn, `.nvpkg` bất biến cho sản xuất; kết quả kiểm tra bất biến, lưu bằng chứng ảnh dạng file và SQLite; schema trong `schemas/`; camera file đọc PGM.
