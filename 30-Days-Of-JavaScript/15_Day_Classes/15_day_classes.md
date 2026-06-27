<div align="center">
  <h1>30 Ngày JavaScript: Lớp (Classes)</h1>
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

[<< Ngày 14](../14_Day_Error_handling/14_day_error_handling.md) | [Ngày 16>>](../16_Day_JSON/16_day_json.md)

![Thirty Days Of JavaScript](../images/banners/day_1_15.png)

- [Ngày 15](#ngày-15)
  - [Lớp (Classes)](#lớp-classes)
    - [Định nghĩa lớp](#định-nghĩa-lớp)
    - [Khởi tạo lớp](#khởi-tạo-lớp)
    - [Hàm khởi tạo (Constructor)](#hàm-khởi-tạo-constructor)
    - [Giá trị mặc định với constructor](#giá-trị-mặc-định-với-constructor)
    - [Phương thức lớp](#phương-thức-lớp)
    - [Thuộc tính với giá trị khởi tạo](#thuộc-tính-với-giá-trị-khởi-tạo)
    - [getter](#getter)
    - [setter](#setter)
    - [Phương thức tĩnh (Static method)](#phương-thức-tĩnh-static-method)
  - [Kế thừa (Inheritance)](#kế-thừa-inheritance)
    - [Ghi đè phương thức](#ghi-đè-phương-thức)
  - [Bài tập](#bài-tập)
    - [Bài tập cấp 1](#bài-tập-cấp-1)
    - [Bài tập cấp 2](#bài-tập-cấp-2)
    - [Bài tập cấp 3](#bài-tập-cấp-3)

# Ngày 15

## Lớp (Classes)

JavaScript là một ngôn ngữ lập trình hướng đối tượng. Mọi thứ trong JavaScript đều là đối tượng, với các thuộc tính và phương thức. Chúng ta tạo lớp để tạo đối tượng. Một lớp giống như một hàm tạo đối tượng, hoặc một "bản thiết kế" để tạo ra các đối tượng. Chúng ta khởi tạo lớp để tạo ra đối tượng. Lớp định nghĩa thuộc tính và hành vi của đối tượng, trong khi đối tượng đại diện cho lớp.

Khi đã tạo lớp, chúng ta có thể tạo đối tượng từ lớp đó bất cứ khi nào muốn. Việc tạo đối tượng từ lớp gọi là khởi tạo lớp.

Ở phần đối tượng, chúng ta đã thấy cách tạo đối tượng literal. Đối tượng literal là singleton. Nếu muốn có đối tượng tương tự, chúng ta phải viết lại. Tuy nhiên, lớp cho phép tạo nhiều đối tượng, giúp giảm lượng mã và sự lặp lại.

### Định nghĩa lớp

Để định nghĩa lớp trong JavaScript, chúng ta cần từ khóa _class_, tên lớp viết **CamelCase** và khối mã (hai dấu ngoặc nhọn). Hãy tạo một lớp tên Person.

```sh
// cú pháp
class ClassName {
    //  code goes here
}

```

**Ví dụ:**

```js
class Person {
  // code goes here
}
```

Chúng ta đã tạo lớp Person nhưng chưa có gì bên trong.

### Khởi tạo lớp

Khởi tạo lớp nghĩa là tạo đối tượng từ lớp. Chúng ta cần từ khóa _new_ và gọi tên lớp sau từ new.

Hãy tạo một đối tượng person từ lớp Person.

```js
class Person {
  // code goes here
}
const person = new Person();
console.log(person);
```

```sh
Person {}
```

Như bạn thấy, chúng ta đã tạo một đối tượng person. Vì lớp chưa có thuộc tính nào nên đối tượng cũng rỗng.

Hãy dùng constructor để truyền các thuộc tính cho lớp.

### Hàm khởi tạo (Constructor)

Constructor là một hàm tích hợp cho phép tạo bản thiết kế cho đối tượng. Hàm constructor bắt đầu với từ khóa constructor, theo sau là dấu ngoặc đơn. Bên trong ngoặc đơn, chúng ta truyền các thuộc tính của đối tượng làm tham số. Dùng từ khóa _this_ để gắn tham số constructor với lớp.

Lớp Person sau có constructor với thuộc tính firstName và lastName. Các thuộc tính này được gắn với lớp Person bằng từ khóa _this_. _This_ tham chiếu đến chính lớp.

```js
class Person {
  constructor(firstName, lastName) {
    console.log(this); // Kiểm tra kết quả tại đây
    this.firstName = firstName;
    this.lastName = lastName;
  }
}

const person = new Person();

console.log(person);
```

```sh
Person {firstName: undefined, lastName:undefined}
```

Tất cả các key của đối tượng đều là undefined. Khi khởi tạo, chúng ta nên truyền giá trị cho các thuộc tính. Hãy truyền giá trị khi khởi tạo lớp.

```js
class Person {
  constructor(firstName, lastName) {
    this.firstName = firstName;
    this.lastName = lastName;
  }
}

const person1 = new Person("Asabeneh", "Yetayeh");

console.log(person1);
```

```sh
Person {firstName: "Asabeneh", lastName: "Yetayeh"}
```

Như đã nói ở đầu, khi tạo lớp, chúng ta có thể tạo nhiều đối tượng từ lớp đó. Hãy tạo nhiều đối tượng person từ lớp Person.

```js
class Person {
  constructor(firstName, lastName) {
    console.log(this); // Kiểm tra kết quả tại đây
    this.firstName = firstName;
    this.lastName = lastName;
  }
}

const person1 = new Person("Asabeneh", "Yetayeh");
const person2 = new Person("Lidiya", "Tekle");
const person3 = new Person("Abraham", "Yetayeh");

console.log(person1);
console.log(person2);
console.log(person3);
```

```sh
Person {firstName: "Asabeneh", lastName: "Yetayeh"}
Person {firstName: "Lidiya", lastName: "Tekle"}
Person {firstName: "Abraham", lastName: "Yetayeh"}
```

Sử dụng lớp Person, chúng ta đã tạo ba đối tượng person. Như bạn thấy, lớp của chúng ta chưa có nhiều thuộc tính, hãy thêm nhiều thuộc tính hơn vào lớp.

```js
class Person {
  constructor(firstName, lastName, age, country, city) {
    console.log(this); // Kiểm tra kết quả tại đây
    this.firstName = firstName;
    this.lastName = lastName;
    this.age = age;
    this.country = country;
    this.city = city;
  }
}

const person1 = new Person("Asabeneh", "Yetayeh", 250, "Phần Lan", "Helsinki");

console.log(person1);
```

```sh
Person {firstName: "Asabeneh", lastName: "Yetayeh", age: 250, country: "Phần Lan", city: "Helsinki"}
```

### Giá trị mặc định với constructor

Các thuộc tính trong hàm constructor có thể có giá trị mặc định như các hàm thông thường.

```js
class Person {
  constructor(
    firstName = "Asabeneh",
    lastName = "Yetayeh",
    age = 250,
    country = "Phần Lan",
    city = "Helsinki"
  ) {
    this.firstName = firstName;
    this.lastName = lastName;
    this.age = age;
    this.country = country;
    this.city = city;
  }
}

const person1 = new Person(); // sẽ lấy giá trị mặc định
const person2 = new Person("Lidiya", "Tekle", 28, "Phần Lan", "Espoo");

console.log(person1);
console.log(person2);
```

```sh
Person {firstName: "Asabeneh", lastName: "Yetayeh", age: 250, country: "Phần Lan", city: "Helsinki"}
Person {firstName: "Lidiya", lastName: "Tekle", age: 28, country: "Phần Lan", city: "Espoo"}
```

### Phương thức lớp

Constructor bên trong lớp là một hàm tích hợp cho phép chúng ta tạo bản thiết kế cho đối tượng. Trong một lớp, chúng ta có thể tạo các phương thức lớp. Phương thức là các hàm JavaScript bên trong lớp. Hãy tạo một số phương thức lớp.

```js
class Person {
  constructor(firstName, lastName, age, country, city) {
    this.firstName = firstName;
    this.lastName = lastName;
    this.age = age;
    this.country = country;
    this.city = city;
  }
  getFullName() {
    const fullName = this.firstName + " " + this.lastName;
    return fullName;
  }
}

const person1 = new Person("Asabeneh", "Yetayeh", 250, "Phần Lan", "Helsinki");
const person2 = new Person("Lidiya", "Tekle", 28, "Phần Lan", "Espoo");

console.log(person1.getFullName());
console.log(person2.getFullName());
```

```sh
Asabeneh Yetayeh
Lidiya Tekle
```

### Thuộc tính với giá trị khởi tạo

Khi chúng ta tạo một lớp, một số thuộc tính có thể có giá trị khởi tạo. Ví dụ, nếu bạn chơi game, điểm khởi đầu sẽ là 0. Vì vậy, chúng ta có thể có điểm khởi đầu hoặc kỹ năng ban đầu.

```js
class Person {
  constructor(firstName, lastName, age, country, city) {
    this.firstName = firstName;
    this.lastName = lastName;
    this.age = age;
    this.country = country;
    this.city = city;
    this.score = 0;
    this.skills = [];
  }
  getFullName() {
    const fullName = this.firstName + " " + this.lastName;
    return fullName;
  }
}

const person1 = new Person("Asabeneh", "Yetayeh", 250, "Phần Lan", "Helsinki");
const person2 = new Person("Lidiya", "Tekle", 28, "Phần Lan", "Espoo");

console.log(person1.score);
console.log(person2.score);

console.log(person1.skills);
console.log(person2.skills);
```

```sh
0
0
[]
[]
```

Một phương thức có thể là phương thức thông thường hoặc getter hoặc setter. Hãy xem getter và setter.

### getter

Phương thức get cho phép chúng ta truy cập giá trị từ đối tượng. Chúng ta viết phương thức get bằng từ khóa _get_ theo sau là một hàm. Thay vì truy cập thuộc tính trực tiếp từ đối tượng, chúng ta dùng getter để lấy giá trị. Xem ví dụ dưới đây:

```js
class Person {
  constructor(firstName, lastName, age, country, city) {
    this.firstName = firstName;
    this.lastName = lastName;
    this.age = age;
    this.country = country;
    this.city = city;
    this.score = 0;
    this.skills = [];
  }
  getFullName() {
    const fullName = this.firstName + " " + this.lastName;
    return fullName;
  }
  get getScore() {
    return this.score;
  }
  get getSkills() {
    return this.skills;
  }
}

const person1 = new Person("Asabeneh", "Yetayeh", 250, "Phần Lan", "Helsinki");
const person2 = new Person("Lidiya", "Tekle", 28, "Phần Lan", "Espoo");

console.log(person1.getScore); // Không cần dấu ngoặc khi gọi getter
console.log(person2.getScore);

console.log(person1.getSkills);
console.log(person2.getSkills);
```

```sh
0
0
[]
[]
```

### setter

Phương thức setter cho phép chúng ta thay đổi giá trị của một số thuộc tính. Chúng ta viết setter bằng từ khóa _set_ theo sau là một hàm. Xem ví dụ dưới đây.

```js
class Person {
  constructor(firstName, lastName, age, country, city) {
    this.firstName = firstName;
    this.lastName = lastName;
    this.age = age;
    this.country = country;
    this.city = city;
    this.score = 0;
    this.skills = [];
  }
  getFullName() {
    const fullName = this.firstName + " " + this.lastName;
    return fullName;
  }
  get getScore() {
    return this.score;
  }
  get getSkills() {
    return this.skills;
  }
  set setScore(score) {
    this.score += score;
  }
  set setSkill(skill) {
    this.skills.push(skill);
  }
}

const person1 = new Person("Asabeneh", "Yetayeh", 250, "Phần Lan", "Helsinki");
const person2 = new Person("Lidiya", "Tekle", 28, "Phần Lan", "Espoo");

person1.setScore = 1;
person1.setSkill = "HTML";
person1.setSkill = "CSS";
person1.setSkill = "JavaScript";

person2.setScore = 1;
person2.setSkill = "Planning";
person2.setSkill = "Managing";
person2.setSkill = "Organizing";

console.log(person1.score);
console.log(person2.score);

console.log(person1.skills);
console.log(person2.skills);
```

```sh
1
1
["HTML", "CSS", "JavaScript"]
["Planning", "Managing", "Organizing"]
```

Đừng bị nhầm lẫn giữa phương thức thông thường và getter. Nếu bạn biết cách tạo phương thức thông thường thì bạn đã ổn. Hãy thêm phương thức thông thường getPersonInfo vào lớp Person.

```js
class Person {
  constructor(firstName, lastName, age, country, city) {
    this.firstName = firstName;
    this.lastName = lastName;
    this.age = age;
    this.country = country;
    this.city = city;
    this.score = 0;
    this.skills = [];
  }
  getFullName() {
    const fullName = this.firstName + " " + this.lastName;
    return fullName;
  }
  get getScore() {
    return this.score;
  }
  get getSkills() {
    return this.skills;
  }
  set setScore(score) {
    this.score += score;
  }
  set setSkill(skill) {
    this.skills.push(skill);
  }
  getPersonInfo() {
    let fullName = this.getFullName();
    let skills =
      this.skills.length > 0 &&
      this.skills.slice(0, this.skills.length - 1).join(", ") +
        ` và ${this.skills[this.skills.length - 1]}`;
    let formattedSkills = skills ? `Anh ấy biết ${skills}` : "";

    let info = `${fullName} là ${this.age}. Anh ấy sống ở ${this.city}, ${this.country}. ${formattedSkills}`;
    return info;
  }
}

const person1 = new Person("Asabeneh", "Yetayeh", 250, "Phần Lan", "Helsinki");
const person2 = new Person("Lidiya", "Tekle", 28, "Phần Lan", "Espoo");
const person3 = new Person("John", "Doe", 50, "Sao Hỏa", "Mars city");

person1.setScore = 1;
person1.setSkill = "HTML";
person1.setSkill = "CSS";
person1.setSkill = "JavaScript";

person2.setScore = 1;
person2.setSkill = "Planning";
person2.setSkill = "Managing";
person2.setSkill = "Organizing";

console.log(person1.getScore);
console.log(person2.getScore);

console.log(person1.getSkills);
console.log(person2.getSkills);
console.log(person3.getSkills);

console.log(person1.getPersonInfo());
console.log(person2.getPersonInfo());
console.log(person3.getPersonInfo());
```

```sh
1
1
["HTML", "CSS", "JavaScript"]
["Planning", "Managing", "Organizing"]
[]
Asabeneh Yetayeh là 250. Anh ấy sống ở Helsinki, Phần Lan. Anh ấy biết HTML, CSS và JavaScript
Lidiya Tekle là 28. Anh ấy sống ở Espoo, Phần Lan. Anh ấy biết Planning, Managing và Organizing
John Doe là 50. Anh ấy sống ở Mars city, Sao Hỏa.
```

### Phương thức tĩnh (Static method)

Từ khóa static định nghĩa một phương thức tĩnh cho lớp. Phương thức tĩnh không được gọi trên các instance của lớp mà được gọi trực tiếp trên lớp. Đây thường là các hàm tiện ích, ví dụ như hàm tạo hoặc clone đối tượng. Một ví dụ về phương thức tĩnh là _Date.now()_. Phương thức _now_ được gọi trực tiếp từ lớp.

```js
class Person {
  constructor(firstName, lastName, age, country, city) {
    this.firstName = firstName;
    this.lastName = lastName;
    this.age = age;
    this.country = country;
    this.city = city;
    this.score = 0;
    this.skills = [];
  }
  getFullName() {
    const fullName = this.firstName + " " + this.lastName;
    return fullName;
  }
  get getScore() {
    return this.score;
  }
  get getSkills() {
    return this.skills;
  }
  set setScore(score) {
    this.score += score;
  }
  set setSkill(skill) {
    this.skills.push(skill);
  }
  getPersonInfo() {
    let fullName = this.getFullName();
    let skills =
      this.skills.length > 0 &&
      this.skills.slice(0, this.skills.length - 1).join(", ") +
        ` và ${this.skills[this.skills.length - 1]}`;

    let formattedSkills = skills ? `Anh ấy biết ${skills}` : "";

    let info = `${fullName} là ${this.age}. Anh ấy sống ở ${this.city}, ${this.country}. ${formattedSkills}`;
    return info;
  }
  static favoriteSkill() {
    const skills = ["HTML", "CSS", "JS", "React", "Python", "Node"];
    const index = Math.floor(Math.random() * skills.length);
    return skills[index];
  }
  static showDateTime() {
    let now = new Date();
    let year = now.getFullYear();
    let month = now.getMonth() + 1;
    let date = now.getDate();
    let hours = now.getHours();
    let minutes = now.getMinutes();
    if (hours < 10) {
      hours = "0" + hours;
    }
    if (minutes < 10) {
      minutes = "0" + minutes;
    }

    let dateMonthYear = date + "." + month + "." + year;
    let time = hours + ":" + minutes;
    let fullTime = dateMonthYear + " " + time;
    return fullTime;
  }
}

console.log(Person.favoriteSkill());
console.log(Person.showDateTime());
```

```sh
Node
15.1.2020 23:56
```

Các phương thức tĩnh là các hàm tiện ích có thể dùng chung.

## Kế thừa (Inheritance)

Sử dụng kế thừa, chúng ta có thể truy cập tất cả các thuộc tính và phương thức của lớp cha. Điều này giúp giảm lặp lại mã. Nếu bạn nhớ, chúng ta có lớp cha Person và sẽ tạo các lớp con từ nó. Lớp con có thể là Student, Teacher, v.v.

```js
// cú pháp
class ChildClassName extends ParentClassName {
  // code goes here
}
```

Hãy tạo lớp con Student từ lớp cha Person.

```js
class Student extends Person {
  saySomething() {
    console.log("Tôi là con của lớp Person");
  }
}

const s1 = new Student("Asabeneh", "Yetayeh", "Phần Lan", 250, "Helsinki");
console.log(s1);
console.log(s1.saySomething());
console.log(s1.getFullName());
console.log(s1.getPersonInfo());
```

```sh
Student {firstName: "Asabeneh", lastName: "Yetayeh", age: "Phần Lan", country: 250, city: "Helsinki", …}
Tôi là con của lớp Person
Asabeneh Yetayeh
Student {firstName: "Asabeneh", lastName: "Yetayeh", age: "Phần Lan", country: 250, city: "Helsinki", …}
Asabeneh Yetayeh là Phần Lan. Anh ấy sống ở Helsinki, 250.
```

### Ghi đè phương thức

Như bạn thấy, chúng ta có thể truy cập tất cả các phương thức trong lớp Person và sử dụng chúng trong lớp con Student. Chúng ta có thể tùy chỉnh các phương thức của lớp cha, thêm thuộc tính mới cho lớp con. Nếu muốn tùy chỉnh phương thức hoặc thêm thuộc tính, chúng ta cần dùng hàm constructor trong lớp con. Bên trong constructor, chúng ta gọi hàm super() để truy cập các thuộc tính từ lớp cha. Lớp Person không có thuộc tính gender, hãy thêm thuộc tính gender cho lớp Student. Nếu phương thức cùng tên được dùng trong lớp con, phương thức của lớp cha sẽ bị ghi đè.

```js
class Student extends Person {
  constructor(firstName, lastName, age, country, city, gender) {
    super(firstName, lastName, age, country, city);
    this.gender = gender;
  }

  saySomething() {
    console.log("Tôi là con của lớp Person");
  }
  getPersonInfo() {
    let fullName = this.getFullName();
    let skills =
      this.skills.length > 0 &&
      this.skills.slice(0, this.skills.length - 1).join(", ") +
        ` và ${this.skills[this.skills.length - 1]}`;

    let formattedSkills = skills ? `Anh ấy biết ${skills}` : "";
    let pronoun = this.gender == "Male" ? "Anh ấy" : "Cô ấy";

    let info = `${fullName} là ${this.age}. ${pronoun} sống ở ${this.city}, ${this.country}. ${formattedSkills}`;
    return info;
  }
}

const s1 = new Student(
  "Asabeneh",
  "Yetayeh",
  250,
  "Phần Lan",
  "Helsinki",
  "Male"
);
const s2 = new Student("Lidiya", "Tekle", 28, "Phần Lan", "Helsinki", "Female");
s1.setScore = 1;
s1.setSkill = "HTML";
s1.setSkill = "CSS";
s1.setSkill = "JavaScript";

s2.setScore = 1;
s2.setSkill = "Planning";
s2.setSkill = "Managing";
s2.setSkill = "Organizing";

console.log(s1);

console.log(s1.saySomething());
console.log(s1.getFullName());
console.log(s1.getPersonInfo());

console.log(s2.saySomething());
console.log(s2.getFullName());
console.log(s2.getPersonInfo());
```

```sh
Student {firstName: "Asabeneh", lastName: "Yetayeh", age: 250, country: "Phần Lan", city: "Helsinki", …}
Student {firstName: "Lidiya", lastName: "Tekle", age: 28, country: "Phần Lan", city: "Helsinki", …}
Tôi là con của lớp Person
Asabeneh Yetayeh
Student {firstName: "Asabeneh", lastName: "Yetayeh", age: 250, country: "Phần Lan", city: "Helsinki", …}
Asabeneh Yetayeh là 250. Anh ấy sống ở Helsinki, Phần Lan. Anh ấy biết HTML, CSS và JavaScript
Tôi là con của lớp Person
Lidiya Tekle
Student {firstName: "Lidiya", lastName: "Tekle", age: 28, country: "Phần Lan", city: "Helsinki", …}
Lidiya Tekle là 28. Cô ấy sống ở Helsinki, Phần Lan. Anh ấy biết Planning, Managing và Organizing
```

Bây giờ, phương thức getPersonInfo đã bị ghi đè và xác định được giới tính của người đó.

🌕 Bạn đang tiến bộ rất tốt. Bây giờ, bạn đã biết về lớp và có thể biến mọi thứ thành đối tượng. Bạn đã đi được nửa chặng đường đến sự xuất sắc. Hãy làm một số bài tập để rèn luyện trí não và kỹ năng.

## Bài tập

### Bài tập cấp 1

1. Tạo lớp Animal. Lớp có các thuộc tính name, age, color, legs và tạo các phương thức khác nhau.
2. Tạo lớp con Dog và Cat từ lớp Animal.

### Bài tập cấp 2

1. Ghi đè phương thức bạn tạo trong lớp Animal

### Bài tập cấp 3

1. Hãy phát triển một chương trình tính các đại lượng thống kê trung tâm của một mẫu (mean, median, mode) và các đại lượng biến thiên (range, variance, standard deviation). Ngoài ra, hãy tìm min, max, count, percentile, và phân phối tần suất của mẫu. Bạn có thể tạo một lớp tên là Statistics và tạo tất cả các hàm tính toán thống kê dưới dạng phương thức của lớp Statistics. Kiểm tra kết quả dưới đây.

```JS
ages = [31, 26, 34, 37, 27, 26, 32, 32, 26, 27, 27, 24, 32, 33, 27, 25, 26, 38, 37, 31, 34, 24, 33, 29, 26]

console.log('Count:', statistics.count()) // 25
console.log('Sum: ', statistics.sum()) // 744
console.log('Min: ', statistics.min()) // 24
console.log('Max: ', statistics.max()) // 38
console.log('Range: ', statistics.range() // 14
console.log('Mean: ', statistics.mean()) // 30
console.log('Median: ',statistics.median()) // 29
console.log('Mode: ', statistics.mode()) // {'mode': 26, 'count': 5}
console.log('Variance: ',statistics.var()) // 17.5
console.log('Standard Deviation: ', statistics.std()) // 4.2
console.log('Variance: ',statistics.var()) // 17.5
console.log('Frequency Distribution: ',statistics.freqDist()) // [(20.0, 26), (16.0, 27), (12.0, 32), (8.0, 37), (8.0, 34), (8.0, 33), (8.0, 31), (8.0, 24), (4.0, 38), (4.0, 29), (4.0, 25)]
```

```sh
// Kết quả của bạn nên như sau
console.log(statistics.describe())
Count: 25
Sum:  744
Min:  24
Max:  38
Range:  14
Mean:  30
Median:  29
Mode:  (26, 5)
Variance:  17.5
Standard Deviation:  4.2
Frequency Distribution: [(20.0, 26), (16.0, 27), (12.0, 32), (8.0, 37), (8.0, 34), (8.0, 33), (8.0, 31), (8.0, 24), (4.0, 38), (4.0, 29), (4.0, 25)]
```

1. Tạo một lớp tên là PersonAccount. Lớp có các thuộc tính firstname, lastname, incomes, expenses và có các phương thức totalIncome, totalExpense, accountInfo, addIncome, addExpense và accountBalance. Incomes là tập hợp các khoản thu nhập và mô tả, expenses cũng là tập hợp các khoản chi tiêu và mô tả.

🎉 XIN CHÚC MỪNG ! 🎉

[<< Ngày 14](../14_Day_Error_handling/14_day_error_handling.md) | [Ngày 16>>](../16_Day_JSON/16_day_json.md)
