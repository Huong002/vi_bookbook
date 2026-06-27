3. Giới thiệu không chính thức về Python  
Trong các ví dụ sau, đầu vào và đầu ra được phân biệt bởi sự xuất hiện hoặc không xuất hiện của dấu nhắc (>>> và …): để lặp lại ví dụ, bạn phải nhập mọi thứ sau dấu nhắc khi dấu nhắc xuất hiện; các dòng không bắt đầu bằng dấu nhắc là kết quả đầu ra từ trình thông dịch. Lưu ý rằng dấu nhắc phụ xuất hiện một mình trên một dòng trong ví dụ nghĩa là bạn phải nhập một dòng trống; điều này dùng để kết thúc một lệnh nhiều dòng.

Bạn có thể sử dụng nút “Copy” (xuất hiện ở góc trên bên phải khi di chuột hoặc chạm vào ví dụ mã), nút này sẽ loại bỏ dấu nhắc và bỏ qua kết quả đầu ra, để sao chép và dán các dòng đầu vào vào trình thông dịch của bạn.

Nhiều ví dụ trong tài liệu này, ngay cả những ví dụ nhập tại dấu nhắc tương tác, đều có chú thích. Chú thích trong Python bắt đầu bằng ký tự thăng # và kéo dài đến hết dòng vật lý. Một chú thích có thể xuất hiện ở đầu dòng hoặc sau khoảng trắng hoặc mã, nhưng không được nằm trong chuỗi ký tự. Ký tự thăng trong chuỗi ký tự chỉ là một ký tự thăng. Vì chú thích dùng để làm rõ mã và không được Python diễn giải, bạn có thể bỏ qua chúng khi nhập ví dụ.

Một số ví dụ:

# this is the first comment
spam = 1  # and this is the second comment
        # ... and now a third!
text = "# This is not a comment because it's inside quotes."
3.1. Sử dụng Python như một máy tính  
Hãy thử một số lệnh Python đơn giản. Khởi động trình thông dịch và chờ dấu nhắc chính >>>. (Không mất nhiều thời gian.)

3.1.1. Số  
Trình thông dịch hoạt động như một máy tính đơn giản: bạn có thể nhập một biểu thức và nó sẽ trả về giá trị. Cú pháp biểu thức rất đơn giản: các toán tử +, -, * và / dùng để thực hiện phép toán; dấu ngoặc đơn (()) dùng để nhóm. Ví dụ:

2 + 2
4
50 - 5*6
20
(50 - 5*6) / 4
5.0
8 / 5  # division always returns a floating-point number
1.6
Các số nguyên (ví dụ: 2, 4, 20) có kiểu int, các số có phần thập phân (ví dụ: 5.0, 1.6) có kiểu float. Chúng ta sẽ tìm hiểu thêm về các kiểu số sau trong hướng dẫn.

Phép chia (/) luôn trả về kiểu float. Để chia lấy phần nguyên và nhận kết quả kiểu int, bạn có thể dùng toán tử //; để lấy phần dư, dùng %:

17 / 3  # classic division returns a float
5.666666666666667

17 // 3  # floor division discards the fractional part
5
17 % 3  # the % operator returns the remainder of the division
2
5 * 3 + 2  # floored quotient * divisor + remainder
17
Với Python, bạn có thể dùng toán tử ** để tính lũy thừa [1]:

5 ** 2  # 5 squared
25
2 ** 7  # 2 to the power of 7
128
Dấu bằng (=) dùng để gán giá trị cho biến. Sau đó, không có kết quả nào được hiển thị trước dấu nhắc tiếp theo:

width = 20
height = 5 * 9
width * height
900
Nếu một biến chưa được “định nghĩa” (gán giá trị), cố gắng sử dụng nó sẽ gây ra lỗi:

n  # try to access an undefined variable
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
NameError: name 'n' is not defined
Python hỗ trợ đầy đủ số thực; các toán tử với toán hạng kiểu hỗn hợp sẽ chuyển số nguyên thành số thực:

