<div align="center">
  <h1> 30 Days Of React: Cấu Trúc Thư Mục Dự Án React</h1>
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

[<< Ngày 9](../09_Day_Conditional_Rendering/09_conditional_rendering.md) | [Ngày 11 >>](../11_Day_Events/11_events.md)

![30 Days of React banner](../images/30_days_of_react_banner_day_10.jpg)

- [Cấu Trúc Thư Mục Dự Án React và Quy Tắc Đặt Tên File](#react-project-folder-structure-and-file-naming)
  - [Quy Tắc Đặt Tên File](#file-naming)
  - [Thư Mục](#folder)
  - [Thư Mục Components](#components-folder)
  - [Fragments](#fragments)
- [Bài Tập](#exercises)
  - [Bài Tập: Cấp 1](#exerciseslevel-1)
  - [Bài Tập: Cấp 2](#exerciseslevel-2)
  - [Bài Tập: Cấp 3](#exercises-level-3)

# Cấu Trúc Thư Mục Dự Án React và Quy Tắc Đặt Tên File

Không có một cách cố định nào để sử dụng một cấu trúc thư mục hoặc quy tắc đặt tên file duy nhất trong dự án React. Phần lớn, những lựa chọn này sẽ do nhóm phát triển quyết định. Đôi khi một công ty sẽ có các hướng dẫn riêng về quy tắc viết code, cấu trúc thư mục và đặt tên file. Không có cách đúng hay sai tuyệt đối khi tổ chức một dự án React, nhưng một số cấu trúc sẽ tốt hơn cho khả năng mở rộng, bảo trì, dễ thao tác và dễ hiểu. Nếu bạn muốn tìm hiểu thêm về cấu trúc thư mục, bạn có thể tham khảo các bài viết sau.

- [React Folder Structure by https://www.devaradise.com ](https://www.devaradise.com/react-project-folder-structure)
- [React Folder Structure by www.robinwieruch.de ](https://www.robinwieruch.de/react-folder-structure)
- [React Folder Structure by Faraz Ahmad](https://dev.to/farazamiruddin/an-opinionated-guide-to-react-folder-structure-file-naming-1l7i)
- [React Folder Structure by https://maxrozen.com/](https://maxrozen.com/guidelines-improve-react-app-folder-structure/)

Tôi sử dụng kết hợp nhiều quy tắc khác nhau. Nếu bạn thích, bạn có thể làm theo, nhưng hãy giữ một cấu trúc mà bạn cảm thấy hợp lý với mình.

## Quy Tắc Đặt Tên File

Trong tất cả các dự án React của tôi, tôi sẽ sử dụng kiểu đặt tên CamelCase cho tất cả các component (thành phần). Tôi thích sử dụng tên dài, mô tả rõ ràng.

## Thư Mục

Tôi thấy dễ dàng khi đặt tất cả hình ảnh, icon và font vào thư mục assets và tất cả các file CSS vào thư mục styles. Tất cả các component sẽ nằm trong thư mục components.

Từ trước đến nay, chúng ta đã làm việc trên file index.js. Chúng ta có rất nhiều component trong index.js. Hôm nay, chúng ta sẽ chuyển mỗi component sang một file riêng và import tất cả các file đó vào App.js. Trong quá trình này, bạn sẽ thấy cấu trúc thư mục của tôi. Hiện tại, chúng ta đang ở thư mục src. Tất cả cấu trúc thư mục sẽ nằm trong thư mục src. Hãy bắt đầu từ file index.js. Ngoài file index.js, hãy tạo thêm file App.js và chuyển hầu hết các component sang App.js tạm thời.
File index.js là cửa ngõ để kết nối component với index.html.

```js
// src/index.js
// index.js
import React from 'react'
import ReactDOM from 'react-dom'

const App = () => <h1>Welcome to 30 Days Of React</h1>

const rootElement = document.getElementById('root')
ReactDOM.render(<App />, rootElement)
```

Trong đoạn code trên, chúng ta có component App. Hãy tạo component App sang file riêng, App.js

```js
// src/App.js
import React from 'react
const App = () => <h1>Welcome to 30 Days Of React</h1>
```

Chúng ta cần export (xuất) component để import (nhập) nó ở file khác. Chúng ta có thể export dưới dạng default hoặc named export (xuất mặc định hoặc xuất theo tên). Trong một file, chúng ta chỉ có một default export và nhiều named export. Đầu tiên, hãy thực hiện xuất theo tên và sau đó là xuất mặc định.

Chúng ta chỉ cần thêm từ khóa export trước _let_ hoặc _const_ để tạo named export.

```js
// src/App.js
import React from 'react

// named export (xuất theo tên) với arrow function (hàm mũi tên)
export const App = () => <h1>Welcome to 30 Days Of React</h1>
```

Xuất với function declaration (khai báo hàm thông thường)

```js
// src/App.js
import React from 'react
// named export (xuất theo tên) với regular function (hàm thông thường)
export function App () {
return <h1>Welcome to 30 Days Of React</h1>
}
```

Bây giờ, hãy import component App từ file App.js vào index.js.

```js
// index.js
import React from 'react'
import ReactDOM from 'react-dom'
import { App } from './App'

const rootElement = document.getElementById('root')
ReactDOM.render(<App />, rootElement)
```

Chúng ta đã thấy cách xuất theo tên, bây giờ hãy thực hiện xuất mặc định. Có hai cách, nhưng nên dùng cách thứ hai nếu xuất component vì đôi khi chúng ta có thể liên kết component với một higher order component (component bậc cao hơn).

```js
// src/App.js
import React from 'react
// export default (xuất mặc định) với arrow function
export default const App = () => <h1>Welcome to 30 Days Of React</h1>

```

```js
// src/App.js
import React from 'react
// export default (xuất mặc định) với arrow function
export default function App () {
  return <h1>Welcome to 30 Days Of React</h1>
}
```

```js
// src/App.js
// Được khuyến nghị dùng trong hầu hết các trường hợp
import React from 'react
const App = () => <h1>Welcome to 30 Days Of React</h1>
export default App
```

Nếu một component được xuất mặc định thì khi import không cần dùng dấu ngoặc nhọn.

```js
// index.js
import React from 'react'
import ReactDOM from 'react-dom'
import App from './App'

const rootElement = document.getElementById('root')
ReactDOM.render(<App />, rootElement)
```

Nếu bạn nhớ, chúng ta đã tạo các component sau đây và đã đặt chúng chung một chỗ. Làm như vậy không dễ thao tác. Bây giờ chúng ta sẽ chuyển tất cả các component sang file riêng.

```js
// index.js
import React from 'react'
import ReactDOM from 'react-dom'
import asabenehImage from './images'
import { countriesData } from './data/countries'

// Header component
class Header extends React.Component {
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

const Country = ({
  country: { name, capital, flag, languages, population, currency },
}) => {
  const formatedCapital =
    capital.length > 0 ? (
      <>
        <span>Capital: </span>
        {capital}
      </>
    ) : (
      ''
    )
  const formatLanguage = languages.length > 1 ? `Languages` : `Language`
  return (
    <div className='country'>
      <div className='country_flag'>
        <img src={flag} alt={name} />
      </div>
      <h3 className='country_name'>{name.toUpperCase()}</h3>
      <div class='country_text'>
        <p>{formatedCapital}</p>
        <p>
          <span>{formatLanguage}: </span>
          {languages.join(', ')}
        </p>
        <p>
          <span>Population: </span>
          {population.toLocaleString()}
        </p>
        <p>
          <span>Currency: </span>
          {currency}
        </p>
      </div>
    </div>
  )
}

// User Card Component
const UserCard = () => (
  <div className='user-card'>
    <img src={asabenehImage} alt='asabeneh image' />
    <h2>Asabeneh Yetayeh</h2>
  </div>
)

// Hexadecimal color generator
const hexaColor = () => {
  let str = '0123456789abcdef'
  let color = ''
  for (let i = 0; i < 6; i++) {
    let index = Math.floor(Math.random() * str.length)
    color += str[index]
  }
  return '#' + color
}

const HexaColor = () => <div>{hexaColor()}</div>

const Message = ({ message }) => (
  <div>
    <h1>{message}</h1>
  </div>
)
const Login = () => (
  <div>
    <h3>Please Login</h3>
  </div>
)
const Welcome = (props) => (
  <div>
    <h1>Welcome to 30 Days Of React</h1>
  </div>
)

// A button component
const Button = ({ text, onClick, style }) => (
  <button style={style} onClick={onClick}>
    {text}
  </button>
)

// TechList Component
// class base component
class TechList extends React.Component {
  render() {
    const { techs } = this.props
    const techsFormatted = techs.map((tech) => <li key={tech}>{tech}</li>)
    return techsFormatted
  }
}

// Main Component
// Class Component
class Main extends React.Component {
  render() {
    const {
      techs,
      greetPeople,
      handleTime,
      loggedIn,
      handleLogin,
      message,
    } = this.props
    console.log(message)

    const status = loggedIn ? <Welcome /> : <Login />
    return (
      <main>
        <div className='main-wrapper'>
          <p>Prerequisite to get started react.js:</p>
          <ul>
            <TechList techs={this.props.techs} />
          </ul>
          {techs.length === 3 && (
            <p>You have all the prerequisite courses to get started React</p>
          )}
          <div>
            <Button
              text='Show Time'
              onClick={handleTime}
              style={buttonStyles}
            />{' '}
            <Button
              text='Greet People'
              onClick={greetPeople}
              style={buttonStyles}
            />
            {!loggedIn && <p>Please login to access more information about 30 Days Of React challenge</p>}
          </div>
          <div style={{ margin: 30 }}>
            <Button
              text={loggedIn ? 'Logout' : 'Login'}
              style={buttonStyles}
              onClick={handleLogin}
            />
            <br />
            {status}
          </div>
          <Message message={message} />
        </div>
      </main>
    )
  }
}

// CSS styles in JavaScript Object
const buttonStyles = {
  backgroundColor: '#61dbfb',
  padding: 10,
  border: 'none',
  borderRadius: 5,
  margin: 3,
  cursor: 'pointer',
  fontSize: 22,
  color: 'white',
  margin: '0 auto',
}

// Footer Component
// Class component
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
  state = {
    loggedIn: false,
    techs: ['HTML', 'CSS', 'JS'],
    message: 'Click show time or Greet people to change me',
  }
  handleLogin = () => {
    this.setState({
      loggedIn: !this.state.loggedIn,
    })
  }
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
    return `${month} ${date}, ${year}`
  }
  handleTime = () => {
    let message = this.showDate(new Date())
    this.setState({ message })
  }
  greetPeople = () => {
    let message = 'Welcome to 30 Days Of React Challenge, 2020'
    this.setState({ message })
  }

  render() {
    const data = {
      welcome: '30 Days Of React',
      title: 'Getting Started React',
      subtitle: 'JavaScript Library',
      author: {
        firstName: 'Asabeneh',
        lastName: 'Yetayeh',
      },
      date: 'Oct 9, 2020',
    }
    const techs = ['HTML', 'CSS', 'JavaScript']

    return (
      <div className='app'>
        {this.state.backgroundColor}
        <Header data={data} />

        <Main
          techs={techs}
          handleTime={this.handleTime}
          greetPeople={this.greetPeople}
          loggedIn={this.state.loggedIn}
          handleLogin={this.handleLogin}
          message={this.state.message}
        />

        <Footer date={new Date()} />
      </div>
    )
  }
}

const rootElement = document.getElementById('root')
ReactDOM.render(<App />, rootElement)
```

## Thư Mục Components

Bên trong thư mục src sẽ chứa tất cả các component

```sh
src
  App.js
  index.js
  components
   -auth
    -Signup.js
    -Signin.js
    -Forgotpassword.js
    -Resetpassord.js
  header
   -Header.js
  footer
   -Footer.js
  assets
   -images
   -icnons
   - fonts
  styles
   -button.js
   -button.scss
 utils
  -random-id.js
  -display-time.js
  -generate-color.js
 shared
  -Button.js
  -InputField.js
  -TextAreaField.js
```

Hãy tạo thư mục components bên trong src và bên trong components hãy tạo thư mục header. Tạo file Header.js bên trong thư mục header.

```js
// src/components/header/Header.js
import React from 'react'

const Header = (props) => {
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

export default Header
```

Tương tự như Header, hãy chuyển tất cả các component sang file riêng của chúng.
Tất cả các file CSS trên index.html sẽ được chuyển vào thư mục styles và sau đó mỗi phần sẽ được tách ra file riêng, hãy kiểm tra thư mục styles.

## Fragments (Mảnh ghép)

Fragments là cách để tránh tạo ra các phần tử cha không cần thiết trong JSX. Hãy thử triển khai fragment. Chúng ta import fragment từ module react. Như bạn thấy bên dưới, chúng ta import React và fragment cùng nhau bằng dấu phẩy.

```js
import React, { Fragment } from 'react'

const Skills = () => {
  return (
    <Fragment>
      <li>HTML</li>
      <li>CSS</li>
      <li>JavaScript</li>
    </Fragment>
  )
}
const RequiredSkills = () => {
  return (
    <ul>
      <Skills />
    </ul>
  )
}
```

Cũng có thể chỉ import fragment từ React như bên dưới.

```js
import React from 'react'

const Skills = () => {
  return (
    <React.Fragment>
      <li>HTML</li>
      <li>CSS</li>
      <li>JavaScript</li>
    </React.Fragment>
  )
}

const RequiredSkills = () => {
  return (
    <ul>
      <Skills />
    </ul>
  )
}
```

Ở phiên bản React mới nhất, cũng có thể viết mà không cần import, chỉ dùng dấu (<> </>)

```js
import React from 'react'

// Được khuyến nghị
const Skills = () => {
  return (
    <>
      <li>HTML</li>
      <li>CSS</li>
      <li>JavaScript</li>
    </>
  )
}

const RequiredSkills = () => {
  return (
    <ul>
      <Skills />
    </ul>
  )
}
```

Khi tạo component dạng class (lớp), chúng ta thường dùng React.Component, nhưng có thể chỉ import Component để code gọn hơn. Xem ví dụ:

```js
import React from 'react'

// không import Component
// Không khuyến nghị
class App extends React.Component {
  render() {
    return <h1> 30 Days of React </h1>
  }
}
```

```js
import React, { Component } from 'react'

// Khuyến nghị
class App extends Component {
  render() {
    return <h1> 30 Days of React </h1>
  }
}
```

Làm tốt lắm. Đã đến lúc luyện tập cho não và cơ bắp của bạn.

# Bài Tập

## Bài Tập: Cấp 1

1. Tầm quan trọng của cấu trúc thư mục và quy tắc đặt tên file trong React là gì?
2. Làm thế nào để export file?
3. Làm thế nào để import file?
4. Tạo một component hoặc module và export nó dưới dạng named hoặc default export
5. Tạo một component hoặc module và import nó
6. Thay đổi tất cả các component bạn có sang cấu trúc thư mục khác

## Bài Tập: Cấp 2

1. Tạo một portfolio đơn giản sử dụng các component đã tạo. Thực hiện chế độ dark mode bằng cách sử dụng hàm đã viết ở thử thách ngày 8.

## Bài Tập: Cấp 3

Sắp ra mắt

🎉 XIN CHÚC MỪNG ! 🎉

[<< Ngày 9](../09_Day_Conditional_Rendering/09_conditional_rendering.md) | [Ngày 11 >>](../11_Day_Events/11_events.md)


