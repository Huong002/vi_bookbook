<div align="center">
  <h1> 30 Days Of React: Props (Thuộc tính) </h1>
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

[<< Ngày 4](../04_Day_Component/04_components.md) | [Ngày 6 >>](../06_Day_Map_List_Keys/06_map_list_keys.md)

![30 Days of React banner](../images/30_days_of_react_banner_day_5.jpg)

- [Props (Thuộc tính)](#props)
  - [Props trong Functional Component (Thành phần hàm)](#props-in-functional-component)
  - [Props là gì?](#what-is-props)
  - [Đối tượng Props](#props-object)
    - [Props với kiểu dữ liệu khác nhau](#different-data-type-props)
    - [Props kiểu chuỗi (string)](#string-props-type)
    - [Props kiểu số (number)](#number-props-type)
    - [Props kiểu boolean](#boolean-props-type)
    - [Props kiểu mảng (array)](#array-props-type)
    - [Props kiểu đối tượng (object)](#object-props-type)
    - [Props kiểu hàm (function)](#function-prop-types)
  - [Destructuring props (Phân rã thuộc tính)](#destructuring-props)
  - [propTypes (Kiểu thuộc tính)](#proptypes)
  - [defaultProps (Thuộc tính mặc định)](#defaultprops)
- [Bài tập: Component và Props](#exercises-components-and-props)
  - [Bài tập: Level 1](#exercises-level-1)
  - [Bài tập: Level 2](#exercises-level-2)
  - [Bài tập: Level 3](#exercises-level-3)

# Props (Thuộc tính)

## Props trong Functional Component (Thành phần hàm)

Ở ngày trước, chúng ta đã thấy cách chèn các kiểu dữ liệu khác nhau vào JSX của React component (thành phần). Bây giờ, hãy xem cách sử dụng props trong component và cách truyền dữ liệu khác nhau qua props.

## Props là gì?

Props là một từ khóa đặc biệt trong React, viết tắt của properties (thuộc tính), được dùng để truyền dữ liệu từ component cha (parent) sang component con (child). Chúng ta có thể coi props là một phương tiện vận chuyển dữ liệu.

Nếu bạn đã quen với hàm trong JavaScript, bạn sẽ biết rằng hàm có tham số sẽ thông minh hơn vì có thể nhận dữ liệu động. Tương tự, props là cách chúng ta truyền dữ liệu hoặc tham số vào một component. Hãy xem sự khác biệt giữa hàm và component.

```js
// function syntax (cú pháp hàm)

const getUserInfo = (firstName, lastName, country) => {
  return `${firstName} ${lastName}. Lives in ${country}.`
}

// gọi hàm

getUserInfo('Asabeneh', 'Yeteyeh', 'Finland')

//component syntax (cú pháp component)

// User component, component nên bắt đầu bằng chữ hoa
const User = (props) => {
  return (
    <div>
      <h1>
        {props.firstName}
        {props.lastName}
      </h1>
      <small>{props.country}</small>
    </div>
  )
}
// gọi hoặc khởi tạo một component, component này có ba thuộc tính gọi là props: firstName, lastName, country
<User firstName = 'Asabeneh', lastName='Yetayeh' country = 'Finland' />
```

Ở phần trước, chúng ta đã chèn dữ liệu như sau và hôm nay sẽ chuyển các dữ liệu này thành props.

```js
const welcome = 'Welcome to 30 Days Of React'
const title = 'Getting Started React'
const subtitle = 'JavaScript Library'
const author = {
  firstName: 'Asabeneh',
  lastName: 'Yetayeh',
}
const date = 'Oct 4, 2020'

// Header Component
const Header = () => (
  <header>
    <div className='header-wrapper'>
      <h1>{welcome}</h1>
      <h2>{title}</h2>
      <h3>{subtitle}</h3>
      <p>
        {author.firstName} {author.lastName}
      </p>
      <small>{date}</small>
    </div>
  </header>
)
```

Thay vì chèn dữ liệu trực tiếp, chúng ta có thể truyền dữ liệu qua props. Props trong React tương tự như tham số trong hàm.

## Đối tượng Props

Props trong React là một đối tượng mà bạn nhận được ngay khi tạo một component. Trước khi truyền thuộc tính cho component, hãy kiểm tra xem chúng ta nhận được gì trong đối tượng props.

```js
import React from 'react'
import ReactDOM from 'react-dom'

// Header Component
const Header = (props) => {
  console.log(props) // đối tượng rỗng, {}
  return (
    <header>
      <div className='header-wrapper'>
        <h1>{welcome}</h1>
        <h2>{title}</h2>
        <h3>{subtitle}</h3>
        <p>
          {author.firstName} {author.lastName}
        </p>
        <small>{date}</small>
      </div>
    </header>
  )
}

// App (component cha hoặc container)
// Functional Component
const App = () => {
  return (
    <div className='app'>
      <Header />
    </div>
  )
}

const rootElement = document.getElementById('root')

ReactDOM.render(<App />, rootElement)
```

Ở trên, console.log(props) sẽ trả về một đối tượng rỗng ({}). Điều này có nghĩa là nếu bạn không truyền thuộc tính nào khi khởi tạo component, props sẽ rỗng, ngược lại nó sẽ chứa dữ liệu bạn truyền vào dưới dạng thuộc tính (props).

Hãy bắt đầu với một ví dụ đơn giản. Trong ví dụ dưới đây, chuỗi welcome được truyền vào Header component dưới dạng props.

```js
import React from 'react'
import ReactDOM from 'react-dom'

// Header Component
const Header = (props) => {
  console.log(props) // {welcome:'Welcome to 30 Days Of React'}
  return (
    <header>
      <div className='header-wrapper'>
        <h1>{props.welcome}</h1>
      </div>
    </header>
  )
}

// App (component cha hoặc container)
// Functional Component
const App = () => {
  return (
    <div className='app'>
      <Header welcome='Welcome to 30 Days Of React' />
    </div>
  )
}

const rootElement = document.getElementById('root')

ReactDOM.render(<App />, rootElement)
```

Bây giờ, khi bạn console.log(props) sẽ nhận được đối tượng sau:

```js
{
  welcome: 'Welcome to 30 Days Of React'
}
```

Như bạn thấy ở trên, chúng ta truyền một props duy nhất cho Header component là welcome. Một component có thể có một hoặc nhiều props. Props có thể là nhiều kiểu dữ liệu khác nhau: string (chuỗi), number (số), boolean, array (mảng), object (đối tượng) hoặc function (hàm). Chúng ta sẽ tìm hiểu từng loại props ở các phần tiếp theo.

### Props với kiểu dữ liệu khác nhau

### Props kiểu chuỗi (string)

Kiểu dữ liệu của props truyền vào component dưới dạng thuộc tính là chuỗi.

```js
import React from 'react'
import ReactDOM from 'react-dom'

// Header Component
const Header = (props) => {
  console.log(props)
  return (
    <header>
      <div className='header-wrapper'>
        <h1>{props.welcome}</h1>
        <h2>{props.title}</h2>
        <h3>{props.subtitle}</h3>
        <p>
          {props.firstName} {props.lastName}
        </p>
        <small>{props.date}</small>
      </div>
    </header>
  )
}

// App (component cha hoặc container)
// Functional Component
const App = () => (
  <div className='app'>
    <Header
      welcome='Welcome to 30 Days Of React'
      title='Getting Started React'
      subtitle='JavaScript Library'
      firstName='Asabeneh'
      lastName='Yetayeh'
      date='Oct 4, 2020'
    />
  </div>
)

const rootElement = document.getElementById('root')
ReactDOM.render(<App />, rootElement)
```

Nếu bạn kiểm tra trên console trình duyệt, sẽ nhận được đối tượng sau:

```js
{
firstName: "Asabeneh",
lastName: "Yetayeh",
date: "Oct 4, 2020"
subtitle: "JavaScript Library"
title: "Getting Started React"
welcome: "Welcome to 30 Days Of React"
}
```

Vì bạn đã là "JavaScript ninja", bạn biết cách xử lý đối tượng này.

Như bạn thấy ở ví dụ trên, giá trị của props được viết tĩnh. Tuy nhiên, nếu muốn áp dụng logic thì sẽ khó với dữ liệu tĩnh, nên tốt hơn là dùng biến làm props. Hãy xem ví dụ sau:

```js
import React from 'react'
import ReactDOM from 'react-dom'

// Header Component
const Header = (props) => (
  <header>
    <div className='header-wrapper'>
      <h1>{props.welcome}</h1>
      <h2>{props.title}</h2>
      <h3>{props.subtitle}</h3>
      <p>
        {props.firstName} {props.lastName}
      </p>
      <small>{props.date}</small>
    </div>
  </header>
)

// App (component cha hoặc container)
// Functional Component
const App = () => {
  const welcome = 'Welcome to 30 Days Of React'
  const title = 'Getting Started React'
  const subtitle = 'JavaScript Library'
  const firstName = 'Asabeneh'
  const lastName = 'Yetayeh'
  const date = 'Oct 4, 2020'

  return (
    <div className='app'>
      <Header
        welcome={welcome}
        title={title}
        subtitle={subtitle}
        firstName={firstName}
        lastName={lastName}
        date={date}
      />
    </div>
  )
}
const rootElement = document.getElementById('root')
ReactDOM.render(<App />, rootElement)
```

### Props kiểu số (number)

Hãy dùng props kiểu số cho một component

```js
import React from 'react'
import ReactDOM from 'react-dom'

const Age = (props) => <div>The person is {props.age} years old.</div>
const Weight = (props) => (
  <p>The weight of the object on earth is {props.weight} N.</p>
)

// App (component cha hoặc container)
// Functional Component
const App = () => {
  let currentYear = 2020
  let birthYear = 1820
  const age = currentYear - birthYear
  const gravity = 9.81
  const mass = 75

  return (
    <div className='app'>
      <Age age={age} />
      <Weight weight={gravity * mass} />
    </div>
  )
}
const rootElement = document.getElementById('root')
ReactDOM.render(<App />, rootElement)
```

### Props kiểu boolean

Chúng ta có thể truyền kiểu dữ liệu boolean cho một component React.

```js
import React from 'react'
import ReactDOM from 'react-dom'

const Status = (props) => {
  // toán tử ternary để kiểm tra trạng thái
  let status = props.status ? 'Old enough to drive' : 'Too young for driving'
  return <p>{status}</p>
}

// App (component cha hoặc container)
// Functional Component
const App = () => {
  let currentYear = 2020
  let birthYear = 2015
  const age = currentYear - birthYear // 15 years

  let status = age >= 18

  return (
    <div className='app'>
      <Status status={status} />
    </div>
  )
}
const rootElement = document.getElementById('root')
ReactDOM.render(<App />, rootElement)
```

### Props kiểu mảng (array)

Trong lập trình, mảng và đối tượng là cấu trúc dữ liệu thường dùng để giải quyết các vấn đề và lưu trữ dữ liệu có cấu trúc. Vì vậy, chúng ta thường gặp dữ liệu dạng mảng. Hãy truyền một mảng làm props cho component.

```js
import React from 'react'
import ReactDOM from 'react-dom'

const Skills = (props) => <ul>{props.skills}</ul>

const App = () => (
  <div className='app'>
    <Skills skills={['HTML', 'CSS', 'JavaScript']} />
  </div>
)

const rootElement = document.getElementById('root')
ReactDOM.render(<App />, rootElement)
```

Nếu bạn xem kết quả trên trình duyệt, các phần tử skills cần được định dạng lại. Vì vậy, trước khi render, nên thêm các phần tử giữa mỗi skill. Để sửa mảng và thêm thẻ li, ta dùng phương thức map. Bạn nên quen với các hàm lập trình hàm như map, filter, reduce để học React tốt hơn, nếu chưa hãy quay lại ngày 1 JavaScript refresher. Hãy áp dụng map để sửa mảng.

```js
import React from 'react'
import ReactDOM from 'react-dom'

// Skills Component
const Skills = (props) => {
  // sửa mảng skills
  const skillList = props.skills.map((skill) => <li>{skill}</li>)
  return <ul>{skillList}</ul>
}

const App = () => (
  <div className='app'>
    <Skills skills={['HTML', 'CSS', 'JavaScript']} />
  </div>
)

const rootElement = document.getElementById('root')
ReactDOM.render(<App />, rootElement)
```

Chúng ta sẽ tìm hiểu sâu hơn về list và map ở phần khác. Bây giờ, hãy xem props kiểu đối tượng.

### Props kiểu đối tượng (object)

Chúng ta có thể truyền một đối tượng làm props cho component React. Hãy xem ví dụ.
Ta có thể đổi các thuộc tính của Header trước đó thành một đối tượng. Tạm thời đổi một vài thuộc tính để dễ hiểu.

```js
import React from 'react'
import ReactDOM from 'react-dom'

// Header Component
const Header = (props) => {
  return (
    <header>
      <div className='header-wrapper'>
        <h1>{props.data.welcome}</h1>
        <h2>{props.data.title}</h2>
        <h3>{props.data.subtitle}</h3>
      </div>
    </header>
  )
}

// App (component cha hoặc container)
// Functional Component
const App = () => {
  const data = {
    welcome: 'Welcome to 30 Days Of React',
    title: 'Getting Started React',
    subtitle: 'JavaScript Library',
  }

  return (
    <div className='app'>
      <Header data={data} />
    </div>
  )
}
const rootElement = document.getElementById('root')
// render JSX bằng ReactDOM package
ReactDOM.render(<App />, rootElement)
```

Bây giờ, hãy đổi tất cả thuộc tính của Header thành một đối tượng.

```js
import React from 'react'
import ReactDOM from 'react-dom'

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
// Header Component
const Header = (props) => {
  return (
    <header>
      <div className='header-wrapper'>
        <h1>{props.data.welcome}</h1>
        <h2>{props.data.title}</h2>
        <h3>{props.data.subtitle}</h3>
        <p>
          {props.data.author.firstName} {props.data.author.lastName}
        </p>
        <small>{showDate(props.data.date)}</small>
      </div>
    </header>
  )
}

// App (component cha hoặc container)
// Functional Component
const App = () => {
  const data = {
    welcome: 'Welcome to 30 Days Of React',
    title: 'Getting Started React',
    subtitle: 'JavaScript Library',
    author: {
      firstName: 'Asabeneh',
      lastName: 'Yetayeh',
    },
    date: new Date(), // date cần được định dạng lại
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

Khi dùng đối tượng làm props, chúng ta thường phân rã (destructure) dữ liệu để truy cập giá trị. Phân rã giúp code dễ đọc hơn. Chúng ta sẽ tìm hiểu phân rã props ngay sau đây, nhưng trước đó hãy xem props kiểu hàm.

### Props kiểu hàm (function)

Chúng ta có thể truyền một hàm làm props cho component React. Hãy xem một số ví dụ

```js
import React from 'react'
import ReactDOM from 'react-dom'

// A button component

const Button = (props) => <button onClick={props.onClick}>{props.text}</button>

// App (component cha hoặc container)
// Functional Component
const App = () => {
  const sayHi = () => {
    alert('Hi')
  }

  return (
    <div className='app'>
      <Button text='Say Hi' onClick={sayHi} />
    </div>
  )
}
const rootElement = document.getElementById('root')
// render JSX bằng ReactDOM package
ReactDOM.render(<App />, rootElement)
```

Thậm chí có thể viết hàm trực tiếp trong dấu ngoặc nhọn

```js
import React from 'react'
import ReactDOM from 'react-dom'

// A button component

const Button = (props) => <button onClick={props.onClick}>{props.text}</button>

// App (component cha hoặc container)
// Functional Component
const App = () => {
  return (
    <div className='app'>
      <Button text='Say Hi' onClick={() => alert('Hi')} />
    </div>
  )
}
const rootElement = document.getElementById('root')
// render JSX bằng ReactDOM package
ReactDOM.render(<App />, rootElement)
```

Bây giờ, hãy truyền nhiều hàm khác nhau làm props

```js
import React from 'react'
import ReactDOM from 'react-dom'

// A button component

const Button = (props) => <button onClick={props.onClick}>{props.text}</button>

// App (component cha hoặc container)
// Functional Component
const App = () => {
  const greetPeople = () => {
    alert('Welcome to 30 Days Of React Challenge, 2020')
  }

  return (
    <div className='app'>
      <Button text='Greet People' onClick={greetPeople} />
      <Button text='Show Time' onClick={() => alert(new Date())} />
    </div>
  )
}
const rootElement = document.getElementById('root')
ReactDOM.render(<App />, rootElement)
```

Ở ví dụ trên, onClick là props để chứa hàm greetPeople. HTML có các event handler như onclick, onmouseover, onhover, onkeypress,... Trong React, các handler này viết theo kiểu camelCase, ví dụ: onClick, onMouseOver, onKeyPress,... Chúng ta sẽ tìm hiểu chi tiết về sự kiện trong React ở phần khác.

Hãy xem thêm một số ví dụ về hàm làm props để hiểu rõ hơn.

Component này hiển thị tháng, ngày và năm trong hộp thoại alert.

```js
import React from 'react'
import ReactDOM from 'react-dom'

// Hàm hiển thị thời gian dạng Mon date, year ví dụ Oct 4, 2020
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

// A button component

const Button = (props) => <button onClick={props.onClick}>{props.text}</button>

// App (component cha hoặc container)
// Functional Component
const App = () => {
  const handleTime = () => {
    alert(showDate(new Date()))
  }
  const greetPeople = () => {
    alert('Welcome to 30 Days Of React Challenge, 2020')
  }
  return (
    <div className='app'>
      <Button text='show time' onClick={handleTime} />
      <Button text='Greet People' onClick={greetPeople} />
    </div>
  )
}
const rootElement = document.getElementById('root')
ReactDOM.render(<App />, rootElement)
```

## Phân rã props (Destructuring props)

Đến đây, bạn đã là "JavaScript ninja" và biết về phân rã mảng và đối tượng. Phân rã giúp code dễ đọc hơn. Hãy phân rã props trong Header component. Mọi thứ truyền vào đều được lưu trong đối tượng props. Vì vậy, props là một đối tượng và chúng ta có thể phân rã thuộc tính. Có nhiều cách phân rã:

1. Phân rã từng bước

```js
import React from 'react'
import ReactDOM from 'react-dom'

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
// Header Component
const Header = (props) => {
  const data = props.data
  const { welcome, title, subtitle, author, date } = data
  const { firstName, lastName } = author
  return (
    <header>
      <div className='header-wrapper'>
        <h1>{welcome}</h1>
        <h2>{title}</h2>
        <h3>{subtitle}</h3>
        <p>
          {firstName} {lastName}
        </p>
        <small>{showDate(date)}</small>
      </div>
    </header>
  )
}

// App (component cha hoặc container)
// Functional Component
const App = () => {
  const data = {
    welcome: 'Welcome to 30 Days Of React',
    title: 'Getting Started React',
    subtitle: 'JavaScript Library',
    author: {
      firstName: 'Asabeneh',
      lastName: 'Yetayeh',
    },
    date: new Date(),
  }

  return (
    <div className='app'>
      <Header data={data} />
    </div>
  )
}
const rootElement = document.getElementById('root')
// render JSX bằng ReactDOM package
ReactDOM.render(<App />, rootElement)
```

2. Phân rã một dòng

```js
import React from 'react'
import ReactDOM from 'react-dom'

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
// Header Component
const Header = (props) => {
  const data = props.data
  const {
    welcome,
    title,
    subtitle,
    author: { firstName, lastName },
    date,
  } = data

  return (
    <header>
      <div className='header-wrapper'>
        <h1>{welcome}</h1>
        <h2>{title}</h2>
        <h3>{subtitle}</h3>
        <p>
          {firstName} {lastName}
        </p>
        <small>{showDate(date)}</small>
      </div>
    </header>
  )
}

// App (component cha hoặc container)
// Functional Component
const App = () => {
  const data = {
    welcome: 'Welcome to 30 Days Of React',
    title: 'Getting Started React',
    subtitle: 'JavaScript Library',
    author: {
      firstName: 'Asabeneh',
      lastName: 'Yetayeh',
    },
    date: new Date(),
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

3. Phân rã props ngay trong dấu ngoặc tròn

```js
import React from 'react'
import ReactDOM from 'react-dom'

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
// Header Component
const Header = ({
  data: {
    welcome,
    title,
    subtitle,
    author: { firstName, lastName },
    date,
  },
}) => {
  return (
    <header>
      <div className='header-wrapper'>
        <h1>{welcome}</h1>
        <h2>{title}</h2>
        <h3>{subtitle}</h3>
        <p>
          {firstName} {lastName}
        </p>
        <small>{showDate(date)}</small>
      </div>
    </header>
  )
}

// App (component cha hoặc container)
// Functional Component
const App = () => {
  const data = {
    welcome: 'Welcome to 30 Days Of React',
    title: 'Getting Started React',
    subtitle: 'JavaScript Library',
    author: {
      firstName: 'Asabeneh',
      lastName: 'Yetayeh',
    },
    date: new Date(),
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

Bây giờ, hãy phân rã tất cả các component và ghép lại với nhau. Chúng ta truyền props từ component này sang component khác, thường là từ cha sang con.
Ví dụ trong Main component, các props techs, user, greetPeople và handleTime được truyền từ component cha Main sang các component con TechList và UserCard. Dưới đây là toàn bộ code đã phân rã và làm sạch.

```js
import React from 'react'
import ReactDOM from 'react-dom'
import asabenehImage from './images/asabeneh.jpg'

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

// Header Component
const Header = ({
  data: {
    welcome,
    title,
    subtitle,
    author: { firstName, lastName },
    date,
  },
}) => {
  return (
    <header>
      <div className='header-wrapper'>
        <h1>{welcome}</h1>
        <h2>{title}</h2>
        <h3>{subtitle}</h3>
        <p>
          {firstName} {lastName}
        </p>
        <small>{showDate(date)}</small>
      </div>
    </header>
  )
}

// TechList Component
const TechList = ({ techs }) => {
  const techList = techs.map((tech) => <li key={tech}>{tech}</li>)
  return techList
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

// A button component

const Button = ({ text, onClick, style }) => (
  <button style={style} onClick={onClick}>
    {text}
  </button>
)

// CSS styles trong đối tượng JavaScript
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

// Main Component
const Main = ({ user, techs, greetPeople, handleTime }) => (
  <main>
    <div className='main-wrapper'>
      <p>Prerequisite để bắt đầu react.js:</p>
      <ul>
        <TechList techs={techs} />
      </ul>
      <UserCard user={user} />
      <Button text='Greet People' onClick={greetPeople} style={buttonStyles} />
      <Button text='Show Time' onClick={handleTime} style={buttonStyles} />
    </div>
  </main>
)

// Footer Component
const Footer = ({ copyRight }) => (
  <footer>
    <div className='footer-wrapper'>
      <p>Copyright {copyRight.getFullYear()}</p>
    </div>
  </footer>
)

// App (component cha hoặc container)
// Functional Component
const App = () => {
  const data = {
    welcome: 'Welcome to 30 Days Of React',
    title: 'Getting Started React',
    subtitle: 'JavaScript Library',
    author: {
      firstName: 'Asabeneh',
      lastName: 'Yetayeh',
    },
    date: new Date(), // date cần được định dạng lại
  }
  const date = new Date()
  const techs = ['HTML', 'CSS', 'JavaScript']
  // sao chép author từ data sang user bằng spread operator
  const user = { ...data.author, image: asabenehImage }

  const handleTime = () => {
    alert(showDate(new Date()))
  }
  const greetPeople = () => {
    alert('Welcome to 30 Days Of React Challenge, 2020')
  }

  return (
    <div className='app'>
      <Header data={data} />
      <Main
        user={user}
        techs={techs}
        handleTime={handleTime}
        greetPeople={greetPeople}
      />
      <Footer copyRight={date} />
    </div>
  )
}
const rootElement = document.getElementById('root')
ReactDOM.render(<App />, rootElement)
```

## propTypes (Kiểu thuộc tính)

Gói propTypes giúp chúng ta gán kiểu dữ liệu cho các props truyền vào component.

## defaultProps (Thuộc tính mặc định)

defaultProps dùng khi muốn đặt giá trị mặc định cho props của component.

Chúng ta sẽ tìm hiểu chi tiết về propTypes ở phần khác.

# Bài tập: Component và Props

## Bài tập: Level 1

1. Props trong React component là gì?
2. Làm thế nào để truy cập props trong React component?
3. Những kiểu dữ liệu nào có thể truyền làm props cho component?
4. propTypes là gì?
5. default propTypes là gì?

## Bài tập: Level 2

1. Tạo một functional component và hiển thị các hình ảnh sau
   ![Front end](../images/frontend_technologies.png)

2. Dùng functional component để tạo thiết kế sau

![News Letter](../images/news_letter_design.png)

## Bài tập: Level 3

1.  Dùng bộ sinh màu hexadecimal trong ví dụ để tạo các màu ngẫu nhiên. Nếu chưa biết cách tạo màu hexadecimal, bạn có thể dùng [dummy data generator](https://www.30daysofreact.com/dummy-data)

![Hexadecimal colors](../images/hexadecimal_color_exercise.png)

2. Dùng functional component để thiết kế user card sau.

![User Card](../images/user_card_design_jsx.png)

🎉 XIN CHÚC MỪNG ! 🎉

[<< Ngày 4](../04_Day_Component/04_components.md) | [Ngày 6 >>](../06_Day_Map_List_Keys/06_map_list_keys.md)



