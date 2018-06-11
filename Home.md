# Welcome to the First_Java_Helloworld wiki!

This wiki is about how to test simple java program github project using docker and travis ci without maven.

First create a repository in github and add .java program.

For example i have created a HelloWorld java program.

# HelloWorld.java

###### public class HelloWorld<br />
###### {<br />
###### 	public static void main(String h[])<br />
###### 		{<br />
###### 		System.out.println("Hello World !");<br />
###### }<br />
###### }<br />

After creating java program 

1. Visit [https://travis-ci.org](https://travis-ci.org) and sign up with github account.
1. After creating travis ci accounting using github account go to profile and click on sync account, this will Synchronise GitHub projects to Travis Ci account.
1. After Synchronising account enable the project in travis ci as shown image below
![Imgbb discontinued service](https://image.ibb.co/jKwrTT/Travis_Enable_Repo.png)


and create YAML file for Travis CI as below and commit in github repo then travis ci will automatically detects new commits and run's the test as mentioned below and check result in travis-ci webpage.

# .travis.yml

`language: bash `<br />
 
`services:`<br />
`  - docker`<br />

`before_script:`<br />
`  - docker pull java:7`<br />

`script:`<br />

`  - docker run --rm -v"$PWD":/usr/src/myapp -w /usr/src/myapp java:7 javac HelloWorld.java`<br />
`  - echo "Listing class files"`<br />
`  - ls -la`<br />
`  - echo "Output of java file"`<br />
`  - docker run --rm -v"$PWD":/usr/src/myapp -w /usr/src/myapp java:7 java HelloWorld`<br />
  
`after_script:`<br />
`  - docker rmi $(docker images -aq)`<br />

For sample helloworld java test repository visit below link
<br />[https://github.com/hemanth22/First_Java_Helloworld](https://github.com/hemanth22/First_Java_Helloworld)