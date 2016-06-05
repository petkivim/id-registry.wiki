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