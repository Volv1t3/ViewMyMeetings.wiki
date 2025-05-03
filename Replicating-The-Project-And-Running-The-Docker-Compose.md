<blockquote>
<h1 style="color: beige; font-size: 14pt; text-align: center"> Replicating The Project and Running The Docker Compose</h1>
<p>
In order to run the docker compose file, one of the main requirements is having <b>the docker desktop application, along with the docker daemon</b> installed in your computer. Through these two mediums, your application will attempt to connect to the docker hub where the images are located and then attempt to download them to initialize the application context.
</p>
<p>
Given that the images stored in the docker hub for this project already contain the required code, compiled and prepared in JAR files such that these run in the images defined, the server code and the client code will work out of the box provided you run them through the docker compose file. The reason for this is that the images have a <b>predefined configuration both for servers and client containers, but this would create a singular container and a singular server.</b>. While the defined configuration is enough to test the basic client-server communication, the whole experience is only achieved through the docker-compose file.
</p>
<h2 style="color: beige; font-size: 14pt; text-align: center"> Replicating the Project for Code Review</h2>
<p>
Through this repository, you can find all of the code required to handle the replication of the project and editing of files, both the client and server implementations are here in their own modules that you can import into any editor (I recommend IntelliJ as it will detect all configurations, docker files, etc.). Simply fork this repository or download the code if you want to review the code internally and make modifications to it. 
</p>
<p>Once you have reviewed the code, or made any changes locally, go ahead and create a pull request and I will get back to you to review it together.</p>
<h2 style="color: beige; font-size: 14pt; text-align: center"> Running The Docker Compose</h2>
<p>Once you have downloaded the code and loaded it into an environment, it is time to start the docker compose file to handle the creation of the containers. As mentioned in the description for this repository, each container will create itself, start itself, open the ports it requires, and also define its own volumen within your Documents folder such that there is a direct symlink between the information in the docker container and in your computer. This allows you to effectively modify the container both from the compose file and outside</p>
<p>
Let's start with the basics, once you are within the environment you want to work in, or if you are running through the console, 
</p>
<ol>
<li> <p><b>You must locate yourself in the root directory of the project (in this case it would be ViewMyMeetings/) </b>. </p>

```bash
#If you are in an external console and not in an environment
cd path/to/ViewMyMeetings
```
<p>
If you are in an environment opening the console puts you in the root directory, therefore you need not to execute this step.
</p>
</li>
<li> <p>Once you are in the folder, or have opened the console, you can now work to start the docker compose directly from here. The following command, as before, only applies to those users who want to start this from the console, if you are in an environment, you can move to the small guide under the command for the environment workaround</p>

```bash
# Make sure that the docker daemon is running in your computer, either start it alone or start the docker desktop app. If you want to use the old 
# python tool, you can follow this command

docker-compose up -d

# If you want to use the new tool (written in Go), you can use this command
docker compose up -d 
```

<p> As a sidenote, always use the <b>-d </b> detached command such that you don't get six different consoles popping up on your current console and making it all confusing</p>
<p>If you were running this from the environment, while you can also put these commands on the integrated console, it is much easier to open the <b>docker-compose.yml file </b>, and simply press on the run all button to start the application, in detached mode, and have everything done for you.</p>
</li>
<li>
<p>After you do the previous command, you will see both in the environment and in the docker desktop application that six containers will be running, all with different, identifiable names, and each with their own ports and network definitions. To <b>connect to each of the containers independently, there are again two paths, either environment or console</b>. If you are running in an environment, often there is a simple side panel that will allow you to enter the container (attach to it) to check its console. If you are in a console follow these commands</p>

```bash
# To connect to the server you can send the following command into your console
docker attach view-my-meetings-server

# To connect to either client you can send these commands
docker attach view-my-meetings-client-one
docker attach view-my-meetings-client-two
docker attach view-my-meetings-client-three
docker attach view-my-meetings-client-four
docker attach view-my-meetings-client-five
```
<p>As an important side note, if you were to run these commands to attach to the docker container, <b>do recall that since we are working with a docker app, the console will transition to handle only forwarding messages to the docker container's console</b> , locking this console to only communicating to the docker container. As such, <b>use different console tabs or console instances to handle typing into different containers</b></p>
<p>When you enter a container, your console will not show anything as the menu message is printed as soon as the docker starts, <b> please type 1 directly such that the server prints the meetings stored, and then prints the menu for you to see</b></p>
<p>If you were running from an environment, attaching to a console for each container is easy, as you simply have a context menu that allows you to do that, but still input a one into the console to get the menu to show up again!</p>
</li>
<li>
<p>Finally, if you are done playing with the app, you can stop the containers either from the editor you are working in, or from the console if you run one of these commands (depending on what you were using before)</p>

```bash
docker-compose down
docker compose down
```
</li>
</ol>
<p>And that is it, that is the short guide to how to run this application, while you can always run a single container, or two containers, and the server, <b>we recommend running the project through the docker compose</b>.</p>

<h2 style="color: beige; font-size: 14pt; text-align: center"> Running a Single Container From The Console using Docker Compose</h2>
<p>While you can of course attempt to run each container independently using <code>docker run ...</code>, I recommend <b>using and modifying only the docker compose file </b>, this allows you to run either all docker containers changed, or run each container with their new definitions. </p>
<p>The reason for this is that each container and the server require knowing a set of credentials, this is a test for credentials you of course would never write credentials in a docker file, that are required for connection to the server, so if you change these on the docker compose (both server and client), you will always have the data up to date and synchronized.</p>
<p>
As such, I would suggest that you always run the starting of single containers using the following commands, which will take from the docker-compose configuration the parameters for the client and server.
</p>

```bash
#Command to start the server
docker compose up -d  server
docker attach view-my-meetings-server

#Command to start and attach to each individual client
docker compose up -d  client-one
docker attach view-my-meetings-client-one

docker compose up -d client-two
docket attach view-my-meetings-client-two

docker compose up -d client-three
docker attach view-my-meetings-client-three

docker compose up -d client-four
docker attach view-my-meetings-client-four

docker compose up -d client-five 
docker attach view-my-meetings-client-five 

```

<p>To stop the containers you create, you always need to use the docker compose down command, like we have done for the whole project initialization.</p>
</blockquote>