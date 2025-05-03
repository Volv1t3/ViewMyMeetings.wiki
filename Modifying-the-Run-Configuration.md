<blockquote>
<h1 style="color: beige; font-size: 14pt; text-align: center"> Modifying the Run Configuration </h1>
<p>
Now that we know how to run the application, there might come a time where we need to <b>add more clients, remove clients, modify client configurations to change passwords or names, etc.</b> This means that the application has to be responsive and allow for modifications that can cause the application to change both the amount of containers that are spawned, and the amount of ports that can be exported.
</p>
<p>
The following content is always going to be handled from the central server where the docker compose file is executed from, the docker compose is the <b>single source of truth for all containers and for the server's configurations</b>, this means that the application depends on the knowledge of the docker compose being correct, as this is required for authentication, configurations, and client management.
</p>
<h2 style="color: beige; font-size: 14pt; text-align: center"> Modifying The Client Configurations</h2>
<p>
Client configurations are defined based on a series of environment variables that are crossed into the client-side application configuration for the client app to find them and load them. These configurations have been baked into each of the containers, this configuration being the default one that the tester of the application can use to run and play around with the app. The environment variables that have been defined in the docker compose file are the following.
</p>

```yaml
  client-one:
    ...
    environment:
      FORCE_CONFIG_UPDATE: "true"
      SERVER_HOST: "server"  
      SERVER_PORT: "8080"
      CLIENT_NAME: "Santiago"
      CLIENT_ID: "C01A"
      CLIENT_PASSWORD: "12345"
   ...
```
<p>
The content above details the most basic configurations that the application expects to have within its properties file.
</p>
<ol>
<li><code><b>FORCE_CONFIG_UPDATE</b></code>: is an environment variable that is read by the docker file of the application such that it can determine whether to use the baked configurations or rewrite them with environment variables, when you make changes always leave this as true. </li>
<li><code><b>SERVER_HOST</b></code>: is an environment variable that defines the host that the ServerSocket expects to be open in the network configuration, this is often the same name as the server that opens up the network communication.</li>
<li><code><b>SERVER_PORT</b></code>: is an environment variable that defines the current listening port that the server opens up, this is also configured on the server environment variables such that it always knows what port every initial connection is opening up to.</li>
<li><code><b>CLIENT_NAME</b></code>: is an environment variable that holds the client name which will be passed to the server to be used as a decorator for the client invitations and organized meetings, this is used purely for display and authentication purposes. </li>
<li><code><b>CLIENT_ID</b></code>: is an environment variable that defines the unique identifier that the server expects to receive both to organize meetings internally, but also to communicate changes to as an identifier for the client. This is used for authentication, organization and communication. It is also used to register invitees into a meeting.</li>
<li><code><b>CLIENT_PASSWORD</b></code>: is an environment variable that defines the unique five digits password for each of the clients, these are analyzed against the server's configuration to handle communication and authentication.
</ol>
<p>
When performing any changes to these it is important that the flag for <code><b>FORCE_CONFIG_UPDATE</b></code> is set to true such that the docker container overrides the original configuration.properties file to store the new credentials internally. For example, modification to a client one could be like this.
</p>

```yaml
#Modified client-one definition
 client-one:
    ...
    environment:
      FORCE_CONFIG_UPDATE: "true"
      SERVER_HOST: "server"  
      SERVER_PORT: "8080"
      CLIENT_NAME: "Sofia"
      CLIENT_ID: "C01S"
      CLIENT_PASSWORD: "12131"
   ...
```

<p>
This now defines that the client one will be auto logged-in with a name of Sofia and an ID of C01S. This of course, is not the end of the modifications, as when you modify a client, the server also needs to know about these changes!
</p>
<h2 style="color: beige; font-size: 14pt; text-align: center"> Modifying the Server Configuration </h2>
<p>Similarly to the configuration defined for the clients, the server can also receive updates to the configuration.properties file it contains both from the host machine's file system, as well as the environment variables of the docker container prior startup. This means that the docker server container can effectively be modified from the outside and the inside, although I suggest doing it inside to avoid problems.</p>
<p>
Picking up from the order defined before, I am going to explain a bit of the environment variable definitions. Keep in mind that the server environment varaibles are commmented out in the code, as they will use the default configuration which <i>matches the configuration of each client container</i>, this could of course be un-commented and it will still work (I have tested this path too, it will just take a bit more as it has to redefine all configuration properties before starting.)
</p>

