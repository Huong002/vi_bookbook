<div align="center">
  <h1> 30 Days Of React:Third Party Packages (Các gói bên thứ ba)</h1>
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

[<< Ngày 14](../14_Day_Component_Life_Cycles/14_component_life_cycles.md) | [Ngày 16 >>](../16_Higher_Order_Component/16_higher_order_component.md)

![30 Days of React banner](../images/30_days_of_react_banner_day_15.jpg)

- [Third Party Packages (Các gói bên thứ ba)](#third-party-packages)
  - [NPM hoặc Yarn](#npm-or-yarn)
    - [node-sass](#node-sass)
    - [CSS modules (module CSS)](#css-modules)
    - [axios](#axios)
    - [react-icons](#react-icons)
    - [moment](#moment)
    - [styled-components](#styled-components)
    - [reactstrap](#reactstrap)
    - [lodash](#lodash)
- [Bài tập](#exercises)
  - [Bài tập: Cấp độ 1](#exercises-level-1)
  - [Bài tập: Cấp độ 2](#exercises-level-2)
  - [Bài tập: Cấp độ 3](#exercises-level-3)

# Third Party Packages (Các gói bên thứ ba)

Có hơn 1.4 triệu gói JavaScript trên kho npm. Hiện nay gần như đã có gói cho mọi loại vấn đề. Chúng ta không cần phải tạo lại bánh xe mà chỉ cần biết cách sử dụng bánh xe đó. Trong phần này, chúng ta sẽ học cách sử dụng các gói npm và triển khai các gói phổ biến nhất cho ứng dụng React. Tính đến ngày 10 tháng 10 năm 2020, các gói phổ biến trên kho npm, tổng số gói, số lượt tải về mỗi tuần và mỗi tháng như hình dưới.

![NPM packages](../images/npm_package_day_15.png)

Một lúc nào đó bạn sẽ cần các gói sau trong ứng dụng React của mình. Đặc biệt node-sass, moment và axios rất quan trọng cho một số dự án.

- [node-sass](https://www.npmjs.com/package/node-sass)
- [moment](https://www.npmjs.com/package/moment)
- [axios](https://www.npmjs.com/package/axios)
- [react-icons](https://react-icons.github.io/react-icons/)
- [styled-components](https://styled-components.com/)
- [reactstrap](https://reactstrap.github.io/)
- [lodash](https://www.npmjs.com/package/lodash)
- [uuid](https://www.npmjs.com/package/uuid)

## NPM hoặc Yarn

Bạn có thể dùng npm hoặc yarn để cài đặt các gói. Nếu muốn dùng [yarn](https://yarnpkg.com) bạn cần cài đặt riêng. Tôi khuyên bạn nên chỉ dùng một công cụ quản lý gói trong một ứng dụng, không dùng cả hai cùng lúc.

Hãy xem cách cài đặt gói cho ứng dụng. Đầu tiên, vào thư mục dự án và gõ lệnh sau.

```sh
// cú pháp, có thể dùng i hoặc install
npm i package-name
// hoặc
yarn add package-name
```

### node-sass

Sass là một CSS preprocess (tiền xử lý CSS) cho phép viết hàm CSS, lồng ghép và nhiều tính năng khác. Hãy cài đặt node-sass để tận dụng sức mạnh của Sass.

Dùng npm:

```sh
Asabeneh@DESKTOP-KGC1AKC MINGW64 ~/Desktop/30-days-of-react$ npm install node-sass
```

Dùng yarn:

```sh
Asabeneh@DESKTOP-KGC1AKC MINGW64 ~/Desktop/30-days-of-react$ yarn add node-sass
```

Sau khi cài đặt node-sass bạn có thể bắt đầu dùng Sass trong React. Tạo thư mục styles và trong đó tạo file test.scss. Import file này vào component (thành phần) bạn đang làm hoặc vào index.js. Bạn không cần import node-sass vào component.

```css
/* ./styles/header.scss */
header {
  background-color: #61dbfb;
  padding: 25;
  padding: 10px;
  margin: 0;
}
```

```js
// Header.js
import React from 'react'
import './styles/header.scss
const Header = () = (
   <header>
          <div className='header-wrapper'>
            <h1>30 Days Of React</h1>
            <h2>Getting Started React</h2>
            <h3>JavaScript Library</h3>
            <p>Instructor: Asabeneh Yetayeh</p>
            <small>Oct 15, 2020</small>
          </div>
        </header>
)

export default Header
```

```js
// App.js

import React, { Component } from 'react'
import ReactDOM from 'react-dom'
import './styles/header.scss

class App extends Component {
  render() {
    return (
      <div className='App'>
       <Header />
      </div>
    )
  }
}

const rootElement = document.getElementById('root')
ReactDOM.render(<App />, rootElement)
```

### CSS modules (module CSS)

Ngoài Sass, bạn cũng nên biết cách dùng CSS module trong React. Bạn không cần cài thêm gói để dùng CSS module trong ứng dụng React. CSS module có thể dùng với CSS thuần hoặc với Sass. Quy tắc đặt tên cho CSS module là tên cụ thể, dấu chấm và module (vd: test.module.css hoặc test.module.scss)

Đặt tên:

```js
// đặt tên cho Sass
// đặt tên cho CSS
;[name].module.scss[name].module.css
```

```css
/* ./styles/header.module.scss */
.header {
  background-color: #61dbfb;
  padding: 25;
  padding: 10px;
  margin: 0;
}
.header-wrapper {
  font-weight:500
  border: 5px solid orange;
}
```

```js
// Header.js
import React from 'react'
import headerStyles from  './styles/header.module.scss
// Chúng ta có thể destructure (phân rã) tên class (lớp)
const {header, headerWrapper} = headerStyles
const Header = () = (
   <header className = {headerStyles.header}>
          <div className={headerStyles.headerWrapper}>
            <h1>30 Days Of React</h1>
            <h2>Getting Started React</h2>
            <h3>JavaScript Library</h3>
            <p>Instructor: Asabeneh Yetayeh</p>
            <small>Oct 15, 2020</small>
          </div>
        </header>
)

export default Header
```

```js
// App.js

import React, { Component } from 'react'
import ReactDOM from 'react-dom'
import './styles/header.scss

class App extends Component {
  render() {
    return (
      <div className='App'>
       <Header />
      </div>
    )
  }
}

const rootElement = document.getElementById('root')
ReactDOM.render(<App />, rootElement)
```

### axios

Axios là thư viện JavaScript giúp gửi HTTP request (yêu cầu HTTP) để lấy dữ liệu. Trong phần này chúng ta sẽ xem ví dụ về request GET. Tuy nhiên, có thể thực hiện tất cả các loại request với [axios](https://github.com/axios/axios) (GET, POST, PUT, PATCH, DELETE).

Dùng npm:

```sh
Asabeneh@DESKTOP-KGC1AKC MINGW64 ~/Desktop/30-days-of-react$ npm install axios
```

Dùng yarn:

```sh
Asabeneh@DESKTOP-KGC1AKC MINGW64 ~/Desktop/30-days-of-react$ yarn add axios
```

```js
import React, { Component } from 'react'
// axios là package (gói) giúp
// gửi request (yêu cầu) tới server để lấy dữ liệu
import axios from 'axios'
import ReactDOM from 'react-dom'

class App extends Component {
  state = {
    data: [],
  }
  componentDidMount() {
    const API_URL = 'https://restcountries.eu/rest/v2/all'
    axios
      .get(API_URL)
      .then((response) => {
        this.setState({
          data: response.data,
        })
      })
      .catch((error) => {
        console.log(error)
      })
  }

  renderCountries = () => {
    return this.state.data.map((country) => {
      const languageOrLanguages =
        country.languages.length > 1 ? 'Langauges' : 'Language'
      const formatLanguages = country.languages
        .map(({ name }) => name)
        .join(', ')
      return (
        <div>
          <div>
            {' '}
            <img src={country.flag} alt={country.name} />{' '}
          </div>
          <div>
            <h1>{country.name}</h1>
            <p>Capital: {country.capital}</p>
            <p>
              {languageOrLanguages}: {formatLanguages}
            </p>
            <p>Population: {country.population}</p>
          </div>
        </div>
      )
    })
  }
  render() {
    return (
      <div className='App'>
        <h1>Fetching Data Using Axios</h1>
        <div>
          <p>There are {this.state.data.length} countries in the api</p>
          <div className='countries-wrapper'>{this.renderCountries()}</div>
        </div>
      </div>
    )
  }
}

const rootElement = document.getElementById('root')
ReactDOM.render(<App />, rootElement)
```

Chúng ta có thể dùng axios với hàm async/await. Để dùng async/await cần tạo hàm riêng ngoài componentDidMount. Nếu dùng async/await thì phải xử lý lỗi bằng try/catch.

### react-icons

Icon (biểu tượng) là phần không thể thiếu của website. Để lấy các icon SVG khác nhau

Dùng npm:

```sh
Asabeneh@DESKTOP-KGC1AKC MINGW64 ~/Desktop/30-days-of-react$ npm install react-icons
```

Dùng yarn:

```sh
Asabeneh@DESKTOP-KGC1AKC MINGW64 ~/Desktop/30-days-of-react$ yarn add react-icons
```

```js
import React, { Component } from 'react'
import axios from 'axios'
import ReactDOM from 'react-dom'
import moment from 'moment'
import {
  TiSocialLinkedinCircular,
  TiSocialGithubCircular,
  TiSocialTwitterCircular,
} from 'react-icons/ti'

const Footer = () => (
  <footer>
    <h3>30 Days Of React</h3>
    <div>
      <TiSocialLinkedinCircular />
      <TiSocialGithubCircular />
      <TiSocialTwitterCircular />
    </div>
    <div>
      <small> Copyright &copy; {new Date().getFullYear()} </small>
    </div>
  </footer>
)

class App extends Component {
  render() {
    return (
      <div className='App'>
        <h1>Welcome to the world of Icons</h1>
        <Footer />
      </div>
    )
  }
}

const rootElement = document.getElementById('root')
ReactDOM.render(<App />, rootElement)
```

### moment

Moment là thư viện JavaScript nhỏ giúp định dạng thời gian khác nhau.

```sh
npm install moment
```

```js
import React, { Component } from 'react'
import ReactDOM from 'react-dom'

class App extends Component {
  render() {
    return (
      <div className='App'>
        <h1>How to use moment</h1>
        <p>This challenge was started {moment('2020-10-01').fromNow()}</p>
        <p>The challenge will be over in {moment('2020-10-30').fromNow()}</p>
        <p>Today is {moment(new Date()).format('MMMM DD, YYYY HH:mm')}</p>
      </div>
    )
  }
}

const rootElement = document.getElementById('root')
ReactDOM.render(<App />, rootElement)
```

### styled-components

Nó sử dụng tagged template literals (chuỗi mẫu có gắn thẻ) để style (tạo kiểu) cho component (thành phần). Nó loại bỏ việc phải ánh xạ giữa component và style. Nghĩa là khi bạn định nghĩa style, bạn thực sự tạo một component React bình thường, có style gắn liền với nó.

```js
import React, { Component } from 'react'
import ReactDOM from 'react-dom'
import styled from 'styled-components'

const Title = styled.h1`
  font-size: 70px;
  font-weight: 300;
`
const Header = styled.header`
  background-color: #61dbfb;
  padding: 25;
  padding: 10px;
  margin: 0;
`

class App extends Component {
  render() {
    return (
      <div className='App'>
        <Header>
          <div>
            <Title>30 Days Of React</Title>
            <h2>Getting Started React</h2>
            <h3>JavaScript Library</h3>
            <p>Instructor: Asabeneh Yetayeh</p>
            <small>Oct 15, 2020</small>
          </div>
        </Header>
      </div>
    )
  }
}

const rootElement = document.getElementById('root')
ReactDOM.render(<App />, rootElement)
```

### reactstrap

Gói [reactstrap](https://reactstrap.github.io/) cho phép sử dụng component (thành phần) với bootstrap.

### lodash

Theo tài liệu chính thức của lodash, 'Một thư viện tiện ích JavaScript hiện đại cung cấp tính mô-đun, hiệu năng và các tính năng bổ sung.'

Hãy học thêm cách dùng package _classnames_ và _validator_.

# Bài tập

## Bài tập: Cấp độ 1

1. Package (gói) là gì?
2. Third party package (gói bên thứ ba) là gì?
3. Bạn có bắt buộc phải dùng các gói bên thứ ba không?
4. Làm sao biết độ phổ biến và ổn định của một gói bên thứ ba?
5. Có bao nhiêu gói JavaScript trên kho npm?
6. Làm sao để cài đặt một gói bên thứ ba?
7. Bạn thường dùng những gói nào nhất?
8. Gói nào dùng để fetch data (lấy dữ liệu)?
9. Mục đích của package classnames là gì?
10. Mục đích của package validator là gì?

## Bài tập: Cấp độ 2

1. Học cách dùng Sass
2. Học cách dùng axios
3. Học cách dùng moment và react-icons
4. Dùng package validator để kiểm tra form bạn đã làm ở ngày 12
5. Dùng classnames để thay đổi class (lớp) dựa trên một số logic.

## Bài tập: Cấp độ 3

🎉 XIN CHÚC MỪNG ! 🎉

[<< Ngày 14](../14_Day_Component_Life_Cycles/14_component_life_cycles.md) | [Ngày 16 >>]()





