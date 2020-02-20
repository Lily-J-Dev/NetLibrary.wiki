This page is a tutorial on how this library is used, this is done by explain the steps to create a simple chatroom. 

# Thread safe printing
Before work starts on the server, it is worth considering how the text messages are going to be printed to the console. We could use cout but there is an issue using cout in multi-threaded programs. To circumvent this, let’s create a thread safe version of a string printing class that can use cout accordingly.

Create a new class named Printer and store it in the common project source folder. To enable ease of use, the class will inherit from std::ostringstream, allowing it to support the basic string stream operators. 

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

# Creating A Server
To begin the server must be started up, this is as simple as calling the Start() method on the netlib::ServerConnection object, passing it a port to open. Once this has been called the server can start receiving incoming connection requests from clients and messages from already connected ones. 

To actually read network events the server will need a message pump, which can just a loop processing all NetworkEvents in the queue. These can be reteived from the server with GetNetworkEvents(), which will return a queue of every new event since the functions last call. Lastly the events in queue can then be processed depending on their type, which can be done via a switch statement. Events on the server will contain the unique client ID of who sent the message. The three events we will be looking at for now are:

* ONCONNECT - Called once for every new client that connects to the server.
* ONDISCONNECT - Called once for every client that disconnected form the server.
* MESSAGE - Called once for each message sent on a connecting client. This event type will also contain the data that was sent from the client.

#### NetServer.cpp
```
std::queue<NetworkEvent> all_events = server.GetNetworkEvents();
while(!all_events.empty())
{
    NetworkEvent& event = all_events.front();
    switch (event.eventType)
    {
        case NetworkEvent::EventType::ONCONNECT:
        {
            break;
        }
        case NetworkEvent::EventType::ONDISCONNECT:
        {
            break;
        }
        case NetworkEvent::EventType::MESSAGE:
        {
            break;
        }
    }
}
```

To see that everything is working we can print some info when the ONCONNECT event is triggered. Using the SenderID we can find out information about that connection by passing it to GetClientInfo() on the server, so lets print that out.
```
case NetworkEvent::EventType::ONCONNECT:
{
    ClientInfo info = server.GetClientInfo(event.senderId);
    Printer() << "New client " << info.name
              << " connected on ip: " << info.ipv4
              << " - ID:[" << info.uid << "]" << std::endl;
    break;
}
```
And we can do similar with ONDISCONNECT, although we no longer have access to the ClientInfo, as the client is no longer connected to the server.
```
case NetworkEvent::EventType::ONDISCONNECT:
{
    Printer() << "Client " << event.senderId << " has disconnected.";
    break;
}
```
As this example is for a simple chatroom, all MESSAGE events are going to be user typed messages, so we want to echo any received message events back to all clients, excluding from the one who sent it. The server sends messages using the SendMessageTo…() methods, either to a single client, all clients or all clients excluding one, the latter of which we will be using for this example.
```
case NetworkEvent::EventType::MESSAGE:
{
    server.SendMessageToAllExcluding(event.data, event.senderId);
    break;
}
```