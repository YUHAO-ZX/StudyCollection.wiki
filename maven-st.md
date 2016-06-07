1.`<profiles>`->`<profile>`用于自定义多套配置，可以根据条件来激活，实现动态配置
- `<id>`配置名称
- `<build>`此标签下配置需要适配的配置信息

2.`<build>`用于工程构建过程中的配置，如：源文件目录，资源目录，编译插件等
- `<finalName>`打包后的工程名称
- `<resources>`->`<resource>`->`<directory>`定义资源位置
- `<resource>`->`<filtering>`如果值为`true`表示用`<filter>`标签中对应文件的配置来替代配置文件中的placeHolder
- `<resource>`->`<includes>`->`<include>`表示哪些文件(支持通配符)适用于此配置
- `<resource>`->`<excludes>`->`<exclude>`表示哪些文件不适用于此配置
- `<plugins>`->`<plugin>`指定插件

***
应用：使用profile,resource->filtering来实现多环境多套配置，然后用命令：maven package -P`<profile中定于ide环境id>`