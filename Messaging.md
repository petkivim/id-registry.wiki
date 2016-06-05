There are three different types of objects related to messaging:

* message types
* message templates
* messages

The system supports sending different types of messages on different events. On configuration each event is mapped to a message type and a message template of the selected type is used when the event is fired. In addition to message type, each message template has also a language. When message is sent to a user, the template that is used is selected based on the recipients language and event. In other words, event - language combination defines the template that is used for sending the message.

Emails are sent in HTML format. Message templates can contain text, HTML tags and variables that are replaced with system data when the message template is loaded. The variables are placed between ```#``` characters, e.g. ```#DATE#``` and they are processed in ```com_xxxx/admin/models/message.php``` class.

Message type - event mapping is done in the backend Configuration section. In addition, also sender's email address and message sending on / off can be configured. When message sending is turned off, the messages are generated and stored in the system, but they are not sent to the recipient.

Message type can't be selected on configuration unless there are message templates representing the type in all the available languages. If a message type can not be found on the configuration, the most probable reason is that there's no message template of the type in one or more language.

#### Languages

Available languages are controlled through Joomla's content languages configuration. Adding support for a new language is done installing a new content language.