4 * 3.75 - 1
14.0
Ở chế độ tương tác, biểu thức cuối cùng được in ra sẽ được gán cho biến _. Điều này có nghĩa là khi bạn dùng Python như máy tính bàn, bạn có thể tiếp tục phép tính dễ dàng, ví dụ:

tax = 12.5 / 100
price = 100.50
price * tax
12.5625
price + _
113.0625
round(_, 2)
113.06
Biến này nên được coi là chỉ đọc bởi người dùng. Không nên gán giá trị cho nó — bạn sẽ tạo ra một biến cục bộ độc lập cùng tên, che khuất biến tích hợp với hành vi đặc biệt.

Ngoài int và float, Python còn hỗ trợ các kiểu số khác như Decimal và Fraction. Python cũng hỗ trợ số phức tích hợp, dùng hậu tố j hoặc J để chỉ phần ảo (ví dụ: 3+5j).

3.1.2. Văn bản  
Python có thể xử lý văn bản (được biểu diễn bởi kiểu str, gọi là “chuỗi”) cũng như số. Điều này bao gồm ký tự “!”, từ “rabbit”, tên “Paris”, câu “Got your back.”, v.v. “Yay! :)”. Chúng có thể được đặt trong dấu nháy đơn ('...') hoặc dấu nháy kép ("...") với kết quả như nhau [2].

'spam eggs'  # single quotes
'spam eggs'
"Paris rabbit got your back :)! Yay!"  # double quotes
'Paris rabbit got your back :)! Yay!'
'1975'  # digits and numerals enclosed in quotes are also strings
'1975'
Để đặt dấu nháy trong chuỗi, ta cần “escape” nó bằng cách thêm \ phía trước. Hoặc có thể dùng loại dấu nháy khác:

'doesn\'t'  # use \' to escape the single quote...
"doesn't"
"doesn't"  # ...or use double quotes instead
"doesn't"
'"Yes," they said.'
'"Yes," they said.'
"\"Yes,\" they said."
'"Yes," they said.'
'"Isn\'t," they said.'
'"Isn\'t," they said.'
Trong shell Python, định nghĩa chuỗi và chuỗi đầu ra có thể khác nhau. Hàm print() tạo ra đầu ra dễ đọc hơn, bằng cách bỏ dấu nháy bao quanh và in các ký tự đặc biệt:

s = 'First line.\nSecond line.'  # \n means newline
s  # without print(), special characters are included in the string
'First line.\nSecond line.'
print(s)  # with print(), special characters are interpreted, so \n produces new line
First line.
Second line.
Nếu bạn không muốn các ký tự bắt đầu bằng \ được hiểu là ký tự đặc biệt, bạn có thể dùng chuỗi thô bằng cách thêm r trước dấu nháy đầu tiên:

print('C:\some\name')  # here \n means newline!
C:\some
ame
print(r'C:\some\name')  # note the r before the quote
C:\some\name
Có một điểm tinh tế với chuỗi thô: chuỗi thô không thể kết thúc bằng số lẻ ký tự \; xem mục FAQ để biết thêm thông tin và cách xử lý.

Chuỗi ký tự có thể kéo dài nhiều dòng. Một cách là dùng dấu nháy ba: """...""" hoặc '''...'''. Ký tự xuống dòng sẽ tự động được thêm vào chuỗi, nhưng có thể loại bỏ bằng cách thêm \ ở cuối dòng. Trong ví dụ sau, dòng xuống đầu tiên không được thêm vào:

print("""\
Usage: thingy [OPTIONS]
    -h                        Display this usage message
    -H hostname               Hostname to connect to
""")
Usage: thingy [OPTIONS]
    -h                        Display this usage message
    -H hostname               Hostname to connect to


Chuỗi có thể được nối (ghép lại) bằng toán tử +, và lặp lại bằng *:

# 3 times 'un', followed by 'ium'
3 * 'un' + 'ium'
'unununium'
Hai hoặc nhiều chuỗi ký tự (tức là các chuỗi đặt giữa dấu nháy) liền nhau sẽ tự động được nối lại.

'Py' 'thon'
'Python'
Tính năng này đặc biệt hữu ích khi bạn muốn chia nhỏ chuỗi dài:

text = ('Put several strings within parentheses '
      'to have them joined together.')
