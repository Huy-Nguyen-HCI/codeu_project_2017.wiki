We are using Play Framework for this project. To run the code:
1. Make sure that you have Java 1.8 installed. Check the output of `java -version` to verify.
1. Download and install [sbt](https://www.scala-sbt.org/download.html)
1. Download [activator](https://downloads.typesafe.com/typesafe-activator/1.3.12/typesafe-activator-1.3.12-minimal.zip) 
1. Add activator to your PATH to have the command available in the terminal. For example, if you extract the zip file at ~/Downloads then you need to add the following line to .bash_profile: `export PATH=$PATH:~/typesafe-activator-1.3.12-minimal/bin:$PATH`
1. Remember to run `source .bash_profile` for the change to take place.
1. Go to the Play root folder (for our repo, it is play-basic-web-app) and run `activator run`.
1. Open a web browser and go to localhost:9000.
For a large application, an IDE will make development much easier. Just pick ‘Import Project’ and enter the Github link https://github.com/HuyLafa/codeu_project_2017 in your favorite IDE.
