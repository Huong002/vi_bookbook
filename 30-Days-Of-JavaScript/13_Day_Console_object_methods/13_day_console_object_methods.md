<div align="center">
  <h1> 30 Days Of JavaScript: Console Object Methods (Các phương thức đối tượng Console)</h1>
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

[<< Ngày 12](../12_Day_Regular_expressions/12_day_regular_expressions.md) | [Ngày 14>>](../14_Day_Error_handling/14_day_error_handling.md)

![Thirty Days Of JavaScript](../images/banners/day_1_13.png)

- [Ngày 13](#ngày-13)
  - [Các phương thức đối tượng Console](#các-phương-thức-đối-tượng-console)
    - [console.log()](#consolelog)
    - [console.warn()](#consolewarn)
    - [console.error()](#consoleerror)
    - [console.table()](#consoletable)
    - [console.time()](#consoletime)
    - [console.info()](#consoleinfo)
    - [console.assert()](#consoleassert)
    - [console.group()](#consolegroup)
    - [console.count()](#consolecount)
    - [console.clear()](#consoleclear)
  - [Bài tập](#bài-tập)
    - [Bài tập:Level 1](#bài-tậplevel-1)
    - [Bài tập:Level 2](#bài-tậplevel-2)
    - [Bài tập:Level 3](#bài-tậplevel-3)

# Ngày 13

## Các phương thức đối tượng Console

Trong phần này, chúng ta sẽ tìm hiểu về console và các phương thức của đối tượng console. Người mới bắt đầu thường không biết nên dùng cái nào: console.log(), document.write() hay document.getElementById.

Chúng ta sử dụng các phương thức của đối tượng console để hiển thị kết quả trên trình duyệt console và sử dụng document.write để hiển thị kết quả trên tài liệu trình duyệt (view port). Cả hai phương thức này chỉ dùng cho mục đích kiểm thử và debug. Phương thức console là công cụ kiểm thử và debug phổ biến nhất trên trình duyệt. Chúng ta sử dụng document.getElementById() khi muốn tương tác với DOM bằng JavaScript. Phần DOM sẽ được đề cập ở phần khác.

Ngoài phương thức nổi tiếng console.log(), console còn cung cấp nhiều phương thức khác.

### console.log()

Chúng ta dùng console.log() để hiển thị kết quả trên trình duyệt console. Có thể thay thế giá trị và cũng có thể định dạng (style) kết quả log bằng %c.

- Hiển thị kết quả trên trình duyệt console

```js
console.log('30 Days of JavaScript')
```

```sh
30 Days of JavaScript
```

- Thay thế giá trị (Substitution)

```js
console.log('%d %s of JavaScript', 30, 'Days')
```

```sh
30 Days of JavaScript
```

- CSS

Chúng ta có thể định dạng thông điệp log bằng css. Sao chép đoạn mã sau và dán vào trình duyệt console để xem kết quả.

```js
console.log('%c30 Days Of JavaScript', 'color:green') // log output là màu xanh lá
console.log(
  '%c30 Days%c %cOf%c %cJavaScript%c',
  'color:green',
  '',
  'color:red',
  '',
  'color:yellow'
) // log output gồm chữ màu xanh lá, đỏ và vàng
```

### console.warn()

Chúng ta dùng console.warn() để cảnh báo trên trình duyệt. Ví dụ để thông báo hoặc cảnh báo về việc một phiên bản package bị loại bỏ hoặc thực hành không tốt. Sao chép đoạn mã sau và dán vào trình duyệt console để xem thông báo cảnh báo.

```js
console.warn('This is a warning')
console.warn(
  'You are using React. Do not touch the DOM. Virtual DOM will take care of handling the DOM!'
)
console.warn('Warning is different from error')
```

### console.error()

Phương thức console.error() hiển thị thông báo lỗi.

```js
console.error('This is an error message')
console.error('We all make mistakes')
```

### console.table()

Phương thức console.table() hiển thị dữ liệu dưới dạng bảng trên console. Hiển thị dữ liệu dạng bảng. console.table() nhận một tham số bắt buộc là data (dữ liệu), phải là một mảng hoặc một đối tượng, và một tham số tùy chọn columns (cột).

Đầu tiên hãy thử với một mảng đơn giản. Đoạn mã dưới đây hiển thị bảng với hai cột: cột index (chỉ số) và cột value (giá trị) hiển thị tên.

```js
const names = ['Asabeneh', 'Brook', 'David', 'John']
console.table(names)
```

Hãy kiểm tra kết quả với một đối tượng. Điều này tạo bảng với hai cột: cột index chứa các key (khóa) và cột value chứa các giá trị của đối tượng.

```js
const user = {
  name: 'Asabeneh',
  title: 'Programmer',
  country: 'Finland',
  city: 'Helsinki',
  age: 250
}
console.table(user)
```

Kiểm tra các ví dụ còn lại bằng cách sao chép và dán vào trình duyệt console.

```js
const countries = [
  ['Finland', 'Helsinki'],
  ['Sweden', 'Stockholm'],
  ['Norway', 'Oslo']
]
console.table(countries)
```

```js
const users = [
  {
    name: 'Asabeneh',
    title: 'Programmer',
    country: 'Finland',
    city: 'Helsinki',
    age: 250
  },
  {
    name: 'Eyob',
    title: 'Teacher',
    country: 'Sweden',
    city: 'London',
    age: 25
  },
  {
    name: 'Asab',
    title: 'Instructor',
    country: 'Norway',
    city: 'Oslo',
    age: 22
  },
  {
    name: 'Matias',
    title: 'Developer',
    country: 'Denmark',
    city: 'Copenhagen',
    age: 28
  }
]
console.table(users)
```

### console.time()

Bắt đầu một bộ đếm thời gian để kiểm tra một thao tác mất bao lâu. Bạn đặt tên duy nhất cho mỗi bộ đếm, và có thể có tối đa 10.000 bộ đếm trên một trang. Khi gọi console.timeEnd() với cùng tên, trình duyệt sẽ xuất thời gian (tính bằng mili giây) đã trôi qua kể từ khi bộ đếm bắt đầu.

```js
const countries = [
  ['Finland', 'Helsinki'],
  ['Sweden', 'Stockholm'],
  ['Norway', 'Oslo']
]

console.time('Regular for loop')
for (let i = 0; i < countries.length; i++) {
  console.log(countries[i][0], countries[i][1])
}
console.timeEnd('Regular for loop')

console.time('for of loop')
for (const [name, city] of countries) {
  console.log(name, city)
}
console.timeEnd('for of loop')

console.time('forEach loop')
countries.forEach(([name, city]) => {
  console.log(name, city)
})
console.timeEnd('forEach loop')
```

```sh
Finland Helsinki
Sweden Stockholm
Norway Oslo
Regular for loop: 0.34716796875ms
Finland Helsinki
Sweden Stockholm
Norway Oslo
for of loop: 0.26806640625ms
Finland Helsinki
Sweden Stockholm
Norway Oslo
forEach loop: 0.358154296875ms
```

Theo kết quả trên, vòng lặp for thông thường chậm hơn for of hoặc forEach.

### console.info()

Hiển thị thông báo thông tin trên trình duyệt console.

```js
console.info('30 Days Of JavaScript challenge is trending on Github')
console.info('30 Days Of fullStack challenge might be released')
console.info('30 Days Of HTML and CSS challenge might be released')
```

### console.assert()

Phương thức console.assert() ghi thông báo lỗi lên console nếu biểu thức kiểm tra là sai. Nếu biểu thức đúng, không có gì xảy ra. Tham số đầu tiên là một biểu thức kiểm tra. Nếu biểu thức này sai, sẽ hiển thị thông báo lỗi Assertion failed.

```js
console.assert(4 > 3, '4 is greater than 3') // không có kết quả
console.assert(3 > 4, '3 is not greater than 4') // Assertion failed: 3 is not greater than 4

for (let i = 0; i <= 10; i += 1) {
  let errorMessage = `${i} is not even`
  console.log('the # is ' + i)
  console.assert(i % 2 === 0, { number: i, errorMessage: errorMessage })
}
```

### console.group()

console.group() giúp nhóm các log lại với nhau. Sao chép đoạn mã sau và dán vào trình duyệt console để xem các nhóm.

```js
const names = ['Asabeneh', 'Brook', 'David', 'John']
const countries = [
  ['Finland', 'Helsinki'],
  ['Sweden', 'Stockholm'],
  ['Norway', 'Oslo']
]
const user = {
  name: 'Asabeneh',
  title: 'Programmer',
  country: 'Finland',
  city: 'Helsinki',
  age: 250
}
const users = [
  {
    name: 'Asabeneh',
    title: 'Programmer',
    country: 'Finland',
    city: 'Helsinki',
    age: 250
  },
  {
    name: 'Eyob',
    title: 'Teacher',
    country: 'Sweden',
    city: 'London',
    age: 25
  },
  {
    name: 'Asab',
    title: 'Instructor',
    country: 'Norway',
    city: 'Oslo',
    age: 22
  },
  {
    name: 'Matias',
    title: 'Developer',
    country: 'Denmark',
    city: 'Copenhagen',
    age: 28
  }
]

console.group('Names')
console.log(names)
console.groupEnd()

console.group('Countries')
console.log(countries)
console.groupEnd()

console.group('Users')
console.log(user)
console.log(users)
console.groupEnd()
```

### console.count()

In ra số lần console.count() được gọi. Nhận một tham số label (nhãn) dạng chuỗi. Rất hữu ích để đếm số lần một hàm được gọi. Trong ví dụ sau, phương thức console.count() sẽ chạy ba lần.

```js
const func = () => {
  console.count('Function has been called')
}
func()
func()
func()
```

```sh
Function has been called: 1
Function has been called: 2
Function has been called: 3
```

### console.clear()

console.clear() làm sạch trình duyệt console.

🌕 Tiếp tục cố gắng nhé. Hãy kiên trì, bầu trời là giới hạn! Bạn vừa hoàn thành thử thách ngày 13 và đã tiến thêm 13 bước trên con đường vĩ đại. Bây giờ hãy làm một số bài tập để rèn luyện trí óc và cơ bắp.

## Bài tập

### Bài tập:Level 1

1.  Hiển thị mảng countries dưới dạng bảng
2.  Hiển thị đối tượng countries dưới dạng bảng
3.  Sử dụng console.group() để nhóm các log

### Bài tập:Level 2

1. 10 > 2 * 10 sử dụng console.assert()
2. Viết thông báo cảnh báo bằng console.warn()
3. Viết thông báo lỗi bằng console.error()

### Bài tập:Level 3

1. Kiểm tra sự khác biệt về tốc độ giữa các vòng lặp sau: while, for, for of, forEach

🎉 XIN CHÚC MỪNG ! 🎉

[<< Ngày 12](../12_Day_Regular_expressions/12_day_regular_expressions.md) | [Ngày 14>>](../14_Day_Error_handling/14_day_error_handling.md)

