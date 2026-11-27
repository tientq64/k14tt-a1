# 2026-10-29

## Giới thiệu về HTML

HTML (Hyper Text Markup Language) - Ngôn ngữ đánh dấu siêu văn bản.

- Là ngồn ngữ dùng để xây dựng trang web.
- Một trang web thông thường gồm có 3 thành phần chính:

* Dữ liệu của trang web (văn bản, âm thanh, hình ảnh...).
* Các thẻ (tag) HTML dùng để định dạng dữ liệu thô hiển thị trên trình duyệt.
* Các đoạn mã CSS dùng đê thêm thuộc tính, màu sắc,... để trang trí trang web.

## Cấu trúc thẻ HTML:

```html
<tên_thẻ>: thẻ mở </tên_thẻ>: thẻ đóng
```

Cú pháp:

```html
<tên_thẻ thuộc_tính="giá_trị">nội dung</tên_thẻ>
```

Ví dụ:

```html
<html></html>
<p align="center">Xin chào</p>
<p></p>
```

## Cấu trúc file HTML

Các file HTML có định dạng file `.html`.

## Thẻ HTML cơ bản

1. Thẻ `<title>`
   Hiển thị nội dung tiêu đề của trang web trên tab trình duyệt.
   Cú pháp:

```html
<title>Xin chào</title>
```

2. Các thẻ heading
   Khai báo tiêu đề trên trang web. Có 6 loại heading kích thước nhỏ dần từ 1 -> 6.
   Cú pháp:

```html
<h1>Nội dung text h1</h1>
<h2>Nội dung text h2</h2>
<h3>Nội dung text h3</h3>
<h4>Nội dung text h4</h4>
<h5>Nội dung text h5</h5>
<h6>Nội dung text h6</h6>
```

3. Thẻ `<b>`
   Định dạng chữ đậm.
   Cú pháp:

```html
<b>Nội dung text</b>
```

4. Thẻ `<b>`
   Định dạng chữ nghiêng.
   Cú pháp:

```html
<i>Nội dung text</i>
```

5. Thẻ `<b>`
   Định dạng chữ gạch chân.
   Cú pháp:

```html
<u>Nội dung text</u>
```

6. Thẻ `<sub>`
   Hiện thị nội dung văn bản hạ xuống.
   Cú pháp:

```html
H<sub>2</sub>O
```

7. Thẻ `<sup>`
   Hiện thị nội dung văn bản lên cao.
   Cú pháp:

```html
x<sup>2</sup>+2x<sup>3</sup>
```

8. Thẻ `<br>`
   Ngắt dòng tại vị trí của tag.
   Cú pháp:

```html
<br />
```

9. Thẻ `<br>`
   Kẻ đường ngang.
   Cú pháp:

```html
<hr />
```

10. Thẻ `<img>`
    Chèn hình ảnh.
    Cú pháp:

```html
<img src="anh2.jpg" />
```

11. Thẻ `<audio>`
    Chèn tập tin âm thanh.
    Cú pháp:

```html
<audio controls>
    <source src="am-nhac.mp3" />
</audio>
```

12. Thẻ `<video>`
    Chèn tập tin video.
    Cú pháp:

```html
<video width="500" height="300" controls>
    <source src="24fps.mp4" type="video/mp4" />
</video>
```

13. Thẻ `<p>`
    Khai báo 1 đoạn văn bản (block).
    Căn lề dùng thuộc tính align="left|right|center".
    Cú pháp:

```html
<p>This is a paragraph #1</p>
<p>This is a paragraph #2</p>
<p>This is a paragraph #3</p>
```

14. Thẻ `<span>`
    Khai báo 1 đoạn văn bản (inline).
    Cú pháp:

```html
<span>This is a inline paragraph #1</span>
<span>This is a inline paragraph #2</span>
<span>This is a inline paragraph #3</span>
```

15. Thẻ `<a>`
    Khai báo một liên kết.
    Cú pháp:

```html
<a href="https://google.com.vn">Liên kết</a>
```