text
'Put several strings within parentheses to have them joined together.'
Tuy nhiên, điều này chỉ áp dụng với hai chuỗi ký tự, không áp dụng với biến hoặc biểu thức:

prefix = 'Py'
prefix 'thon'  # can't concatenate a variable and a string literal
  File "<stdin>", line 1
   prefix 'thon'
         ^^^^^^
SyntaxError: invalid syntax
('un' * 3) 'ium'
  File "<stdin>", line 1
   ('un' * 3) 'ium'
            ^^^^^
SyntaxError: invalid syntax
Nếu muốn nối biến hoặc biến với chuỗi ký tự, hãy dùng +:

prefix + 'thon'
'Python'
Chuỗi có thể được truy cập theo chỉ số (subscript), ký tự đầu tiên có chỉ số 0. Không có kiểu ký tự riêng biệt; một ký tự chỉ là chuỗi có độ dài một:

word = 'Python'
word[0]  # character in position 0
'P'
word[5]  # character in position 5
'n'
Chỉ số cũng có thể là số âm, để đếm từ phải sang trái:

word[-1]  # last character
'n'
word[-2]  # second-last character
'o'
word[-6]
'P'
Lưu ý rằng -0 giống như 0, chỉ số âm bắt đầu từ -1.

Ngoài truy cập theo chỉ số, còn có thể cắt chuỗi (slicing). Truy cập theo chỉ số dùng để lấy ký tự riêng lẻ, còn slicing dùng để lấy chuỗi con:

word[0:2]  # characters from position 0 (included) to 2 (excluded)
'Py'
word[2:5]  # characters from position 2 (included) to 5 (excluded)
'tho'
Chỉ số cắt chuỗi có giá trị mặc định hữu ích; nếu bỏ qua chỉ số đầu thì mặc định là 0, bỏ qua chỉ số cuối thì mặc định là độ dài chuỗi.

word[:2]   # character from the beginning to position 2 (excluded)
'Py'
word[4:]   # characters from position 4 (included) to the end
'on'
word[-2:]  # characters from the second-last (included) to the end
'on'
Lưu ý rằng điểm bắt đầu luôn được bao gồm, điểm kết thúc luôn bị loại trừ. Điều này đảm bảo rằng s[:i] + s[i:] luôn bằng s:

word[:2] + word[2:]
'Python'
word[:4] + word[4:]
'Python'
Một cách để nhớ cách hoạt động của slicing là nghĩ rằng chỉ số chỉ vào giữa các ký tự, cạnh trái của ký tự đầu tiên là 0. Khi đó cạnh phải của ký tự cuối cùng trong chuỗi n ký tự có chỉ số n, ví dụ:

 +---+---+---+---+---+---+
 | P | y | t | h | o | n |
 +---+---+---+---+---+---+
 0   1   2   3   4   5   6
-6  -5  -4  -3  -2  -1
Hàng đầu tiên là vị trí chỉ số 0…6 trong chuỗi; hàng thứ hai là chỉ số âm tương ứng. Phần cắt từ i đến j gồm tất cả ký tự giữa các cạnh được đánh số i và j.

Với chỉ số không âm, độ dài của phần cắt là hiệu của hai chỉ số, nếu cả hai đều nằm trong phạm vi. Ví dụ, độ dài của word[1:3] là 2.

Nếu dùng chỉ số quá lớn sẽ gây lỗi:

word[42]  # the word only has 6 characters
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
IndexError: string index out of range
Tuy nhiên, chỉ số cắt chuỗi vượt phạm vi sẽ được xử lý nhẹ nhàng:

word[4:42]
'on'
word[42:]
''
Chuỗi trong Python không thể thay đổi — chúng là immutable. Do đó, gán giá trị cho vị trí chỉ số trong chuỗi sẽ gây lỗi:

word[0] = 'J'
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
TypeError: 'str' object does not support item assignment
word[2:] = 'py'
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
TypeError: 'str' object does not support item assignment
Nếu bạn cần chuỗi khác, hãy tạo chuỗi mới:

'J' + word[1:]
'Jython'
word[:2] + 'py'
'Pypy'
Hàm tích hợp len() trả về độ dài chuỗi:

