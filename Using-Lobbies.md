This page will explain how to use the in-built lobby system of this library. The example provided here builds upon the chatroom tutorial and can be made in the same boilerplate code as before. Lobbies are not required to create a networked application with the library, but you may find them useful nonetheless. 

The lobby system provided by this library is simplistic and meant to be built upon depending on the developers needs. It does provide some features, but its primary role is to group clients together and facilitate communication between them. 

# Creating a simple command system
Because we are only working with a command terminal any input must be with text, so in order to demonstrate how the lobby system works, we need a way of triggering the functions required. Typically this would be done with a some sort of GUI, but to demonstrate how lobbies work we are going check text input against command strings

#### NetClient.cpp
```
void NetClient::input()
{
    while (!exiting)
    {
        std::string input;
        std::getline(std::cin, input);

        if(input == "#createlobby")
        {
            Printer() << "Enter New Lobby Name: ";
            std::getline(std::cin, input);
            std:: string lobbySize;
            Printer() << "Enter Lobby size: ";
            std::getline(std::cin, lobbySize);
            client.CreateLobby(input, std::atoi(lobbySize.c_str()));
        }
        else
        {
            input = std::to_string(client.GetUID()) + ": " + input;
            client.SendMessageToServer(input.c_str(), input.size() + 1);
        }
    }
}
```
Now when we get a line of input, the string is checked against the command #createlobby and if it matches, then a second input is taken to get the name of the lobby and a third for its maximum size. What the call to CreateLobby does is send a request to the server to create a new lobby, then once that request has been processed the client will be added to the lobby automatically. In order to tell when this happens we need to update the message queue and add some more cases to the switch statement.
#### NetClient.cpp
```
case NetworkEvent::EventType::ON_LOBBY_JOIN:
{
    Printer() << "Joined Lobby: " << client.GetCurrentLobbyInfo().name << std::endl;
    break;
}
case NetworkEvent::EventType::REMOVED_FROM_LOBBY:
{
    Printer() << "Removed from lobby." << std::endl;
    break;
}
```
##### Output
```
#createlobby
Enter New Lobby Name: My Lobby
Enter Lobby size: 3

Joined Lobby: My Lobby
``` 

Now we have a lobby, we need other clients to be able to connect to it, so lets make another command input.
#### NetClient.cpp
``` 
else if(input == "#joinlobby")
{
    Printer() << "Enter New Lobby Number to Join: ";
    std::getline(std::cin, input);
    client.JoinLobby(std::atoi(input.data()));
}
``` 
This will let a client join a lobby using its ID, so we need to add another command to display the ID, and while we're at it lets display every bit of info that's available for demonstration.
```
else if(input == "#getlobbies")
{
    Printer() << "Current open lobbies:" << std::endl;
    auto lobbies = client.GetAllLobbyInfo();
    for(auto& lobby : lobbies)
    {
        Printer() << "Name: " << lobby.name << " ID: " << lobby.lobbyID
                  << " (" << lobby.clientsInRoom << "/" << lobby.maxClientsInRoom << ")" <<  std::endl;
        Printer() << "Clients: " << std::endl;
        for(auto& member : lobby.memberInfo)
        {
            Printer() << "\t[" << member.lobbySlot << "] " << " Name: " << member.name << " ID: "
                      << member.uid << " (" << member.ping << " ms)"
                      << (member.ready ? "(READY)" : "(NOT READY)") << std::endl;
        }
    }
    Printer() << std::endl;
}
```
![](https://github.com/Halichoerus/NetLibrary/blob/master/ExampleImages/LobbyExample1.png)
GetAllLobbies returns a vector of every open lobby, then each lobby object has a bunch of information about the lobby, as well as a vector that contains even more information about every client that is currently connected. Although this is a little messy in text chat using the Printer, this is an easy way to display all the information available in a reasonably formatted manner.

In order to leave a lobby, or remove other clients from the lobby a client can call RemoveFromlobby. By default any client has the permission to kick any other client, so long as they are both in the same lobby.
```
else if(input == "#kick")
{
    Printer() << "Enter client id to remove: ";
    std::getline(std::cin, input);
    client.RemoveFromLobby(std::atoi(input.data()));
}
```

As we saw on the GetLobbies output, one of the states each lobby member has is Ready, this can be set by calling SetReady() on the client. This flag does nothing by default, but the developer could use it to check if all clients were ready to start a game for instance.
```
else if(input == "#ready")
{
    client.SetReady(true);
}
else if(input == "#!ready")
{
    client.SetReady(false);
}
```

Another flag that wasn't listed before is 'open' on the Lobby. A lobby that is open is visible to all clients and anyone can join it. A lobby that is closed is only visible to clients already inside it and new clients cannot join it. Additionally if a client disconnects while in a closed lobby, when they reconnect they will automatically re-join the lobby and maintain the same slot they previously had. A useful application for this would be using the slot value in a lobby as a unique ID for players in a game, so if a player disconnects and re-connects, they keep the same player ID.
```
else if(input == "#closelobby")
{
    client.SetLobbyOpen(false);
}
else if(input == "#openlobby")
{
    client.SetLobbyOpen(true);
}
```

Lastly lets also add a way to change the clients name.
```
else if(input == "#setname")
{
    Printer() << "Enter new name: ";
    std::getline(std::cin, input);
    client.SetLobbyName(input);
}
```
Here's an example of all the commands working
![](https://github.com/Halichoerus/NetLibrary/blob/master/ExampleImages/LobbyExample2.png)

# Lobbies on the Server Side
Most of what happens on the server is behind the scenes, but the current state of lobbies can be checked with GetAllLobbies() or GetLobby(). The server can also remove clients from the lobby with RemoveClientFromLobby().

The server can make use of lobbies by using them as a filter when sending messages, in our example lets change the echoing of messages to the following:
#### NetServer.cpp
```
case NetworkEvent::EventType::MESSAGE:
{
    ClientInfo info = server.GetClientInfo(event.senderId);
    server.SendMessageToAllExcluding(event.data, event.senderId, info.lobbyID);
    break;
}
```
By passing in the client's lobby as the optional third parameter, the server will only send this message to clients that are in that lobby (SendMessageToAll() also has this filer.) Here is another example, the commands were input top left first, then top right, bottom left, bottom right.
![](https://github.com/Halichoerus/NetLibrary/blob/master/ExampleImages/LobbyExample3.png)
In this example we can see that after client 2 closes the lobby, client 4 can no longer see it. Also all messages that are typed can only be seen by other clients in the same lobby.

Now that we are using lobbies, we should update the prefix on client messages so it actually uses their name rather than ID.
#### NetClient.cpp
```
else
{
    if(client.IsInLobby())
    {
        input = client.GetMemberInfo().name + ": " + input;
    }
    else
    {
        input = std::to_string(client.GetUID()) + ": " + input;
    }
    client.SendMessageToServer(input.c_str(), input.size() + 1);
}
```

# Summary
By creating a command list we have showcased the various features available when using lobbies. Obviously this method is not practical for any real application, but hopefully it shows how these features would be integrated into a user-friendly graphical interface for managing lobbies.