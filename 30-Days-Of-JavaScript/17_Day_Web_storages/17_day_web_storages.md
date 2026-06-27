<div align="center">
  <h1> 30 Days Of JavaScript: Web Storages (Lưu trữ Web)</h1>
  <a class="header-badge" target="_blank" href="https://www.linkedin.com/in/asabeneh/">
  <img src="https://img.shields.io/badge/style--5eba00.svg?label=LinkedIn&logo=linkedin&style=social">
  </a>
  <a class="header-badge" target="_blank" href="https://twitter.com/Asabeneh">
  <img alt="Twitter Follow" src="https://img.shields.io/twitter/follow/asabeneh?style=social">
  </a>

<sub>Tác giả:
<a href="https://www.linkedin.com/in/asabeneh/" target="_blank">Asabeneh Yetayeh</a><br>
<small> Tháng 1, 2020</small>
</sub>

</div>

[<< Ngày 16](../16_Day_JSON/16_day_json.md) | [Ngày 18 >>](../18_Day_Promises/18_day_promises.md)

![Thirty Days Of JavaScript](../images/banners/day_1_17.png)

- [Ngày 17](#ngày-17)
  - [HTML5 Web Storage (Lưu trữ Web HTML5)](#html5-web-storage)
    - [sessionStorage (lưu trữ phiên)](#sessionstorage)
    - [localStorage (lưu trữ cục bộ)](#localstorage)
    - [Ứng dụng của Web Storages](#use-case-of-web-storages)
  - [Đối tượng HTML5 Web Storage](#html5-web-storage-objects)
    - [Thiết lập item vào localStorage](#setting-item-to-the-localstorage)
    - [Lấy item từ localStorage](#getting-item-from-localstorage)
    - [Xóa localStorage](#clearing-the-localstorage)
  - [Bài tập](#exercises)
    - [Bài tập: Cấp độ 1](#exercises-level-1)
    - [Bài tập: Cấp độ 2](#exercises-level-2)
    - [Bài tập: Cấp độ 3](#exercises-level-3)

# Ngày 17

## HTML5 Web Storage (Lưu trữ Web HTML5)

Web Storage (sessionStorage và localStorage) là một API mới của HTML5 mang lại nhiều lợi ích quan trọng so với cookie truyền thống. Trước HTML5, dữ liệu ứng dụng phải được lưu trong cookie và gửi kèm trong mỗi yêu cầu đến máy chủ. Web Storage an toàn hơn, cho phép lưu trữ lượng dữ liệu lớn trên máy khách mà không ảnh hưởng đến hiệu suất website. Giới hạn lưu trữ của cookie trên nhiều trình duyệt là khoảng 4 KB mỗi cookie. Web Storages có thể lưu trữ dữ liệu lớn hơn nhiều (ít nhất 5MB) và không bao giờ được truyền đến máy chủ. Tất cả các trang từ cùng một nguồn (origin) có thể lưu trữ và truy cập cùng một dữ liệu.

Dữ liệu được lưu trữ có thể truy cập bằng JavaScript, cho phép bạn tận dụng lập trình phía client để làm nhiều việc mà trước đây phải dùng lập trình phía server và cơ sở dữ liệu quan hệ. Có hai đối tượng Web Storage:

- sessionStorage (lưu trữ phiên)
- localStorage (lưu trữ cục bộ)

localStorage tương tự như sessionStorage, ngoại trừ việc dữ liệu lưu trong localStorage không có thời gian hết hạn, còn dữ liệu trong sessionStorage sẽ bị xóa khi phiên trang kết thúc — tức là khi trang bị đóng.

Lưu ý rằng dữ liệu lưu trong localStorage hoặc sessionStorage đều phụ thuộc vào giao thức của trang.

Các key (khóa) và value (giá trị) luôn là kiểu chuỗi (string) (lưu ý, giống như với object (đối tượng), key kiểu số sẽ tự động chuyển thành chuỗi).

![web_storage](../images/web_storage.png)

### sessionStorage (lưu trữ phiên)

sessionStorage chỉ khả dụng trong phiên tab hoặc cửa sổ trình duyệt. Nó được thiết kế để lưu dữ liệu trong một phiên trang web duy nhất. Nghĩa là nếu cửa sổ bị đóng thì dữ liệu phiên sẽ bị xóa. Vì sessionStorage và localStorage có các phương thức tương tự nhau, chúng ta sẽ tập trung vào localStorage.

### localStorage (lưu trữ cục bộ)

HTML5 localStorage là phần của API lưu trữ web dùng để lưu dữ liệu trên trình duyệt mà không có thời gian hết hạn. Dữ liệu sẽ vẫn tồn tại trên trình duyệt ngay cả khi trình duyệt bị đóng. localStorage được giữ lại giữa các phiên trình duyệt. Điều này có nghĩa là dữ liệu vẫn còn khi trình duyệt đóng và mở lại, và cũng có thể truy cập ngay giữa các tab và cửa sổ.

Dữ liệu Web Storage, trong cả hai trường hợp, không thể truy cập giữa các trình duyệt khác nhau. Ví dụ, đối tượng lưu trữ tạo trong Firefox không thể truy cập trong Internet Explorer, giống như cookie. Có năm phương thức để làm việc với localStorage:
_setItem(), getItem(), removeItem(), clear(), key()_

### Ứng dụng của Web Storages

Một số ứng dụng của Web Storages:

- lưu dữ liệu tạm thời
- lưu sản phẩm mà người dùng thêm vào giỏ hàng
- dữ liệu có thể truy cập giữa các lần yêu cầu trang, nhiều tab trình duyệt, và giữa các phiên trình duyệt bằng localStorage
- có thể sử dụng hoàn toàn offline bằng localStorage
- Web Storage có thể giúp tăng hiệu suất khi lưu một số dữ liệu tĩnh trên client để giảm số lần yêu cầu tiếp theo. Ngay cả hình ảnh cũng có thể lưu dưới dạng chuỗi bằng mã hóa Base64.
- có thể dùng cho phương thức xác thực người dùng

Với các ví dụ trên, sử dụng localStorage là hợp lý. Bạn có thể thắc mắc khi nào nên dùng sessionStorage.

Trong trường hợp bạn muốn xóa dữ liệu ngay khi cửa sổ bị đóng. Hoặc, nếu bạn không muốn ứng dụng can thiệp vào cùng ứng dụng đang mở ở cửa sổ khác. Những trường hợp này nên dùng sessionStorage.

Bây giờ, hãy xem cách sử dụng các API Web Storage này.

## Đối tượng HTML5 Web Storage

HTML web storage cung cấp hai đối tượng để lưu dữ liệu trên client:

- window.localStorage - lưu dữ liệu không có thời gian hết hạn
- window.sessionStorage - lưu dữ liệu cho một phiên (dữ liệu bị mất khi tab trình duyệt bị đóng) Hầu hết các trình duyệt hiện đại đều hỗ trợ Web Storage, tuy nhiên nên kiểm tra hỗ trợ localStorage và sessionStorage. Hãy xem các phương thức có sẵn cho các đối tượng Web Storage.

Các đối tượng Web Storage:

- _localStorage_ - hiển thị đối tượng localStorage
- _localStorage.clear()_ - xóa toàn bộ dữ liệu trong localStorage
- _localStorage.setItem()_ - lưu dữ liệu vào localStorage. Nhận tham số key (khóa) và value (giá trị).
- _localStorage.getItem()_ - hiển thị dữ liệu đã lưu trong localStorage. Nhận tham số key.
- _localStorage.removeItem()_ - xóa item đã lưu khỏi localStorage. Nhận tham số key.
- _localStorage.key()_ - hiển thị dữ liệu đã lưu trong localStorage. Nhận tham số index (chỉ số).

![local_storage](../images/local_storage.png)

### Thiết lập item vào localStorage

Khi lưu dữ liệu vào localStorage, nó sẽ được lưu dưới dạng chuỗi. Nếu lưu mảng hoặc object (đối tượng), bạn cần chuyển nó thành chuỗi (stringify) trước để giữ định dạng, nếu không sẽ mất cấu trúc mảng hoặc object gốc.

Chúng ta lưu dữ liệu vào localStorage bằng phương thức _localStorage.setItem_.

```js
// cú pháp
localStorage.setItem('key', 'value')
```

- Lưu chuỗi vào localStorage

```js
localStorage.setItem('firstName', 'Asabeneh') // vì giá trị là chuỗi nên không cần stringify
console.log(localStorage)
```

```sh
Storage {firstName: 'Asabeneh', length: 1}
```

- Lưu số vào localStorage

```js
localStorage.setItem('age', 200)
console.log(localStorage)
```

```sh
 Storage {age: '200', firstName: 'Asabeneh', length: 2}
```

- Lưu mảng vào localStorage. Nếu lưu mảng, object hoặc mảng object, cần stringify trước. Xem ví dụ dưới đây.

```js
const skills = ['HTML', 'CSS', 'JS', 'React']
// Mảng skills cần stringify trước để giữ định dạng.
const skillsJSON = JSON.stringify(skills, undefined, 4)
localStorage.setItem('skills', skillsJSON)
console.log(localStorage)
```

```sh
Storage {age: '200', firstName: 'Asabeneh', skills: 'HTML,CSS,JS,React', length: 3}
```

```js
let skills = [
  { tech: 'HTML', level: 10 },
  { tech: 'CSS', level: 9 },
  { tech: 'JS', level: 8 },
  { tech: 'React', level: 9 },
  { tech: 'Redux', level: 10 },
  { tech: 'Node', level: 8 },
  { tech: 'MongoDB', level: 8 }
]

let skillJSON = JSON.stringify(skills)
localStorage.setItem('skills', skillJSON)
```

- Lưu object vào localStorage. Trước khi lưu object vào localStorage, cần stringify object.

```js
const user = {
  firstName: 'Asabeneh',
  age: 250,
  skills: ['HTML', 'CSS', 'JS', 'React']
}

const userText = JSON.stringify(user, undefined, 4)
localStorage.setItem('user', userText)
```

### Lấy item từ localStorage

Chúng ta lấy dữ liệu từ localStorage bằng phương thức _localStorage.getItem()_.

```js
// cú pháp
localStorage.getItem('key')
```

```js
let firstName = localStorage.getItem('firstName')
let age = localStorage.getItem('age')
let skills = localStorage.getItem('skills')
console.log(firstName, age, skills)
```

```sh
 'Asabeneh', '200', '['HTML','CSS','JS','React']'
```

Như bạn thấy, skills đang ở dạng chuỗi. Hãy dùng JSON.parse() để chuyển về mảng bình thường.

```js
let skills = localStorage.getItem('skills')
let skillsObj = JSON.parse(skills, undefined, 4)
console.log(skillsObj)
```

```sh
['HTML','CSS','JS','React']
```

### Xóa localStorage

Phương thức clear sẽ xóa toàn bộ dữ liệu đã lưu trong localStorage

```js
localStorage.clear()
```

🌕 Bạn rất quyết tâm. Bây giờ, bạn đã biết về Web Storages và cách lưu dữ liệu nhỏ trên trình duyệt client. Bạn đã đi được 17 bước trên con đường chinh phục. Hãy làm một số bài tập để rèn luyện trí não và kỹ năng nhé.

## Bài tập

### Bài tập: Cấp độ 1

1. Lưu tên, họ, tuổi, quốc gia, thành phố của bạn vào localStorage trên trình duyệt.

### Bài tập: Cấp độ 2

1. Tạo một object student (đối tượng sinh viên). Đối tượng này có các key: first name, last name, age, skills, country, enrolled và giá trị tương ứng. Lưu đối tượng student vào localStorage trên trình duyệt.

### Bài tập: Cấp độ 3

1. Tạo một object tên là personAccount (tài khoản cá nhân). Nó có các thuộc tính firstname, lastname, incomes, expenses và các phương thức totalIncome, totalExpense, accountInfo, addIncome, addExpense và accountBalance. Incomes là tập hợp các khoản thu nhập và mô tả, expenses cũng là tập hợp các khoản chi tiêu và mô tả.

🎉 XIN CHÚC MỪNG ! 🎉

[<< Ngày 16](../16_Day_JSON/16_day_json.md) | [Ngày 18 >>](../18_Day_Promises/18_day_promises.md)