s = 'supercalifragilisticexpialidocious'
len(s)
34
Xem thêm  
Kiểu chuỗi văn bản — str  
Chuỗi là ví dụ về kiểu dữ liệu tuần tự, và hỗ trợ các thao tác chung của kiểu này.

Phương thức chuỗi  
Chuỗi hỗ trợ nhiều phương thức để biến đổi và tìm kiếm cơ bản.

f-strings  
Chuỗi ký tự có biểu thức nhúng.

Cú pháp định dạng chuỗi  
Thông tin về định dạng chuỗi với str.format().

Định dạng chuỗi kiểu printf  
Các phép định dạng cũ khi chuỗi là toán hạng bên trái của toán tử % được mô tả chi tiết hơn tại đây.

3.1.3. Danh sách  
Python có một số kiểu dữ liệu tổng hợp, dùng để nhóm các giá trị khác lại với nhau. Kiểu linh hoạt nhất là danh sách, có thể viết dưới dạng các giá trị phân tách bằng dấu phẩy (item) trong dấu ngoặc vuông. Danh sách có thể chứa các phần tử khác kiểu, nhưng thường các phần tử cùng kiểu.

squares = [1, 4, 9, 16, 25]
squares
[1, 4, 9, 16, 25]
Giống như chuỗi (và các kiểu tuần tự tích hợp khác), danh sách có thể truy cập theo chỉ số và cắt chuỗi:

squares[0]  # indexing returns the item
1
squares[-1]
25
squares[-3:]  # slicing returns a new list
[9, 16, 25]
Danh sách cũng hỗ trợ các phép toán như nối:

squares + [36, 49, 64, 81, 100]
[1, 4, 9, 16, 25, 36, 49, 64, 81, 100]
Khác với chuỗi, vốn là immutable, danh sách là kiểu mutable, tức là có thể thay đổi nội dung:

cubes = [1, 8, 27, 65, 125]  # something's wrong here
4 ** 3  # the cube of 4 is 64, not 65!
64
cubes[3] = 64  # replace the wrong value
cubes
[1, 8, 27, 64, 125]
Bạn cũng có thể thêm phần tử mới vào cuối danh sách bằng phương thức list.append() (sẽ tìm hiểu thêm về phương thức sau):

cubes.append(216)  # add the cube of 6
cubes.append(7 ** 3)  # and the cube of 7
cubes
[1, 8, 27, 64, 125, 216, 343]
Gán đơn giản trong Python không sao chép dữ liệu. Khi bạn gán một danh sách cho biến, biến đó tham chiếu đến danh sách hiện có. Mọi thay đổi bạn thực hiện với danh sách qua một biến sẽ được thấy qua tất cả biến khác cùng tham chiếu đến nó:

rgb = ["Red", "Green", "Blue"]
rgba = rgb
id(rgb) == id(rgba)  # they reference the same object
True
rgba.append("Alph")
rgb
["Red", "Green", "Blue", "Alph"]
Tất cả các phép cắt danh sách trả về một danh sách mới chứa các phần tử yêu cầu. Điều này có nghĩa là phép cắt sau trả về bản sao nông của danh sách:

correct_rgba = rgba[:]
correct_rgba[-1] = "Alpha"
correct_rgba
["Red", "Green", "Blue", "Alpha"]
rgba
["Red", "Green", "Blue", "Alph"]
Gán cho phần cắt cũng có thể thực hiện, và điều này có thể thay đổi kích thước danh sách hoặc xóa hoàn toàn:

letters = ['a', 'b', 'c', 'd', 'e', 'f', 'g']
letters
['a', 'b', 'c', 'd', 'e', 'f', 'g']
# replace some values
letters[2:5] = ['C', 'D', 'E']
letters
['a', 'b', 'C', 'D', 'E', 'f', 'g']
# now remove them
letters[2:5] = []
letters
['a', 'b', 'f', 'g']
# clear the list by replacing all the elements with an empty list
letters[:] = []
letters
[]
Hàm tích hợp len() cũng áp dụng cho danh sách:

