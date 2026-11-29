<!-- ARD-DESIGN-SYSTEM:START -->
## Design system ARD (cá nhân, arealisticdreamer.com)
- Áp dụng CHỈ cho UI/PDF của ARD. Tài liệu và UI mang thương hiệu VNPAY không dùng mục này: giữ skill `vnpay-md-report-pdf` và nhận diện VNPAY.
- UI web ARD: cài `@ard/design-system` (repo private `duhd/ard-design-system`, ghim tag), đọc `node_modules/@ard/design-system/DESIGN.md`. Màu và cỡ chữ qua token, không viết hex thô.
- PDF ARD từ Markdown: skill `ard-md-report-pdf` (repo private `duhd/ard-md-report-pdf`), cần font Be Vietnam Pro.
- Sửa token: chỉ trong `src/tokens.css` của repo design system, rồi build, đánh tag.
<!-- ARD-DESIGN-SYSTEM:END -->
