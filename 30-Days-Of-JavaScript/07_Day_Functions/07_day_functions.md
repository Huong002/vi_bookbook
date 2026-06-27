<div align="center">
  <h1> 30 Ngày JavaScript: Hàm (Functions)</h1>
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

[<< Ngày 6](../06_Day_Loops/06_day_loops.md) | [Ngày 8 >>](../08_Day_Objects/08_day_objects.md)

![Thirty Days Of JavaScript](../images/banners/day_1_7.png)

- [📔 Ngày 7](#-ngày-7)
  - [Hàm (Functions)](#hàm-functions)
    - [Khai báo hàm (Function Declaration)](#khai-báo-hàm-function-declaration)
    - [Hàm không có tham số và trả về](#hàm-không-có-tham-số-và-trả-về)
    - [Hàm trả về giá trị](#hàm-trả-về-giá-trị)
    - [Hàm có tham số](#hàm-có-tham-số)
    - [Hàm có hai tham số](#hàm-có-hai-tham-số)
    - [Hàm có nhiều tham số](#hàm-có-nhiều-tham-số)
    - [Hàm với số lượng tham số không giới hạn](#hàm-với-số-lượng-tham-số-không-giới-hạn)
      - [Số lượng tham số không giới hạn trong hàm thường](#số-lượng-tham-số-không-giới-hạn-trong-hàm-thường)
      - [Số lượng tham số không giới hạn trong arrow function](#số-lượng-tham-số-không-giới-hạn-trong-arrow-function)
    - [Hàm ẩn danh (Anonymous Function)](#hàm-ẩn-danh-anonymous-function)
    - [Hàm biểu thức (Expression Function)](#hàm-biểu-thức-expression-function)
    - [Hàm tự gọi (Self Invoking Functions)](#hàm-tự-gọi-self-invoking-functions)
    - [Arrow Function](#arrow-function)
    - [Hàm với tham số mặc định](#hàm-với-tham-số-mặc-định)
    - [So sánh khai báo hàm và Arrow function](#so-sánh-khai-báo-hàm-và-arrow-function)
  - [💻 Bài tập](#-bài-tập)
    - [Bài tập: Cấp độ 1](#bài-tập-cấp-độ-1)
    - [Bài tập: Cấp độ 2](#bài-tập-cấp-độ-2)
    - [Bài tập: Cấp độ 3](#bài-tập-cấp-độ-3)

# 📔 Ngày 7

## Hàm (Functions)

Cho đến nay chúng ta đã thấy nhiều hàm dựng sẵn của JavaScript. Trong phần này, chúng ta sẽ tập trung vào hàm tự định nghĩa. Hàm là gì? Trước khi bắt đầu tạo hàm, hãy hiểu hàm là gì và tại sao chúng ta cần hàm?

Hàm là một khối mã có thể tái sử dụng hoặc các câu lệnh lập trình được thiết kế để thực hiện một nhiệm vụ nhất định.
Hàm được khai báo bằng từ khóa function, theo sau là tên hàm, tiếp theo là dấu ngoặc đơn (). Dấu ngoặc đơn có thể nhận tham số. Nếu hàm nhận tham số thì khi gọi sẽ truyền đối số. Hàm cũng có thể nhận tham số mặc định. Để lưu dữ liệu vào hàm, hàm phải trả về một kiểu dữ liệu nhất định. Để lấy giá trị, chúng ta gọi hoặc thực thi hàm.
Hàm giúp mã:

- sạch và dễ đọc
- tái sử dụng
- dễ kiểm thử

Hàm có thể được khai báo hoặc tạo theo một số cách:

- _Hàm khai báo_
- _Hàm biểu thức_
- _Hàm ẩn danh_
- _Arrow function_

### Khai báo hàm (Function Declaration)

Hãy xem cách khai báo hàm và cách gọi hàm.

```js
//khai báo hàm không có tham số
function functionName() {
  // code goes here
}
functionName() // gọi hàm bằng tên và dấu ngoặc đơn
```

### Hàm không có tham số và trả về

Hàm có thể được khai báo mà không có tham số.

**Ví dụ:**

```js
// hàm không có tham số, hàm tính bình phương số
function square() {
  let num = 2
  let sq = num * num
  console.log(sq)
}

square() // 4

// hàm không có tham số
function addTwoNumbers() {
  let numOne = 10
  let numTwo = 20
  let sum = numOne + numTwo

  console.log(sum)
}

addTwoNumbers() // hàm phải được gọi bằng tên để thực thi 
```

```js
  function printFullName (){
      let firstName = 'Asabeneh'
      let lastName = 'Yetayeh'
      let space = ' '
      let fullName = firstName + space + lastName
      console.log(fullName)
}

printFullName() // gọi hàm
```

### Hàm trả về giá trị

Hàm cũng có thể trả về giá trị, nếu hàm không trả về giá trị thì giá trị của hàm là undefined. Hãy viết lại các hàm trên với return. Từ giờ, chúng ta sẽ trả về giá trị thay vì in ra.

```js
function printFullName (){
      let firstName = 'Asabeneh'
      let lastName = 'Yetayeh'
      let space = ' '
      let fullName = firstName + space + lastName
      return fullName
}
console.log(printFullName())
```

```js

  function addTwoNumbers() {
      let numOne = 2
      let numTwo = 3
      let total = numOne + numTwo
      return total

  }

console.log(addTwoNumbers())
```

### Hàm có tham số

Trong hàm, chúng ta có thể truyền các kiểu dữ liệu khác nhau (số, chuỗi, boolean, object, function) làm tham số.

```js
// hàm với một tham số
function functionName(parm1) {
  //code goes her
}
functionName(parm1) // khi gọi cần truyền một đối số

function areaOfCircle(r) {
  let area = Math.PI * r * r
  return area
}

console.log(areaOfCircle(10)) // gọi với một đối số

function square(number) {
  return number * number
}

console.log(square(10))
```

### Hàm có hai tham số

```js
// hàm với hai tham số
function functionName(parm1, parm2) {
  //code goes her
}
functionName(parm1, parm2) // khi gọi cần truyền hai đối số
// Hàm không có tham số thì không nhận đầu vào, hãy tạo hàm có tham số
function sumTwoNumbers(numOne, numTwo) {
  let sum = numOne + numTwo
  console.log(sum)
}
sumTwoNumbers(10, 20) // gọi hàm
// Nếu hàm không trả về thì không lưu dữ liệu, nên nên trả về

function sumTwoNumbers(numOne, numTwo) {
  let sum = numOne + numTwo
  return sum
}

console.log(sumTwoNumbers(10, 20))
function printFullName(firstName, lastName) {
  return `${firstName} ${lastName}`
}
console.log(printFullName('Asabeneh', 'Yetayeh'))
```

### Hàm có nhiều tham số

```js
// hàm với nhiều tham số
function functionName(parm1, parm2, parm3,...){
  //code goes here
}
functionName(parm1,parm2,parm3,...) // khi gọi cần truyền ba đối số


// hàm này nhận mảng làm tham số và tính tổng các số trong mảng
function sumArrayValues(arr) {
  let sum = 0;
  for (let i = 0; i < arr.length; i++) {
    sum = sum + arr[i];
  }
  return sum;
}
const numbers = [1, 2, 3, 4, 5];
    //gọi hàm
console.log(sumArrayValues(numbers));


    const areaOfCircle = (radius) => {
      let area = Math.PI * radius * radius;
      return area;
    }
console.log(areaOfCircle(10))

```

### Hàm với số lượng tham số không giới hạn

Đôi khi chúng ta không biết người dùng sẽ truyền bao nhiêu đối số. Vì vậy, chúng ta cần biết cách viết hàm nhận số lượng đối số không giới hạn. Cách làm có sự khác biệt giữa hàm khai báo (hàm thường) và arrow function. Hãy xem ví dụ cả hai.

#### Số lượng tham số không giới hạn trong hàm thường

 Hàm khai báo cung cấp một đối tượng arguments dạng mảng trong phạm vi hàm. Bất cứ gì truyền vào đều có thể truy cập qua arguments trong hàm. Ví dụ:

 ```js
// Truy cập đối tượng arguments
​
function sumAllNums() {
  console.log(arguments)
}

sumAllNums(1, 2, 3, 4)
// Arguments(4) [1, 2, 3, 4, callee: ƒ, Symbol(Symbol.iterator): ƒ]

```

```js
// hàm khai báo
​
function sumAllNums() {
  let sum = 0
  for (let i = 0; i < arguments.length; i++) {
    sum += arguments[i]
  }
  return sum
}

console.log(sumAllNums(1, 2, 3, 4)) // 10
console.log(sumAllNums(10, 20, 13, 40, 10))  // 93
console.log(sumAllNums(15, 20, 30, 25, 10, 33, 40))  // 173
```

#### Số lượng tham số không giới hạn trong arrow function

 Arrow function không có đối tượng arguments trong phạm vi hàm. Để thực hiện hàm nhận số lượng đối số không giới hạn trong arrow function, chúng ta dùng toán tử spread theo sau là tên tham số. Mọi đối số truyền vào sẽ thành mảng. Ví dụ:

 ```js
// Truy cập đối tượng arguments
​
const sumAllNums = (...args) => {
  // console.log(arguments), không có arguments trong arrow function
  // thay vào đó dùng tham số với spread (...)
  console.log(args)
}

sumAllNums(1, 2, 3, 4)
// [1, 2, 3, 4]

```

```js
// hàm khai báo
​
const sumAllNums = (...args) => {
  let sum = 0
  for (const element of args) {
    sum += element
  }
  return sum
}

console.log(sumAllNums(1, 2, 3, 4)) // 10
console.log(sumAllNums(10, 20, 13, 40, 10))  // 93
console.log(sumAllNums(15, 20, 30, 25, 10, 33, 40))  // 173
```

### Hàm ẩn danh (Anonymous Function)

Hàm ẩn danh hoặc không có tên

```js
const anonymousFun = function() {
  console.log(
    'Tôi là hàm ẩn danh và giá trị của tôi được lưu trong anonymousFun'
  )
}
```

### Hàm biểu thức (Expression Function)

Hàm biểu thức là hàm ẩn danh. Sau khi tạo hàm không tên, chúng ta gán nó cho biến. Để trả về giá trị từ hàm, chúng ta gọi biến đó. Xem ví dụ dưới đây.

```js

// Hàm biểu thức
const square = function(n) {
  return n * n
}

console.log(square(2)) // -> 4
```

### Hàm tự gọi (Self Invoking Functions)

Hàm tự gọi là hàm ẩn danh không cần gọi để trả về giá trị.

```js
(function(n) {
  console.log(n * n)
})(2) // 4, nếu muốn trả về và lưu dữ liệu, làm như dưới

let squaredNum = (function(n) {
  return n * n
})(10)

console.log(squaredNum)
```

### Arrow Function

Arrow function là cách viết hàm thay thế, tuy nhiên khai báo hàm và arrow function có một số khác biệt nhỏ.

Arrow function dùng dấu mũi tên thay cho từ khóa *function* để khai báo hàm. Hãy xem cả hai cách.

```js
// Đây là cách viết hàm thường
// Chuyển sang arrow function
function square(n) {
  return n * n
}

console.log(square(2)) // 4

const square = n => {
  return n * n
}

console.log(square(2))  // -> 4

// nếu chỉ có một dòng, có thể viết như sau, trả về tường minh
const square = n => n * n  // -> 4
```

```js
const changeToUpperCase = arr => {
  const newArr = []
  for (const element of arr) {
    newArr.push(element.toUpperCase())
  }
  return newArr
}

const countries = ['Finland', 'Sweden', 'Norway', 'Denmark', 'Iceland']
console.log(changeToUpperCase(countries))

// ["FINLAND", "SWEDEN", "NORWAY", "DENMARK", "ICELAND"]
```

```js
const printFullName = (firstName, lastName) => {
  return `${firstName} ${lastName}`
}

console.log(printFullName('Asabeneh', 'Yetayeh'))
```

Hàm trên chỉ có câu lệnh return, nên có thể viết tường minh như sau.

```js
const printFullName = (firstName, lastName) => `${firstName} ${lastName}`

console.log(printFullName('Asabeneh', 'Yetayeh'))
```

### Hàm với tham số mặc định

Đôi khi chúng ta truyền giá trị mặc định cho tham số, khi gọi hàm nếu không truyền đối số thì giá trị mặc định sẽ được dùng. Cả khai báo hàm và arrow function đều có thể có giá trị mặc định.

```js
// cú pháp
// Khai báo hàm
function functionName(param = value) {
  //codes
}

// Gọi hàm
functionName()
functionName(arg)
```

**Ví dụ:**

```js
function greetings(name = 'Peter') {
  let message = `${name}, chào mừng đến với 30 Ngày JavaScript!`
  return message
}

console.log(greetings())
console.log(greetings('Asabeneh'))
```

```js
function generateFullName(firstName = 'Asabeneh', lastName = 'Yetayeh') {
  let space = ' '
  let fullName = firstName + space + lastName
  return fullName
}

console.log(generateFullName())
console.log(generateFullName('David', 'Smith'))
```

```js
function calculateAge(birthYear, currentYear = 2019) {
  let age = currentYear - birthYear
  return age
}

console.log('Tuổi: ', calculateAge(1819))
```

```js
function weightOfObject(mass, gravity = 9.81) {
  let weight = mass * gravity + ' N' // giá trị phải chuyển sang chuỗi trước
  return weight
}

console.log('Trọng lượng vật thể (Newton): ', weightOfObject(100)) // 9.81 là trọng lực trên Trái Đất
console.log('Trọng lượng vật thể (Newton): ', weightOfObject(100, 1.62)) // trọng lực trên Mặt Trăng
```

Hãy xem cách viết các hàm trên bằng arrow function

```js
// cú pháp
// Khai báo hàm
const functionName = (param = value) => {
  //codes
}

// Gọi hàm
functionName()
functionName(arg)
```

**Ví dụ:**

```js
const greetings = (name = 'Peter') => {
  let message = name + ', chào mừng đến với 30 Ngày JavaScript!'
  return message
}

console.log(greetings())
console.log(greetings('Asabeneh'))
```

```js
const generateFullName = (firstName = 'Asabeneh', lastName = 'Yetayeh') => {
  let space = ' '
  let fullName = firstName + space + lastName
  return fullName
}

console.log(generateFullName())
console.log(generateFullName('David', 'Smith'))
```

```js

const calculateAge = (birthYear, currentYear = 2019) => currentYear - birthYear
console.log('Tuổi: ', calculateAge(1819))
```

```js
const weightOfObject = (mass, gravity = 9.81) => mass * gravity + ' N'
  
console.log('Trọng lượng vật thể (Newton): ', weightOfObject(100)) // 9.81 là trọng lực trên Trái Đất
console.log('Trọng lượng vật thể (Newton): ', weightOfObject(100, 1.62)) // trọng lực trên Mặt Trăng
```

### So sánh khai báo hàm và Arrow function

Sẽ được trình bày ở phần khác.

🌕 Bạn là ngôi sao đang lên, giờ bạn đã biết về hàm. Bạn đã hoàn thành thử thách ngày 7 và tiến thêm một bước trên con đường vĩ đại. Hãy luyện tập thêm các bài tập dưới đây.



## 💻 Bài tập

### Bài tập: Cấp độ 1

1. Khai báo hàm _fullName_ và in ra họ tên đầy đủ của bạn.
2. Khai báo hàm _fullName_ nhận firstName, lastName làm tham số và trả về họ tên đầy đủ.
3. Khai báo hàm _addNumbers_ nhận hai tham số và trả về tổng.
4. Diện tích hình chữ nhật được tính như sau: _area = length x width_. Viết hàm tính _areaOfRectangle_.
5. Chu vi hình chữ nhật được tính như sau: _perimeter= 2x(length + width)_. Viết hàm tính _perimeterOfRectangle_.
6. Thể tích hình hộp chữ nhật được tính như sau: _volume = length x width x height_. Viết hàm tính _volumeOfRectPrism_.
7. Diện tích hình tròn được tính như sau: _area = π x r x r_. Viết hàm tính _areaOfCircle_
8. Chu vi hình tròn được tính như sau: _circumference = 2πr_. Viết hàm tính _circumOfCircle_
9. Khối lượng riêng được tính như sau:_density= mass/volume_. Viết hàm tính _density_.
10. Vận tốc được tính bằng tổng quãng đường chia cho tổng thời gian. Viết hàm tính vận tốc _speed_.
11. Trọng lượng được tính như sau: _weight = mass x gravity_. Viết hàm tính _weight_.
12. Nhiệt độ oC chuyển sang oF theo công thức: _oF = (oC x 9/5) + 32_. Viết hàm chuyển oC sang oF _convertCelsiusToFahrenheit_.
13. Chỉ số BMI được tính như sau: _bmi = cân nặng (Kg) / (chiều cao x chiều cao) (m2)_. Viết hàm tính _bmi_. BMI dùng để phân loại nhóm cân nặng ở người lớn từ 20 tuổi trở lên. Kiểm tra nếu người đó thuộc nhóm _gầy, bình thường, thừa cân_ hoặc _béo phì_ dựa trên thông tin dưới đây.

    - Áp dụng cho cả nam và nữ.
    - _Gầy_: BMI < 18.5
    - _Bình thường_: BMI từ 18.5 đến 24.9
    - _Thừa cân_: BMI từ 25 đến 29.9
    - _Béo phì_: BMI từ 30 trở lên

14. Viết hàm _checkSeason_, nhận tham số tháng và trả về mùa: Thu, Đông, Xuân hoặc Hạ.
15. Math.max trả về đối số lớn nhất. Viết hàm findMax nhận ba đối số và trả về giá trị lớn nhất mà không dùng Math.max.

    ```js
    console.log(findMax(0, 10, 5))
    10
    console.log(findMax(0, -10, -2))
    0
    ```
  
### Bài tập: Cấp độ 2

1. Phương trình tuyến tính được tính như sau: _ax + by + c = 0_. Viết hàm tính giá trị phương trình tuyến tính, _solveLinEquation_.
1. Phương trình bậc hai được tính như sau: _ax2 + bx + c = 0_. Viết hàm tính giá trị hoặc các giá trị của phương trình bậc hai, _solveQuadEquation_.

    ```js
    console.log(solveQuadratic()) // {0}
    console.log(solveQuadratic(1, 4, 4)) // {-2}
    console.log(solveQuadratic(1, -1, -2)) // {2, -1}
    console.log(solveQuadratic(1, 7, 12)) // {-3, -4}
    console.log(solveQuadratic(1, 0, -4)) //{2, -2}
    console.log(solveQuadratic(1, -1, 0)) //{1, 0}
    ```

1. Khai báo hàm _printArray_. Nhận mảng làm tham số và in ra từng giá trị của mảng.
1. Viết hàm _showDateTime_ hiển thị thời gian theo định dạng: 08/01/2020 04:08 dùng đối tượng Date.

    ```sh
    showDateTime()
    08/01/2020 04:08
    ```

1. Khai báo hàm _swapValues_. Hàm này hoán đổi giá trị x và y.

    ```js
    swapValues(3, 4) // x => 4, y=>3
    swapValues(4, 5) // x = 5, y = 4
    ```

1. Khai báo hàm _reverseArray_. Nhận mảng làm tham số và trả về mảng đảo ngược (không dùng method).

    ```js
    console.log(reverseArray([1, 2, 3, 4, 5]))
    //[5, 4, 3, 2, 1]
    console.log(reverseArray(['A', 'B', 'C']))
    //['C', 'B', 'A']
    ```

1. Khai báo hàm _capitalizeArray_. Nhận mảng làm tham số và trả về mảng đã chuyển chữ hoa.
1. Khai báo hàm _addItem_. Nhận tham số item và trả về mảng sau khi thêm item
1. Khai báo hàm _removeItem_. Nhận tham số index và trả về mảng sau khi xóa item
1. Khai báo hàm _sumOfNumbers_. Nhận tham số number và cộng tất cả các số trong khoảng đó.
1. Khai báo hàm _sumOfOdds_. Nhận tham số number và cộng tất cả số lẻ trong khoảng đó.
1. Khai báo hàm _sumOfEven_. Nhận tham số number và cộng tất cả số chẵn trong khoảng đó.
1. Khai báo hàm evensAndOdds . Nhận số nguyên dương làm tham số và đếm số lượng số chẵn và lẻ.

    ```sh
    evensAndOdds(100);
    Số lượng số lẻ là 50.
    Số lượng số chẵn là 51.
    ```

1. Viết hàm nhận bất kỳ số lượng đối số nào và trả về tổng các đối số

    ```js
    sum(1, 2, 3) // -> 6
    sum(1, 2, 3, 4) // -> 10
    ```

1. Viết hàm sinh _randomUserIp_.
1. Viết hàm sinh _randomMacAddress_
1. Khai báo hàm _randomHexaNumberGenerator_. Khi gọi hàm này sẽ sinh số hexa ngẫu nhiên. Hàm trả về số hexa.

    ```sh
    console.log(randomHexaNumberGenerator());
    '#ee33df'
    ```

1. Khai báo hàm _userIdGenerator_. Khi gọi hàm này sẽ sinh id gồm 7 ký tự. Hàm trả về id.

    ```sh
    console.log(userIdGenerator());
    41XTDbE
    ```

### Bài tập: Cấp độ 3

1. Sửa hàm _userIdGenerator_. Khai báo hàm _userIdGeneratedByUser_. Không nhận tham số nhưng nhận hai input qua prompt(). Một input là số ký tự, input còn lại là số lượng id cần sinh.

    ```sh
    userIdGeneratedByUser()
    'kcsy2
    SMFYb
    bWmeq
    ZXOYh
    2Rgxf
    '
    userIdGeneratedByUser()
    '1GCSgPLMaBAVQZ26
    YD7eFwNQKNs7qXaT
    ycArC5yrRupyG00S
    UbGxOFI7UXSWAyKN
    dIV0SSUTgAdKwStr
    '
    ```

1. Viết hàm _rgbColorGenerator_ sinh màu rgb.

    ```sh
    rgbColorGenerator()
    rgb(125,244,255)
    ```

1. Viết hàm **_arrayOfHexaColors_** trả về số lượng màu hexa bất kỳ trong mảng.
1. Viết hàm **_arrayOfRgbColors_** trả về số lượng màu RGB bất kỳ trong mảng.
1. Viết hàm **_convertHexaToRgb_** chuyển màu hexa sang rgb và trả về màu rgb.
1. Viết hàm **_convertRgbToHexa_** chuyển màu rgb sang hexa và trả về màu hexa.
1. Viết hàm **_generateColors_** có thể sinh số lượng màu hexa hoặc rgb bất kỳ.

    ```js
    console.log(generateColors('hexa', 3)) // ['#a3e12f', '#03ed55', '#eb3d2b']
    console.log(generateColors('hexa', 1)) // '#b334ef'
    console.log(generateColors('rgb', 3)) // ['rgb(5, 55, 175)', 'rgb(50, 105, 100)', 'rgb(15, 26, 80)']
    console.log(generateColors('rgb', 1)) // 'rgb(33,79, 176)'
    ```

1. Gọi hàm _shuffleArray_, nhận mảng làm tham số và trả về mảng đã xáo trộn
1. Gọi hàm _factorial_, nhận số nguyên làm tham số và trả về giai thừa của số đó
1. Gọi hàm _isEmpty_, nhận tham số và kiểm tra có rỗng không
1. Gọi hàm _sum_, nhận bất kỳ số lượng đối số nào và trả về tổng.
1. Viết hàm _sumOfArrayItems_, nhận mảng làm tham số và trả về tổng các phần tử. Kiểm tra nếu tất cả phần tử là số. Nếu không trả về thông báo hợp lý.
1. Viết hàm _average_, nhận mảng làm tham số và trả về giá trị trung bình các phần tử. Kiểm tra nếu tất cả phần tử là số. Nếu không trả về thông báo hợp lý.
1. Viết hàm _modifyArray_ nhận mảng làm tham số và sửa phần tử thứ 5 của mảng rồi trả về mảng. Nếu mảng có độ dài nhỏ hơn 5 thì trả về 'Không tìm thấy'.

    ```js
    console.log(modifyArray(['Avocado', 'Tomato', 'Potato','Mango', 'Lemon','Carrot']);
    ```

    ```sh
    ['Avocado', 'Tomato', 'Potato','Mango', 'LEMON', 'Carrot']
    ```

    ```js
    console.log(modifyArray(['Google', 'Facebook','Apple', 'Amazon','Microsoft',  'IBM']);
    ```

    ```sh
    ['Google', 'Facebook','Apple', 'Amazon','MICROSOFT',  'IBM']
    ```

    ```js
    console.log(modifyArray(['Google', 'Facebook','Apple', 'Amazon']);
    ```

    ```sh
      'Không tìm thấy'
    ```

1. Viết hàm _isPrime_, kiểm tra số nguyên tố.
1. Viết hàm kiểm tra tất cả phần tử trong mảng có duy nhất không.
1. Viết hàm kiểm tra tất cả phần tử trong mảng cùng kiểu dữ liệu.
1. Tên biến JavaScript không hỗ trợ ký tự đặc biệt trừ \$ hoặc \_. Viết hàm **isValidVariable** kiểm tra biến hợp lệ hay không.
1. Viết hàm trả về mảng gồm 7 số ngẫu nhiên trong khoảng 0-9. Tất cả số phải duy nhất.

    ```js
    sevenRandomNumbers()
    [(1, 4, 5, 7, 9, 8, 0)]
    ```

1. Viết hàm reverseCountries, nhận mảng countries, sao chép mảng và trả về mảng đảo ngược

🎉 CHÚC MỪNG BẠN ! 🎉

[<< Ngày 6](../06_Day_Loops/06_day_loops.md) | [Ngày 8 >>](../08_Day_Objects/08_day_objects.md)