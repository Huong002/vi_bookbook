<div align="center">
  <h1> 30 Days Of JavaScript: Destructuring (Phân rã) và Spreading (Toán tử trải)</h1>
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

[<< Ngày 10](../10_Day_Sets_and_Maps/10_day_Sets_and_Maps.md) | [Ngày 12>>](../12_Day_Regular_expressions/12_day_regular_expressions.md)

![Ngày 11](../images/banners/day_1_11.png)

- [Ngày 11](#ngày-11)
  - [Phân rã và Toán tử trải](#phân-rã-và-toán-tử-trải)
    - [Phân rã mảng (Destructing Arrays)](#phân-rã-mảng)
    - [Phân rã khi lặp (Destructuring during iteration)](#phân-rã-khi-lặp)
    - [Phân rã đối tượng (Destructuring Object)](#phân-rã-đối-tượng)
    - [Đổi tên khi phân rã (Renaming during structuring)](#đổi-tên-khi-phân-rã)
    - [Tham số đối tượng không phân rã (Object parameter without destructuring)](#tham-số-đối-tượng-không-phân-rã)
    - [Tham số đối tượng với phân rã (Object parameter with destructuring)](#tham-số-đối-tượng-với-phân-rã)
    - [Phân rã đối tượng khi lặp (Destructuring object during iteration)](#phân-rã-đối-tượng-khi-lặp)
    - [Toán tử trải hoặc Rest (Spread or Rest Operator)](#toán-tử-trải-hoặc-rest)
    - [Toán tử trải để lấy phần còn lại của mảng](#toán-tử-trải-để-lấy-phần-còn-lại-của-mảng)
    - [Toán tử trải để sao chép mảng](#toán-tử-trải-để-sao-chép-mảng)
    - [Toán tử trải để sao chép đối tượng](#toán-tử-trải-để-sao-chép-đối-tượng)
      - [Toán tử trải với arrow function (hàm mũi tên)](#toán-tử-trải-với-arrow-function)
  - [Bài tập](#bài-tập)
    - [Bài tập: Cấp độ 1](#bài-tập-cấp-độ-1)
    - [Bài tập: Cấp độ 2](#bài-tập-cấp-độ-2)
    - [Bài tập: Cấp độ 3](#bài-tập-cấp-độ-3)

# Ngày 11

## Phân rã và Toán tử trải

Phân rã (Destructuring) là cách để tách các phần tử của mảng (array) hoặc các thuộc tính của đối tượng (object) và gán cho các biến riêng biệt.

### Phân rã mảng (Destructing Arrays)

```js
  const numbers = [1, 2, 3]
  let [numOne, numTwo, numThree] = numbers

  console.log(numOne, numTwo, numThree)
```

```sh
  1 2 3
```

```js
  const names = ['Asabeneh', 'Brook', 'David', 'John']
  let [firstPerson, secondPerson, thirdPerson, fourthPerson] = names

  console.log(firstPerson, secondPerson,thirdPerson, fourthPerson)
```

```sh
Asabeneh Brook David John
```

```js
  const scientificConstants = [2.72, 3.14, 9.81, 37, 100]
  let [e, pi, gravity, bodyTemp, boilingTemp] = scientificConstants

  console.log(e,pi,gravity, bodyTemp, boilingTemp)
```

```sh
2.72 3.14 9.81 37 100
```

```js
const fullStack = [
  ['HTML', 'CSS', 'JS', 'React'],
  ['Node', 'Express', 'MongoDB']
]
const [frontEnd, backEnd] = fullStack

console.log(frontEnd)
console.log(backEnd)
```

```sh
["HTML", "CSS", "JS", "React"]
["Node", "Express", "MongoDB"]
```

Nếu muốn bỏ qua một giá trị trong mảng, ta dùng dấu phẩy để bỏ qua giá trị ở vị trí đó.

```js
  const numbers = [1, 2, 3]
  let [numOne, , numThree] = numbers //2 bị bỏ qua

  console.log(numOne, numThree)
```

```sh
1 3
```

```js
  const names = ['Asabeneh', 'Brook', 'David', 'John']
  let [, secondPerson, , fourthPerson] = names // phần tử thứ nhất và thứ ba bị bỏ qua

  console.log(secondPerson, fourthPerson)
```

```sh
Brook John
```

Ta có thể dùng giá trị mặc định nếu phần tử ở vị trí đó là undefined:

```js
const names = [undefined, 'Brook', 'David']
let [
  firstPerson = 'Asabeneh',
  secondPerson,
  thirdPerson,
  fourthPerson = 'John'
] = names

console.log(firstPerson, secondPerson, thirdPerson, fourthPerson)  
```

```sh
Asabeneh Brook David John
```

Ta không nhất thiết phải gán biến cho tất cả phần tử trong mảng. Có thể phân rã một vài phần tử đầu và lấy phần còn lại thành một mảng bằng toán tử trải (...).

```js
const nums = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]
let [num1, num2, num3, ...rest] = nums

console.log(num1, num2, num3)
console.log(rest)
```

```sh
1 2 3
[4, 5, 6, 7, 8, 9, 10]
```

### Phân rã khi lặp (Destructuring during iteration)

```js
const countries = [['Finland', 'Helsinki'], ['Sweden', 'Stockholm'], ['Norway', 'Oslo']]

for (const [country, city] of countries) {
console.log(country, city)
}
```

```sh
Finland Helsinki
Sweden Stockholm
Norway Oslo
```

```js
const fullStack = [
  ['HTML', 'CSS', 'JS', 'React'],
  ['Node', 'Express', 'MongoDB']
]

for(const [first, second, third] of fullStack) {
console.log(first, second, third)
}
```

```sh
HTML CSS JS
Node Express MongoDB
```

### Phân rã đối tượng (Destructuring Object)

Khi phân rã đối tượng, tên biến phải trùng với tên thuộc tính (key) của đối tượng.

```js
const rectangle = {
  width: 20,
  height: 10,
  area: 200
}
let { width, height, area, perimeter } = rectangle

console.log(width, height, area, perimeter)
```

```sh
20 10 200 undefined
```

### Đổi tên khi phân rã (Renaming during structuring)

```js
const rectangle = {
  width: 20,
  height: 10,
  area: 200
}
let { width: w, height: h, area: a, perimeter: p } = rectangle

console.log(w, h, a, p)
```

```sh
20 10 200 undefined
```

Nếu key không tồn tại trong object, biến sẽ nhận giá trị undefined. Có thể gán giá trị mặc định khi khai báo.

```js
const rectangle = {
  width: 20,
  height: 10,
  area: 200
}
let { width, height, area, perimeter = 60 } = rectangle

console.log(width, height, area, perimeter) //20 10 200 60
//Chỉnh sửa object: width thành 30 và perimeter thành 80
```

```js
const rectangle = {
  width: 30,
  height: 10,
  area: 200,
  perimeter: 80
}
let { width, height, area, perimeter = 60 } = rectangle
console.log(width, height, area, perimeter) //30 10 200 80
```

Phân rã key khi dùng làm tham số hàm. Ví dụ hàm nhận object rectangle và trả về chu vi.

### Tham số đối tượng không phân rã (Object parameter without destructuring)

```js
// Không dùng phân rã
const rect = {
  width: 20,
  height: 10
}
const calculatePerimeter = rectangle => {
  return 2 * (rectangle.width + rectangle.height)
}

console.log(calculatePerimeter(rect)) // 60
//với phân rã
```

```js
//Ví dụ khác
const person = {
  firstName: 'Asabeneh',
  lastName: 'Yetayeh',
  age: 250,
  country: 'Phần Lan',
  job: 'Giảng viên và Lập trình viên',
  skills: [
    'HTML',
    'CSS',
    'JavaScript',
    'React',
    'Redux',
    'Node',
    'MongoDB',
    'Python',
    'D3.js'
  ],
  languages: ['Amharic', 'English', 'Suomi(Finnish)']
}
// Hàm lấy thông tin person không dùng phân rã

const getPersonInfo = obj => {
  const skills = obj.skills
  const formattedSkills = skills.slice(0, -1).join(', ')
  const languages = obj.languages
  const formattedLanguages = languages.slice(0, -1).join(', ')

  personInfo = `${obj.firstName} ${obj.lastName} sống ở ${obj.country}. Anh ấy ${
    obj.age
  } tuổi. Anh ấy là ${obj.job}. Anh ấy dạy ${formattedSkills} và ${
    skills[skills.length - 1]
  }. Anh ấy nói ${formattedLanguages} và một chút ${languages[2]}.`

  return personInfo
}

console.log(getPersonInfo(person))
```

### Tham số đối tượng với phân rã (Object parameter with destructuring)

```js

const calculatePerimeter = ({ width, height }) => {
  return 2 * (width + height)
}

console.log(calculatePerimeter(rect)) // 60
```

```js
// Hàm lấy thông tin person dùng phân rã
const getPersonInfo = ({
  firstName,
  lastName,
  age,
  country,
  job,
  skills,
  languages
}) => {
  const formattedSkills = skills.slice(0, -1).join(', ')
  const formattedLanguages = languages.slice(0, -1).join(', ')

  personInfo = `${firstName} ${lastName} sống ở ${country}. Anh ấy ${age} tuổi. Anh ấy là ${job}. Anh ấy dạy ${formattedSkills} và ${
    skills[skills.length - 1]
  }. Anh ấy nói ${formattedLanguages} và một chút ${languages[2]}.`

  return personInfo
}
console.log(getPersonInfo(person))
/*
Asabeneh Yetayeh sống ở Phần Lan. Anh ấy 250 tuổi. Anh ấy là Giảng viên và Lập trình viên. Anh ấy dạy HTML, CSS, JavaScript, React, Redux, Node, MongoDB, Python và D3.js. Anh ấy nói Amharic, English và một chút Suomi(Finnish)
*/
```

### Phân rã đối tượng khi lặp (Destructuring object during iteration)

```js
const todoList = [
{
  task:'Chuẩn bị kiểm tra JS',
  time:'4/1/2020 8:30',
  completed:true
},
{
  task:'Làm kiểm tra JS',
  time:'4/1/2020 10:00',
  completed:false
},
{
  task:'Chấm điểm kiểm tra',
  time:'4/1/2020 1:00',
  completed:false
}
]

for (const {task, time, completed} of todoList){
  console.log(task, time, completed)
}
```

```sh
Chuẩn bị kiểm tra JS 4/1/2020 8:30 true
Làm kiểm tra JS 4/1/2020 10:00 false
Chấm điểm kiểm tra 4/1/2020 1:00 false
```

### Toán tử trải hoặc Rest (Spread or Rest Operator)

Khi phân rã mảng, dùng toán tử trải (...) để lấy phần còn lại thành mảng mới. Ngoài ra, toán tử trải còn dùng để trải các phần tử mảng sang mảng khác.

### Toán tử trải để lấy phần còn lại của mảng

```js
const nums = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]
let [num1, num2, num3, ...rest] = nums
​
console.log(num1, num2, num3)
console.log(rest)
```

```sh
1 2 3
[4, 5, 6, 7, 8, 9, 10]
```

```js
const countries = [
  'Germany',
  'France',
  'Belgium',
  'Finland',
  'Sweden',
  'Norway',
  'Denmark',
  'Iceland'
]

let [gem, fra, , ...nordicCountries] = countries

console.log(gem)
console.log(fra)
console.log(nordicCountries)
```

```sh
Germany
France
["Finland", "Sweden", "Norway", "Denmark", "Iceland"]
```

### Toán tử trải để sao chép mảng

```js
const evens = [0, 2, 4, 6, 8, 10]
const evenNumbers = [...evens]

const odds = [1, 3, 5, 7, 9]
const oddNumbers = [...odds]

const wholeNumbers = [...evens, ...odds]

console.log(evenNumbers)
console.log(oddNumbers)
console.log(wholeNumbers)


```

```sh
[0, 2, 4, 6, 8, 10]
[1, 3, 5, 7, 9]
[0, 2, 4, 6, 8, 10, 1, 3, 5, 7, 9]
```

```js
const frontEnd = ['HTML', 'CSS', 'JS', 'React']
const backEnd = ['Node', 'Express', 'MongoDB']
const fullStack = [...frontEnd, ...backEnd]

console.log(fullStack)
```

```sh
["HTML", "CSS", "JS", "React", "Node", "Express", "MongoDB"]
```

### Toán tử trải để sao chép đối tượng

Có thể sao chép object bằng toán tử trải

```js
const user = {
  name:'Asabeneh',
  title:'Programmer',
  country:'Finland',
  city:'Helsinki'
}

const copiedUser = {...user}
console.log(copiedUser)
```

```sh
{name: "Asabeneh", title: "Programmer", country: "Finland", city: "Helsinki"}
```

Sửa đổi object khi sao chép

```js
const user = {
  name:'Asabeneh',
  title:'Programmer',
  country:'Finland',
  city:'Helsinki'
}

const copiedUser = {...user, title:'instructor'}
console.log(copiedUser)
```

```sh
{name: "Asabeneh", title: "instructor", country: "Finland", city: "Helsinki"}
```

#### Toán tử trải với arrow function (hàm mũi tên)

Khi viết arrow function nhận số lượng tham số không giới hạn, dùng toán tử trải (...). Tham số sẽ thành mảng.

```js

const sumAllNums = (...args) => {
  console.log(args)
}

sumAllNums(1, 2, 3, 4, 5)

```

```sh
[1, 2, 3, 4, 5]

```

```js

const sumAllNums = (...args) => {
  let sum = 0
  for (const num of args){
    sum += num
  }
  return sum
  
}

console.log(sumAllNums(1, 2, 3, 4, 5))
```

```sh
15

```

🌕 Bạn đã đạt được khá nhiều kiến thức. Trình độ JavaScript của bạn hiện ở mức trung cấp cao. Tiếp tục nhé! Bạn vừa hoàn thành thử thách ngày 11 và đã tiến thêm 11 bước trên con đường chinh phục. Hãy luyện tập thêm với các bài tập dưới đây.

## Bài tập

### Bài tập: Cấp độ 1

```js
const constants = [2.72, 3.14, 9.81, 37, 100]
const countries = ['Finland', 'Estonia', 'Sweden', 'Denmark', 'Norway']
const rectangle = {
  width: 20,
  height: 10,
  area: 200,
  perimeter: 60
}
const users = [
{
  name:'Brook',
  scores:75,
  skills:['HTM', 'CSS', 'JS'],
  age:16
},
{
  name:'Alex',
  scores:80,
  skills:['HTM', 'CSS', 'JS'],
  age:18
},
{
  name:'David',
  scores:75,
  skills:['HTM', 'CSS'],
  age:22
},
{
  name:'John',
  scores:85,
  skills:['HTML'],
  age:25
},
{
  name:'Sara',
  scores:95,
  skills:['HTM', 'CSS', 'JS'],
  age: 26
},
{
  name:'Martha',
  scores:80,
  skills:['HTM', 'CSS', 'JS'],
  age:18
},
{
  name:'Thomas',
  scores:90,
  skills:['HTM', 'CSS', 'JS'],
  age:20
}
]
```

1. Phân rã và gán các phần tử của mảng constants cho các biến e, pi, gravity, humanBodyTemp, waterBoilingTemp.
2. Phân rã và gán các phần tử của mảng countries cho các biến fin, est, sw, den, nor
3. Phân rã object rectangle theo các thuộc tính.

### Bài tập: Cấp độ 2

1. Lặp qua mảng users và lấy tất cả các key của object bằng phân rã
2. Tìm những người có ít hơn hai kỹ năng

### Bài tập: Cấp độ 3

1. Phân rã object countries, in ra name, capital, population và languages của tất cả các quốc gia
2. Một lập trình viên junior cấu trúc tên sinh viên, kỹ năng và điểm số trong mảng lồng mảng, khó đọc. Phân rã mảng sau thành biến name, mảng skills thành skills, mảng scores thành scores, điểm JavaScript thành jsScore và điểm React thành reactScore trên một dòng.

  ```js
    const student = ['David', ['HTM', 'CSS', 'JS', 'React'], [98, 85, 90, 95]]
    console.log(name, skills, jsScore, reactScore)
  ```

  ```sh
  David (4) ["HTM", "CSS", "JS", "React"] 90 95
  ```

3. Viết hàm *convertArrayToObject* chuyển mảng thành object có cấu trúc.

  ```js
      const students = [
          ['David', ['HTM', 'CSS', 'JS', 'React'], [98, 85, 90, 95]],
          ['John', ['HTM', 'CSS', 'JS', 'React'], [85, 80, 85, 80]]
        ]

      console.log(convertArrayToObject(students))
      [
        {
          name: 'David',
          skills: ['HTM','CSS','JS','React'],
          scores: [98,85,90,95]
        },
        {
          name: 'John',
          skills: ['HTM','CSS','JS','React'],
          scores: [85, 80,85,80]
        }
      ]
  ```

4. Sao chép object student thành newStudent mà không làm thay đổi object gốc. Trong object mới thêm:

- Thêm Bootstrap với level 8 vào kỹ năng front end
- Thêm Express với level 9 vào kỹ năng back end
- Thêm SQL với level 8 vào kỹ năng data base
- Thêm SQL không có level vào kỹ năng data science

```js
    const student = {
      name: 'David',
      age: 25,
      skills: {
        frontEnd: [
          { skill: 'HTML', level: 10 },
          { skill: 'CSS', level: 8 },
          { skill: 'JS', level: 8 },
          { skill: 'React', level: 9 }
        ],
        backEnd: [
          { skill: 'Node',level: 7 },
          { skill: 'GraphQL', level: 8 },
        ],
        dataBase:[
          { skill: 'MongoDB', level: 7.5 },
        ],
        dataScience:['Python', 'R', 'D3.js']
      }
    }
  ```

 Kết quả object mới:

```js
    {
    name: 'David',
    age: 25,
    skills: {
      frontEnd: [
        {skill: 'HTML',level: 10},
        {skill: 'CSS',level: 8},
        {skill: 'JS',level: 8},
        {skill: 'React',level: 9},
        {skill: 'BootStrap',level: 8}
      ],
      backEnd: [
        {skill: 'Node',level: 7},
        {skill: 'GraphQL',level: 8},
        {skill: 'Express',level: 9}
      ],
      dataBase: [
        { skill: 'MongoDB',level: 7.5},
        { skill: 'SQL',level: 8}
      ],
      dataScience: ['Python','R','D3.js','SQL']
    }
  }

```

🎉 CHÚC MỪNG BẠN ! 🎉

[<< Ngày 10](../10_Day_Sets_and_Maps/10_day_Sets_and_Maps.md) | [Ngày 12 >>](../12_Day_Regular_expressions/12_day_regular_expressions.md)


