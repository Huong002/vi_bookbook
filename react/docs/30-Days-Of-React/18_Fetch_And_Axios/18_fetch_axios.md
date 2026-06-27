<div align="center">
  <h1> 30 Days Of React: Fetch và Axios</h1>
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

[<< Ngày 17](../17_React_Router/17_react_router.md) | [Ngày 19>>]()

![30 Days of React banner](../images/30_days_of_react_banner_day_18.jpg)

- [Fetch và Axios](#fetch-va-axios)
  - [Fetch](#fetch)
  - [Axios](#axios)
- [Bài tập](#bai-tap)
  - [Bài tập: Cấp độ 1](#bai-tap-cap-do-1)
  - [Bài tập: Cấp độ 2](#bai-tap-cap-do-2)
  - [Bài tập: Cấp độ 3](#bai-tap-cap-do-3)

# Fetch và Axios

## Fetch

Hiện tại, JavaScript cung cấp fetch API để thực hiện các yêu cầu HTTP. Fetch có thể không được hỗ trợ bởi tất cả các trình duyệt, do đó chúng ta cần cài đặt thêm package (gói) để hỗ trợ trình duyệt. Tuy nhiên, nếu sử dụng Axios thì không cần cài đặt thêm package cho trình duyệt. Code sử dụng Axios có vẻ gọn gàng hơn fetch. Trong phần này, chúng ta sẽ xem sự khác biệt giữa fetch và axios. Nếu bạn muốn biết fetch hỗ trợ trình duyệt nào, hãy kiểm tra trên trang [caniuse](https://caniuse.com/ciu/index). Tính đến hiện tại, fetch có 95.62% hỗ trợ trình duyệt.

```js
import React, { Component } from 'react'
import ReactDOM from 'react-dom'

const Country = ({
  country: { name, capital, flag, languages, population, currency },
}) => {
  const formatedCapital =
    capital.length > 0 ? (
      <>
        <span>Capital: </span>
        {capital}
      </>
    ) : (
      ''
    )
  const formatLanguage = languages.length > 1 ? `Languages` : `Language`
  console.log(languages)
  return (
    <div className='country'>
      <div className='country_flag'>
        <img src={flag} alt={name} />
      </div>
      <h3 className='country_name'>{name.toUpperCase()}</h3>
      <div class='country_text'>
        <p>{formatedCapital}</p>
        <p>
          <span>{formatLanguage}: </span>
          {languages.map((language) => language.name).join(', ')}
        </p>
        <p>
          <span>Population: </span>
          {population.toLocaleString()}
        </p>
        <p>
          <span>Currency: </span>
          {currency}
        </p>
      </div>
    </div>
  )
}

class App extends Component {
  state = {
    data: [],
  }

  componentDidMount() {
    const url = 'https://restcountries.eu/rest/v2/all'
    fetch(url)
      .then((response) => {
        return response.json()
      })
      .then((data) => {
        console.log(data)
        this.setState({
          data,
        })
      })
      .catch((error) => {
        console.log(error)
      })
  }

  render() {
    return (
      <div className='App'>
        <h1>React Component Life Cycle</h1>
        <h1>Calling API</h1>
        <div>
          <p>Có {this.state.data.length} quốc gia trong api</p>
          <div className='countries-wrapper'>
            {this.state.data.map((country) => (
              <Country country={country} />
            ))}
          </div>
        </div>
      </div>
    )
  }
}

const rootElement = document.getElementById('root')
ReactDOM.render(<App />, rootElement)
```

Chúng ta có thể sử dụng async và await để làm cho đoạn code trên ngắn gọn và sạch hơn.

```js
import React, { Component } from 'react'
import ReactDOM from 'react-dom'

const Country = ({
  country: { name, capital, flag, languages, population, currency },
}) => {
  const formatedCapital =
    capital.length > 0 ? (
      <>
        <span>Capital: </span>
        {capital}
      </>
    ) : (
      ''
    )
  const formatLanguage = languages.length > 1 ? `Languages` : `Language`
  console.log(languages)
  return (
    <div className='country'>
      <div className='country_flag'>
        <img src={flag} alt={name} />
      </div>
      <h3 className='country_name'>{name.toUpperCase()}</h3>
      <div class='country_text'>
        <p>{formatedCapital}</p>
        <p>
          <span>{formatLanguage}: </span>
          {languages.map((language) => language.name).join(', ')}
        </p>
        <p>
          <span>Population: </span>
          {population.toLocaleString()}
        </p>
        <p>
          <span>Currency: </span>
          {currency}
        </p>
      </div>
    </div>
  )
}

class App extends Component {
  state = {
    data: [],
  }

  componentDidMount() {
    this.fetchCountryData()
  }

  fetchCountryData = async () => {
    const url = 'https://restcountries.eu/rest/v2/all'
    const response = await fetch(url)
    const data = await response.json()
    this.setState({
      data,
    })
  }

  render() {
    return (
      <div className='App'>
        <h1>Fetching API using Fetch</h1>
        <h1>Calling API</h1>
        <div>
          <p>Có {this.state.data.length} quốc gia trong api</p>
          <div className='countries-wrapper'>
            {this.state.data.map((country) => (
              <Country country={country} />
            ))}
          </div>
        </div>
      </div>
    )
  }
}

const rootElement = document.getElementById('root')
ReactDOM.render(<App />, rootElement)
```

Nếu sử dụng async và await, chúng ta xử lý lỗi bằng try và catch. Hãy áp dụng khối try catch vào đoạn code trên.

```js
import React, { Component } from 'react'
import ReactDOM from 'react-dom'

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
        <p>
          <span>Currency: </span>
          {currency}
        </p>
      </div>
    </div>
  )
}

class App extends Component {
  state = {
    data: [],
  }

  componentDidMount() {
    this.fetchCountryData()
  }

  fetchCountryData = async () => {
    const url = 'https://restcountries.eu/rest/v2/all'
    try {
      const response = await fetch(url)
      const data = await response.json()
      this.setState({
        data,
      })
    } catch (error) {
      console.log(error)
    }
  }

  render() {
    return (
      <div className='App'>
        <h1>Fetching API using Fetch</h1>
        <h1>Calling API</h1>
        <div>
          <p>Có {this.state.data.length} quốc gia trong api</p>
          <div className='countries-wrapper'>
            {this.state.data.map((country) => (
              <Country country={country} />
            ))}
          </div>
        </div>
      </div>
    )
  }
}

const rootElement = document.getElementById('root')
ReactDOM.render(<App />, rootElement)
```

Bây giờ, hãy xem cách thực hiện gọi API tương tự bằng axios.

Làm thế nào để fetch nếu chúng ta có nhiều hơn một API cần gọi?

## Axios

Axios là một package (gói) bên thứ ba và chúng ta cần cài đặt nó bằng npm. Đây là cách phổ biến nhất để thực hiện các yêu cầu HTTP (GET, POST, PUT, PATCH, DELETE). Trong ví dụ này, chúng ta chỉ đề cập đến yêu cầu get.

```js
import React, { Component } from 'react'
import ReactDOM from 'react-dom'
import axios from 'axios'

const Country = ({
  country: { name, capital, flag, languages, population, currency },
}) => {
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
        >
      </div>
    </div>
  )
}

class App extends Component {
  state = {
    data: [],
  }

  componentDidMount() {
    const url = 'https://restcountries.eu/rest/v2/all'
    axios
      .get(url)
      .then((response) => {
        this.setState({
          data: response.data,
        })
      })
      .catch((error) => {
        console.log(error)
      })
  }

  render() {
    return (
      <div className='App'>
        <h1>React Component Life Cycle</h1>
        <h1>Calling API</h1>
        <div>
          <p>Có {this.state.data.length} quốc gia trong api</p>
          <div className='countries-wrapper'>
            {this.state.data.map((country) => (
              <Country country={country} />
            ))}
          </div>
        </div>
      </div>
    )
  }
}

const rootElement = document.getElementById('root')
ReactDOM.render(<App />, rootElement)
```

Hãy triển khai việc fetch bằng axios sử dụng async và await.

```js
import React, { Component } from 'react'
import ReactDOM from 'react-dom'
import axios from 'axios'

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

class App extends Component {
  state = {
    data: [],
  }

  componentDidMount() {
    this.fetchCountryData()
  }
  fetchCountryData = async () => {
    const url = 'https://restcountries.eu/rest/v2/all'
    try {
      const response = await axios.get(url)
      const data = await response.data
      this.setState({
        data,
      })
    } catch (error) {
      console.log(error)
    }
  }

  render() {
    return (
      <div className='App'>
        <h1>React Component Life Cycle</h1>
        <h1>Calling API</h1>
        <div>
          <p>Có {this.state.data.length} quốc gia trong api</p>
          <div className='countries-wrapper'>
            {this.state.data.map((country) => (
              <Country country={country} />
            ))}
          </div>
        </div>
      </div>
    )
  }
}

const rootElement = document.getElementById('root')
ReactDOM.render(<App />, rootElement)
```

Như bạn thấy, không có nhiều sự khác biệt giữa fetch và axios. Nhưng tôi khuyên bạn nên sử dụng axios nhiều hơn fetch vì hỗ trợ trình duyệt tốt hơn và dễ sử dụng hơn.

# Bài tập

## Bài tập: Cấp độ 1

1. HTTP request (yêu cầu HTTP) là gì?
2. Những loại HTTP request phổ biến nhất là gì?
3. Fetch là gì?
4. Axios là gì?
5. Sự khác biệt giữa fetch và axios là gì?
6. Bạn thích sử dụng fetch hay axios để thực hiện HTTP request?

## Bài tập: Cấp độ 2

1. Tìm trọng lượng trung bình (theo đơn vị kg) và tuổi thọ trung bình của mèo trong [API](https://api.thecatapi.com/v1/breeds) sau. Có 67 giống mèo trong API.

![Trọng lượng và tuổi thọ trung bình của mèo](../images/average_cat_weight_and_age.png)

## Bài tập: Cấp độ 3

1. Có bao nhiêu quốc gia có giống mèo?
2. Quốc gia nào có số lượng giống mèo nhiều nhất?
3. Sắp xếp các quốc gia theo thứ tự tăng dần dựa trên số lượng giống mèo mà họ có?

🎉 CHÚC MỪNG BẠN ! 🎉

[<< Ngày 17](../17_React_Router/17_react_router.md) | [Ngày 19>>]()


