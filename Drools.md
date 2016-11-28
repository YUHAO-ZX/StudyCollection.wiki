官方文档解读：[http://docs.jboss.org/drools/release/6.2.0.Final/drools-docs/html_single/index.html](http://docs.jboss.org/drools/release/6.2.0.Final/drools-docs/html_single/index.html)

### 类功能划分
#### 1.KIE将扫描类路径中找到所有与它kmodule.xml JAR文件。每找到JAR由KieModule接口表示。
#### 2.kmodule.xml文件是选择资源，知识库和配置的基础知识和会话描述符（描述kbase，ksession的配置信息,具体配置解读见文档）
#### 3. KieContainer 用于创建kiesession，kiebase的容器
#### 4. KieServices 用于提供kie服务的总对象（is the interface from where it possible to access all the Kie building and runtime facilities），可以创建KieContainer
#### 5. KieBase  特别是KieBase是应用程序的所有知识定义的存储库。它将包含的规则，过程，功能，和类型的模型。本身不包含数据，创建成本高，可创建kiesession
#### 6. KieSession KieSession在运行时数据存储并执行。它是从创建KieBase或更容易，可直接建立从 KieContainer它是否已在
#### 7.可为KieSession创建监听：ruleRuntimeEventListener，agendaEventListener和processEventListener
#### 8.由于纪伊项目也是一个Maven项目在pom.xml文件中声明的groupId，artifactId和version用来生成一个ReleaseId唯一标识您的应用程序内的项目。这使得从项目中的新KieContainer的创建通过传递它ReleaseId的KieServices。
#### 9. KieFileSystem   KieModule.xml 也可以不用声明和创建，可以通过KieFileSystem来创建
#### 10. KieModuleModel  用于没有KieModule.xml文件声明，使用KieFileSystem来动态定义kbase，ksession配置
#### 11. KieBuilder   所有资源最后最后通过KieFileSystem抽象到KieBuilder
#### 12. KieRepository  KieModule的容器，这里放着KieFileSystem中的KieModule
```
KieServices kieServices = KieServices.Factory.get();
KieFileSystem kfs = ...
kieServices.newKieBuilder( kfs ).buildAll();
KieContainer kieContainer = kieServices.newKieContainer(kieServices.getRepository().
```
#### 13.
#### 14.
#### 15.