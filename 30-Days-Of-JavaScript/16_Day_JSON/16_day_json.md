<div align="center">
  <h1> 30 Ngày JavaScript: JSON</h1>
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

[<< Ngày 15](../15_Day_Classes/15_day_classes.md) | [Ngày 17 >>](../17_Day_Web_storages/17_day_web_storages.md)

![Thirty Days Of JavaScript](../images/banners/day_1_16.png)

- [Ngày 16](#ngày-16)
  - [JSON](#json)
    - [Chuyển đổi JSON sang Đối tượng JavaScript](#chuyển-đổi-json-sang-đối-tượng-javascript)
      - [JSON.parse()](#jsonparse)
    - [Sử dụng hàm reviver với JSON.parse()](#sử-dụng-hàm-reviver-với-jsonparse)
    - [Chuyển đổi Đối tượng sang JSON](#chuyển-đổi-đối-tượng-sang-json)
    - [Sử dụng mảng lọc với JSON.stringify](#sử-dụng-mảng-lọc-với-jsonstringify)
  - [Bài tập](#bài-tập)
    - [Bài tập cấp độ 1](#bài-tập-cấp-độ-1)
    - [Bài tập cấp độ 2](#bài-tập-cấp-độ-2)
    - [Bài tập cấp độ 3](#bài-tập-cấp-độ-3)

# Ngày 16

## JSON

JSON là viết tắt của JavaScript Object Notation. Cú pháp JSON được lấy từ cú pháp đối tượng của JavaScript, nhưng định dạng JSON chỉ là văn bản hoặc chuỗi. JSON là định dạng dữ liệu nhẹ dùng để lưu trữ và truyền tải. JSON thường được sử dụng khi dữ liệu được gửi từ máy chủ đến máy khách. JSON là một lựa chọn dễ sử dụng hơn so với XML.

**Ví dụ:**

```js
{
"users":[
  {
    "firstName":"Asabeneh",
    "lastName":"Yetayeh",
    "age":250,
    "email":"asab@asb.com"
  },
  {
    "firstName":"Alex",
    "lastName":"James",
    "age":25,
    "email":"alex@alex.com"
  },
  {
  "firstName":"Lidiya",
  "lastName":"Tekle",
  "age":28,
  "email":"lidiya@lidiya.com"
  }
]
}
```

Ví dụ JSON trên không khác nhiều so với một đối tượng thông thường. Vậy, sự khác biệt là gì? Sự khác biệt là các khóa của đối tượng JSON phải nằm trong dấu ngoặc kép hoặc phải là chuỗi. Đối tượng JavaScript và JSON rất giống nhau, chúng ta có thể chuyển đổi JSON sang đối tượng và ngược lại.

Hãy xem kỹ hơn ví dụ trên, nó bắt đầu bằng dấu ngoặc nhọn. Bên trong dấu ngoặc nhọn có khóa "users" với giá trị là một mảng. Bên trong mảng có nhiều đối tượng khác nhau và mỗi đối tượng có các khóa, mỗi khóa phải có dấu ngoặc kép. Ví dụ, chúng ta dùng "firstNaMe" thay vì chỉ firstName, trong khi đối tượng thì dùng khóa không cần dấu ngoặc kép. Đây là điểm khác biệt chính giữa đối tượng và JSON. Hãy xem thêm ví dụ về JSON.

**Ví dụ:**

```js
{
    "Alex": {
        "email": "alex@alex.com",
        "skills": [
            "HTML",
            "CSS",
            "JavaScript"
        ],
        "age": 20,
        "isLoggedIn": false,
        "points": 30
    },
    "Asab": {
        "email": "asab@asab.com",
        "skills": [
            "HTML",
            "CSS",
            "JavaScript",
            "Redux",
            "MongoDB",
            "Express",
            "React",
            "Node"
        ],
        "age": 25,
        "isLoggedIn": false,
        "points": 50
    },
    "Brook": {
        "email": "daniel@daniel.com",
        "skills": [
            "HTML",
            "CSS",
            "JavaScript",
            "React",
            "Redux"
        ],
        "age": 30,
        "isLoggedIn": true,
        "points": 50
    },
    "Daniel": {
        "email": "daniel@alex.com",
        "skills": [
            "HTML",
            "CSS",
            "JavaScript",
            "Python"
        ],
        "age": 20,
        "isLoggedIn": false,
        "points": 40
    },
    "John": {
        "email": "john@john.com",
        "skills": [
            "HTML",
            "CSS",
            "JavaScript",
            "React",
            "Redux",
            "Node.js"
        ],
        "age": 20,
        "isLoggedIn": true,
        "points": 50
    },
    "Thomas": {
        "email": "thomas@thomas.com",
        "skills": [
            "HTML",
            "CSS",
            "JavaScript",
            "React"
        ],
        "age": 20,
        "isLoggedIn": false,
        "points": 40
    },
    "Paul": {
        "email": "paul@paul.com",
        "skills": [
            "HTML",
            "CSS",
            "JavaScript",
            "MongoDB",
            "Express",
            "React",
            "Node"
        ],
        "age": 20,
        "isLoggedIn": false,
        "points": 40
    }
}
```

### Chuyển đổi JSON sang Đối tượng JavaScript

Chúng ta thường lấy dữ liệu JSON từ phản hồi HTTP hoặc từ một tệp, nhưng cũng có thể lưu JSON dưới dạng chuỗi và chuyển đổi sang đối tượng để minh họa. Trong JavaScript, từ khóa _JSON_ có các phương thức _parse()_ và _stringify()_. Khi muốn chuyển JSON sang đối tượng, chúng ta dùng _JSON.parse()_. Khi muốn chuyển đối tượng sang JSON, chúng ta dùng _JSON.stringify()_.

#### JSON.parse()

```js
JSON.parse(json[, reviver])
// json hoặc text, dữ liệu
// reviver là hàm callback tùy chọn
/* JSON.parse(json, (key, value) => {

})
*/
```

```js
const usersText = `{
"users":[
  {
    "firstName":"Asabeneh",
    "lastName":"Yetayeh",
    "age":250,
    "email":"asab@asb.com"
  },
  {
    "firstName":"Alex",
    "lastName":"James",
    "age":25,
    "email":"alex@alex.com"
  },
  {
  "firstName":"Lidiya",
  "lastName":"Tekle",
  "age":28,
  "email":"lidiya@lidiya.com"
  }
]
}`

const usersObj = JSON.parse(usersText, undefined, 4)
console.log(usersObj)
```

### Sử dụng hàm reviver với JSON.parse()

Để sử dụng hàm reviver như một hàm định dạng, chúng ta đặt các khóa muốn định dạng giá trị firstName và lastName. Giả sử, chúng ta muốn định dạng firstName và lastName của dữ liệu JSON.

```js
const usersText = `{
"users":[
  {
    "firstName":"Asabeneh",
    "lastName":"Yetayeh",
    "age":250,
    "email":"asab@asb.com"
  },
  {
    "firstName":"Alex",
    "lastName":"James",
    "age":25,
    "email":"alex@alex.com"
  },
  {
  "firstName":"Lidiya",
  "lastName":"Tekle",
  "age":28,
  "email":"lidiya@lidiya.com"
  }
]
}`

const usersObj = JSON.parse(usersText, (key, value) => {
  let newValue =
    typeof value == 'string' && key != 'email' ? value.toUpperCase() : value
  return newValue
})
console.log(usersObj)
```

_Hàm JSON.parse()_ rất tiện lợi để sử dụng. Bạn không cần truyền tham số tùy chọn, chỉ cần truyền tham số bắt buộc là đã có thể làm được rất nhiều việc.

### Chuyển đổi Đối tượng sang JSON

Khi muốn chuyển đối tượng sang JSON, chúng ta dùng _JSON.stringify()_. Phương thức stringify nhận một tham số bắt buộc và hai tham số tùy chọn. Tham số replacer dùng để lọc, còn space là số khoảng trắng thụt lề. Nếu không muốn lọc bất kỳ khóa nào, chỉ cần truyền undefined.

```js
JSON.stringify(obj, replacer, space)
// obj hoặc text, dữ liệu
// reviver là hàm callback tùy chọn
```

Hãy chuyển đổi đối tượng sau sang chuỗi. Đầu tiên, giữ tất cả các khóa và thụt lề 4 khoảng trắng.

```js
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
    skills: [
      'HTML',
      'CSS',
      'JavaScript',
      'Redux',
      'MongoDB',
      'Express',
      'React',
      'Node'
    ],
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
    skills: [
      'HTML',
      'CSS',
      'JavaScript',
      'MongoDB',
      'Express',
      'React',
      'Node'
    ],
    age: 20,
    isLoggedIn: false,
    points: 40
  }
}

const txt = JSON.stringify(users, undefined, 4)
console.log(txt) // text nghĩa là JSON - vì json là dạng chuỗi của một đối tượng.
```

```sh
{
    "Alex": {
        "email": "alex@alex.com",
        "skills": [
            "HTML",
            "CSS",
            "JavaScript"
        ],
        "age": 20,
        "isLoggedIn": false,
        "points": 30
    },
    "Asab": {
        "email": "asab@asab.com",
        "skills": [
            "HTML",
            "CSS",
            "JavaScript",
            "Redux",
            "MongoDB",
            "Express",
            "React",
            "Node"
        ],
        "age": 25,
        "isLoggedIn": false,
        "points": 50
    },
    "Brook": {
        "email": "daniel@daniel.com",
        "skills": [
            "HTML",
            "CSS",
            "JavaScript",
            "React",
            "Redux"
        ],
        "age": 30,
        "isLoggedIn": true,
        "points": 50
    },
    "Daniel": {
        "email": "daniel@alex.com",
        "skills": [
            "HTML",
            "CSS",
            "JavaScript",
            "Python"
        ],
        "age": 20,
        "isLoggedIn": false,
        "points": 40
    },
    "John": {
        "email": "john@john.com",
        "skills": [
            "HTML",
            "CSS",
            "JavaScript",
            "React",
            "Redux",
            "Node.js"
        ],
        "age": 20,
        "isLoggedIn": true,
        "points": 50
    },
    "Thomas": {
        "email": "thomas@thomas.com",
        "skills": [
            "HTML",
            "CSS",
            "JavaScript",
            "React"
        ],
        "age": 20,
        "isLoggedIn": false,
        "points": 40
    },
    "Paul": {
        "email": "paul@paul.com",
        "skills": [
            "HTML",
            "CSS",
            "JavaScript",
            "MongoDB",
            "Express",
            "React",
            "Node"
        ],
        "age": 20,
        "isLoggedIn": false,
        "points": 40
    }
}
```

### Sử dụng mảng lọc với JSON.stringify

Bây giờ, hãy dùng replacer như một bộ lọc. Đối tượng user có nhiều khóa nhưng chúng ta chỉ quan tâm đến một vài khóa. Đặt các khóa muốn giữ vào mảng như ví dụ và dùng nó ở vị trí replacer.

```js
const user = {
  firstName: 'Asabeneh',
  lastName: 'Yetayeh',
  country: 'Phần Lan',
  city: 'Helsinki',
  email: 'alex@alex.com',
  skills: ['HTML', 'CSS', 'JavaScript', 'React', 'Python'],
  age: 250,
  isLoggedIn: false,
  points: 30
}

const txt = JSON.stringify(user,['firstName', 'lastName', 'country', 'city', 'age'],4)
console.log(txt)
```

```sh
{
    "firstName": "Asabeneh",
    "lastName": "Yetayeh",
    "country": "Phần Lan",
    "city": "Helsinki",
    "age": 250
}
```

🌕 Bạn thật phi thường. Bây giờ, bạn đã biết một định dạng dữ liệu nhẹ dùng để lưu trữ hoặc gửi đến máy chủ HTTP. Bạn đã đi được 16 bước trên con đường vĩ đại. Hãy làm một số bài tập để rèn luyện trí não và cơ bắp.

## Bài tập

```js
const skills = ['HTML', 'CSS', 'JS', 'React','Node', 'Python']
let age = 250;
let isMarried = true
const student = {
  firstName:'Asabeneh',
  lastName:'Yetayehe',
  age:250,
  isMarried:true,
  skills:['HTML', 'CSS', 'JS', 'React','Node', 'Python', ]
}
const txt = `{
    "Alex": {
        "email": "alex@alex.com",
        "skills": [
            "HTML",
            "CSS",
            "JavaScript"
        ],
        "age": 20,
        "isLoggedIn": false,
        "points": 30
    },
    "Asab": {
        "email": "asab@asab.com",
        "skills": [
            "HTML",
            "CSS",
            "JavaScript",
            "Redux",
            "MongoDB",
            "Express",
            "React",
            "Node"
        ],
        "age": 25,
        "isLoggedIn": false,
        "points": 50
    },
    "Brook": {
        "email": "daniel@daniel.com",
        "skills": [
            "HTML",
            "CSS",
            "JavaScript",
            "React",
            "Redux"
        ],
        "age": 30,
        "isLoggedIn": true,
        "points": 50
    },
    "Daniel": {
        "email": "daniel@alex.com",
        "skills": [
            "HTML",
            "CSS",
            "JavaScript",
            "Python"
        ],
        "age": 20,
        "isLoggedIn": false,
        "points": 40
    },
    "John": {
        "email": "john@john.com",
        "skills": [
            "HTML",
            "CSS",
            "JavaScript",
            "React",
            "Redux",
            "Node.js"
        ],
        "age": 20,
        "isLoggedIn": true,
        "points": 50
    },
    "Thomas": {
        "email": "thomas@thomas.com",
        "skills": [
            "HTML",
            "CSS",
            "JavaScript",
            "React"
        ],
        "age": 20,
        "isLoggedIn": false,
        "points": 40
    },
    "Paul": {
        "email": "paul@paul.com",
        "skills": [
            "HTML",
            "CSS",
            "JavaScript",
            "MongoDB",
            "Express",
            "React",
            "Node"
        ],
        "age": 20,
        "isLoggedIn": false,
        "points": 40
    }
}
`
```

### Bài tập cấp độ 1

1. Chuyển mảng skills sang JSON bằng JSON.stringify()
1. Chuyển đổi biến age sang chuỗi JSON
1. Chuyển đổi biến isMarried sang chuỗi JSON
1. Chuyển đổi đối tượng student sang chuỗi JSON

### Bài tập cấp độ 2

1. Chuyển đổi đối tượng student chỉ với các thuộc tính firstName, lastName và skills

### Bài tập cấp độ 3

1. Phân tích chuỗi *txt* JSON thành đối tượng.
2. Tìm người dùng có nhiều kỹ năng nhất từ biến lưu trong *txt*.

🎉 CHÚC MỪNG BẠN ! 🎉

[<< Ngày 15](../15_Day_Classes/15_day_classes.md) | [Ngày 17 >>](../17_Day_Web_storages/17_day_web_storages.md)
