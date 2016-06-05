There are three different types of objects related to messaging:

* message types
* message templates
* messages

The system supports sending different types of messages on different events. On configuration each event is mapped to a message type and a message template of the selected type is used the event is fired. In addition to message type, each message template has also a language. When message is sent to a user, the template that is used is selected based on the recipients language and event. In other words, even - language combination define the template that is used for sending the message.