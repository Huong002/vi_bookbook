<div align="center">
  <h1> 30 Ngày JavaScript: Đối tượng</h1>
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

[<< Ngày 7](../07_Day_Functions/07_day_functions.md) | [Ngày 9 >>](../09_Day_Higher_order_functions/09_day_higher_order_functions.md)

![Thirty Days Of JavaScript](../images/banners/day_1_8.png)

- [📔 Ngày 8](#-ngày-8)
  - [Phạm vi (Scope)](#phạm-vi)
    - [Đối tượng Window Global](#đối-tượng-window-global)
    - [Phạm vi toàn cục (Global scope)](#phạm-vi-toàn-cục)
    - [Phạm vi cục bộ (Local scope)](#phạm-vi-cục-bộ)
  - [📔 Đối tượng](#-đối-tượng)
    - [Tạo một đối tượng rỗng](#tạo-một-đối-tượng-rỗng)
    - [Tạo đối tượng với giá trị](#tạo-đối-tượng-với-giá-trị)
    - [Lấy giá trị từ đối tượng](#lấy-giá-trị-từ-đối-tượng)
    - [Tạo phương thức cho đối tượng](#tạo-phương-thức-cho-đối-tượng)
    - [Thêm key mới cho đối tượng](#thêm-key-mới-cho-đối-tượng)
    - [Các phương thức của đối tượng](#các-phương-thức-của-đối-tượng)
      - [Lấy key bằng Object.keys()](#lấy-key-bằng-objectkeys)
      - [Lấy value bằng Object.values()](#lấy-value-bằng-objectvalues)
      - [Lấy key và value bằng Object.entries()](#lấy-key-và-value-bằng-objectentries)
      - [Kiểm tra thuộc tính bằng hasOwnProperty()](#checking-properties-using-hasownproperty)
  - [💻 Bài tập](#-exercises)
    - [Bài tập: Level 1](#exercises-level-1)
    - [Bài tập: Level 2](#exercises-level-2)
    - [Bài tập: Level 3](#exercises-level-3)

# 📔 Ngày 8

## Phạm vi (Scope)

Biến là phần cơ bản trong lập trình. Chúng ta khai báo biến để lưu trữ các kiểu dữ liệu khác nhau. Để khai báo biến, chúng ta sử dụng từ khóa _var_, _let_ và _const_. Một biến có thể được khai báo ở các phạm vi khác nhau. Trong phần này, chúng ta sẽ tìm hiểu về phạm vi của biến, phạm vi của biến khi sử dụng var hoặc let.
Phạm vi của biến có thể là:

- Toàn cục (Global)
- Cục bộ (Local)

Biến có thể được khai báo ở phạm vi toàn cục hoặc cục bộ. Chúng ta sẽ xem cả hai phạm vi này.
Bất cứ thứ gì được khai báo mà không dùng let, var hoặc const đều có phạm vi toàn cục.

Hãy tưởng tượng chúng ta có một file scope.js.

### Đối tượng Window Global

Không sử dụng console.log(), hãy mở trình duyệt và kiểm tra, bạn sẽ thấy giá trị của a và b nếu bạn gõ a hoặc b trên trình duyệt. Điều đó có nghĩa là a và b đã có sẵn trong window.

```js
//scope.js
a = 'JavaScript' // khai báo biến mà không dùng let hoặc const sẽ làm biến đó có sẵn trong đối tượng window và có thể tìm thấy ở bất cứ đâu
b = 10 // đây là biến phạm vi toàn cục và có trong đối tượng window
function letsLearnScope() {
  console.log(a, b)
  if (true) {
    console.log(a, b)
  }
}
console.log(a, b) // truy cập được
```

### Phạm vi toàn cục (Global scope)

Một biến được khai báo ở phạm vi toàn cục có thể được truy cập ở mọi nơi trong cùng file. Nhưng thuật ngữ "toàn cục" là tương đối. Nó có thể là toàn cục với file hoặc toàn cục với một khối mã nào đó.

```js
//scope.js
let a = 'JavaScript' // là biến phạm vi toàn cục, sẽ được tìm thấy ở bất cứ đâu trong file này
let b = 10 // là biến phạm vi toàn cục, sẽ được tìm thấy ở bất cứ đâu trong file này
function letsLearnScope() {
  console.log(a, b) // JavaScript 10, truy cập được
  if (true) {
    let a = 'Python'
    let b = 100
    console.log(a, b) // Python 100
  }
  console.log(a, b)
}
letsLearnScope()
console.log(a, b) // JavaScript 10, truy cập được
```

### Phạm vi cục bộ (Local scope)

Một biến được khai báo là cục bộ chỉ có thể truy cập trong một khối mã nhất định.

- Phạm vi khối (Block Scope)
- Phạm vi hàm (Function Scope)

```js
//scope.js
let a = 'JavaScript' // là biến phạm vi toàn cục, sẽ được tìm thấy ở bất cứ đâu trong file này
let b = 10 // là biến phạm vi toàn cục, sẽ được tìm thấy ở bất cứ đâu trong file này
// Phạm vi hàm
function letsLearnScope() {
  console.log(a, b) // JavaScript 10, truy cập được
  let value = false
// phạm vi khối
  if (true) {
    // chúng ta có thể truy cập từ hàm và bên ngoài hàm nhưng
    // các biến khai báo trong if sẽ không truy cập được bên ngoài khối if
    let a = 'Python'
    let b = 20
    let c = 30
    let d = 40
    value = !value
    console.log(a, b, c, value) // Python 20 30 true
  }
  // chúng ta không thể truy cập c vì phạm vi của c chỉ là khối if
  console.log(a, b, value) // JavaScript 10 true
}
letsLearnScope()
console.log(a, b) // JavaScript 10, truy cập được
```

Bây giờ, bạn đã hiểu về phạm vi. Biến khai báo với *var* chỉ có phạm vi trong hàm, nhưng biến khai báo với *let* hoặc *const* là phạm vi khối (khối hàm, khối if, khối vòng lặp, v.v). Khối trong JavaScript là đoạn mã nằm giữa hai dấu ngoặc nhọn ({}).

```js
//scope.js
function letsLearnScope() {
  var gravity = 9.81
  console.log(gravity)

}
// console.log(gravity), Uncaught ReferenceError: gravity is not defined

if (true){
  var gravity = 9.81
  console.log(gravity) // 9.81
}
console.log(gravity)  // 9.81

for(var i = 0; i < 3; i++){
  console.log(i) // 0, 1, 2
}
console.log(i) // 3

```

Trong ES6 trở lên có *let* và *const*, vì vậy bạn sẽ không gặp phải sự "lén lút" của *var*. Khi sử dụng *let*, biến của bạn sẽ có phạm vi khối và không ảnh hưởng đến các phần khác của mã.

```js
//scope.js
function letsLearnScope() {
  // bạn có thể dùng let hoặc const, nhưng gravity là hằng số nên tôi thích dùng const
  const gravity = 9.81
  console.log(gravity)

}
// console.log(gravity), Uncaught ReferenceError: gravity is not defined

if (true){
  const  gravity = 9.81
  console.log(gravity) // 9.81
}
// console.log(gravity), Uncaught ReferenceError: gravity is not defined

for(let i = 0; i < 3; i++){
  console.log(i) // 0, 1, 2
}
// console.log(i), Uncaught ReferenceError: i is not defined

```

Phạm vi của *let* và *const* là giống nhau. Điểm khác biệt chỉ là việc gán lại giá trị. Chúng ta không thể thay đổi hoặc gán lại giá trị của biến `const`. Tôi khuyên bạn nên sử dụng *let* và *const*, bằng cách sử dụng *let* và *const* bạn sẽ viết mã sạch và tránh được những lỗi khó debug. Theo nguyên tắc, bạn có thể dùng *let* cho giá trị có thể thay đổi, *const* cho giá trị cố định, và cho mảng, đối tượng, arrow function và function expression.

## 📔 Đối tượng

Mọi thứ đều có thể là đối tượng và đối tượng có các thuộc tính, các thuộc tính có giá trị, vì vậy một đối tượng là cặp key-value. Thứ tự của key không được đảm bảo, hoặc không có thứ tự.
Để tạo một đối tượng literal, chúng ta dùng hai dấu ngoặc nhọn.

### Tạo một đối tượng rỗng

Một đối tượng rỗng

```js
const person = {}
```

### Tạo đối tượng với giá trị

Bây giờ, đối tượng person có các thuộc tính firstName, lastName, age, location, skills và isMarried. Giá trị của thuộc tính hoặc key có thể là chuỗi, số, boolean, một đối tượng, null, undefined hoặc một hàm.

Hãy xem một số ví dụ về đối tượng. Mỗi key có một giá trị trong đối tượng.

```js
const rectangle = {
  length: 20,
  width: 20
}
console.log(rectangle) // {length: 20, width: 20}

const person = {
  firstName: 'Asabeneh',
  lastName: 'Yetayeh',
  age: 250,
  country: 'Phần Lan',
  city: 'Helsinki',
  skills: [
    'HTML',
    'CSS',
    'JavaScript',
    'React',
    'Node',
    'MongoDB',
    'Python',
    'D3.js'
  ],
  isMarried: true
}
console.log(person)
```

### Lấy giá trị từ đối tượng

Chúng ta có thể truy cập giá trị của đối tượng bằng hai cách:

- dùng dấu . theo sau tên key nếu key là một từ
- dùng dấu ngoặc vuông và dấu nháy

```js
const person = {
  firstName: 'Asabeneh',
  lastName: 'Yetayeh',
  age: 250,
  country: 'Phần Lan',
  city: 'Helsinki',
  skills: [
    'HTML',
    'CSS',
    'JavaScript',
    'React',
    'Node',
    'MongoDB',
    'Python',
    'D3.js'
  ],
  getFullName: function() {
    return `${this.firstName}${this.lastName}`
  },
  'phone number': '+3584545454545'
}

// truy cập giá trị bằng dấu .
console.log(person.firstName)
console.log(person.lastName)
console.log(person.age)
console.log(person.location) // undefined

// giá trị có thể truy cập bằng dấu ngoặc vuông và tên key
console.log(person['firstName'])
console.log(person['lastName'])
console.log(person['age'])
console.log(person['age'])
console.log(person['location']) // undefined

// ví dụ để truy cập số điện thoại chỉ dùng cách ngoặc vuông
console.log(person['phone number'])
```

### Tạo phương thức cho đối tượng

Bây giờ, đối tượng person có thuộc tính getFullName. getFullName là một hàm bên trong đối tượng person và chúng ta gọi nó là phương thức của đối tượng. Từ khóa _this_ tham chiếu đến chính đối tượng đó. Chúng ta có thể dùng từ _this_ để truy cập giá trị của các thuộc tính khác nhau trong đối tượng. Không thể dùng arrow function làm phương thức đối tượng vì từ khóa this trong arrow function sẽ tham chiếu đến window thay vì đối tượng. Ví dụ về đối tượng:

```js
const person = {
  firstName: 'Asabeneh',
  lastName: 'Yetayeh',
  age: 250,
  country: 'Phần Lan',
  city: 'Helsinki',
  skills: [
    'HTML',
    'CSS',
    'JavaScript',
    'React',
    'Node',
    'MongoDB',
    'Python',
    'D3.js'
  ],
  getFullName: function() {
    return `${this.firstName} ${this.lastName}`
  }
}

console.log(person.getFullName())
// Asabeneh Yetayeh
```

### Thêm key mới cho đối tượng

Đối tượng là cấu trúc dữ liệu có thể thay đổi và chúng ta có thể sửa đổi nội dung của đối tượng sau khi tạo.

Thêm key mới vào đối tượng

```js
const person = {
  firstName: 'Asabeneh',
  lastName: 'Yetayeh',
  age: 250,
  country: 'Phần Lan',
  city: 'Helsinki',
  skills: [
    'HTML',
    'CSS',
    'JavaScript',
    'React',
    'Node',
    'MongoDB',
    'Python',
    'D3.js'
  ],
  getFullName: function() {
    return `${this.firstName} ${this.lastName}`
  }
}
person.nationality = 'Ethiopian'
person.country = 'Phần Lan'
person.title = 'teacher'
person.skills.push('Meteor')
person.skills.push('SasS')
person.isMarried = true

person.getPersonInfo = function() {
  let skillsWithoutLastSkill = this.skills
    .splice(0, this.skills.length - 1)
    .join(', ')
  let lastSkill = this.skills.splice(this.skills.length - 1)[0]

  let skills = `${skillsWithoutLastSkill}, và ${lastSkill}`
  let fullName = this.getFullName()
  let statement = `${fullName} là một ${this.title}.\nAnh ấy sống ở ${this.country}.\nAnh ấy dạy ${skills}.`
  return statement
}
console.log(person)
console.log(person.getPersonInfo())
```

```sh
Asabeneh Yetayeh là một teacher.
Anh ấy sống ở Phần Lan.
Anh ấy dạy HTML, CSS, JavaScript, React, Node, MongoDB, Python, D3.js, Meteor, và SasS.
```

### Các phương thức của đối tượng

Có nhiều phương thức khác nhau để thao tác với đối tượng. Hãy xem một số phương thức có sẵn.

_Object.assign_: Để sao chép một đối tượng mà không làm thay đổi đối tượng gốc

```js
const person = {
  firstName: 'Asabeneh',
  age: 250,
  country: 'Phần Lan',
  city:'Helsinki',
  skills: ['HTML', 'CSS', 'JS'],
  title: 'teacher',
  address: {
    street: 'Heitamienkatu 16',
    pobox: 2002,
    city: 'Helsinki'
  },
  getPersonInfo: function() {
    return `Tôi là ${this.firstName} và tôi sống ở ${this.city}, ${this.country}. Tôi ${this.age} tuổi.`
  }
}

//Các phương thức đối tượng: Object.assign, Object.keys, Object.values, Object.entries
//hasOwnProperty

const copyPerson = Object.assign({}, person)
console.log(copyPerson)
```

#### Lấy key bằng Object.keys()

_Object.keys_: Để lấy các key hoặc thuộc tính của đối tượng dưới dạng mảng

```js
const keys = Object.keys(copyPerson)
console.log(keys) //['firstName', 'age', 'country','city', 'skills','title', 'address', 'getPersonInfo']
const address = Object.keys(copyPerson.address)
console.log(address) //['street', 'pobox', 'city']
```

#### Lấy value bằng Object.values()

_Object.values_: Để lấy giá trị của đối tượng dưới dạng mảng

```js
const values = Object.values(copyPerson)
console.log(values)
```

#### Lấy key và value bằng Object.entries()

_Object.entries_: Để lấy các key và value dưới dạng mảng

```js
const entries = Object.entries(copyPerson)
console.log(entries)
```

#### Kiểm tra thuộc tính bằng hasOwnProperty()

_hasOwnProperty_: Để kiểm tra xem một key hoặc thuộc tính cụ thể có tồn tại trong đối tượng hay không

```js
console.log(copyPerson.hasOwnProperty('name'))
console.log(copyPerson.hasOwnProperty('score'))
```

🌕 Bạn thật tuyệt vời. Bây giờ, bạn đã được tiếp thêm sức mạnh của đối tượng. Bạn vừa hoàn thành thử thách ngày 8 và bạn đã tiến thêm 8 bước trên con đường trở thành người xuất sắc. Hãy làm một số bài tập để rèn luyện trí não và cơ bắp nhé.

## 💻 Bài tập

### Bài tập: Level 1

1. Tạo một đối tượng rỗng tên là dog
1. In đối tượng dog ra console
1. Thêm các thuộc tính name, legs, color, age và bark cho đối tượng dog. Thuộc tính bark là một phương thức trả về _woof woof_
1. Lấy giá trị name, legs, color, age và bark từ đối tượng dog
1. Thêm các thuộc tính mới cho đối tượng dog: breed, getDogInfo

### Bài tập: Level 2

1. Tìm người có nhiều kỹ năng nhất trong đối tượng users.
1. Đếm số người đã đăng nhập, đếm số người có điểm lớn hơn hoặc bằng 50 từ đối tượng sau.

   ````js
   const users = {
     Alex: {
       email: 'alex@alex.com',
       skills: ['HTML', 'CSS', 'JavaScript'],
       age: 20,
       isLoggedIn: false,
       points: 30
     },
     Asab: {
       email: 'asab@asab.com',
       skills: ['HTML', 'CSS', 'JavaScript', 'Redux', 'MongoDB', 'Express', 'React', 'Node'],
       age: 25,
       isLoggedIn: false,
       points: 50
     },
     Brook: {
       email: 'daniel@daniel.com',
       skills: ['HTML', 'CSS', 'JavaScript', 'React', 'Redux'],
       age: 30,
       isLoggedIn: true,
       points: 50
     },
     Daniel: {
       email: 'daniel@alex.com',
       skills: ['HTML', 'CSS', 'JavaScript', 'Python'],
       age: 20,
       isLoggedIn: false,
       points: 40
     },
     John: {
       email: 'john@john.com',
       skills: ['HTML', 'CSS', 'JavaScript', 'React', 'Redux', 'Node.js'],
       age: 20,
       isLoggedIn: true,
       points: 50
     },
     Thomas: {
       email: 'thomas@thomas.com',
       skills: ['HTML', 'CSS', 'JavaScript', 'React'],
       age: 20,
       isLoggedIn: false,
       points: 40
     },
     Paul: {
       email: 'paul@paul.com',
       skills: ['HTML', 'CSS', 'JavaScript', 'MongoDB', 'Express', 'React', 'Node'],
       age: 20,
       isLoggedIn: false,
       points: 40
     }
   }```

1. Tìm người là lập trình viên MERN stack từ đối tượng users
1. Thêm tên của bạn vào đối tượng users mà không làm thay đổi đối tượng users gốc
1. Lấy tất cả các key hoặc thuộc tính của đối tượng users
1. Lấy tất cả các giá trị của đối tượng users
1. Sử dụng đối tượng countries để in tên quốc gia, thủ đô, dân số và ngôn ngữ.

### Bài tập: Level 3

1. Tạo một đối tượng literal tên là _personAccount_. Nó có các thuộc tính _firstName, lastName, incomes, expenses_ và có các phương thức _totalIncome, totalExpense, accountInfo, addIncome, addExpense_ và _accountBalance_. Incomes là tập hợp các khoản thu nhập và mô tả, expenses là tập hợp các khoản chi tiêu và mô tả.
2. **** Câu hỏi: 2, 3 và 4 dựa trên hai mảng sau: users và products ()

  ```js
      const users = [
      {
          _id: 'ab12ex',
          username: 'Alex',
          email: 'alex@alex.com',
          password: '123123',
          createdAt:'08/01/2020 9:00 AM',
          isLoggedIn: false
      },
      {
          _id: 'fg12cy',
          username: 'Asab',
          email: 'asab@asab.com',
          password: '123456',
          createdAt:'08/01/2020 9:30 AM',
          isLoggedIn: true
      },
      {
          _id: 'zwf8md',
          username: 'Brook',
          email: 'brook@brook.com',
          password: '123111',
          createdAt:'08/01/2020 9:45 AM',
          isLoggedIn: true
      },
      {
          _id: 'eefamr',
          username: 'Martha',
          email: 'martha@martha.com',
          password: '123222',
          createdAt:'08/01/2020 9:50 AM',
          isLoggedIn: false
      },
      {
          _id: 'ghderc',
          username: 'Thomas',
          email: 'thomas@thomas.com',
          password: '123333',
          createdAt:'08/01/2020 10:00 AM',
          isLoggedIn: false
      }
      ];

      const products = [
    {
      _id: 'eedfcf',
      name: 'mobile phone',
      description: 'Huawei Honor',
      price: 200,
      ratings: [
        { userId: 'fg12cy', rate: 5 },
        { userId: 'zwf8md', rate: 4.5 }
      ],
      likes: []
    },
    {
      _id: 'aegfal',
      name: 'Laptop',
      description: 'MacPro: System Darwin',
      price: 2500,
      ratings: [],
      likes: ['fg12cy']
    },
    {
      _id: 'hedfcg',
      name: 'TV',
      description: 'Smart TV:Procaster',
      price: 400,
      ratings: [{ userId: 'fg12cy', rate: 5 }],
      likes: ['fg12cy']
    }
  ]
  ```

  Giả sử bạn lấy được tập hợp users ở trên từ cơ sở dữ liệu MongoDB.
    a. Tạo một hàm tên là signUp cho phép người dùng thêm vào tập hợp. Nếu người dùng đã tồn tại, thông báo cho họ rằng họ đã có tài khoản.  
    b. Tạo một hàm tên là signIn cho phép người dùng đăng nhập vào ứng dụng  

3. Mảng products có ba phần tử và mỗi phần tử có sáu thuộc tính.
    a. Tạo một hàm tên là rateProduct để đánh giá sản phẩm
    b. Tạo một hàm tên là averageRating để tính điểm đánh giá trung bình của sản phẩm  

4. Tạo một hàm tên là likeProduct. Hàm này giúp thích sản phẩm nếu chưa thích và bỏ thích nếu đã thích.


🎉 XIN CHÚC MỪNG ! 🎉

[<< Ngày 7](../07_Day_Functions/07_day_functions.md) | [Ngày 9 >>](../09_Day_Higher_order_functions/09_day_higher_order_functions.md)


