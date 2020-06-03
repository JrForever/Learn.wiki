Welcome to the Learn wiki!
Library-one和Library-two首先通过uploadArchives生成本地仓库供Library-main依赖，然后Library-main再通过uploadArchives生成本地aar文件。

针对其他app需要集成Library-main的aar SDK，需要在Project的gradle内 

buildscript { 
   repositories {
     maven {url 'file://F://loaclMaven/repo'}
   }
}

allprojects {
  repositories {
     maven {url 'file://F://loaclMaven/repo'}
   }
}

在app的gradle中

dependencies {
    implementation 'com.jian.test:libraryMain:1.0'
}