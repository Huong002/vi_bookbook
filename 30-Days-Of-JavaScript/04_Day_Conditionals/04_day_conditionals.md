<div align="center">
  <h1> 30 Ngày JavaScript: Câu lệnh điều kiện</h1>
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

[<< Ngày 3](../03_Day_Booleans_operators_date/03_booleans_operators_date.md) | [Ngày 5 >>](../05_Day_Arrays/05_day_arrays.md)

![Thirty Days Of JavaScript](../images/banners/day_1_4.png)

- [📔 Ngày 4](#-ngày-4)
  - [Câu lệnh điều kiện](#câu-lệnh-điều-kiện)
    - [If](#if)
    - [If Else](#if-else)
    - [If  Else if Else](#if--else-if-else)
    - [Switch](#switch)
    - [Toán tử ba ngôi](#toán-tử-ba-ngôi)
  - [💻 Bài tập](#-bài-tập)
    - [Bài tập: Cấp độ 1](#bài-tập-cấp-độ-1)
    - [Bài tập: Cấp độ 2](#bài-tập-cấp-độ-2)
    - [Bài tập: Cấp độ 3](#bài-tập-cấp-độ-3)

# 📔 Ngày 4

## Câu lệnh điều kiện

Câu lệnh điều kiện được sử dụng để đưa ra quyết định dựa trên các điều kiện khác nhau.
Mặc định, các câu lệnh trong JavaScript được thực thi tuần tự từ trên xuống dưới. Nếu logic xử lý yêu cầu, luồng thực thi tuần tự có thể được thay đổi theo hai cách:

- Thực thi có điều kiện: một khối lệnh sẽ được thực thi nếu một biểu thức nhất định là đúng
- Thực thi lặp lại: một khối lệnh sẽ được thực thi lặp lại miễn là một biểu thức nhất định là đúng. Trong phần này, chúng ta sẽ tìm hiểu về các câu lệnh _if_, _else_, _else if_. Các toán tử so sánh và logic đã học ở các phần trước sẽ rất hữu ích ở đây.

Điều kiện có thể được triển khai bằng các cách sau:

- if
- if else
- if else if else
- switch
- toán tử ba ngôi

### If

Trong JavaScript và các ngôn ngữ lập trình khác, từ khóa _if_ được dùng để kiểm tra điều kiện đúng và thực thi khối mã. Để tạo một điều kiện if, chúng ta cần từ khóa _if_, điều kiện trong dấu ngoặc đơn và khối mã trong dấu ngoặc nhọn({}).

```js
// cú pháp
if (condition) {
  //phần mã này chạy nếu điều kiện đúng
}
```

**Ví dụ:**

```js
let num = 3
if (num > 0) {
  console.log(`${num} là số dương`)
}
//  3 là số dương
```

Như bạn thấy ở ví dụ trên, 3 lớn hơn 0 nên là số dương. Điều kiện đúng và khối mã được thực thi. Tuy nhiên, nếu điều kiện sai, chúng ta sẽ không thấy kết quả nào.

```js
let isRaining = true
if (isRaining) {
  console.log('Nhớ mang áo mưa nhé.')
}
```

 Tương tự với ví dụ thứ hai, nếu isRaining là false thì khối if sẽ không được thực thi và không có kết quả nào. Để thấy kết quả khi điều kiện sai, chúng ta cần thêm một khối nữa, đó là _else_.

### If Else

Nếu điều kiện đúng thì khối đầu tiên sẽ được thực thi, nếu không thì khối else sẽ được thực thi.

```js
// cú pháp
if (condition) {
  // phần mã này chạy nếu điều kiện đúng
} else {
  // phần mã này chạy nếu điều kiện sai
}
```

```js
let num = 3
if (num > 0) {
  console.log(`${num} là số dương`)
} else {
  console.log(`${num} là số âm`)
}
//  3 là số dương

num = -3
if (num > 0) {
  console.log(`${num} là số dương`)
} else {
  console.log(`${num} là số âm`)
}
//  -3 là số âm
```

```js
let isRaining = true
if (isRaining) {
  console.log('Bạn cần áo mưa.')
} else {
  console.log('Không cần áo mưa.')
}
// Bạn cần áo mưa.

isRaining = false
if (isRaining) {
  console.log('Bạn cần áo mưa.')
} else {
  console.log('Không cần áo mưa.')
}
// Không cần áo mưa.
```

Điều kiện cuối cùng là sai, do đó khối else được thực thi. Nếu có nhiều hơn hai điều kiện thì sao? Khi đó chúng ta sẽ dùng *else if*.

### If  Else if Else

Trong cuộc sống hàng ngày, chúng ta đưa ra quyết định dựa trên nhiều điều kiện. Lập trình cũng vậy, đầy rẫy các điều kiện. Chúng ta dùng *else if* khi có nhiều điều kiện.

```js
// cú pháp
if (condition) {
     // mã
} else if (condition) {
   // mã
} else {
    //  mã

}
```

**Ví dụ:**

```js
let a = 0
if (a > 0) {
  console.log(`${a} là số dương`)
} else if (a < 0) {
  console.log(`${a} là số âm`)
} else if (a == 0) {
  console.log(`${a} là số không`)
} else {
  console.log(`${a} không phải là số`)
}
```

```js
// if else if else
let weather = 'sunny'
if (weather === 'rainy') {
  console.log('Bạn cần áo mưa.')
} else if (weather === 'cloudy') {
  console.log('Có thể lạnh, bạn cần áo khoác.')
} else if (weather === 'sunny') {
  console.log('Ra ngoài thoải mái nhé.')
} else {
  console.log('Không cần áo mưa.')
}
```

### Switch

Switch là một lựa chọn thay thế cho **if else if else else**.
Câu lệnh switch bắt đầu với từ khóa *switch* theo sau là dấu ngoặc đơn và khối mã. Bên trong khối mã sẽ có các case khác nhau. Khối case sẽ chạy nếu giá trị trong ngoặc đơn của switch trùng với giá trị của case. Lệnh break dùng để kết thúc thực thi, tránh chạy tiếp các case sau khi điều kiện đã thỏa mãn. Khối default sẽ chạy nếu không có case nào thỏa mãn.

```js
switch(caseValue){
  case 1:
    // mã
    break
  case 2:
   // mã
   break
  case 3:
   // mã
   break
  default:
   // mã
}
```

```js
let weather = 'cloudy'
switch (weather) {
  case 'rainy':
    console.log('Bạn cần áo mưa.')
    break
  case 'cloudy':
    console.log('Có thể lạnh, bạn cần áo khoác.')
    break
  case 'sunny':
    console.log('Ra ngoài thoải mái nhé.')
    break
  default:
    console.log('Không cần áo mưa.')
}

// Switch Thêm ví dụ
let dayUserInput = prompt('Hôm nay là thứ mấy ?')
let day = dayUserInput.toLowerCase()

switch (day) {
  case 'monday':
    console.log('Hôm nay là Thứ Hai')
    break
  case 'tuesday':
    console.log('Hôm nay là Thứ Ba')
    break
  case 'wednesday':
    console.log('Hôm nay là Thứ Tư')
    break
  case 'thursday':
    console.log('Hôm nay là Thứ Năm')
    break
  case 'friday':
    console.log('Hôm nay là Thứ Sáu')
    break
  case 'saturday':
    console.log('Hôm nay là Thứ Bảy')
    break
  case 'sunday':
    console.log('Hôm nay là Chủ Nhật')
    break
  default:
    console.log('Không phải ngày trong tuần.')
}

```

// Ví dụ sử dụng điều kiện trong các case

```js
let num = prompt('Nhập số');
switch (true) {
  case num > 0:
    console.log('Số là số dương');
    break;
  case num == 0:
    console.log('Số là số không');
    break;
  case num < 0:
    console.log('Số là số âm');
    break;
  default:
    console.log('Giá trị nhập vào không phải là số');
}
```

### Toán tử ba ngôi

Một cách khác để viết điều kiện là sử dụng toán tử ba ngôi. Chúng ta đã đề cập ở các phần khác, nhưng cũng nên nhắc lại ở đây.

```js
let isRaining = true
isRaining
  ? console.log('Bạn cần áo mưa.')
  : console.log('Không cần áo mưa.')
```

🌕  Bạn thật tuyệt vời và có tiềm năng phi thường. Bạn vừa hoàn thành thử thách ngày 4 và đã tiến thêm bốn bước trên con đường vĩ đại. Hãy luyện tập thêm các bài tập cho trí não và cơ bắp nhé.  

## 💻 Bài tập

### Bài tập: Cấp độ 1

1. Nhận đầu vào từ người dùng bằng prompt(“Nhập tuổi của bạn:”). Nếu người dùng từ 18 tuổi trở lên, phản hồi: 'Bạn đủ tuổi lái xe' còn nếu chưa đủ 18 tuổi thì phản hồi số năm còn lại để đủ tuổi lái xe.

   ```sh
   Nhập tuổi của bạn: 30
   Bạn đủ tuổi lái xe.

   Nhập tuổi của bạn:15
   Bạn còn 3 năm nữa mới được lái xe.
   ```

1. So sánh giá trị của myAge và yourAge bằng if … else. Dựa vào kết quả so sánh, in ra ai lớn tuổi hơn (tôi hay bạn). Dùng prompt(“Nhập tuổi của bạn:”) để lấy đầu vào.

   ```sh
   Nhập tuổi của bạn: 30
   Bạn lớn hơn tôi 5 tuổi.
   ```

1. Nếu a lớn hơn b trả về 'a lớn hơn b' ngược lại 'a nhỏ hơn b'. Thử triển khai bằng hai cách

    - dùng if else
    - toán tử ba ngôi.

    ```js
      let a = 4
      let b = 3
    ```

    ```sh
      4 lớn hơn 3
    ```

1. Số chẵn chia hết cho 2 và dư là 0. Làm sao kiểm tra một số có phải là số chẵn bằng JavaScript?

    ```sh
    Nhập một số: 2
    2 là số chẵn

    Nhập một số: 9
    9 là số lẻ.
    ```

### Bài tập: Cấp độ 2

1. Viết mã cho điểm số học sinh theo thang điểm:
   - 80-100, A
   - 70-89, B
   - 60-69, C
   - 50-59, D
   - 0-49, F
1. Kiểm tra xem mùa hiện tại là Thu, Đông, Xuân hay Hè.
   Nếu đầu vào là :
   - Tháng 9, 10 hoặc 11, mùa là Thu.
   - Tháng 12, 1 hoặc 2, mùa là Đông.
   - Tháng 3, 4 hoặc 5, mùa là Xuân
   - Tháng 6, 7 hoặc 8, mùa là Hè
1. Kiểm tra xem một ngày là cuối tuần hay ngày làm việc. Script nhận đầu vào là ngày.

```sh
    Hôm nay là ngày gì? Thứ Bảy
    Thứ Bảy là ngày cuối tuần.

    Hôm nay là ngày gì? thứ bảy
    Thứ Bảy là ngày cuối tuần.

    Hôm nay là ngày gì? Thứ Sáu
    Thứ Sáu là ngày làm việc.

    Hôm nay là ngày gì? thứ sáu
    Thứ Sáu là ngày làm việc.
  ```

### Bài tập: Cấp độ 3

1. Viết chương trình cho biết số ngày trong một tháng.

  ```sh
    Nhập tháng: Tháng Một
    Tháng Một có 31 ngày.

    Nhập tháng: THÁNG MỘT
    Tháng Một có 31 ngày

    Nhập tháng: Tháng Hai
    Tháng Hai có 28 ngày.

    Nhập tháng: THÁNG HAI
    Tháng Hai có 28 ngày.
  ```

1. Viết chương trình cho biết số ngày trong một tháng, có xét năm nhuận.


🎉 XIN CHÚC MỪNG ! 🎉

[<< Ngày 3](../03_Day_Booleans_operators_date/03_booleans_operators_date.md) | [Ngày 5 >>](../05_Day_Arrays/05_day_arrays.md)




