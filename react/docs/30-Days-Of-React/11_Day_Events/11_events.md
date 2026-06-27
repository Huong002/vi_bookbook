<div align="center">
  <h1> 30 Days Of React: Events (Sự kiện)</h1>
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

[<< Ngày 10](../10_React_Project_Folder_Structure/10_react_project_folder_structure.md) | [Ngày 12 >>](../12_Day_Forms/12_forms.md)

![30 Days of React banner](../images/30_days_of_react_banner_day_8.jpg)

- [Sự kiện](#events)
  - [Sự kiện là gì?](#what-is-an-event)
- [Bài tập](#exercises)
  - [Bài tập: Cấp độ 1](#exercises-level-1)
  - [Bài tập: Cấp độ 2](#exercises-level-2)
  - [Bài tập: Cấp độ 3](#exercises-level-3)

# Sự kiện (Events)

## Sự kiện là gì?

Sự kiện (event) là một hành động hoặc sự việc được phần mềm nhận biết. Để làm rõ hơn về sự kiện, hãy lấy ví dụ về các hoạt động hàng ngày khi sử dụng máy tính như: nhấn vào nút, di chuột qua hình ảnh, nhấn phím trên bàn phím, cuộn con lăn chuột, v.v. Trong phần này, chúng ta sẽ chỉ tập trung vào một số sự kiện chuột và bàn phím. Tài liệu React đã có ghi chú chi tiết về [sự kiện](https://reactjs.org/docs/handling-events.html).

Xử lý sự kiện trong React rất giống với việc xử lý sự kiện trên các phần tử DOM bằng JavaScript thuần. Một số điểm khác biệt về cú pháp giữa xử lý sự kiện trong React và JavaScript thuần:

- Các sự kiện trong React được đặt tên theo kiểu camelCase (chữ cái đầu của từ thứ hai trở đi viết hoa), thay vì viết thường.
- Với JSX, bạn truyền một hàm (function) làm trình xử lý sự kiện, thay vì truyền một chuỗi.

Hãy xem một số ví dụ để hiểu về xử lý sự kiện.

Xử lý sự kiện trong HTML

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="utf-8" />
    <title>30 Days Of React App</title>
  </head>
  <body>
    <button>onclick="greetPeople()">Greet People</button>
    <script>
      const greetPeople = () => {
        alert('Welcome to 30 Days Of React Challenge')
      }
    </script>
  </body>
</html>
```

Trong React, sẽ hơi khác một chút

```js
import React from 'react'
// nếu là functional components (thành phần hàm)
const App = () => {
  const greetPeople = () => {
    alert('Welcome to 30 Days Of React Challenge')
  }
  return <button onClick={greetPeople}> </button>
}
```

```js
import React, { Component } from 'react'
// nếu là class components (thành phần lớp)
class App extends Component {
  greetPeople = () => {
    alert('Welcome to 30 Days Of React Challenge')
  }
  render() {
    return <button onClick={this.greetPeople}> </button>
  }
}
```

Một điểm khác biệt nữa giữa sự kiện HTML và sự kiện React là bạn không thể trả về false để ngăn hành vi mặc định trong React. Bạn phải gọi hàm preventDefault một cách rõ ràng. Ví dụ, với HTML thuần, để ngăn hành vi mặc định của liên kết mở trang mới, bạn có thể viết:

HTML thuần

```html
<a href="#" onclick="console.log('The link was clicked.'); return false">
  Click me
</a>
```

Tuy nhiên, trong React có thể như sau:

```js
import React, { Component } from 'react'
// nếu là class components (thành phần lớp)
class App extends Component {
  handleClick = () => {
    alert('Welcome to 30 Days Of React Challenge')
  }
  render() {
    return (
      <a href='#' onClick={this.handleClick}>
        Click me
      </a>
    )
  }
}
```

Xử lý sự kiện là một chủ đề rất rộng và trong thử thách này chúng ta sẽ tập trung vào các loại sự kiện phổ biến nhất. Chúng ta có thể sử dụng các sự kiện chuột và bàn phím sau:
_onMouseMove (di chuyển chuột), onMouseEnter (chuột vào), onMouseLeave (chuột rời), onMouseOut (chuột ra ngoài), onClick (nhấn chuột), onKeyDown (nhấn phím xuống), onKeyPress (nhấn phím), onKeyUp (nhả phím), onCopy (sao chép), onCut (cắt), onDrag (kéo), onChange (thay đổi), onBlur (mất focus), onInput (nhập liệu), onSubmit (gửi form)_

Hãy triển khai thêm một số sự kiện chuột và bàn phím.

```js
// index.js
import React, { Component } from 'react'
import ReactDOM from 'react-dom'

class App extends Component {
  state = {
    firstName: '',
    message: '',
    key: '',
  }
  handleClick = (e) => {
    // e là đối tượng sự kiện
    // kiểm tra giá trị của e bằng console.log(e)
    this.setState({
      message: 'Welcome to the world of events',
    })
  }
  // được kích hoạt khi chuột di chuyển
  handleMouseMove = (e) => {
    this.setState({ message: 'mouse is moving' })
  }
  // lấy giá trị khi trường nhập liệu thay đổi
  handleChange = (e) => {
    this.setState({
      firstName: e.target.value,
      message: e.target.value,
    })
  }

  // lấy mã phím khi trường nhập liệu được nhấn phím
  // hoạt động với input và textarea
  handleKeyPress = (e) => {
    this.setState({
      message:
        `${e.target.value} has been pressed and the keycode is` + e.charCode,
    })
  }
  // Blurring xảy ra khi chuột rời khỏi trường nhập liệu
  handleBlur = (e) => {
    this.setState({ message: 'Input field has been blurred' })
  }
  // Sự kiện này kích hoạt khi sao chép văn bản
  handleCopy = (e) => {
    this.setState({
      message: 'Using 30 Days Of React for commercial purpose is not allowed',
    })
  }
  render() {
    return (
      <div>
        <h1>Welcome to the World of Events</h1>

        <button onClick={this.handleClick}>Click Me</button>
        <button onMouseMove={this.handleMouseMove}>Move mouse on me</button>
        <p onCopy={this.handleCopy}>
          Check copy right permission by copying this text
        </p>

        <p>{this.state.message}</p>
        <label htmlFor=''> Test for onKeyPress Event: </label>
        <input type='text' onKeyPress={this.handleKeyPress} />
        <br />

        <label htmlFor=''> Test for onBlur Event: </label>
        <input type='text' onBlur={this.handleBlur} />

        <form onSubmit={this.handleSubmit}>
          <div>
            <label htmlFor='firstName'>First Name: </label>
            <input
              onChange={this.handleChange}
              name='firstName'
              value={this.state.value}
            />
          </div>

          <div>
            <input type='submit' value='Submit' />
          </div>
        </form>
      </div>
    )
  }
}

const rootElement = document.getElementById('root')
// render phần tử JSX bằng package ReactDOM
ReactDOM.render(<App />, rootElement)
```

# Bài tập (Exercises)

## Bài tập: Cấp độ 1

1. Sự kiện là gì?
2. Sự khác biệt giữa sự kiện phần tử HTML và sự kiện React là gì?
3. Viết ít nhất 4 sự kiện bàn phím?
4. Viết ít nhất 8 sự kiện chuột?
5. Những sự kiện chuột và bàn phím phổ biến nhất là gì?
6. Viết một sự kiện dành riêng cho phần tử input?
7. Viết một sự kiện dành riêng cho phần tử form?
8. Hiển thị tọa độ của view port khi chuột di chuyển trên body?
9. Sự khác biệt giữa onInput, onChange và onBlur là gì?
10. Chúng ta đặt sự kiện onSubmit ở đâu?

## Bài tập: Cấp độ 2

Triển khai ví dụ sau sử dụng sự kiện onMouseEnter

![Sự kiện on mouse enter](../images/react_event_on_mouse_enter.gif)

## Bài tập: Cấp độ 3

Sắp ra mắt

🎉 XIN CHÚC MỪNG ! 🎉

[<< Ngày 10](../10_React_Project_Folder_Structure/10_react_project_folder_structure.md) | [Ngày 12 >>](../12_Day_Forms/12_forms.md)




