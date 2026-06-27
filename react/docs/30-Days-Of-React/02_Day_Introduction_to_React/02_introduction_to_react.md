<div align="center">
  <h1>30 Days Of React: Bắt đầu với React</h1>
  <a class="header-badge" target="_blank" href="https://www.linkedin.com/in/asabeneh/">
  <img src="https://img.shields.io/badge/style--5eba00.svg?label=LinkedIn&logo=linkedin&style=social">
  </a>
  <a class="header-badge" target="_blank" href="https://twitter.com/Asabeneh">
  <img alt="Twitter Follow" src="https://img.shields.io/twitter/follow/asabeneh?style=social">
  </a>

<sub>Tác giả:
<a href="https://www.linkedin.com/in/asabeneh/" target="_blank">Asabeneh Yetayeh</a><br>
<small>Tháng 10, 2020</small>
</sub>

</div>

[<< Ngày 1](../01_Day_JavaScript_Refresher/01_javascript_refresher.md) | [Ngày 3 >>](../03_Day_Setting_Up/03_setting_up.md)

![30 Days of React banner](../images/30_days_of_react_banner_day_2.jpg)

- [Bắt đầu với React](#getting-started-react)
  - [1. React là gì?](#1-what-is-react)
  - [2. Tại sao dùng React?](#2-why-react)
    - [So sánh độ phổ biến React vs Vue tháng 10/2020](#react-vs-vue-popularity-in-october-2020)
    - [So sánh độ phổ biến React vs Vue tháng 2/2020](#react-vs-vue-popularity-in-february-2020)
  - [3. JSX](#3-jsx)
    - [Phần tử JSX (JSX Element)](#jsx-element)
    - [Chú thích phần tử JSX](#commenting-a-jsx-element)
    - [Render phần tử JSX](#rendering-a-jsx-element)
    - [Style (kiểu dáng) và className (tên lớp) trong JSX](#style-and-classname-in-jsx)
    - [Truyền dữ liệu vào phần tử JSX](#injecting-data-to-a-jsx-element)
      - [Truyền chuỗi vào phần tử JSX](#injecting-a-string-to-a-jsx-element)
      - [Truyền số vào phần tử JSX](#injecting-a-number-to-a-jsx-element)
      - [Truyền mảng vào phần tử JSX](#injecting-an-array-to-a-jsx-element)
      - [Truyền object (đối tượng) vào phần tử JSX](#injecting-an-object-to-a-jsx-element)
  - [Bài tập](#exercises)
    - [Bài tập: React là gì?](#exercises-what-is-react)
    - [Bài tập: Tại sao dùng React?](#exercises-why-react)
    - [Bài tập: JSX](#exercises-jsx)
    - [Bài tập: Phần tử JSX](#exercises-jsx-elements)
    - [Bài tập: Inline Style (kiểu dáng nội tuyến)](#exercises-inline-style)
    - [Bài tập: Internal Styles (kiểu dáng nội bộ)](#exercises-internal-styles)
    - [Bài tập: Truyền dữ liệu vào JSX](#exercise-inject-data-to-jsx)

## Bắt đầu với React

Phần này đề cập đến các kiến thức cần thiết để bắt đầu với React. Bạn nên có hiểu biết tốt về các công nghệ sau:

- HTML
- CSS
- JavaScript

Nếu bạn có các kỹ năng trên, bạn sẽ rất thích học React. Thử thách 30 Days Of React chứa mọi thứ bạn cần biết về React. Mỗi phần đều có bài tập và dự án nhỏ, bạn nên thực hành chúng. Thử thách này sẽ giúp bạn học cả phiên bản React mới nhất và cũ, từng bước một. Chủ đề được chia thành 30 ngày, mỗi ngày gồm nhiều chủ đề với giải thích dễ hiểu, ví dụ thực tế và nhiều bài tập thực hành.
Thử thách này dành cho cả người mới bắt đầu và chuyên gia muốn xây dựng ứng dụng web bằng React và JavaScript.
Đôi khi bạn cần dữ liệu mẫu để thực hành với React. Bạn có thể dùng [trình tạo dữ liệu mẫu](https://www.30daysofreact.com/dummy-data) để tạo dữ liệu khác nhau.

### 1. React là gì?

React là một thư viện JavaScript dùng để xây dựng giao diện người dùng (UI) có thể tái sử dụng. React được phát hành lần đầu vào ngày 29/5/2013. Phiên bản hiện tại là 16.13.1 và khá ổn định. React được tạo ra bởi Facebook. React giúp việc tạo các thành phần UI rất dễ dàng. Tài liệu chính thức của React có tại [đây](https://reactjs.org/docs/getting-started.html). Khi làm việc với React, chúng ta không thao tác trực tiếp với DOM (Document Object Model - mô hình đối tượng tài liệu). React có cách riêng để xử lý việc thao tác DOM. React sử dụng virtual DOM (DOM ảo) để thực hiện các thay đổi mới và chỉ cập nhật phần tử cần thay đổi. Đừng thao tác trực tiếp với DOM khi xây dựng ứng dụng React, hãy để React virtual DOM xử lý việc đó. Trong thử thách này, chúng ta sẽ phát triển 10-15 ứng dụng web bằng React. Một ứng dụng web hay website gồm các nút, liên kết, biểu mẫu với các trường nhập liệu, header (đầu trang), footer (chân trang), section (phần), article (bài viết), văn bản, hình ảnh, âm thanh, video và các hộp với nhiều hình dạng khác nhau. Chúng ta dùng React để tạo các thành phần UI có thể tái sử dụng cho website.

Tóm lại:

- React phát hành tháng 5/2013
- React được tạo bởi Facebook
- React là thư viện JavaScript dùng để xây dựng giao diện người dùng
- React dùng để xây dựng ứng dụng trang đơn (single page application - SPA) - ứng dụng chỉ có một trang HTML.
- React cho phép tạo các thành phần UI có thể tái sử dụng
- Phiên bản React mới nhất là 16.13.1
- [Các phiên bản React](https://reactjs.org/versions/)
- Tài liệu chính thức của React tại [đây](https://reactjs.org/docs/getting-started.html)

### 2. Tại sao dùng React?

React là một trong những thư viện JavaScript phổ biến nhất. Nhiều lập trình viên và công ty đã sử dụng nó trong vài năm qua. Độ phổ biến của React tăng nhanh và có cộng đồng lớn. Làm sao để đo lường độ phổ biến? Một cách là dựa vào số lượng sao, người theo dõi và số lần fork trên GitHub. Hãy so sánh độ phổ biến của [React](https://github.com/facebook/react) và [Vue](https://github.com/vuejs/vue). Hiện tại, độ phổ biến giữa hai thư viện JavaScript này như hình dưới. Bạn có thể xem số lượng người theo dõi, sao và fork của cả React và Vue. Những con số này không phải là thước đo hoàn hảo, nhưng cũng cho thấy phần nào độ phổ biến của hai công nghệ. Nếu phải đề xuất một thư viện JavaScript khác ngoài React, thì đó là Vue.js.

#### So sánh độ phổ biến React vs Vue tháng 10/2020

Kho lưu trữ chính thức của React trên GitHub

![React Popularity October 2020](../images/react_repo_1_oct_2020.png)

Kho lưu trữ chính thức của Vue trên GitHub

![Vue Popularity October 2020](../images/vue_repo_1_oct_2020.png)

#### So sánh độ phổ biến React vs Vue tháng 2/2020

Kho lưu trữ chính thức của React trên GitHub

![React Popularity February 2020](../images/react_popularity.png)

Kho lưu trữ chính thức của Vue trên GitHub

![Vue Popularity February 2020](../images/vue_popularity.png)

Tại sao chúng ta chọn React? Vì những lý do sau:

- nhanh
- mô-đun hóa
- mở rộng tốt
- linh hoạt
- cộng đồng lớn và phổ biến
- mã nguồn mở
- Cơ hội việc làm cao

### 3. JSX

JSX là viết tắt của JavaScript XML. JSX cho phép chúng ta viết các phần tử HTML bằng mã JavaScript. Một phần tử HTML có thẻ mở và thẻ đóng, nội dung và thuộc tính trong thẻ mở. Tuy nhiên, một số phần tử HTML không có nội dung và thẻ đóng - chúng là phần tử tự đóng. Để tạo phần tử HTML trong React, chúng ta không dùng _createElement()_ mà chỉ dùng phần tử JSX. Vì vậy, JSX giúp việc viết và thêm phần tử HTML trong React dễ dàng hơn. JSX sẽ được chuyển đổi thành JavaScript trên trình duyệt bằng trình biên dịch (transpiler) - [babel.js](https://babeljs.io/). Babel là thư viện chuyển đổi JSX thành JavaScript thuần và chuyển đổi JavaScript mới nhất sang phiên bản cũ hơn. Xem mã JSX dưới đây.

```js
// Cú pháp JSX
// không cần dùng dấu nháy với JSX

const jsxElement = <h1>I am a JSX element</h1>
const welcome = <h1>Welcome to 30 Days of React Challenge</h1>
const data = <small>Oct 2, 2020</small>
```

Đoạn mã trên trông giống JavaScript nhưng không hoàn toàn là JavaScript, cũng giống HTML nhưng không hoàn toàn là phần tử HTML. Nó là sự kết hợp giữa JavaScript và phần tử HTML. JSX cho phép chúng ta dùng HTML trong JavaScript. Phần tử HTML trong JSX trên là _h1_ và _small_.

#### Phần tử JSX (JSX Element)

Như bạn thấy ở ví dụ trên, JSX có cú pháp giống JavaScript và HTML. Phần tử JSX có thể là một phần tử HTML đơn hoặc nhiều phần tử HTML được bao bởi một phần tử cha.

Phần tử JSX này chỉ có một phần tử HTML là _h1_.

```js
const jsxElement = <h1>I am a JSX element</h1> // JS với HTML
```

Hãy tạo thêm phần tử JSX bằng cách khai báo biến title và nội dung trong _h2_.

```js
const title = <h2>Getting Started React</h2>
```

Thêm subtitle (phụ đề) và các nội dung khác vào phần tử JSX này bằng cách thêm phần tử HTML. Mỗi phần tử HTML phải được bao bởi một phần tử HTML cha để tạo phần tử JSX hợp lệ. Tên biến title cũng nên đổi thành header vì phần tử JSX này chứa gần như toàn bộ phần header của ứng dụng.

```js
const header = (
  <header>
    <h1>Welcome to 30 Days Of React</h1>
    <h2>Getting Started React</h2>
    <h3>JavaScript Library</h3>
  </header>
)
```

Tiếp tục thêm các phần tử khác. Thêm phần tử HTML để hiển thị tên tác giả và năm.

```js
const header = (
  <header>
    <h1>Welcome to 30 Days Of React</h1>
    <h2>Getting Started React</h2>
    <h3>JavaScript Library</h3>
    <p>Asabeneh Yetayeh</p>
    <small>Oct 2, 2020</small>
  </header>
)
```

Như bạn thấy, phần tử _header_ là phần tử cha cho tất cả phần tử HTML bên trong và JSX phải được bao bởi một phần tử cha. Nếu không có phần tử HTML cha như _header_ thì JSX trên là không hợp lệ.

#### Chú thích phần tử JSX

Chúng ta chú thích mã vì nhiều lý do và cũng nên biết cách chú thích phần tử JSX trong React.

```js
{
  /*
 <header>
    <h1>Welcome to 30 Days Of React</h1>
    <h2>Getting Started React</h2>
    <h3>JavaScript Library</h3>
    <p>Asabeneh Yetayeh</p>
    <small>Oct 2, 2020</small>
  </header>

*/
}
```

#### Render phần tử JSX

Để render phần tử JSX lên tài liệu HTML, trước tiên cần tạo file index HTML. index.html là file HTML duy nhất trong bất kỳ ứng dụng React nào. Đó là lý do tại sao mọi ứng dụng React đều là ứng dụng trang đơn (single page application). Hãy tạo file index.html. Có hai cách bắt đầu với React - dùng CDN hoặc create-react-app. create-react-app tạo sẵn dự án React, vì vậy nhiều người gặp khó khăn khi hiểu cách React hoạt động. Để giúp người mới bắt đầu dễ hiểu, tôi sẽ bắt đầu với CDN. Chúng ta chỉ dùng CDN ở phần này, các phần sau sẽ dùng create-react-app và tôi cũng khuyên bạn nên dùng create-react-app.

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>30 Days Of React Challenge</title>
  </head>

  <body>
    <div class="root"></div>

    <script></script>
  </body>
</html>
```

Như bạn thấy ở index.html trên, có một div với class (lớp) là root và một thẻ script. Thẻ div root là cổng kết nối tất cả các thành phần React với index.html. Trong thẻ script, chúng ta sẽ viết mã JavaScript, nhưng type của script sẽ là babel. Babel sẽ transpile (biên dịch) JSX của React thành JavaScript thuần trên trình duyệt. Hãy thêm babel vào script. Bên trong babel, chúng ta có thể viết JavaScript thuần, JSX và nói chung là mã React.

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>30 Days Of React Challenge</title>
  </head>

  <body>
    <div class="root"></div>
    <script src="https://unpkg.com/@babel/standalone/babel.min.js"></script>
    <script type="text/babel">
      // mã của chúng ta sẽ viết ở đây
    </script>
  </body>
</html>
```

Thư viện babel đã được liên kết vào tài liệu, giờ chúng ta có thể sử dụng nó. Bước tiếp theo là import React và ReactDOM bằng CDN hoặc liên kết. Để liên kết React và ReactDOM, chúng ta thêm cả hai package từ CDN vào body của index.html. Để kiểm tra React đã liên kết với index.html chưa, thử console.log(React). Mở console trình duyệt, bạn sẽ thấy một object (đối tượng). Nếu thấy object chứa các phương thức của React thì bạn đã liên kết thành công React CDN và sẵn sàng dùng React.

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>30 Days Of React Challenge</title>
  </head>

  <body>
    <div class="root"></div>

    <script
      crossorigin
      src="https://unpkg.com/react@16/umd/react.development.js"
    ></script>
    <script
      crossorigin
      src="https://unpkg.com/react-dom@16/umd/react-dom.development.js"
    ></script>
    <script src="https://unpkg.com/@babel/standalone/babel.min.js"></script>
    <script type="text/babel">
      console.log(React)
    </script>
  </body>
</html>
```

Giờ index.html đã có đủ mọi thứ để viết mã React. Hãy lấy phần tử root bằng document.querySelect('.root') và gán vào biến rootElement. Đây là nơi duy nhất chúng ta thao tác trực tiếp với DOM.

Giờ bạn đã biết JSX và phần tử JSX. Hãy render phần tử JSX lên trình duyệt, để làm được điều đó cần thư viện React và ReactDOM. Ngoài React và ReactDOM, cần babel để transpile JSX thành mã JavaScript. Package ReactDOM có phương thức render. Phương thức render nhận hai tham số: một phần tử JSX hoặc một component (thành phần) và tài liệu gốc. Xem mã dưới đây. [Xem trực tiếp trên code pen](https://codepen.io/Asabeneh/full/JjdbjqK).

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>30 Days Of React Challenge</title>
  </head>

  <body>
    <div class="root"></div>

    <script
      crossorigin
      src="https://unpkg.com/react@16/umd/react.development.js"
    ></script>
    <script
      crossorigin
      src="https://unpkg.com/react-dom@16/umd/react-dom.development.js"
    ></script>
    <script src="https://unpkg.com/@babel/standalone/babel.min.js"></script>
    <script type="text/babel">
      // Lấy phần tử root từ tài liệu HTML
      const rootElement = document.querySelector('.root')

      // Phần tử JSX
      const jsxElement = <h1>I am a JSX element</h1>

      // Render phần tử JSX bằng package ReactDOM
      // ReactDOM có phương thức render, nhận hai tham số
      ReactDOM.render(jsxElement, rootElement)
    </script>
  </body>
</html>
```

![Rendering JSX](../images/rendering_jsx.png)

Hãy render thêm nội dung. Để render nhiều nội dung, phần tử JSX phải có nhiều phần tử HTML. Ví dụ, chúng ta có thể tạo header cho website, header có thể có tiêu đề, phụ đề, tác giả hoặc ngày tháng. Lưu ý, chỉ render được một phần tử JSX tại một thời điểm.
[Xem trực tiếp trên code pen](https://codepen.io/Asabeneh/full/QWbGWeY).

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>30 Days Of React Challenge</title>
  </head>

  <body>
    <div class="root"></div>

    <script
      crossorigin
      src="https://unpkg.com/react@16/umd/react.development.js"
    ></script>
    <script
      crossorigin
      src="https://unpkg.com/react-dom@16/umd/react-dom.development.js"
    ></script>
    <script src="https://unpkg.com/@babel/standalone/babel.min.js"></script>
    <script type="text/babel">
      // Lấy phần tử root từ tài liệu HTML
      const rootElement = document.querySelector('.root')

      // Phần tử JSX
      const header = (
        <header>
          <h1>Welcome to 30 Days Of React</h1>
          <h2>Getting Started React</h2>
          <h3>JavaScript Library</h3>
          <p>Asabeneh Yetayeh</p>
          <small>Oct 2, 2020</small>
        </header>
      )

      // Render phần tử JSX bằng package ReactDOM
      // ReactDOM có phương thức render, nhận hai tham số
      ReactDOM.render(header, rootElement)
    </script>
  </body>
</html>
```

![Rendering more content](../images/rendering_more_jsx_content_.png)

Chúng ta đã tạo phần tử JSX cho header của website. Vậy còn phần main và footer thì sao? Tương tự như header, hãy tạo phần tử JSX cho main và footer.

Phần tử JSX cho phần main của website.

```js
// Phần tử JSX
const main = (
  <main>
    <p>Prerequisite to get started react.js:</p>
    <ul>
      <li>HTML</li>
      <li>CSS</li>
      <li>JavaScript</li>
    </ul>
  </main>
)
```

Phần tử JSX cho phần footer của website.

```js
// Phần tử JSX
const footer = (
  <footer>
    <p>Copyright 2020</p>
  </footer>
)
```

Giờ chúng ta có ba phần tử JSX: header, main và footer. Cách tốt nhất để render cả ba là bao chúng trong một phần tử JSX cha hoặc đặt vào một mảng. Để đưa phần tử JSX vào phần tử JSX khác, dùng dấu ngoặc nhọn {}, gọi tên phần tử JSX bên trong.

```js
// Phần tử JSX cho header của website
const header = (
  <header>
    <h1>Welcome to 30 Days Of React</h1>
    <h2>Getting Started React</h2>
    <h3>JavaScript Library</h3>
    <p>Asabeneh Yetayeh</p>
    <small>Oct 2, 2020</small>
  </header>
)

// Phần tử JSX cho main của website
const main = (
  <main>
    <p>Prerequisite to get started react.js:</p>
    <ul>
      <li>HTML</li>
      <li>CSS</li>
      <li>JavaScript</li>
    </ul>
  </main>
)

// Phần tử JSX cho footer của website
const footer = (
  <footer>
    <p>Copyright 2020</p>
  </footer>
)

// Phần tử JSX chứa tất cả, là container (bộ chứa) hoặc cha
const app = (
  <div>
    {header}
    {main}
    {footer}
  </div>
)
```

Giờ hãy ghép tất cả lại và render lên trình duyệt. [Xem trực tiếp trên code pen](https://codepen.io/Asabeneh/full/MWwbYWg).

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>30 Days Of React Challenge</title>
  </head>

  <body>
    <div class="root"></div>

    <script
      crossorigin
      src="https://unpkg.com/react@16/umd/react.development.js"
    ></script>
    <script
      crossorigin
      src="https://unpkg.com/react-dom@16/umd/react-dom.development.js"
    ></script>
    <script src="https://unpkg.com/@babel/standalone/babel.min.js"></script>
    <script type="text/babel">
      // Lấy phần tử root từ tài liệu HTML
      const rootElement = document.querySelector('.root')

      // Phần tử JSX, header
      const header = (
        <header>
          <h1>Welcome to 30 Days Of React</h1>
          <h2>Getting Started React</h2>
          <h3>JavaScript Library</h3>
          <p>Asabeneh Yetayeh</p>
          <small>Oct 2, 2020</small>
        </header>
      )

      // Phần tử JSX, main
      const main = (
        <main>
          <p>Prerequisite to get started react.js:</p>
          <ul>
            <li>HTML</li>
            <li>CSS</li>
            <li>JavaScript</li>
          </ul>
        </main>
      )

      // Phần tử JSX, footer
      const footer = (
        <footer>
          <p>Copyright 2020</p>
        </footer>
      )

      // Phần tử JSX, app, là container (bộ chứa) hoặc cha
      const app = (
        <div>
          {header}
          {main}
          {footer}
        </div>
      )

      // Render phần tử JSX bằng package ReactDOM
      // ReactDOM có phương thức render, nhận hai tham số
      ReactDOM.render(app, rootElement)
      // hoặc
      //  ReactDOM.render([header, main, footer], rootElement)
    </script>
  </body>
</html>
```

![Rendering Multiple JSX Elements](../images/rendering_multiple_jsx_elements.png)

Hãy áp dụng một số kiểu dáng cho các phần tử JSX và xem kết quả.

![Styling JSX Element](../images/styling_jsx_element.png).

Giờ hãy áp dụng kiểu dáng cho phần header [Xem trực tiếp trên code pen](https://codepen.io/Asabeneh/full/ZEGBYBG).

#### Style (kiểu dáng) và className (tên lớp) trong JSX

Đến giờ, chúng ta chưa áp dụng kiểu dáng cho các phần tử JSX. Giờ hãy thêm kiểu dáng cho các phần tử JSX. Inline style (kiểu dáng nội tuyến) trở nên phổ biến sau khi React xuất hiện. Hãy thêm border cho phần tử header JSX.

Để thêm kiểu dáng cho phần tử JSX, dùng inline style hoặc className. Chúng ta truyền object kiểu dáng bằng {}. Mỗi thuộc tính CSS là một key (khóa), mỗi giá trị CSS là value (giá trị) của object. Ví dụ, trong đoạn mã dưới đây, border là key, '2px solid orange' là value, color là key, 'black' là value, fontSize là key, '18px' là value. Các thuộc tính CSS gồm hai từ sẽ chuyển sang dạng camelCase khi dùng làm key trong object CSS của React hoặc JavaScript. [Xem trực tiếp trên code pen](https://codepen.io/Asabeneh/full/ZEGBYbY).

```js
const header = (
  <header
    style={{ border: '2px solid orange', color: 'black', fontSize: '18px' }}
  >
    <h1>Welcome to 30 Days Of React</h1>
    <h2>Getting Started React</h2>
    <h3>JavaScript Library</h3>
    <p>Asabeneh Yetayeh</p>
    <small>Oct 2, 2020</small>
  </header>
)

// hoặc viết như sau

const style = { border: '2px solid orange', color: 'black', fontSize: '18px' }

const header = (
  <header style={style}>
    <h1>Welcome to 30 Days Of React</h1>
    <h2>Getting Started React</h2>
    <h3>JavaScript Library</h3>
    <p>Asabeneh Yetayeh</p>
    <small>Oct 2, 2020</small>
  </header>
)
```

Nên mở console trình duyệt khi phát triển ứng dụng để biết mọi thứ có ổn không.

Tiếp tục áp dụng kiểu dáng cho tất cả phần tử JSX đã tạo: header, main và footer. Chúng ta cũng có thể dùng kiểu dáng nội bộ (internal style) để tạo kiểu cho ứng dụng. Khi dùng kiểu dáng thông thường, để chọn phần tử HTML, chúng ta dùng tên thẻ, id, class (lớp), thuộc tính và các phương pháp khác. Trong cộng đồng React, mọi người thường dùng class (lớp) thay vì id. Trong tài liệu này, tôi chỉ dùng class (lớp) thay vì id.

Trong phần tử JSX, chúng ta viết className (tên lớp) thay vì class vì class là từ khóa dự trữ trong JavaScript. Tương tự, dùng htmlFor thay vì for trong thẻ label. Xem ví dụ dưới đây.

```js
const title = <h1 className='title'>Getting Started React</h1>
const inputField = (
  <div>
    <label htmlFor='firstname'>First Name</label>
    <input type='text' id='firstname' placeholder='First Name' />
  </div>
)
```

id dùng trong phần tử input không phải để tạo kiểu dáng, mà để liên kết label với trường nhập liệu.

Nếu dùng class thay vì className hoặc for thay vì htmlFor, bạn sẽ thấy cảnh báo như sau.

![Class Name warning](../images/className_warning.png)

Giờ bạn đã biết cách dùng inline style và className. Hãy tạo kiểu cho tất cả phần tử JSX.

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>30 Days Of React Challenge</title>
  </head>

  <body>
    <div class="root"></div>

    <script
      crossorigin
      src="https://unpkg.com/react@16/umd/react.development.js"
    ></script>
    <script
      crossorigin
      src="https://unpkg.com/react-dom@16/umd/react-dom.development.js"
    ></script>
    <script src="https://unpkg.com/@babel/standalone/babel.min.js"></script>
    <script type="text/babel">
      // Lấy phần tử root từ tài liệu HTML
      const rootElement = document.querySelector('.root')

      // kiểu dáng
      const headerStyles = {
        backgroundColor: '#61DBFB',
        fontFamily: 'Helvetica Neue',
        padding: 25,
        lineHeight: 1.5,
      }

      // Phần tử JSX, header
      const header = (
        <header style={headerStyles}>
          <div className='header-wrapper'>
            <h1>Welcome to 30 Days Of React</h1>
            <h2>Getting Started React</h2>
            <h3>JavaScript Library</h3>
            <p>Asabeneh Yetayeh</p>
            <small>Oct 2, 2020</small>
          </div>
        </header>
      )

      // Phần tử JSX, main
      const mainStyles = {
        backgroundColor: '#F3F0F5',
      }
      const main = (
        <main style={mainStyles}>
          <p>Prerequisite to get started react.js:</p>
          <ul>
            <li>HTML</li>
            <li>CSS</li>
            <li>JavaScript</li>
          </ul>
        </main>
      )

      const footerStyles = {
        backgroundColor: '#61DBFB',
      }
      // Phần tử JSX, footer
      const footer = (
        <footer style={footerStyles}>
          <p>Copyright 2020</p>
        </footer>
      )

      // Phần tử JSX, app
      const app = (
        <div className='app'>
          {header}
          {main}
          {footer}
        </div>
      )

      // Render phần tử JSX bằng package ReactDOM
      ReactDOM.render(app, rootElement)
    </script>
  </body>
</html>
```

![Styling all JSX elements](../images/styling_all_jsx_elements.png)

Thay vì dùng object kiểu dáng, dùng phương pháp kiểu dáng thông thường sẽ dễ hơn. Giờ hãy dùng kiểu dáng nội bộ để tạo kiểu cho tất cả JSX. Cũng có thể dùng kiểu dáng bên ngoài. [Xem trực tiếp trên code pen](https://codepen.io/Asabeneh/full/QWbGwge)

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <link
      href="https://fonts.googleapis.com/css?family=Montserrat:300,400,500|Roboto:300,400,500&display=swap"
      rel="stylesheet"
    />

    <title>30 Days Of React Challenge</title>
    <style>
      /* == Kiểu dáng chung === */
      * {
        box-sizing: border-box;
        padding: 0;
        margin: 0;
      }

      html,
      body {
        height: 100%;
        line-height: 1.5;
        font-family: 'Montserrat';
        font-weight: 300;
        color: black;
      }

      .root {
        min-height: 100%;
        position: relative;
      }

      .header-wrapper,
      .main-wrapper,
      .footer-wrapper {
        width: 85%;
        margin: auto;
      }

      .header-wrapper,
      .main-wrapper {
        padding: 10px;
        margin: 2px auto;
      }

      h1 {
        font-size: 70px;
        font-weight: 300;
      }

      h2,
      h3 {
        font-weight: 300;
      }

      header {
        background-color: #61dbfb;
        padding: 10px;
      }

      main {
        padding: 10px;
        padding-bottom: 60px;
        /* Chiều cao của footer */
      }

      ul {
        margin-left: 15px;
      }

      ul li {
        list-style: none;
      }

      footer {
        position: absolute;
        bottom: 0;
        width: 100%;
        height: 60px;
        /* Chiều cao của footer */
        background: #6cf;
      }

      .footer-wrapper {
        font-weight: 400;
        text-align: center;
        line-height: 60px;
      }
    </style>
  </head>

  <body>
    <div class="root"></div>

    <script
      crossorigin
      src="https://unpkg.com/react@16/umd/react.development.js"
    ></script>
    <script
      crossorigin
      src="https://unpkg.com/react-dom@16/umd/react-dom.development.js"
    ></script>
    <script src="https://unpkg.com/@babel/standalone/babel.min.js"></script>
    <script type="text/babel">
      // Lấy phần tử root từ tài liệu HTML
      const rootElement = document.querySelector('.root')

      // Phần tử JSX, header
      const header = (
        <header>
          <div className='header-wrapper'>
            <h1>Welcome to 30 Days Of React</h1>
            <h2>Getting Started React</h2>
            <h3>JavaScript Library</h3>
            <p>Instructor: Asabeneh Yetayeh</p>
            <small>Date: Oct 1, 2020</small>
          </div>
        </header>
      )

      // Phần tử JSX, main
      const main = (
        <main>
          <div className='main-wrapper'>
            <p>
              Prerequisite to get started{' '}
              <strong>
                <em>react.js</em>
              </strong>
              :
            </p>
            <ul>
              <li>HTML</li>
              <li>CSS</li>
              <li> JavaScript</li>
            </ul>
          </div>
        </main>
      )

      // Phần tử JSX, footer
      const footer = (
        <footer>
          <div className='footer-wrapper'>
                <p>Bản quyền 2020</p>
                </div>
              </footer>
              
              )

              // Phần tử JSX, app
              const app = (
              <div className='app'>
                {header}
                {main}
                {footer}
              </div>
              )

              // Chúng ta render phần tử JSX bằng package ReactDOM
              ReactDOM.render(app, rootElement)
            </script>
            </body>
          </html>
          ```

          ![Kiểu dáng nội bộ](../images/internal_style.png)

          #### Truyền dữ liệu vào phần tử JSX

          Đến giờ, chúng ta đã dùng dữ liệu tĩnh trong các phần tử JSX, nhưng chúng ta cũng có thể truyền các kiểu dữ liệu khác nhau như dữ liệu động. Dữ liệu động có thể là chuỗi (string), số (number), boolean, mảng (array) hoặc đối tượng (object). Hãy xem từng kiểu dữ liệu từng bước. Để truyền dữ liệu vào JSX, chúng ta dùng dấu ngoặc nhọn {}.

          ```js
          const welcome = 'Welcome to 30 Days Of React'
          const title = 'Getting Started React'
          const subtitle = 'JavaScript Library'
          const authorFirstName = 'Asabeneh'
          const authorLastName = 'Yetayeh'
          const date = 'Oct 1, 2020'

          // Phần tử JSX, header
          const header = (
            <header>
            <div className='header-wrapper'>
              <h1>{welcome}</h1>
              <h2>{title}</h2>
              <h3>{subtitle}</h3>
              <p>
              Instructor: {authorFirstName} {authorLastName}
              </p>
              <small>Date: {date}</small>
            </div>
            </header>
          )
          ```

          Tương tự như phần tử JSX header, chúng ta cũng có thể truyền dữ liệu vào phần tử JSX main và footer.

          ##### Truyền chuỗi vào phần tử JSX

          Ở phần này, chúng ta chỉ truyền chuỗi

          ```js
          const welcome = 'Welcome to 30 Days Of React'
          const title = 'Getting Started React'
          const subtitle = 'JavaScript Library'
          const firstName = 'Asabeneh'
          const lastName = 'Yetayeh'
          const date = 'Oct 2, 2020'

          // Phần tử JSX, header
          const header = (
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
          ```

          ##### Truyền số vào phần tử JSX

          ```js
          const numOne = 3
          const numTwo = 2

          const result = (
            <p>
            {numOne} + {numTwo} = {numOne + numTwo}
            </p>
          )

          const yearBorn = 1820
          const currentYear = new Date().getFullYear()
          const age = currentYear - yearBorn
          const personAge = <p> {age}</p>
          ```

          Như bạn thấy ở ví dụ trên, chúng ta có thể thực hiện các phép toán số học và toán tử ba ngôi.

          ##### Truyền mảng vào phần tử JSX

          Để lấy ví dụ về mảng, hãy chuyển HTML, CSS, JavaScript thành một mảng và truyền vào phần tử JSX main bên dưới. Chúng ta sẽ tìm hiểu kỹ hơn ở phần render danh sách.

          ```js
          const techs = ['HTML', 'CSS', 'JavaScript']

          // Phần tử JSX, main
          const main = (
            <main>
            <div className='main-wrapper'>
              <p>
              Prerequisite to get started{' '}
              <strong>
                <em>react.js</em>
              </strong>
              :
              </p>
              <ul>{techs}</ul>
            </div>
            </main>
          )
          ```

          ##### Truyền object (đối tượng) vào phần tử JSX

          Chúng ta có thể truyền chuỗi, số, boolean, mảng vào JSX nhưng không thể truyền trực tiếp object (đối tượng). Chúng ta cần lấy giá trị của object hoặc destructure nội dung object trước khi truyền vào phần tử JSX. Ví dụ, hãy viết firstName và lastName trong một object và lấy ra để dùng trong JSX.

          Giờ, hãy ghép tất cả lại. Trong ví dụ dưới đây, dữ liệu được truyền động vào JSX. [Xem trực tiếp trên code pen](https://codepen.io/Asabeneh/full/YzXWgpZ)

          ```html
          <!DOCTYPE html>
          <html lang="en">
            <head>
            <meta charset="UTF-8" />
            <meta name="viewport" content="width=device-width, initial-scale=1.0" />
            <link
              href="https://fonts.googleapis.com/css?family=Montserrat:300,400,500|Roboto:300,400,500&display=swap"
              rel="stylesheet"
            />

            <title>30 Days Of React Challenge</title>
            <style>
              /* == Kiểu dáng chung === */
              * {
              box-sizing: border-box;
              padding: 0;
              margin: 0;
              }

              html,
              body {
              height: 100%;
              line-height: 1.5;
              font-family: 'Montserrat';
              font-weight: 300;
              color: black;
              }

              .root {
              min-height: 100%;
              position: relative;
              }

              .header-wrapper,
              .main-wrapper,
              .footer-wrapper {
              width: 85%;
              margin: auto;
              }

              .header-wrapper,
              .main-wrapper {
              padding: 10px;
              margin: 2px auto;
              }

              h1 {
              font-size: 70px;
              font-weight: 300;
              }

              h2,
              h3 {
              font-weight: 300;
              }

              header {
              background-color: #61dbfb;
              padding: 10px;
              }

              main {
              padding: 10px 10px 60px;
              /* Chiều cao của footer */
              }

              ul {
              margin-left: 15px;
              }

              ul li {
              list-style: none;
              }

              footer {
              position: absolute;
              bottom: 0;
              width: 100%;
              height: 60px;
              /* Chiều cao của footer */
              background: #6cf;
              }

              .footer-wrapper {
              font-weight: 400;
              text-align: center;
              line-height: 60px;
              }
            </style>
            </head>

            <body>
            <div class="root"></div>

            <script
              crossorigin
              src="https://unpkg.com/react@16/umd/react.development.js"
            ></script>
            <script
              crossorigin
              src="https://unpkg.com/react-dom@16/umd/react-dom.development.js"
            ></script>
            <script src="https://unpkg.com/@babel/standalone/babel.min.js"></script>
            <script type="text/babel">
              // Lấy phần tử root từ tài liệu HTML
              const rootElement = document.querySelector('.root')
              // Phần tử JSX, header
              const welcome = 'Welcome to 30 Days Of React'
              const title = 'Getting Started React'
              const subtitle = 'JavaScript Library'
              const author = {
              firstName: 'Asabeneh',
              lastName: 'Yetayeh',
              }
              const date = 'Oct 2, 2020'

              // Phần tử JSX, header
              const header = (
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
              const currentYear = new Date().getFullYear()
              const age = currentYear - yearBorn
              const personAge = (
              <p>
                {' '}
                {author.firstName} {author.lastName} is {age} years old
              </p>
              )

              // Phần tử JSX, main
              const techs = ['HTML', 'CSS', 'JavaScript']

              // Phần tử JSX, main
              const main = (
              <main>
                <div className='main-wrapper'>
                <p>
                  Prerequisite to get started{' '}
                  <strong>
                  <em>react.js</em>
                  </strong>
                  :
                </p>
                <ul>{techs}</ul>
                {result}
                {personAge}
                </div>
              </main>
              )

              const copyRight = 'Copyright 2020'

              // Phần tử JSX, footer
              const footer = (
              <footer>
                <div className='footer-wrapper'>
                <p>{copyRight}</p>
                </div>
              </footer>
              )

              // Phần tử JSX, app
              const app = (
              <div className='app'>
                {header}
                {main}
                {footer}
              </div>
              )

              // Chúng ta render phần tử JSX bằng package ReactDOM
              ReactDOM.render(app, rootElement)
            </script>
            </body>
          </html>
          ```

          ![Dữ liệu động](../images/dynamic_data.png)

          Như bạn thấy, danh sách đều nằm trên một dòng. Vì vậy, chúng ta nên định dạng danh sách trước khi truyền vào JSX. Để định dạng danh sách, chúng ta cần sửa mảng trước khi truyền vào JSX. Chúng ta có thể sửa mảng bằng cách dùng _map_. Là một lập trình viên React, bạn nên hiểu rõ về lập trình hàm (functional programming) như map, filter, reduce, find, some, every. Nếu chưa hiểu rõ về lập trình hàm, hãy xem lại ngày 1.

          ```js
          const techs = ['HTML', 'CSS', 'JavaScript']
          const techsFormatted = techs.map((tech) => <li>{tech}</li>)
          ```

          Trong ví dụ mã dưới đây, danh sách đã chứa các phần tử li và được định dạng đúng.

          ```html
          <!DOCTYPE html>
          <html lang="en">
            <head>
            <meta charset="UTF-8" />
            <meta name="viewport" content="width=device-width, initial-scale=1.0" />
            <link
              href="https://fonts.googleapis.com/css?family=Montserrat:300,400,500|Roboto:300,400,500&display=swap"
              rel="stylesheet"
            />

            <title>30 Days Of React Challenge</title>
            <style>
              /* == Kiểu dáng chung === */
              * {
              box-sizing: border-box;
              padding: 0;
              margin: 0;
              }

              html,
              body {
              height: 100%;
              line-height: 1.5;
              font-family: 'Montserrat';
              font-weight: 300;
              color: black;
              }

              .root {
              min-height: 100%;
              position: relative;
              }

              .header-wrapper,
              .main-wrapper,
              .footer-wrapper {
              width: 85%;
              margin: auto;
              }

              .header-wrapper,
              .main-wrapper {
              padding: 10px;
              margin: 2px auto;
              }

              h1 {
              font-size: 70px;
              font-weight: 300;
              }

              h2,
              h3 {
              font-weight: 300;
              }

              header {
              background-color: #61dbfb;
              padding: 10px;
              }

              main {
              padding: 10px 10px 60px;
              /* Chiều cao của footer */
              }

              ul {
              margin-left: 15px;
              }

              ul li {
              list-style: none;
              }

              footer {
              position: absolute;
              bottom: 0;
              width: 100%;
              height: 60px;
              /* Chiều cao của footer */
              background: #6cf;
              }

              .footer-wrapper {
              font-weight: 400;
              text-align: center;
              line-height: 60px;
              }
            </style>
            </head>

            <body>
            <div class="root"></div>

            <script
              crossorigin
              src="https://unpkg.com/react@16/umd/react.development.js"
            ></script>
            <script
              crossorigin
              src="https://unpkg.com/react-dom@16/umd/react-dom.development.js"
            ></script>
            <script src="https://unpkg.com/@babel/standalone/babel.min.js"></script>
            <script type="text/babel">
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
              const header = (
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
              const currentYear = new Date().getFullYear()
              const age = currentYear - yearBorn
              const personAge = (
              <p>
                {' '}
                {author.firstName} {author.lastName} is {age} years old
              </p>
              )

              // Phần tử JSX, main
              const techs = ['HTML', 'CSS', 'JavaScript']
              const techsFormatted = techs.map((tech) => <li>{tech}</li>)

              // Phần tử JSX, main
              const main = (
              <main>
                <div className='main-wrapper'>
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
              </main>
              )

              const copyRight = 'Copyright 2020'

              // Phần tử JSX, footer
              const footer = (
              <footer>
                <div className='footer-wrapper'>
                <p>{copyRight}</p>
                </div>
              </footer>
              )

              // Phần tử JSX, app
              const app = (
              <div className='app'>
                {header}
                {main}
                {footer}
              </div>
              )

              // Chúng ta render phần tử JSX bằng package ReactDOM
              ReactDOM.render(app, rootElement)
            </script>
            </body>
          </html>
          ```

          Render danh sách

          ![List Id](../images/map_list_id.png)
          Như bạn thấy ở trên, danh sách đã được định dạng đúng, nhưng có cảnh báo trên console, nói rằng mỗi phần tử con của danh sách nên có một key (khóa) duy nhất. Trong mảng, chúng ta không có id, nhưng thông thường sẽ truyền id làm giá trị duy nhất nếu dữ liệu có id. Giờ hãy truyền mỗi phần tử với một key duy nhất để loại bỏ cảnh báo.

          ```html
          <!DOCTYPE html>
          <html lang="en">
            <head>
            <meta charset="UTF-8" />
            <meta name="viewport" content="width=device-width, initial-scale=1.0" />
            <link
              href="https://fonts.googleapis.com/css?family=Montserrat:300,400,500|Roboto:300,400,500&display=swap"
              rel="stylesheet"
            />

            <title>30 Days Of React Challenge</title>
            <style>
              /* == Kiểu dáng chung === */
              * {
              box-sizing: border-box;
              padding: 0;
              margin: 0;
              }

              html,
              body {
              height: 100%;
              line-height: 1.5;
              font-family: 'Montserrat';
              font-weight: 300;
              color: black;
              }

              .root {
              min-height: 100%;
              position: relative;
              }

              .header-wrapper,
              .main-wrapper,
              .footer-wrapper {
              width: 85%;
              margin: auto;
              }

              .header-wrapper,
              .main-wrapper {
              padding: 10px;
              margin: 2px auto;
              }

              h1 {
              font-size: 70px;
              font-weight: 300;
              }

              h2,
              h3 {
              font-weight: 300;
              }

              header {
              background-color: #61dbfb;
              padding: 10px;
              }

              main {
              padding: 10px;
              padding-bottom: 60px;
              /* Chiều cao của footer */
              }

              ul {
              margin-left: 15px;
              }

              ul li {
              list-style: none;
              }

              footer {
              position: absolute;
              bottom: 0;
              width: 100%;
              height: 60px;
              /* Chiều cao của footer */
              background: #6cf;
              }

              .footer-wrapper {
              font-weight: 400;
              text-align: center;
              line-height: 60px;
              }
            </style>
            </head>

            <body>
            <div class="root"></div>

            <script
              crossorigin
              src="https://unpkg.com/react@16/umd/react.development.js"
            ></script>
            <script
              crossorigin
              src="https://unpkg.com/react-dom@16/umd/react-dom.development.js"
            ></script>
            <script src="https://unpkg.com/@babel/standalone/babel.min.js"></script>
            <script type="text/babel">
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
              const header = (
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

              // Phần tử JSX, main
              const techs = ['HTML', 'CSS', 'JavaScript']
              const techsFormatted = techs.map((tech) => <li key={tech}>{tech}</li>)

              // Phần tử JSX, main
              const main = (
              <main>
                <div className='main-wrapper'>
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
              </main>
              )

              const copyRight = 'Copyright 2020'

              // Phần tử JSX, footer
              const footer = (
              <footer>
                <div className='footer-wrapper'>
                <p>{copyRight}</p>
                </div>
              </footer>
              )

              // Phần tử JSX, app
              const app = (
              <div className='app'>
                {header}
                {main}
                {footer}
              </div>
              )

              // Chúng ta render phần tử JSX bằng package ReactDOM
              ReactDOM.render(app, rootElement)
            </script>
            </body>
          </html>
          ```

          ![Loại bỏ cảnh báo id duy nhất](../images/removing_unique_id_warning.png)

          Giờ bạn đã hiểu rõ cách tạo phần tử JSX và cách truyền dữ liệu vào JSX. Ở phần tiếp theo, chúng ta sẽ nói về cách dùng create-react-app và component (thành phần). Component mạnh mẽ và hữu ích hơn JSX.

          🌕 Bạn thật tuyệt vời. Bạn vừa hoàn thành thử thách ngày 2 và đã tiến thêm hai bước trên con đường chinh phục React. Giờ hãy làm một số bài tập để rèn luyện trí não và kỹ năng.

          ### Bài tập

          #### Bài tập: React là gì?

          1. React là gì?
          2. Thư viện (library) là gì?
          3. Ứng dụng trang đơn (single page application) là gì?
          4. Component (thành phần) là gì?
          5. Phiên bản React mới nhất là gì?
          6. DOM là gì?
          7. React Virtual DOM là gì?
          8. Một ứng dụng web hoặc website gồm những gì?

          #### Bài tập: Tại sao dùng React?

          1. Tại sao bạn chọn dùng React?
          2. Bạn dùng tiêu chí nào để đo lường độ phổ biến?
          3. React hay Vue phổ biến hơn?

          #### Bài tập: JSX

          1. Phần tử HTML là gì?
          2. Cách viết phần tử HTML tự đóng?
          3. Thuộc tính HTML là gì? Viết một số thuộc tính
          4. JSX là gì?
          5. Babel là gì?
          6. Transpiler là gì?

          #### Bài tập: Phần tử JSX

          1. Phần tử JSX là gì?
          2. Viết tên bạn trong một phần tử JSX và lưu vào biến name
          3. Viết một phần tử JSX hiển thị họ tên, quốc gia, chức danh, giới tính, email, số điện thoại của bạn. Dùng h1 cho tên và p cho các thông tin còn lại, lưu vào biến user
          4. Viết một phần tử JSX cho footer

          #### Bài tập: Inline Style (kiểu dáng nội tuyến)

          1. Tạo một object kiểu dáng cho phần tử JSX main
          2. Tạo một object kiểu dáng cho phần tử JSX footer và app
          3. Thêm nhiều kiểu dáng cho các phần tử JSX

          #### Bài tập: Internal Styles (kiểu dáng nội bộ)

          1. Áp dụng các kiểu dáng khác nhau cho các phần tử JSX của bạn

          #### Bài tập: Truyền dữ liệu vào JSX

          1. Thực hành tạo phần tử JSX và truyền dữ liệu động (chuỗi, số, boolean, mảng, object)

          🎉 XIN CHÚC MỪNG ! 🎉

          [<< Ngày 1](../01_Day_JavaScript_Refresher/01_javascript_refresher.md) | [Ngày 3 >>](../03_Day_Setting_Up/03_setting_up.md)

