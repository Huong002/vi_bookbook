<div align="center">
  <h1> 30 Ngày JavaScript: Lắng Nghe Sự Kiện (Event Listeners)</h1>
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

[<< Ngày 22](../22_Day_Manipulating_DOM_object/22_day_manipulating_DOM_object.md) | [Ngày 24 >>](../24_Day_Project_solar_system/24_day_project_solar_system.md)

![Thirty Days Of JavaScript](../images/banners/day_1_23.png)

- [Ngày 22](#ngày-22)
  - [DOM(Mô hình Đối tượng Tài liệu)-Ngày 3](#dommô-hình-đối-tượng-tài-liệu-ngày-3)
    - [Lắng nghe sự kiện (Event Listeners)](#lắng-nghe-sự-kiện-event-listeners)
      - [Click](#click)
      - [Double Click](#double-click)
      - [Mouse enter](#mouse-enter)
    - [Lấy giá trị từ phần tử input](#lấy-giá-trị-từ-phần-tử-input)
    - [Giá trị input](#giá-trị-input)
      - [Sự kiện input và change](#sự-kiện-input-và-change)
      - [Sự kiện blur](#sự-kiện-blur)
      - [keypress, keydown và keyup](#keypress-keydown-và-keyup)
  - [Bài tập](#bài-tập)
    - [Bài tập: Cấp độ 1](#bài-tập-cấp-độ-1)

# Ngày 22

## DOM(Mô hình Đối tượng Tài liệu)-Ngày 3

### Lắng nghe sự kiện (Event Listeners)

Các sự kiện HTML phổ biến: onclick, onchange, onmouseover, onmouseout, onkeydown, onkeyup, onload.
Chúng ta có thể thêm phương thức lắng nghe sự kiện vào bất kỳ đối tượng DOM nào. Chúng ta sử dụng phương thức **_addEventListener()_** để lắng nghe các loại sự kiện khác nhau trên các phần tử HTML. Phương thức _addEventListener()_ nhận hai tham số, một loại sự kiện và một hàm callback.

```js
selectedElement.addEventListener('eventlistner', function(e) {
  // hoạt động bạn muốn thực hiện sau sự kiện sẽ nằm ở đây
})
// hoặc

selectedElement.addEventListener('eventlistner', e => {
  // hoạt động bạn muốn thực hiện sau sự kiện sẽ nằm ở đây
})
```

#### Click

Để gắn một bộ lắng nghe sự kiện vào một phần tử, đầu tiên chúng ta chọn phần tử rồi gắn phương thức addEventListener. Bộ lắng nghe sự kiện nhận loại sự kiện và hàm callback làm tham số.

Ví dụ sau là sự kiện click.

**Ví dụ: click**

```html
<!DOCTYPE html>
<html>
  <head>
    <title>Mô hình Đối tượng Tài liệu</title>
  </head>

  <body>
    <button>Click Me</button>

    <script>
      const button = document.querySelector('button')
      button.addEventListener('click', e => {
        console.log('e trả về đối tượng sự kiện:', e)
        console.log('e.target trả về phần tử được chọn: ', e.target)
        console.log(
          'e.target.textContent trả về nội dung của phần tử được chọn: ',
          e.target.textContent
        )
      })
    </script>
  </body>
</html>
```

Sự kiện cũng có thể được gắn trực tiếp vào phần tử HTML dưới dạng script nội tuyến.

**Ví dụ: onclick**

```html
<!DOCTYPE html>
<html>
  <head>
    <title>Mô hình Đối tượng Tài liệu</title>
  </head>

  <body>
    <button onclick="clickMe()">Click Me</button>
    <script>
      const clickMe = () => {
        alert('Chúng ta có thể gắn sự kiện lên phần tử HTML')
      }
    </script>
  </body>
</html>
```

#### Double Click

Để gắn một bộ lắng nghe sự kiện vào một phần tử, đầu tiên chúng ta chọn phần tử rồi gắn phương thức addEventListener. Bộ lắng nghe sự kiện nhận loại sự kiện và hàm callback làm tham số.

Ví dụ sau là sự kiện double click.
**Ví dụ: dblclick**

```html
<!DOCTYPE html>
<html>
  <head>
    <title>Mô hình Đối tượng Tài liệu</title>
  </head>

  <body>
    <button>Click Me</button>
    <script>
      const button = document.querySelector('button')
      button.addEventListener('dblclick', e => {
        console.log('e trả về đối tượng sự kiện:', e)
        console.log('e.target trả về phần tử được chọn: ', e.target)
        console.log(
          'e.target.textContent trả về nội dung của phần tử được chọn: ',
          e.target.textContent
        )
      })
    </script>
  </body>
</html>
```

#### Mouse enter

Để gắn một bộ lắng nghe sự kiện vào một phần tử, đầu tiên chúng ta chọn phần tử rồi gắn phương thức addEventListener. Bộ lắng nghe sự kiện nhận loại sự kiện và hàm callback làm tham số.

Ví dụ sau là sự kiện mouseenter.

**Ví dụ: mouseenter**

```html
<!DOCTYPE html>
<html>
  <head>
    <title>Mô hình Đối tượng Tài liệu</title>
  </head>

  <body>
    <button>Click Me</button>
    <script>
      const button = document.querySelector('button')
      button.addEventListener('mouseenter', e => {
        console.log('e trả về đối tượng sự kiện:', e)
        console.log('e.target trả về phần tử được chọn: ', e.target)
        console.log(
          'e.target.textContent trả về nội dung của phần tử được chọn: ',
          e.target.textContent
        )
      })
    </script>
  </body>
</html>
```

Đến đây bạn đã quen với phương thức addEventListener và cách gắn bộ lắng nghe sự kiện. Có rất nhiều loại sự kiện khác nhau. Nhưng trong thử thách này chúng ta sẽ tập trung vào các sự kiện quan trọng phổ biến nhất.
Danh sách các sự kiện:

- click - khi phần tử được nhấn
- dblclick - khi phần tử được nhấn đúp
- mouseenter - khi con trỏ chuột đi vào phần tử
- mouseleave - khi con trỏ chuột rời khỏi phần tử
- mousemove - khi con trỏ chuột di chuyển trên phần tử
- mouseover - khi con trỏ chuột di chuyển trên phần tử
- mouseout - khi con trỏ chuột ra khỏi phần tử
- input - khi giá trị được nhập vào trường input
- change - khi giá trị thay đổi trên trường input
- blur - khi phần tử không còn được focus
- keydown - khi một phím được nhấn xuống
- keyup - khi một phím được nhả ra
- keypress - khi chúng ta nhấn bất kỳ phím nào
- onload - khi trình duyệt tải xong trang

Hãy thử các loại sự kiện trên bằng cách thay thế loại sự kiện trong đoạn mã ví dụ trên.

### Lấy giá trị từ phần tử input

Chúng ta thường điền vào các biểu mẫu và các biểu mẫu nhận dữ liệu. Các trường biểu mẫu được tạo bằng phần tử input của HTML. Hãy xây dựng một ứng dụng nhỏ cho phép chúng ta tính chỉ số khối cơ thể (BMI) của một người bằng hai trường input, một nút và một thẻ p.

### Giá trị input

```html
<!DOCTYPE html>
<html>
  <head>
    <title>Mô hình Đối tượng Tài liệu: 30 Ngày JavaScript</title>
  </head>

  <body>
    <h1>Máy tính chỉ số khối cơ thể (BMI)</h1>

    <input type="text" id="mass" placeholder="Khối lượng (kg)" />
    <input type="text" id="height" placeholder="Chiều cao (m)" />
    <button>Tính BMI</button>

    <script>
      const mass = document.querySelector('#mass')
      const height = document.querySelector('#height')
      const button = document.querySelector('button')

      let bmi
      button.addEventListener('click', () => {
        bmi = mass.value / height.value ** 2
        alert(`Chỉ số BMI của bạn là ${bmi.toFixed(2)}`)
        console.log(bmi)
      })
    </script>
  </body>
</html>
```

#### Sự kiện input và change

Trong ví dụ trên, chúng ta đã lấy giá trị từ hai trường input bằng cách nhấn nút. Nếu muốn lấy giá trị mà không cần nhấn nút thì sao? Chúng ta có thể sử dụng sự kiện _change_ hoặc _input_ để lấy dữ liệu ngay khi trường input được focus. Hãy xem cách xử lý.

```html
<!DOCTYPE html>
<html>
  <head>
    <title>Mô hình Đối tượng Tài liệu: 30 Ngày JavaScript</title>
  </head>

  <body>
    <h1>Liên kết dữ liệu bằng sự kiện input hoặc change</h1>

    <input type="text" placeholder="Hãy nói gì đó" />
    <p></p>

    <script>
      const input = document.querySelector('input')
      const p = document.querySelector('p')

      input.addEventListener('input', e => {
        p.textContent = e.target.value
      })
    </script>
  </body>
</html>
```

#### Sự kiện blur

Ngược lại với _input_ hoặc _change_, sự kiện _blur_ xảy ra khi trường input không còn được focus.

```js
<!DOCTYPE html>
<html>

<head>
    <title>Mô hình Đối tượng Tài liệu: 30 Ngày JavaScript</title>
</head>

<body>
    <h1>Phản hồi bằng sự kiện blur</h1>

    <input type="text" id="mass" placeholder="Hãy nói gì đó" />
    <p></p>

    <script>
        const input = document.querySelector('input')
        const p = document.querySelector('p')

        input.addEventListener('blur', (e) => {
            p.textContent = 'Trường này là bắt buộc'
            p.style.color = 'red'

        })
    </script>
</body>

</html>
```

#### keypress, keydown và keyup

Chúng ta có thể truy cập tất cả các mã phím của bàn phím bằng các loại sự kiện khác nhau. Hãy sử dụng keypress để lấy keyCode của từng phím.

```html
<!DOCTYPE html>
<html>
  <head>
    <title>Mô hình Đối tượng Tài liệu: 30 Ngày JavaScript</title>
  </head>

  <body>
    <h1>Sự kiện phím: Nhấn bất kỳ phím nào</h1>

    <script>
      document.body.addEventListener('keypress', e => {
        alert(e.keyCode)
      })
    </script>
  </body>
</html>
```

---

🌕 Bạn thật đặc biệt, bạn đang tiến bộ mỗi ngày. Giờ đây, bạn đã biết cách xử lý mọi loại sự kiện DOM. Bạn chỉ còn bảy ngày nữa để chạm tới sự vĩ đại. Hãy làm một số bài tập để rèn luyện trí não và cơ bắp.

## Bài tập

### Bài tập: Cấp độ 1

1. Tạo dãy số và đánh dấu số chẵn, lẻ và số nguyên tố với ba màu khác nhau. Xem hình bên dưới.

![Number Generator](./../images/projects/dom_min_project_number_generator_day_3.1.gif)

1. Tạo mã phím bàn phím bằng bộ lắng nghe sự kiện. Xem hình bên dưới.

![Keyboard key](./../images/projects/dom_min_project_keycode_day_3.2.gif)

🎉 CHÚC MỪNG BẠN ! 🎉

[<< Ngày 22](../22_Day_Manipulating_DOM_object/22_day_manipulating_DOM_object.md) | [Ngày 24 >>](../24_Day_Project_solar_system/24_day_project_solar_system.md)

