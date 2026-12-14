# ModelScope 列表与下载接口分析 | AList 只读驱动

依据 AI-Hobbyist/modelscope 的 master 提交 `d5e038e15ac9166ba23091c07265b165b8b5543e`、ModelScope 1.40.3 和 modelscope-hub 0.7.3。本文根据源码整理，未向 ModelScope 发起在线请求。示例展示 SDK 的构造方式，服务端返回、权限和跳转仍需联调。

## 1. 挂载方式与可选鉴权

**公开仓库只需填写仓库链接。** 建议驱动将 `repo_url` 和 `api_token` 分开配置。链接决定挂载哪个仓库，Token 决定使用哪个身份访问。两种身份共用同一个挂载入口。

### 直接挂载仓库链接

| repo_url 示例 | 解析结果 | 挂载根目录 |
|---|---|---|
| `https://modelscope.cn/models/Qwen/Qwen2.5-7B-Instruct` | 模型 `Qwen/Qwen2.5-7B-Instruct` | 该模型的文件和子目录 |
| `https://www.modelscope.cn/datasets/AI-ModelScope/Alpaca-GPT4-Data-Zh` | 数据集 `AI-ModelScope/Alpaca-GPT4-Data-Zh` | 该数据集的文件和子目录 |

1. 解析 HTTPS 仓库首页链接，从路径 `/{models或datasets}/{owner}/{name}` 提取类型、所有者和仓库名，无需重复填写。允许末尾斜杠，忽略查询和片段。只接受 `modelscope.cn` 和 `www.modelscope.cn`，拒绝带用户信息、非默认端口、路径穿越或额外路径段的链接。使用可信 API 地址重新构造请求。
2. **Token 留空** 时跳过登录和 `/users/me`，列目录和下载都不带 Authorization 或 Cookie，也不继承服务器上的其他账号凭据。若仓库要求登录或审批，提示用户配置有权访问的 Token。
3. **填写 Token** 时按第 5 节验证身份，再以该身份读仓库。公开仓库同样允许填写 Token。清空后应清除原有会话和缓存，恢复匿名访问。
4. 直接调用第 3 节的文件树接口，默认版本为 `master`，可用 `revision` 覆盖。挂载点直接展示仓库内容，跳过第 2 节的搜索和列表分页。文件下载见第 4 节。

### 按用户或组织浏览多个仓库

未填写 `repo_url` 时可按配置的 owner 列表浏览，Token 同样选填。若同时配置链接和 owner 列表，建议优先使用链接，仅展示指定仓库。

这两层都用 **GET，无 JSON 请求体**。新版 OpenAPI 负责发现仓库，旧版 API 负责浏览文件和下载。两组接口的参数大小写不同。以下采用独立 Hub SDK 默认地址 `https://modelscope.cn`，建议允许配置站点地址。

| AList 路径示例 | 操作 | 数据来源 |
|---|---|---|
| `/` | 显示 models 和 datasets | 插件生成 |
| `/models/`、`/datasets/` | 显示已配置的用户或组织 | 插件配置的 owner 列表 |
| `/models/Qwen/` | 列出 Qwen 的模型 | OpenAPI 模型列表 |
| `/datasets/modelscope/` | 列出该组织的数据集 | OpenAPI 数据集列表 |
| `/models/Qwen/Qwen2.5-7B-Instruct/` | 浏览仓库根目录 | 旧版文件列表 |
| 仓库内的文件 | 获取下载地址 | 旧版下载接口 |

全站搜索有结果窗口限制，不能保证用翻页列完所有仓库。

## 2. 获取模型和数据集列表

可直接用于联调的公开查询示例如下。

```bash
curl -fsSG 'https://modelscope.cn/openapi/v1/models' \
  --data-urlencode 'owner=Qwen' --data-urlencode 'page_number=1' --data-urlencode 'page_size=20'

curl -fsSG 'https://modelscope.cn/openapi/v1/datasets' \
  --data-urlencode 'owner=modelscope' --data-urlencode 'search=chinese' \
  --data-urlencode 'sort=downloads' --data-urlencode 'page_number=1' --data-urlencode 'page_size=20'
```

