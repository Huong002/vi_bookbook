<div align="center">
  <h1> 30 Days Of React: Higher Order Component (Thành phần bậc cao)</h1>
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

[<< Ngày 15](../15_Third_Party_Packages/15_third_party_packages.md) | [Ngày 17 >>](../17_React_Router/17_react_router.md)

![30 Days of React banner](../images/30_days_of_react_banner_day_16.jpg)

- [Higher Order Component (Thành phần bậc cao)](#higher-order-component)
- [Bài tập](#exercises)
  - [Bài tập: Cấp độ 1](#exercises-level-1)
  - [Bài tập: Cấp độ 2](#exercises-level-2)
  - [Bài tập: Cấp độ 3](#exercises-level-3)

# Higher Order Component (Thành phần bậc cao)

Thuật ngữ higher order component (thành phần bậc cao) tương tự như higher order function (hàm bậc cao) trong JavaScript. Trong JavaScript, higher order function là một hàm nhận một hàm khác làm tham số hoặc trả về một hàm khác.

Tương tự như higher order function, higher order component (thành phần bậc cao) nhận một component (thành phần) và trả về một component khác.
Định nghĩa này sẽ dễ hiểu hơn thông qua ví dụ. Hãy xem ví dụ dưới đây để hiểu rõ hơn.

```js
// Một cách viết Higher Order Component (HOC - thành phần bậc cao)
import React from 'react'
const higherOrderComponent = (Component) => {
  return (props) => {
    return <Component {...props} />
  }
}
```

Phần lớn các thư viện bên thứ ba sử dụng higher order component. Ví dụ như redux, react-router-dom và material-ui đều sử dụng higher order component.

```js
import React from 'react'

const Button = ({ onClick, text, style }) => {
  return (
    <button onClick={onClick} style={style}>
      {text}
    </button>
  )
}

const buttonWithStyle = (CompParam) => {
  const buttonStyles = {
    backgroundColor: '#61dbfb',
    padding: '10px 25px',
    border: 'none',
    borderRadius: 5,
    margin: 3,
    cursor: 'pointer',
    fontSize: 18,
    color: 'white',
  }
  return (props) => {
    return <CompParam {...props} style={buttonStyles} />
  }
}
const NewButton = buttonWithSuperPower(Button)

class App extends Component (lớp) {
  render() {
    return (
      <div className='App'>
        <Button text='No Style' />
        <NewButton text='Styled Button' />
      </div>
    )
  }
}

const rootElement = document.getElementById('root')
ReactDOM.render(<App />, rootElement)
```

Hãy làm cho higher order buttonWithStyle nhận thêm nhiều tham số ngoài component.

```js
import React from 'react'

const Button = ({ onClick, text, style }) => {
  return (
    <button onClick={onClick} style={style}>
      {text}
    </button>
  )
}

const buttonWithStyles = (CompParam, name = 'default') => {
  const colors = [
    {
      name: 'default',
      backgroundColor: '#e7e7e7',
      color: '#000000',
    },
    {
      name: 'react',
      backgroundColor: '#61dbfb',
      color: '#ffffff',
    },
    {
      name: 'success',
      backgroundColor: '#4CAF50',
      color: '#ffffff',
    },
    {
      name: 'info',
      backgroundColor: '#2196F3',
      color: '#ffffff',
    },
    {
      name: 'warning',
      backgroundColor: '#ff9800',
      color: '#ffffff',
    },
    {
      name: 'danger',
      backgroundColor: '#f44336',
      color: '#ffffff',
    },
  ]
  const { backgroundColor, color } = colors.find((c) => c.name === name)

  const buttonStyles = {
    backgroundColor,
    padding: '10px 45px',
    border: 'none',
    borderRadius: 3,
    margin: 3,
    cursor: 'pointer',
    fontSize: '1.25rem',
    color,
  }
  return (props) => {
    return <CompParam {...props} style={buttonStyles} />
  }
}

const NewButton = buttonWithSuperPower(Button)
const ReactButton = buttonWithSuperPower(Button, 'react')
const InfoButton = buttonWithSuperPower(Button, 'info')
const SuccessButton = buttonWithSuperPower(Button, 'success')
const WarningButton = buttonWithSuperPower(Button, 'warning')
const DangerButton = buttonWithSuperPower(Button, 'danger')

class App extends Component (lớp) {
  render() {
    return (
      <div className='App'>
        <Button text='No Style' onClick={() => alert('I am not styled yet')} />
        <NewButton
          text='Styled Button'
          onClick={() => alert('I am the default style')}
        />
        <ReactButton text='React' onClick={() => alert('I have react color')} />
        <InfoButton
          text='Info'
          onClick={() => alert('I am styled with info color')}
        />
        <SuccessButton text='Success' onClick={() => alert('I am successful')} />
        <WarningButton
          text='Warning'
          onClick={() => alert('I warn you many times')}
        />
        <DangerButton
          text='Danger'
          onClick={() => alert('Oh no, you can not restore it')}
        />
      </div>
    )
  }
}

const rootElement = document.getElementById('root')
ReactDOM.render(<App />, rootElement)
```

Ví dụ trên là một trường hợp sử dụng của Higher Order Component (thành phần bậc cao). Tuy nhiên, ứng dụng của nó không chỉ dừng lại ở việc tạo style cho button đơn giản. Nó có rất nhiều trường hợp sử dụng, cho phép chúng ta tái sử dụng component và nâng cấp component với style và chức năng. Trong các phần tiếp theo, chúng ta sẽ học về React Router và sẽ sử dụng HOC, bạn sẽ không ngạc nhiên khi thấy một component bao bọc một component khác.

# Bài tập

## Bài tập: Cấp độ 1

1. Higher order function (hàm bậc cao) là gì?
2. Higher Order Component (thành phần bậc cao) là gì?
3. Sự khác biệt giữa higher order function (hàm bậc cao) và higher order component (thành phần bậc cao) là gì?
4. Higher order component (thành phần bậc cao) có thể giúp chúng ta nâng cấp một component (T hoặc F)

## Bài tập: Cấp độ 2

1. Tạo một higher order component (thành phần bậc cao) có thể xử lý tất cả các loại input.

## Bài tập: Cấp độ 3

sắp có

🎉 XIN CHÚC MỪNG ! 🎉

[<< Ngày 15](../15_Third_Party_Packages/15_third_party_packages.md) | [Ngày 17 >>](../17_React_Router/17_react_router.md)



