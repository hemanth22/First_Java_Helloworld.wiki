# Welcome to the First_Java_Helloworld wiki!

How to test simple java program github project using docker and travis ci without maven.

### For example i have create a repository in github to test the java program.

.
|-- HelloWorld.java # Java program
|-- LICENSE # License
|-- README.md # README file
|-- TravisCI.png # Travis logo
|-- .travis.yml # Travis YAML Script

0 directories, 5 files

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

After creating java program and create YAML file for Travis CI

# .travis.yml

language: bash <br />
 
services:<br />
  - docker<br />

before_script:<br />
  - docker pull java:7<br />

script:<br />

  - docker run --rm -v"$PWD":/usr/src/myapp -w /usr/src/myapp java:7 javac HelloWorld.java<br />
  - echo "Listing class files"<br />
  - ls -la<br />
  - echo "Output of java file"<br />
  - docker run --rm -v"$PWD":/usr/src/myapp -w /usr/src/myapp java:7 java HelloWorld<br />
  
after_script:<br />
  - docker rmi $(docker images -aq)<br />

notifications:<br />
 slack:<br />
   rooms:<br />
     - nothingorganization:GN1JzklSpbMyfZVWcS05U6a0#mygitrepos<br />

