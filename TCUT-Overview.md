The Tactical Counter-UAS Technologies (TCUT) message standard is used to communicate commands, status, and data between a Command & Control (C2) system and connected sensor/effector systems. TCUT is publicly available, and an Interface Control Working Group (ICWG) serves as an advisory organization for the user community where members can leverage, propose changes, and use the standard to develop equipment interfaces.
TCUT is a message format that is designed to support the following types of data:

* Status messages coming from a connected component, including:
    * 	operational status and device state
    * 	spatial factors
    * 	radio frequency factors
* Data messages coming from effectors and sensors, including:
    * 	individual track data
* Command messages for connected devices, including:
    * 	generic requests such as Register and Unregister
    * 	camera requests such as Slew, Focus and Zoom
    * 	triggering requests such as Deploy, Energize and Fire

Any device manufacturer that wishes to consume and or supply TCUT messages to send to a C2 system, must write software that builds proper TCUT messages, sends the messages, receives command messages, and properly parses the command values and acts accordingly. The eXtensible Markup Language (XML) is the language used when creating TCUT messages and its use supports the validation of messages via a schema definition.
