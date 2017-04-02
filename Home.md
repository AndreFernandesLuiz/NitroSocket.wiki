Welcome to the NitroSocket wiki!

The high performance socket library
Include samples, simulators, and tools to help test/QA

This is a project to help developers using sockets connections.

We have the class TCPConnection and UdpConnection, with the messageCutter Interface can receive hundreds messages per second.

TCPConnection can keep connetions alive, manager new connections and close others. Using Semaphore and Thread to do the job. 

The MessageCutter is the class know how the message begins and ends, cut, separated, discard any wrongs messages and put the result in a List.

Simulator you can use to simulate the clients, send a thousands messages, is good for test, QA SimulatorReceive is to you check the code, how its works, is good for test, QA also.

Please any questions, problems send a message at andrenitroweb@gmail.com. I will be glad to help you.

Andre Fernandes
andrenitroweb@gmail.com