```yaml
  server:
    ...
    ports:
      - "8080:8080"  # Main server port
      - "8082:8082"  # Client 0 update port
      - "8084:8084"  # Client 1 update port
      - "8086:8086"  # Client 2 update port
      - "8088:8088"  # Client 3 update port
      - "8090:8090"  # Client 4 update port
    networks:
      - app-network
    environment:
      DUMMY_TO_AVOID_ERROR_MARK: "true"
      REGENERATE_CONFIG: "true"
      #Server configuration - comment out to use default configuration
      SERVER_ADDRESS: "0.0.0.0"
      SERVER_PORT: "8080"
      SERVER_BACKLOG: "100"
      CLIENTS_COUNT: "5"
      STORAGE_LOCATION: "/home/app/ViewMyMeetings/serverSideMeetings.json"
      #Client configurations - comment out to use default configuration
      CLIENT_0_NAME: "Santiago"
      CLIENT_0_ID: "C01A"
      CLIENT_0_PORT: "8082"
      CLIENT_0_PASSWORD: "12345"
      CLIENT_1_NAME: "Marco"
      CLIENT_1_ID: "C02A"
      CLIENT_1_PORT: "8084"
      CLIENT_1_PASSWORD: "23456"
      CLIENT_2_NAME: "Carlos"
      CLIENT_2_ID: "C03A"
      CLIENT_2_PORT: "8086"
      CLIENT_2_PASSWORD: "34567"
      CLIENT_3_NAME: "Joshua"
      CLIENT_3_ID: "C04A"
      CLIENT_3_PORT: "8088"
      CLIENT_3_PASSWORD: "45678"
      CLIENT_4_NAME: "Alejandro"
      CLIENT_4_ID: "C05A"
      CLIENT_4_PORT: "8090"
      CLIENT_4_PASSWORD: "56789"
   ...
```
<p>
The previous block defines different properties required for the working of the server application. In general, the first section defines the ports that it will map, from the host machine's ports to the docker port to allow for inter container communication. To do this we define this list of ports that map one to one in the same port. This list of ports contains <code><b>both the base server port, as well as all client ports</b></code>, in this sense, if we change the port of a client, say a client has an update port defined on 8092 instead of 8090, then we have to change the ports configuration, and the port definition for the environment variables to the server.
</p>
<p>For the sake of brevity, and since the variables are mostly the same, we will focus only on this new <code><b>CLIENT_i_PASSWORD</b></code>. This variable defines the <code><b>update port to which the server will send all information regarding meeting conflicts, deletions and updates</b></code>, the existance of this port is crucial as it is mapped to each client that the server expects to connect to, as well as being defined in the ports of the docker container.</p>
<p>
This is because the server expects to, as part of the authentication protocol, to send the port that the client has to connect to as to handle meeting updates, this is not known on the client side during compilation, nor during startup until authentication. As such, it is <code><b>crucial that the server configures the port both in the environment variables, as well as in the allowed ports</b></code>
</p>
<p>
Picking up from the example above, lets say our new client-one, Sofia, is going to have its update port defined as the port 8096. to handle this we would update the server code to.
</p>

```yaml
  server:
    ...
    ports:
      - "8080:8080"  # Main server port
      - "8096:8096"  # Client 0 update port
      - "8084:8084"  # Client 1 update port
      - "8086:8086"  # Client 2 update port
      - "8088:8088"  # Client 3 update port
      - "8090:8090"  # Client 4 update port
    networks:
      - app-network
    environment:
      DUMMY_TO_AVOID_ERROR_MARK: "true"
      REGENERATE_CONFIG: "true"
      #Server configuration - comment out to use default configuration
      SERVER_ADDRESS: "0.0.0.0"
      SERVER_PORT: "8080"
      SERVER_BACKLOG: "100"
      CLIENTS_COUNT: "5"
      STORAGE_LOCATION: "/home/app/ViewMyMeetings/serverSideMeetings.json"
      #Client configurations - comment out to use default configuration
      CLIENT_0_NAME: "Sofia"
      CLIENT_0_ID: "C01S"
      CLIENT_0_PORT: "8096"
      CLIENT_0_PASSWORD: "12131"
      CLIENT_1_NAME: "Marco"
      CLIENT_1_ID: "C02A"
      CLIENT_1_PORT: "8084"
      CLIENT_1_PASSWORD: "23456"
      CLIENT_2_NAME: "Carlos"
      CLIENT_2_ID: "C03A"
      CLIENT_2_PORT: "8086"
      CLIENT_2_PASSWORD: "34567"
      CLIENT_3_NAME: "Joshua"
      CLIENT_3_ID: "C04A"
      CLIENT_3_PORT: "8088"
      CLIENT_3_PASSWORD: "45678"
      CLIENT_4_NAME: "Alejandro"
      CLIENT_4_ID: "C05A"
      CLIENT_4_PORT: "8090"
      CLIENT_4_PASSWORD: "56789"
   ...
```

</blockquote>