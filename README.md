# 📘 Hướng Dẫn Markdown Syntax Từ A → Z

Markdown là một ngôn ngữ đánh dấu nhẹ (lightweight markup language) cho phép bạn viết **văn bản có định dạng** một cách dễ dàng — thường dùng trong **README.md**, **Wiki**, **Docs**, hoặc **Blog**.

---

## 🧭 Mục Lục

1. [Tiêu đề (Headings)](#-tiêu-đề-headings)
2. [Đoạn văn (Paragraphs)](#-đoạn-văn-paragraphs)
3. [Định dạng chữ (Text Formatting)](#-định-dạng-chữ-text-formatting)
4. [Trích dẫn (Blockquote)](#-trích-dẫn-blockquote)
5. [Danh sách (Lists)](#-danh-sách-lists)
6. [Đường dẫn (Links)](#-đường-dẫn-links)
7. [Hình ảnh (Images)](#-hình-ảnh-images)
8. [Mã lệnh (Code & Syntax Highlighting)](#-mã-lệnh-code--syntax-highlighting)
9. [Bảng (Tables)](#-bảng-tables)
10. [Đường kẻ ngang (Horizontal Rules)](#-đường-kẻ-ngang-horizontal-rules)
11. [Nội dung gấp gọn (Details/Spoiler)](#-nội-dung-gấp-gọn-detailsspoiler)
12. [Biểu tượng (Emoji)](#-biểu-tượng-emoji)
13. [Chèn HTML trong Markdown](#-chèn-html-trong-markdown)
14. [Checklist (Danh sách có checkbox)](#-checklist-danh-sách-có-checkbox)
15. [Kết hợp nâng cao (Advanced Combination)](#-kết-hợp-nâng-cao-advanced-combination)

---

## 🏷 Tiêu đề (Headings)

### 📘 Cú pháp:

```markdown
# Tiêu đề cấp 1
## Tiêu đề cấp 2
### Tiêu đề cấp 3
#### Tiêu đề cấp 4
##### Tiêu đề cấp 5
###### Tiêu đề cấp 6
```

### 🪄 Kết quả hiển thị:

# Tiêu đề cấp 1  
## Tiêu đề cấp 2  
### Tiêu đề cấp 3  
#### Tiêu đề cấp 4  
##### Tiêu đề cấp 5  
###### Tiêu đề cấp 6  

---

## ✍️ Đoạn văn (Paragraphs)

### 📘 Cú pháp:

```markdown
Đây là một đoạn văn bình thường.

Đây là đoạn văn khác, cách nhau bởi một dòng trống.
```

### 🪄 Kết quả hiển thị:

Đây là một đoạn văn bình thường.  

Đây là đoạn văn khác, cách nhau bởi một dòng trống.

---

## 🅰️ Định dạng chữ (Text Formatting)

| Kiểu | Cú pháp | Kết quả |
|------|----------|----------|
| In đậm | `**Chữ đậm**` hoặc `__Chữ đậm__` | **Chữ đậm** |
| In nghiêng | `*Chữ nghiêng*` hoặc `_Chữ nghiêng_` | *Chữ nghiêng* |
| Gạch ngang | `~~Chữ bị gạch~~` | ~~Chữ bị gạch~~ |
| Kết hợp | `**_Chữ vừa đậm vừa nghiêng_**` | **_Chữ vừa đậm vừa nghiêng_** |
| Chỉ số nhỏ | `<sub>chỉ số nhỏ</sub>` | H<sub>2</sub>O |
| Chỉ số trên | `<sup>chỉ số trên</sup>` | X<sup>2</sup> |

---

## 💬 Trích dẫn (Blockquote)

```markdown
> Đây là một trích dẫn.
>> Đây là trích dẫn lồng nhau.
```

> Đây là một trích dẫn.  
>> Đây là trích dẫn lồng nhau.

---

## 🧾 Danh sách (Lists)

### ✅ Danh sách không thứ tự:

```markdown
- Mục 1
- Mục 2
  - Mục 2.1
  - Mục 2.2
```

- Mục 1
- Mục 2
  - Mục 2.1
  - Mục 2.2

### 🔢 Danh sách có thứ tự:

```markdown
1. Bước 1
2. Bước 2
   1. Bước 2.1
   2. Bước 2.2
```

1. Bước 1
2. Bước 2
   1. Bước 2.1
   2. Bước 2.2

---

## 🔗 Đường dẫn (Links)

```markdown
[OpenAI](https://www.openai.com)

[Đến phần Bảng](#-bảng-tables)
```

[OpenAI](https://www.openai.com)  
[Đến phần Bảng](#-bảng-tables)

---

## 🖼 Hình ảnh (Images)

```markdown
![Logo Markdown](https://markdown-here.com/img/icon256.png)
```

![Logo Markdown](https://markdown-here.com/img/icon256.png)

---

## 💻 Mã lệnh (Code & Syntax Highlighting)

### Inline code:

\``code`\` → `code`

### Block code:

```python
def hello():
    print("Hello, Markdown!")
```

```python
def hello():
    print("Hello, Markdown!")
```

---

## 📊 Bảng (Tables)

```markdown
| Cột 1 | Cột 2 | Cột 3 |
|-------|-------|-------|
| Dòng 1 | Giá trị 1 | Giá trị 2 |
| Dòng 2 | Giá trị 3 | Giá trị 4 |
```

| Cột 1 | Cột 2 | Cột 3 |
|-------|-------|-------|
| Dòng 1 | Giá trị 1 | Giá trị 2 |
| Dòng 2 | Giá trị 3 | Giá trị 4 |

---

## ⛔ Đường kẻ ngang (Horizontal Rules)

```markdown
---
***
___
```

---
***
___

---

## 📂 Nội dung gấp gọn (Details/Spoiler)

```markdown
<details>
  <summary>Nhấn để xem thêm</summary>

  Nội dung này được ẩn cho đến khi bạn nhấn vào.
</details>
```

<details>
  <summary>Nhấn để xem thêm</summary>

  Nội dung này được ẩn cho đến khi bạn nhấn vào.
</details>

---

## 😄 Biểu tượng (Emoji)

```markdown
:smile: :rocket: :+1: :fire:
```

😄 🚀 👍 🔥

> 💡 *Bạn có thể tìm thêm emoji tại [GitHub Emoji Cheat Sheet](https://github.com/ikatyang/emoji-cheat-sheet).*

---

## 🧩 Chèn HTML trong Markdown

```markdown
<p style="color: blue;">Đây là một đoạn văn có màu xanh!</p>
<b>Đây là chữ đậm kiểu HTML</b>
```

<p style="color: blue;">Đây là một đoạn văn có màu xanh!</p>
<b>Đây là chữ đậm kiểu HTML</b>

---

## ☑️ Checklist (Danh sách có checkbox)

```markdown
- [x] Viết tài liệu
- [ ] Kiểm tra chính tả
- [x] Đưa lên GitHub
```

- [x] Viết tài liệu  
- [ ] Kiểm tra chính tả  
- [x] Đưa lên GitHub  

---

## 🧠 Kết hợp nâng cao (Advanced Combination)

```markdown
## 🚀 Tóm tắt nhanh

| Mục | Mô tả |
|-----|--------|
| 🔤 Ngôn ngữ | Markdown |
| 🧱 Mục đích | Tạo tài liệu rõ ràng |
| 💡 Học thêm | [Mastering Markdown](https://guides.github.com/features/mastering-markdown/) |

> 💬 *Hãy thử viết README đầu tiên của bạn ngay hôm nay!*
```

## 🚀 Tóm tắt nhanh

| Mục | Mô tả |
|-----|--------|
| 🔤 Ngôn ngữ | Markdown |
| 🧱 Mục đích | Tạo tài liệu rõ ràng |
| 💡 Học thêm | [Mastering Markdown](https://guides.github.com/features/mastering-markdown/) |

> 💬 *Hãy thử viết README đầu tiên của bạn ngay hôm nay!*

---

## 🏁 Kết luận

Markdown cực kỳ hữu ích trong việc viết tài liệu, README, blog, và wiki.  
Chỉ với một vài ký tự đặc biệt, bạn có thể tạo ra **tài liệu đẹp, chuyên nghiệp và dễ đọc**.

---

### ✨ Nguồn tham khảo

- [GitHub Flavored Markdown Guide](https://guides.github.com/features/mastering-markdown/)
- [Markdown Cheatsheet by Adam Pritchard](https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet)
- [CommonMark Specification](https://commonmark.org/)

---

**© 2025 — Markdown Syntax A-Z Guide**
