# cookie

## Description
A simple login service that uses cookies to manage authentication status.

If you successfully log in with an admin account, you can obtain a flag.

## Analysis
Khi truy cập vào trang chủ, hàm _index()_ sẽ kiểm tra nếu cookie có _username="admin"_ sẽ trả về flag, ngược lại sẽ thông báo "you are not admin".
```python
@app.route('/')
def index():
    username = request.cookies.get('username', None)
    if username:
        return render_template('index.html', text=f'Hello {username}, {"flag is " + FLAG if username == "admin" else "you are not admin"}')
    return render_template('index.html')
```

Ở phần _login()_, khi người dùng nhập vào username và password hệ thống sẽ kiểm tra, nếu đúng cả username và password thì set cookie thành username người dùng nhập vào.
```python
@app.route('/login', methods=['GET', 'POST'])
def login():
    if request.method == 'GET':
        return render_template('login.html')
    elif request.method == 'POST':
        username = request.form.get('username')
        password = request.form.get('password')
        try:
            pw = users[username]
        except:
            return '<script>alert("not found user");history.go(-1);</script>'
        if pw == password:
            resp = make_response(redirect(url_for('index')) )
            resp.set_cookie('username', username)
            return resp 
        return '<script>alert("wrong password");history.go(-1);</script>'
```

Hiện tại hệ thống đã cung cấp 1 user có thể đăng nhập là _guest:guest_, còn user admin không cung cấp mật khẩu.
```python
users = {
    'guest': 'guest',
    'admin': FLAG
}
```

## Idea
- Khi login thành công sẽ được chuyển hướng về trang chủ và check cookie, vì vậy không nhất thiết phải login bằng user admin mà chỉ cần sửa lại cookie sau khi login thành công bằng user guest ta sẽ có flag.
- Sử dụng payload javascript sửa cookie thành _username="admin"_ sau đó load lại trang ta sẽ có flag.

![](images/1.png)

## Payload
```javascript
document.cookie = "username=admin";
```

## Flag
```
DH{7952074b69ee388ab45432737f9b0c56}
```
![](images/flag.png)


