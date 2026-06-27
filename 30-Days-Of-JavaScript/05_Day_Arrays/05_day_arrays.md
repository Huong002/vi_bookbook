<div align="center">
  <h1> 30 Ngày JavaScript: Mảng</h1>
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

[<< Ngày 4](../04_Day_Conditionals/04_day_conditionals.md) | [Ngày 6 >>](../06_Day_Loops/06_day_loops.md)

![Ngày 5](../images/banners/day_1_5.png)

- [📔 Ngày 5](#-ngày-5)
  - [Mảng](#mảng)
    - [Cách tạo một mảng rỗng](#cách-tạo-một-mảng-rỗng)
    - [Cách tạo mảng với giá trị](#cách-tạo-mảng-với-giá-trị)
    - [Tạo mảng bằng split](#tạo-mảng-bằng-split)
    - [Truy cập phần tử mảng bằng chỉ số](#truy-cập-phần-tử-mảng-bằng-chỉ-số)
    - [Thay đổi phần tử mảng](#thay-đổi-phần-tử-mảng)
    - [Các phương thức thao tác mảng](#các-phương-thức-thao-tác-mảng)
      - [Array Constructor](#array-constructor)
      - [Tạo giá trị tĩnh với fill](#tạo-giá-trị-tĩnh-với-fill)
      - [Nối mảng bằng concat](#nối-mảng-bằng-concat)
      - [Lấy độ dài mảng](#lấy-độ-dài-mảng)
      - [Lấy chỉ số phần tử trong mảng](#lấy-chỉ-số-phần-tử-trong-mảng)
      - [Lấy chỉ số cuối cùng của phần tử trong mảng](#lấy-chỉ-số-cuối-cùng-của-phần-tử-trong-mảng)
      - [Kiểm tra mảng](#kiểm-tra-mảng)
      - [Chuyển mảng thành chuỗi](#chuyển-mảng-thành-chuỗi)
      - [Nối các phần tử mảng](#nối-các-phần-tử-mảng)
      - [Cắt phần tử mảng bằng slice](#cắt-phần-tử-mảng-bằng-slice)
      - [Phương thức splice trong mảng](#phương-thức-splice-trong-mảng)
      - [Thêm phần tử vào mảng bằng push](#thêm-phần-tử-vào-mảng-bằng-push)
      - [Xóa phần tử cuối bằng pop](#xóa-phần-tử-cuối-bằng-pop)
      - [Xóa phần tử đầu mảng](#xóa-phần-tử-đầu-mảng)
      - [Thêm phần tử vào đầu mảng](#thêm-phần-tử-vào-đầu-mảng)
      - [Đảo ngược thứ tự mảng](#đảo-ngược-thứ-tự-mảng)
      - [Sắp xếp phần tử trong mảng](#sắp-xếp-phần-tử-trong-mảng)
    - [Mảng của các mảng](#mảng-của-các-mảng)
  - [💻 Bài tập](#-bài-tập)
    - [Bài tập: Cấp độ 1](#bài-tập-cấp-độ-1)
    - [Bài tập: Cấp độ 2](#bài-tập-cấp-độ-2)
    - [Bài tập: Cấp độ 3](#bài-tập-cấp-độ-3)

# 📔 Ngày 5

## Mảng

Khác với biến, một mảng có thể lưu trữ _nhiều giá trị_. Mỗi giá trị trong mảng có một _chỉ số_, và mỗi chỉ số có _một địa chỉ trong bộ nhớ_. Mỗi giá trị có thể được truy cập bằng _chỉ số_ của nó. Chỉ số của mảng bắt đầu từ _0_, và chỉ số của phần tử cuối cùng sẽ nhỏ hơn một đơn vị so với độ dài của mảng.

Mảng là một tập hợp các kiểu dữ liệu khác nhau, có thứ tự và có thể thay đổi (có thể chỉnh sửa). Mảng cho phép lưu trữ các phần tử trùng lặp và các kiểu dữ liệu khác nhau. Một mảng có thể rỗng, hoặc có các giá trị kiểu dữ liệu khác nhau.

### Cách tạo một mảng rỗng

Trong JavaScript, chúng ta có thể tạo mảng theo nhiều cách khác nhau. Hãy xem các cách tạo mảng dưới đây.
Rất phổ biến khi sử dụng _const_ thay vì _let_ để khai báo biến mảng. Nếu bạn dùng const nghĩa là bạn không sử dụng lại tên biến đó.

- Sử dụng Array constructor

```js
// cú pháp
const arr = Array()
// hoặc
// let arr = new Array()
console.log(arr) // []
```

- Sử dụng dấu ngoặc vuông ([])

```js
// cú pháp
// Đây là cách được khuyến nghị nhất để tạo một danh sách rỗng
const arr = []
console.log(arr)
```

### Cách tạo mảng với giá trị

Mảng với giá trị khởi tạo. Chúng ta dùng thuộc tính _length_ để lấy độ dài của mảng.

```js
const numbers = [0, 3.14, 9.81, 37, 98.6, 100] // mảng số
const fruits = ['banana', 'orange', 'mango', 'lemon'] // mảng chuỗi, trái cây
const vegetables = ['Tomato', 'Potato', 'Cabbage', 'Onion', 'Carrot'] // mảng chuỗi, rau củ
const animalProducts = ['milk', 'meat', 'butter', 'yoghurt'] // mảng chuỗi, sản phẩm động vật
const webTechs = ['HTML', 'CSS', 'JS', 'React', 'Redux', 'Node', 'MongDB'] // mảng công nghệ web
const countries = ['Finland', 'Denmark', 'Sweden', 'Norway', 'Iceland'] // mảng chuỗi, quốc gia

// In ra mảng và độ dài của nó

console.log('Numbers:', numbers)
console.log('Number of numbers:', numbers.length)

console.log('Fruits:', fruits)
console.log('Number of fruits:', fruits.length)

console.log('Vegetables:', vegetables)
console.log('Number of vegetables:', vegetables.length)

console.log('Animal products:', animalProducts)
console.log('Number of animal products:', animalProducts.length)

console.log('Web technologies:', webTechs)
console.log('Number of web technologies:', webTechs.length)

console.log('Countries:', countries)
console.log('Number of countries:', countries.length)
```

```sh
Numbers: [0, 3.14, 9.81, 37, 98.6, 100]
Number of numbers: 6
Fruits: ['banana', 'orange', 'mango', 'lemon']
Number of fruits: 4
Vegetables: ['Tomato', 'Potato', 'Cabbage', 'Onion', 'Carrot']
Number of vegetables: 5
Animal products: ['milk', 'meat', 'butter', 'yoghurt']
Number of animal products: 4
Web technologies: ['HTML', 'CSS', 'JS', 'React', 'Redux', 'Node', 'MongDB']
Number of web technologies: 7
Countries: ['Finland', 'Estonia', 'Denmark', 'Sweden', 'Norway']
Number of countries: 5
```

- Mảng có thể chứa các phần tử với kiểu dữ liệu khác nhau

```js
const arr = [
    'Asabeneh',
    250,
    true,
    { country: 'Finland', city: 'Helsinki' },
    { skills: ['HTML', 'CSS', 'JS', 'React', 'Python'] }
] // arr chứa các kiểu dữ liệu khác nhau
console.log(arr)
```

### Tạo mảng bằng split

Như đã thấy ở phần trước, chúng ta có thể tách một chuỗi tại các vị trí khác nhau và chuyển thành mảng. Hãy xem các ví dụ dưới đây.

```js
let js = 'JavaScript'
const charsInJavaScript = js.split('')

console.log(charsInJavaScript) // ["J", "a", "v", "a", "S", "c", "r", "i", "p", "t"]

let companiesString = 'Facebook, Google, Microsoft, Apple, IBM, Oracle, Amazon'
const companies = companiesString.split(',')

console.log(companies) // ["Facebook", " Google", " Microsoft", " Apple", " IBM", " Oracle", " Amazon"]
let txt =
  'I love teaching and empowering people. I teach HTML, CSS, JS, React, Python.'
const words = txt.split(' ')

console.log(words)
// chuỗi có ký tự đặc biệt, hãy nghĩ cách chỉ lấy từ
// ["I", "love", "teaching", "and", "empowering", "people.", "I", "teach", "HTML,", "CSS,", "JS,", "React,", "Python"]
```

### Truy cập phần tử mảng bằng chỉ số

Chúng ta truy cập từng phần tử trong mảng bằng chỉ số của nó. Chỉ số mảng bắt đầu từ 0. Hình dưới đây minh họa rõ chỉ số của từng phần tử trong mảng.

![arr index](../images/array_index.png)

```js
const fruits = ['banana', 'orange', 'mango', 'lemon']
let firstFruit = fruits[0] // truy cập phần tử đầu tiên bằng chỉ số

console.log(firstFruit) // banana

secondFruit = fruits[1]
console.log(secondFruit) // orange

let lastFruit = fruits[3]
console.log(lastFruit) // lemon
// Chỉ số cuối cùng có thể tính như sau

let lastIndex = fruits.length - 1
lastFruit = fruits[lastIndex]

console.log(lastFruit)  // lemon
```

```js
const numbers = [0, 3.14, 9.81, 37, 98.6, 100]  // tập hợp số

console.log(numbers.length)  // => biết kích thước mảng, là 6
console.log(numbers)         // -> [0, 3.14, 9.81, 37, 98.6, 100]
console.log(numbers[0])      //  -> 0
console.log(numbers[5])      //  -> 100

let lastIndex = numbers.length - 1;
console.log(numbers[lastIndex]) // -> 100
```

```js
const webTechs = [
  'HTML',
  'CSS',
  'JavaScript',
  'React',
  'Redux',
  'Node',
  'MongoDB'
] // Danh sách công nghệ web

console.log(webTechs)        // tất cả phần tử mảng
console.log(webTechs.length) // => biết kích thước mảng, là 7
console.log(webTechs[0])     //  -> HTML
console.log(webTechs[6])     //  -> MongoDB

let lastIndex = webTechs.length - 1
console.log(webTechs[lastIndex]) // -> MongoDB
```

```js
const countries = [
  'Albania',
  'Bolivia',
  'Canada',
  'Denmark',
  'Ethiopia',
  'Finland',
  'Germany',
  'Hungary',
  'Ireland',
  'Japan',
  'Kenya'
] // Danh sách quốc gia

console.log(countries)      // -> tất cả quốc gia trong mảng
console.log(countries[0])   //  -> Albania
console.log(countries[10])  //  -> Kenya

let lastIndex = countries.length - 1;
console.log(countries[lastIndex]) //  -> Kenya
```

```js
const shoppingCart = [
  'Milk',
  'Mango',
  'Tomato',
  'Potato',
  'Avocado',
  'Meat',
  'Eggs',
  'Sugar'
] // Danh sách sản phẩm thực phẩm

console.log(shoppingCart) // -> tất cả phần tử shoppingCart
console.log(shoppingCart[0]) //  -> Milk
console.log(shoppingCart[7]) //  -> Sugar

let lastIndex = shoppingCart.length - 1;
console.log(shoppingCart[lastIndex]) //  -> Sugar
```

### Thay đổi phần tử mảng

Mảng là kiểu dữ liệu có thể thay đổi. Sau khi tạo mảng, chúng ta có thể chỉnh sửa nội dung các phần tử.

```js
const numbers = [1, 2, 3, 4, 5]
numbers[0] = 10      // đổi 1 ở chỉ số 0 thành 10
numbers[1] = 20      // đổi 2 ở chỉ số 1 thành 20

console.log(numbers) // [10, 20, 3, 4, 5]

const countries = [
  'Albania',
  'Bolivia',
  'Canada',
  'Denmark',
  'Ethiopia',
  'Finland',
  'Germany',
  'Hungary',
  'Ireland',
  'Japan',
  'Kenya'
]

countries[0] = 'Afghanistan'  // Thay Albania bằng Afghanistan
let lastIndex = countries.length - 1
countries[lastIndex] = 'Korea' // Thay Kenya bằng Korea

console.log(countries)
```

```sh
["Afghanistan", "Bolivia", "Canada", "Denmark", "Ethiopia", "Finland", "Germany", "Hungary", "Ireland", "Japan", "Korea"]
```

### Các phương thức thao tác mảng

Có nhiều phương thức để thao tác với mảng. Đây là một số phương thức có sẵn để làm việc với mảng: _Array, length, concat, indexOf, slice, splice, join, toString, includes, lastIndexOf, isArray, fill, push, pop, shift, unshift_

#### Array Constructor

Array: Tạo một mảng.

```js
const arr = Array() // tạo mảng rỗng
console.log(arr)

const eightEmptyValues = Array(8) // tạo mảng có 8 giá trị rỗng
console.log(eightEmptyValues) // [empty x 8]
```

#### Tạo giá trị tĩnh với fill

fill: Điền tất cả phần tử mảng bằng một giá trị tĩnh

```js
const arr = Array() // tạo mảng rỗng
console.log(arr)

const eightXvalues = Array(8).fill('X') // tạo mảng 8 phần tử đều là 'X'
console.log(eightXvalues) // ['X', 'X','X','X','X','X','X','X']

const eight0values = Array(8).fill(0) // tạo mảng 8 phần tử đều là '0'
console.log(eight0values) // [0, 0, 0, 0, 0, 0, 0, 0]

const four4values = Array(4).fill(4) // tạo mảng 4 phần tử đều là '4'
console.log(four4values) // [4, 4, 4, 4]
```

#### Nối mảng bằng concat

concat: Nối hai mảng.

```js
const firstList = [1, 2, 3]
const secondList = [4, 5, 6]
const thirdList = firstList.concat(secondList)

console.log(thirdList) // [1, 2, 3, 4, 5, 6]
```

```js
const fruits = ['banana', 'orange', 'mango', 'lemon']                 // mảng trái cây
const vegetables = ['Tomato', 'Potato', 'Cabbage', 'Onion', 'Carrot'] // mảng rau củ
const fruitsAndVegetables = fruits.concat(vegetables)                 // nối hai mảng

console.log(fruitsAndVegetables)
```

```sh
["banana", "orange", "mango", "lemon", "Tomato", "Potato", "Cabbage", "Onion", "Carrot"]
```

#### Lấy độ dài mảng

Length: Biết kích thước của mảng

```js
const numbers = [1, 2, 3, 4, 5]
console.log(numbers.length) // -> 5 là kích thước mảng
```

#### Lấy chỉ số phần tử trong mảng

indexOf: Kiểm tra phần tử có tồn tại trong mảng không. Nếu có trả về chỉ số, nếu không trả về -1.

```js
const numbers = [1, 2, 3, 4, 5]

console.log(numbers.indexOf(5)) // -> 4
console.log(numbers.indexOf(0)) // -> -1
console.log(numbers.indexOf(1)) // -> 0
console.log(numbers.indexOf(6)) // -> -1
```

Kiểm tra phần tử có tồn tại trong mảng.

- Kiểm tra phần tử trong danh sách
  
```js
// kiểm tra banana có tồn tại trong mảng không

const fruits = ['banana', 'orange', 'mango', 'lemon']
let index = fruits.indexOf('banana')  // 0

if(index === -1){
   console.log('Phần tử này không tồn tại trong mảng')  
} else {
    console.log('Phần tử này có tồn tại trong mảng')
}
// Phần tử này có tồn tại trong mảng

// cũng có thể dùng toán tử ternary
index === -1 ? console.log('Phần tử này không tồn tại trong mảng'): console.log('Phần tử này có tồn tại trong mảng')

// kiểm tra avocado có tồn tại trong mảng không
let indexOfAvocado = fruits.indexOf('avocado')  // -1, nếu không tìm thấy trả về -1
if(indexOfAvocado === -1){
   console.log('Phần tử này không tồn tại trong mảng')  
} else {
    console.log('Phần tử này có tồn tại trong mảng')
}
// Phần tử này không tồn tại trong mảng
```

#### Lấy chỉ số cuối cùng của phần tử trong mảng

lastIndexOf: Trả về vị trí của phần tử cuối cùng trong mảng. Nếu tồn tại trả về chỉ số, nếu không trả về -1.

```js
const numbers = [1, 2, 3, 4, 5, 3, 1, 2]

console.log(numbers.lastIndexOf(2)) // 7
console.log(numbers.lastIndexOf(0)) // -1
console.log(numbers.lastIndexOf(1)) //  6
console.log(numbers.lastIndexOf(4)) //  3
console.log(numbers.lastIndexOf(6)) // -1
```

includes: Kiểm tra phần tử có tồn tại trong mảng không. Nếu có trả về true, nếu không trả về false.

```js
const numbers = [1, 2, 3, 4, 5]

console.log(numbers.includes(5)) // true
console.log(numbers.includes(0)) // false
console.log(numbers.includes(1)) // true
console.log(numbers.includes(6)) // false

const webTechs = [
  'HTML',
  'CSS',
  'JavaScript',
  'React',
  'Redux',
  'Node',
  'MongoDB'
] // Danh sách công nghệ web

console.log(webTechs.includes('Node'))  // true
console.log(webTechs.includes('C'))     // false
```

#### Kiểm tra mảng

Array.isArray: Kiểm tra kiểu dữ liệu có phải là mảng không

```js
const numbers = [1, 2, 3, 4, 5]
console.log(Array.isArray(numbers)) // true

const number = 100
console.log(Array.isArray(number)) // false
```

#### Chuyển mảng thành chuỗi

toString: Chuyển mảng thành chuỗi

```js
const numbers = [1, 2, 3, 4, 5]
console.log(numbers.toString()) // 1,2,3,4,5

const names = ['Asabeneh', 'Mathias', 'Elias', 'Brook']
console.log(names.toString()) // Asabeneh,Mathias,Elias,Brook
```

#### Nối các phần tử mảng

join: Dùng để nối các phần tử mảng, tham số truyền vào sẽ được nối giữa các phần tử và trả về chuỗi. Mặc định nối bằng dấu phẩy, nhưng có thể truyền tham số chuỗi khác.

```js
const numbers = [1, 2, 3, 4, 5]
console.log(numbers.join()) // 1,2,3,4,5

const names = ['Asabeneh', 'Mathias', 'Elias', 'Brook']

console.log(names.join()) // Asabeneh,Mathias,Elias,Brook
console.log(names.join('')) //AsabenehMathiasEliasBrook
console.log(names.join(' ')) //Asabeneh Mathias Elias Brook
console.log(names.join(', ')) //Asabeneh, Mathias, Elias, Brook
console.log(names.join(' # ')) //Asabeneh # Mathias # Elias # Brook

const webTechs = [
  'HTML',
  'CSS',
  'JavaScript',
  'React',
  'Redux',
  'Node',
  'MongoDB'
] // Danh sách công nghệ web

console.log(webTechs.join())       // "HTML,CSS,JavaScript,React,Redux,Node,MongoDB"
console.log(webTechs.join(' # '))  // "HTML # CSS # JavaScript # React # Redux # Node # MongoDB"
```

#### Cắt phần tử mảng bằng slice

Slice: Cắt nhiều phần tử trong khoảng. Nhận hai tham số: vị trí bắt đầu và kết thúc. Không bao gồm vị trí kết thúc.

```js
  const numbers = [1,2,3,4,5]

  console.log(numbers.slice()) // -> sao chép tất cả phần tử
  console.log(numbers.slice(0)) // -> sao chép tất cả phần tử
  console.log(numbers.slice(0, numbers.length)) // sao chép tất cả phần tử
  console.log(numbers.slice(1,4)) // -> [2,3,4] // không bao gồm vị trí kết thúc
```

#### Phương thức splice trong mảng

Splice: Nhận ba tham số: vị trí bắt đầu, số lượng phần tử cần xóa và số lượng phần tử cần thêm.

```js
  const numbers = [1, 2, 3, 4, 5]
  numbers.splice()
  console.log(numbers)                // -> xóa tất cả phần tử

```

```js
  const numbers = [1, 2, 3, 4, 5]
  numbers.splice(0,1)
  console.log(numbers)            // xóa phần tử đầu tiên
```

```js
  const numbers = [1, 2, 3, 4, 5, 6]
  numbers.splice(3, 3, 7, 8, 9)
  console.log(numbers.splice(3, 3, 7, 8, 9))  // -> [1, 2, 3, 7, 8, 9] //xóa ba phần tử và thay ba phần tử
```

#### Thêm phần tử vào mảng bằng push

Push: Thêm phần tử vào cuối mảng. Để thêm phần tử vào cuối mảng hiện có, dùng phương thức push.

```js
// cú pháp
const arr  = ['item1', 'item2','item3']
arr.push('new item')
console.log(arr)
// ['item1', 'item2','item3','new item']
```

```js
const numbers = [1, 2, 3, 4, 5]
numbers.push(6)
console.log(numbers) // -> [1,2,3,4,5,6]

numbers.pop() // -> xóa một phần tử cuối
console.log(numbers) // -> [1,2,3,4,5]
```

```js
let fruits = ['banana', 'orange', 'mango', 'lemon']
fruits.push('apple')
console.log(fruits)    // ['banana', 'orange', 'mango', 'lemon', 'apple']

fruits.push('lime')
console.log(fruits)   // ['banana', 'orange', 'mango', 'lemon', 'apple', 'lime']
```

#### Xóa phần tử cuối bằng pop

pop: Xóa phần tử cuối.

```js
const numbers = [1, 2, 3, 4, 5]
numbers.pop() // -> xóa một phần tử cuối
console.log(numbers) // -> [1,2,3,4]
```

#### Xóa phần tử đầu mảng

shift: Xóa một phần tử đầu mảng.

```js
const numbers = [1, 2, 3, 4, 5]
numbers.shift() // -> xóa một phần tử đầu
console.log(numbers) // -> [2,3,4,5]
```

#### Thêm phần tử vào đầu mảng

unshift: Thêm phần tử vào đầu mảng.

```js
const numbers = [1, 2, 3, 4, 5]
numbers.unshift(0) // -> thêm một phần tử đầu
console.log(numbers) // -> [0,1,2,3,4,5]
```

#### Đảo ngược thứ tự mảng

reverse: Đảo ngược thứ tự mảng.

```js
const numbers = [1, 2, 3, 4, 5]
numbers.reverse() // -> đảo ngược thứ tự mảng
console.log(numbers) // [5, 4, 3, 2, 1]

numbers.reverse()
console.log(numbers) // [1, 2, 3, 4, 5]
```

#### Sắp xếp phần tử trong mảng

sort: Sắp xếp phần tử mảng theo thứ tự tăng dần. Sort nhận một hàm callback, sẽ tìm hiểu cách dùng sort với callback ở phần sau.

```js
const webTechs = [
  'HTML',
  'CSS',
  'JavaScript',
  'React',
  'Redux',
  'Node',
  'MongoDB'
]

webTechs.sort()
console.log(webTechs) // ["CSS", "HTML", "JavaScript", "MongoDB", "Node", "React", "Redux"]

webTechs.reverse() // sau khi sắp xếp có thể đảo ngược
console.log(webTechs) // ["Redux", "React", "Node", "MongoDB", "JavaScript", "HTML", "CSS"]
```

### Mảng của các mảng

Mảng có thể lưu trữ các kiểu dữ liệu khác nhau, kể cả mảng. Hãy tạo mảng của các mảng

```js
const firstNums = [1, 2, 3]
const secondNums = [1, 4, 9]

const arrayOfArray =  [[1, 2, 3], [1, 2, 3]]
console.log(arrayOfArray[0]) // [1, 2, 3]

 const frontEnd = ['HTML', 'CSS', 'JS', 'React', 'Redux']
 const backEnd = ['Node','Express', 'MongoDB']
 const fullStack = [frontEnd, backEnd]
 console.log(fullStack)   // [["HTML", "CSS", "JS", "React", "Redux"], ["Node", "Express", "MongoDB"]]
 console.log(fullStack.length)  // 2
 console.log(fullStack[0])  // ["HTML", "CSS", "JS", "React", "Redux"]
 console.log(fullStack[1]) // ["Node", "Express", "MongoDB"]
```

🌕  Bạn rất chăm chỉ và đã hoàn thành thử thách ngày 5. Bạn đã tiến thêm 5 bước trên con đường vĩ đại. Hãy luyện tập thêm các bài tập cho trí não và cơ bắp.

## 💻 Bài tập

### Bài tập: Cấp độ 1

```js
const countries = [
  'Albania',
  'Bolivia',
  'Canada',
  'Denmark',
  'Ethiopia',
  'Finland',
  'Germany',
  'Hungary',
  'Ireland',
  'Japan',
  'Kenya'
]

const webTechs = [
  'HTML',
  'CSS',
  'JavaScript',
  'React',
  'Redux',
  'Node',
  'MongoDB'
]
```

1. Khai báo một mảng _rỗng_;
2. Khai báo một mảng có hơn 5 phần tử
3. Tìm độ dài của mảng
4. Lấy phần tử đầu, giữa và cuối của mảng
5. Khai báo mảng _mixedDataTypes_, chứa các kiểu dữ liệu khác nhau và tìm độ dài mảng. Kích thước mảng phải lớn hơn 5
6. Khai báo biến mảng tên itCompanies và gán giá trị ban đầu là Facebook, Google, Microsoft, Apple, IBM, Oracle và Amazon
7. In mảng bằng _console.log()_
8. In số lượng công ty trong mảng
9. In công ty đầu tiên, giữa và cuối
10. In từng công ty
11. Đổi tên từng công ty thành chữ hoa và in ra
12. In mảng thành câu: Facebook, Google, Microsoft, Apple, IBM,Oracle và Amazon là các công ty IT lớn.
13. Kiểm tra một công ty có tồn tại trong mảng itCompanies không. Nếu có trả về tên công ty, nếu không trả về _not found_
14. Lọc ra các công ty có nhiều hơn một chữ 'o' mà không dùng phương thức filter
15. Sắp xếp mảng bằng phương thức _sort()_
16. Đảo ngược mảng bằng phương thức _reverse()_
17. Cắt ra 3 công ty đầu tiên từ mảng
18. Cắt ra 3 công ty cuối cùng từ mảng
19. Cắt ra công ty hoặc các công ty giữa mảng
20. Xóa công ty IT đầu tiên khỏi mảng
21. Xóa công ty hoặc các công ty giữa mảng
22. Xóa công ty IT cuối cùng khỏi mảng
23. Xóa tất cả công ty IT

### Bài tập: Cấp độ 2

1. Tạo file countries.js riêng và lưu mảng countries vào file này, tạo file web_techs.js riêng và lưu mảng webTechs vào file này. Truy cập cả hai file trong file main.js
1. Đầu tiên xóa tất cả dấu câu và chuyển chuỗi thành mảng, đếm số từ trong mảng

    ```js
    let text =
    'I love teaching and empowering people. I teach HTML, CSS, JS, React, Python.'
    console.log(words)
    console.log(words.length)
    ```

    ```sh
    ["I", "love", "teaching", "and", "empowering", "people", "I", "teach", "HTML", "CSS", "JS", "React", "Python"]
  
    13
    ```

1. Với shopping cart sau, thêm, xóa, chỉnh sửa phần tử

    ```js
    const shoppingCart = ['Milk', 'Coffee', 'Tea', 'Honey']
    ```

   - thêm 'Meat' vào đầu shopping cart nếu chưa có
   - thêm Sugar vào cuối shopping cart nếu chưa có
   - xóa 'Honey' nếu bạn dị ứng với mật ong
   - đổi Tea thành 'Green Tea'
1. Trong mảng countries kiểm tra 'Ethiopia' có tồn tại không, nếu có in ra 'ETHIOPIA'. Nếu không có thì thêm vào danh sách.
1. Trong mảng webTechs kiểm tra Sass có tồn tại không, nếu có in ra 'Sass là CSS preprocess'. Nếu không có thì thêm Sass vào mảng và in ra mảng.
1. Nối hai biến sau và lưu vào biến fullStack.

    ```js
    const frontEnd = ['HTML', 'CSS', 'JS', 'React', 'Redux']
    const backEnd = ['Node','Express', 'MongoDB']
  
    console.log(fullStack)
    ```

    ```sh
    ["HTML", "CSS", "JS", "React", "Redux", "Node", "Express", "MongoDB"]
    ```

### Bài tập: Cấp độ 3

1. Sau đây là mảng tuổi của 10 học sinh:

    ```js
    const ages = [19, 22, 19, 24, 20, 25, 26, 24, 25, 24]
    ```

    - Sắp xếp mảng và tìm tuổi nhỏ nhất, lớn nhất
    - Tìm tuổi trung vị (một phần tử giữa hoặc hai phần tử giữa chia đôi)
    - Tìm tuổi trung bình (tổng các phần tử chia số phần tử)
    - Tìm khoảng tuổi (tuổi lớn nhất trừ tuổi nhỏ nhất)
    - So sánh giá trị (min - trung bình) và (max - trung bình), dùng phương thức _abs()_
1. Cắt ra 10 quốc gia đầu tiên từ [mảng countries](https://github.com/Asabeneh/30DaysOfJavaScript/tree/master/data/countries.js)
1. Tìm quốc gia giữa trong [mảng countries](https://github.com/Asabeneh/30DaysOfJavaScript/tree/master/data/countries.js)
2. Chia mảng countries thành hai mảng bằng nhau nếu là số chẵn. Nếu không thì mảng đầu nhiều hơn một quốc gia.
  
🎉 XIN CHÚC MỪNG ! 🎉

[<< Ngày 4](../04_Day_Conditionals/04_day_Conditionals.md) | [Ngày 6 >>](../06_Day_Loops/06_day_loops.md)

