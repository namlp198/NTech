# Repo rules

## Rules

- Theo cấu trúc ở [14_REPOSITORY_STRUCTURE.md](architecture/14_REPOSITORY_STRUCTURE.md) và quyền sở hữu vùng native (ADR-0006).
- Domain và Engine không phụ thuộc WPF hay SDK hãng.
- Hành vi Core/Engine mới không được chỉ làm ở managed.
- Lỗi kỹ thuật không bao giờ thành kết quả OK hay NG hợp lệ.
- Camera file, PLC giả lập và ONNX Runtime đi trước phần cứng thật.

## Special handling

- C ABI và hợp đồng gRPC là ranh giới nhị phân; không xuất STL, exception hay kiểu của hãng.
- Model Wire Marker bên ngoài chưa đủ bằng chứng nguồn gốc và license để phân phối lại.

## Exceptions

N/A: chưa có ngoại lệ.
