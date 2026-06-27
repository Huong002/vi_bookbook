<div align="center">
  <h1> 30 Days Of React: React Router</h1>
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

[<< Ngày 16](../16_Higher_Order_Component/16_higher_order_component.md) | [Ngày 18 >>](../18_projects/18_projects.md)

![30 Days of React banner](../images/30_days_of_react_banner_day_17.jpg)

- [React Router](#react-router)
  - [React Router là gì?](#react-router-la-gi-)
  - [BroswerRouter](#broswerrouter)
  - [Route](#route)
  - [Switch](#switch)
  - [NavLink](#navlink)
  - [Nested Routing](#nested-routing)
  - [Redirect](#redirect)
  - [Prompt](#prompt)
- [Bài tập](#bai-tap)
  - [Bài tập: Level 1](#bai-tap-level-1)
  - [Bài tập: Level 2](#bai-tap-level-2)
  - [Bài tập: Level 3](#bai-tap-level-3)

# React Router

## React Router là gì?

Có thể bạn chưa từng nghe đến từ route (tuyến đường) hoặc router (bộ định tuyến) trước đây, nên cần định nghĩa lại. Ý nghĩa gốc của route là một con đường hoặc lối đi đến một nơi nào đó. Ý nghĩa trong React cũng tương tự. React Router bản thân nó là một component (thành phần) của React cho phép bạn điều hướng giữa các component React.

Trong phần này, bạn sẽ bắt đầu làm quen với React Router nhưng sẽ không có quá nhiều thông tin chi tiết. Nếu bạn muốn học từ trang chính thức của React Router, bạn có thể truy cập [tại đây](https://reactrouter.com/web/guides/quick-start).

Như đã nói từ đầu, React là một ứng dụng single page (ứng dụng một trang) chỉ có một file index.html cho toàn bộ ứng dụng. Khi chúng ta triển khai React Router, các component khác nhau sẽ được render (kết xuất) trên trang index.html vào cùng hoặc khác thời điểm dựa trên logic và điều kiện khác nhau. React Router có nhiều phiên bản, phiên bản mới nhất là React Router 5. Trong thử thách này, chúng ta sẽ sử dụng React Router phiên bản 4. Hãy bắt đầu bằng cách cài đặt package React Router.

```js
Asabeneh@DESKTOP-KGC1AKC MINGW64 ~/Desktop/30-days-of-react$ npm install react-router-dom
```

Hãy triển khai một routing đơn giản sử dụng các đoạn mã boilerplate (mã mẫu) đã tạo ở các ngày trước. Đầu tiên, import (nhập) _react-router-dom_ và lấy ra các component cần thiết cho routing từ react-router-dom.

```js
import React from 'react'
import {
  BrowserRouter,
  Route,
  NavLink,
  Switch,
  Redirect,
  Prompt,
  withRouter,
} from 'react-router-dom'
```

Không phải lúc nào chúng ta cũng cần tất cả các component này trong mọi dự án, nhưng biết chúng tồn tại là điều tốt.

## BroswerRouter

BrowerRouter là một component cha cho phép bao bọc các route (tuyến đường) của ứng dụng. Sử dụng BrowserRouter, chúng ta có thể truy cập lịch sử trình duyệt. Đôi khi nó còn được gọi là router.

```js
import React from 'react'
import { BrowserRouter as Router } from 'react-router-dom'
```

Hãy sử dụng BrowserRouter để tạo navigation (điều hướng) cho ứng dụng React.

```js
import React, { Component } from 'react'
import ReactDOM from 'react-dom'
import { BrowserRouter as Router } from 'react-router-dom'

class App extends Component {
  render() {
    return (
      <Router>
        <div className='App'>
          <h1>React Router DOM</h1>
        </div>
      </Router>
    )
  }
}

const rootElement = document.getElementById('root')
ReactDOM.render(<App />, rootElement)
```

Chúng ta đã bao bọc ứng dụng bằng BrowserRouter hoặc Router và nó hoạt động mượt mà như bình thường. Hãy tạo các component Home, About, Contact, Challenge và route đến các component khác nhau. Ngoài các component, chúng ta cần import thêm component Route từ react-router-dom.

## Route

Component Route cho phép điều hướng giữa các component. Nó là một tuyến đường từ component này sang component khác.
Route có hai props (thuộc tính) bắt buộc: path (đường dẫn) và component hoặc render.
Path là nơi component sẽ được render, còn component là component sẽ được render tại path đó. Để xem component, hãy thử truy cập route /home.

```js
import React, { Component } from 'react'
import ReactDOM from 'react-dom'
import { BrowserRouter as Router, Route } from 'react-router-dom'

// Home component
const Home = (props) => <h1>Welcome Home</h1>

class App extends Component {
  render() {
    return (
      <Router>
        <div className='App'>
          <Route path='/home' component={Home} />
        </div>
      </Router>
    )
  }
}

const rootElement = document.getElementById('root')
ReactDOM.render(<App />, rootElement)
```

Hãy thêm một số component nữa vào route.

```js
import React, { Component } from 'react'
import ReactDOM from 'react-dom'
import { BrowserRouter as Router, Route } from 'react-router-dom'

// Home component
const Home = (props) => <h1>Welcome Home</h1>
// About component
const About = (props) => <h1>About Us</h1>
// Contact component
const Contact = (props) => <h1>Contact us</h1>
// Challenge component
const Challenges = (props) => (
  <div>
    <h1>30 Days Of React Challenge</h1>
  </div>
)

class App extends Component {
  render() {
    return (
      <Router>
        <div className='App'>
          <Route path='/home' component={Home} />
          <Route path='/about' component={About} />
          <Route path='/contact' component={Contact} />
          <Route path='/challenges' component={Challenges} />
        </div>
      </Router>
    )
  }
}

const rootElement = document.getElementById('root')
ReactDOM.render(<App />, rootElement)
```

Như bạn thấy ở ví dụ trên, tất cả các route đều có dấu gạch chéo (/). Thông thường, chúng ta để home là dấu gạch chéo (/), hãy dùng dấu gạch chéo cho home.

```js
import React, { Component } from 'react'
import ReactDOM from 'react-dom'
import { BrowserRouter as Router, Route } from 'react-router-dom'

// Home component
const Home = (props) => <h1>Welcome Home</h1>
// About component
const About = (props) => <h1>About Us</h1>
// Contact component
const Contact = (props) => <h1>Contact us</h1>
// Challenge component
const Challenges = (props) => (
  <div>
    <h1>30 Days Of React Challenge</h1>
  </div>
)

class App extends Component {
  render() {
    return (
      <Router>
        <div className='App'>
          <Route path='/' component={Home} />
          <Route path='/about' component={About} />
          <Route path='/contact' component={Contact} />
          <Route path='/challenges' component={Challenges} />
        </div>
      </Router>
    )
  }
}

const rootElement = document.getElementById('root')
ReactDOM.render(<App />, rootElement)
```

Bây giờ nếu bạn thử điều hướng bằng cách nhập / hoặc /about, bạn sẽ luôn thấy trang home. Route home có dấu gạch chéo (/) trùng với các route khác. Vì home luôn xuất hiện, hãy tìm cách tránh điều này. Có ba cách giải quyết. Một là dùng thuộc tính exact (chính xác). Nếu bạn không muốn URL có dấu gạch chéo cuối (/about/), bạn có thể dùng thuộc tính strict cùng với exact.

```js
import React, { Component } from 'react'
import ReactDOM from 'react-dom'
import { BrowserRouter as Router, Route } from 'react-router-dom'

// Home component
const Home = (props) => <h1>Welcome Home</h1>
// About component
const About = (props) => <h1>About Us</h1>
// Contact component
const Contact = (props) => <h1>Contact us</h1>
// Challenge component
const Challenges = (props) => (
  <div>
    <h1>30 Days Of React Challenge</h1>
  </div>
)

class App extends Component {
  render() {
    return (
      <Router>
        <div className='App'>
          <Route exact path='/' component={Home} />
          <Route exact path='/about' component={About} />
          <Route exact path='/contact' component={Contact} />
          <Route exact path='/challenges' component={Challenges} />
        </div>
      </Router>
    )
  }
}

const rootElement = document.getElementById('root')
ReactDOM.render(<App />, rootElement)
```

Nếu bạn không muốn URL có dấu gạch chéo cuối, ví dụ (/about/), bạn có thể dùng thuộc tính strict cùng với exact.

```js
import React, { Component } from 'react'
import ReactDOM from 'react-dom'
import { BrowserRouter as Router, Route } from 'react-router-dom'

// Home component
const Home = (props) => <h1>Welcome Home</h1>
// About component
const About = (props) => <h1>About Us</h1>
// Contact component
const Contact = (props) => <h1>Contact us</h1>
// Challenge component
const Challenges = (props) => (
  <div>
    <h1>30 Days Of React Challenge</h1>
  </div>
)

class App extends Component {
  render() {
    return (
      <Router>
        <div className='App'>
          <Route exact path='/' component={Home} />
          <Route exact strict path='/about' component={About} />
          <Route exact strict path='/contact' component={Contact} />
          <Route exact strict path='/challenges' component={Challenges} />
        </div>
      </Router>
    )
  }
}

const rootElement = document.getElementById('root')
ReactDOM.render(<App />, rootElement)
```

Cách khác để tránh trang home luôn xuất hiện là sắp xếp lại thứ tự routing và dùng component Switch. Chỉ cần đặt route home ở cuối.

## Switch

Component Switch chỉ cho phép một component được render.

```js
import React, { Component } from 'react'
import ReactDOM from 'react-dom'
import { BrowserRouter as Router, Route, Switch } from 'react-router-dom'

// Home component
const Home = (props) => <h1>Welcome Home</h1>
// About component
const About = (props) => <h1>About Us</h1>
// Contact component
const Contact = (props) => <h1>Contact us</h1>
// Challenge component
const Challenges = (props) => (
  <div>
    <h1>30 Days Of React Challenge</h1>
  </div>
)

class App extends Component {
  render() {
    return (
      <Router>
        <div className='App'>
          <Switch>
            <Route exact path='/about' component={About} />
            <Route exact path='/contact' component={Contact} />
            <Route exact path='/challenges' component={Challenges} />
            <Route exact path='/' component={Home} />
          </Switch>
        </div>
      </Router>
    )
  }
}

const rootElement = document.getElementById('root')
ReactDOM.render(<App />, rootElement)
```

Route đã sẵn sàng nhưng hiện tại chúng ta vẫn điều hướng thủ công bằng cách nhập từng route. Hãy sử dụng component NavLink để chuyển đến từng route cụ thể.

## NavLink

Component NavLink cho phép chúng ta điều hướng đến từng component. Nó nhận thuộc tính to (đến) bắt buộc. NavLink là một component dựa trên thẻ anchor (liên kết). Khi click vào NavLink sẽ không làm tải lại trang, đây là ưu điểm lớn của router. Xem ví dụ dưới đây. Đầu tiên, hãy tạo navigation cho trang home.

```js
import React, { Component } from 'react'
import ReactDOM from 'react-dom'
import {
  BrowserRouter as Router,
  Route,
  Switch,
  NavLink,
} from 'react-router-dom'

// Home component
const Home = (props) => <h1>Welcome Home</h1>
// About component
const About = (props) => <h1>About Us</h1>
// Contact component
const Contact = (props) => <h1>Contact us</h1>
// Challenge component
const Challenges = (props) => (
  <div>
    <h1>30 Days Of React Challenge</h1>
  </div>
)

class App extends Component {
  render() {
    return (
      <Router>
        <div className='App'>
          <ul>
            <li>
              <NavLink to='/'>Home</NavLink>
            </li>
          </ul>

          <Switch>
            <Route path='/about' component={About} />
            <Route path='/contact' component={Contact} />
            <Route path='/challenges' component={Challenges} />
            <Route path='/' component={Home} />
          </Switch>
        </div>
      </Router>
    )
  }
}

const rootElement = document.getElementById('root')
ReactDOM.render(<App />, rootElement)
```

Bây giờ, hãy tạo navigation cho tất cả các component.

```js
import React, { Component } from 'react'
import ReactDOM from 'react-dom'
import {
  BrowserRouter as Router,
  Route,
  Switch,
  NavLink,
} from 'react-router-dom'

// Home component
const Home = (props) => <h1>Welcome Home</h1>
// About component
const About = (props) => <h1>About Us</h1>
// Contact component
const Contact = (props) => <h1>Contact us</h1>
// Challenge component
const Challenges = (props) => (
  <div>
    <h1>30 Days Of React Challenge</h1>
  </div>
)

class App extends Component {
  render() {
    return (
      <Router>
        <div className='App'>
          <ul>
            <li>
              <NavLink to='/'>Home</NavLink>
            </li>
            <li>
              <NavLink to='/about'>About</NavLink>
            </li>
            <li>
              <NavLink to='/contact'>Contact</NavLink>
            </li>
            <li>
              <NavLink to='/challenges'>Challenges</NavLink>
            </li>
          </ul>

          <Switch>
            <Route path='/about' component={About} />
            <Route path='/contact' component={Contact} />
            <Route path='/challenges' component={Challenges} />
            <Route path='/' component={Home} />
          </Switch>
        </div>
      </Router>
    )
  }
}

const rootElement = document.getElementById('root')
ReactDOM.render(<App />, rootElement)
```

Route và navigation của chúng ta hoạt động hoàn hảo miễn là route tồn tại. Tuy nhiên, nếu không tìm thấy route, nó sẽ chuyển về component cuối cùng. Để tránh vấn đề này, hãy tạo một component riêng cho trang không tìm thấy và đặt vào routing.

```js
import React, { Component } from 'react'
import ReactDOM from 'react-dom'
import {
  BrowserRouter as Router,
  Route,
  Switch,
  NavLink,
} from 'react-router-dom'

// Home component
const Home = (props) => <h1>Welcome Home</h1>
// About component
const About = (props) => <h1>About Us</h1>
// Contact component
const Contact = (props) => <h1>Contact us</h1>
// Challenge component
const Challenges = (props) => (
  <div>
    <h1>30 Days Of React Challenge</h1>
  </div>
)
const NotFound = (props) => <h1>Trang bạn tìm không thấy</h1>
class App extends Component {
  render() {
    return (
      <Router>
        <div className='App'>
          <ul>
            <li>
              <NavLink to='/'>Home</NavLink>
            </li>
            <li>
              <NavLink to='/about'>About</NavLink>
            </li>
            <li>
              <NavLink to='/contact'>Contact</NavLink>
            </li>
            <li>
              <NavLink to='/challenges'>Challenges</NavLink>
            </li>
          </ul>

          <Switch>
            <Route path='/about' component={About} />
            <Route path='/contact' component={Contact} />
            <Route path='/challenge' component={Challenges} />
            <Route path='/' component={Home} />
            <Route component={NotFound} />
          </Switch>
        </div>
      </Router>
    )
  }
}

const rootElement = document.getElementById('root')
ReactDOM.render(<App />, rootElement)
```

Hãy tạo một component riêng chịu trách nhiệm cho navigation.

```js
import React, { Component } from 'react'
import ReactDOM from 'react-dom'
import {
  BrowserRouter as Router,
  Route,
  Switch,
  NavLink,
} from 'react-router-dom'

// Home component
const Home = (props) => <h1>Welcome Home</h1>
// About component
const About = (props) => <h1>About Us</h1>
// Contact component
const Contact = (props) => <h1>Contact us</h1>
// Challenge component
const Challenges = (props) => (
  <div>
    <h1>30 Days Of React Challenge</h1>
  </div>
)
const NotFound = (props) => <h1>Trang bạn tìm không thấy</h1>
const Navbar = () => (
  <ul>
    <li>
      <NavLink to='/'>Home</NavLink>
    </li>
    <li>
      <NavLink to='/about'>About</NavLink>
    </li>
    <li>
      <NavLink to='/contact'>Contact</NavLink>
    </li>
    <li>
      <NavLink to='/challenges'>Challenges</NavLink>
    </li>
  </ul>
)
class App extends Component {
  render() {
    return (
      <Router>
        <div className='App'>
          <Navbar />
          <Switch>
            <Route component={NotFound} />
            <Route path='/about' component={About} />
            <Route path='/contact' component={Contact} />
            <Route path='/challenge' component={Challenges} />
            <Route exact path='/' component={Home} />
          </Switch>
        </div>
      </Router>
    )
  }
}

const rootElement = document.getElementById('root')
ReactDOM.render(<App />, rootElement)
```

## Nested Routing (Routing lồng nhau)

Chúng ta đã triển khai navigation đơn giản bằng React Router. Bây giờ, hãy xem cách lồng route. Có thể tạo route lồng nhau trong React.

```js
// Giữ nguyên code mẫu
```

Ở phần tiếp theo chúng ta sẽ tìm hiểu về Prompt, Redirect và withRouter.

## Redirect

Redirect (chuyển hướng) giúp chúng ta chuyển route đến một path (đường dẫn) nhất định dựa trên điều kiện. Ví dụ, nếu người dùng đã đăng nhập, chuyển hướng đến dashboard, nếu chưa thì chuyển đến trang đăng nhập. Hãy triển khai đăng nhập giả lập trong đoạn code trên. Nếu người dùng đăng nhập sẽ chuyển đến challenges, nếu chưa thì đề nghị đăng nhập.

```js
// Giữ nguyên code mẫu
```

## Prompt

Đôi khi khi người dùng rời khỏi trang, chúng ta muốn thông báo rằng họ còn nhiệm vụ chưa hoàn thành. Để làm điều này, chúng ta dùng component Prompt. Prompt nhận hai props là when (khi nào) và message (thông báo) (<Prompt when = {true ? 'Happy':'Sad'} message = 'When even I am happy' />). Hãy triển khai vào code trước.

Trong đoạn code sau, Prompt được triển khai không có when nên sẽ kiểm tra tất cả các route.

```js
// Giữ nguyên code mẫu
```

Thay vì không có điều kiện, hãy thông báo cho người dùng nếu họ thực sự muốn đăng xuất bằng cách kiểm tra điều kiện với callback function trong message.

```js
// Giữ nguyên code mẫu
```

# Bài tập

## Bài tập: Level 1

1. Bạn dùng package nào để triển khai routing trong react?
2. Export mặc định của react-router-dom là gì?
3. Công dụng của các component sau (Route, NavLink, Switch, Redirect, Prompt) là gì?

## Bài tập: Level 2

Bây giờ bạn đã biết về React router. Hãy xây dựng portfolio của bạn bằng React và triển khai React router cho navigation.

## Bài tập: Level 3

coming (sắp có)

🎉 XIN CHÚC MỪNG ! 🎉

[<< Ngày 16](../16_Higher_Order_Component/16_higher_order_component.md) | [Ngày 18 >>](../18_projects/18_projects.md)


