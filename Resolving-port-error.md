**Steps to run the project:**

git clone https:https://github.com/chvnaveenkumar/Codeword-GDPII

Now open our project in Visual Studio and Use npm install if node.js is already installed. if node.js is not installed go to this link(https://nodejs.org/en/) and install node.js and hit the command

After step 2 set path to client (cd ..\views) and use npm install command to install all the dependency modules in the project which is used in package.json.

Also do npm run dev.

Sometimes you get an error, to stop that error 2 steps need to be followed:

a)netstat -ano | findstr :yourPortNumber

b)taskkill /PID typeyourPIDhere /F

here is the link to refer :[https://stackoverflow.com/questions/39632667/how-to-kill-the-process-currently-using-a-port-on-localhost-in-windows](https://stackoverflow.com/questions/39632667/how-to-kill-the-process-currently-using-a-port-on-localhost-in-windows)

now do npm run dev

In this way we remove port error.