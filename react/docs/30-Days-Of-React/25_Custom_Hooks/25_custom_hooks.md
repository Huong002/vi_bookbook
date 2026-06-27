<div align="center">
  <h1> 30 Days Of React: Custom Hooks (Hooks tùy chỉnh)</h1>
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

[<< Ngày 24](../24_projects/24_projects.md) | [Ngày 26>>](../26_Context/26_context.md)

![30 Days of React banner](../images/30_days_of_react_banner_day_25.jpg)

# Custom Hooks (Hooks tùy chỉnh)

Chúng ta có thể tạo một custom hook (hook tùy chỉnh) dựa trên các hook có sẵn của React. Ví dụ, khi lấy dữ liệu (fetch data), chúng ta thường dùng fetch hoặc axios để gửi yêu cầu HTTP và dùng useEffect hook để quản lý vòng đời của React. Hãy xây dựng custom hook useFetch dựa trên useEffect và useState.

Chúng ta đã viết đoạn mã này ở phần trước và sử dụng useEffect hook để lấy dữ liệu từ API. Bây giờ, hãy chuyển đổi đoạn mã này thành một custom hook. Quy tắc đặt tên cho custom hook là kiểu camelCase và bắt đầu bằng từ use, vì vậy chúng ta gọi custom hook của mình là useFetch.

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
  // khởi tạo state (trạng thái) ban đầu và phương thức cập nhật state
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
      <h1>Fetching Data Using Hook (Lấy dữ liệu bằng Hook)</h1>
      <h1>Calling API (Gọi API)</h1>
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

Tạo một file tên useFetch.js, và import useState và useEffect. Sau đó chuyển phần state, useEffect và hàm fetchData từ đoạn mã trên sang useFetch.js.

```js
import { useState, useEffect } from 'react'

const useFetch = () => {
  const [data, setData] = useState([])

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

  useEffect(() => {
    fetchData()
  }, [])
}
```

Tiếp theo, hãy làm cho hàm useFetch nhận một tham số. Khi lấy dữ liệu, thứ duy nhất thay đổi là API, vì vậy hãy truyền tham số URL cho hàm.

```js
import { useState, useEffect } from 'react'

const useFetch = (url) => {
  const [data, setData] = useState([])

  const fetchData = async () => {
    try {
      const response = await fetch(url)
      const data = await response.json()
      setData(data)
    } catch (error) {
      console.log(error)
    }
  }

  useEffect(() => {
    fetchData()
  }, [])
}

export default useFetch
```

Với đoạn mã trên, chúng ta đã có thể lấy dữ liệu nhưng nên đặt hàm fetchData vào trong useEffect, hãy chuyển mã của hàm vào useEffect.

```js
import { useState, useEffect } from 'react'

export const useFetch = (url) => {
  const [data, setData] = useState([])

  useEffect(() => {
    const fetchData = async () => {
      try {
        const response = await fetch(url)
        const data = await response.json()
        setData(data)
      } catch (error) {
        console.log(error)
      }
    }
    fetchData()
  }, [url])

  return data
}

export default useFetch
```

Bây giờ, hãy kết hợp tất cả lại và chạy thử.

```js
// index.js

import React, { useState, useEffect } from 'react'
import axios from 'axios'
import ReactDOM, { findDOMNode } from 'react-dom'
import useFetch from './useFetch'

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
  const url = 'https://restcountries.eu/rest/v2/all'
  const data = useFetch(url)

  return (
    <div className='App'>
      <h1>Custom Hooks (Hooks tùy chỉnh)</h1>
      <h1>Calling API (Gọi API)</h1>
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

useState và useEffect là hai hook phổ biến nhất của React mà bạn sẽ sử dụng hàng ngày. Ngoài các hook cơ bản, còn có một số hook khác ít dùng hơn. Bạn không cần phải biết hết tất cả các hook. useState, useEffect và useRef là những hook rất quan trọng và nên biết cách sử dụng chúng.

# Bài tập

Lưu ý: Tiếp tục xây dựng ứng dụng quốc gia

1 Xây dựng ứng dụng sau sử dụng [countries API](https://restcountries.eu/rest/v2/all).
[DEMO](https://www.30daysofreact.com/day-23/countries-data)

🎉 XIN CHÚC MỪNG ! 🎉

[<< Ngày 24](../24_projects/24_projects.md) | [Ngày 26>>](../26_Context/26_context.md)


