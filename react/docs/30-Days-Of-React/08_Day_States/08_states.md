<div align="center">
  <h1> 30 Days Of React: States (Trạng thái)</h1>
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

[<< Ngày 7](../07_Day_Class_Components/07_class_components.md) | [Ngày 9 >>](../09_Day_Conditional_Rendering/09_conditional_rendering.md)

![30 Days of React banner](../images/30_days_of_react_banner_day_8.jpg)

- [States (Trạng thái)](#states)
  - [State là gì?](#what-is-state)
  - [Cách thiết lập state](#how-to-set-a-state)
  - [Đặt lại state bằng phương thức JavaScript](#resetting-a-state-using-a-javascript-method)
  - [Bài tập](#exercises)
    - [Bài tập: Cấp độ 1](#exercises-level-1)
    - [Bài tập: Cấp độ 2](#exercises-level-2)
    - [Bài tập: Cấp độ 3](#exercises-level-3)

# States (Trạng thái)

## State là gì?

State (trạng thái) là gì? Ý nghĩa tiếng Anh của state là _tình trạng cụ thể mà ai đó hoặc cái gì đó đang ở vào một thời điểm nhất định_.

Hãy xem một số trạng thái của sự vật - Bạn đang vui hay buồn? - Đèn đang bật hay tắt? Có mặt hay vắng mặt? - Đầy hay trống? Ví dụ, tôi đang vui vì tôi đang tận hưởng việc tạo ra thử thách 30 Days Of React. Tôi tin rằng bạn cũng đang vui.

State là một đối tượng (object) trong React cho phép component (thành phần) render lại khi dữ liệu state thay đổi.

## Cách thiết lập state

Chúng ta thiết lập state ban đầu bên trong constructor (hàm khởi tạo) hoặc bên ngoài constructor của một class (lớp) dựa trên component. Chúng ta không thay đổi hoặc biến đổi trực tiếp state mà sử dụng phương thức _setState()_ để đặt lại state mới. Như bạn thấy bên dưới, trong đối tượng state chúng ta có thuộc tính count với giá trị khởi tạo là 0. Chúng ta có thể truy cập đối tượng state bằng _this.state_ và tên thuộc tính. Xem ví dụ dưới đây.

```js
// index.js
import React from 'react'
import ReactDOM from 'react-dom'

class App extends React.Component {
  // khai báo state
  state = {
    count: 0,
  }
  render() {
    // truy cập giá trị state
    const count = this.state.count
    return (
      <div className='App'>
        <h1>{count} </h1>
      </div>
    )
  }
}
const rootElement = document.getElementById('root')
ReactDOM.render(<App />, rootElement)
```

Nếu bạn chạy đoạn mã trên, bạn sẽ thấy số 0 trên trình duyệt. Chúng ta có thể tăng hoặc giảm giá trị state bằng cách thay đổi giá trị state sử dụng phương thức JavaScript.

## Đặt lại state bằng phương thức JavaScript

Bây giờ, hãy thêm một số phương thức để tăng hoặc giảm giá trị count bằng cách nhấn nút. Hãy thêm một nút để tăng và một nút để giảm giá trị count. Để đặt lại state, chúng ta sử dụng phương thức của React là _this.setState_. Xem ví dụ dưới đây

```js
// index.js
import React from 'react'
import ReactDOM from 'react-dom'
class App extends React.Component {
  // khai báo state
  state = {
    count: 0,
  }
  render() {
    // truy cập giá trị state
    const count = this.state.count
    return (
      <div className='App'>
        <h1>{count} </h1>
        <button onClick={() => this.setState({ count: this.state.count + 1 })}>
          Add One
        </button>
      </div>
    )
  }
}
const rootElement = document.getElementById('root')
ReactDOM.render(<App />, rootElement)
```

Nếu bạn hiểu ví dụ trên, việc thêm phương thức trừ một sẽ rất dễ dàng. Hãy thêm phương thức trừ một vào sự kiện click.

```js
// index.js
import React from 'react'
import ReactDOM from 'react-dom'
class App extends React.Component {
  // khai báo state
  state = {
    count: 0,
  }
  render() {
    // truy cập giá trị state
    const count = this.state.count
    return (
      <div className='App'>
        <h1>{count} </h1>

        <div>
          <button
            onClick={() => this.setState({ count: this.state.count + 1 })}
          >
            Add One
          </button>{' '}
          <button
            onClick={() => this.setState({ count: this.state.count - 1 })}
          >
            Minus One
          </button>
        </div>
      </div>
    )
  }
}
const rootElement = document.getElementById('root')
ReactDOM.render(<App />, rootElement)
```

Cả hai nút đều hoạt động tốt, nhưng chúng ta cần cấu trúc lại mã cho hợp lý hơn. Hãy tạo các phương thức riêng biệt trong component.

```js
// index.js
import React from 'react'
import ReactDOM from 'react-dom'
class App extends React.Component {
  // khai báo state
  state = {
    count: 0,
  }
  // phương thức cộng một vào state

  addOne = () => {
    this.setState({ count: this.state.count + 1 })
  }

  // phương thức trừ một vào state
  minusOne = () => {
    this.setState({ count: this.state.count - 1 })
  }
  render() {
    // truy cập giá trị state
    const count = this.state.count
    return (
      <div className='App'>
        <h1>{count} </h1>

        <div>
          <button className='btn btn-add' onClick={this.addOne}>
            +1
          </button>{' '}
          <button className='btn btn-minus' onClick={this.minusOne}>
            -1
          </button>
        </div>
      </div>
    )
  }
}
const rootElement = document.getElementById('root')
ReactDOM.render(<App />, rootElement)
```

Hãy làm thêm ví dụ về state, trong ví dụ sau chúng ta sẽ phát triển một ứng dụng nhỏ hiển thị chó hoặc mèo.
Chúng ta có thể bắt đầu bằng cách thiết lập state ban đầu là mèo, sau đó khi nhấn sẽ hiển thị chó và ngược lại. Chúng ta cần một phương thức để thay đổi động vật luân phiên. Xem mã dưới đây. Nếu bạn muốn xem trực tiếp, nhấn [vào đây](https://codepen.io/Asabeneh/full/LYVxKpq).

```js
// index.js
import React from 'react'
import ReactDOM from 'react-dom'
class App extends React.Component {
  // khai báo state
  state = {
    image: 'https://www.smithsstationah.com/imagebank/eVetSites/Feline/01.jpg',
  }
  changeAnimal = () => {
    let dogURL =
      'https://static.onecms.io/wp-content/uploads/sites/12/2015/04/dogs-pembroke-welsh-corgi-400x400.jpg'
    let catURL =
      'https://www.smithsstationah.com/imagebank/eVetSites/Feline/01.jpg'
    let image = this.state.image === catURL ? dogURL : catURL
    this.setState({ image })
  }

  render() {
    // truy cập giá trị state
    const count = this.state.count
    return (
      <div className='App'>
        <h1>30 Days Of React</h1>
        <div className='animal'>
          <img src={this.state.image} alt='animal' />
        </div>

        <button onClick={this.changeAnimal} class='btn btn-add'>
          Change
        </button>
      </div>
    )
  }
}
const rootElement = document.getElementById('root')
ReactDOM.render(<App />, rootElement)
```

Bây giờ, hãy tổng hợp tất cả các đoạn mã chúng ta đã có và cũng hãy triển khai state khi cần thiết.

```js
// index.js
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

// Một component nút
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

// component dựa trên class (lớp)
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
      <header style={this.props.styles}>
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
// component dựa trên class (lớp)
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
// component dựa trên class (lớp)
class Main extends React.Component {
  constructor(props) {
    super(props)
  }
  render() {
    const {
      techs,
      user,
      greetPeople,
      handleTime,
      changeBackground,
      count,
      addOne,
      minusOne,
    } = this.props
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
}

// Footer Component
// component dựa trên class (lớp)
class Footer extends React.Component {
  constructor(props) {
    super(props)
  }
  render() {
    return (
      <footer>
        <div className='footer-wrapper'>
          <p>Bản quyền {this.props.date.getFullYear()}</p>
        </div>
      </footer>
    )
  }
}

class App extends React.Component {
  state = {
    count: 0,
    styles: {
      backgroundColor: '',
      color: '',
    },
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
    return ` ${month} ${date}, ${year}`
  }
  addOne = () => {
    this.setState({ count: this.state.count + 1 })
  }

  // phương thức trừ một vào state
  minusOne = () => {
    this.setState({ count: this.state.count - 1 })
  }
  handleTime = () => {
    alert(this.showDate(new Date()))
  }
  greetPeople = () => {
    alert('Welcome to 30 Days Of React Challenge, 2020')
  }
  changeBackground = () => {}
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
    const date = new Date()
    // sao chép author từ đối tượng data sang biến user bằng toán tử spread
    const user = { ...data.author, image: asabenehImage }

    return (
      <div className='app'>
        {this.state.backgroundColor}
        <Header data={data} />
        <Main
          user={user}
          techs={techs}
          handleTime={this.handleTime}
          greetPeople={this.greetPeople}
          changeBackground={this.changeBackground}
          addOne={this.addOne}
          minusOne={this.minusOne}
          count={this.state.count}
        />
        <Footer date={new Date()} />
      </div>
    )
  }
}

const rootElement = document.getElementById('root')
ReactDOM.render(<App />, rootElement)
```

Tôi tin rằng bây giờ bạn đã hiểu rất rõ về state. Sau phần này, chúng ta sẽ tiếp tục sử dụng state ở các phần khác vì state và props là cốt lõi của một ứng dụng React.

## Bài tập

### Bài tập: Cấp độ 1

1. Hôm nay trạng thái của bạn thế nào? Bạn có vui không? Tôi hy vọng vậy. Nếu bạn đã đi được đến đây thì bạn nên vui.
2. State trong React là gì?
3. Sự khác biệt giữa props và state trong React là gì?
4. Làm thế nào để truy cập state trong một component React?
5. Làm thế nào để thiết lập state trong một component React?

### Bài tập: Cấp độ 2

1. Sử dụng state của React để thay đổi nền của trang. Bạn có thể dùng kỹ thuật này để áp dụng chế độ tối cho portfolio của mình.

![Change Background](../images/08_day_changing_background_exercise.gif)

2. Sau một thời gian dài bị phong tỏa, bạn có thể nghĩ đến việc đi du lịch và không biết đi đâu. Bạn có thể phát triển một bộ chọn quốc gia ngẫu nhiên để chọn điểm đến kỳ nghỉ của mình.

![Change Background](../images/08_day_select_country_exercise.gif)

### Bài tập: Cấp độ 3

Sắp có

🎉 CHÚC MỪNG BẠN ! 🎉

[<< Ngày 7](../07_Day_Class_Components/07_class_components.md) | [Ngày 9 >>](../09_Day_Conditional_Rendering/09_conditional_rendering.md)



