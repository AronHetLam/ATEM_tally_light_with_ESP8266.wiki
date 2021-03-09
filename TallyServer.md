# TallyServer Arduino library
Here you can find documentation for the TallyServer library, Which acts as a server/switcher for SKAARHOJ's ATEM libraries for Arduino.

# Coonstructors

## TallyServer()
Construct TallyServer with default capacity of 5 clients.

## TallyServer(int maxClients)
Construct TallyServer with a client capacity of maxClinents.

_int maxClients_: The max amount of clients to allow simultaniously.

# Methods

## void begin()
Begin tally server, letting other tally lights connect to it in [_runLoop()_](#void_runLoop()).

## void end()
Disable tally server, disconnecting all tally lights currently connected.

## void runLoop()
Handle data transmission and connections to clients. Make sure this is called frequently.

## void setTallySources(uint8_t tallySources)
Set the number of tally sources to send to clients.

_uint8_t tallySources_: The amount of tally sources to send to clients. Max 41.

## void setTallyFlag(uint8_t tallyIndex, uint8_t tallyFlag)
Set tally flag to send to clients.

_uint8_t tallyIndex_: The tally flag number to set. 0 indexed. 
_uint8_t tallyFlag_: The tally flag value. 1 for program, 2 for preview, 3 for both and 0 for none.

## void resetTallyFlags()
Set all _atemTallyFlags to 0 (off).