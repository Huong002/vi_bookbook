<div align="center">
  <h1> 30 Days Of React: Class Components (Các thành phần lớp) </h1>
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

[<< Ngày 6](../06_Day_Map_List_Keys/06_map_list_keys.md) | [Ngày 8 >>](../08_Day_States/08_states.md)

![30 Days of React banner](../images/30_days_of_react_banner_day_7.jpg)

- [Class Components (Các thành phần lớp)](#class-components)
  - [Truy cập props trong Class components](#accessing-props-in-class-components)
  - [Các phương thức trong Class based component](#methods-in-class-based-component)
- [Bài tập](#exercises)
  - [Bài tập: Cấp độ 1](#exercises-level-1)
  - [Bài tập: Cấp độ 2](#exercises-level-2)
  - [Bài tập: Cấp độ 3](#exercises-level-3)

# Class Components (Các thành phần lớp)

Ở các phần trước, chúng ta đã tìm hiểu về JSX, functional component (thành phần hàm) và props. Trong phần này, chúng ta sẽ tìm hiểu về class components (các thành phần lớp) hoặc stateful component (thành phần có trạng thái). Chỉ các thành phần dựa trên class (lớp) mới có state (trạng thái) và các phương thức vòng đời (life cycle methods). Tuy nhiên, sau phiên bản React 16.8.0, functional components (thành phần hàm) cũng có thể có state và vòng đời thông qua React Hooks. Trong thử thách 30 Days Of React, chúng ta sẽ học React trước và sau 16.8.0, nghĩa là cả phiên bản cũ và mới nhất. Có rất nhiều mã nguồn được viết bằng phiên bản cũ và đôi khi cần phải chuyển đổi. Ngoài ra, để hiểu React thật sự, bạn cần hiểu cả class based component (thành phần dựa trên lớp).

Tất cả các thành phần trước đó đều là functional components (thành phần hàm). Bây giờ chúng ta sẽ tạo class based component (thành phần dựa trên lớp). Class based component (thành phần dựa trên lớp) được tạo bằng class (lớp) JavaScript và kế thừa từ Component (thành phần) của React. Hãy học cách tạo class based component (thành phần dựa trên lớp) bằng cách chuyển đổi các functional components (thành phần hàm) đã tạo trước đó. Việc chuyển đổi này chỉ để học cách chuyển đổi từ functional sang class component.

```js
// Pure JavaScript class (lớp) và child (con)
// Hãy tưởng tượng đây là những gì chúng ta import từ React package
class Component {
  constructor(props) {}
}

// Đây là cách chúng ta tạo class based components (thành phần dựa trên lớp) bằng cách kế thừa từ parent (cha)
class Child extends Component {
  constructor(props) {
    super(props)
  }
}
```

Functional React component (Thành phần hàm React)

```js
// index.js

import React from 'react'
import ReactDOM from 'react-dom'
// Header Component
// Functional component (thành phần hàm)
const Header = () => (
  <header>
    <div className='header-wrapper'>
      <h1>Welcome to 30 Days Of React</h1>
      <h2>Getting Started React</h2>
      <h3>JavaScript Library</h3>
      <p>Asabeneh Yetayeh</p>
      <small>Oct 6, 2020</small>
    </div>
  </header>
)
const rootElement = document.getElementById('root')
ReactDOM.render(<Header />, rootElement)
```

Class based React component (Thành phần React dựa trên lớp) là một child (con) của React.Component và có phương thức render (kết xuất) tích hợp sẵn, có thể có constructor (hàm khởi tạo).

```js
//index.js

import React from 'react'
import ReactDOM from 'react-dom'

// class based component (thành phần dựa trên lớp)
class Header extends React.Component {
  render() {
    return (
      <header>
        <div className='header-wrapper'>
          <h1>Welcome to 30 Days Of React</h1>
          <h2>Getting Started React</h2>
          <h3>JavaScript Library</h3>
          <p>Asabeneh Yetayeh</p>
          <small>Oct 7, 2020</small>
        </div>
      </header>
    )
  }
}

const rootElement = document.getElementById('root')
ReactDOM.render(<Header />, rootElement)
```

Hãy xem thành phần trên với constructor (hàm khởi tạo):

```js
//index.js

import React from 'react'
import ReactDOM from 'react-dom'

// class base component (thành phần dựa trên lớp)
class Header extends React.Component {
  constructor(props) {
    super(props)
    // mã bên trong constructor chạy trước bất kỳ mã nào khác
  }
  render() {
    return (
      <header>
        <div className='header-wrapper'>
          <h1>Welcome to 30 Days Of React</h1>
          <h2>Getting Started React</h2>
          <h3>JavaScript Library</h3>
          <p>Asabeneh Yetayeh</p>
          <small>Oct 7, 2020</small>
        </div>
      </header>
    )
  }
}
const rootElement = document.getElementById('root')
ReactDOM.render(<Header />, rootElement)
```

Hãy chuyển tất cả functional component (thành phần hàm) sang class based components (thành phần dựa trên lớp):

```js
// TechList Component
// functional component (thành phần hàm)
const TechList = () => {
  const techs = ['HTML', 'CSS', 'JavaScript']
  const techsFormatted = techs.map((tech) => <li key={tech}>{tech}</li>)
  return techsFormatted
}

// TechList Component
// class base component (thành phần dựa trên lớp)
class TechList extends React.Component {
  constructor(props) {
    super(props)
  }
  render() {
    const techs = ['HTML', 'CSS', 'JavaScript']
    const techsFormatted = techs.map((tech) => <li key={tech}>{tech}</li>)
    return techsFormatted
  }
}

// Main Component
// Functional Component (thành phần hàm)
const Main = () => (
  <main>
    <div className='main-wrapper'>
      <p>Prerequisite to get started react.js:</p>
      <ul>
        <TechList />
      </ul>
    </div>
  </main>
)

// Main Component
// Class Component (thành phần lớp)
class Main extends React.Component {
  constructor(props) {
    super(props)
  }
  render() {
    return (
      <main>
        <div className='main-wrapper'>
          <p>Prerequisite to get started react.js:</p>
          <ul>
            <TechList />
          </ul>
        </div>
      </main>
    )
  }
}

// Footer Component
// Functional component (thành phần hàm)
const Footer = () => (
  <footer>
    <div className='footer-wrapper'>
      <p>Copyright 2020</p>
    </div>
  </footer>
)

// Footer Component
// Class component (thành phần lớp)
class Footer extends React.Component {
  constructor(props) {
    super(props)
  }
  render() {
    return (
      <footer>
        <div className='footer-wrapper'>
          <p>Copyright 2020</p>
        </div>
      </footer>
    )
  }
}

// The App, hoặc parent (cha) hoặc container component (thành phần chứa)
// Functional Component (thành phần hàm)
const App = () => (
  <div className='app'>
    <Header />
    <Main />
    <Footer />
  </div>
)

// The App, hoặc parent (cha) hoặc container component (thành phần chứa)
// Class Component (thành phần lớp)
class App extends React.Component {
  constructor(props) {
    super(props)
  }
  render() {
    return (
      <div className='app'>
        <Header />
        <Main />
        <Footer />
      </div>
    )
  }
}
```

Hãy đặt tất cả các class based components (thành phần dựa trên lớp) vào cùng một file.

```js
//index.js

import React from 'react'
import ReactDOM from 'react-dom'

// class base component (thành phần dựa trên lớp)
class Header extends React.Component {
  constructor(props) {
    super(props)
    // mã bên trong constructor chạy trước bất kỳ mã nào khác
  }
  render() {
    return (
      <header>
        <div className='header-wrapper'>
          <h1>Welcome to 30 Days Of React</h1>
          <h2>Getting Started React</h2>
          <h3>JavaScript Library</h3>
          <p>Asabeneh Yetayeh</p>
          <small>Oct 7, 2020</small>
        </div>
      </header>
    )
  }
}

// TechList Component
// class base component (thành phần dựa trên lớp)
class TechList extends React.Component {
  constructor(props) {
    super(props)
  }
  render() {
    const techs = ['HTML', 'CSS', 'JavaScript']
    const techsFormatted = techs.map((tech) => <li key={tech}>{tech}</li>)
    return techsFormatted
  }
}

// Main Component
// Class Component (thành phần lớp)
class Main extends React.Component {
  constructor(props) {
    super(props)
  }
  render() {
    return (
      <main>
        <div className='main-wrapper'>
          <p>Prerequisite to get started react.js:</p>
          <ul>
            <TechList />
          </ul>
        </div>
      </main>
    )
  }
}

// Footer Component
// Class component (thành phần lớp)
class Footer extends React.Component {
  constructor(props) {
    super(props)
  }
  render() {
    return (
      <footer>
        <div className='footer-wrapper'>
          <p>Copyright 2020</p>
        </div>
      </footer>
    )
  }
}

// The App, hoặc parent (cha) hoặc container component (thành phần chứa)
// Class Component (thành phần lớp)
class App extends React.Component {
  constructor(props) {
    super(props)
  }
  render() {
    return (
      <div className='app'>
        <Header />
        <Main />
        <Footer />
      </div>
    )
  }
}

const rootElement = document.getElementById('root')
ReactDOM.render(<App />, rootElement)
```

## Truy cập props trong Class components (thành phần lớp)

Chúng ta đã nói rằng props là phương tiện để truyền dữ liệu từ component này sang component khác, hoặc có thể gọi props là bộ mang dữ liệu. Vì vậy, chúng ta cũng cần xử lý props trong class based component (thành phần dựa trên lớp). Chúng ta có thể truy cập props của class based component bằng từ khóa _this_. Xem ví dụ dưới đây.

```js
// index.js

import React from 'react'
import ReactDOM from 'react-dom'

// class based component (thành phần dựa trên lớp)
class Header extends React.Component {
  constructor(props) {
    super(props)
    // mã bên trong constructor chạy trước bất kỳ mã nào khác
  }
  render() {
    return (
      <header>
        <div className='header-wrapper'>
          <h1>{this.props.data.welcome}</h1>
          <h2>{this.props.data.title}</h2>
          <h3>
            {this.props.data.author.firstName} {this.props.data.author.lastName}
          </h3>
          <small>{this.props.data.date}</small>
        </div>
      </header>
    )
  }
}
const App = () => {
  const data = {
    welcome: 'Welcome to 30 Days Of React',
    title: 'Getting Started React',
    subtitle: 'JavaScript Library',
    author: {
      firstName: 'Asabeneh',
      lastName: 'Yetayeh',
    },
    date: 'Oct 7, 2020',
  }

  return (
    <div className='app'>
      <Header data={data} />
    </div>
  )
}

const rootElement = document.getElementById('root')
ReactDOM.render(<App />, rootElement)
```

Như bạn thấy ở ví dụ trên, để lấy dữ liệu từ props, chúng ta phải viết _props.data_ mỗi lần. Chúng ta có thể tránh lặp lại này bằng cách sử dụng destructuring (phân rã).

```js
// index.js

import React from 'react'
import ReactDOM from 'react-dom'

// class based component (thành phần dựa trên lớp)
class Header extends React.Component {
  constructor(props) {
    super(props)
    // mã bên trong constructor chạy trước bất kỳ mã nào khác
  }
  render() {
    console.log(this.props.data)
    const {
      welcome,
      title,
      subtitle,
      author: { firstName, lastName },
      date,
    } = this.props.data

    return (
      <header>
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
}
const App = () => {
  const data = {
    welcome: 'Welcome to 30 Days Of React',
    title: 'Getting Started React',
    subtitle: 'JavaScript Library',
    author: {
      firstName: 'Asabeneh',
      lastName: 'Yetayeh',
    },
    date: 'Oct 6, 2020',
  }

  return (
    <div className='app'>
      <Header data={data} />
    </div>
  )
}

const rootElement = document.getElementById('root')
ReactDOM.render(<App />, rootElement)
```

Như bạn thấy, mã trên sạch hơn mã trước. Bây giờ, hãy làm sạch tất cả các thành phần và đặt chúng lại với nhau.

```js
// index.js

import React from 'react'
import ReactDOM from 'react-dom'

// class based component (thành phần dựa trên lớp)
class Header extends React.Component {
  constructor(props) {
    super(props)
    // mã bên trong constructor chạy trước bất kỳ mã nào khác
  }
  render() {
    console.log(this.props.data)
    const {
      welcome,
      title,
      subtitle,
      author: { firstName, lastName },
      date,
    } = this.props.data

    return (
      <header>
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
}

// TechList Component
// class base component (thành phần dựa trên lớp)
class TechList extends React.Component {
  constructor(props) {
    super(props)
  }
  render() {
    const { techs } = this.props
    const techsFormatted = techs.map((tech) => <li key={tech}>{tech}</li>)
    return techsFormatted
  }
}

// Main Component
// Class Component (thành phần lớp)
class Main extends React.Component {
  constructor(props) {
    super(props)
  }
  render() {
    return (
      <main>
        <div className='main-wrapper'>
          <p>Prerequisite to get started react.js:</p>
          <ul>
            <TechList techs={this.props.techs} />
          </ul>
        </div>
      </main>
    )
  }
}

// Footer Component
// Class component (thành phần lớp)
class Footer extends React.Component {
  constructor(props) {
    super(props)
  }
  render() {
    return (
      <footer>
        <div className='footer-wrapper'>
          <p>Copyright {this.props.date.getFullYear()}</p>
        </div>
      </footer>
    )
  }
}

class App extends React.Component {
  render() {
    const data = {
      welcome: 'Welcome to 30 Days Of React',
      title: 'Getting Started React',
      subtitle: 'JavaScript Library',
      author: {
        firstName: 'Asabeneh',
        lastName: 'Yetayeh',
      },
      date: 'Oct 7, 2020',
    }
    const techs = ['HTML', 'CSS', 'JavaScript']

    return (
      <div className='app'>
        <Header data={data} />
        <Main techs={techs} />
        <Footer date={new Date()} />
      </div>
    )
  }
}

const rootElement = document.getElementById('root')
ReactDOM.render(<App />, rootElement)
```

## Các phương thức trong Class based component (thành phần dựa trên lớp)

Chúng ta có thể truy cập các phương thức trong class based component (thành phần dựa trên lớp). Thường thì chúng ta viết các phương thức khác nhau ở parent component (thành phần cha) và truyền chúng xuống child components (thành phần con). Hãy xem cách triển khai.

Hãy thêm một phương thức vào thành phần này.

```js
//index.js

import React from 'react'
import ReactDOM from 'react-dom'

// class based component (thành phần dựa trên lớp)
class Header extends React.Component {
  greetPeople = () => {
    alert('Welcome to 30 Days Of React Challenge, 2020')
  }
  render() {
    return (
      <header>
        <div className='header-wrapper'>
          <h1>Welcome to 30 Days Of React</h1>
          <h2>Getting Started React</h2>
          <h3>JavaScript Library</h3>
          <p>Asabeneh Yetayeh</p>
          <small>Oct 7, 2020</small>
          <button onClick={this.greetPeople}> Greet </button>
        </div>
      </header>
    )
  }
}

const rootElement = document.getElementById('root')
ReactDOM.render(<Header />, rootElement)
```

Việc gọi phương thức sẽ được kích hoạt khi sự kiện xảy ra. Vì vậy, khi truyền một phương thức cho event listener (trình lắng nghe sự kiện), đừng gọi phương thức đó ngay lập tức.

Bây giờ, hãy thêm các phương thức cần thiết vào mã của chúng ta.

```js
// index.js

import React from 'react'
import ReactDOM from 'react-dom'
import asabenehImage from './images/asabeneh.jpg'

// Hàm hiển thị tháng ngày năm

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

// A button component
const Button = ({ text, onClick, style }) => (
  <button style={style} onClick={onClick}>
    {text}
  </button>
)

// CSS styles trong JavaScript Object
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

// class based component (thành phần dựa trên lớp)
class Header extends React.Component {
  constructor(props) {
    super(props)
    // mã bên trong constructor chạy trước bất kỳ mã nào khác
  }
  render() {
    console.log(this.props.data)
    const {
      welcome,
      title,
      subtitle,
      author: { firstName, lastName },
      date,
    } = this.props.data

    return (
      <header>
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
}

// TechList Component
// class base component (thành phần dựa trên lớp)
class TechList extends React.Component {
  constructor(props) {
    super(props)
  }
  render() {
    const { techs } = this.props
    const techsFormatted = techs.map((tech) => <li key={tech}>{tech}</li>)
    return techsFormatted
  }
}

// Main Component
// Class Component (thành phần lớp)
class Main extends React.Component {
  constructor(props) {
    super(props)
  }
  render() {
    return (
      <main>
        <div className='main-wrapper'>
          <p>Prerequisite to get started react.js:</p>
          <ul>
            <TechList techs={this.props.techs} />
          </ul>
          <UserCard user={this.props.user} />
          <Button
            text='Greet People'
            onClick={this.props.greetPeople}
            style={buttonStyles}
          />
          <Button
            text='Show Time'
            onClick={this.props.handleTime}
            style={buttonStyles}
          />
        </div>
      </main>
    )
  }
}

// Footer Component
// Class component (thành phần lớp)
class Footer extends React.Component {
  constructor(props) {
    super(props)
  }
  render() {
    return (
      <footer>
        <div className='footer-wrapper'>
          <p>Copyright {this.props.date.getFullYear()}</p>
        </div>
      </footer>
    )
  }
}

class App extends React.Component {
  showDate = (time) => {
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
  handleTime = () => {
    alert(this.showDate(new Date()))
  }
  greetPeople = () => {
    alert('Welcome to 30 Days Of React Challenge, 2020')
  }
  render() {
    const data = {
      welcome: 'Welcome to 30 Days Of React',
      title: 'Getting Started React',
      subtitle: 'JavaScript Library',
      author: {
        firstName: 'Asabeneh',
        lastName: 'Yetayeh',
      },
      date: 'Oct 7, 2020',
    }
    const techs = ['HTML', 'CSS', 'JavaScript']

    // Sao chép author từ data sang biến user bằng spread operator
    const user = { ...data.author, image: asabenehImage }

    return (
      <div className='app'>
        <Header data={data} />
        <Main
          user={user}
          techs={techs}
          handleTime={this.handleTime}
          greetPeople={this.greetPeople}
        />

        <Footer date={new Date()} />
      </div>
    )
  }
}

const rootElement = document.getElementById('root')
ReactDOM.render(<App />, rootElement)
```

Thông thường, container hoặc parent component (thành phần cha) có thể được viết dưới dạng class component (thành phần lớp) và các thành phần khác là functional hoặc presentational components (thành phần trình bày). Dữ liệu thường chảy từ parent component (thành phần cha) xuống child component (thành phần con) và là một chiều (unidirectional). Tuy nhiên, phiên bản mới nhất của React cho phép chúng ta viết mọi thành phần trong ứng dụng chỉ bằng functional components (thành phần hàm). Điều này trước đây là không thể.
Ở phần tiếp theo, chúng ta sẽ tìm hiểu về state (trạng thái) - trái tim của React. State cho phép component React render lại khi có sự thay đổi về state.

# Bài tập

## Bài tập: Cấp độ 1

1. Làm thế nào để viết một hàm JavaScript thuần túy?
2. Kế thừa (inheritance) là gì và làm thế nào để tạo một child (con) từ parent class (lớp cha)?
3. Class based React component (thành phần React dựa trên lớp) là gì?
4. Sự khác biệt giữa functional React component (thành phần hàm React) và class based React component (thành phần React dựa trên lớp) là gì?
5. Khi nào chúng ta cần sử dụng class based components (thành phần dựa trên lớp) thay vì functional components (thành phần hàm)?
6. Các trường hợp sử dụng của class based component (thành phần dựa trên lớp) là gì?
7. Bạn thường sử dụng loại thành phần nào nhiều hơn? functional hay class-based component?
8. React life cycle (vòng đời React) là gì? (chưa được đề cập)
9. State (trạng thái) trong React là gì? (chưa được đề cập)

## Bài tập: Cấp độ 2

Tìm hiểu thêm về class based component (thành phần dựa trên lớp) bằng cách chuyển đổi các bài tập của các ngày trước sang class based components.

## Bài tập: Cấp độ 3

Sắp ra mắt ...

🎉 XIN CHÚC MỪNG ! 🎉

[<< Ngày 6](../06_Day_Map_List_Keys/06_map_list_keys.md) | [Ngày 8 >>](../08_Day_States/08_states.md)


