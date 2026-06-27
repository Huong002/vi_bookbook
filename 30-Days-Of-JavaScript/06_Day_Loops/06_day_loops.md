<div align="center">
  <h1> 30 Ngày JavaScript: Vòng lặp</h1>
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

[<< Ngày 5](../05_Day_Arrays/05_day_arrays.md) | [Ngày 7 >>](../07_Day_Functions/07_day_functions.md)

![Ngày 5](../images/banners/day_1_6.png)

- [📔 Ngày 6](#-ngày-6)
  - [Vòng lặp](#vòng-lặp)
    - [Vòng lặp for](#vòng-lặp-for)
    - [Vòng lặp while](#vòng-lặp-while)
    - [Vòng lặp do while](#vòng-lặp-do-while)
    - [Vòng lặp for of](#vòng-lặp-for-of)
    - [break](#break)
    - [continue](#continue)
  - [💻 Bài tập: Ngày 6](#-bài-tập-ngày-6)
    - [Bài tập: Cấp độ 1](#bài-tập-cấp-độ-1)
    - [Bài tập: Cấp độ 2](#bài-tập-cấp-độ-2)
    - [Bài tập: Cấp độ 3](#bài-tập-cấp-độ-3)

# 📔 Ngày 6

## Vòng lặp

Hầu hết các hoạt động chúng ta làm trong cuộc sống đều có sự lặp lại. Hãy tưởng tượng nếu tôi yêu cầu bạn in ra từ 0 đến 100 bằng console.log(). Để thực hiện nhiệm vụ đơn giản này có thể mất của bạn 2 đến 5 phút, những công việc lặp đi lặp lại và tẻ nhạt như vậy có thể được thực hiện bằng vòng lặp. Nếu bạn thích xem video, bạn có thể tham khảo [video hướng dẫn](https://www.youtube.com/channel/UCM4xOopkYiPwJqyKsSqL9mw)

Trong các ngôn ngữ lập trình, để thực hiện các công việc lặp lại, chúng ta sử dụng các loại vòng lặp khác nhau. Các ví dụ sau là những vòng lặp thường được sử dụng trong JavaScript và các ngôn ngữ lập trình khác.

### Vòng lặp for

```js
// Cấu trúc vòng lặp for
for(khởi tạo, điều kiện, tăng/giảm){
  // code ở đây
}
```

```js
for(let i = 0; i <= 5; i++){
  console.log(i)
}

// 0 1 2 3 4 5
```

```js
for(let i = 5; i >= 0; i--){
  console.log(i)
}

// 5 4 3 2 1 0
```

```js
for(let i = 0; i <= 5; i++){
  console.log(`${i} * ${i} = ${i * i}`)
}
```

```sh
0 * 0 = 0
1 * 1 = 1
2 * 2 = 4
3 * 3 = 9
4 * 4 = 16
5 * 5 = 25
```

```js
const countries = ['Finland', 'Sweden', 'Denmark', 'Norway', 'Iceland']
const newArr = []
for(let i = 0; i < countries.length; i++){
  newArr.push(countries[i].toUpperCase())
}

// ["FINLAND", "SWEDEN", "DENMARK", "NORWAY", "ICELAND"]
```

Cộng tất cả các phần tử trong mảng

```js
const numbers = [1, 2, 3, 4, 5]
let sum = 0
for(let i = 0; i < numbers.length; i++){
  sum  = sum + numbers[i]  // có thể viết ngắn hơn, sum += numbers[i]

}

console.log(sum)  // 15
```

Tạo một mảng mới dựa trên mảng hiện có

```js
const numbers = [1, 2, 3, 4, 5]
const newArr = []
let sum = 0
for(let i = 0; i < numbers.length; i++){
  newArr.push( numbers[i] ** 2)

}

console.log(newArr)  // [1, 4, 9, 16, 25]
```

```js
const countries = ['Finland', 'Sweden', 'Norway', 'Denmark', 'Iceland']
const newArr = []
for(let i = 0; i < countries.length; i++){
  newArr.push(countries[i].toUpperCase())
}

console.log(newArr)  // ["FINLAND", "SWEDEN", "NORWAY", "DENMARK", "ICELAND"]
```

### Vòng lặp while

```js
let i = 0
while (i <= 5) {
  console.log(i)
  i++
}

// 0 1 2 3 4 5
```

### Vòng lặp do while

```js
let i = 0
do {
  console.log(i)
  i++
} while (i <= 5)

// 0 1 2 3 4 5
```

### Vòng lặp for of

Chúng ta sử dụng vòng lặp for of cho mảng. Đây là cách rất tiện để duyệt qua một mảng nếu chúng ta không quan tâm đến chỉ số của từng phần tử.

```js
for (const element of arr) {
  // code ở đây
}
```

```js

const numbers = [1, 2, 3, 4, 5]

for (const num of numbers) {
  console.log(num)
}

// 1 2 3 4 5

for (const num of numbers) {
  console.log(num * num)
}

// 1 4 9 16 25

// cộng tất cả các số trong mảng
let sum = 0
for (const num of numbers) {
  sum = sum + num  
  // cũng có thể viết ngắn hơn, sum += num
  // sau này chúng ta sẽ dùng cú pháp ngắn (+=, -=, *=, /= ...)
}
console.log(sum) // 15

const webTechs = [
  'HTML',
  'CSS',
  'JavaScript',
  'React',
  'Redux',
  'Node',
  'MongoDB'
]

for (const tech of webTechs) {
  console.log(tech.toUpperCase())
}

// HTML CSS JAVASCRIPT REACT NODE MONGODB

for (const tech of webTechs) {
  console.log(tech[0]) // chỉ lấy chữ cái đầu của mỗi phần tử,  H C J R N M
}

```

```js
const countries = ['Finland', 'Sweden', 'Norway', 'Denmark', 'Iceland']
const newArr = []
for(const country of countries){
  newArr.push(country.toUpperCase())
}

console.log(newArr)  // ["FINLAND", "SWEDEN", "NORWAY", "DENMARK", "ICELAND"]
```

### break

Break được dùng để dừng vòng lặp.

```js
for(let i = 0; i <= 5; i++){
  if(i == 3){
    break
  }
  console.log(i)
}

// 0 1 2
```

Đoạn mã trên sẽ dừng lại khi gặp số 3 trong quá trình lặp.

### continue

Chúng ta dùng từ khóa *continue* để bỏ qua một số lần lặp nhất định.

```js
for(let i = 0; i <= 5; i++){
  if(i == 3){
    continue
  }
  console.log(i)
}

// 0 1 2 4 5
```

🌕 Bạn thật dũng cảm, bạn đã đi được đến đây. Giờ bạn đã có sức mạnh để tự động hóa các công việc lặp đi lặp lại và tẻ nhạt. Bạn vừa hoàn thành thử thách ngày 6 và bạn đã tiến thêm 6 bước trên con đường vĩ đại. Hãy làm một số bài tập để rèn luyện trí não và cơ bắp nhé.

## 💻 Bài tập: Ngày 6

### Bài tập: Cấp độ 1

  ```js
  const countries = [
    'Albania',
    'Bolivia',
    'Canada',
    'Denmark',
    'Ethiopia',
    'Finland',
    'Germany',
    'Hungary',
    'Ireland',
    'Japan',
    'Kenya'
  ]

  const webTechs = [
    'HTML',
    'CSS',
    'JavaScript',
    'React',
    'Redux',
    'Node',
    'MongoDB'
  ]

  const mernStack = ['MongoDB', 'Express', 'React', 'Node']
  ```

1. Lặp từ 0 đến 10 bằng vòng lặp for, làm tương tự với while và do while
2. Lặp từ 10 đến 0 bằng vòng lặp for, làm tương tự với while và do while
3. Lặp từ 0 đến n bằng vòng lặp for
4. Viết vòng lặp tạo ra mẫu sau bằng console.log():

   ```js
       #
       ##
       ###
       ####
       #####
       ######
       #######
   ```

5. Dùng vòng lặp để in ra mẫu sau:

   ```sh
   0 x 0 = 0
   1 x 1 = 1
   2 x 2 = 4
   3 x 3 = 9
   4 x 4 = 16
   5 x 5 = 25
   6 x 6 = 36
   7 x 7 = 49
   8 x 8 = 64
   9 x 9 = 81
   10 x 10 = 100
   ```

6. Dùng vòng lặp in ra mẫu sau

   ```sh
    i    i^2   i^3
    0    0     0
    1    1     1
    2    4     8
    3    9     27
    4    16    64
    5    25    125
    6    36    216
    7    49    343
    8    64    512
    9    81    729
    10   100   1000
   ```

7. Dùng vòng lặp for để lặp từ 0 đến 100 và chỉ in ra số chẵn
8. Dùng vòng lặp for để lặp từ 0 đến 100 và chỉ in ra số lẻ
9. Dùng vòng lặp for để lặp từ 0 đến 100 và chỉ in ra số nguyên tố
10. Dùng vòng lặp for để lặp từ 0 đến 100 và in ra tổng của tất cả các số.

    ```sh
    Tổng của tất cả các số từ 0 đến 100 là 5050.
    ```

11. Dùng vòng lặp for để lặp từ 0 đến 100 và in ra tổng của tất cả số chẵn và tổng của tất cả số lẻ.

    ```sh
    Tổng số chẵn từ 0 đến 100 là 2550. Và tổng số lẻ từ 0 đến 100 là 2500.
    ```

12. Dùng vòng lặp for để lặp từ 0 đến 100 và in ra tổng số chẵn và tổng số lẻ. In tổng số chẵn và tổng số lẻ dưới dạng mảng

    ```sh
      [2550, 2500]
    ```

13. Viết một đoạn mã nhỏ tạo ra mảng gồm 5 số ngẫu nhiên
14. Viết một đoạn mã nhỏ tạo ra mảng gồm 5 số ngẫu nhiên và các số phải là duy nhất
15. Viết một đoạn mã nhỏ tạo ra một id ngẫu nhiên gồm 6 ký tự:

    ```sh
    5j2khz
    ```

### Bài tập: Cấp độ 2

1. Viết một đoạn mã nhỏ tạo ra id ngẫu nhiên với số ký tự bất kỳ:

    ```sh
      fe3jo1gl124g
    ```

    ```sh
      xkqci4utda1lmbelpkm03rba
    ```

1. Viết một đoạn mã tạo ra số thập lục phân ngẫu nhiên.

    ```sh
    '#ee33df'
    ```

1. Viết một đoạn mã tạo ra số màu rgb ngẫu nhiên.

    ```sh
    rgb(240,180,80)
    ```

1. Dùng mảng countries ở trên, tạo ra mảng mới như sau.

    ```sh
    ["ALBANIA", "BOLIVIA", "CANADA", "DENMARK", "ETHIOPIA", "FINLAND", "GERMANY", "HUNGARY", "IRELAND", "JAPAN", "KENYA"]
    ```

1. Dùng mảng countries ở trên, tạo ra mảng độ dài của các quốc gia.

    ```sh
    [7, 7, 6, 7, 8, 7, 7, 7, 7, 5, 5]
    ```

1. Dùng mảng countries để tạo ra mảng các mảng như sau:

    ```sh
      [
      ['Albania', 'ALB', 7],
      ['Bolivia', 'BOL', 7],
      ['Canada', 'CAN', 6],
      ['Denmark', 'DEN', 7],
      ['Ethiopia', 'ETH', 8],
      ['Finland', 'FIN', 7],
      ['Germany', 'GER', 7],
      ['Hungary', 'HUN', 7],
      ['Ireland', 'IRE', 7],
      ['Iceland', 'ICE', 7],
      ['Japan', 'JAP', 5],
      ['Kenya', 'KEN', 5]
    ]
    ```

2. Trong mảng countries ở trên, kiểm tra xem có quốc gia nào chứa từ 'land' không. Nếu có, in ra dưới dạng mảng. Nếu không có quốc gia nào chứa từ 'land', in ra 'Tất cả các quốc gia này đều không có land'.

    ```sh
    ['Finland','Ireland', 'Iceland']
    ```

3. Trong mảng countries ở trên, kiểm tra xem có quốc gia nào kết thúc bằng chuỗi 'ia' không. Nếu có, in ra dưới dạng mảng. Nếu không có quốc gia nào kết thúc bằng 'ia', in ra 'Các quốc gia này không kết thúc bằng ia'.

    ```sh
    ['Albania', 'Bolivia','Ethiopia']
    ```

4. Dùng mảng countries ở trên, tìm quốc gia có số ký tự nhiều nhất.

      ```sh
      Ethiopia
      ```

5. Dùng mảng countries ở trên, tìm quốc gia chỉ có 5 ký tự.

    ```sh
    ['Japan', 'Kenya']
    ```

6. Tìm từ dài nhất trong mảng webTechs
7. Dùng mảng webTechs để tạo ra mảng các mảng như sau:

    ```sh
    [["HTML", 4], ["CSS", 3],["JavaScript", 10],["React", 5],["Redux", 5],["Node", 4],["MongoDB", 7]]
    ```

8. Một ứng dụng được tạo bằng MongoDB, Express, React và Node được gọi là ứng dụng MERN stack. Tạo từ viết tắt MERN bằng cách sử dụng mảng mernStack
9. Duyệt qua mảng ["HTML", "CSS", "JS", "React", "Redux", "Node", "Express", "MongoDB"] bằng vòng lặp for hoặc for of và in ra các phần tử.
10. Đây là mảng trái cây , ['banana', 'orange', 'mango', 'lemon'] đảo ngược thứ tự bằng vòng lặp mà không dùng phương thức reverse.
11. In ra tất cả các phần tử của mảng như sau.

    ```js
      const fullStack = [
        ['HTML', 'CSS', 'JS', 'React'],
        ['Node', 'Express', 'MongoDB']
      ]
    ````

    ```sh
      HTML
      CSS
      JS
      REACT
      NODE
      EXPRESS
      MONGODB
    ```

### Bài tập: Cấp độ 3

1. Sao chép mảng countries (Tránh thay đổi mảng gốc)
1. Mảng là có thể thay đổi. Tạo một bản sao của mảng mà không làm thay đổi mảng gốc. Sắp xếp mảng đã sao chép và lưu vào biến sortedCountries
1. Sắp xếp mảng webTechs và mernStack
1. Trích xuất tất cả các quốc gia chứa từ 'land' từ [mảng countries](https://github.com/Asabeneh/30DaysOfJavaScript/tree/master/data/countries.js) và in ra dưới dạng mảng
1. Tìm quốc gia có số ký tự nhiều nhất trong [mảng countries](https://github.com/Asabeneh/30DaysOfJavaScript/tree/master/data/countries.js)
1. Trích xuất tất cả các quốc gia chứa từ 'land' từ [mảng countries](https://github.com/Asabeneh/30DaysOfJavaScript/tree/master/data/countries.js) và in ra dưới dạng mảng
1. Trích xuất tất cả các quốc gia chỉ có bốn ký tự từ [mảng countries](https://github.com/Asabeneh/30DaysOfJavaScript/tree/master/data/countries.js) và in ra dưới dạng mảng
1. Trích xuất tất cả các quốc gia có hai hoặc nhiều từ từ [mảng countries](https://github.com/Asabeneh/30DaysOfJavaScript/tree/master/data/countries.js) và in ra dưới dạng mảng
1. Đảo ngược [mảng countries](https://github.com/Asabeneh/30DaysOfJavaScript/tree/master/data/countries.js) và viết hoa từng quốc gia rồi lưu thành một mảng

🎉 XIN CHÚC MỪNG ! 🎉

[<< Ngày 5](../05_Day_Arrays/05_day_arrays.md) | [Ngày 7 >>](../07_Day_Functions/07_day_functions.md)


