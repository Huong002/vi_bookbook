<div align="center">
    <h1> 30 Ngày JavaScript: Thao Tác Đối Tượng DOM</h1>
    <a class="header-badge" target="_blank" href="https://www.linkedin.com/in/asabeneh/">
    <img src="https://img.shields.io/badge/style--5eba00.svg?label=LinkedIn&logo=linkedin&style=social">
    </a>
    <a class="header-badge" target="_blank" href="https://twitter.com/Asabeneh">
    <img alt="Twitter Follow" src="https://img.shields.io/twitter/follow/asabeneh?style=social">
    </a>

<sub>Tác giả:
<a href="https://www.linkedin.com/in/asabeneh/" target="_blank">Asabeneh Yetayeh</a><br>
<small> Tháng 1, 2020</small>
</sub>

</div>

[<< Ngày 21](../21_Day_DOM/21_day_dom.md) | [Ngày 23 >>](../23_Day_Event_listeners/23_day_event_listeners.md)

![Thirty Days Of JavaScript](../images/banners/day_1_22.png)
- [Ngày 22](#ngày-22)
    - [DOM(Mô hình Đối tượng Tài liệu)-Ngày 2](#dommô-hình-đối-tượng-tài-liệu-ngày-2)
        - [Tạo một phần tử](#tạo-một-phần-tử)
        - [Tạo nhiều phần tử](#tạo-nhiều-phần-tử)
        - [Thêm phần tử con vào phần tử cha](#thêm-phần-tử-con-vào-phần-tử-cha)
        - [Xóa phần tử con khỏi phần tử cha](#xóa-phần-tử-con-khỏi-phần-tử-cha)
    - [Bài tập](#bài-tập)
        - [Bài tập: Cấp độ 1](#bài-tập-cấp-độ-1)
        - [Bài tập: Cấp độ 2](#bài-tập-cấp-độ-2)
        - [Bài tập: Cấp độ 3](#bài-tập-cấp-độ-3)

# Ngày 22

## DOM(Mô hình Đối tượng Tài liệu)-Ngày 2

### Tạo một phần tử

Để tạo một phần tử HTML, chúng ta sử dụng tên thẻ. Việc tạo một phần tử HTML bằng JavaScript rất đơn giản và dễ hiểu. Chúng ta sử dụng phương thức _document.createElement()_. Phương thức này nhận tên thẻ HTML dưới dạng chuỗi làm tham số.

```js
// cú pháp
document.createElement('tagname')
```

```html
<!DOCTYPE html>
<html>

<head>
        <title>Document Object Model:30 Days Of JavaScript</title>
</head>

<body>

        <script>
                let title = document.createElement('h1')
                title.className = 'title'
                title.style.fontSize = '24px'
                title.textContent = 'Creating HTML element DOM Day 2'

                console.log(title)
        </script>
</body>

</html>
```

### Tạo nhiều phần tử

Để tạo nhiều phần tử, chúng ta nên sử dụng vòng lặp. Bằng cách sử dụng vòng lặp, chúng ta có thể tạo bao nhiêu phần tử HTML tùy ý.
Sau khi tạo phần tử, chúng ta có thể gán giá trị cho các thuộc tính khác nhau của đối tượng HTML.

```html
<!DOCTYPE html>
<html>

<head>
        <title>Document Object Model:30 Days Of JavaScript</title>
</head>

<body>

        <script>
                let title
                for (let i = 0; i < 3; i++) {
                        title = document.createElement('h1')
                        title.className = 'title'
                        title.style.fontSize = '24px'
                        title.textContent = i
                        console.log(title)
                }
        </script>
</body>

</html>
```

### Thêm phần tử con vào phần tử cha

Để thấy phần tử đã tạo trên tài liệu HTML, chúng ta cần thêm nó vào phần tử cha dưới dạng phần tử con. Chúng ta có thể truy cập phần thân tài liệu HTML bằng *document.body*. *document.body* hỗ trợ phương thức *appendChild()*. Xem ví dụ dưới đây.

```html
<!DOCTYPE html>
<html>

<head>
        <title>Document Object Model:30 Days Of JavaScript</title>
</head>

<body>

        <script>
                // tạo nhiều phần tử và thêm vào phần tử cha
                let title
                for (let i = 0; i < 3; i++) {
                        title = document.createElement('h1')
                        title.className = 'title'
                        title.style.fontSize = '24px'
                        title.textContent = i
                        document.body.appendChild(title)
                }
        </script>
</body>
</html>
```

### Xóa phần tử con khỏi phần tử cha

Sau khi tạo một phần tử HTML, chúng ta có thể muốn xóa phần tử hoặc các phần tử và chúng ta có thể sử dụng phương thức *removeChild()*.

**Ví dụ:**

```html
<!DOCTYPE html>
<html>

<head>
        <title>Document Object Model:30 Days Of JavaScript</title>
</head>

<body>
        <h1>Xóa phần tử con</h1>
        <h2>Asabeneh Yetayeh thử thách năm 2020</h1>
        <ul>
                <li>30DaysOfPython Challenge Done</li>
                <li>30DaysOfJavaScript Challenge Done</li>
                <li>30DaysOfReact Challenge Coming</li>
                <li>30DaysOfFullStack Challenge Coming</li>
                <li>30DaysOfDataAnalysis Challenge Coming</li>
                <li>30DaysOfReactNative Challenge Coming</li>
                <li>30DaysOfMachineLearning Challenge Coming</li>
        </ul>

        <script>
                const ul = document.querySelector('ul')
                const lists = document.querySelectorAll('li')
                for (const list of lists) {
                        ul.removeChild(list)

                }
        </script>
</body>

</html>
```

Như chúng ta đã thấy ở phần trước, có một cách tốt hơn để loại bỏ tất cả các phần tử HTML con hoặc các phần tử con của phần tử cha bằng cách sử dụng thuộc tính *innerHTML*.

```html
<!DOCTYPE html>
<html>

<head>
        <title>Document Object Model:30 Days Of JavaScript</title>
</head>

<body>
        <h1>Xóa phần tử con</h1>
        <h2>Asabeneh Yetayeh thử thách năm 2020</h1>
        <ul>
                <li>30DaysOfPython Challenge Done</li>
                <li>30DaysOfJavaScript Challenge Done</li>
                <li>30DaysOfReact Challenge Coming</li>
                <li>30DaysOfFullStack Challenge Coming</li>
                <li>30DaysOfDataAnalysis Challenge Coming</li>
                <li>30DaysOfReactNative Challenge Coming</li>
                <li>30DaysOfMachineLearning Challenge Coming</li>
        </ul>

        <script>
                const ul = document.querySelector('ul')
                ul.innerHTML = ''
        </script>
</body>

</html>
```

Đoạn mã trên đã xóa tất cả các phần tử con.

---

🌕 Bạn thật đặc biệt, bạn đang tiến bộ mỗi ngày. Giờ đây, bạn đã biết cách loại bỏ một phần tử DOM đã tạo khi cần thiết. Bạn đã học DOM và giờ bạn có khả năng xây dựng và phát triển ứng dụng. Bạn chỉ còn tám ngày nữa để chạm tới sự vĩ đại. Hãy làm một số bài tập để rèn luyện trí não và cơ bắp nhé.

## Bài tập

### Bài tập: Cấp độ 1

1. Tạo một thẻ div container trên tài liệu HTML và tạo các số từ 100 đến 100 một cách động và thêm vào thẻ div container.
     - Số chẵn có nền màu xanh lá cây
     - Số lẻ có nền màu vàng
     - Số nguyên tố có nền màu đỏ

![Number Generator](./../images/projects/dom_min_project_day_number_generators_2.1.png)

### Bài tập: Cấp độ 2

1. Sử dụng mảng countries để hiển thị tất cả các quốc gia. Xem thiết kế

![World Countries List](./../images/projects/dom_min_project_countries_aray_day_2.2.png)

### Bài tập: Cấp độ 3

Kiểm tra yêu cầu của dự án này từ cả hai hình ảnh (jpg và gif). Tất cả dữ liệu và CSS đều được triển khai bằng JavaScript. Dữ liệu nằm trong thư mục starter project_3. Nút thả xuống được tạo bằng phần tử HTML [*details*](https://www.w3schools.com/tags/tag_details.asp).

![Challenge Information](./../images/projects/dom_mini_project_challenge_info_day_2.3.gif)

![Challenge Information](./../images/projects/dom_mini_project_challenge_info_day_2.3.png)

🎉 XIN CHÚC MỪNG ! 🎉

[<< Ngày 21](../21_Day_DOM/21_day_dom.md) | [Ngày 23 >>](../23_Day_Event_listeners/23_day_event_listeners.md)