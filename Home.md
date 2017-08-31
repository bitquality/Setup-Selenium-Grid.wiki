1.
Download Selenium Server jar file from selenium page at : 
http://www.seleniumhq.org/download/

2.
Run below commands to install Selenium Server jar. If you get port already in use error try changing the port number in the command.

cd C:\Users\s1196522\Downloads

java -jar java -jar selenium-server-standalone-3.5.3.jar -role hub -port 4449

3.
open a browser and navigate to http://localhost:4449/grid/console/

If installation is successful, the hub home page will be displayed:

4.
Now we have to register the nodes which will be used as slaves to run the selenium tests from hub control.

java –jar selenium-server-standalone-3.5.3.jar –role node –hub http://localhost:4449/grid/register
