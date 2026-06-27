<div align="center">
  <h1> 30 Ngày React: useRef</h1>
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

[<< Ngày 25](../25_Custom_Hooks/25_custom_hooks.md) | [Ngày 27>>]()

![30 Days of React banner](../images/30_days_of_react_banner_day_27.jpg)

# useRef

Trong thử thách này, chúng ta đã tìm hiểu cách xử lý dữ liệu input không kiểm soát (uncontrolled input). Ở phần này, chúng ta sẽ sử dụng hook useRef để lấy dữ liệu từ input hoặc truy cập bất kỳ phần tử DOM nào trong ứng dụng React của bạn.

useRef trả về một đối tượng ref có thể thay đổi (mutable ref object) với thuộc tính .current được khởi tạo bằng đối số truyền vào (initialValue). Đối tượng trả về sẽ tồn tại trong suốt vòng đời của component (thành phần).

Trong ví dụ sau, chúng ta sẽ thấy cách lấy dữ liệu từ input và truy cập các phần tử từ cây DOM bằng hook useRef.

## Lấy dữ liệu từ input

Hãy lấy dữ liệu từ phần tử input không kiểm soát.

```js
import React, { useRef } from 'react'
import ReactDOM from 'react-dom'

const App = (props) => {
  const ref = useRef(null)
  const onClick = () => {
    let value = ref.current.value
    alert(value)
  }
  return (
    <div className='App'>
      <h1>How to use data from uncontrolled input using useRef</h1>
      <input type='text' ref={ref} />
      <br />
      <button onClick={onClick}>Get Input Data</button>
    </div>
  )
}

const rootElement = document.getElementById('root')
ReactDOM.render(<App />, rootElement)
```

## Focus (tập trung)

Sử dụng useRef, chúng ta có thể kích hoạt sự kiện focus (tập trung) trên input.

```js
import React, { useRef } from 'react'
import ReactDOM from 'react-dom'

const App = (props) => {
  const ref = useRef(null)
  const onClick = () => {
    ref.current.focus()
  }
  return (
    <div className='App'>
      <h1>How to focus on input element useRef</h1>
      <input type='text' ref={ref} />
      <br />
      <button onClick={onClick}>Click to Focus on input</button>
    </div>
  )
}

const rootElement = document.getElementById('root')
ReactDOM.render(<App />, rootElement)
```

## Lấy nội dung từ cây DOM

Không nên thao tác trực tiếp với DOM khi phát triển ứng dụng React vì React có cách riêng để xử lý DOM thông qua virtual DOM (DOM ảo). Tuy nhiên, trong một số trường hợp, chúng ta có thể muốn lấy nội dung từ cây DOM bằng hook useRef. Xem ví dụ:

```js
import React, { useRef } from 'react'
import ReactDOM from 'react-dom'

const App = (props) => {
  const ref = useRef(null)
  const onClick = () => {
    let content = ref.current.textContent
    alert(content)
    console.log(content)
  }
  return (
    <div className='App'>
      <h1 ref={ref}>How to getting content from the DOM tree</h1>
      <button onClick={onClick}>Getting Content</button>
    </div>
  )
}

const rootElement = document.getElementById('root')
ReactDOM.render(<App />, rootElement)
```

## Truy cập và thay đổi style (kiểu dáng) của phần tử DOM

Chúng ta có thể truy cập và thay đổi style của một phần tử từ cây DOM. Xem ví dụ dưới đây:

```js
import React, { useRef } from 'react'
import ReactDOM from 'react-dom'

const App = (props) => {
  const ref = useRef(null)
  const onClick = () => {
    ref.current.style.backgroundColor = '#61dbfb'
    ref.current.style.padding = '50px'
    ref.current.style.textAlign = 'center'
  }
  return (
    <div className='App'>
      <h1 ref={ref}>How to style HTML from the DOM tree using useRef</h1>
      <button onClick={onClick}>Style it</button>
    </div>
  )
}

const rootElement = document.getElementById('root')
ReactDOM.render(<App />, rootElement
```

# Bài tập

1. Phát triển ứng dụng sau [application](https://www.30daysofreact.com/day-27/hexadecimal-colors). Ứng dụng này sẽ tạo ra 27 màu hexadecimal (thập lục phân) mặc định. Nếu nhấn nút generate (tạo), nó sẽ tạo ra thêm 27 màu hexadecimal mới.

🎉 XIN CHÚC MỪNG ! 🎉

[<< Ngày 25](../25_Custom_Hooks/25_custom_hooks.md) | [Ngày 27>>]()