| 查询参数 | 说明 |
|---|---|
| owner | 可选，用户或组织。兼容层的 owner_or_group 映射到这里 |
| search、sort | 可选，关键词和排序。仓库测试以 downloads 为例 |
| page_number、page_size | 页码从 1 开始，SDK 兼容层每页上限 50 |
| task、license | 两类仓库均支持的过滤字段 |
| library、model_type、custom_tag、deploy | 模型专用过滤字段 |

SDK 检查 `page_number × page_size ≤ 3000`。每页 50 条最多请求到第 60 页。建议按类型和仓库 ID 去重，遇到空页、已取满总数或重复页时停止。达到窗口上限仍有更多结果时，提示缩小查询范围，避免把部分结果当成完整目录。

**解析顺序** 先解开 `data` 或 `Data`，无包装时使用原对象。读取 `models` 或 `datasets` 数组及 `total_count`、`page_number`、`page_size`。SDK 也兼容 `Models`、`Datasets`、`TotalCount` 等写法。若只有字符串 `id`，按第一个斜杠拆成 owner 和 name。旧版字段可用 `Path` 或 `Owner` 加 `Name`。不要将数字 ID 当作仓库路径。

若登录后发现私有数据集缺失，SDK 还提供 `GET /api/v1/datasets?owner=OWNER&PageNumber=1&PageSize=50`。它从顶层读取 `Data` 数组和 `TotalCount`，适合核对当前账号有权访问的数据集。

## 3. 浏览仓库内部

```http
GET /api/v1/models/{owner}/{name}/repo/files?Revision=master&Recursive=False
GET /api/v1/datasets/{owner}/{name}/repo/tree?Revision=master&Recursive=False
```

根目录省略 `Root`。进入子目录时追加 `&Root=子目录相对路径`，按查询参数编码。默认版本为 master，建议允许覆盖。AList 的 List 优先只取当前层。

- 模型接口无分页，SDK 标注返回达到 3000 项时可能被截断。递归模式可以逐目录重查，单层本身达到上限则应提示可能缺项。
- 数据集的 SDK 非递归调用只取一页。已在源码确认的分页方式为 `Recursive=True&PageNumber=1&PageSize=200`，可配合 Root 逐页获取子树。非递归分页需在线验证。大仓库应避免每次打开目录都遍历整棵树。
- 先解开 `Data`，兼容直接数组或对象内的 `Files`、`files`。若返回错误或格式未知，应报告错误，避免缓存为空目录。

| SDK 文件字段 | AList 映射建议 |
|---|---|
| Path，缺失时 Name | 保留完整仓库相对路径，显示最后一段 |
| Type | tree 为目录，blob 为文件 |
| Size | 文件字节数，使用 64 位整数 |
| CommittedDate | 修改时间，联调确认格式后转换 |
| Sha256、BlobId | 分别保留校验值和对象标识，不能混用 |

## 4. 获取下载链接

```http
GET /api/v1/models/{owner}/{name}/repo?Revision=master&FilePath=README.md
GET /api/v1/datasets/{owner}/{name}/repo?Revision=master&FilePath=data%2Ftrain.jsonl
```

Go 实现中分别对 owner、name 做路径段转义，用 `url.Values.Encode()` 编码 Revision 和完整 FilePath，避免中文、空格、加号或井号破坏链接。下载使用仓库相对路径，不带 AList 虚拟前缀。

## 5. 可选的 ModelScope 鉴权与 AList 访问控制

**可以支持 API Token 鉴权。** 建议每个挂载配置一个可选的 `api_token` 密钥字段，优先使用只读令牌。留空时匿名访问公开资源，填写后由 AList 服务端以令牌所属账号访问。普通列表、文件树和下载无需先执行登录请求，也无需用户复制浏览器 Cookie。

### 挂载时验证身份

以下为 SDK 0.7.3 向本站发送的请求示意。所有 `<token>` 均代表同一枚 ModelScope API Token。SDK 会从令牌生成 Cookie，示例展示完整行为，未单独验证各 Cookie 是否必需。

```http
GET /openapi/v1/users/me HTTP/1.1
Host: modelscope.cn
Authorization: Bearer <token>
Cookie: m_session_id=<token>; modelscope_session=<token>
```

