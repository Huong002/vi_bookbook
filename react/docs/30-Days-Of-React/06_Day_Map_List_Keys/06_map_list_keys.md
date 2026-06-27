<div align="center">
  <h1> 30 Days Of React: Mapping Arrays (Ánh xạ mảng) </h1>
  <a class="header-badge" target="_blank" href="https://www.linkedin.com/in/asabeneh/">
  <img src="https://img.shields.io/badge/style--5eba00.svg?label=LinkedIn&logo=linkedin&style=social">
  </a>
  <a class="header-badge" target="_blank" href="https://twitter.com/Asabeneh">
  <img alt="Twitter Follow" src="https://img.shields.io/twitter/follow/asabeneh?style=social">
  </a>

<sub>Tác giả:
<a href="https://www.linkedin.com/in/asabeneh/" target="_blank">Asabeneh Yetayeh</a><br>
<small> Tháng 10, 2020</small>
</sub>

</div>

[<< Ngày 5](./../05_Day_Props/05_props.md) | [Ngày 7 >>](../07_Day_Class_Components/07_class_components.md)

![30 Days of React banner](../images/30_days_of_react_banner_day_6.jpg)

- [Mapping arrays (Ánh xạ mảng)](#mapping-arrays)
  - [Mapping and rendering arrays (Ánh xạ và render mảng)](#mapping-and-rendering-arrays)
    - [Mapping array of numbers (Ánh xạ mảng số)](#mapping-array-of-numbers)
    - [Mapping array of arrays (Ánh xạ mảng các mảng)](#mapping-array-of-arrays)
    - [Mapping array of objects (Ánh xạ mảng đối tượng)](#mapping-array-of-objects)
    - [Key (khóa) trong mapping arrays](#key-in-mapping-arrays)
- [Bài tập](#exercises)
  - [Bài tập: Level 1](#exercises-level-1)
  - [Bài tập: Level 2](#exercises-level-2)
  - [Bài tập: Level 3](#exercises-level-3)

# Mapping arrays (Ánh xạ mảng)

Mảng là cấu trúc dữ liệu được sử dụng thường xuyên nhất để xử lý nhiều loại vấn đề. Trong React, chúng ta sử dụng map (hàm ánh xạ) để biến đổi một mảng thành danh sách JSX bằng cách thêm một số phần tử HTML vào mỗi phần tử của mảng.

## Mapping and rendering arrays (Ánh xạ và render mảng)

Phần lớn dữ liệu thường ở dạng mảng hoặc mảng các đối tượng. Để render mảng hoặc mảng các đối tượng, chúng ta thường biến đổi dữ liệu bằng _map_. Ở phần trước, chúng ta đã render danh sách techs bằng phương thức map. Ở phần này, chúng ta sẽ xem thêm nhiều ví dụ.

Trong các ví dụ sau, bạn sẽ thấy cách chúng ta render một mảng số, một mảng chuỗi, một mảng quốc gia và một mảng kỹ năng lên trình duyệt.

```js
import React from 'react'
import ReactDOM from 'react-dom'
const App = () => {
  return (
    <div className='container'>
      <div>
        <h1>Numbers List</h1>
        {[1, 2, 3, 4, 5]}
      </div>
    </div>
  )
}

const rootElement = document.getElementById('root')
ReactDOM.render(<App />, rootElement)
```

Nếu bạn kiểm tra trên trình duyệt, bạn sẽ thấy các số được nối liền nhau trên một dòng. Để tránh điều này, chúng ta sẽ biến đổi mảng và chuyển các phần tử mảng thành các phần tử JSX. Xem ví dụ dưới đây, mảng đã được biến đổi thành danh sách các phần tử JSX.

### Mapping array of numbers (Ánh xạ mảng số)

```js
import React from 'react'
import ReactDOM from 'react-dom'

const Numbers = ({ numbers }) => {
  // biến đổi mảng thành mảng các phần tử li JSX
  const list = numbers.map((number) => <li>{number}</li>)
  return list
}

// App component

const App = () => {
  const numbers = [1, 2, 3, 4, 5]

  return (
    <div className='container'>
      <div>
        <h1>Numbers List</h1>
        <ul>
          <Numbers numbers={numbers} />
        </ul>
      </div>
    </div>
  )
}

const rootElement = document.getElementById('root')
ReactDOM.render(<App />, rootElement)
```

### Mapping array of arrays (Ánh xạ mảng các mảng)

Hãy xem cách ánh xạ mảng các mảng

```js
import React from 'react'
import ReactDOM from 'react-dom'

const skills = [
  ['HTML', 10],
  ['CSS', 7],
  ['JavaScript', 9],
  ['React', 8],
]

// Skill Component
const Skill = ({ skill: [tech, level] }) => (
  <li>
    {tech} {level}
  </li>
)

// Skills Component
const Skills = ({ skills }) => {
  const skillsList = skills.map((skill) => <Skill skill={skill} />)
  console.log(skillsList)
  return <ul>{skillsList}</ul>
}

const App = () => {
  return (
    <div className='container'>
      <div>
        <h1>Skills Level</h1>
        <Skills skills={skills} />
      </div>
    </div>
  )
}

const rootElement = document.getElementById('root')
ReactDOM.render(<App />, rootElement)
```

### Mapping array of objects (Ánh xạ mảng đối tượng)

Render mảng các đối tượng

```js
import React from 'react'
import ReactDOM from 'react-dom'

const countries = [
  { name: 'Finland', city: 'Helsinki' },
  { name: 'Sweden', city: 'Stockholm' },
  { name: 'Denmark', city: 'Copenhagen' },
  { name: 'Norway', city: 'Oslo' },
  { name: 'Iceland', city: 'Reykjavík' },
]

// Country component
const Country = ({ country: { name, city } }) => {
  return (
    <div>
      <h1>{name}</h1>
      <small>{city}</small>
    </div>
  )
}

// countries component
const Countries = ({ countries }) => {
  const countryList = countries.map((country) => <Country country={country} />)
  return <div>{countryList}</div>
}
// App component
const App = () => (
  <div className='container'>
    <div>
      <h1>Countries List</h1>
      <Countries countries={countries} />
    </div>
  </div>
)

const rootElement = document.getElementById('root')
ReactDOM.render(<App />, rootElement)
```

### Key (khóa) trong mapping arrays

Key (khóa) giúp React xác định các phần tử đã thay đổi, được thêm hoặc bị xóa. Key nên được gán cho các phần tử bên trong mảng để cung cấp cho các phần tử một danh tính ổn định. Key nên là duy nhất. Thông thường dữ liệu sẽ có id và chúng ta có thể dùng id làm key. Nếu không truyền key cho React khi ánh xạ, trình duyệt sẽ cảnh báo. Nếu dữ liệu không có id, chúng ta phải tìm cách tạo một định danh duy nhất cho mỗi phần tử khi ánh xạ. Xem ví dụ sau:

```js
import React from 'react'
import ReactDOM from 'react-dom'

const Numbers = ({ numbers }) => {
  // biến đổi mảng thành mảng các phần tử li JSX
  const list = numbers.map((num) => <li key={num}>{num}</li>)
  return list
}

const App = () => {
  const numbers = [1, 2, 3, 4, 5]

  return (
    <div className='container'>
      <div>
        <h1>Numbers List</h1>
        <ul>
          <Numbers numbers={numbers} />
        </ul>
      </div>
    </div>
  )
}

const rootElement = document.getElementById('root')
ReactDOM.render(<App />, rootElement)
```

Hãy thêm key vào ví dụ ánh xạ countries.

```js
import React from 'react'
import ReactDOM from 'react-dom'

const countries = [
  { name: 'Finland', city: 'Helsinki' },
  { name: 'Sweden', city: 'Stockholm' },
  { name: 'Denmark', city: 'Copenhagen' },
  { name: 'Norway', city: 'Oslo' },
  { name: 'Iceland', city: 'Reykjavík' },
]

// Country component
const Country = ({ country: { name, city } }) => {
  return (
    <div>
      <h1>{name}</h1>
      <small>{city}</small>
    </div>
  )
}

// countries component
const Countries = ({ countries }) => {
  const countryList = countries.map((country) => (
    <Country key={country.name} country={country} />
  ))
  return <div>{countryList}</div>
}
const App = () => (
  <div className='container'>
    <div>
      <h1>Countries List</h1>
      <Countries countries={countries} />
    </div>
  </div>
)

const rootElement = document.getElementById('root')
ReactDOM.render(<App />, rootElement)
```

# Bài tập

## Bài tập: Level 1

1. Tại sao bạn cần ánh xạ một mảng?
2. Tại sao cần key (khóa) khi ánh xạ mảng?
3. Tầm quan trọng của destructuring (phá vỡ cấu trúc) trong code là gì?
4. Destructuring có làm code của bạn sạch và dễ đọc hơn không?

## Bài tập: Level 2

1. Trong thiết kế sau, số chẵn màu xanh lá, số lẻ màu vàng và số nguyên tố màu đỏ. Xây dựng các màu này bằng React component (thành phần React)

![Number Generator](../images/day_6_number_generater_exercise.png)

2. Tạo các màu hexadecimal (mã màu thập lục phân) sau bằng React component

![Number Generator](../images/day_6_hexadecimal_colors_exercise.png)

## Bài tập: Level 3

1. Tạo nhóm bar (thanh) sau bằng [dữ liệu](../06_Day_Map_List_Keys/06_map_list_keys_boilerplate/src/data/ten_most_highest_populations.js) đã cho

![Ten most highest populations](../images/day_6_ten_highest_populations_exercise.png)

🎉 XIN CHÚC MỪNG ! 🎉

[<< Ngày 5](./../05_Day_Props/05_props.md) | [Ngày 7 >>](../07_Day_Class_Components/07_class_components.md)



