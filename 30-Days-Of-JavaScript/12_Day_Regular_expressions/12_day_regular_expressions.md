<div align="center">
  <h1> 30 Days Of JavaScript: Regular Expressions (Biểu thức chính quy)</h1>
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

[<< Ngày 11](../11_Day_Destructuring_and_spreading/11_day_destructuring_and_spreading.md) | [Ngày 13>>](../13_Day_Console_object_methods/13_day_console_object_methods.md)

![Thirty Days Of JavaScript](../images/banners/day_1_12.png)

- [📘 Ngày 12](#-ngày-12)
  - [Regular Expressions (Biểu thức chính quy)](#regular-expressions-biểu-thức-chính-quy)
    - [Tham số của RegExp](#tham-số-của-regexp)
      - [Pattern (Mẫu)](#pattern-mẫu)
      - [Flags (Cờ)](#flags-cờ)
    - [Tạo pattern với RegExp Constructor (Hàm tạo RegExp)](#tạo-pattern-với-regexp-constructor-hàm-tạo-regexp)
    - [Tạo pattern không dùng RegExp Constructor](#tạo-pattern-không-dùng-regexp-constructor)
    - [Các phương thức của đối tượng RegExp](#các-phương-thức-của-đối-tượng-regexp)
      - [Kiểm tra khớp (Testing for a match)](#kiểm-tra-khớp-testing-for-a-match)
      - [Mảng chứa tất cả kết quả khớp](#mảng-chứa-tất-cả-kết-quả-khớp)
      - [Thay thế chuỗi con](#thay-thế-chuỗi-con)
    - [Dấu ngoặc vuông (Square Bracket)](#dấu-ngoặc-vuông-square-bracket)
    - [Ký tự thoát (Escape character \\) trong RegExp](#ký-tự-thoát-escape-character-trong-regexp)
    - [Một hoặc nhiều lần (+)](#một-hoặc-nhiều-lần)
    - [Dấu chấm (.)](#dấu-chấm)
    - [Không hoặc nhiều lần (*)](#không-hoặc-nhiều-lần)
    - [Không hoặc một lần (?)](#không-hoặc-một-lần)
    - [Định lượng trong RegExp (Quantifier)](#định-lượng-trong-regexp-quantifier)
    - [Dấu mũ ^ (Cart ^)](#dấu-mũ-cart-)
    - [Khớp chính xác (Exact match)](#khớp-chính-xác)
  - [💻 Bài tập](#-bài-tập)
    - [Bài tập: Cấp độ 1](#bài-tập-cấp-độ-1)
    - [Bài tập: Cấp độ 2](#bài-tập-cấp-độ-2)
    - [Bài tập: Cấp độ 3](#bài-tập-cấp-độ-3)

# 📘 Ngày 12

## Regular Expressions (Biểu thức chính quy)

Regular expression (Biểu thức chính quy, viết tắt là RegExp) là một ngôn ngữ lập trình nhỏ giúp tìm kiếm mẫu trong dữ liệu. RegExp có thể dùng để kiểm tra xem một mẫu có tồn tại trong các kiểu dữ liệu khác nhau hay không. Để sử dụng RegExp trong JavaScript, ta có thể dùng hàm tạo RegExp (RegExp constructor) hoặc khai báo mẫu RegExp bằng hai dấu gạch chéo (//) kèm theo cờ (flag) tùy chọn. Có hai cách để tạo pattern (mẫu).

Để khai báo chuỗi, ta dùng dấu nháy đơn, nháy kép hoặc backtick; còn để khai báo biểu thức chính quy, ta dùng hai dấu gạch chéo và cờ tùy chọn. Các cờ có thể là g, i, m, s, u hoặc y.

### Tham số của RegExp

Biểu thức chính quy nhận hai tham số: một mẫu tìm kiếm bắt buộc và một cờ tùy chọn.

#### Pattern (Mẫu)

Pattern (mẫu) có thể là một đoạn văn bản hoặc bất kỳ dạng mẫu nào có sự tương đồng. Ví dụ, từ "spam" trong email có thể là mẫu mà ta muốn tìm kiếm, hoặc định dạng số điện thoại cũng có thể là mẫu cần kiểm tra.

#### Flags (Cờ)

Flags (cờ) là tham số tùy chọn trong biểu thức chính quy, xác định kiểu tìm kiếm. Một số cờ phổ biến:

- g: cờ toàn cục (global), nghĩa là tìm mẫu trong toàn bộ văn bản
- i: cờ không phân biệt hoa thường (case insensitive)
- m: cờ nhiều dòng (multiline)

### Tạo pattern với RegExp Constructor (Hàm tạo RegExp)

Khai báo biểu thức chính quy không có cờ toàn cục và không phân biệt hoa thường.

```js
// không có flag
let pattern = 'love'
let regEx = new RegExp(pattern)
```

Khai báo biểu thức chính quy có cờ toàn cục và không phân biệt hoa thường.

```js
let pattern = 'love'
let flag = 'gi'
let regEx = new RegExp(pattern, flag)
```

Khai báo pattern bằng đối tượng RegExp. Viết pattern và flag trong hàm tạo RegExp.

```js
let regEx = new RegExp('love','gi')
```

### Tạo pattern không dùng RegExp Constructor

Khai báo biểu thức chính quy có cờ toàn cục và không phân biệt hoa thường.

```js
let regEx= /love/gi
```

Biểu thức chính quy trên tương đương với cách tạo bằng RegExp constructor:

```js
let regEx= new RegExp('love','gi')
```

### Các phương thức của đối tượng RegExp

Một số phương thức của RegExp:

#### Kiểm tra khớp (Testing for a match)

*test()*: Kiểm tra xem chuỗi có khớp với mẫu không. Trả về true hoặc false.

```js
const str = 'I love JavaScript'
const pattern = /love/
const result = pattern.test(str)
console.log(result)
```

```sh
true
```

#### Mảng chứa tất cả kết quả khớp

*match()*: Trả về mảng chứa tất cả các kết quả khớp, bao gồm cả nhóm bắt (capturing groups), hoặc null nếu không tìm thấy.
Nếu không dùng cờ toàn cục, match() trả về mảng gồm pattern, index, input và group.

```js
const str = 'I love JavaScript'
const pattern = /love/
const result = str.match(pattern)
console.log(result)
```

```sh
["love", index: 2, input: "I love JavaScript", groups: undefined]
```

```js
const str = 'I love JavaScript'
const pattern = /love/g
const result = str.match(pattern)
console.log(result)
```

```sh
["love"]
```

*search()*: Kiểm tra xem chuỗi có khớp với mẫu không. Trả về vị trí index của kết quả khớp, hoặc -1 nếu không tìm thấy.

```js
const str = 'I love JavaScript'
const pattern = /love/g
const result = str.search(pattern)
console.log(result)
```

```sh
2
```

#### Thay thế chuỗi con

*replace()*: Tìm kiếm mẫu trong chuỗi và thay thế chuỗi con khớp với chuỗi thay thế.

```js
const txt = 'Python is the most beautiful language that a human begin has ever created.\
I recommend python for a first programming language'

matchReplaced = txt.replace(/Python|python/, 'JavaScript')
console.log(matchReplaced)
```

```sh
JavaScript is the most beautiful language that a human begin has ever created.I recommend python for a first programming language
```

```js
const txt = 'Python is the most beautiful language that a human begin has ever created.\
I recommend python for a first programming language'

matchReplaced = txt.replace(/Python|python/g, 'JavaScript')
console.log(matchReplaced)
```

```sh
JavaScript is the most beautiful language that a human begin has ever created.I recommend JavaScript for a first programming language
```

```js
const txt = 'Python is the most beautiful language that a human begin has ever created.\
I recommend python for a first programming language'

matchReplaced = txt.replace(/Python/gi, 'JavaScript')
console.log(matchReplaced)
```

```sh
JavaScript is the most beautiful language that a human begin has ever created.I recommend JavaScript for a first programming language
```

```js

const txt = '%I a%m te%%a%%che%r% a%n%d %% I l%o%ve te%ach%ing.\
T%he%re i%s n%o%th%ing as m%ore r%ewarding a%s e%duc%at%i%ng a%n%d e%m%p%ow%er%ing \
p%e%o%ple.\
I fo%und te%a%ching m%ore i%n%t%er%%es%ting t%h%an any other %jobs.\
D%o%es thi%s m%ot%iv%a%te %y%o%u to b%e a t%e%a%cher.'

matches = txt.replace(/%/g, '')
console.log(matches)  
```

```sh
I am teacher and  I love teaching.There is nothing as more rewarding as educating and empowering people.I found teaching more interesting than any other jobs.Does this motivate you to be a teacher.
```

* []:  Một tập hợp ký tự
  * [a-c] nghĩa là a hoặc b hoặc c
  * [a-z] nghĩa là bất kỳ ký tự từ a đến z
  * [A-Z] nghĩa là bất kỳ ký tự từ A đến Z
  * [0-3] nghĩa là 0 hoặc 1 hoặc 2 hoặc 3
  * [0-9] nghĩa là bất kỳ số nào từ 0 đến 9
  * [A-Za-z0-9] bất kỳ ký tự nào từ a đến z, A đến Z, 0 đến 9
* \\:  dùng để thoát ký tự đặc biệt
  * \d nghĩa là: khớp với chuỗi chứa chữ số (số từ 0-9)
  * \D nghĩa là: khớp với chuỗi không chứa chữ số
* . : bất kỳ ký tự nào ngoại trừ ký tự xuống dòng (\n)
* ^: bắt đầu với
  * r'^substring' ví dụ r'^love', câu bắt đầu bằng từ love
  * r'[^abc] nghĩa là không phải a, không phải b, không phải c.
* $: kết thúc với
  * r'substring$' ví dụ r'love$', câu kết thúc bằng từ love
* *: không hoặc nhiều lần
  * r'[a]*' nghĩa là a có thể không xuất hiện hoặc xuất hiện nhiều lần.
* +: một hoặc nhiều lần
  * r'[a]+' nghĩa là ít nhất một lần hoặc nhiều lần
* ?: không hoặc một lần
  *  r'[a]?' nghĩa là không hoặc một lần
* \b: ranh giới từ (word boundary), khớp với đầu hoặc cuối từ
* {3}: Chính xác 3 ký tự
* {3,}: Ít nhất 3 ký tự
* {3,8}: Từ 3 đến 8 ký tự
* |: Hoặc
  * r'apple|banana' nghĩa là hoặc apple hoặc banana
* (): Bắt nhóm (Capture and group)

![Regular Expression cheat sheet](../images/regex.png)

Hãy dùng ví dụ để làm rõ các ký tự meta trên

### Dấu ngoặc vuông (Square Bracket)

Dùng dấu ngoặc vuông để bao gồm cả chữ thường và chữ hoa

```js
const pattern = '[Aa]pple' // dấu ngoặc vuông này nghĩa là A hoặc a
const txt = 'Apple and banana are fruits. An old cliche says an apple a day keeps the  doctor way has been replaced by a banana a day keeps the doctor far far away. '
const matches = txt.match(pattern)

console.log(matches)  
```

```sh
["Apple", index: 0, input: "Apple and banana are fruits. An old cliche says an apple a day keeps the  doctor way has been replaced by a banana a day keeps the doctor far far away.", groups: undefined]

```

```js
const pattern = /[Aa]pple/g // dấu ngoặc vuông này nghĩa là A hoặc a
const txt = 'Apple and banana are fruits. An old cliche says an apple a day a doctor way has been replaced by a banana a day keeps the doctor far far away. '
const matches = txt.match(pattern)

console.log(matches)  
```

```sh
["Apple", "apple"]
```

Nếu muốn tìm banana, ta viết pattern như sau:

```js
const pattern = /[Aa]pple|[Bb]anana/g // dấu ngoặc vuông này nghĩa là A hoặc a
const txt = 'Apple and banana are fruits. An old cliche says an apple a day a doctor way has been replaced by a banana a day keeps the doctor far far away. Banana is easy to eat too.'
const matches = txt.match(pattern)

console.log(matches)  
```

```sh
["Apple", "banana", "apple", "banana", "Banana"]
```

Dùng dấu ngoặc vuông và toán tử hoặc, ta có thể lấy được Apple, apple, Banana và banana.

### Ký tự thoát (Escape character \\) trong RegExp

```js
const pattern = /\d/g  // d là ký tự đặc biệt nghĩa là chữ số
const txt = 'This regular expression example was made in January 12,  2020.'
const matches = txt. match(pattern)

console.log(matches)  // ["1", "2", "2", "0", "2", "0"], đây không phải kết quả mong muốn
```

```js
const pattern = /\d+/g  // d là ký tự đặc biệt nghĩa là chữ số
const txt = 'This regular expression example was made in January 12,  2020.'
const matches = txt. match(pattern)

console.log(matches)  // ["12", "2020"], đây là kết quả mong muốn
```

### Một hoặc nhiều lần (+)

```js
const pattern = /\d+/g  // d là ký tự đặc biệt nghĩa là chữ số
const txt = 'This regular expression example was made in January 12,  2020.'
const matches = txt. match(pattern)
console.log(matches)  // ["12", "2020"], đây là kết quả mong muốn
```

### Dấu chấm (.)

```js
const pattern = /[a]./g  // dấu ngoặc vuông nghĩa là a, . nghĩa là bất kỳ ký tự nào trừ xuống dòng
const txt = 'Apple and banana are fruits'
const matches = txt.match(pattern)

console.log(matches)  // ["an", "an", "an", "a ", "ar"]
```

```js
const pattern = /[a].+/g  // . bất kỳ ký tự, + một hoặc nhiều lần 
const txt = 'Apple and banana are fruits'
const matches = txt.match(pattern)

console.log(matches)  // ['and banana are fruits']
```

### Không hoặc nhiều lần (*)

Không hoặc nhiều lần. Pattern có thể không xuất hiện hoặc xuất hiện nhiều lần.

```js

const pattern = /[a].*/g  //. bất kỳ ký tự, + một hoặc nhiều lần 
const txt = 'Apple and banana are fruits'
const matches = txt.match(pattern)

console.log(matches)  // ['and banana are fruits']

```

### Không hoặc một lần (?)

Không hoặc một lần. Pattern có thể không xuất hiện hoặc xuất hiện một lần.

```js
const txt = 'I am not sure if there is a convention how to write the word e-mail.\
Some people write it email others may write it as Email or E-mail.'
const pattern = /[Ee]-?mail/g  // ? nghĩa là tùy chọn
matches = txt.match(pattern)

console.log(matches)  // ["e-mail", "email", "Email", "E-mail"]

```

### Định lượng trong RegExp (Quantifier)

Ta có thể chỉ định độ dài chuỗi con cần tìm bằng dấu ngoặc nhọn. Ví dụ, ta muốn tìm chuỗi con có độ dài 4 ký tự.

```js
const txt = 'This regular expression example was made in December 6,  2019.'
const pattern = /\\b\w{4}\b/g  //  chính xác từ 4 ký tự
const matches = txt.match(pattern)
console.log(matches)  //['This', 'made', '2019']
```

```js
const txt = 'This regular expression example was made in December 6,  2019.'
const pattern = /\b[a-zA-Z]{4}\b/g  //  chính xác từ 4 ký tự không có số
const matches = txt.match(pattern)
console.log(matches)  //['This', 'made']
```

```js
const txt = 'This regular expression example was made in December 6,  2019.'
const pattern = /\d{4}/g  // một số và chính xác 4 chữ số
const matches = txt.match(pattern)
console.log(matches)  // ['2019']
```

```js
const txt = 'This regular expression example was made in December 6,  2019.'
const pattern = /\d{1,4}/g   // từ 1 đến 4
const matches = txt.match(pattern)
console.log(matches)  // ['6', '2019']
```

### Dấu mũ ^ (Cart ^)

- Bắt đầu với
  
```js
const txt = 'This regular expression example was made in December 6,  2019.'
const pattern = /^This/ // ^ nghĩa là bắt đầu với
const matches = txt.match(pattern)
console.log(matches)  // ['This']
```

- Phủ định

```js
const txt = 'This regular expression example was made in December 6,  2019.'
const pattern = /[^A-Za-z,. ]+/g  // ^ trong tập ký tự nghĩa là phủ định, không phải A đến Z, không phải a đến z, không phải khoảng trắng, không phải dấu phẩy, không phải dấu chấm
const matches = txt.match(pattern)
console.log(matches)  // ["6", "2019"]
```

### Khớp chính xác (Exact match)

Phải có ^ ở đầu và $ ở cuối.

```js
let pattern = /^[A-Z][a-z]{3,12}$/;
let name = 'Asabeneh';
let result = pattern.test(name)

console.log(result) // true
```

🌕 Bạn đang tiến rất xa. Tiếp tục nhé! Giờ đây, bạn đã được trang bị sức mạnh của biểu thức chính quy. Bạn có thể trích xuất và làm sạch bất kỳ loại văn bản nào và tạo ra ý nghĩa từ dữ liệu chưa có cấu trúc. Bạn vừa hoàn thành thử thách ngày 12 và đã tiến thêm 12 bước trên con đường chinh phục. Hãy luyện tập thêm với các bài tập dưới đây.

## 💻 Bài tập

### Bài tập: Cấp độ 1

1. Tính tổng thu nhập hàng năm của người này từ đoạn văn sau: ‘He earns 4000 euro from salary per month, 10000 euro annual bonus, 5500 euro online courses per month.’
1. Vị trí của một số hạt trên trục x nằm ngang: -12, -4, -3 và  -1 ở phía âm, 0 ở gốc tọa độ, 4 và 8 ở phía dương. Trích xuất các số này và tính khoảng cách giữa hai hạt xa nhất.

```js
points = ['-1', '2', '-4', '-3', '-1', '0', '4', '8']
sortedPoints =  [-4, -3, -1, -1, 0, 2, 4, 8]
distance = 12
```

1. Viết pattern để xác định xem một chuỗi có phải là biến hợp lệ trong JavaScript không

    ```sh
    is_valid_variable('first_name') # True
    is_valid_variable('first-name') # False
    is_valid_variable('1first_name') # False
    is_valid_variable('firstname') # True
    ```

### Bài tập: Cấp độ 2

1. Viết hàm *tenMostFrequentWords* để lấy 10 từ xuất hiện nhiều nhất từ một chuỗi?

    ```js
        paragraph = `I love teaching. If you do not love teaching what else can you love. I love Python if you do not love something which can give you all the capabilities to develop an application what else can you love.`
        console.log(tenMostFrequentWords(paragraph))
    ```

    ```sh
        [
        {word:'love', count:6},
        {word:'you', count:5},
        {word:'can', count:3},
        {word:'what', count:2},
        {word:'teaching', count:2},
        {word:'not', count:2},
        {word:'else', count:2},
        {word:'do', count:2},
        {word:'I', count:2},
        {word:'which', count:1},
        {word:'to', count:1},
        {word:'the', count:1},
        {word:'something', count:1},
        {word:'if', count:1},
        {word:'give', count:1},
        {word:'develop',count:1},
        {word:'capabilities',count:1},
        {word:'application', count:1},
        {word:'an',count:1},
        {word:'all',count:1},
        {word:'Python',count:1},
        {word:'If',count:1}]
    ```

    ```js
    console.log(tenMostFrequentWords(paragraph, 10))
    ```

    ```sh
   [{word:'love', count:6},
    {word:'you', count:5},
    {word:'can', count:3},
    {word:'what', count:2},
    {word:'teaching', count:2},
    {word:'not', count:2},
    {word:'else', count:2},
    {word:'do', count:2},
    {word:'I', count:2},
    {word:'which', count:1}
    ]
    ```

### Bài tập: Cấp độ 3

1. Viết hàm làm sạch văn bản. Làm sạch đoạn văn sau. Sau khi làm sạch, đếm ba từ xuất hiện nhiều nhất trong chuỗi.
  
  ```js
    sentence = `%I $am@% a %tea@cher%, &and& I lo%#ve %tea@ching%;. There $is nothing; &as& mo@re rewarding as educa@ting &and& @emp%o@wering peo@ple. ;I found tea@ching m%o@re interesting tha@n any other %jo@bs. %Do@es thi%s mo@tivate yo@u to be a tea@cher!?`
    console.log(cleanText(sentence))
   ```

   ```sh
    I am a teacher and I love teaching There is nothing as more rewarding as educating and empowering people I found teaching more interesting than any other jobs Does this motivate you to be a teacher
    ```
2. Viết hàm tìm các từ xuất hiện nhiều nhất. Sau khi làm sạch, đếm ba từ xuất hiện nhiều nhất trong chuỗi.

  ```js
    console.log(mostFrequentWords(cleanedText))
    [{word:'I', count:3}, {word:'teaching', count:2}, {word:'teacher', count:2}]
  ```

🎉 XIN CHÚC MỪNG ! 🎉

[<< Ngày 11](../11_Day_Destructuring_and_spreading/11_day_destructuring_and_spreading.md) | [Ngày 13 >>](../13_Day_Console_object_methods/13_day_console_object_methods.md)



