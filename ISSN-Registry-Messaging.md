ISSN Registry supports the following variables:

* PUBLISHER - official name of the publisher
* EMAIL - email address
* PUBLICATIONS - list of publications including title, ISSN and medium
* TITLE - publication title
* DATE - current date dd.mm.yyyy
* USER - name of the user who generates the message
* ADDRESS - publisher address

There's one event related to ISSN applications and one event related to ISSN publishers.

* ISSN applications
  * application processed - information about generated ISSN numbers is sent to publisher 
* ISSN publishers
  * notify publisher - a list containing all the publisher's publications is sent to publisher

On ISSN Registry configuration a message type must be selected for each event.

There are also two other configuration items related to messaging:

* Sender's email address is used in ```from``` field.
* Send email on / off.
