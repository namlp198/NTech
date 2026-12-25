# Tech stack

## Languages

C++20, C# (.NET 10), Protocol Buffers, PowerShell và shell.

## Frameworks and libraries

OpenCV 4.x, ONNX Runtime (managed 1.28.0), Microsoft.Data.Sqlite, xunit, CTest.

## Toolchain and versions

.NET SDK 10.0.200 (`global.json`), CMake (`CMakePresets.json`), Visual Studio C++. CI chạy trên runner self-hosted vì cần OpenCV và ONNX Runtime cài sẵn. Không ghi đường dẫn OpenCV hay ONNX Runtime vào repo.
