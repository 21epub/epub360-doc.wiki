
**第三方系统**: 需要让自己的用户，可以免于注册／登录直接使用Epub360

**用户**：第三方系统已有注册用户

## 用户操作过程

- `用户` 在 `第三方系统` 内，点击 `创建H5`，将直接打开一个H5编辑器
- `用户` 在 `第三方系统` 内，可查看到属于自己的H5作品列表
- `用户` 在 `第三方系统` 内，可基于作品列表，点击功能菜单进行预览、编辑、发布的操作

## 接口统一规范

 - 数据格式： json
 - 统一调用地址：http://www.epub360.com/sso/xxxx
 - 正确时返回格式如下：
```json
{
  "msg": "success",
  "code": 200,
  "data": {
    "numpages": 1,
    "sum": 1,
    "page": 1,
    "results": []
  }
}
```
- 错误时返回格式：
```json
{
  "msg": "need login",
  "code": 403
}
```

## 准备工作
- **第三方域名** 
  - 例如 www.example.com
- **第三方密钥**  
  - 形式如 49b6bfb3efc7a1049261e12345678901  ｀32位随机字符
  - 需要通过Epub360开发者中心获取，前期由Epub360提供
  - 域名与密钥一一对应

## 第三方接入过程说明

1. 首先将需要访问Epub360系统的用户信息，转换成json格式:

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
2. 按要求完成加密，生成token

3. 登录方式

  3.1 浏览器通过GET或POST方式登录

    POST ： www.epub360.com/sso/login/
    参数：sso=TOKEN

  3.2 在操作过程中，通过附加参数的方式，如

        http://www.epub360.com/sso/createbook?sso=TOKEN

4. 常规API ( /sso/{method}  | /sso/book/{method})
 
  | 名称       | 接口          | 描述                                            | 方法    | 参数  | 返回样例 |
  |:-----------:|:--------------:|:------------------------------------------|:---------:|:-------:|:------------:|
  |创建H5   |  creatbook  | /sso/createbook/                        | POST |           |                 |
  |作品清单 | list.json      | /sso/list.json                               | GET   | size / page         |                 |
  |编辑H5   |  edit            | /sso/book/${book_id}/edit           | GET  |           |                 |
  |发布设置 | publish      | /sso/book/${book_id}/publish       | GET |           |                 |
  |查看统计 | analytics    |  /sso/book/${book_id}/analytics   | GET |           |                 |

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

# 用户数据

