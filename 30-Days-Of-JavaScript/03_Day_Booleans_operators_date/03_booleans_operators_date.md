<div align="center">
   <h1> 30 Ngày Học JavaScript: Kiểu Boolean, Toán Tử, Đối Tượng Date</h1>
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

[<< Ngày 2](../02_Day_Data_types/02_day_data_types.md) | [Ngày 4 >>](../04_Day_Conditionals/04_day_conditionals.md)

![Thirty Days Of JavaScript](../images/banners/day_1_3.png)

- [📔 Ngày 3](#-ngày-3)
   - [Kiểu Boolean](#kiểu-boolean)
      - [Giá trị Truthy](#giá-trị-truthy)
      - [Giá trị Falsy](#giá-trị-falsy)
   - [Undefined](#undefined)
   - [Null](#null)
   - [Toán tử](#toán-tử)
      - [Toán tử gán](#toán-tử-gán)
      - [Toán tử số học](#toán-tử-số-học)
      - [Toán tử so sánh](#toán-tử-so-sánh)
      - [Toán tử logic](#toán-tử-logic)
      - [Toán tử tăng](#toán-tử-tăng)
      - [Toán tử giảm](#toán-tử-giảm)
      - [Toán tử ba ngôi](#toán-tử-ba-ngôi)
      - [Thứ tự ưu tiên toán tử](#thứ-tự-ưu-tiên-toán-tử)
   - [Phương thức Window](#phương-thức-window)
      - [Phương thức alert()](#phương-thức-alert)
      - [Phương thức prompt()](#phương-thức-prompt)
      - [Phương thức confirm()](#phương-thức-confirm)
   - [Đối tượng Date](#đối-tượng-date)
      - [Tạo đối tượng thời gian](#tạo-đối-tượng-thời-gian)
      - [Lấy năm đầy đủ](#lấy-năm-đầy-đủ)
      - [Lấy tháng](#lấy-tháng)
      - [Lấy ngày](#lấy-ngày)
      - [Lấy thứ](#lấy-thứ)
      - [Lấy giờ](#lấy-giờ)
      - [Lấy phút](#lấy-phút)
      - [Lấy giây](#lấy-giây)
      - [Lấy thời gian](#lấy-thời-gian)
   - [💻 Bài tập Ngày 3](#-bài-tập-ngày-3)
      - [Bài tập: Cấp độ 1](#bài-tập-cấp-độ-1)
      - [Bài tập: Cấp độ 2](#bài-tập-cấp-độ-2)
      - [Bài tập: Cấp độ 3](#bài-tập-cấp-độ-3)

# 📔 Ngày 3

## Kiểu Boolean

Kiểu dữ liệu boolean đại diện cho một trong hai giá trị: _true_ hoặc _false_. Giá trị boolean là true hoặc false. Việc sử dụng kiểu dữ liệu này sẽ rõ ràng hơn khi bạn bắt đầu với toán tử so sánh. Bất kỳ phép so sánh nào cũng trả về giá trị boolean là true hoặc false.

**Ví dụ: Giá trị Boolean**

```js
let isLightOn = true
let isRaining = false
let isHungry = false
let isMarried = true
let truValue = 4 > 3    // true
let falseValue = 4 < 3  // false
```

Chúng ta đã thống nhất rằng giá trị boolean chỉ là true hoặc false.

### Giá trị Truthy

- Tất cả các số (dương và âm) đều là truthy trừ số 0
- Tất cả các chuỗi đều là truthy trừ chuỗi rỗng ('')
- Giá trị boolean true

### Giá trị Falsy

- 0
- 0n
- null
- undefined
- NaN
- boolean false
- '', "", ``, chuỗi rỗng

Bạn nên nhớ các giá trị truthy và falsy này. Ở phần sau, chúng ta sẽ dùng chúng với điều kiện để ra quyết định.

## Undefined

Nếu chúng ta khai báo một biến mà không gán giá trị, giá trị của nó sẽ là undefined. Ngoài ra, nếu một hàm không trả về giá trị, nó cũng sẽ là undefined.

```js
let firstName
console.log(firstName) // chưa được định nghĩa, vì chưa gán giá trị
```

## Null

```js
let empty = null
console.log(empty) // -> null, nghĩa là không có giá trị
```

## Toán tử

### Toán tử gán

Dấu bằng trong JavaScript là toán tử gán. Nó dùng để gán giá trị cho biến.

```js
let firstName = 'Asabeneh'
let country = 'Finland'
```

Toán tử gán

![Toán tử gán](../images/assignment_operators.png)

### Toán tử số học

Toán tử số học là các toán tử toán học.

- Cộng (+): a + b
- Trừ (-): a - b
- Nhân (*): a * b
- Chia (/): a / b
- Chia lấy dư (%): a % b
- Lũy thừa (**): a ** b

```js
let numOne = 4
let numTwo = 3
let sum = numOne + numTwo
let diff = numOne - numTwo
let mult = numOne * numTwo
let div = numOne / numTwo
let remainder = numOne % numTwo
let powerOf = numOne ** numTwo

console.log(sum, diff, mult, div, remainder, powerOf) // 7,1,12,1.33,1, 64

```

```js
const PI = 3.14
let radius = 100          // chiều dài tính bằng mét

// Tính diện tích hình tròn
const areaOfCircle = PI * radius * radius
console.log(areaOfCircle)  //  314 m


const gravity = 9.81      // đơn vị m/s2
let mass = 72             // đơn vị Kilogram

// Tính trọng lượng vật
const weight = mass * gravity
console.log(weight)        // 706.32 N(Newton)

const boilingPoint = 100  // nhiệt độ oC, điểm sôi của nước
const bodyTemp = 37       // nhiệt độ cơ thể oC


// Nối chuỗi với số bằng string interpolation
/*
 Điểm sôi của nước là 100 oC.
 Nhiệt độ cơ thể người là 37 oC.
 Trọng lực của trái đất là 9.81 m/s2.
 */
console.log(
   `Điểm sôi của nước là ${boilingPoint} oC.\nNhiệt độ cơ thể người là ${bodyTemp} oC.\nTrọng lực của trái đất là ${gravity} m / s2.`
)
```

### Toán tử so sánh

Trong lập trình, chúng ta so sánh giá trị bằng toán tử so sánh để kiểm tra xem một giá trị có lớn hơn, nhỏ hơn hoặc bằng giá trị khác không.

![Toán tử so sánh](../images/comparison_operators.png)
**Ví dụ: Toán tử so sánh**

```js
console.log(3 > 2)              // true, vì 3 lớn hơn 2
console.log(3 >= 2)             // true, vì 3 lớn hơn 2
console.log(3 < 2)              // false,  vì 3 lớn hơn 2
console.log(2 < 3)              // true, vì 2 nhỏ hơn 3
console.log(2 <= 3)             // true, vì 2 nhỏ hơn 3
console.log(3 == 2)             // false, vì 3 không bằng 2
console.log(3 != 2)             // true, vì 3 không bằng 2
console.log(3 == '3')           // true, chỉ so sánh giá trị
console.log(3 === '3')          // false, so sánh cả giá trị và kiểu dữ liệu
console.log(3 !== '3')          // true, so sánh cả giá trị và kiểu dữ liệu
console.log(3 != 3)             // false, chỉ so sánh giá trị
console.log(3 !== 3)            // false, so sánh cả giá trị và kiểu dữ liệu
console.log(0 == false)         // true, tương đương
console.log(0 === false)        // false, không hoàn toàn giống nhau
console.log(0 == '')            // true, tương đương
console.log(0 == ' ')           // true, tương đương
console.log(0 === '')           // false, không hoàn toàn giống nhau
console.log(1 == true)          // true, tương đương
console.log(1 === true)         // false, không hoàn toàn giống nhau
console.log(undefined == null)  // true
console.log(undefined === null) // false
console.log(NaN == NaN)         // false, không bằng nhau
console.log(NaN === NaN)        // false
console.log(typeof NaN)         // number

console.log('mango'.length == 'avocado'.length)  // false
console.log('mango'.length != 'avocado'.length)  // true
console.log('mango'.length < 'avocado'.length)   // true
console.log('milk'.length == 'meat'.length)      // true
console.log('milk'.length != 'meat'.length)      // false
console.log('tomato'.length == 'potato'.length)  // true
console.log('python'.length > 'dragon'.length)   // false
```

Hãy cố gắng hiểu các phép so sánh trên bằng logic. Nếu chỉ nhớ mà không hiểu logic sẽ rất khó.
JavaScript là một ngôn ngữ lập trình khá đặc biệt. Code JavaScript chạy và trả về kết quả nhưng nếu bạn không giỏi, kết quả có thể không như mong muốn.

Theo nguyên tắc, nếu một giá trị không đúng với == thì sẽ không bằng với ===. Sử dụng === an toàn hơn dùng ==. [Bảng so sánh chi tiết](https://dorey.github.io/JavaScript-Equality-Table/) các kiểu dữ liệu.

### Toán tử logic

Các ký hiệu sau là toán tử logic phổ biến:
&&(ampersand), ||(pipe) và !(phủ định).
Toán tử && trả về true chỉ khi cả hai toán hạng đều true.
Toán tử || trả về true nếu một trong hai toán hạng là true.
Toán tử ! phủ định true thành false và ngược lại.

```js
// Ví dụ toán tử &&

const check = 4 > 3 && 10 > 5         // true && true -> true
const check = 4 > 3 && 10 < 5         // true && false -> false
const check = 4 < 3 && 10 < 5         // false && false -> false

// Ví dụ toán tử ||

const check = 4 > 3 || 10 > 5         // true  || true -> true
const check = 4 > 3 || 10 < 5         // true  || false -> true
const check = 4 < 3 || 10 < 5         // false || false -> false

//! Ví dụ phủ định

let check = 4 > 3                     // true
let check = !(4 > 3)                  //  false
let isLightOn = true
let isLightOff = !isLightOn           // false
let isMarried = !false                // true
```

### Toán tử tăng

Trong JavaScript, chúng ta dùng toán tử tăng để tăng giá trị lưu trong biến. Toán tử tăng có thể là tiền tố hoặc hậu tố.

1. Tiền tố

```js
let count = 0
console.log(++count)        // 1
console.log(count)          // 1
```

1. Hậu tố

```js
let count = 0
console.log(count++)        // 0
console.log(count)          // 1
```

Chúng ta thường dùng hậu tố. Hãy nhớ cách dùng toán tử tăng hậu tố.

### Toán tử giảm

Tương tự, toán tử giảm dùng để giảm giá trị lưu trong biến.

1. Tiền tố

```js
let count = 0
console.log(--count) // -1
console.log(count)  // -1
```

2. Hậu tố

```js
let count = 0
console.log(count--) // 0
console.log(count)   // -1
```

### Toán tử ba ngôi

Toán tử ba ngôi cho phép viết điều kiện ngắn gọn.
Một cách khác để viết điều kiện là dùng toán tử ba ngôi. Xem ví dụ:

```js
let isRaining = true
isRaining
   ? console.log('Bạn cần mặc áo mưa.')
   : console.log('Không cần áo mưa.')
isRaining = false

isRaining
   ? console.log('Bạn cần mặc áo mưa.')
   : console.log('Không cần áo mưa.')
```

```sh
Bạn cần mặc áo mưa.
Không cần áo mưa.
```

```js
let number = 5
number > 0
   ? console.log(`${number} là số dương`)
   : console.log(`${number} là số âm`)
number = -5

number > 0
   ? console.log(`${number} là số dương`)
   : console.log(`${number} là số âm`)
```

```sh
5 là số dương
-5 là số âm
```

### Thứ tự ưu tiên toán tử

Bạn nên đọc về thứ tự ưu tiên toán tử tại [đây](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Operator_Precedence)

## Phương thức Window

### Phương thức alert()

Như bạn đã thấy ở phần đầu, alert() hiển thị hộp thoại cảnh báo với thông báo và nút OK. Đây là phương thức tích hợp sẵn và nhận một tham số.

```js
alert(message)
```

```js
alert('Chào mừng đến với 30DaysOfJavaScript')
```

Không nên dùng alert quá nhiều vì gây khó chịu, chỉ dùng để kiểm tra.

### Phương thức prompt()

Phương thức prompt hiển thị hộp thoại nhập liệu trên trình duyệt để lấy giá trị đầu vào và lưu vào biến. prompt() nhận hai tham số, tham số thứ hai là tùy chọn.

```js
prompt('nhập văn bản', 'văn bản tùy chọn')
```

```js
let number = prompt('Nhập số', 'số ở đây')
console.log(number)
```

### Phương thức confirm()

Phương thức confirm hiển thị hộp thoại với thông báo, nút OK và Cancel.
Thường dùng để hỏi người dùng xác nhận thực hiện hành động. confirm() nhận một chuỗi làm tham số.
Nhấn OK trả về true, nhấn Cancel trả về false.

```js
const agree = confirm('Bạn có chắc muốn xóa? ')
console.log(agree) // kết quả là true hoặc false tùy vào lựa chọn
```

Đây chưa phải tất cả các phương thức window, chúng ta sẽ học kỹ hơn ở phần khác.

## Đối tượng Date

Thời gian là quan trọng. Chúng ta muốn biết thời gian của một hoạt động hoặc sự kiện. Trong JavaScript, thời gian hiện tại được tạo bằng đối tượng Date. Đối tượng này cung cấp nhiều phương thức để làm việc với ngày giờ. Các phương thức lấy thông tin ngày giờ đều bắt đầu bằng _get_.
_getFullYear(), getMonth(), getDate(), getDay(), getHours(), getMinutes, getSeconds(), getMilliseconds(), getTime(), getDay()_

![Đối tượng Date time](../images/date_time_object.png)

### Tạo đối tượng thời gian

Khi tạo đối tượng thời gian, chúng ta có thể lấy thông tin về thời gian.

```js
const now = new Date()
console.log(now) // Sat Jan 04 2020 00:56:41 GMT+0200 (Eastern European Standard Time)
```

Chúng ta đã tạo đối tượng thời gian và có thể truy cập thông tin ngày giờ bằng các phương thức get.

### Lấy năm đầy đủ

Lấy năm từ đối tượng thời gian.

```js
const now = new Date()
console.log(now.getFullYear()) // 2020
```

### Lấy tháng

Lấy tháng từ đối tượng thời gian.

```js
const now = new Date()
console.log(now.getMonth()) // 0, vì tháng là tháng 1, tháng (0-11)
```

### Lấy ngày

Lấy ngày trong tháng từ đối tượng thời gian.

```js
const now = new Date()
console.log(now.getDate()) // 4, vì ngày là mùng 4, ngày (1-31)
```

### Lấy thứ

Lấy thứ trong tuần từ đối tượng thời gian.

```js
const now = new Date()
console.log(now.getDay()) // 6, vì là thứ Bảy, ngày thứ 7
// Chủ nhật là 0, thứ Hai là 1 và thứ Bảy là 6
// Lấy số thứ trong tuần (0-6)
```

### Lấy giờ

Lấy giờ từ đối tượng thời gian.

```js
const now = new Date()
console.log(now.getHours()) // 0, vì thời gian là 00:56:41
```

### Lấy phút

Lấy phút từ đối tượng thời gian.

```js
const now = new Date()
console.log(now.getMinutes()) // 56, vì thời gian là 00:56:41
```

### Lấy giây

Lấy giây từ đối tượng thời gian.

```js
const now = new Date()
console.log(now.getSeconds()) // 41, vì thời gian là 00:56:41
```

### Lấy thời gian

Phương thức này trả về thời gian tính bằng mili giây từ ngày 1/1/1970. Còn gọi là thời gian Unix. Có hai cách lấy thời gian unix:

1. Dùng _getTime()_

```js
const now = new Date() //
console.log(now.getTime()) // 1578092201341, số giây từ 1/1/1970 đến 4/1/2020 00:56:41
```

1. Dùng _Date.now()_

```js
const allSeconds = Date.now() //
console.log(allSeconds) // 1578092201341, số giây từ 1/1/1970 đến 4/1/2020 00:56:41

const timeInSeconds = new Date().getTime()
console.log(allSeconds == timeInSeconds) // true
```

Hãy định dạng các giá trị này thành thời gian dễ đọc.
**Ví dụ:**

```js
const now = new Date()
const year = now.getFullYear() // trả về năm
const month = now.getMonth() + 1 // trả về tháng (0 - 11)
const date = now.getDate() // trả về ngày (1 - 31)
const hours = now.getHours() // trả về số giờ (0 - 23)
const minutes = now.getMinutes() // trả về số phút (0 -59)

console.log(`${date}/${month}/${year} ${hours}:${minutes}`) // 4/1/2020 0:56
```

🌕  Bạn thật năng lượng! Bạn vừa hoàn thành thử thách ngày 3 và đã tiến thêm ba bước trên con đường vĩ đại. Hãy luyện tập thêm các bài tập cho trí não và cơ bắp.

## 💻 Bài tập Ngày 3

### Bài tập: Cấp độ 1

1. Khai báo biến firstName, lastName, country, city, age, isMarried, year và gán giá trị, dùng toán tử typeof để kiểm tra kiểu dữ liệu.
2. Kiểm tra kiểu của '10' có bằng 10 không
3. Kiểm tra parseInt('9.8') có bằng 10 không
4. Giá trị boolean là true hoặc false.
    1. Viết ba câu lệnh JavaScript trả về giá trị truthy.
    2. Viết ba câu lệnh JavaScript trả về giá trị falsy.

5. Xác định kết quả của các biểu thức so sánh sau mà không dùng console.log(). Sau đó xác nhận bằng console.log()
    1. 4 > 3
    2. 4 >= 3
    3. 4 < 3
    4. 4 <= 3
    5. 4 == 4
    6. 4 === 4
    7. 4 != 4
    8. 4 !== 4
    9. 4 != '4'
    10. 4 == '4'
    11. 4 === '4'
    12. Tìm độ dài của python và jargon và tạo biểu thức so sánh trả về falsy.

6. Xác định kết quả của các biểu thức sau mà không dùng console.log(). Sau đó xác nhận bằng console.log()
    1. 4 > 3 && 10 < 12
    2. 4 > 3 && 10 > 12
    3. 4 > 3 || 10 < 12
    4. 4 > 3 || 10 > 12
    5. !(4 > 3)
    6. !(4 < 3)
    7. !(false)
    8. !(4 > 3 && 10 < 12)
    9. !(4 > 3 && 10 > 12)
    10. !(4 === '4')
    11. Không có 'on' trong cả dragon và python

7. Dùng đối tượng Date để thực hiện các hoạt động sau
    1. Năm hiện tại là gì?
    2. Tháng hiện tại là số mấy?
    3. Ngày hôm nay là ngày mấy?
    4. Hôm nay là thứ mấy?
    5. Bây giờ là mấy giờ?
    6. Bây giờ là mấy phút?
    7. Tìm số giây đã trôi qua từ 1/1/1970 đến hiện tại.

### Bài tập: Cấp độ 2

1. Viết script yêu cầu người dùng nhập đáy và chiều cao tam giác, tính diện tích tam giác (area = 0.5 x b x h).

    ```sh
    Nhập đáy: 20
    Nhập chiều cao: 10
    Diện tích tam giác là 100
    ```

1. Viết script yêu cầu người dùng nhập cạnh a, cạnh b, cạnh c của tam giác và tính chu vi tam giác (perimeter = a + b + c)

    ```sh
    Nhập cạnh a: 5
    Nhập cạnh b: 4
    Nhập cạnh c: 3
    Chu vi tam giác là 12
    ```

1. Nhập chiều dài và chiều rộng bằng prompt, tính diện tích hình chữ nhật (area = length x width) và chu vi hình chữ nhật (perimeter = 2 x (length + width))
1. Nhập bán kính bằng prompt, tính diện tích hình tròn (area = pi x r x r) và chu vi hình tròn (c = 2 x pi x r) với pi = 3.14.
1. Tính hệ số góc, giao điểm x và giao điểm y của y = 2x -2
1. Hệ số góc m = (y<sub>2</sub>-y<sub>1</sub>)/(x<sub>2</sub>-x<sub>1</sub>). Tìm hệ số góc giữa điểm (2, 2) và (6,10)
1. So sánh hệ số góc của hai câu trên.
1. Tính giá trị y (y = x<sup>2</sup> + 6x + 9). Thử với các giá trị x khác nhau và tìm x để y = 0.
1. Viết script yêu cầu người dùng nhập số giờ và mức lương mỗi giờ. Tính lương tuần?

      ```sh
      Nhập số giờ: 40
      Nhập lương mỗi giờ: 28
      Lương tuần của bạn là 1120
      ```

1. Nếu độ dài tên của bạn lớn hơn 7, nói "Tên bạn dài", ngược lại nói "Tên bạn ngắn".
1. So sánh độ dài tên và họ của bạn, kết quả như sau:

      ```js
      let firstName = 'Asabeneh'
      let lastName = 'Yetayeh'
      ```

      ```sh
      Tên của bạn, Asabeneh dài hơn họ của bạn, Yetayeh
      ```

1. Khai báo hai biến _myAge_ và _yourAge_, gán giá trị ban đầu và so sánh tuổi.

    ```js
    let myAge = 250
    let yourAge = 25
    ```

    ```sh
    Tôi lớn hơn bạn 225 tuổi.
    ```

1. Dùng prompt lấy năm sinh của người dùng, nếu đủ 18 tuổi cho phép lái xe, nếu chưa đủ báo còn phải đợi bao nhiêu năm.

      ```sh

      Nhập năm sinh: 1995
      Bạn 25 tuổi. Bạn đủ tuổi lái xe

      Nhập năm sinh: 2005
      Bạn 15 tuổi. Bạn sẽ được lái xe sau 3 năm nữa.
      ```

1. Viết script yêu cầu người dùng nhập số năm sống. Tính số giây một người có thể sống. Giả sử sống 100 năm

    ```sh
    Nhập số năm bạn sống: 100
    Bạn đã sống 3153600000 giây.
    ```

1. Tạo định dạng thời gian dễ đọc bằng đối tượng Date
    1. YYYY-MM-DD HH:mm
    2. DD-MM-YYYY HH:mm
    3. DD/MM/YYYY HH:mm

### Bài tập: Cấp độ 3

1. Tạo định dạng thời gian dễ đọc bằng đối tượng Date. Giờ và phút luôn có hai chữ số (7 giờ là 07, 5 phút là 05)
    1. YYY-MM-DD HH:mm ví dụ: 20120-01-02 07:05

[<< Ngày 2](../02_Day_Data_types/02_day_data_types.md) | [Ngày 4 >>](../04_Day_Conditionals/04_day_conditionals.md)