letters = ['a', 'b', 'c', 'd']
len(letters)
4
Có thể lồng danh sách (tạo danh sách chứa danh sách khác), ví dụ:

a = ['a', 'b', 'c']
n = [1, 2, 3]
x = [a, n]
x
[['a', 'b', 'c'], [1, 2, 3]]
x[0]
['a', 'b', 'c']
x[0][1]
'b'
3.2. Những bước đầu tiên hướng tới lập trình  
Tất nhiên, chúng ta có thể dùng Python cho các tác vụ phức tạp hơn là cộng hai số. Ví dụ, chúng ta có thể viết một dãy con ban đầu của chuỗi Fibonacci như sau:

# Fibonacci series:
# the sum of two elements defines the next
a, b = 0, 1
while a < 10:
   print(a)
   a, b = b, a+b

0
1
1
2
3
5
8
Ví dụ này giới thiệu một số tính năng mới.

Dòng đầu tiên là phép gán nhiều biến: các biến a và b đồng thời nhận giá trị mới 0 và 1. Ở dòng cuối cùng, điều này lại được sử dụng, cho thấy rằng các biểu thức bên phải đều được đánh giá trước khi thực hiện bất kỳ phép gán nào. Các biểu thức bên phải được đánh giá từ trái sang phải.

Vòng lặp while thực hiện miễn là điều kiện (ở đây: a < 10) còn đúng. Trong Python, giống như C, mọi giá trị số nguyên khác 0 đều là đúng; 0 là sai. Điều kiện cũng có thể là chuỗi hoặc danh sách, thực tế là bất kỳ kiểu tuần tự nào; mọi thứ có độ dài khác 0 là đúng, chuỗi rỗng là sai. Kiểm tra trong ví dụ là phép so sánh đơn giản. Các toán tử so sánh chuẩn được viết giống như trong C: < (nhỏ hơn), > (lớn hơn), == (bằng), <= (nhỏ hơn hoặc bằng), >= (lớn hơn hoặc bằng) và != (không bằng).

Thân vòng lặp được thụt lề: thụt lề là cách Python nhóm các lệnh. Ở dấu nhắc tương tác, bạn phải nhập tab hoặc khoảng trắng cho mỗi dòng thụt lề. Thực tế bạn sẽ chuẩn bị đầu vào phức tạp hơn cho Python bằng trình soạn thảo văn bản; tất cả trình soạn thảo tốt đều có chức năng tự động thụt lề. Khi nhập một câu lệnh tổng hợp tương tác, phải theo sau bằng một dòng trống để báo hiệu kết thúc (vì trình phân tích cú pháp không thể đoán khi nào bạn nhập xong). Lưu ý rằng mỗi dòng trong khối lệnh phải thụt lề cùng mức.

Hàm print() ghi giá trị của các đối số được truyền vào. Nó khác với việc chỉ ghi biểu thức bạn muốn ghi (như đã làm ở ví dụ máy tính) ở cách xử lý nhiều đối số, số thực và chuỗi. Chuỗi được in ra không có dấu nháy, và một khoảng trắng được chèn giữa các phần tử, giúp bạn định dạng đẹp, ví dụ:

i = 256*256
print('The value of i is', i)
The value of i is 65536
Tham số từ khóa end có thể dùng để tránh xuống dòng sau khi in, hoặc kết thúc đầu ra bằng chuỗi khác:

a, b = 0, 1
while a < 1000:
   print(a, end=',')
   a, b = b, a+b

0,1,1,2,3,5,8,13,21,34,55,89,144,233,377,610,987,
Chú thích cuối trang

[1]  
Vì ** có độ ưu tiên cao hơn -, -3**2 sẽ được hiểu là -(3**2) và kết quả là -9. Để tránh điều này và nhận kết quả là 9, bạn có thể dùng (-3)**2.

[2]  
Khác với các ngôn ngữ khác, các ký tự đặc biệt như \n đều có ý nghĩa giống nhau với cả dấu nháy đơn ('...') và dấu nháy kép ("..."). Điểm khác biệt duy nhất là với dấu nháy đơn bạn không cần escape " (nhưng phải escape \'), và ngược lại.

