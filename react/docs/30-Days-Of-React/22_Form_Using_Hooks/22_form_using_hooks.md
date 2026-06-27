<div align="center">
  <h1> 30 Days Of React: Form Using React Hooks (Biểu mẫu sử dụng React Hooks)</h1>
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

[<< Ngày 21](../21_Introducing_Hooks/21_introducing_hooks.md) | [Ngày 23>>](../23_Fetching_Data_Using_Hooks/23_fetching_data_using_hooks.md)

![30 Days of React banner](../images/30_days_of_react_banner_day_22.jpg)

- [Giới thiệu React Hook](#introducing-react-hook)
  - [Basic Hooks (Hook cơ bản)](#basic-hooks)
    - [State Hook (Hook trạng thái)](#state-hook)
    - [Effect Hook (Hook hiệu ứng)](#effect-hook)
    - [Context Hook (Hook ngữ cảnh)](#context-hook)
  - [Additional Hook (Hook bổ sung)](#additional-hook)
- [Bài tập](#exercises)
  - [Bài tập: Level 1](#exercises-level-1)

# Forms (Biểu mẫu)

Form (biểu mẫu) được sử dụng để thu thập dữ liệu từ người dùng. Thỉnh thoảng chúng ta sử dụng form để điền thông tin của mình trên giấy hoặc trên website. Dù là đăng ký, đăng nhập hay ứng tuyển công việc, chúng ta đều điền các trường biểu mẫu khác nhau để gửi dữ liệu lên cơ sở dữ liệu từ xa. Khi điền form, chúng ta gặp nhiều trường như text (văn bản), email, password (mật khẩu), telephone (điện thoại), date (ngày), checkbox (hộp kiểm), radio button (nút chọn), option selection (chọn tùy chọn) và text area (vùng nhập văn bản). Hiện tại, HTML5 cung cấp khá nhiều loại trường. Bạn có thể tham khảo các loại input HTML5 dưới đây.

```html
<input type="text" />
<input type="number" />
<input type="range" />

<input type="email" />
<input type="password" />
<input type="tel" />

<input type="checkbox" />
<input type="radio" />

<input type="color" />

<input type="url" />
<input type="image" />
<input type="file" />

<input type="hidden" />

<input type="date" />
<input type="datetime-local" />
<input type="month" />
<input type="week" />
<input type="time" />

<input type="reset" />
<input type="search" />
<input type="submit" />
<input type="button" />
```

Một số trường HTML khác để lấy dữ liệu từ form là textarea và select với các phần tử option.

```html
<textarea>Please write your comment ...</textarea>

<select name="country">
  <option value="">Select your country</option>
  <option value="finland">Finland</option>
  <option value="sweden">Sweden</option>
  <option value="denmark">Denmark</option>
  <option value="norway">Norway</option>
  <option value="iceland">Iceland</option>
</select>
```

Bây giờ, bạn đã biết hầu hết các trường cần thiết để lấy dữ liệu từ form. Hãy bắt đầu với trường input có type text. Trong các bài học trước, chúng ta đã thấy nhiều loại sự kiện (event) và hôm nay sẽ tập trung vào sự kiện _onChange_ (kích hoạt khi dữ liệu trường input thay đổi). Trường input mặc định có bộ nhớ để lưu dữ liệu nhập vào nhưng ở phần này chúng ta sẽ kiểm soát nó bằng state (trạng thái) và triển khai controlled input (input kiểm soát). Hôm nay chúng ta sẽ triển khai controlled input.

## Lấy dữ liệu từ trường input

Trước đây chúng ta dùng class (lớp) để sử dụng state và lấy dữ liệu từ controlled input, nhưng ở phần này sẽ dùng useState hook. Bây giờ, hãy học cách lấy dữ liệu từ trường input bằng hook. Chúng ta cần một trường input, event listener (trình lắng nghe sự kiện) onChange và state để lấy dữ liệu từ controlled input. Xem ví dụ dưới đây. Phần tử h1 bên dưới input sẽ hiển thị nội dung bạn nhập. Xem [demo trực tiếp](https://codepen.io/Asabeneh/full/jOrVqbv).

Phần tử input có nhiều thuộc tính như value, name, id, placeholder, type và event handler (trình xử lý sự kiện). Ngoài ra, chúng ta có thể liên kết label và input bằng id của input và htmlFor của label. Nếu label và input được liên kết, khi click vào label sẽ focus vào input. Xem ví dụ dưới đây.

```js
import React, { useState } from 'react'
import ReactDOM from 'react-dom'

const App = (props) => {
  // initial state (trạng thái khởi tạo) và phương thức cập nhật state
  const [firstName, setFirstName] = useState('')
  const handleChange = (e) => {
    const value = e.target.value
    setFirstName(value)
  }
  return (
    <div className='App'>
      <label htmlFor='firstName'>First Name: </label>
      <input
        type='text'
        id='firstName'
        name='firstName'
        placeholder='First Name'
        value={firstName}
        onChange={handleChange}
      />
      <h1>{firstName}</h1>
    </div>
  )
}

const rootElement = document.getElementById('root')
ReactDOM.render(<App />, rootElement)
```

Chúng ta thường dùng form để xử lý thông tin người dùng. Hãy chuyển sang phần form và sử dụng phần tử form.

## Lấy dữ liệu từ nhiều trường input trong form

Ở phần này, chúng ta sẽ phát triển một form nhỏ để thu thập thông tin người dùng. Người dùng của chúng ta là sinh viên. Chúng ta dùng phần tử form cha và một số trường input để thu thập thông tin. Ngoài ra, sẽ có event listener cho form (onSubmit) và cho các input (onChange). Xem ví dụ dưới đây và chú thích. Bạn cũng có thể xem [demo trực tiếp](https://codepen.io/Asabeneh/full/eYNvJda).

Như bạn thấy, chúng ta có bốn trường. Nếu tạo phương thức riêng để cập nhật từng trường thì sẽ có nhiều phương thức (cập nhật firstName, lastName, country, title), thay vào đó hãy dùng một phương thức để cập nhật tất cả.

```js
import React, { useState } from 'react'
import ReactDOM from 'react-dom'

const App = (props) => {
  const initialState = {
    firstName: '',
    lastName: '',
    country: '',
    title: '',
  }
  const [formData, setData] = useState(initialState)

  const onChange = (e) => {
    const { name, value } = e.target
    setData({ ...formData, [name]: value })
  }
  const onSubmit = (e) => {
    /* 
     e.preventDefault()
      ngăn hành vi mặc định của phần tử form
     cụ thể là làm mới trang
     */
    e.preventDefault()

    /*
     đây là nơi kết nối backend api 
     để gửi dữ liệu lên cơ sở dữ liệu
     */
    console.log(formData)
  }

  // truy cập giá trị state bằng destructuring
  const { firstName, lastName, title, country } = formData
  return (
    <div className='App'>
      <h3>Thêm sinh viên</h3>
      <form onSubmit={onSubmit}>
        <div>
          <input
            type='text'
            name='firstName'
            placeholder='First Name'
            value={firstName}
            onChange={onChange}
          />
        </div>
        <div>
          <input
            type='text'
            name='lastName'
            placeholder='Last Name'
            value={lastName}
            onChange={onChange}
          />
        </div>
        <div>
          <input
            type='text'
            name='country'
            placeholder='Country'
            value={country}
            onChange={onChange}
          />
        </div>
        <div>
          <input
            type='text'
            name='title'
            placeholder='Title'
            value={title}
            onChange={onChange}
          />
        </div>

        <button class='btn btn-success'>Submit</button>
      </form>
    </div>
  )
}

const rootElement = document.getElementById('root')
ReactDOM.render(<App />, rootElement)
```

Form trên chỉ xử lý các trường kiểu text, nhưng chúng ta có nhiều loại trường input khác nhau. Hãy làm một form khác xử lý tất cả các loại trường input.

## Lấy dữ liệu từ các loại trường input khác nhau

```js
// index.js
import React, { useState } from 'react'
import ReactDOM from 'react-dom'

const options = [
  {
    value: '',
    label: '-- Select Country--',
  },
  {
    value: 'Finland',
    label: 'Finland',
  },
  {
    value: 'Sweden',
    label: 'Sweden',
  },
  {
    value: 'Norway',
    label: 'Norway',
  },
  {
    value: 'Denmark',
    label: 'Denmark',
  },
]

// chuyển options thành danh sách (mảng) các phần tử JSX option

const selectOptions = options.map(({ value, label }) => (
  <option key={label} value={value}>
    {' '}
    {label}
  </option>
))

const App = (props) => {
  const initialState = {
    firstName: '',
    lastName: '',
    email: '',
    title: '',
    country: '',
    tel: '',
    dateOfBirth: '',
    favoriteColor: '',
    weight: '',
    gender: '',
    file: '',
    bio: '',
    skills: {
      html: false,
      css: false,
      javascript: false,
    },
  }
  const [formData, setFormData] = useState(initialState)

  const onChange = (e) => {
    /*
     có thể lấy name và value như: e.target.name, e.target.value
    cũng có thể destructure name và value từ e.target
    const name = e.target.name
    const value = e.target.value
    */
    const { name, value, type, checked } = e.target
    /*
    [variablename] có thể dùng giá trị lưu trong biến làm key cho object, ở đây là key cho state
    */

    if (type === 'checkbox') {
      setFormData({
        ...formData,
        skills: { ...formData.skills, [name]: checked },
      })
    } else if (type === 'file') {
      setFormData({ ...formData, [name]: e.target.files[0] })
    } else {
      setFormData({ ...formData, [name]: value })
    }
  }
  const onSubmit = (e) => {
    /*
     e.preventDefault()
     ngăn hành vi mặc định của form
     cụ thể là làm mới trang
    */
    e.preventDefault()
    const {
      firstName,
      lastName,
      title,
      email,
      tel,
      dateOfBirth,
      favoriteColor,
      weight,
      country,
      gender,
      bio,
      file,
      skills,
    } = formData

    const formattedSkills = []
    for (const key in skills) {
      console.log(key)
      if (skills[key]) {
        formattedSkills.push(key.toUpperCase())
      }
    }
    const data = {
      firstName,
      lastName,
      title,
      email,
      tel,
      dateOfBirth,
      favoriteColor,
      weight,
      country,
      gender,
      bio,
      file,
      skills: formattedSkills,
    }
    /*
     đây là nơi kết nối backend api 
     để gửi dữ liệu lên cơ sở dữ liệu
     */
    console.log(data)
  }

  // truy cập giá trị state bằng destructuring
  const {
    firstName,
    lastName,
    title,
    country,
    email,
    tel,
    dateOfBirth,
    favoriteColor,
    weight,
    gender,
    bio,
  } = formData
  return (
    <div className='App'>
      <h3>Thêm sinh viên</h3>
      <form onSubmit={onSubmit}>
        <div className='row'>
          <div className='form-group'>
            <label htmlFor='firstName'>First Name </label>
            <input
              type='text'
              id='firstName'
              name='firstName'
              value={firstName}
              onChange={onChange}
              placeholder='First Name'
            />
          </div>
          <div className='form-group'>
            <label htmlFor='lastName'>Last Name </label>
            <input
              type='text'
              id='lastName'
              name='lastName'
              value={lastName}
              onChange={onChange}
              placeholder='Last Name'
            />
          </div>
          <div className='form-group'>
            <label htmlFor='title'>Title </label>
            <input
              type='text'
              id='title'
              name='title'
              placeholder='Title'
              value={title}
              onChange={onChange}
            />
          </div>
          <div className='form-group'>
            <label htmlFor='email'>Email </label>
            <input
              type='email'
              id='email'
              name='email'
              value={email}
              onChange={onChange}
              placeholder='Email'
            />
          </div>
        </div>

        <div className='form-group'>
          <label htmlFor='tel'>Telephone </label>
          <input
            type='tel'
            id='tel'
            name='tel'
            value={tel}
            onChange={onChange}
            placeholder='Tel'
          />
        </div>

        <div className='form-group'>
          <label htmlFor='dateOfBirth'>Date of birth </label>
          <input
            type='date'
            id='dateOfBirth'
            name='dateOfBirth'
            value={dateOfBirth}
            onChange={onChange}
            placeholder='Date of Birth'
          />
        </div>
        <div className='form-group'>
          <label htmlFor='favoriteColor'>Favorite Color</label>
          <input
            type='color'
            id='color'
            name='favoriteColor'
            value={favoriteColor}
            onChange={onChange}
            placeholder='Favorite Color'
          />
        </div>
        <div className='form-group'>
          <label htmlFor='weight'>Weight </label>
          <input
            type='number'
            id='weight'
            name='weight'
            value={weight}
            onChange={onChange}
            placeholder='Weight in Kg'
          />
        </div>
        <div>
          <label htmlFor='country'>Country</label> <br />
          <select
            name='country'
            onChange={onChange}
            id='country'
            value={country}
          >
            {selectOptions}
          </select>
        </div>

        <div>
          <p>Gender</p>
          <div>
            <input
              type='radio'
              id='female'
              name='gender'
              value='Female'
              onChange={onChange}
              checked={gender === 'Female'}
            />
            <label htmlFor='female'>Female</label>
          </div>
          <div>
            <input
              id='male'
              type='radio'
              name='gender'
              value='Male'
              onChange={onChange}
              checked={gender === 'Male'}
            />
            <label htmlFor='male'>Male</label>
          </div>
          <div>
            <input
              id='other'
              type='radio'
              name='gender'
              value='Other'
              onChange={onChange}
              checked={gender === 'Other'}
            />
            <label htmlFor='other'>Other</label>
          </div>
        </div>

        <div>
          <p>Chọn kỹ năng của bạn</p>
          <div>
            <input type='checkbox' id='html' name='html' onChange={onChange} />
            <label htmlFor='html'>HTML</label>
          </div>
          <div>
            <input type='checkbox' id='css' name='css' onChange={onChange} />
            <label htmlFor='css'>CSS</label>
          </div>
          <div>
            <input
              type='checkbox'
              id='javascript'
              name='javascript'
              onChange={onChange}
            />
            <label htmlFor='javascript'>JavaScript</label>
          </div>
        </div>
        <div>
          <label htmlFor='bio'>Bio</label> <br />
          <textarea
            id='bio'
            name='bio'
            value={bio}
            onChange={onChange}
            cols='120'
            rows='10'
            placeholder='Viết về bản thân ...'
          />
        </div>

        <div>
          <input type='file' name='file' onChange={onChange} />
        </div>
        <div>
          <button>Submit</button>
        </div>
      </form>
    </div>
  )
}

const rootElement = document.getElementById('root')
ReactDOM.render(<App />, rootElement)
```

## Form Validation (Kiểm tra biểu mẫu)

## Validation là gì?

Validation (kiểm tra hợp lệ) là hành động hoặc quá trình kiểm tra hoặc chứng minh tính hợp lệ hoặc độ chính xác của một thứ gì đó, ở đây là dữ liệu.

## Mục đích của validation

Mục đích chính của validation là lấy dữ liệu mong muốn từ người dùng. Ngoài ra, còn để ngăn chặn người dùng và dữ liệu độc hại.

## Các loại validation

Validation có thể thực hiện ở phía client (khách) hoặc server (máy chủ). Hiện tại, chúng ta dùng React là công nghệ front end nên sẽ dùng client side validation. Validation có thể thực hiện bằng HTML5 built-in validation (kiểm tra sẵn có của HTML5) hoặc bằng JavaScript (sử dụng regular expression - biểu thức chính quy).

Ở đoạn code dưới đây, validation đã được triển khai cho trường đầu tiên. Hãy cố gắng hiểu cách hoạt động. Sự kiện onBlur được dùng để kiểm tra hợp lệ khi input không còn được focus.

```js
// index.js
import React, { useState } from 'react'
import ReactDOM from 'react-dom'

const options = [
  {
    value: '',
    label: '-- Select Country--',
  },
  {
    value: 'Finland',
    label: 'Finland',
  },
  {
    value: 'Sweden',
    label: 'Sweden',
  },
  {
    value: 'Norway',
    label: 'Norway',
  },
  {
    value: 'Denmark',
    label: 'Denmark',
  },
]

// chuyển options thành danh sách (mảng) các phần tử JSX option

const selectOptions = options.map(({ value, label }) => (
  <option key={label} value={value}>
    {' '}
    {label}
  </option>
))

const App = (props) => {
  const initialState = {
    firstName: '',
    lastName: '',
    email: '',
    title: '',
    country: '',
    tel: '',
    dateOfBirth: '',
    favoriteColor: '',
    weight: '',
    gender: '',
    file: '',
    bio: '',
    skills: {
      html: false,
      css: false,
      javascript: false,
    },
    touched: {
      firstName: false,
      lastName: false,
    },
  }
  const [formData, setFormData] = useState(initialState)

  const onChange = (e) => {
    /*
     có thể lấy name và value như: e.target.name, e.target.value
    cũng có thể destructure name và value từ e.target
    const name = e.target.name
    const value = e.target.value
    */
    const { name, value, type, checked } = e.target
    /*
    [variablename] có thể dùng giá trị lưu trong biến làm key cho object, ở đây là key cho state
    */

    if (type === 'checkbox') {
      setFormData({
        ...formData,
        skills: { ...formData.skills, [name]: checked },
      })
    } else if (type === 'file') {
      setFormData({ ...formData, [name]: e.target.files[0] })
    } else {
      setFormData({ ...formData, [name]: value })
    }
  }
  const onSubmit = (e) => {
    /*
     e.preventDefault()
     ngăn hành vi mặc định của form
     cụ thể là làm mới trang
    */
    e.preventDefault()
    const {
      firstName,
      lastName,
      title,
      email,
      tel,
      dateOfBirth,
      favoriteColor,
      weight,
      country,
      gender,
      bio,
      file,
      skills,
    } = formData

    const formattedSkills = []
    for (const key in skills) {
      console.log(key)
      if (skills[key]) {
        formattedSkills.push(key.toUpperCase())
      }
    }
    const data = {
      firstName,
      lastName,
      title,
      email,
      tel,
      dateOfBirth,
      favoriteColor,
      weight,
      country,
      gender,
      bio,
      file,
      skills: formattedSkills,
    }
    /*
     đây là nơi kết nối backend api 
     để gửi dữ liệu lên cơ sở dữ liệu
     */
    console.log(data)
  }
  const onBlur = (e) => {
    const { name } = e.target
    setFormData({ ...formData, touched: { ...formData.touched, [name]: true } })
  }
  const validate = () => {
    // Object để thu thập lỗi và hiển thị trên form
    const errors = {
      firstName: '',
    }

    if (
      (formData.touched.firstName && formData.firstName.length < 3) ||
      (formData.touched.firstName && formData.firstName.length > 12)
    ) {
      errors.firstName = 'First name phải từ 2 đến 12 ký tự'
    }
    return errors
  }

  // truy cập giá trị state bằng destructuring
  const {
    firstName,
    lastName,
    title,
    country,
    email,
    tel,
    dateOfBirth,
    favoriteColor,
    weight,
    gender,
    bio,
  } = formData

  const errors = validate()

  return (
    <div className='App'>
      <h3>Thêm sinh viên</h3>
      <form onSubmit={onSubmit}>
        <div className='row'>
          <div className='form-group'>
            <label htmlFor='firstName'>First Name </label>
            <input
              type='text'
              id='firstName'
              name='firstName'
              value={firstName}
              onChange={onChange}
              onBlur={onBlur}
              placeholder='First Name'
            />
            <br />
            {errors.firstName && <small>{errors.firstName}</small>}
          </div>
          <div className='form-group'>
            <label htmlFor='lastName'>Last Name </label>
            <input
              type='text'
              id='lastName'
              name='lastName'
              value={lastName}
              onChange={onChange}
              placeholder='Last Name'
            />
          </div>
          <div className='form-group'>
            <label htmlFor='title'>Title </label>
            <input
              type='text'
              id='title'
              name='title'
              placeholder='Title'
              value={title}
              onChange={onChange}
            />
          </div>
          <div className='form-group'>
            <label htmlFor='email'>Email </label>
            <input
              type='email'
              id='email'
              name='email'
              value={email}
              onChange={onChange}
              placeholder='Email'
            />
          </div>
        </div>

        <div className='form-group'>
          <label htmlFor='tel'>Telephone </label>
          <input
            type='tel'
            id='tel'
            name='tel'
            value={tel}
            onChange={onChange}
            placeholder='Tel'
          />
        </div>

        <div className='form-group'>
          <label htmlFor='dateOfBirth'>Date of birth </label>
          <input
            type='date'
            id='dateOfBirth'
            name='dateOfBirth'
            value={dateOfBirth}
            onChange={onChange}
            placeholder='Date of Birth'
          />
        </div>
        <div className='form-group'>
          <label htmlFor='favoriteColor'>Favorite Color</label>
          <input
            type='color'
            id='color'
            name='favoriteColor'
            value={favoriteColor}
            onChange={onChange}
            placeholder='Favorite Color'
          />
        </div>
        <div className='form-group'>
          <label htmlFor='weight'>Weight </label>
          <input
            type='number'
            id='weight'
            name='weight'
            value={weight}
            onChange={onChange}
            placeholder='Weight in Kg'
          />
        </div>
        <div>
          <label htmlFor='country'>Country</label> <br />
          <select
            name='country'
            onChange={onChange}
            id='country'
            value={country}
          >
            {selectOptions}
          </select>
        </div>

        <div>
          <p>Gender</p>
          <div>
            <input
              type='radio'
              id='female'
              name='gender'
              value='Female'
              onChange={onChange}
              checked={gender === 'Female'}
            />
            <label htmlFor='female'>Female</label>
          </div>
          <div>
            <input
              id='male'
              type='radio'
              name='gender'
              value='Male'
              onChange={onChange}
              checked={gender === 'Male'}
            />
            <label htmlFor='male'>Male</label>
          </div>
          <div>
            <input
              id='other'
              type='radio'
              name='gender'
              value='Other'
              onChange={onChange}
              checked={gender === 'Other'}
            />
            <label htmlFor='other'>Other</label>
          </div>
        </div>

        <div>
          <p>Chọn kỹ năng của bạn</p>
          <div>
            <input type='checkbox' id='html' name='html' onChange={onChange} />
            <label htmlFor='html'>HTML</label>
          </div>
          <div>
            <input type='checkbox' id='css' name='css' onChange={onChange} />
            <label htmlFor='css'>CSS</label>
          </div>
          <div>
            <input
              type='checkbox'
              id='javascript'
              name='javascript'
              onChange={onChange}
            />
            <label htmlFor='javascript'>JavaScript</label>
          </div>
        </div>
        <div>
          <label htmlFor='bio'>Bio</label> <br />
          <textarea
            id='bio'
            name='bio'
            value={bio}
            onChange={onChange}
            cols='120'
            rows='10'
            placeholder='Viết về bản thân ...'
          />
        </div>

        <div>
          <input type='file' name='file' onChange={onChange} />
        </div>
        <div>
          <button>Submit</button>
        </div>
      </form>
    </div>
  )
}

const rootElement = document.getElementById('root')
ReactDOM.render(<App />, rootElement)
```

# Bài tập

## Bài tập: Level 1

1. Tầm quan trọng của form là gì?
2. Bạn biết bao nhiêu loại input?
3. Kể tên ít nhất bốn thuộc tính của phần tử input
4. Tầm quan trọng của htmlFor là gì?
5. Viết một loại input chưa có trong ví dụ nếu có?
6. Controlled input là gì?
7. Bạn cần gì để viết controlled input?
8. Bạn dùng loại sự kiện nào để lắng nghe thay đổi trên trường input?
9. Giá trị của checkbox khi được chọn là gì?
10. Khi nào dùng onChange, onBlur, onSubmit?
11. Mục đích của việc viết e.preventDefault() trong hàm xử lý submit là gì?
12. Làm thế nào để bind dữ liệu trong React? Ví dụ input đầu tiên là bind dữ liệu trong React.
13. Validation là gì?
14. Loại sự kiện nào dùng để lắng nghe khi input thay đổi?
15. Những loại sự kiện nào dùng để kiểm tra hợp lệ input?

## Bài tập: Level 2

1. Kiểm tra hợp lệ form ở trên (sẽ có ảnh gif hoặc video cung cấp sau). Đầu tiên hãy kiểm tra hợp lệ mà không dùng thư viện, sau đó thử với [validator.js](https://www.npmjs.com/package/validator).

## Bài tập: Level 3

Sắp có ...

🎉 CHÚC MỪNG BẠN ! 🎉

[<< Ngày 21](../21_Introducing_Hooks/21_introducing_hooks.md) | [Ngày 23>>](../23_Fetching_Data_Using_Hooks/23_fetching_data_using_hooks.md)


