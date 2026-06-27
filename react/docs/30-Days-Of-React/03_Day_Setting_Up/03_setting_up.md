<div align="center">
  <h1> 30 Days Of React: Setting Up (Thiết lập) </h1>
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
</div>

[<< Ngày 2](../02_Day_Introduction_to_React/02_introduction_to_react.md) | [Ngày 4 >>](../04_Day_Components/04_components.md)

![30 Days of React banner](../images/30_days_of_react_banner_day_3.jpg)

- [Thiết lập](#setting-up)
  - [Node](#node)
  - [Module (mô-đun)](#module)
  - [Package (gói)](#package)
  - [Node Package Manager(NPM)](#node-package-managernpm)
  - [Visual Studio Code](#visual-studio-code)
  - [Browser (trình duyệt)](#browser)
  - [Visual Studio Extensions (tiện ích mở rộng)](#visual-studio-extensions)
  - [Create React App](#create-react-app)
- [Ứng dụng React đầu tiên của bạn](#your-first-react-app)
  - [React Boilerplate (mẫu khởi tạo)](#react-boilerplate)
  - [Styles in JSX (kiểu trong JSX)](#styles-in-jsx)
  - [Injecting data to JSX elements (chèn dữ liệu vào phần tử JSX)](#injecting-data-to-jsx-elements)
  - [Importing Media Objects in React (nhập đối tượng media trong React)](#importing-media-objects-in-react)
- [Bài tập](#exercises)
  - [Bài tập: Cấp độ 1](#exercises-level-1)
  - [Bài tập: Cấp độ 2](#exercises-level-2)
  - [Bài tập: Cấp độ 3](#exercises-level-3)

# Thiết lập

Ở phần trước, chúng ta đã học về JSX và truy cập các package (gói) React và ReactDOM thông qua CDN. Tuy nhiên, trong các dự án thực tế, thay vì dùng CDN, bạn sẽ sử dụng package create-react-app để tạo dự án React khởi đầu (boilerplate). _create-react-app_ ban đầu được phát hành vào ngày 22/07/2016. Trước đó, các lập trình viên phải tự cấu hình webpack (trình đóng gói module JavaScript), babel và các package cần thiết một cách thủ công, việc này thường mất nửa tiếng hoặc hơn. Giờ đây, create-react-app sẽ lo mọi thứ, bạn chỉ cần tập trung phát triển sản phẩm thay vì mất thời gian cấu hình dự án. Trước khi bắt đầu sử dụng các công cụ khác nhau, hãy cùng tìm hiểu ngắn gọn về các công cụ sẽ dùng trong thử thách này. Bạn không cần hiểu hết mọi thứ, tôi sẽ cố gắng giới thiệu ngắn gọn về các công nghệ thường dùng khi làm việc với React.

## Node

Node là môi trường thực thi JavaScript cho phép JavaScript chạy trên máy chủ. Node được tạo ra năm 2009 và đóng vai trò lớn trong sự phát triển của JavaScript. Ứng dụng React mặc định chạy tại localhost 3000. create-react-app đã cấu hình sẵn một máy chủ node cho ứng dụng React. Đó là lý do chúng ta cần node và node modules (các mô-đun node). Chúng ta sẽ tìm hiểu create-react-app ngay sau đây.

Nếu bạn chưa có node, hãy cài đặt nó. Cài đặt [node.js](https://nodejs.org/en/).

![Node download](../images/download_node.png)

Sau khi tải về, nhấp đúp để cài đặt

![Install node](../images/install_node.png)

Bạn có thể kiểm tra node đã cài chưa bằng cách mở terminal hoặc command prompt và nhập lệnh sau:

```sh
asabeneh $ node -v
v12.18.0
```

## Module (mô-đun)

Một hoặc nhiều hàm có thể được export (xuất ra) và import (nhập vào) khi cần, có thể được đưa vào dự án.
Trong React, chúng ta không dùng thẻ link để truy cập module (mô-đun) hoặc package (gói), thay vào đó chúng ta import (nhập) module. Hãy xem cách import và export một module:

```js
// math.js
export const addTwo = (a, b) => a + b
export const multiply = (a, b) => a * b
export const subtract = (a, b) => a - b

export default (function doSomeMath() {
  return {
    addTwo,
    multiply,
    subtract,
  }
})()
```

Bây giờ hãy import các module từ _math.js_ sang file khác:

```js
// index.js
// import doSomeMath từ math.js (có thể có hoặc không có phần mở rộng)
import doSomeMath from './math.js'

// import các module khác
// vì các module này không export mặc định nên phải destructure (phân rã)
import { addTwo, multiply, subtract } from './math.js'

import * as everything from './math.js' // import tất cả còn lại
console.log(addTwo(5, 5))
console.log(doSomeMath.addTwo(5, 5))
console.log(everything)
```

Sau này, khi bạn thấy _import React from 'react'_ hoặc _import ReactDOM from 'react-dom'_ bạn sẽ không còn ngạc nhiên.

## Package (gói)

Package là một module hoặc tập hợp các module. Ví dụ, React, ReactDOM là các package.

## Node Package Manager(NPM)

NPM được tạo ra năm 2010. Bạn không cần cài NPM riêng - khi cài node sẽ có luôn NPM. NPM là trình quản lý package mặc định cho Node.js. Nó cho phép người dùng sử dụng và phân phối các module JavaScript có sẵn trong registry (kho lưu trữ). NPM cho phép tạo, sử dụng và phân phối package. NPM cũng đóng vai trò lớn trong sự phát triển của JavaScript. Hiện tại có hơn 350.000 package trong registry của NPM. Hãy xem create-react-app trên registry của NPM. Số lượt tải cho thấy độ phổ biến của package.

![NPM create-react-app](../images/npm_registry.png)

## Visual Studio Code

Chúng ta sẽ dùng Visual Studio Code làm trình soạn thảo mã nguồn. [Tải về](https://code.visualstudio.com) và cài đặt nếu bạn chưa có.

## Browser (trình duyệt)

Chúng ta sẽ dùng Google Chrome

## Visual Studio Extensions (tiện ích mở rộng)

Bạn có thể cài các tiện ích mở rộng sau cho Visual Studio Code

- Prettier
- ESLint
- Bracket Pair Colorizer
- ES7 React/Redux/GraphQL/React-Native snippets

## Create React App

Để tạo dự án react bạn có thể dùng một trong các cách sau. Giả sử bạn đã cài node. Mở command line interface (CLI), git bash hoặc terminal trên Mac hoặc Linux. Sau đó chạy lệnh sau. Tôi dùng git bash.

```sh
Asabeneh@DESKTOP-KGC1AKC MINGW64 ~/Desktop
$ npx create-react-app name-of-your-project
```

Nếu bạn không muốn gõ npx mỗi lần tạo dự án, bạn có thể cài package create-react-app toàn cục bằng lệnh sau.

```sh
Asabeneh@DESKTOP-KGC1AKC MINGW64 ~/Desktop
$ npm install -g create-react-app
```

Sau khi cài create-react-app, bạn tạo ứng dụng React như sau:

```sh
Asabeneh@DESKTOP-KGC1AKC MINGW64 ~/Desktop
$ create-react-app name-of-project
```

# Ứng dụng React đầu tiên của bạn

```sh
Asabeneh@DESKTOP-KGC1AKC MINGW64 ~
\$ cd Desktop/
```

```sh
Asabeneh@DESKTOP-KGC1AKC MINGW64 ~/Desktop
\$ npx create-react-app 30-days-of-react
```

```sh
Asabeneh@DESKTOP-KGC1AKC MINGW64 ~/Desktop
\$ cd 30-days-of-react/
```

```sh
Asabeneh@DESKTOP-KGC1AKC MINGW64 ~/Desktop/30-days-of-react (master)
\$ npm start
```

Bây giờ ứng dụng React của bạn sẽ chạy tại localhost 3000. Vào file App.js và sửa nội dung, bạn sẽ thấy thay đổi ngay trên trình duyệt.
Để dừng server, nhấn Ctrl + C trong CLI.

![React Starting](../images/react_app_starting.png)

## React Boilerplate (mẫu khởi tạo)

Hãy xem mẫu khởi tạo React được tạo bởi create-react-app. Mỗi khi bạn tạo dự án mới, bạn chạy create-react-app và đặt tên dự án.

Trong mẫu khởi tạo React sau, có ba thư mục: node_modules, public và src. Ngoài ra còn có .gitignore, README.md, package.json và yarn.lock. Một số bạn có thể có package-lock.json thay cho yarn.lock.

Bạn nên biết các thư mục và file này.

- node_modules - lưu trữ tất cả package node cần thiết cho ứng dụng React.

- Public

  - index.html - file HTML duy nhất của toàn bộ ứng dụng

  - favicon.ico - file icon
  - manifest.json - dùng để biến ứng dụng thành progressive web app
  - các ảnh khác - ảnh open graph (ảnh hiển thị khi chia sẻ link lên mạng xã hội)
  - robots.txt - thông tin về việc website có cho phép web scraping không

- src

  - App.css, index.css - các file CSS khác nhau
  - index.js - file kết nối các component với index.html
  - App.js - nơi thường import các component trình bày
  - serviceWorker.js: dùng để thêm tính năng progressive web app
  - setupTests.js - để viết các test case

- package.json- Danh sách các package ứng dụng sử dụng
- .gitignore - Mẫu khởi tạo React đã khởi tạo git, .gitignore giúp loại trừ file/thư mục không push lên GitHub
- README.md - File markdown để viết tài liệu
- yarn.lock hoặc package-lock.json - dùng để khóa phiên bản package

![React Boilerplate](../images/react_boilerplate.png)

Giờ hãy xóa các file không cần thiết, chỉ giữ lại file cần dùng.

Sau khi xóa, cấu trúc boilerplate sẽ như sau:

![React Boilerplate Cleaned](../images/react_bolier_plate_cleaned.png)

Giờ hãy viết code trong index.js. Đầu tiên, import React và ReactDOM. React cho phép viết JSX, ReactDOM để render JSX lên DOM. ReactDOM có phương thức render. Hãy dùng các phần tử JSX đã tạo ở Ngày 2. Phương thức render của ReactDOM nhận hai tham số: một JSX hoặc component và root.

```js
//index.js
// import react và react-dom package

import React from 'react'
import ReactDOM from 'react-dom'

const jsxElement = <h1>This is a JSX element</h1>
const rootElement = document.getElementById('root')

ReactDOM.render(jsxElement, rootElement)
```

```html
<!-- index.html -->
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1" />
    <link
      href="https://fonts.googleapis.com/css?family=Montserrat:300,400,500|Roboto:300,400,500&display=swap"
      rel="stylesheet"
    />
    <meta
      name="description"
      content="Web site created using create-react-app"
    />

    <title>30 Days Of React App</title>
  </head>
  <body>
    <div id="root"></div>
  </body>
</html>
```

Nếu ứng dụng không chạy, vào thư mục dự án và chạy lệnh sau

```sh
Asabeneh@DESKTOP-KGC1AKC MINGW64 ~/Desktop/30-days-of-react (master)
\$ npm start
```

Nếu không có lỗi, ứng dụng React sẽ mở trên trình duyệt.

![JSX using create react app](../images/jsx_use_create_react_app.png)

Hãy viết thêm phần tử JSX và render lên trình duyệt. Biểu thức này là phần tử JSX gồm thẻ h2.

```js
const title = <h2>Getting Started React</h2>
```

Thêm nội dung vào JSX trước đó và đổi tên thành header.

```js
const header = (
  <header>
    <h1>Welcome to 30 Days Of React</h1>
    <h2>Getting Started React</h2>
    <h3>JavaScript Library</h3>
  </header>
)
```

Render lên trình duyệt, cần dùng ReactDOM.

```js
//index.js
// import react và react-dom package

import React from 'react'
import ReactDOM from 'react-dom'

const header = (
  <header>
    <h1>Welcome to 30 Days Of React</h1>
    <h2>Getting Started React</h2>
    <h3>JavaScript Library</h3>
    <p>Asabeneh Yetayeh</p>
    <small>Oct 2, 2020</small>
  </header>
)
const rootElement = document.getElementById('root')

ReactDOM.render(header, rootElement)
```

![JSX using create react app](../images/rendering_more_jsx_content_create_react_app.png)

Giờ hãy thêm tất cả JSX đã tạo ở Ngày 2.

```js
//index.js
// import react và react-dom package
import React from 'react'
import ReactDOM from 'react-dom'

// JSX element, header
const header = (
  <header>
    <h1>Welcome to 30 Days Of React</h1>
    <h2>Getting Started React</h2>
    <h3>JavaScript Library</h3>
    <p>Asabeneh Yetayeh</p>
    <small>Oct 2, 2020</small>
  </header>
)

// JSX element, main
const main = (
  <main>
    <p>Prerequisite to get started react.js:</p>
    <ul>
      <li>HTML</li>
      <li>CSS</li>
      <li>JavaScript</li>
    </ul>
  </main>
)

// JSX element, footer
const footer = (
  <footer>
    <p>Copyright 2020</p>
  </footer>
)

// JSX element, app, container hoặc parent
const app = (
  <div>
    {header}
    {main}
    {footer}
  </div>
)

const rootElement = document.getElementById('root')
// render phần tử JSX bằng package ReactDOM
// ReactDOM có phương thức render nhận hai tham số
ReactDOM.render(app, rootElement)
// hoặc
//  ReactDOM.render([header, main, footer], rootElement)
```

![JSX using create react app to render more jsx](../images/rendering_multiple_jsx_elements_create-react_app.png)

## Styles in JSX (kiểu trong JSX)

Hãy áp dụng style cho phần tử JSX. Có thể style JSX bằng inline, internal hoặc external CSS. Giờ hãy áp dụng inline style cho từng phần tử JSX.

```js
// index.js
import React from 'react'
import ReactDOM from 'react-dom'

const headerStyles = {
  backgroundColor: '#61DBFB',
  fontFamily: 'Helvetica Neue',
  padding: 25,
  lineHeight: 1.5,
}

// JSX element, header
const header = (
  <header style={headerStyles}>
    <div className='header-wrapper'>
      <h1>Welcome to 30 Days Of React</h1>
      <h2>Getting Started React</h2>
      <h3>JavaScript Library</h3>
      <p>Asabeneh Yetayeh</p>
      <small>Oct 2, 2020</small>
    </div>
  </header>
)

// JSX element, main
const mainStyles = {
  backgroundColor: '#F3F0F5',
}
const main = (
  <main style={mainStyles}>
    <p>Prerequisite to get started react.js:</p>
    <ul>
      <li>HTML</li>
      <li>CSS</li>
      <li>JavaScript</li>
    </ul>
  </main>
)

const footerStyles = {
  backgroundColor: '#61DBFB',
}
// JSX element, footer
const footer = (
  <footer style={footerStyles}>
    <p>Copyright 2020</p>
  </footer>
)

// JSX element, app
const app = (
  <div className='app'>
    {header}
    {main}
    {footer}
  </div>
)

const rootElement = document.getElementById('root')
// render phần tử JSX bằng package ReactDOM
ReactDOM.render(app, rootElement)
```

![Inline styling JSX](../images/styling_jsx_inline_create_react_app.png)

Giờ hãy áp dụng internal style, đặt toàn bộ CSS trong phần header của index.html.

```js
// index.js
import React from 'react'
import ReactDOM from 'react-dom'
// JSX element, header
const header = (
  <header>
    <div className='header-wrapper'>
      <h1>Welcome to 30 Days Of React</h1>
      <h2>Getting Started React</h2>
      <h3>JavaScript Library</h3>
      <p>Instructor: Asabeneh Yetayeh</p>
      <small>Date: Oct 1, 2020</small>
    </div>
  </header>
)

// JSX element, main
const main = (
  <main>
    <div className='main-wrapper'>
      <p>
        Prerequisite to get started{' '}
        <strong>
          <em>react.js</em>
        </strong>
        :
      </p>
      <ul>
        <li>HTML</li>
        <li>CSS</li>
        <li> JavaScript</li>
      </ul>
    </div>
  </main>
)

// JSX element, footer
const footer = (
  <footer>
    <div className='footer-wrapper'>
      <p>Copyright 2020</p>
    </div>
  </footer>
)

// JSX element, app
const app = (
  <div className='app'>
    {header}
    {main}
    {footer}
  </div>
)

const rootElement = document.getElementById('root')
// render phần tử JSX bằng package ReactDOM
ReactDOM.render(app, rootElement)
```

![Inline styling JSX](../images/js_internal_style_create_react_app.png)

## Injecting data to JSX elements (chèn dữ liệu vào phần tử JSX)

```js
// index.js
import React from 'react'
import ReactDOM from 'react-dom'
// Lấy phần tử root từ tài liệu HTML

// JSX element, header
const welcome = 'Welcome to 30 Days Of React'
const title = 'Getting Started React'
const subtitle = 'JavaScript Library'
const author = {
  firstName: 'Asabeneh',
  lastName: 'Yetayeh',
}
const date = 'Oct 2, 2020'

// JSX element, header
const header = (
  <header>
    <div className='header-wrapper'>
      <h1>{welcome}</h1>
      <h2>{title}</h2>
      <h3>{subtitle}</h3>
      <p>
        Instructor: {author.firstName} {author.lastName}
      </p>
      <small>Date: {date}</small>
    </div>
  </header>
)

const numOne = 3
const numTwo = 2

const result = (
  <p>
    {numOne} + {numTwo} = {numOne + numTwo}
  </p>
)

const yearBorn = 1820
const currentYear = new Date().getFullYear()
const age = currentYear - yearBorn
const personAge = (
  <p>
    {' '}
    {author.firstName} {author.lastName} is {age} years old
  </p>
)

// JSX element, main
const techs = ['HTML', 'CSS', 'JavaScript']
const techsFormatted = techs.map((tech) => <li>{tech}</li>)

// JSX element, main
const main = (
  <main>
    <div className='main-wrapper'>
      <p>
        Prerequisite to get started{' '}
        <strong>
          <em>react.js</em>
        </strong>
        :
      </p>
      <ul>{techsFormatted}</ul>
      {result}
      {personAge}
    </div>
  </main>
)

const copyRight = 'Copyright 2020'

// JSX element, footer
const footer = (
  <footer>
    <div className='footer-wrapper'>
      <p>{copyRight}</p>
    </div>
  </footer>
)

// JSX element, app
const app = (
  <div className='app'>
    {header}
    {main}
    {footer}
  </div>
)

const rootElement = document.getElementById('root')
// render phần tử JSX bằng package ReactDOM
ReactDOM.render(app, rootElement)
```

![Inline styling JSX](../images/inecting_data_to_jsx_create_react_app.png)

## Importing Media Objects in React (nhập đối tượng media trong React)

Làm thế nào để import ảnh, video và audio trong React? Hãy xem cách import ảnh trước.
Tạo thư mục images trong src và lưu một ảnh vào đó. Ví dụ lưu ảnh asabeneh.jpg và import ảnh này vào index.js. Sau khi import, chèn vào biểu thức JSX user. Xem code bên dưới.

```js
// index.js
import React from 'react'
import ReactDOM from 'react-dom'
import asabenehImage from './images/asabeneh.jpg'

const user = (
  <div>
    <img src={asabenehImage} alt='asabeneh image' />
  </div>
)

const rootElement = document.getElementById('root')
// render phần tử JSX bằng package ReactDOM
ReactDOM.render(user, rootElement)
```

![Rendering image](../images/rendering_image.png)

Chèn user vào phần tử main JSX và xem kết quả:

```js
// index.js
import React from 'react'
import ReactDOM from 'react-dom'
// Lấy phần tử root từ tài liệu HTML
import asabenehImage from './images/asabeneh.jpg'
// JSX element, header
const welcome = 'Welcome to 30 Days Of React'
const title = 'Getting Started React'
const subtitle = 'JavaScript Library'
const author = {
  firstName: 'Asabeneh',
  lastName: 'Yetayeh',
}
const date = 'Oct 2, 2020'

// JSX element, header
const header = (
  <header>
    <div className='header-wrapper'>
      <h1>{welcome}</h1>
      <h2>{title}</h2>
      <h3>{subtitle}</h3>
      <p>
        Instructor: {author.firstName} {author.lastName}
      </p>
      <small>Date: {date}</small>
    </div>
  </header>
)

const numOne = 3
const numTwo = 2

const result = (
  <p>
    {numOne} + {numTwo} = {numOne + numTwo}
  </p>
)

const yearBorn = 1820
const currentYear = new Date().getFullYear()
const age = currentYear - yearBorn
const personAge = (
  <p>
    {' '}
    {author.firstName} {author.lastName} is {age} years old
  </p>
)

// JSX element, main
const techs = ['HTML', 'CSS', 'JavaScript']
const techsFormatted = techs.map((tech) => <li>{tech}</li>)

const user = (
  <div>
    <img src={asabenehImage} alt='asabeneh image' />
  </div>
)

// JSX element, main
const main = (
  <main>
    <div className='main-wrapper'>
      <p>
        Prerequisite to get started{' '}
        <strong>
          <em>react.js</em>
        </strong>
        :
      </p>
      <ul>{techsFormatted}</ul>
      {result}
      {personAge}
      {user}
    </div>
  </main>
)

const copyRight = 'Copyright 2020'

// JSX element, footer
const footer = (
  <footer>
    <div className='footer-wrapper'>
      <p>{copyRight}</p>
    </div>
  </footer>
)

// JSX element, app
const app = (
  <div className='app'>
    {header}
    {main}
    {footer}
  </div>
)

const rootElement = document.getElementById('root')
// render phần tử JSX bằng package ReactDOM
ReactDOM.render(app, rootElement)
```

![All JSX together final](../images/all_jsx_final.png)

Bạn có thể tìm thấy mã boilerplate tại [đây](../03/../03_Day_Setting_Up/30-days-of-react_boilerplate)

# Bài tập

## Bài tập: Cấp độ 1

1. Module (mô-đun) là gì?
2. Package (gói) là gì?
3. Sự khác biệt giữa module và package là gì?
4. NPM là gì?
5. Webpack là gì?
6. Làm thế nào để tạo dự án React mới?
7. Các file và thư mục trong thư mục dự án (package.json, package-lock.json hoặc yarn.lock, .gitignore, node_modules và public) là gì?
8. Trình soạn thảo mã nguồn yêu thích của bạn là gì (tôi tin là Visual Studio Code)?
9. Thêm các tiện ích mở rộng cho Visual Studio Code để tăng năng suất (ví dụ: prettier, ESLint...).
10. Thử tạo một module tùy chỉnh ở file khác và import vào index.js.

## Bài tập: Cấp độ 2

1. Import và render các ảnh sau
   ![Front end](../images/frontend_technologies.png)

2. Dùng các phần tử HTML h1, p, input và button để tạo thiết kế sau bằng JSX

![News Letter](../images/news_letter_design.png)

## Bài tập: Cấp độ 3

1. Thiết kế thẻ người dùng sau.

![User Card](../images/user_card_design_jsx.png)

🎉 XIN CHÚC MỪNG ! 🎉

[<< Ngày 2](../02_Day_Introduction_to_React/02_introduction_to_react.md) | [Ngày 4 >>](../04_Day_Components/04_components.md)


