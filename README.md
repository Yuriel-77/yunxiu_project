# 云岫好物接口自动化测试框架

> 基于 Python + pytest + requests + YAML 数据驱动的接口自动化测试框架，覆盖用户管理、商品浏览、下单支付等核心业务全流程接口测试。

## 功能特性

- 基于 pytest 统一管理用例，通过 `pytest.ini` 配置用例发现规则，结合 `conftest.py` 实现全局前置与测试结果汇总
- YAML 数据驱动，接口配置（url / 请求头 / 请求体 / token）与测试逻辑分离，实现用例与代码解耦
- 接口关联：采用 jsonpath / 正则提取器提取响应中的 token、订单号等参数，供后续接口使用
- 多种断言方式：包含 / 相等 / 不等 / 任意值 / 数据库断言（MySQL）
- 分层架构：base（基础层）/ common（公共方法）/ conf（配置）/ data（数据）/ testcase（用例）
- 集成 Allure 生成可视化测试报告，支持 Jenkins 持续集成与钉钉 / 邮件通知

## 技术栈

Python · pytest · requests · SQLAlchemy · PyMySQL · Allure · jsonpath · YAML · Jenkins · Linux

## 目录结构

```
├── base/          # 基础类封装（请求、断言、参数提取）
├── common/        # 公共方法（数据库连接、日志、断言等）
├── conf/          # 全局配置（config.ini / setting.py）
├── data/          # 测试数据（yaml / csv / sql）
├── testcase/      # 测试用例
├── report/        # 测试报告
├── run.py         # 主程序入口
├── conftest.py    # pytest 全局 fixture
├── pytest.ini     # pytest 配置
└── requirements.txt  # 依赖库清单
```

## 快速开始

### 1. 安装依赖

```bash
pip install -r requirements.txt
```

### 2. 配置被测环境地址

编辑 `conf/config.ini`，将 `host` 改为被测系统地址：

```ini
[api_envi]
host = http://127.0.0.1:8787
```

### 3. 运行测试

```bash
python run.py
```

执行完成后会自动打开 Allure 测试报告。

## 用例编写

用例以 YAML 形式编写（`baseInfo` + `testCase`），配合 pytest 的 `parametrize` 参数化执行：

```yaml
- baseInfo:
    api_name: 用户登录
    url: /dar/user/login
    method: post
    header:
      Content-Type: application/x-www-form-urlencoded;charset=UTF-8
  testCase:
    - case_name: 用户名和密码正确登录验证
      data:
        user_name: test01
        passwd: admin123
      validation:
        - contains: { 'error_code': none }
        - eq: { 'msg': '登录成功' }
      extract:
        token: $.token
```

更多用例示例见 `testcase/` 目录。
