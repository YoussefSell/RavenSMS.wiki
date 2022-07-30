RavenSMS is a custom-developed channel that utilizes our phones to send SMS messages without the need for buying a subscription from services like Twilio and MessageBird etc.

the idea behind RavenSMS has raised when I found that most SMS delivery channels don't offer a great testing experience. the testing budget is very low on most of the services, Twilio, for example, gives you only 15$ to be used for testing which I don't find enough. also the sending limitation, most services restrict you to send SMS messages to only a specific test phone number.

so I thought, I have a phone subscription with unlimited SMS messages to send, so why not use my phone to send the messages? and RavenSMS has been born.

## How does it work?

there are two main components in the RavenSMS architecture:

- Server: responsible for managing and sending messages, and broadcasting events to the clients.
- Client: the receiver of the events, which is your phone with the RavenSMS app installed on it.

when you send a message from the RavenSMS server the message will be queued for immediate delivery or after a delay. then when it is time to send the message a WebSocket command is sent to the client (your phone) using SignalR with the message details and the message will be sent.

![ravensms demo](https://github.com/YoussefSell/RavenSMS/blob/master/assets/screenshots/ravensms-demo.gif)