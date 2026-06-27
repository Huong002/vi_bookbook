<div align="center">
  <h1> 30 Ngày Học JavaScript: Kiểu Dữ Liệu</h1>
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
</div>

[<< Ngày 1](../readMe.md) | [Ngày 3 >>](../03_Day_Booleans_operators_date/03_booleans_operators_date.md)

![Thirty Days Of JavaScript](../images/banners/day_1_2.png)

- [📔 Ngày 2](#-ngày-2)
  - [Kiểu Dữ Liệu](#kiểu-dữ-liệu)
    - [Kiểu Dữ Liệu Nguyên Thủy](#kiểu-dữ-liệu-nguyên-thủy)
    - [Kiểu Dữ Liệu Phi Nguyên Thủy](#kiểu-dữ-liệu-phi-nguyên-thủy)
  - [Số](#số)
    - [Khai Báo Kiểu Dữ Liệu Số](#khai-báo-kiểu-dữ-liệu-số)
    - [Đối Tượng Math](#đối-tượng-math)
      - [Tạo Số Ngẫu Nhiên](#tạo-số-ngẫu-nhiên)
  - [Chuỗi](#chuỗi)
    - [Nối Chuỗi](#nối-chuỗi)
      - [Nối Chuỗi Bằng Toán Tử Cộng](#nối-chuỗi-bằng-toán-tử-cộng)
      - [Chuỗi Dài Nhiều Dòng](#chuỗi-dài-nhiều-dòng)
      - [Ký Tự Thoát Trong Chuỗi](#ký-tự-thoát-trong-chuỗi)
      - [Template Literals (Chuỗi Mẫu)](#template-literals-chuỗi-mẫu)
    - [Các Phương Thức Chuỗi](#các-phương-thức-chuỗi)
  - [Kiểm Tra Kiểu Dữ Liệu và Ép Kiểu](#kiểm-tra-kiểu-dữ-liệu-và-ép-kiểu)
    - [Kiểm Tra Kiểu Dữ Liệu](#kiểm-tra-kiểu-dữ-liệu)
    - [Thay Đổi Kiểu Dữ Liệu (Ép Kiểu)](#thay-đổi-kiểu-dữ-liệu-ép-kiểu)
      - [Chuỗi sang Số Nguyên](#chuỗi-sang-số-nguyên)
      - [Chuỗi sang Số Thực](#chuỗi-sang-số-thực)
      - [Số Thực sang Số Nguyên](#số-thực-sang-số-nguyên)
  - [💻 Ngày 2: Bài Tập](#-ngày-2-bài-tập)
    - [Bài Tập: Cấp Độ 1](#bài-tập-cấp-độ-1)
    - [Bài Tập: Cấp Độ 2](#bài-tập-cấp-độ-2)
    - [Bài Tập: Cấp Độ 3](#bài-tập-cấp-độ-3)

# 📔 Ngày 2

## Kiểu Dữ Liệu

Ở phần trước, chúng ta đã đề cập sơ qua về kiểu dữ liệu. Dữ liệu hoặc giá trị đều có kiểu dữ liệu. Kiểu dữ liệu mô tả đặc điểm của dữ liệu. Kiểu dữ liệu được chia thành hai loại:

1. Kiểu dữ liệu nguyên thủy
2. Kiểu dữ liệu phi nguyên thủy (Tham chiếu đối tượng)

### Kiểu Dữ Liệu Nguyên Thủy

Các kiểu dữ liệu nguyên thủy trong JavaScript bao gồm:

 1. Số - Số nguyên, số thực
 2. Chuỗi - Dữ liệu nằm trong dấu nháy đơn, nháy kép hoặc dấu backtick
 3. Boolean - giá trị đúng hoặc sai
 4. Null - giá trị rỗng hoặc không có giá trị
 5. Undefined - biến đã khai báo nhưng chưa gán giá trị
 6. Symbol - Giá trị duy nhất được tạo bởi hàm Symbol

Kiểu dữ liệu phi nguyên thủy trong JavaScript bao gồm:

1. Đối tượng
2. Mảng

Bây giờ, hãy cùng tìm hiểu chính xác kiểu dữ liệu nguyên thủy và phi nguyên thủy là gì.
*Kiểu dữ liệu nguyên thủy* là kiểu dữ liệu bất biến (không thể sửa đổi). Một khi kiểu dữ liệu nguyên thủy được tạo ra, chúng ta không thể thay đổi nó.

**Ví dụ:**

```js
let word = 'JavaScript'
```

Nếu chúng ta cố gắng sửa đổi chuỗi được lưu trong biến *word*, JavaScript sẽ báo lỗi. Bất kỳ dữ liệu nào nằm trong dấu nháy đơn, nháy kép hoặc backtick đều là kiểu chuỗi.

```js
word[0] = 'Y'
```

Biểu thức này không thay đổi chuỗi lưu trong biến *word*. Vì vậy, có thể nói chuỗi là kiểu dữ liệu bất biến.
Kiểu dữ liệu nguyên thủy được so sánh theo giá trị. Hãy so sánh các giá trị dữ liệu khác nhau. Xem ví dụ dưới đây:

```js
let numOne = 3
let numTwo = 3

console.log(numOne == numTwo)      // true

let js = 'JavaScript'
let py = 'Python'

console.log(js == py)             //false 

let lightOn = true
let lightOff = false

console.log(lightOn == lightOff) // false
```

### Kiểu Dữ Liệu Phi Nguyên Thủy

*Kiểu dữ liệu phi nguyên thủy* là kiểu dữ liệu có thể sửa đổi hoặc thay đổi. Chúng ta có thể thay đổi giá trị của kiểu dữ liệu phi nguyên thủy sau khi nó được tạo ra.
Hãy thử tạo một mảng. Mảng là danh sách các giá trị dữ liệu nằm trong dấu ngoặc vuông. Mảng có thể chứa cùng hoặc khác kiểu dữ liệu. Giá trị mảng được truy cập thông qua chỉ số. Trong JavaScript, chỉ số mảng bắt đầu từ 0.

```js
let nums = [1, 2, 3]
nums[0] = 10

console.log(nums)  // [10, 2, 3]
```

Như bạn thấy, mảng là kiểu dữ liệu phi nguyên thủy và có thể thay đổi. Kiểu dữ liệu phi nguyên thủy không thể so sánh theo giá trị. Ngay cả khi hai kiểu dữ liệu phi nguyên thủy có cùng thuộc tính và giá trị, chúng cũng không bằng nhau một cách tuyệt đối.

```js
let nums = [1, 2, 3]
let numbers = [1, 2, 3]

console.log(nums == numbers)  // false

let userOne = {
name:'Asabeneh',
role:'teaching',
country:'Phần Lan'
}

let userTwo = {
name:'Asabeneh',
role:'teaching',
country:'Phần Lan'
}

console.log(userOne == userTwo) // false
```

Quy tắc: Không so sánh kiểu dữ liệu phi nguyên thủy. Không so sánh mảng, hàm hoặc đối tượng.
Giá trị phi nguyên thủy được gọi là kiểu tham chiếu, vì chúng được so sánh theo tham chiếu thay vì giá trị. Hai đối tượng chỉ bằng nhau tuyệt đối nếu chúng tham chiếu cùng một đối tượng.

```js
let nums = [1, 2, 3]
let numbers = nums

console.log(nums == numbers)  // true

let userOne = {
name:'Asabeneh',
role:'teaching',
country:'Phần Lan'
}

let userTwo = userOne

console.log(userOne == userTwo)  // true
```

Nếu bạn gặp khó khăn khi phân biệt kiểu dữ liệu nguyên thủy và phi nguyên thủy, bạn không phải là người duy nhất. Hãy bình tĩnh và chuyển sang phần tiếp theo, sau đó quay lại sau. Bây giờ hãy bắt đầu với kiểu dữ liệu số.

## Số

Số là các giá trị số nguyên và số thập phân có thể thực hiện các phép toán số học.
Hãy xem một số ví dụ về kiểu số.

### Khai Báo Kiểu Dữ Liệu Số

```js
let age = 35
const gravity = 9.81  // dùng const cho giá trị không đổi, hằng số trọng lực m/s2
let mass = 72         // khối lượng tính bằng Kilogram
const PI = 3.14       // pi là hằng số hình học

// Ví dụ khác
const boilingPoint = 100 // nhiệt độ sôi của nước (oC), là hằng số
const bodyTemp = 37      // nhiệt độ cơ thể trung bình (oC), là hằng số

console.log(age, gravity, mass, PI, boilingPoint, bodyTemp)
```

### Đối Tượng Math

Trong JavaScript, đối tượng Math cung cấp nhiều phương thức để làm việc với số.

```js
const PI = Math.PI

console.log(PI)                            // 3.141592653589793

// Làm tròn đến số gần nhất
// nếu trên .5 thì làm tròn lên, dưới .5 thì làm tròn xuống

console.log(Math.round(PI))                // 3 làm tròn đến số gần nhất

console.log(Math.round(9.81))              // 10

console.log(Math.floor(PI))                // 3 làm tròn xuống

console.log(Math.ceil(PI))                 // 4 làm tròn lên

console.log(Math.min(-5, 3, 20, 4, 5, 10)) // -5, trả về giá trị nhỏ nhất

console.log(Math.max(-5, 3, 20, 4, 5, 10)) // 20, trả về giá trị lớn nhất

const randNum = Math.random() // tạo số ngẫu nhiên từ 0 đến 0.999999
console.log(randNum)

// Tạo số ngẫu nhiên từ 0 đến 10

const num = Math.floor(Math.random () * 11) // tạo số ngẫu nhiên từ 0 đến 10
console.log(num)

// Giá trị tuyệt đối
console.log(Math.abs(-10))      // 10

// Căn bậc hai
console.log(Math.sqrt(100))     // 10

console.log(Math.sqrt(2))       // 1.4142135623730951

// Lũy thừa
console.log(Math.pow(3, 2))     // 9

console.log(Math.E)             // 2.718

// Logarit
// Trả về logarit tự nhiên cơ số E của x, Math.log(x)
console.log(Math.log(2))        // 0.6931471805599453
console.log(Math.log(10))       // 2.302585092994046

// Trả về logarit tự nhiên của 2 và 10
console.log(Math.LN2)           // 0.6931471805599453
console.log(Math.LN10)          // 2.302585092994046

// Lượng giác
Math.sin(0)
Math.sin(60)

Math.cos(0)
Math.cos(60)
```

#### Tạo Số Ngẫu Nhiên

Đối tượng Math trong JavaScript có phương thức random() tạo số ngẫu nhiên từ 0 đến 0.999999999...

```js
let randomNum = Math.random() // tạo số từ 0 đến 0.999...
```

Bây giờ, hãy xem cách dùng random() để tạo số ngẫu nhiên từ 0 đến 10:

```js
let randomNum = Math.random()         // tạo số từ 0 đến 0.999
let numBtnZeroAndTen = randomNum * 11

console.log(numBtnZeroAndTen)         // cho kết quả: min 0 và max 10.99

let randomNumRoundToFloor = Math.floor(numBtnZeroAndTen)
console.log(randomNumRoundToFloor)    // cho kết quả từ 0 đến 10
```

## Chuỗi

Chuỗi là văn bản nằm trong dấu **_nháy đơn_**, **_nháy kép_**, **_back-tick_**. Để khai báo chuỗi, cần tên biến, toán tử gán, giá trị nằm trong dấu nháy đơn, nháy kép hoặc backtick.
Hãy xem một số ví dụ về chuỗi:

```js
let space = ' '           // chuỗi khoảng trắng
let firstName = 'Asabeneh'
let lastName = 'Yetayeh'
let country = 'Phần Lan'
let city = 'Helsinki'
let language = 'JavaScript'
let job = 'giáo viên'
let quote = "Câu nói,'Thấy mới tin' không đúng vào năm 2020."
let quotWithBackTick = `Câu nói,'Thấy mới tin' không đúng vào năm 2020.`
```

### Nối Chuỗi

Kết nối hai hoặc nhiều chuỗi lại với nhau gọi là nối chuỗi.
Dùng các chuỗi đã khai báo ở phần trên:

```js
let fullName = firstName + space + lastName; // nối chuỗi, ghép hai chuỗi lại với nhau.
console.log(fullName);
```

```sh
Asabeneh Yetayeh
```

Có nhiều cách nối chuỗi khác nhau.

#### Nối Chuỗi Bằng Toán Tử Cộng

Nối chuỗi bằng toán tử cộng là cách cũ. Cách này khá thủ công và dễ sai sót. Nên biết cách này nhưng khuyến nghị dùng chuỗi mẫu ES6 (giải thích sau).

```js
// Khai báo các biến với kiểu dữ liệu khác nhau
let space = ' '
let firstName = 'Asabeneh'
let lastName = 'Yetayeh'
let country = 'Phần Lan'
let city = 'Helsinki'
let language = 'JavaScript'
let job = 'giáo viên'
let age = 250


let fullName =firstName + space + lastName
let personInfoOne = fullName + '. Tôi ' + age + '. Tôi sống ở ' + country; // nối chuỗi kiểu ES5

console.log(personInfoOne)
```

```sh
Asabeneh Yetayeh. Tôi 250. Tôi sống ở Phần Lan
```

#### Chuỗi Dài Nhiều Dòng

Chuỗi có thể là một ký tự, một đoạn văn hoặc cả một trang. Nếu chuỗi quá dài không vừa một dòng, có thể dùng ký tự backslash (\\) ở cuối dòng để nối sang dòng tiếp theo.
**Ví dụ:**

```js
const paragraph = "Tên tôi là Asabeneh Yetayeh. Tôi sống ở Phần Lan, Helsinki.\
Tôi là giáo viên và tôi yêu thích giảng dạy. Tôi dạy HTML, CSS, JavaScript, React, Redux, \
Node.js, Python, Phân tích dữ liệu và D3.js cho bất kỳ ai muốn học. \
Cuối năm 2019, tôi nghĩ đến việc mở rộng giảng dạy và tiếp cận \
đến khán giả toàn cầu và tôi bắt đầu thử thách Python từ 20/11 - 19/12.\
Đó là một trải nghiệm rất tuyệt vời và truyền cảm hứng.\
Bây giờ là năm 2020. Tôi đang tận hưởng việc chuẩn bị thử thách 30DaysOfJavaScript và \
hy vọng bạn cũng đang tận hưởng nó."

console.log(paragraph)
```

#### Ký Tự Thoát Trong Chuỗi

Trong JavaScript và các ngôn ngữ khác, dấu \ kết hợp với một số ký tự là ký tự thoát. Hãy xem các ký tự thoát phổ biến:

- \n: xuống dòng mới
- \t: Tab, tương đương 8 khoảng trắng
- \\\\: Dấu gạch chéo ngược
- \\': Dấu nháy đơn (')
- \\": Dấu nháy kép (")
  
```js
console.log('Hy vọng mọi người đang tận hưởng thử thách 30 Ngày Học JavaScript.\nBạn có không ?') // xuống dòng
console.log('Ngày\tChủ đề\tBài tập')
console.log('Ngày 1\t3\t5')
console.log('Ngày 2\t3\t5')
console.log('Ngày 3\t3\t5')
console.log('Ngày 4\t3\t5')
console.log('Đây là ký hiệu gạch chéo ngược (\\)') // Viết dấu gạch chéo ngược
console.log('Trong mọi ngôn ngữ lập trình đều bắt đầu với \"Hello, World!\"')
console.log("Trong mọi ngôn ngữ lập trình đều bắt đầu với \'Hello, World!\'")
console.log('Câu nói \'Thấy mới tin\' không đúng vào năm 2020')
```

Kết quả trên console:

```sh
Hy vọng mọi người đang tận hưởng thử thách 30 Ngày Học JavaScript.
Bạn có không ?
Ngày  Chủ đề  Bài tập
Ngày 1 3 5
Ngày 2 3 5
Ngày 3 3 5
Ngày 4 3 5
Đây là ký hiệu gạch chéo ngược (\)
Trong mọi ngôn ngữ lập trình đều bắt đầu với "Hello, World!"
Trong mọi ngôn ngữ lập trình đều bắt đầu với 'Hello, World!'
Câu nói 'Thấy mới tin' không đúng vào năm 2020
```

#### Template Literals (Chuỗi Mẫu)

Để tạo chuỗi mẫu, dùng hai dấu back-tick. Có thể chèn dữ liệu vào chuỗi mẫu bằng biểu thức. Để chèn dữ liệu, đặt biểu thức trong dấu ngoặc nhọn({}) và thêm dấu $ phía trước. Xem cú pháp dưới đây.

```js
//Cú pháp
`Văn bản chuỗi mẫu`
`Văn bản chuỗi mẫu ${biểu thức}`
```

**Ví dụ: 1**

```js
console.log(`Tổng của 2 và 3 là 5`)              // ghi dữ liệu tĩnh
let a = 2
let b = 3
console.log(`Tổng của ${a} và ${b} là ${a + b}`) // chèn dữ liệu động
```

**Ví dụ:2**

```js
let firstName = 'Asabeneh'
let lastName = 'Yetayeh'
let country = 'Phần Lan'
let city = 'Helsinki'
let language = 'JavaScript'
let job = 'giáo viên'
let age = 250
let fullName = firstName + ' ' + lastName

let personInfoTwo = `Tôi là ${fullName}. Tôi ${age}. Tôi sống ở ${country}.` //ES6 - phương pháp nội suy chuỗi
let personInfoThree = `Tôi là ${fullName}. Tôi sống ở ${city}, ${country}. Tôi là ${job}. Tôi dạy ${language}.`
console.log(personInfoTwo)
console.log(personInfoThree)
```

```sh
Tôi là Asabeneh Yetayeh. Tôi 250. Tôi sống ở Phần Lan.
Tôi là Asabeneh Yetayeh. Tôi sống ở Helsinki, Phần Lan. Tôi là giáo viên. Tôi dạy JavaScript.
```

Dùng chuỗi mẫu hoặc phương pháp nội suy chuỗi, có thể thêm biểu thức, giá trị hoặc phép toán (so sánh, toán học, toán tử ba ngôi).

```js
let a = 2
let b = 3
console.log(`${a} lớn hơn ${b}: ${a > b}`)
```

```sh
2 lớn hơn 3: false
```

### Các Phương Thức Chuỗi

Mọi thứ trong JavaScript đều là đối tượng. Chuỗi là kiểu dữ liệu nguyên thủy nên không thể sửa đổi sau khi tạo. Đối tượng chuỗi có nhiều phương thức hỗ trợ làm việc với chuỗi.

1. *length*: Phương thức *length* trả về số ký tự trong chuỗi kể cả khoảng trắng.

**Ví dụ:**

```js
let js = 'JavaScript'
console.log(js.length)         // 10
let firstName = 'Asabeneh'
console.log(firstName.length)  // 8
```

2. *Truy cập ký tự trong chuỗi*: Có thể truy cập từng ký tự trong chuỗi bằng chỉ số. Trong lập trình, chỉ số bắt đầu từ 0. Chỉ số đầu tiên của chuỗi là 0, chỉ số cuối là độ dài chuỗi trừ một.

  ![Truy cập chuỗi bằng chỉ số](../images/string_indexes.png)
  
Hãy truy cập các ký tự trong chuỗi 'JavaScript'.

```js
let string = 'JavaScript'
let firstLetter = string[0]

console.log(firstLetter)           // J

let secondLetter = string[1]       // a
let thirdLetter = string[2]
let lastLetter = string[9]

console.log(lastLetter)            // t

let lastIndex = string.length - 1

console.log(lastIndex)  // 9
console.log(string[lastIndex])    // t
```

3. *toUpperCase()*: phương thức này chuyển chuỗi thành chữ hoa.

```js
let string = 'JavaScript'

console.log(string.toUpperCase())     // JAVASCRIPT

let firstName = 'Asabeneh'

console.log(firstName.toUpperCase())  // ASABENEH

let country = 'Phần Lan'

console.log(country.toUpperCase())    // PHẦN LAN
```

4. *toLowerCase()*: phương thức này chuyển chuỗi thành chữ thường.

```js
let string = 'JavasCript'

console.log(string.toLowerCase())     // javascript

let firstName = 'Asabeneh'

console.log(firstName.toLowerCase())  // asabeneh

let country = 'Phần Lan'

console.log(country.toLowerCase())   // phần lan
```

5. *substr()*: Nhận hai tham số, chỉ số bắt đầu và số ký tự cần cắt.

```js
let string = 'JavaScript'
console.log(string.substr(4,6))    // Script

let country = 'Phần Lan'
console.log(country.substr(3, 4))   // Lan
```

6. *substring()*: Nhận hai tham số, chỉ số bắt đầu và chỉ số kết thúc nhưng không bao gồm ký tự ở chỉ số kết thúc.

```js
let string = 'JavaScript'

console.log(string.substring(0,4))     // Java
console.log(string.substring(4,10))    // Script
console.log(string.substring(4))       // Script

let country = 'Phần Lan'

console.log(country.substring(0, 3))   // Phầ
console.log(country.substring(3, 7))   // n Lan
console.log(country.substring(3))      // n Lan
```

7. *split()*: Phương thức split chia chuỗi tại vị trí xác định.

```js
let string = '30 Ngày Học JavaScript'

console.log(string.split())     // Chuyển thành mảng -> ["30 Ngày Học JavaScript"]
console.log(string.split(' '))  // Chia thành mảng tại khoảng trắng -> ["30", "Ngày", "Học", "JavaScript"]

let firstName = 'Asabeneh'

console.log(firstName.split())    // Chuyển thành mảng - > ["Asabeneh"]
console.log(firstName.split(''))  // Chia thành mảng từng ký tự ->  ["A", "s", "a", "b", "e", "n", "e", "h"]

let countries = 'Phần Lan, Thụy Điển, Na Uy, Đan Mạch, và Iceland'

console.log(countries.split(','))  // chia thành mảng tại dấu phẩy -> ["Phần Lan", " Thụy Điển", " Na Uy", " Đan Mạch", " và Iceland"]
console.log(countries.split(', ')) //  ["Phần Lan", "Thụy Điển", "Na Uy", "Đan Mạch", "và Iceland"]
```

8. *trim()*: Loại bỏ khoảng trắng ở đầu hoặc cuối chuỗi.

```js
let string = '   30 Ngày Học JavaScript   '

console.log(string)
console.log(string.trim(' '))

let firstName = ' Asabeneh '

console.log(firstName)
console.log(firstName.trim())  // vẫn loại bỏ khoảng trắng ở đầu và cuối chuỗi
```

```sh
   30 Ngày Học JavaScript   
30 Ngày Học JavaScript
  Asabeneh 
Asabeneh
```

9. *includes()*: Nhận một chuỗi con làm tham số và kiểm tra chuỗi con đó có tồn tại trong chuỗi không. *includes()* trả về kiểu boolean. Nếu chuỗi con tồn tại, trả về true, ngược lại trả về false.

```js
let string = '30 Ngày Học JavaScript'

console.log(string.includes('Ngày'))     // true
console.log(string.includes('ngày'))     // false - phân biệt chữ hoa/thường!
console.log(string.includes('Script'))   // true
console.log(string.includes('script'))   // false
console.log(string.includes('java'))     // false
console.log(string.includes('Java'))     // true

let country = 'Phần Lan'

console.log(country.includes('phần'))     // false
console.log(country.includes('Phần'))     // true
console.log(country.includes('Lan'))      // true
console.log(country.includes('lan'))      // false
```

10. *replace()*: nhận hai tham số là chuỗi con cũ và chuỗi con mới.

```js
string.replace(oldsubstring, newsubstring)
```

```js
let string = '30 Ngày Học JavaScript'
console.log(string.replace('JavaScript', 'Python')) // 30 Ngày Học Python

let country = 'Phần Lan'
console.log(country.replace('Phần', 'Noman'))       // Noman Lan
```

11. *charAt()*: Nhận chỉ số và trả về ký tự tại chỉ số đó

```js
string.charAt(index)
```

```js
let string = '30 Ngày Học JavaScript'
console.log(string.charAt(0))        // 3

let lastIndex = string.length - 1
console.log(string.charAt(lastIndex)) // t
```

12. *charCodeAt()*: Nhận chỉ số và trả về mã ký tự (ASCII) tại chỉ số đó

```js
string.charCodeAt(index)
```

```js
let string = '30 Ngày Học JavaScript'
console.log(string.charCodeAt(3))        // N mã ASCII là 78

let lastIndex = string.length - 1
console.log(string.charCodeAt(lastIndex)) // t mã ASCII là 116

```

13.  *indexOf()*: Nhận chuỗi con, nếu chuỗi con tồn tại trong chuỗi thì trả về vị trí đầu tiên, nếu không trả về -1

```js
string.indexOf(substring)
```

```js
let string = '30 Ngày Học JavaScript'

console.log(string.indexOf('N'))          // 3
console.log(string.indexOf('Ngày'))       // 3
console.log(string.indexOf('ngày'))       // -1
console.log(string.indexOf('a'))          // 4
console.log(string.indexOf('JavaScript')) // 11
console.log(string.indexOf('Script'))     //15
console.log(string.indexOf('script'))     // -1
```

14.  *lastIndexOf()*: Nhận chuỗi con, nếu chuỗi con tồn tại trong chuỗi thì trả về vị trí cuối cùng, nếu không trả về -1


```js
//cú pháp
string.lastIndexOf(substring)
```

```js
let string = 'Tôi yêu JavaScript. Nếu bạn không yêu JavaScript thì còn yêu gì nữa.'

console.log(string.lastIndexOf('yêu'))       // 67
console.log(string.lastIndexOf('bạn'))        // 63
console.log(string.lastIndexOf('JavaScript')) // 38
```

15. *concat()*: nhận nhiều chuỗi con và nối lại.

```js
string.concat(substring, substring, substring)
```

```js
let string = '30'
console.log(string.concat("Ngày", "Học", "JavaScript")) // 30NgàyHọcJavaScript

let country = 'Phần'
console.log(country.concat("Lan")) // Phần Lan
```

16. *startsWith*: nhận chuỗi con làm tham số và kiểm tra chuỗi có bắt đầu bằng chuỗi con đó không. Trả về boolean (true hoặc false).

```js
//cú pháp
string.startsWith(substring)
```

```js
let string = 'Yêu là điều tuyệt vời nhất trên thế giới này'

console.log(string.startsWith('Yêu'))   // true
console.log(string.startsWith('yêu'))   // false
console.log(string.startsWith('thế giới'))  // false

let country = 'Phần Lan'

console.log(country.startsWith('Phần'))   // true
console.log(country.startsWith('phần'))   // false
console.log(country.startsWith('Lan'))    //  false
```

17. *endsWith*: nhận chuỗi con làm tham số và kiểm tra chuỗi có kết thúc bằng chuỗi con đó không. Trả về boolean (true hoặc false).

```js
string.endsWith(substring)
```

```js
let string = 'Yêu là cảm xúc mạnh mẽ nhất trên thế giới'

console.log(string.endsWith('thế giới'))         // true
console.log(string.endsWith('yêu'))              // false
console.log(string.endsWith('trên thế giới')) // true

let country = 'Phần Lan'

console.log(country.endsWith('Lan'))         // true
console.log(country.endsWith('phần'))        // false
console.log(country.endsWith('Phần'))        //  false
```

18. *search*: nhận chuỗi con làm tham số và trả về vị trí đầu tiên tìm thấy. Giá trị tìm kiếm có thể là chuỗi hoặc biểu thức chính quy.

```js
string.search(substring)
```

```js
let string = 'Tôi yêu JavaScript. Nếu bạn không yêu JavaScript thì còn yêu gì nữa.'
console.log(string.search('yêu'))          // 2
console.log(string.search(/javascript/gi))  // 7
```

19. *match*: nhận chuỗi con hoặc biểu thức chính quy làm tham số và trả về mảng nếu tìm thấy, nếu không trả về null. Biểu thức chính quy bắt đầu bằng / và kết thúc bằng /.

```js
let string = 'yêu'
let patternOne = /yêu/     // không có cờ
let patternTwo = /yêu/gi   // g-tìm toàn bộ văn bản, i-không phân biệt hoa/thường
```

Cú pháp match

```js
// cú pháp
string.match(substring)
```

```js
let string = 'Tôi yêu JavaScript. Nếu bạn không yêu JavaScript thì còn yêu gì nữa.'
console.log(string.match('yêu'))
```

```sh
["yêu", index: 2, input: "Tôi yêu JavaScript. Nếu bạn không yêu JavaScript thì còn yêu gì nữa.", groups: undefined]
```

```js
let pattern = /yêu/gi
console.log(string.match(pattern))   // ["yêu", "yêu", "yêu"]
```

Hãy trích xuất số từ văn bản bằng biểu thức chính quy. Đây chưa phải phần biểu thức chính quy, đừng lo lắng! Sẽ học sau.

```js
let txt = 'Năm 2019, tôi thực hiện thử thách 30 Ngày Học Python. Bây giờ, năm 2020 tôi rất hào hứng bắt đầu thử thách này'
let regEx = /\d+/

// d với ký tự thoát nghĩa là d không phải d bình thường mà là ký tự số
// + nghĩa là một hoặc nhiều số,
// nếu có g nghĩa là toàn bộ văn bản.

console.log(txt.match(regEx))  // ["2", "0", "1", "9", "3", "0", "2", "0", "2", "0"]
console.log(txt.match(/\d+/g)) // ["2019", "30", "2020"]
```

20. *repeat()*: nhận số làm tham số và trả về chuỗi lặp lại số lần đó.

```js
string.repeat(n)
```

```js
let string = 'yêu'
console.log(string.repeat(10)) // yêuyêuyêuyêuyêuyêuyêuyêuyêuyêu
```

## Kiểm Tra Kiểu Dữ Liệu và Ép Kiểu

### Kiểm Tra Kiểu Dữ Liệu

Để kiểm tra kiểu dữ liệu của biến, dùng phương thức _typeof_.

**Ví dụ:**

```js
// Các kiểu dữ liệu javascript khác nhau
// Khai báo các kiểu dữ liệu khác nhau

let firstName = 'Asabeneh'      // chuỗi
let lastName = 'Yetayeh'        // chuỗi
let country = 'Phần Lan'         // chuỗi
let city = 'Helsinki'           // chuỗi
let age = 250                   // số, không phải tuổi thật, đừng lo
let job                         // undefined, vì chưa gán giá trị

console.log(typeof 'Asabeneh')  // chuỗi
console.log(typeof firstName)   // chuỗi
console.log(typeof 10)          // số
console.log(typeof 3.14)        // số
console.log(typeof true)        // boolean
console.log(typeof false)       // boolean
console.log(typeof NaN)         // số
console.log(typeof job)         // undefined
console.log(typeof undefined)   // undefined
console.log(typeof null)        // object
```

### Thay Đổi Kiểu Dữ Liệu (Ép Kiểu)

- Ép kiểu: Chuyển đổi một kiểu dữ liệu sang kiểu khác. Dùng _parseInt()_, _parseFloat()_, _Number()_, _+_, _str()_
  Khi thực hiện phép toán số học, chuỗi số phải chuyển sang số nguyên hoặc số thực nếu không sẽ lỗi.

#### Chuỗi sang Số Nguyên

Có thể chuyển chuỗi số sang số. Bất kỳ số nào nằm trong dấu nháy đều là chuỗi số. Ví dụ: '10', '5', ...
Có thể chuyển chuỗi sang số bằng các cách sau:

- parseInt()
- Number()
- Dấu cộng (+)

```js
let num = '10'
let numInt = parseInt(num)
console.log(numInt) // 10
```

```js
let num = '10'
let numInt = Number(num)

console.log(numInt) // 10
```

```js
let num = '10'
let numInt = +num

console.log(numInt) // 10
```

#### Chuỗi sang Số Thực

Có thể chuyển chuỗi số thực sang số thực. Ví dụ: '9.81', '3.14', '1.44', ...
Có thể chuyển chuỗi số thực sang số bằng các cách sau:

- parseFloat()
- Number()
- Dấu cộng (+)

```js
let num = '9.81'
let numFloat = parseFloat(num)

console.log(numFloat) // 9.81
```

```js
let num = '9.81'
let numFloat = Number(num)

console.log(numFloat) // 9.81
```

```js
let num = '9.81'
let numFloat = +num

console.log(numFloat) // 9.81
```

#### Số Thực sang Số Nguyên

Có thể chuyển số thực sang số nguyên.
Dùng phương thức sau để chuyển số thực sang số nguyên:

- parseInt()
  
```js
let num = 9.81
let numInt = parseInt(num)

console.log(numInt) // 9
```

🌕  Bạn thật tuyệt vời. Bạn vừa hoàn thành thử thách ngày 2 và đã tiến thêm hai bước trên con đường chinh phục. Bây giờ hãy làm một số bài tập để rèn luyện trí não và kỹ năng nhé.  

## 💻 Ngày 2: Bài Tập

### Bài Tập: Cấp Độ 1

1. Khai báo biến tên challenge và gán giá trị ban đầu **'30 Ngày Học JavaScript'**.
2. In chuỗi ra console trình duyệt bằng __console.log()__
3. In __độ dài__ của chuỗi ra console bằng _console.log()_
4. Chuyển tất cả ký tự chuỗi thành chữ hoa bằng phương thức __toUpperCase()__
5. Chuyển tất cả ký tự chuỗi thành chữ thường bằng phương thức __toLowerCase()__
6. Cắt (slice) từ đầu chuỗi bằng phương thức __substr()__ hoặc __substring()__
7. Cắt cụm *Ngày Học JavaScript* từ *30 Ngày Học JavaScript*.
8. Kiểm tra chuỗi có chứa từ __Script__ bằng phương thức __includes()__
9. Tách __chuỗi__ thành __mảng__ bằng phương thức __split()__
10. Tách chuỗi 30 Ngày Học JavaScript tại khoảng trắng bằng phương thức __split()__
11. 'Facebook, Google, Microsoft, Apple, IBM, Oracle, Amazon' __split__ chuỗi tại dấu phẩy và chuyển thành mảng.
12. Đổi 30 Ngày Học JavaScript thành 30 Ngày Học Python bằng phương thức __replace()__.
13. Ký tự tại chỉ số 15 trong chuỗi '30 Ngày Học JavaScript' là gì? Dùng phương thức __charAt()__.
14. Mã ký tự của J trong chuỗi '30 Ngày Học JavaScript' bằng phương thức __charCodeAt()__
15. Dùng __indexOf__ xác định vị trí xuất hiện đầu tiên của __a__ trong 30 Ngày Học JavaScript
16. Dùng __lastIndexOf__ xác định vị trí xuất hiện cuối cùng của __a__ trong 30 Ngày Học JavaScript.
17. Dùng __indexOf__ tìm vị trí xuất hiện đầu tiên của từ __because__ trong câu:__'You cannot end a sentence with because because because is a conjunction'__
18. Dùng __lastIndexOf__ tìm vị trí xuất hiện cuối cùng của từ __because__ trong câu:__'You cannot end a sentence with because because because is a conjunction'__
19. Dùng __search__ tìm vị trí xuất hiện đầu tiên của từ __because__ trong câu:__'You cannot end a sentence with because because because is a conjunction'__
20. Dùng __trim()__ loại bỏ khoảng trắng ở đầu và cuối chuỗi. Ví dụ ' 30 Ngày Học JavaScript '.
21. Dùng phương thức __startsWith()__ với chuỗi *30 Ngày Học JavaScript* và làm kết quả trả về true
22. Dùng phương thức __endsWith()__ với chuỗi *30 Ngày Học JavaScript* và làm kết quả trả về true
23. Dùng phương thức __match()__ để tìm tất cả các ký tự __a__ trong 30 Ngày Học JavaScript
24. Dùng __concat()__ để nối '30 Ngày Học' và 'JavaScript' thành chuỗi '30 Ngày Học JavaScript'
25. Dùng phương thức __repeat()__ để in 30 Ngày Học JavaScript 2 lần

### Bài Tập: Cấp Độ 2

1. Dùng console.log() in ra câu sau:

    ```sh
    Câu nói 'Không có bài tập nào tốt cho trái tim hơn việc cúi xuống và nâng người khác lên.' của John Holmes dạy chúng ta giúp đỡ nhau.
    ```

2. Dùng console.log() in ra câu nói của Mẹ Teresa:

    ```sh
    "Yêu không phải là ban phát và từ thiện không phải là thương hại, nó là tình yêu. Từ thiện và tình yêu là một -- với từ thiện bạn trao đi tình yêu, vì vậy đừng chỉ cho tiền mà hãy đưa tay ra giúp đỡ."
    ```

3. Kiểm tra typeof '10' có bằng 10 không. Nếu không hãy làm cho nó bằng nhau.
4. Kiểm tra parseFloat('9.8') có bằng 10 không, nếu không hãy làm cho nó bằng 10.
5. Kiểm tra 'on' có xuất hiện trong cả python và jargon không
6. _Hy vọng khóa học này không đầy jargon_. Kiểm tra _jargon_ có trong câu không.
7. Tạo số ngẫu nhiên từ 0 đến 100 (bao gồm cả 0 và 100).
8. Tạo số ngẫu nhiên từ 50 đến 100 (bao gồm cả 50 và 100).
9. Tạo số ngẫu nhiên từ 0 đến 255 (bao gồm cả 0 và 255).
10. Truy cập ký tự chuỗi 'JavaScript' bằng số ngẫu nhiên.
11. Dùng console.log() và ký tự thoát để in mẫu sau.

    ```js
    1 1 1 1 1
    2 1 2 4 8
    3 1 3 9 27
    4 1 4 16 64
    5 1 5 25 125
    ```

12.  Dùng __substr__ để cắt cụm __because because because__ từ câu sau:__'You cannot end a sentence with because because because is a conjunction'__

### Bài Tập: Cấp Độ 3

1. 'Yêu là điều tuyệt vời nhất trên thế giới này. Một số người đã tìm thấy tình yêu, một số vẫn đang tìm kiếm.' Đếm số lần xuất hiện từ __yêu__ trong câu này.
2. Dùng __match()__ để đếm số lần xuất hiện từ __because__ trong câu:__'You cannot end a sentence with because because because is a conjunction'__
3. Làm sạch văn bản sau và tìm từ xuất hiện nhiều nhất (gợi ý, dùng replace và biểu thức chính quy).

    ```js
        const sentence = '%I $am@% a %tea@cher%, &and& I lo%#ve %te@a@ching%;. The@re $is no@th@ing; &as& mo@re rewarding as educa@ting &and& @emp%o@weri@ng peo@ple. ;I found tea@ching m%o@re interesting tha@n any ot#her %jo@bs. %Do@es thi%s mo@tiv#ate yo@u to be a tea@cher!? %Th#is 30#Days&OfJavaScript &is al@so $the $resu@lt of &love& of tea&ching'
    ```

4. Tính tổng thu nhập hàng năm của người này bằng cách trích xuất số từ văn bản sau. 'He earns 5000 euro from salary per month, 10000 euro annual bonus, 15000 euro online courses per month.'

🎉 CHÚC MỪNG BẠN ! 🎉

[<< Ngày 1](../readMe.md) | [Ngày 3 >>](../03_Day_Booleans_operators_date/03_booleans_operators_date.md)

