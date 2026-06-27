<div align="center">
  <h1> 30 Days Of React: Fetching Data Using Hooks (Lấy Dữ Liệu Sử Dụng Hooks)</h1>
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

[<< Ngày 22](../22_Form_Using_Hooks/22_form_using_hooks.md) | [Ngày 24>>](../24_projects/24_projects.md)

![30 Days of React banner](../images/30_days_of_react_banner_day_23.jpg)

- [Giới thiệu về React Hook (Hook trong React)](#introducing-react-hook)
  - [Các Hook cơ bản](#basic-hooks)
    - [State Hook (Hook trạng thái)](#state-hook)
    - [Effect Hook (Hook hiệu ứng)](#effect-hook)
    - [Context Hook (Hook ngữ cảnh)](#context-hook)
  - [Hook bổ sung](#additional-hook)
- [Bài tập](#exercises)
  - [Bài tập: Cấp độ 1](#exercises-level-1)

# Lấy Dữ Liệu Sử Dụng Hooks

Ở các phần trước, bạn đã học cách lấy dữ liệu bằng fetch và axios. Trong phần này, chúng ta sẽ sử dụng useEffect hook (hook useEffect) để lấy dữ liệu. Bạn có thể dùng fetch hoặc axios nhưng tôi thích dùng axios hơn. Trong React hooks, bạn không cần phải sử dụng componentDidMount (vòng đời componentDidMount) riêng biệt để lấy dữ liệu. useEffect đã tích hợp các phương thức vòng đời của React (mounting (gắn kết), updating (cập nhật) và unmounting (gỡ bỏ)). Hãy chuyển đổi đoạn mã chúng ta đã viết ở ngày 18 sang React hooks. Chúng ta cần import (nhập) useEffect từ react. useEffect nhận hai tham số là một callback (hàm gọi lại) và một mảng. Nếu mảng này rỗng thì nó hoạt động như vòng đời componentDidMount, còn nếu mảng có các thuộc tính khác thì nó sẽ hoạt động như updating.

```js
import React, { useState, useEffect } from 'react'
import axios from 'axios'
import ReactDOM, { findDOMNode } from 'react-dom'

const Country = ({ country: { name, flag, population } }) => {
  return (
    <div className='country'>
      <div className='country_flag'>
        <img src={flag} alt={name} />
      </div>
      <h3 className='country_name'>{name.toUpperCase()}</h3>
      <div class='country_text'>
        <p>
          <span>Population: </span>
          {population}
        </p>
      </div>
    </div>
  )
}

const App = (props) => {
  // thiết lập state (trạng thái) ban đầu và phương thức cập nhật state
  const [data, setData] = useState([])

  useEffect(() => {
    fetchData()
  }, [])

  const fetchData = async () => {
    const url = 'https://restcountries.eu/rest/v2/all'
    try {
      const response = await fetch(url)
      const data = await response.json()
      setData(data)
    } catch (error) {
      console.log(error)
    }
  }

  return (
    <div className='App'>
      <h1>Lấy Dữ Liệu Sử Dụng Hook</h1>
      <h1>Gọi API</h1>
      <div>
        <p>Có {data.length} quốc gia trong api</p>
        <div className='countries-wrapper'>
          {data.map((country) => (
            <Country country={country} />
          ))}
        </div>
      </div>
    </div>
  )
}

const rootElement = document.getElementById('root')
ReactDOM.render(<App />, rootElement)
```

# Bài tập

🎉 XIN CHÚC MỪNG ! 🎉

[<< Ngày 22](../22_Form_Using_Hooks/22_form_using_hooks.md) | [Ngày 24>>](../24_projects/24_projects.md)

