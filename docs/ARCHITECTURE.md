# Architecture

## Context

Monorepo theo năng lực. Hướng được duyệt là native-first (ADR-0005): Core và Engine chuẩn viết bằng C++20; Studio, Runtime và phần nghiệp vụ dùng C#/.NET 10. Phần managed hiện có là chuẩn đối chiếu trong lúc chuyển. Trạng thái thật: [00_CONTEXT.md](00_CONTEXT.md). Chi tiết: thư mục [architecture/](architecture).

## Modules

| Module | Trách nhiệm | Phụ thuộc |
| --- | --- | --- |
| `native/core`, `workflow`, `vision` | kiểu dữ liệu, công cụ và thực thi, công cụ ảnh (một chiều) | OpenCV, ONNX Runtime |
| `native/acquisition`, `abi` | khung hình, camera file; C ABI | core |
| `native/host` | hợp đồng gRPC Engine Host (chưa hiện thực) | |
| `engine/` | bản managed: domain, workflow, AI, inspection | không phụ thuộc WPF hay SDK hãng |
| `sdk/dotnet` | lớp bọc P/Invoke | C ABI |
| `plugins/` | camera, backend AI thay thế được | abstraction |
| `apps/nvision-cli` | chương trình chạy | engine |

## Folder structure

`apps/`, `engine/`, `native/`, `sdk/`, `plugins/`, `schemas/`, `tests/`, `samples/`, `tools/`, `docs/` theo [14_REPOSITORY_STRUCTURE.md](architecture/14_REPOSITORY_STRUCTURE.md); thêm `decisions/`, `scripts/`, `cmake/`.

## Internal communication

Client .NET gọi native qua C ABI (P/Invoke). Runtime sản phẩm sẽ giám sát Engine Host qua gRPC (chưa hiện thực). Ảnh lớn nằm trong bộ nhớ native, không sao chép qua ranh giới.
