官方文档解读：[http://docs.jboss.org/drools/release/6.2.0.Final/drools-docs/html_single/index.html](http://docs.jboss.org/drools/release/6.2.0.Final/drools-docs/html_single/index.html)

### 类功能划分
#### 1.KIE将扫描类路径中找到所有与它kmodule.xml JAR文件。每找到JAR由KieModule接口表示。
#### 2.kmodule.xml文件是选择资源，知识库和配置的基础知识和会话描述符（描述kbase，ksession的配置信息,具体配置解读见文档）
#### 3. KieContainer 用于创建kiesession，kiebase的容器
#### 4. KieServices 用于提供kie服务的总对象（is the interface from where it possible to access all the Kie building and runtime facilities），可以创建KieContainer
#### 5. KieBase  特别是KieBase是应用程序的所有知识定义的存储库。它将包含的规则，过程，功能，和类型的模型。本身不包含数据，创建成本高，可创建kiesession
#### 6. KieSession KieSession在运行时数据存储并执行。它是从创建KieBase或更容易，可直接建立从 KieContainer它是否已在
#### 7.
#### 8.