有令牌时检查 HTTP 状态和返回的用户对象。账号标识优先读取 `preferred_username`，兼容旧字段 `Username`。该接口不返回令牌权限等级。随后用目标仓库的文件树请求验证实际读取权限。公开列表匿名也能成功，因此单靠列表响应无法验证令牌。显式配置的令牌失败时应报告错误，避免静默退回匿名模式。

### List 和 Link 如何带凭据

模型、数据集的 OpenAPI 列表沿用上面的请求头。旧版文件树及下载请求按 SDK 的旧版客户端使用以下格式，数据集同理。

```http
GET /api/v1/models/{owner}/{name}/repo/files?Revision=master&Recursive=False HTTP/1.1
Host: modelscope.cn
Authorization: Bearer <token>
Cookie: m_session_id=<token>
```

仅在需要服务端签发的完整会话或 Git 令牌时，SDK 才提供额外的 `POST /api/v1/login`，JSON 请求体为 `{"AccessToken":"<token>"}`。只读驱动可省略这一步。

| 场景 | 建议处理 |
|---|---|
| 私有仓库未出现在搜索结果中 | 用已知的 owner/name 直接访问文件树。私有数据集还可核对第 2 节的旧版列表 |
| 401 | 检查令牌是否缺失、失效或被请求链路移除 |
| 403 | 检查账号权限、令牌范围及受限仓库的授权申请。身份验证成功也可能无权下载 |
| 404 | 核对仓库名、版本和文件路径，不能据此断言令牌失效 |
| 私有文件下载 | 由 AList 服务端代理，保留 Range 请求和 206 响应。跳转到第三方存储时移除 Authorization 和 Cookie |

**挂载权限边界** 同一挂载的访问者共享上游账号权限。将私有挂载限制给获准的 AList 用户，并在列表和下载入口都校验访问权限。只向管理员信任的 HTTPS 站点发送令牌。不要把令牌放进 URL、日志、前端响应或缓存键。按挂载和账号隔离缓存，换令牌或退出时清理旧目录和下载链接缓存。

## 6. 联调验收建议

1. 用同一 owner 请求前两页，核对条目、总数和去重，再用搜索词缩小范围。
2. 比较数据集非递归第 1、2 页与递归分页结果，确认大目录是否漏项。检查同名仓库在 models 与 datasets 下互不覆盖。
3. 用包含空格和中文的子目录验证 Root 与 FilePath。下载小文件比对长度及可用的 SHA-256，再检查大文件 Range 请求是否返回 206 和正确的 Content-Range。
4. 区分无权限、仓库不存在和限流。按账号、类型、仓库、版本、目录及查询条件隔离缓存。验证匿名用户无法读到私有目录或链接。

5. 用匿名、无效令牌、已获授权的只读令牌分别测试同一私有仓库。验证身份、列目录、下载小文件三个步骤，并确认换令牌后旧缓存无法读取。再用无挂载权限的 AList 账号检查目录和下载入口。
6. 分别粘贴公开模型和数据集的首页链接，留空 Token，检查挂载根目录和小文件下载。确认未调用身份、登录或仓库搜索接口，请求中没有凭据。再为同一链接添加并移除 Token，核对身份切换和缓存清理。

## 7. 源码定位

- [仓库兼容入口](../modelscope/hub/api.py) 将实现委托给 modelscope_hub。[列表测试](../tests/hub/test_hub_list.py) 提供 owner、搜索和分页参数示例。
- 以下路径相对于已安装的 `modelscope_hub/`。
- `compat/hub_api.py:924–1000` 处理旧方法参数，`api.py:1825–1943` 分发 list_repos，`api.py:395–523` 解析分页和仓库标识。
- `_openapi.py:744、924` 构造两个 GET 请求，`constants.py:273、324、839` 定义默认地址和上限。
- `_legacy_api.py:199–225、409、458、703、1160` 分别处理鉴权、旧版数据集列表、文件树、数据集分页和下载地址。文件元数据映射见 `api.py:2532`。
- `_openapi.py:398–412、582–623、715–732` 构造 Bearer 和 Cookie、限制发送目标并查询当前用户。`constants.py:234–247` 说明权限等级，`_legacy_api.py:352–368` 给出可选登录请求体。
