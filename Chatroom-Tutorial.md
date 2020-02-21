This page is a tutorial on how this library is used, it explains how to create a simple chatroom where a single server allows multiple clients to type messages to one another. The boilerplate code and clion project can be found in the root of this repository in [ChatRoom.zip](https://github.com/Halichoerus/NetLibrary/releases/download/v0.05-alpha/ChatRoom.zip). If the project can't find any of the netlib includes, then follow these steps:
1. In Clion go to Tools>CMake>Unload CMake Project.
2. Open the CMakeLists.txt in the root directory of the project.
3. Click Load CMake project on the blue bar that should appear at the top of the screen.
4. Wait for CMake to reload and it should work.

# Thread safe printing
Before work starts on the server, it is worth considering how the text messages are going to be printed to the console. We could use cout but there is an issue using cout in multi-threaded programs. To circumvent this, let’s create a thread safe version of a string printing class that can use cout accordingly.

Inside the shared folder there is a Printer class. To enable ease of use, this class inherits from std::ostringstream, allowing it to support the basic string stream operators. 

The class will also need to provide a static mutex. This single instance of the mutex is shared among all instances of the class allowing access to cout to be locked when in use.

#### Printer.h
```
#pragma once
#include <mutex>
#include <sstream>

class Printer :
        public std::ostringstream
{
public:
    Printer() = default;
    ~Printer() override;
private:
    static std::mutex cout_mtx;
};
```

Now create the destructor. The definition of this should be the automatic printing of the string when the class is destroyed. Wrap the mutex around a lock guard so that when the destructor falls out of scope, the mutex will be automatically released. Failure to do this will lead to a deadlock when additional threads try to print.

#### Printer.cpp
```
#include <iostream>
#include "Printer.h"
Printer::~Printer()
{
std::lock_guard<std::mutex> guard(cout_mtx);
std::cout.clear();
std::cout << this->str();
}
std::mutex Printer::cout_mtx{};
```
Remember, the mutex is static so must be given a definition outside of the class declaration. Place it at the bottom of the CPP file.

# Creating The Server
To begin the server must be booted up, this is as simple as calling the Start() method on the netlib::ServerConnection object, passing it a port to open. Once this has been called, the server can start receiving incoming connection requests from clients and messages from already connected ones. 
#### NetServer.cpp
```
void NetServer::start()
{
    server.Start(8888);
}
```
To actually read network events the server will need a message pump, which will loop through and read all NetworkEvents in the queue. These can be reteived from the server with GetNetworkEvents(), which will return a queue of every new event since the functions last call. The events in queue can then be processed depending on their type, which can be done via a switch statement. The three events we will be looking at for now are:

* ON_CONNECT - Called once for every new client that connects to the server.
* ON_DISCONNECT - Called once for every client that disconnected form the server.
* MESSAGE - Called once for each message sent on a connecting client. This event type will also contain the data that was sent from the client.

(All Events on the server will contain the unique client ID of who sent the message.)

#### NetServer.cpp
```
void NetServer::run()
{
    using namespace netlib;
    // while server should not terminate
    static bool terminate = false;
    while (!terminate)
    {
        std::queue<NetworkEvent> all_events = server.GetNetworkEvents();
        while(!all_events.empty())
        {
            NetworkEvent& event = all_events.front();
            switch (event.eventType)
            {
                case NetworkEvent::EventType::ON_CONNECT:
                {
                    break;
                }
                case NetworkEvent::EventType::ON_DISCONNECT:
                {
                    break;
                }
                case NetworkEvent::EventType::MESSAGE:
                {
                    break;
                }
            }
            all_events.pop();
        }
        std::this_thread::sleep_for(std::chrono::milliseconds(10));
    }
}
```

To see that everything is working we can print some info when the ON_CONNECT event is triggered. Using the SenderID we can find out information about that connection by passing it to GetClientInfo() on the server, so lets print that out.
```
case NetworkEvent::EventType::ON_CONNECT:
{
    ClientInfo info = server.GetClientInfo(event.senderId);
    Printer() << "New client " << info.name
              << " connected on ip: " << info.ipv4
              << " - ID:[" << info.uid << "]" << std::endl;
    break;
}
```
And we can do similar with ON_DISCONNECT, although we no longer have access to the ClientInfo, as the client is no longer connected to the server.
```
case NetworkEvent::EventType::ON_DISCONNECT:
{
    Printer() << "Client " << event.senderId << " has disconnected." << std::endl;
    break;
}
```
As this example is for a simple chatroom, all MESSAGE events are going to be user typed messages, so we want to echo any received message events back to all clients (excluding the client that sent the message). Messages are sent using the SendMessageTo…() methods, either to a single client, all clients, or all clients excluding one, the latter of which we will be using for this example.
```
case NetworkEvent::EventType::MESSAGE:
{
    server.SendMessageToAllExcluding(event.data, event.senderId);
    break;
}
```

# Creating The Client
The process for setting up the client is much the same. The client is started by calling ConnectToIP(), passing in the ip of the server as well as the port. Note that this function will block until connected, or failed to connect.
#### NetClient.cpp
```
void NetClient::connect()
{
    client.ConnectToIP("localhost", 8888);
}
```


Then we create a message pump in the same way as the server:
#### NetClient.cpp
```
void NetClient::run()
{
    using namespace netlib;
	while (client.IsRunning())
	{
	    std::queue<NetworkEvent> all_events = client.GetNetworkEvents();
            while(!all_events.empty())
            {
            NetworkEvent& event = all_events.front();
            switch (event.eventType)
            {
                case NetworkEvent::EventType::ON_CONNECT:
                {
                    break;
                }
                case NetworkEvent::EventType::ON_DISCONNECT:
                {
                    break;
                }
                case NetworkEvent::EventType::MESSAGE:
                {
                    break;
                }
            }
            all_events.pop();
        }
	std::this_thread::sleep_for(std::chrono::milliseconds(10));
    }
    exiting = true;
}
```
Any messages the client receives should be printed out.
```
case NetworkEvent::EventType::MESSAGE:
{
    Printer() << event.data.data() << std::endl;
    break;
}
```
If a ONDISCONNECT is received, then we will just shut the client down
```
case NetworkEvent::EventType::ON_DISCONNECT:
{
    Printer() << "Disconnected from server! Shutting down..." << std::endl;
    break;
}
```
When a ONCONNECT event is triggered that means the client has successfully connected to the server and is ready to send messages, so once this happens we can start taking user input to let them chat. To get this input the easiest method is using the standard library cin and getline, but because these are thread-blocking they will need to be run on a new thread otherwise the entire application will freeze while it waits for user input.
```
case NetworkEvent::EventType::ON_CONNECT:
{
    Printer() << "Connected to the server!" << std::endl;
    std::thread tr(&NetClient::input, this);
    tr.detach();
    break;
}
```
Now the new thread can continually check for user input and send it off to the server, we can also prefix the message with the clients UID so it shows up in chat who sent what.
#### NetClient.cpp
```
void NetClient::input() 
{
    while (!exiting) 
    {
        std::string input;
        std::getline(std::cin, input);
        input = std::to_string(client.GetUID()) + ": " + input;
        client.SendMessageToServer(input.c_str(), input.size() + 1);
    }
}
```
Note that unlike before where the message was a vector<char>, this time we are sending a char* and its length, both work the same way but in this case using char* saves the unnecessary creation of a new vector.

# Summary
With the client and server both setup, we can now launch a server first, then as many clients as we like thereafter and start chatting!

![](https://github.com/Halichoerus/NetLibrary/blob/master/ExampleImages/ChatRoomExample.png)
