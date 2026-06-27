<div align="center">
  <h1> 30 Days Of React: Components (Thành phần) </h1>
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

[<< Ngày 3](../30-Days-Of-React/03_Day_Setting_Up/03_setting_up.md) | [Ngày 5 >>](../05_Day_Props/05_props.md)

![30 Days of React banner](../images/30_days_of_react_banner_day_4.jpg)

- [Thành phần (Components)](#components)
  - [Tổng quan về thành phần](#big-picture-of-components)
  - [Hàm JavaScript](#javascript-function)
  - [Class JavaScript (Lớp)](#javascript-class)
  - [Tạo React Component](#creating-react-component)
    - [Functional Component (Thành phần hàm)](#functional-component)
    - [Render thành phần](#rendering-components)
    - [Truyền dữ liệu vào JSX trong React Component](#injecting-data-to-jsx-in-react-component)
    - [Thêm về Functional components](#further-on-functional-components)
- [Bài tập: Thành phần](#exercises-components)
  - [Bài tập: Level 1](#exercises-level-1)
  - [Bài tập: Level 2](#exercises-level-2)
  - [Bài tập: Level 3](#exercises-level-3)

# Thành phần (Components)

Một thành phần React là một đoạn mã nhỏ, có thể tái sử dụng, chịu trách nhiệm cho một phần giao diện người dùng của ứng dụng. Một ứng dụng React là sự tổng hợp của các thành phần. React giúp chúng ta xây dựng các thành phần có thể tái sử dụng. Sơ đồ dưới đây minh họa các thành phần khác nhau. Tất cả các thành phần có màu viền khác nhau. Trong React, chúng ta kết hợp các thành phần lại với nhau để tạo thành một ứng dụng. Chúng ta sử dụng hàm JavaScript hoặc class (lớp) để tạo thành phần. Nếu sử dụng hàm, thành phần sẽ là functional component (thành phần hàm), còn nếu sử dụng class (lớp), thành phần sẽ là class-based component (thành phần dựa trên lớp).

Các loại thành phần:

- Functional Component / Presentational Component / Stateless Component / Dumb Component (Thành phần hàm / trình bày / không trạng thái / thành phần "ngu")
- Class Component / Container Component/ Statefull Component / Smart Component (Thành phần lớp / chứa / có trạng thái / thành phần "thông minh")

Phân loại thành phần ở trên không còn phù hợp với phiên bản React mới nhất, nhưng bạn nên biết các định nghĩa cũ và cách các phiên bản trước hoạt động.

Vậy, hãy chuyển tất cả JSX thành các thành phần. Thành phần trong React là hàm hoặc class (lớp) JavaScript, trả về một JSX. Tên thành phần phải bắt đầu bằng chữ hoa, và nếu tên gồm hai từ thì nên dùng CamelCase (viết hoa chữ cái đầu của mỗi từ).

## Tổng quan về thành phần

Ở phần trước, chúng ta đã đồng ý rằng một website hoặc ứng dụng được tạo thành từ các nút bấm, biểu mẫu, văn bản, đối tượng media, header (đầu trang), section (phần), article (bài viết) và footer (chân trang). Nếu chúng ta có một nút bấm "triệu đô", chúng ta có thể sử dụng lại nút này bất cứ khi nào cần, thay vì tạo lại mỗi lần. Điều này cũng áp dụng cho các trường nhập liệu, biểu mẫu, header hoặc footer. Đó là sức mạnh của thành phần. Trong sơ đồ dưới đây, header, main và footer là các thành phần. Bên trong main còn có thành phần user card và thành phần text section. Mỗi màu sắc khác nhau đại diện cho một thành phần. Bạn thấy bao nhiêu màu? Mỗi màu là một thành phần riêng biệt. Có năm thành phần trong sơ đồ này.

![Components](../images/components_example.png)

Trước khi bắt đầu với các thành phần React, hãy ôn lại về hàm và class (lớp) trong JavaScript.

## Hàm JavaScript

Một hàm JavaScript có thể là hàm thường hoặc hàm mũi tên (arrow function). Hai loại hàm này không hoàn toàn giống nhau, có một số khác biệt nhỏ.

```js
const getUserInfo = (firstName, lastName, country, title, skills) => {
  return `${firstName} ${lastName},  a ${title} developer based in ${country}. He knows ${skills.join(
    ' '
  )} `
}
// Khi gọi hàm này cần truyền tham số
const skills = ['HTML', 'CSS', 'JS', 'React']
console.log(
  getUserInfo('Asabeneh', 'Yetayeh', 'Phần Lan', 'FullStack Developer', skills)
)
```

## Class JavaScript (Lớp)

Class (lớp) là bản thiết kế của một đối tượng. Chúng ta khởi tạo (instantiate) một class để tạo ra các đối tượng khác nhau. Ngoài ra, chúng ta có thể tạo lớp con bằng cách kế thừa tất cả phương thức và thuộc tính của lớp cha.

```js
class Parent {
  constructor(firstName, lastName, country, title) {
    // liên kết các tham số với đối tượng lớp này bằng từ khóa this
    this.firstName = firstName
    this.lastName = lastName
    this.country = country
    this.title = title
  }
  getPersonInfo() {
    return `${this.firstName} ${this.lastName},  a ${this.title} developer base in ${this.country} `
  }
  parentMethod() {
    // code ở đây
  }
}

const p1 = new Parent('Asabeneh', 'Yetayeh', 'Phần Lan', 'FullStack Developer')

class Child extends Parent {
  constructor(firstName, lastName, country, title, skills) {
    super(firstName, lastName, country, title)
    this.skills = skills
    // liên kết tham số của lớp con với từ khóa this
  }
  getSkills() {
    let len = this.skills.length
    return len > 0 ? this.skills.join(' ') : 'Không tìm thấy kỹ năng'
  }
  childMethod() {
    // code ở đây
  }
}

const skills = ['HTML', 'CSS', 'JS', 'React']

const child = new Child(
  'Asabeneh',
  'Yetayeh',
  'Phần Lan',
  'FullStack Developer',
  skills
)
```

Chúng ta vừa ôn lại về hàm và class (lớp). Thành phần React được tạo từ hàm hoặc class (lớp) JavaScript, hãy cùng tạo một thành phần React.

## Tạo React Component

### Functional Component (Thành phần hàm)

Sử dụng hàm JavaScript, chúng ta có thể tạo thành phần React dạng hàm.

```js
// Cú pháp React component
// có thể là arrow function, function declaration hoặc function expression
const jsx = <tag> Nội dung </tag>
const ComponentName = () => {
  return jsx
}
```

Biểu thức sau là một phần tử JSX.

```js
// Phần tử JSX, header
const header = (
  <header style={headerStyles}>
    <div className='header-wrapper'>
      <h1>Welcome to 30 Days Of React</h1>
      <h2>Getting Started React</h2>
      <h3>JavaScript Library</h3>
      <p>Asabeneh Yetayeh</p>
      <small>Oct 3, 2020</small>
    </div>
  </header>
)

// React Component
const Header = () => {
  return header
}

// hoặc chỉ cần trả về JSX

const Header = () => {
  return (
    <header style={headerStyles}>
      <div className='header-wrapper'>
        <h1>Welcome to 30 Days Of React</h1>
        <h2>Getting Started React</h2>
        <h3>JavaScript Library</h3>
        <p>Asabeneh Yetayeh</p>
        <small>Oct 3, 2020</small>
      </div>
    </header>
  )
}

// Hoặc viết như sau
// Trả về JSX một cách tường minh
const Header = () => (
  <header style={headerStyles}>
    <div className='header-wrapper'>
      <h1>Welcome to 30 Days Of React</h1>
      <h2>Getting Started React</h2>
      <h3>JavaScript Library</h3>
      <p>Asabeneh Yetayeh</p>
      <small>Oct 3, 2020</small>
    </div>
  </header>
)
```

### Render thành phần

Bây giờ, hãy chuyển tất cả phần tử JSX thành các thành phần. Khi gọi phần tử JSX, chúng ta dùng dấu ngoặc nhọn, còn khi gọi thành phần thì dùng cú pháp <ComponentName />. Nếu truyền thuộc tính khi gọi tên thành phần, đó gọi là props (<ComponentName propsName = {'data-type'} />). Chúng ta sẽ nói về props ở phần sau. [Xem trực tiếp trên code pen](https://codepen.io/Asabeneh/full/wvaKKEM)

Hãy render thành phần _Header_ trước.

```js
// index.js
import React from 'react'
import ReactDOM from 'react-dom'

// Header Component
const Header = () => (
  <header>
    <div className='header-wrapper'>
      <h1>Welcome to 30 Days Of React</h1>
      <h2>Getting Started React</h2>
      <h3>JavaScript Library</h3>
      <p>Asabeneh Yetayeh</p>
      <small>Oct 3, 2020</small>
    </div>
  </header>
)

const rootElement = document.getElementById('root')
// render phần tử JSX bằng package ReactDOM
ReactDOM.render(<Header />, rootElement)
```

Bây giờ, hãy tạo thành phần App, bao gồm Header, Main và Footer. Sau đó, thành phần App sẽ được render lên DOM.

```js
// index.js
import React from 'react'
import ReactDOM from 'react-dom'
import asabenehImage from './images/asabeneh.jpg'

// Header Component
const Header = () => (
  <header>
    <div className='header-wrapper'>
      <h1>Welcome to 30 Days Of React</h1>
      <h2>Getting Started React</h2>
      <h3>JavaScript Library</h3>
      <p>Asabeneh Yetayeh</p>
      <small>Oct 3, 2020</small>
    </div>
  </header>
)

// User Card Component
const UserCard = () => (
  <div className='user-card'>
    <img src={asabenehImage} alt='asabeneh image' />
    <h2>Asabeneh Yetayeh</h2>
  </div>
)

// TechList Component
const TechList = () => {
  const techs = ['HTML', 'CSS', 'JavaScript']
  const techsFormatted = techs.map((tech) => <li key={tech}>{tech}</li>)
  return techsFormatted
}

// Main Component
const Main = () => (
  <main>
    <div className='main-wrapper'>
      <p>Prerequisite to get started react.js:</p>
      <ul>
        <TechList />
      </ul>
      <UserCard />
    </div>
  </main>
)

// Footer Component
const Footer = () => (
  <footer>
    <div className='footer-wrapper'>
      <p>Copyright 2020</p>
    </div>
  </footer>
)

// App, thành phần cha hoặc thành phần chứa
const App = () => (
  <div className='app'>
    <Header />
    <Main />
    <Footer />
  </div>
)

const rootElement = document.getElementById('root')
// render thành phần App bằng package ReactDOM
ReactDOM.render(<App />, rootElement)
```

![Rendering Components](../images/rendering_componnets.png)

### Truyền dữ liệu vào JSX trong React Component

Đến giờ, chúng ta chỉ dùng dữ liệu tĩnh trong các phần tử JSX. Bây giờ hãy truyền các kiểu dữ liệu khác nhau làm dữ liệu động. Dữ liệu động có thể là chuỗi, số, boolean, mảng hoặc đối tượng. Để truyền dữ liệu vào JSX, chúng ta dùng dấu {}.

Ở phần này, chỉ truyền chuỗi

```js
import React from 'react'
import ReactDOM from 'react-dom'

const welcome = 'Welcome to 30 Days Of React'
const title = 'Getting Started React'
const subtitle = 'JavaScript Library'
const firstName = 'Asabeneh'
const lastName = 'Yetayeh'
const date = 'Oct 3, 2020'

// Phần tử JSX, header
const header = () => {
  return (
    <header>
      <div className='header-wrapper'>
        <h1>{welcome}</h1>
        <h2>{title}</h2>
        <h3>{subtitle}</h3>
        <p>
          Instructor: {firstName} {lastName}
        </p>
        <small>Date: {date}</small>
      </div>
    </header>
  )
}
const rootElement = document.getElementById('root')
// render thành phần App bằng package ReactDOM
ReactDOM.render(<Header />, rootElement)
```

Tương tự như thành phần Header, chúng ta có thể áp dụng cho Main và Footer.

```js
// Lấy phần tử root từ tài liệu HTML
const rootElement = document.querySelector('.root')
// Phần tử JSX, header
const welcome = 'Welcome to 30 Days Of React Challenge'
const title = 'Getting Started React'
const subtitle = 'JavaScript Library'
const author = {
  firstName: 'Asabeneh',
  lastName: 'Yetayeh',
}
const date = 'Oct 2, 2020'

// Phần tử JSX, header
const Header = () => (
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
const currentYear = 2020
const age = currentYear - yearBorn
const personAge = (
  <p>
    {' '}
    {author.firstName} {author.lastName} is {age} years old
  </p>
)

// User Card Component
const UserCard = () => (
  <div className='user-card'>
    <img src={asabenehImage} alt='asabeneh image' />
    <h2>
      {author.firstName} {author.lastName}
    </h2>
  </div>
)

// Phần tử JSX, main
const techs = ['HTML', 'CSS', 'JavaScript']
const techsFormatted = techs.map((tech) => <li key={tech}>{tech}</li>)

// Phần tử JSX, main
const Main = () => (
  <main>
    <div className='main-wrapper'>
      <div>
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
      <UserCard />
    </div>
  </main>
)

const copyRight = '2020'

// Phần tử JSX, footer
const Footer = () => (
  <footer>
    <div className='footer-wrapper'>
      <p>Copyright &copy;{copyRight}</p>
    </div>
  </footer>
)

// Phần tử JSX, app
const app = () => (
  <div className='app'>
    <Header />
    <Main />
    <Footer />
  </div>
)

// render thành phần App bằng package ReactDOM
ReactDOM.render(<App />, rootElement)
```

### Thêm về Functional components

Chúng ta đã chuyển tất cả phần tử JSX của Ngày 2 thành functional components (thành phần hàm), và đến giờ bạn đã rất quen thuộc với thành phần. Hãy tạo thêm thành phần mới. Kích thước nhỏ nhất của một thành phần là gì? Một thành phần chỉ trả về một thẻ HTML dưới dạng JSX được coi là thành phần nhỏ. Thành phần nút bấm, hộp cảnh báo, hoặc chỉ một trường nhập liệu.

```js
const Button = () => <button>action</button>
```

Thành phần _Button_ chỉ gồm một thẻ HTML button.
Hãy thêm style cho nút này bằng đối tượng style JavaScript. Tất cả thuộc tính CSS phải dùng camelCase để tạo đối tượng CSS JavaScript. Nếu truyền số không có đơn vị làm giá trị CSS, nó sẽ được hiểu là px. Xem ví dụ dưới đây.

```js
const buttonStyles = {
  padding: '10px 20px',
  background: 'rgb(0, 255, 0',
  border: 'none',
  borderRadius: 5,
}
const Button = () => <button style={buttonStyles}> action </button>
```

Thành phần Button là thành phần "ngu" (dumb component), vì nó không nhận tham số và không thể thay đổi nội dung action một cách động. Chúng ta cần truyền props cho button để thay đổi giá trị động. Sẽ nói về props ở phần tiếp theo. Trước khi kết thúc bài học hôm nay, hãy tạo một thành phần chức năng hơn, hiển thị một số hệ thập lục phân ngẫu nhiên.

```js
import React from 'react'
import ReactDOM from 'react-dom'

// Bộ sinh màu hệ thập lục phân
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

const rootElement = document.getElementById('root')
// render thành phần App bằng package ReactDOM
ReactDOM.render(<HexaColor />, rootElement)
```

# Bài tập: Thành phần

## Bài tập: Level 1

1. Sự khác biệt giữa hàm thường và arrow function là gì?
2. React Component là gì?
3. Làm thế nào để tạo một React functional component?
4. Sự khác biệt giữa hàm JavaScript thuần và functional component là gì?
5. Thành phần React nhỏ nhất là gì?
6. Có thể tạo thành phần button hoặc input field không?
7. Tạo một thành phần Button có thể tái sử dụng.
8. Tạo một thành phần InputField có thể tái sử dụng.
9. Tạo một thành phần alert box có thể tái sử dụng với một thẻ div cha và một thẻ p con của div (hộp cảnh báo warning, hộp cảnh báo success).

## Bài tập: Level 2

1. Tạo các functional components và hiển thị các hình ảnh sau
   ![Front end](../images/frontend_technologies.png)

2. Sử dụng functional component để tạo thiết kế sau

![News Letter](../images/news_letter_design.png)

## Bài tập: Level 3

1.  Sử dụng bộ sinh màu hệ thập lục phân ở ví dụ để tạo các màu ngẫu nhiên sau

![Hexadecimal colors](../images/hexadecimal_color_exercise.png)

2. Sử dụng functional component để thiết kế user card sau.

   ![User Card](../images/user_card_design_jsx.png)

🎉 XIN CHÚC MỪNG ! 🎉

[<< Ngày 3](../30-Days-Of-React/03_Day_Setting_Up/03_setting_up.md) | [Ngày 5 >>](../05_Day_Props/05_props.md)



