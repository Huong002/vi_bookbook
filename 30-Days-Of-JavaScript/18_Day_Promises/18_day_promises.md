<div align="center">
  <h1> 30 Ngày JavaScript: Promises</h1>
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

[<< Ngày 17](../17_Day_Web_storages/17_day_web_storages.md) | [Ngày 19>>](../19_Day_Closures/19_day_closures.md)

![Thirty Days Of JavaScript](../images/banners/day_1_18.png)

- [Ngày 18](#ngày-18)
  - [Promise](#promise)
  - [Callbacks](#callbacks)
    - [Promise constructor](#promise-constructor)
  - [Fetch API](#fetch-api)
  - [Async và Await](#async-và-await)
  - [Bài tập](#bài-tập)
    - [Bài tập: Level 1](#bài-tập-level-1)
    - [Bài tập: Level 2](#bài-tập-level-2)
    - [Bài tập: Level 3](#bài-tập-level-3)

# Ngày 18

## Promise

Chúng ta thường hứa hoặc nhận lời hứa sẽ làm một việc gì đó vào một thời điểm nào đó. Nếu giữ lời hứa, chúng ta làm người khác vui, còn nếu không giữ lời thì có thể gây ra sự không hài lòng. Promise trong JavaScript cũng có điểm tương đồng với ví dụ trên.

Promise là một cách để xử lý các thao tác bất đồng bộ trong JavaScript. Nó cho phép xử lý giá trị thành công cuối cùng hoặc lý do thất bại của một hành động bất đồng bộ. Điều này giúp các phương thức bất đồng bộ trả về giá trị giống như các phương thức đồng bộ: thay vì trả về giá trị cuối cùng ngay lập tức, phương thức bất đồng bộ trả về một promise sẽ cung cấp giá trị vào một thời điểm nào đó trong tương lai.

Promise có ba trạng thái:

- pending: trạng thái ban đầu, chưa hoàn thành hoặc bị từ chối.
- fulfilled: nghĩa là thao tác đã hoàn thành thành công.
- rejected: nghĩa là thao tác thất bại.

Một promise ở trạng thái pending có thể được fulfilled với một giá trị, hoặc bị rejected với một lý do (lỗi). Khi một trong hai trường hợp này xảy ra, các handler được xếp hàng bởi phương thức then của promise sẽ được gọi. (Nếu promise đã được fulfilled hoặc rejected khi handler tương ứng được gắn vào, handler sẽ được gọi, nên không có tình trạng race condition giữa thao tác bất đồng bộ hoàn thành và handler được gắn vào.)

Vì các phương thức Promise.prototype.then() và Promise.prototype.catch() trả về promise, chúng có thể được chain.

## Callbacks

Để hiểu rõ về promise, trước tiên hãy hiểu về callback. Hãy xem các ví dụ callback sau. Từ các đoạn mã dưới đây, bạn sẽ thấy sự khác biệt giữa callback và promise.

- callback
  Hãy xem một hàm callback nhận hai tham số. Tham số đầu tiên là err và tham số thứ hai là result. Nếu tham số err là false, sẽ không có lỗi, ngược lại sẽ trả về lỗi.

Trong trường hợp này, err có giá trị và sẽ trả về khối err.

```js
//Callback
const doSomething = callback => {
  setTimeout(() => {
    const skills = ['HTML', 'CSS', 'JS']
    callback('It did not go well', skills)
  }, 2000)
}

const callback = (err, result) => {
  if (err) {
    return console.log(err)
  }
  return console.log(result)
}

doSomething(callback)
```

```sh
// sau 2 giây sẽ in ra
It did not go well
```

Trong trường hợp này, err là false và sẽ trả về khối else là result.

```js
const doSomething = callback => {
  setTimeout(() => {
    const skills = ['HTML', 'CSS', 'JS']
    callback(false, skills)
  }, 2000)
}

doSomething((err, result) => {
  if (err) {
    return console.log(err)
  }
  return console.log(result)
})
```

```sh
// sau 2 giây sẽ in ra skills
["HTML", "CSS", "JS"]
```

### Promise constructor

Chúng ta có thể tạo promise bằng Promise constructor. Tạo một promise mới bằng từ khóa `new` theo sau là `Promise` và dấu ngoặc đơn. Bên trong dấu ngoặc, nó nhận một hàm callback. Hàm callback của promise có hai tham số là _`resolve`_ và _`reject`_.

```js
// cú pháp
const promise = new Promise((resolve, reject) => {
  resolve('success')
  reject('failure')
})
```

```js
// Promise
const doPromise = new Promise((resolve, reject) => {
  setTimeout(() => {
    const skills = ['HTML', 'CSS', 'JS']
    if (skills.length > 0) {
      resolve(skills)
    } else {
      reject('Something wrong has happened')
    }
  }, 2000)
})

doPromise
  .then(result => {
    console.log(result)
  })
  .catch(error => console.log(error))
```

```sh
["HTML", "CSS", "JS"]
```

Promise trên đã được giải quyết với resolve.
Hãy xem ví dụ khác khi promise bị reject.

```js
// Promise
const doPromise = new Promise((resolve, reject) => {
  setTimeout(() => {
    const skills = ['HTML', 'CSS', 'JS']
    if (skills.includes('Node')) {
      resolve('fullstack developer')
    } else {
      reject('Something wrong has happened')
    }
  }, 2000)
})

doPromise
  .then(result => {
    console.log(result)
  })
  .catch(error => console.error(error))
```

```sh
Something wrong has happened
```

## Fetch API

Fetch API cung cấp giao diện để lấy tài nguyên (bao gồm qua mạng). Nó sẽ quen thuộc với ai đã dùng XMLHttpRequest, nhưng API mới cung cấp bộ tính năng mạnh mẽ và linh hoạt hơn. Trong thử thách này, chúng ta sẽ dùng fetch để request url và API. Ngoài ra, hãy xem ví dụ sử dụng promise để truy cập tài nguyên mạng bằng fetch API.

```js
const url = 'https://restcountries.com/v2/all' // countries api
fetch(url)
  .then(response => response.json()) // truy cập dữ liệu API dưới dạng JSON
  .then(data => {
    // lấy dữ liệu
    console.log(data)
  })
  .catch(error => console.error(error)) // xử lý lỗi nếu có vấn đề
```

## Async và Await

Async và await là cách xử lý promise rất thanh lịch. Dễ hiểu và dễ viết.

```js
const square = async function (n) {
  return n * n
}

square(2)
```

```sh
Promise {<resolved>: 4}
```

Từ khóa _async_ trước hàm nghĩa là hàm đó sẽ trả về một promise. Hàm square trên thay vì trả về giá trị thì trả về promise.

Làm sao để lấy giá trị từ promise? Để lấy giá trị từ promise, dùng từ khóa _await_.

```js
const square = async function (n) {
  return n * n
}
const value = await square(2)
console.log(value)
```

```sh
4
```

Như bạn thấy ở ví dụ trên, viết async trước hàm sẽ tạo promise và để lấy giá trị từ promise thì dùng await. Async và await luôn đi cùng nhau, không thể tách rời.

Hãy lấy dữ liệu API bằng cả phương pháp promise và async/await.

- promise

```js
const url = 'https://restcountries.com/v2/all'
fetch(url)
  .then(response => response.json())
  .then(data => {
    console.log(data)
  })
  .catch(error => console.error(error))
```

- async và await

```js
const fetchData = async () => {
  try {
    const response = await fetch(url)
    const countries = await response.json()
    console.log(countries)
  } catch (err) {
    console.error(err)
  }
}
console.log('===== async và await')
fetchData()
```

🌕 Bạn thật tuyệt vời vì đã giữ lời hứa và hoàn thành ngày 18. Hãy giữ lời hứa và hoàn thành thử thách với resolve. Bạn đã tiến 18 bước trên con đường vĩ đại. Giờ hãy làm một số bài tập cho trí não và cơ bắp.

## Bài tập

```js
const countriesAPI = 'https://restcountries.com/v2/all'
const catsAPI = 'https://api.thecatapi.com/v1/breeds'
```

### Bài tập: Level 1

1. Đọc API quốc gia bằng fetch và in ra tên quốc gia, thủ đô, ngôn ngữ, dân số và diện tích.

### Bài tập: Level 2

1. In ra tất cả tên mèo vào biến catNames.

### Bài tập: Level 3

1. Đọc API mèo và tìm trọng lượng trung bình của mèo theo đơn vị mét.
2. Đọc API quốc gia và tìm ra 10 quốc gia lớn nhất.
3. Đọc API quốc gia và đếm tổng số ngôn ngữ chính thức trên thế giới.

🎉 CHÚC MỪNG BẠN ! 🎉

[<< Ngày 17](../17_Day_Web_storages/17_day_web_storages.md) | [Ngày 19>>](../19_Day_Closures/19_day_closures.md)

