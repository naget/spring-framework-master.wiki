
1，初始化XmlBeanFactory父类中的静态变量，执行其中的静态代码块
2. 将path(就是xml文件路径spring-beans)包装成为source
3. 使用XmlBeanFactory中的reader（XmlBeanDefinitionReader）对source进行读取（过程中source还会被封装成其他类型的source）,主要方法就是loadBeanDefinitions->doLoadBeanDefinitions-->source封装成为document--->docementReader.registerBeanDefinitions--->doRegisterBeanDefinitions(root)-->praseBeanDefinitions--->解析默认标签bean（demo中只有默认标签bean）processBeanDefinition(ele,BEAN_ELEMENT)--->包装出bd，注册，发布事件