变更纪录

| version | date | editor | note |
|:-----------:|:-----------:|:-----------:|:-----------:|
| 1.001 | 2015-10-11 | wangjian |1. 为方便调试，[login&creatbook接口支持传参referer](#referer%E5%8F%82%E6%95%B0%E8%AF%B4%E6%98%8E) 
| | | |2.  添加错误编码表 | 
| | | |3.  sso/login 支持GET调用登录后跳转到工作台 |
| | | |4.  sso/logout 支持传参callback 返回jsonp形式的js | 
| 1.0 | 2015-10-09 | wangjian | 初始化 | 

## 关键词
- **第三方域名** 
  - 调用接口的域名 例如 www.example.com
- **第三方密钥**  
  - 形式如 49b6bfb3efc7a1049261e12345678901  `32位随机字符`
  - 需要通过Epub360开发者中心获取，前期由Epub360提供
  - 域名与密钥一一对应
- **第三方系统**: 让自己的用户，可以免于注册／登录直接使用Epub360
- **用户**：第三方系统已有注册用户

## 用户操作过程

- `用户` 在 `第三方系统` 内，点击 `创建H5`，将直接打开一个H5编辑器
- `用户` 在 `第三方系统` 内，可查看到属于自己的H5作品列表
- `用户` 在 `第三方系统` 内，可基于作品列表，点击功能菜单进行预览、编辑、发布的操作

## 第三方接入过程说明

 **1. 首先将需要访问Epub360系统的用户信息，转换成json格式**

用户信息：

| 参数名称 | 是否必须  | 类型 | 缺省| 描述 |
|:------------:|:------------:|:------:|:------:|:------:|
|guid|是|string||第三方系统内用户唯一ID，一般为user_id|
| expires|否|Timestamp|不过期|用户过期时间， 格式：YYYY-MM-DD HH:MM:SS . 默认为不过期|
|email|否|string||用户的邮箱地址，用户可以接受Epub360的通知|
|display_name|否|string|匿名用户|用户的昵称|
|phone|否|string||用户的手机，用于接收Epub360通知|
| avatar_url |否|string||用户的头像地址，必须以http://或https://开头的url|

demo格式
  ```json
{"guid":1309454729,"display_name":"Example User","email":"example@test.com"}
```
**2. 生成sso加密的token**

  将json用户数据加密成token，授权用户访问Epub360

  1. 使用 `第三方域名` domain （调用Epub360接口的域名）作为密码; 第三方密钥（sso_key）做为salt，使用AES算法加密您的json字符串。
  1. 使用Base64编码加密数据，生成token
  1. 使用url转义token，对token特殊字符处理
  1. 我们写了一些语言调用的demo，注意替换代码中的domain 和 sso_key （注意大小写）

    * ruby
    * php
    * perl
    * [java](https://github.com/21epub/epub360-doc/blob/master/sso/code/epub360_sso.java)
    * C#
    * [python (v2.x)](https://github.com/21epub/epub360-doc/blob/master/sso/code/epub360_sso.py)


**3. 调用方式**

  - 浏览器通过GET或POST方式调用

    - POST ： www.epub360.com/sso/login/
      - 参数：sso=TOKEN
      - 参数：referer=http://www.exmaple.com 注意是包含`http://`的完整url

    - GET:
        - http://www.epub360.com/sso/createbook?sso=TOKEN&referer=http://www.exmaple.com

### referer参数说明
    - 服务器优先获取HTTP_REFERER；没有的情况下从http参数中找`referer`
    - 因此上线后，因为用户调用会带上HTTP_REFERER，不需要传referer参。

## 接口统一规范

 - 数据格式： json
 - 统一调用地址：http://www.epub360.com/sso/xxxx
 - 正确时返回格式如下：
```javascript
{
  "msg": "success", \\提示信息
  "code": 200,  \\返回码 200为正确，其他为错误码
  "data": {      \\返回的数据 
    "numpages": 1,  \\总页数
    "sum": 1,   \\总数
    "page": 1,  \\当前页
    "results": [] \\结果数组 长度可能为0，1，many
  }
}
```
- 错误时返回格式：
```javascript
{
  "msg": "need login", \\错误提示信息
  "code": 403  \\不为200 为错误编码
}
```
   - ERROR CODES

| code | key | note | 
|:-----------:|:--------------:|:--------------:|
| 400 | PARAM_NOT_ACCEPTED | 传参不对 | 
| 401 | NOT_LOGIN | 未登录，请先登录 |
| 402 | PARAM_REQUIRED | 缺少参数 具体参看msg | 
| 403 | FORBIDDEN | 权限不够，具体参看msg |
| 404 | NOT_FOUND | 未找到您的xxx 具体参看msg |

## 接口列表 

| 名称       | 接口          | 描述                                            | 方法    | 参数  | 返回格式 |
|:-----------:|:--------------:|:------------------------------------------|:---------:|:-------:|:------------:|
|登录  |  login  | /sso/login/                        | POST / GET |     sso / referer     |    POST:返回 json  GET： 301到Epub360工作台        |
|注销  |  logout  | /sso/logout/                        | GET |    redirect_to  /  callback  |  redirect_to:301跳转   callback：返回jsonp形式的js     |
|创建H5   |  creatbook  | /sso/createbook/                        | POST or GET |   sso / referer   |   POST 返回json  GET:301跳转到H5编辑界面          |
|作品清单 | list.json      | /sso/list.json     | GET   | size / page         |   json   |
|编辑H5   |  edit            | /sso/book/${book_id}/edit           | GET  |    | 301跳转到H5编辑界面  |
|发布设置 | publish      | /sso/book/${book_id}/publish       | GET |   | 301跳转到H5编辑界面 |
|查看统计 | analytics    |  /sso/book/${book_id}/analytics   | GET |   |    301跳转到H5编辑界面  |

  **list.json**

  ```javascript
{
    "msg": "success",
    "code": 200,
    "data": {
        "numpages": 1,  // 总页数
        "sum": 18,          // 总数
        "page": 1,           // 当前页码
        "results": [
            {
                id: 'sludls',
                title: '小肥羊春季促销', // H5作品标题
                description: '', // 描述信息
                picture: 'http://qn.media.epub360.commedia/book/cover/5cd8fb739f231f8ca474620049033681_origin.jpg', // H5封面
                size: '5.1M',
                count: 1936, // PV
                url:'http://www.epub360.com/manage/book/sludls',
                operation:{
                    edit:'http://www.epub360.com/sso/book/sludls/edit',
                    publish:'http://www.epub360.com/sso/book/sludls/publish',
                    analytics:'http://www.epub360.com/sso/book/sludls/analytics'
                }
            }
        ]
    }
}
```