<div align="center">
  <h1>30 Days Of React: Giới thiệu về React Hooks</h1>
  <a class="header-badge" target="_blank" href="https://www.linkedin.com/in/asabeneh/">
  <img src="https://img.shields.io/badge/style--5eba00.svg?label=LinkedIn&logo=linkedin&style=social">
  </a>
  <a class="header-badge" target="_blank" href="https://twitter.com/Asabeneh">
  <img alt="Twitter Follow" src="https://img.shields.io/twitter/follow/asabeneh?style=social">
  </a>

<sub>Tác giả:
<a href="https://www.linkedin.com/in/asabeneh/" target="_blank">Asabeneh Yetayeh</a><br>
<small>Tháng 10, 2020</small>
</sub>

</div>

[<< Ngày 20](../20_projects/20_projects.md) | [Ngày 22>>]()

![30 Days of React banner](../images/30_days_of_react_banner_day_21.jpg)

- [Giới thiệu về React Hook](#giới-thiệu-về-react-hook)
  - [Basic Hooks (Hook cơ bản)](#basic-hooks)
    - [State Hook (Hook trạng thái)](#state-hook)
    - [Effect Hook (Hook hiệu ứng)](#effect-hook)
    - [Context Hook (Hook ngữ cảnh)](#context-hook)
  - [Additional Hook (Hook bổ sung)](#additional-hook)
- [Bài tập](#bài-tập)
  - [Bài tập: Level 1](#bài-tập-level-1)

# Giới thiệu về React Hook

Ở phần trước, bạn đã học cách sử dụng React với hooks (hook) theo phiên bản cũ. Hiện tại, hooks đã được giới thiệu vào React.

Hooks là một tính năng mới trong React 16.8. Chúng cho phép bạn sử dụng state (trạng thái), life cycle methods (phương thức vòng đời) và các tính năng khác của React mà không cần viết class component (thành phần lớp). Nếu sử dụng hooks, bạn chỉ cần sử dụng functional component (thành phần hàm) cho toàn bộ ứng dụng. Để hiểu chi tiết hơn, bạn có thể xem [tài liệu React](https://reactjs.org/docs/hooks-reference.html).

Nhiều hooks khác nhau đã được giới thiệu vào React: Hook cơ bản và hook bổ sung.

## Basic Hooks (Hook cơ bản)

Các hook cơ bản gồm:

- useState
- useEffect
- useContext

### State Hook (Hook trạng thái)

Sử dụng hooks, chúng ta có thể truy cập state (trạng thái) mà không cần viết class based component (thành phần dựa trên lớp). Hãy sử dụng ví dụ giống như chúng ta đã dùng cho class based component ở ngày 8.

Để sử dụng hooks, đầu tiên chúng ta cần import useState từ react. useState là một hàm nhận một đối số và trả về giá trị state hiện tại cùng với hàm cho phép bạn cập nhật nó.

```js
// index.js
import React, { useState } from 'react'
import ReactDOM from 'react-dom'

const App = () => {
  // Khai báo biến trạng thái mới
  const [count, setCount] = useState(0)

  return (
    <div className='App'>
      <h1>{count} </h1>
      <button onClick={() => setCount(count + 1)}>Add One</button>
    </div>
  )
}
const rootElement = document.getElementById('root')
ReactDOM.render(<App />, rootElement)
```

Chúng ta sử dụng setCount để cập nhật trạng thái. Giá trị trạng thái ban đầu là 0.

Trong ví dụ trên, chúng ta đã sử dụng phương thức tăng (increment). Hãy thêm cả phương thức giảm (decrement).

```js
// index.js
import React, { useState } from 'react'
import ReactDOM from 'react-dom'

const App = () => {
  // Khai báo biến trạng thái mới
  const [count, setCount] = useState(0)

  return (
    <div className='App'>
      <h1>{count} </h1>
      <button onClick={() => setCount(count + 1)}>Add One</button> <button onClick={() => setCount(count - 1)}>Minus One</button>
    </div>
  )
}
const rootElement = document.getElementById('root')
ReactDOM.render(<App />, rootElement)
```

Chúng ta cũng có thể viết hàm riêng thay vì viết trực tiếp trong dấu ngoặc nhọn.

```js
// index.js
import React, { useState } from 'react'
import ReactDOM from 'react-dom'

const App = () => {
  // Khai báo biến trạng thái mới
  const [count, setCount] = useState(0)
  const addOne = () => {
    let value = count + 1
    setCount(value)
  }
  const minusOne = () => {
    let value = count - 1
    setCount(value)
  }
  return (
    <div className='App'>
      <h1>{count} </h1>
      <button onClick={addOne}>Add One</button> <button onClick={minusOne}>Minus One</button>
    </div>
  )
}
const rootElement = document.getElementById('root')
ReactDOM.render(<App />, rootElement)
```

Hãy làm thêm ví dụ về state, trong ví dụ sau chúng ta sẽ phát triển một ứng dụng nhỏ hiển thị hình ảnh chó hoặc mèo.
Chúng ta có thể bắt đầu bằng cách đặt trạng thái ban đầu là mèo, sau đó khi nhấn nút sẽ chuyển sang chó và ngược lại. Chúng ta cần một hàm để thay đổi động vật luân phiên. Xem mã bên dưới. Nếu muốn xem trực tiếp, nhấn [vào đây](https://codepen.io/Asabeneh/full/LYVxKpq).

```js
// index.js
import React, { useState } from 'react'
import ReactDOM from 'react-dom'
const App = () => {
  // khai báo trạng thái
  const url =
    'https://www.smithsstationah.com/imagebank/eVetSites/Feline/01.jpg'

  const [image, setImage] = useState(url)

  const changeAnimal = () => {
    let dogURL =
      'https://static.onecms.io/wp-content/uploads/sites/12/2015/04/dogs-pembroke-welsh-corgi-400x400.jpg'
    let catURL =
      'https://www.smithsstationah.com/imagebank/eVetSites/Feline/01.jpg'
    let result = image === catURL ? dogURL : catURL
    setImage(result)
  }

  return (
    <div className='App'>
      <h1>30 Days Of React</h1>
      <div className='animal'>
        <img src={image} alt='animal' />
      </div>

      <button onClick={changeAnimal} class='btn btn-add'>
        Change
      </button>
    </div>
  )
}
const rootElement = document.getElementById('root')
ReactDOM.render(<App />, rootElement)
```

Bây giờ, hãy tổng hợp tất cả các đoạn mã chúng ta đã có và triển khai state bằng useState hook khi cần thiết.

```js
// index.js
import React, { useState } from 'react'
import ReactDOM from 'react-dom'
import asabenehImage from './images/asabeneh.jpg'
import './index.scss'

// Hàm hiển thị tháng ngày năm
const showDate = (time) => {
  const months = [
    'January',
    'February',
    'March',
    'April',
    'May',
    'June',
    'July',
    'August',
    'September',
    'October',
    'November',
    'December',
  ]

  const month = months[time.getMonth()].slice(0, 3)
  const year = time.getFullYear()
  const date = time.getDate()
  return ` ${month} ${date}, ${year}`
}

// User Card Component
const UserCard = ({ user: { firstName, lastName, image } }) => (
  <div className='user-card'>
    <img src={image} alt={firstName} />
    <h2>
      {firstName}
      {lastName}
    </h2>
  </div>
)

// Thành phần nút
const Button = ({ text, onClick, style }) => (
  <button style={style} onClick={onClick}>
    {text}
  </button>
)

// CSS styles dưới dạng đối tượng JavaScript
const buttonStyles = {
  backgroundColor: '#61dbfb',
  padding: 10,
  border: 'none',
  borderRadius: 5,
  margin: 3,
  cursor: 'pointer',
  fontSize: 18,
  color: 'white',
}

const Header = (props) => {
  const {
    welcome,
    title,
    subtitle,
    author: { firstName, lastName },
    date,
  } = props.data

  return (
    <header style={props.styles}>
      <div className='header-wrapper'>
        <h1>{welcome}</h1>
        <h2>{title}</h2>
        <h3>{subtitle}</h3>
        <p>
          {firstName} {lastName}
        </p>
        <small>{date}</small>
      </div>
    </header>
  )
}

const Count = ({ count, addOne, minusOne }) => (
  <div>
    <h1>{count} </h1>
    <div>
      <Button text='+1' onClick={addOne} style={buttonStyles} />
      <Button text='-1' onClick={minusOne} style={buttonStyles} />
    </div>
  </div>
)

// TechList Component
const TechList = (props) => {
  const { techs } = props
  const techsFormatted = techs.map((tech) => <li key={tech}>{tech}</li>)
  return techsFormatted
}

// Main Component
const Main = (props) => {
  const {
    techs,
    user,
    greetPeople,
    handleTime,
    changeBackground,
    count,
    addOne,
    minusOne,
  } = props
  return (
    <main>
      <div className='main-wrapper'>
        <p>Kiến thức cần có để bắt đầu với react.js:</p>
        <ul>
          <TechList techs={techs} />
        </ul>
        <UserCard user={user} />
        <Button
          text='Greet People'
          onClick={greetPeople}
          style={buttonStyles}
        />
        <Button text='Show Time' onClick={handleTime} style={buttonStyles} />
        <Button
          text='Change Background'
          onClick={changeBackground}
          style={buttonStyles}
        />
        <Count count={count} addOne={addOne} minusOne={minusOne} />
      </div>
    </main>
  )
}

// Footer Component
const Footer = (props) => {
  return (
    <footer>
      <div className='footer-wrapper'>
        <p>Bản quyền {props.date.getFullYear()}</p>
      </div>
    </footer>
  )
}

const App = (props) => {
  const [count, setCount] = useState(0)
  const [backgroundColor, setBackgroundColor] = useState('')

  const showDate = (time) => {
    const months = [
      'January',
      'February',
      'March',
      'April',
      'May',
      'June',
      'July',
      'August',
      'September',
      'October',
      'November',
      'December',
    ]

    const month = months[time.getMonth()].slice(0, 3)
    const year = time.getFullYear()
    const date = time.getDate()
    return ` ${month} ${date}, ${year}`
  }
  const addOne = () => {
    setCount(count + 1)
  }

  // phương thức trừ một vào trạng thái
  const minusOne = () => {
    setCount(count - 1)
  }
  const handleTime = () => {
    alert(showDate(new Date()))
  }
  const greetPeople = () => {
    alert('Chào mừng bạn đến với thử thách 30 Days Of React, 2020')
  }
  const changeBackground = () => {}

  const data = {
    welcome: 'Chào mừng đến với 30 Days Of React',
    title: 'Bắt đầu với React',
    subtitle: 'Thư viện JavaScript',
    author: {
      firstName: 'Asabeneh',
      lastName: 'Yetayeh',
    },
    date: 'Oct 7, 2020',
  }
  const techs = ['HTML', 'CSS', 'JavaScript']

  const user = { ...data.author, image: asabenehImage }

  return (
    <div className='app'>
      {backgroundColor}
      <Header data={data} />
      <Main
        user={user}
        techs={techs}
        handleTime={handleTime}
        greetPeople={greetPeople}
        changeBackground={changeBackground}
        addOne={addOne}
        minusOne={minusOne}
        count={count}
      />
      <Footer date={new Date()} />
    </div>
  )
}

const rootElement = document.getElementById('root')
ReactDOM.render(<App />, rootElement)
```

### Effect Hook (Hook hiệu ứng)

### Context Hook (Hook ngữ cảnh)

## Additional Hook (Hook bổ sung)

# Bài tập

## Bài tập: Level 1

Chuyển đổi tất cả những gì bạn đã viết sang React hooks.

🎉 XIN CHÚC MỪNG ! 🎉
[<< Ngày 20](../20_projects/20_projects.md) | [Ngày 22>>]()


