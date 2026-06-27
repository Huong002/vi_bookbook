<div align="center">
    <h1> 30 Ngày JavaScript: Closures</h1>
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

[<< Ngày 18](../18_Day_Promises/18_day_promises.md) | [Ngày 20 >>](../20_Day_Writing_clean_codes/20_day_writing_clean_codes.md)

![Thirty Days Of JavaScript](../images/banners/day_1_19.png)
- [Ngày 19](#ngày-19)
    - [Closure](#closure)
    - [Bài tập](#bài-tập)
        - [Bài tập: Cấp độ 1](#bài-tập-cấp-độ-1)
        - [Bài tập: Cấp độ 2](#bài-tập-cấp-độ-2)
        - [Bài tập: Cấp độ 3](#bài-tập-cấp-độ-3)

# Ngày 19

## Closure

JavaScript cho phép viết hàm bên trong một hàm bên ngoài. Ta có thể viết nhiều hàm bên trong (inner function) tùy ý. Nếu hàm bên trong truy cập được các biến của hàm bên ngoài thì đó gọi là closure.

**Giải thích chi tiết:**  
Closure là một khái niệm quan trọng trong JavaScript. Nó cho phép một hàm con truy cập các biến của hàm cha ngay cả khi hàm cha đã thực thi xong. Điều này rất hữu ích khi bạn muốn bảo vệ dữ liệu hoặc tạo ra các hàm có trạng thái riêng.

```js
function outerFunction() {
        let count = 0;
        function innerFunction() {
                count++
                return count
        }

        return innerFunction
}
const innerFunc = outerFunction()

console.log(innerFunc())
console.log(innerFunc())
console.log(innerFunc())
```

```sh
1
2
3
```

**Giải thích:**  
Ở ví dụ trên, `outerFunction` trả về `innerFunction`. Biến `count` được khai báo trong `outerFunction` nhưng vẫn được truy cập và thay đổi bởi `innerFunction` mỗi lần gọi. Đây chính là closure.

Hãy xem thêm ví dụ về hàm bên trong:

```js
function outerFunction() {
        let count = 0;
        function plusOne() {
                count++
                return count
        }
        function minusOne() {
                count--
                return count
        }

        return {
                plusOne:plusOne(),
                minusOne:minusOne()
        }
}
const innerFuncs = outerFunction()

console.log(innerFuncs.plusOne)
console.log(innerFuncs.minusOne)
```

```sh
1
0
```

🌕 Bạn đang tiến bộ rất tốt. Hãy giữ vững động lực và tiếp tục luyện tập. Bây giờ hãy làm một số bài tập để rèn luyện tư duy và kỹ năng.

## Bài tập

### Bài tập: Cấp độ 1

1. Tạo một closure có một hàm bên trong

### Bài tập: Cấp độ 2

1. Tạo một closure có ba hàm bên trong

### Bài tập: Cấp độ 3

1. Tạo một hàm ngoài tên là personAccount. Hàm này có các biến bên trong là firstname, lastname, incomes, expenses. Nó có các hàm bên trong là totalIncome, totalExpense, accountInfo, addIncome, addExpense và accountBalance. Incomes là tập hợp các khoản thu nhập và mô tả, expenses cũng là tập hợp các khoản chi tiêu và mô tả.

🎉 XIN CHÚC MỪNG ! 🎉

[<< Ngày 18](../18_Day_Promises/18_day_promises.md) | [Ngày 20 >>](../20_Day_Writing_clean_codes/20_day_writing_clean_codes.md)