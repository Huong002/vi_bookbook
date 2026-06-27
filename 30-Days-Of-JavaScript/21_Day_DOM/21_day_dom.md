<div align="center">
  <h1> 30 Ngày JavaScript: Document Object Model (DOM)</h1>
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

[<< Ngày 20](../20_Day_Writing_clean_codes/20_day_writing_clean_codes.md) | [Ngày 22 >>](../22_Day_Manipulating_DOM_object/22_day_manipulating_DOM_object.md)

![Thirty Days Of JavaScript](../images/banners/day_1_21.png)

- [Ngày 21](#ngày-21)
  - [Document Object Model (DOM) - Ngày 1](#document-object-model-dom---ngày-1)
    - [Lấy phần tử](#lấy-phần-tử)
      - [Lấy phần tử theo tên thẻ](#lấy-phần-tử-theo-tên-thẻ)
      - [Lấy phần tử theo tên lớp](#lấy-phần-tử-theo-tên-lớp)
      - [Lấy phần tử theo id](#lấy-phần-tử-theo-id)
      - [Lấy phần tử bằng phương thức querySelector](#lấy-phần-tử-bằng-phương-thức-queryselector)
    - [Thêm thuộc tính](#thêm-thuộc-tính)
      - [Thêm thuộc tính bằng setAttribute](#thêm-thuộc-tính-bằng-setattribute)
      - [Thêm thuộc tính không dùng setAttribute](#thêm-thuộc-tính-không-dùng-setattribute)
      - [Thêm class bằng classList](#thêm-class-bằng-classlist)
      - [Xóa class bằng remove](#xóa-class-bằng-remove)
    - [Thêm văn bản vào phần tử HTML](#thêm-văn-bản-vào-phần-tử-html)
      - [Thêm văn bản bằng textContent](#thêm-văn-bản-bằng-textcontent)
      - [Thêm văn bản bằng innerHTML](#thêm-văn-bản-bằng-innerhtml)
        - [Text Content](#text-content)
        - [Inner HTML](#inner-html)
    - [Thêm style](#thêm-style)
      - [Thêm màu chữ](#thêm-màu-chữ)
      - [Thêm màu nền](#thêm-màu-nền)
      - [Thêm kích thước font](#thêm-kích-thước-font)
  - [Bài tập](#bài-tập)
    - [Bài tập: Cấp độ 1](#bài-tập-cấp-độ-1)
    - [Bài tập: Cấp độ 2](#bài-tập-cấp-độ-2)
    - [Bài tập: Cấp độ 3](#bài-tập-cấp-độ-3)
      - [DOM: Mini project 1](#dom-mini-project-1)

# Ngày 21

## Document Object Model (DOM) - Ngày 1

Tài liệu HTML được cấu trúc như một đối tượng JavaScript. Mỗi phần tử HTML có các thuộc tính khác nhau giúp thao tác nó. Có thể lấy, tạo, thêm hoặc xóa phần tử HTML bằng JavaScript. Xem các ví dụ bên dưới. Việc chọn phần tử HTML bằng JavaScript tương tự như chọn bằng CSS. Để chọn một phần tử HTML, chúng ta dùng tên thẻ, id, tên lớp hoặc thuộc tính khác.

### Lấy phần tử

Chúng ta có thể truy cập phần tử đã tạo bằng JavaScript. Để truy cập hoặc lấy phần tử, chúng ta dùng các phương thức khác nhau. Đoạn mã dưới đây có bốn phần tử _h1_. Hãy xem các phương thức khác nhau để truy cập các phần tử _h1_.

```html
<!DOCTYPE html>
  <html lang="en">
    <head>
      <title>Document Object Model</title>
    </head>
    <body>

     <h1 class='title' id='first-title'>First Title</h1>
     <h1 class='title' id='second-title'>Second Title</h1>
     <h1 class='title' id='third-title'>Third Title</h1>
     <h1></h1>

    </body>
  </html>
```

#### Lấy phần tử theo tên thẻ

**_getElementsByTagName()_**: nhận tên thẻ dưới dạng chuỗi và trả về một đối tượng HTMLCollection. HTMLCollection là một đối tượng giống mảng chứa các phần tử HTML. Thuộc tính length cung cấp kích thước của bộ sưu tập. Khi dùng phương thức này, chúng ta truy cập từng phần tử bằng chỉ số hoặc lặp qua từng phần tử. HTMLCollection không hỗ trợ tất cả các phương thức mảng nên nên dùng vòng lặp for thay vì forEach.

```js
// cú pháp
document.getElementsByTagName('tagname')
```

```js
const allTitles = document.getElementsByTagName('h1')

console.log(allTitles) //HTMLCollections
console.log(allTitles.length) // 4

for (let i = 0; i < allTitles.length; i++) {
  console.log(allTitles[i]) // in ra từng phần tử trong HTMLCollection
}
```

#### Lấy phần tử theo tên lớp

Phương thức **_getElementsByClassName()_** trả về một đối tượng HTMLCollection. HTMLCollection là một danh sách giống mảng chứa các phần tử HTML. Thuộc tính length cung cấp kích thước của bộ sưu tập. Có thể lặp qua tất cả các phần tử HTMLCollection. Xem ví dụ dưới đây

```js
//cú pháp
document.getElementsByClassName('classname')
```

```js
const allTitles = document.getElementsByClassName('title')

console.log(allTitles) //HTMLCollections
console.log(allTitles.length) // 4

for (let i = 0; i < allTitles.length; i++) {
  console.log(allTitles[i]) // in ra từng phần tử trong HTMLCollection
}
```

#### Lấy phần tử theo id

**_getElementsById()_** nhắm đến một phần tử HTML duy nhất. Truyền id không có dấu # làm đối số.

```js
//cú pháp
document.getElementById('id')
```

```js
let firstTitle = document.getElementById('first-title')
console.log(firstTitle) // <h1>First Title</h1>
```

#### Lấy phần tử bằng phương thức querySelector

Phương thức _document.querySelector_ có thể chọn một phần tử HTML bằng tên thẻ, id hoặc tên lớp.

**_querySelector_**: dùng để chọn phần tử HTML bằng tên thẻ, id hoặc class. Nếu dùng tên thẻ thì chỉ chọn phần tử đầu tiên.

```js
let firstTitle = document.querySelector('h1') // chọn phần tử h1 đầu tiên
let firstTitle = document.querySelector('#first-title') // chọn id first-title
let firstTitle = document.querySelector('.title') // chọn phần tử đầu tiên có class title
```

**_querySelectorAll_**: dùng để chọn các phần tử HTML bằng tên thẻ hoặc class. Trả về một nodeList là đối tượng giống mảng hỗ trợ các phương thức mảng. Có thể dùng **_for loop_** hoặc **_forEach_** để lặp qua từng phần tử nodeList.

```js
const allTitles = document.querySelectorAll('h1') // chọn tất cả phần tử h1 trên trang

console.log(allTitles.length) // 4
for (let i = 0; i < allTitles.length; i++) {
  console.log(allTitles[i])
}

allTitles.forEach(title => console.log(title))
const allTitles = document.querySelectorAll('.title') // chọn theo class cũng tương tự
```

### Thêm thuộc tính

Thuộc tính được thêm vào thẻ mở của HTML để cung cấp thông tin bổ sung về phần tử. Các thuộc tính HTML phổ biến: id, class, src, style, href, disabled, title, alt. Hãy thêm id và class cho tiêu đề thứ tư.

```js
const titles = document.querySelectorAll('h1')
titles[3].className = 'title'
titles[3].id = 'fourth-title'
```

#### Thêm thuộc tính bằng setAttribute

Phương thức **_setAttribute()_** đặt bất kỳ thuộc tính html nào. Nhận hai tham số: loại thuộc tính và tên thuộc tính.
Thêm class và id cho tiêu đề thứ tư.

```js
const titles = document.querySelectorAll('h1')
titles[3].setAttribute('class', 'title')
titles[3].setAttribute('id', 'fourth-title')
```

#### Thêm thuộc tính không dùng setAttribute

Có thể dùng cách gán thuộc tính thông thường nhưng không áp dụng cho tất cả phần tử. Một số thuộc tính là thuộc tính đối tượng DOM và có thể gán trực tiếp. Ví dụ id và class

```js
//cách khác để gán thuộc tính
titles[3].className = 'title'
titles[3].id = 'fourth-title'
```

#### Thêm class bằng classList

Phương thức classList là cách tốt để thêm class bổ sung. Nó không ghi đè class gốc nếu đã có mà thêm class mới cho phần tử.

```js
//cách khác để gán thuộc tính: thêm class, không ghi đè
titles[3].classList.add('title', 'header-title')
```

#### Xóa class bằng remove

Tương tự như thêm, có thể xóa class khỏi phần tử. Có thể xóa class cụ thể khỏi phần tử.

```js
//cách khác để gán thuộc tính: thêm class, không ghi đè
titles[3].classList.remove('title', 'header-title')
```

### Thêm văn bản vào phần tử HTML

HTML là khối xây dựng gồm thẻ mở, thẻ đóng và nội dung văn bản. Có thể thêm nội dung văn bản bằng thuộc tính _textContent_ hoặc \*innerHTML.

#### Thêm văn bản bằng textContent

Thuộc tính _textContent_ dùng để thêm văn bản vào phần tử HTML.

```js
const titles = document.querySelectorAll('h1')
titles[3].textContent = 'Fourth Title'
```

#### Thêm văn bản bằng innerHTML

Nhiều người nhầm lẫn giữa _textContent_ và _innerHTML_. _textContent_ dùng để thêm văn bản vào phần tử HTML, còn innerHTML có thể thêm văn bản hoặc phần tử HTML làm con.

##### Text Content

Gán thuộc tính *textContent* của đối tượng HTML cho một chuỗi văn bản

```js
const titles = document.querySelectorAll('h1')
titles[3].textContent = 'Fourth Title'
```

##### Inner HTML

Dùng thuộc tính innerHTML khi muốn thay thế hoặc thêm nội dung con mới cho phần tử cha.
Giá trị gán là chuỗi các phần tử HTML.

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <title>JavaScript for Everyone:DOM</title>
  </head>
  <body>
    <div class="wrapper">
        <h1>Asabeneh Yetayeh challenges in 2020</h1>
        <h2>30DaysOfJavaScript Challenge</h2>
        <ul></ul>
    </div>
    <script>
    const lists = `
    <li>30DaysOfPython Challenge Done</li>
            <li>30DaysOfJavaScript Challenge Ongoing</li>
            <li>30DaysOfReact Challenge Coming</li>
            <li>30DaysOfFullStack Challenge Coming</li>
            <li>30DaysOfDataAnalysis Challenge Coming</li>
            <li>30DaysOfReactNative Challenge Coming</li>
            <li>30DaysOfMachineLearning Challenge Coming</li>`
  const ul = document.querySelector('ul')
  ul.innerHTML = lists
    </script>
  </body>
</html>
```

Thuộc tính innerHTML cũng cho phép xóa tất cả các phần tử con của phần tử cha. Thay vì dùng removeChild(), nên dùng cách sau.

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <title>JavaScript for Everyone:DOM</title>
  </head>
  <body>
    <div class="wrapper">
        <h1>Asabeneh Yetayeh challenges in 2020</h1>
        <h2>30DaysOfJavaScript Challenge</h2>
        <ul>
            <li>30DaysOfPython Challenge Done</li>
            <li>30DaysOfJavaScript Challenge Ongoing</li>
            <li>30DaysOfReact Challenge Coming</li>
            <li>30DaysOfFullStack Challenge Coming</li>
            <li>30DaysOfDataAnalysis Challenge Coming</li>
            <li>30DaysOfReactNative Challenge Coming</li>
            <li>30DaysOfMachineLearning Challenge Coming</li>
        </ul>
    </div>
    <script>
  const ul = document.querySelector('ul')
  ul.innerHTML = ''
    </script>
  </body>
</html>
```

### Thêm style

#### Thêm màu chữ

Thêm style cho các tiêu đề. Nếu phần tử có chỉ số chẵn thì cho màu xanh, lẻ thì màu đỏ.

```js
const titles = document.querySelectorAll('h1')
titles.forEach((title, i) => {
  title.style.fontSize = '24px' // tất cả tiêu đề có font 24px
  if (i % 2 === 0) {
    title.style.color = 'green'
  } else {
    title.style.color = 'red'
  }
})
```

#### Thêm màu nền

Thêm style cho các tiêu đề. Nếu phần tử có chỉ số chẵn thì cho màu nền xanh, lẻ thì màu nền đỏ.

```js
const titles = document.querySelectorAll('h1')
titles.forEach((title, i) => {
  title.style.fontSize = '24px' // tất cả tiêu đề có font 24px
  if (i % 2 === 0) {
    title.style.backgroundColor = 'green'
  } else {
    title.style.backgroundColor = 'red'
  }
})
```

#### Thêm kích thước font

Thêm style cho các tiêu đề. Nếu phần tử có chỉ số chẵn thì font 20px, lẻ thì 30px

```js
const titles = document.querySelectorAll('h1')
titles.forEach((title, i) => {
  title.style.fontSize = '24px' // tất cả tiêu đề có font 24px
  if (i % 2 === 0) {
    title.style.fontSize = '20px'
  } else {
    title.style.fontSize = '30px'
  }
})
```

Như bạn thấy, các thuộc tính css khi dùng trong JavaScript sẽ ở dạng camelCase. Ví dụ: background-color thành backgroundColor, font-size thành fontSize, font-family thành fontFamily, margin-bottom thành marginBottom.

---

🌕 Bây giờ, bạn đã sẵn sàng với siêu năng lực, bạn đã hoàn thành phần quan trọng nhất và thử thách nhất của thử thách cũng như JavaScript nói chung. Bạn đã học DOM và có khả năng xây dựng và phát triển ứng dụng. Hãy làm một số bài tập để luyện tập.

## Bài tập

### Bài tập: Cấp độ 1

1. Tạo file index.html và đặt bốn phần tử p như trên: Lấy đoạn văn đầu tiên bằng **_document.querySelector(tagname)_** và tên thẻ
2. Lấy từng đoạn văn bằng **_document.querySelector('#id')_** và id của chúng
3. Lấy tất cả p thành nodeList bằng **_document.querySelectorAll(tagname)_** và tên thẻ
4. Lặp qua nodeList và lấy nội dung văn bản của từng đoạn văn
5. Đặt nội dung văn bản cho đoạn văn thứ tư là **_Fourth Paragraph_**
6. Đặt id và class cho tất cả các đoạn văn bằng các cách khác nhau

### Bài tập: Cấp độ 2

1. Thay đổi style của từng đoạn văn bằng JavaScript (ví dụ: màu, nền, viền, font-size, font-family)
2. Chọn tất cả đoạn văn và lặp qua từng phần tử, cho đoạn đầu và thứ ba màu xanh, đoạn thứ hai và thứ tư màu đỏ
3. Đặt nội dung văn bản, id và class cho từng đoạn văn

### Bài tập: Cấp độ 3

#### DOM: Mini project 1

1. Phát triển ứng dụng sau, dùng các phần tử HTML dưới đây để bắt đầu. Bạn sẽ tìm thấy mã này trong thư mục starter. Áp dụng tất cả style và chức năng chỉ bằng JavaScript.

   - Màu năm thay đổi mỗi 1 giây
   - Màu nền ngày giờ thay đổi mỗi giây
   - Challenge đã hoàn thành có nền xanh
   - Challenge đang diễn ra có nền vàng
   - Challenge sắp tới có nền đỏ

```html
<!-- index.html -->
<!DOCTYPE html>
<html lang="en">
  <head>
    <title>JavaScript for Everyone:DOM</title>
  </head>
  <body>
    <div class="wrapper">
        <h1>Asabeneh Yetayeh challenges in 2020</h1>
        <h2>30DaysOfJavaScript Challenge</h2>
        <ul>
            <li>30DaysOfPython Challenge Done</li>
            <li>30DaysOfJavaScript Challenge Ongoing</li>
            <li>30DaysOfReact Challenge Coming</li>
            <li>30DaysOfFullStack Challenge Coming</li>
            <li>30DaysOfDataAnalysis Challenge Coming</li>
            <li>30DaysOfReactNative Challenge Coming</li>
            <li>30DaysOfMachineLearning Challenge Coming</li>
        </ul>
    </div>
  </body>
</html>
```

![Project 1](../images/projects/dom_min_project_challenge_info_day_1.1.gif)

![Project 2](../images/projects/dom_min_project_challenge_info_day_1.1.png)

🎉 CHÚC MỪNG BẠN ! 🎉

[<< Ngày 20](../20_Day_Writing_clean_codes/20_day_writing_clean_codes.md) | [Ngày 22 >>](../22_Day_Manipulating_DOM_object/22_day_manipulating_DOM_object.md)
