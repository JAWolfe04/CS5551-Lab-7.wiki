* [Team Details](#Team-Details)
* [Objectives](#Objectives)
* [Steps](#Steps)
* [Youtube Video](#Youtube-Video)
* [References](#References)

# Team Details
<table>
    <tr>
        <th>Student</th>
        <th>Email</th>
        <th>Github ID</th>
        <th>Class ID</th>
    </tr>
    <tr>
        <td>Jonathan Wolfe</td>
        <td>jawhf4@mail.umkc.edu</td>
        <td>JAWolfe04</td>
        <td>28</td>
    </tr>
    <tr>
        <td>Bill Yerkes</td>
        <td>wy2n6@mail.umkc.edu</td>
        <td>BillYerkes</td>
        <td>31</td>
    </tr>
</table>

# Objectives
* Should include both wiki link and a 2-minute video link about the work done
* Host a NodeJS Application from an AWS EC2 instance

# Steps
### Create EC2 Instance
Login to AWS and navigate to EC2 instances. Next, click on Launch Instance and follow the steps to create the instance.  
![Create EC2 Instance](https://github.com/JAWolfe04/CS5551-Lab-7/blob/master/Documentation/Create%20EC2%20Instance.png)

### Connect to EC2 Instance
Using the private key from the previous step, we convert the .pem to .ppk using PuTTYgen. Next, ubantu@publicDNS as the Host Name and the private key in the Connection->SSH->Auth and find the key in the browse in the Private key file for authentication. Finally, click open and wait for the connection to be established.  
![Connect to EC2 Instance](https://github.com/JAWolfe04/CS5551-Lab-7/blob/master/Documentation/Connect%20to%20EC2.png)

### Install NodeJS
Next, NodeJS needs to be installed to run the applications using the following command:  
```
curl -sL https://deb.nodesource.com/setup_13.x | sudo -E bash -
sudo apt-get install -y nodejs
```
![Install NodeJS](https://github.com/JAWolfe04/CS5551-Lab-7/blob/master/Documentation/Install%20Nodejs.png)

### Pull App
Then the application is pulled from github using the following command:
```
git clone https://github.com/BillYerkes/Lab7.git
```
Or  
```
git clone https://github.com/JAWolfe04/CS5551-Lab-7.git
```
Bill's App: https://github.com/BillYerkes/Lab7/blob/master/JS/helloworld.js  
Jonathan's App: https://github.com/JAWolfe04/CS5551-Lab-7/blob/master/HelloNode/index.js  
![Pull App](https://github.com/JAWolfe04/CS5551-Lab-7/blob/master/Documentation/Pull%20App.png)

### Run App
Run the application with the following:
```
node index.js
```
Or  
```
node helloworld.js
```
![Run App](https://github.com/JAWolfe04/CS5551-Lab-7/blob/master/Documentation/Run%20App.png)

### Connect to App
Finally, connect to the application with the browser using the following IP:  
Bill's App: http://ec2-18-217-137-6.us-east-2.compute.amazonaws.com:3000/  
Jonathan's App: Disconnected  
![Connect to App](https://github.com/JAWolfe04/CS5551-Lab-7/blob/master/Documentation/Connect%20to%20App.png)

# Youtube Video
Bill Yerkes's Youtube Video:  
[![Video Demonstration](https://img.youtube.com/vi/T45GpQhlxdU/0.jpg)](https://www.youtube.com/watch?v=T45GpQhlxdU)

Jonathan Wolfe's Youtube Video:  
[![Video Demonstration](https://img.youtube.com/vi/zwrk5YsJOUk/0.jpg)](https://www.youtube.com/watch?v=zwrk5YsJOUk)

# References
1. [How to Deploy a Node.js Application On AWS EC2 Server](https://ourcodeworld.com/articles/read/977/how-to-deploy-a-node-js-application-on-aws-ec2-server)