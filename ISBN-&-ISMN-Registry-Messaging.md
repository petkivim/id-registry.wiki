ISBN & ISMN Registry supports the following variables:

* PUBLISHER - official name of the publisher
* EMAIL - email address
* IDENTIFIERS - generated identifiers
* IDENTIFIER - active publisher identifier
* TITLE - publication title
* DATE - current date dd.mm.yyyy
* USER - name of the user who generates the message
* ADDRESS - publisher address

There are three different events related to ISBN publishers and three events related to ISMN publishers.

* ISBN publishers
  * new identifiers generated (publisher identifier length 1-4 characters)
  * new identifier generated for a publication 
  * new publisher record created (publisher identifier length 5 characters)
* ISMN publishers
  * new identifiers generated (publisher identifier length 3-6 characters)
  * new identifier generated for a publication 
  * new publisher record created (publisher identifier length 7 characters)

On ISBN & ISMN Registry configuration a message type must be selected for each event. In addition, there's also a configuration item for attachment header that is used when the number of generated identifiers exceeds the maximum number of identifiers in the message body limit and the identifiers are automatically placed in an attachment. In that case an attachment header is added in the beginning of the attachment.

There are also five other configuration items related to messaging:

* Sender's email address is used in ```from``` field.
* CC address is used in ```bcc``` field.
* Maximum number of identifiers in the message body limit. If the number of generated identifiers exceed this limit, the identifiers are placed in an attachment.
* Send email on / off.
* Send message interval in micro seconds. The default value is 500000 => 0,5 s. This value is used when sending group messages to multiple recipients.

#### Group messages

It's possible to send group messages to multiple recipients at once. When a group message is sent message type and recipients must be chosen. Only message types that have templates in all the content languages are available. Recipients are chosen by the size of the active publisher identifier. 

Group messages are sent in a different thread using ```exec``` as sending the messages may require some time if there are many recipients. In this way the main thread and the UI don't get blocked while the messages are being sent.