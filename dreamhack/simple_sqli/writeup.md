# simple-sqli

## Description
This is a login service.

Obtain a flag through an SQL INJECTION vulnerability. The flag is in flag.txt, in the FLAG variable.

## Analysis
Challenge cung cấp 1 website cho phép nhập userid và password.
![](images/1.png)

Logic xử lí khi nhập _userid_ và _password_ ở hàm ```login()```: sau khi nhập _userid_ và _password_ thì hệ thống sẽ gửi 1 câu lệnh sql tới database lấy các bản ghi có _userid_ và _userpassword_ tương ứng:
- Nếu tồn tại ít nhất 1 tuple được trả về và _userid="admin"_ sẽ xuất flag.
- Ngược lại nếu không tồn tại bất kì bản ghi nào thì return và xuất "wrong".

```python
@app.route('/login', methods=['GET', 'POST'])
def login():
    if request.method == 'GET':
        return render_template('login.html')
    else:
        userid = request.form.get('userid')
        userpassword = request.form.get('userpassword')
        res = query_db(f'select * from users where userid="{userid}" and userpassword="{userpassword}"')
        if res:
            userid = res[0]
            if userid == 'admin':
                return f'hello {userid} flag is {FLAG}'
            return f'<script>alert("hello {userid}");history.go(-1);</script>'
        return '<script>alert("wrong");history.go(-1);</script>'
```

## Idea
- Vì điều kiện để xuất flag chỉ yêu cầu _userid="admin"_ mà không quan tâm password, ta chỉ cần lấy tất cả tuple có _userid="admin"_. Câu lệnh sql gửi cho database xử lí sẽ truyền trực tiếp tham số _userid_ và _userpassword_ không qua xử lí, có thể lợi dụng lỗ hổng này -> Chỉ cần nhập _userid_ sao cho có thể comment toàn bộ phần nhập password.
- Nhập _userid=``admin"--``_ (password nhập gì cũng được) câu lệnh sql gửi đi sẽ trở thành ``select * from users where userid="admin"--" and userpassword="{userpassword}"``, lúc này toàn bộ phần password đã bị comment, tương ứng với câu lệnh ``sql select * from users where userid="admin"``. Thoả điều kiện lấy toàn bộ tuple có _userid="admin"_ sẽ có flag.

![](images/2.png)

## Payload
```sql
admin"--
```

## Flag
```
DH{c1126c8d35d8deaa39c5dd6fc8855ed0}
```
![](images/flag.png)

