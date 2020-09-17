The file structure of the server can at first be a bit overwhelming but it is simple once you look through it


# API
The API folder contains the API for the master server so the server can interface with the website

# Common
The common folder contains Cross platform code and some configuration things that should be hard coded into the client

# Configuration
The configuration folder contains the templates for config files (Ports and database) along with the config managers

# Database
The database folder contains the Database header file that contains all SQL calls, there are also Database models.

# DataTypes
The datatypes folder contains the internal classes so things like Vector3, Quaternion, Object IDs among other data types.

# Encryption 
The encryption folder contains the SHA512 algorithm files, these will be replaced at some point

# Entity
The entity folder is the largest by far because it contains a lot of things

## Components
The components folder contains all components (game message handlers) and it includes all of the skill system stuff as well.

## GameMessages 
The gamemessages folder contains all the game messages (around 100 GMs at the moment) 

## Indicies 
This contains the list of implemented components

## NativeScripts
The nativescripts folder contains the scripts used for world by world things

Also in this folder are the GM, component and scripts handlers, Object classes and GM Utils

# Enums
The enums folder contains different enums used to make identifying data through out source easier

# Exceptions
The exceptions folder contains the ExNetException which is just a general packet exeception

# FileTypes
The filetypes folder contains 5 different file formats

## GFile
This is the geometry file used by LU for models

## HKXFile
This is a handler for reading the proprietary Havok packfile physics.

## INIFile
This is the reader for ini files used by the configuration manager

## LUZFile
This is the reader for the LEGO Universe zone file that contains information on objects and scenes

## LVLFile
This is the reader for the chunked LVL file format

# GameCache
The game cache is the database reader for the FDB file format that LU used to store its client data.

It contains 1 file per table and inside there is the rows of that table

# Misc
The Misc folder contains the timer classes used for things like quick builds

# Missions 
The missions folder contains the manager for incoming missions

# NetworkDataTypes
The NetworkDataTypes folder contains a 8bit bool class and a LUPacket class.

# PacketFactory
The packetfactory folder contains the outgoing packets for different servers

## Chat
This contains the chat packets for things like chat and friends 

## World
This contains the packets for the world server

## Auth
This contains packets like the Login response packet

## General
This contains the handshake packets that are used between all servers

# Rendering 
The rendering folder contains some old unused rendering code.

# Server
The server folder contains the server source files, Auth, Master, World, UGC

## Bridges
This is the "client" that is used to communicate between master and world

## Manager
This is the Instance manager for the world server but it is unused at the moment

## Interfaces
This is the LUServer class that is a virtual class for the other servers

# Sessions 
The sessions folder contains the client sessions struct and session manager source files

# Structs -> Networking -> General
This folder contains the packet header struct

# Utils
The utils folder contains the following Utils

- Base64
- FileUtils
- IPUtils
- LDFUtils
- Logger
- PacketUtils
- RandomUtils
- Server Info
- String Utils
- Switch