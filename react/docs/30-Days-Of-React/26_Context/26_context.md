<div align="center">
  <h1> 30 Days Of React: Context (Ngữ cảnh)</h1>
  <a class="header-badge" target="_blank" href="https://www.linkedin.com/in/asabeneh/">
  <img src="https://img.shields.io/badge/style--5eba00.svg?label=LinkedIn&logo=linkedin&style=social">
  </a>
  <a class="header-badge" target="_blank" href="https://twitter.com/Asabeneh">
  <img alt="Twitter Follow" src="https://img.shields.io/twitter/follow/asabeneh?style=social">
  </a>

<sub>Tác giả:
<a href="https://www.linkedin.com/in/asabeneh/" target="_blank">Asabeneh Yetayeh</a><br>
<small> Tháng 10, 2020</small>
</sub>

</div>

[<< Ngày 25](../25_Custom_Hooks/25_custom_hooks.md) | [Ngày 27>>](../27_Ref/27_ref.md)

![30 Days of React banner](../images/30_days_of_react_banner_day_26.jpg)

# Context (Ngữ cảnh)

Context (Ngữ cảnh) cho phép chúng ta truyền dữ liệu qua cây component (thành phần) mà không cần phải truyền props (thuộc tính) thủ công đến từng component con ở mỗi cấp.

Trong React, dữ liệu được truyền từ trên xuống dưới (cha đến con) thông qua props (thuộc tính), nhưng điều này có thể gây phiền phức đối với một số loại props (ví dụ: locale preference (ưu tiên ngôn ngữ), UI theme (giao diện chủ đề)) mà nhiều component trong ứng dụng đều cần sử dụng. Context (Ngữ cảnh) cung cấp một cách để chia sẻ các giá trị như vậy giữa các component mà không cần phải truyền props qua từng cấp của cây.

## Khi nào sử dụng Context (Ngữ cảnh)

Context (Ngữ cảnh) được thiết kế để chia sẻ dữ liệu có thể được coi là “toàn cục” cho một cây các component React, chẳng hạn như người dùng hiện tại đã xác thực, theme (chủ đề), hoặc ngôn ngữ ưa thích. Ví dụ, trong đoạn mã dưới đây, chúng ta truyền thủ công một prop “theme” (chủ đề) để định kiểu cho component Button (nút):

Đoạn văn trên được lấy từ [tài liệu React](https://reactjs.org/docs/context.html) mà không thay đổi gì.

Có vẻ như tài liệu React đã cung cấp thông tin rất đầy đủ về context (ngữ cảnh), bạn có thể tham khảo thêm tại [tài liệu React](https://reactjs.org/docs/context.html).

# Bài tập

🎉 XIN CHÚC MỪNG ! 🎉
[<< Ngày 25](../25_Custom_Hooks/25_custom_hooks.md) | [Ngày 27>>](../27_Ref/27_ref.md)




