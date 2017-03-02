* 1. 登录测试组自动化服务器 172.16.20.99
* 1. 账号：work
* 1. 密码：helloqa2016
* 1. AnyProxy 工具目录位置
* 1. 路径：/home/work/webserver/anyproxy/
* 1. AnyProxy 工具启动命令
* 1. anyproxy --rule rule_use_local_data.js
* 1. AnyProxy 命令解释
* 1. --rule 该参数后接过滤规则，将需要处理的 URL 进行拦截处理或者发送给指定的服务
* 1. AnyProxy 工具的使用
* 1. rule_use_local_data.js 为配置文件，通过正则表达式匹配相应的 URL，将相应的 URL 交给对应的处理方法
* 1. 上面的配置文件语法为 nodejs 语法
* 1. AnyProxy 工具的注意
* 1. AnyProxy 可以启动多个，只要机器性能扛得住就行
* 1. 端口可以自己定义，长期使用建议固定一个端口
* 1. AnyProxy 工具的官方 Github
* 1. https://github.com/alibaba/anyproxy
