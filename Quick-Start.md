# Quick Start

## Step 1: Download and Install QT C++ framework.

https://www.qt.io/download-open-source/?hsCtaTracking=f977210e-de67-475f-a32b-65cec207fd03%7Cd62710cd-e1db-46aa-8d4d-2f1c1ffdacea

## Step 2: Download GIMMAPPSERVER.

`git clone --recursive https://github.com/rajeshkhumanthem/GIMMMAPPSERVER.git`

You will see 2 git submodule in the project along with the source code for the GIMMAPPSERVER; **GIMMM** and **GIMMMLIB**. GIMMM is a standalone daemon that handles all the connection & messaging logic with the FCM Connection servers.  GIMMMLIB provides some useful utilities for creating an external process (aka Business Application Layer) where your application messages will be handled.

## Step 3. Build the GIMMM daemon.

`cd GIMMM/`

`qmake`

`make`

At this point you have the 'gimmm' executable in the same directory.

## Step 4) Running the daemon.

`cp config.copy.ini config.ini`

Update the _Server ID_ & _Server Key_ under **FCM SECTION**. The credentials are found under the 'Project Settings -> Cloud Messaging' of your project in your Firebase Console. Start the daemon:

        ./gimmm

At this point you should be connected to the _Firebase Connection Servers_ and see the following heartbeat message printed at your console. The daemon is ready to recieve any messages you send from your mobile application at this point. Any message recieved is printed to the console for debugging. It is also forwared to an external process (aka Business Application Layer) for handling the actual application message.

## Step 5. Build the GIMMMAPPSERVER

`cd ../ `

`qmake`

`make`

Step 6. Running the server.

        ./gimmmappserver

This is it! At this point any messages send from your app will be delivered via the following callback in _application.cpp/h_. The default implementation simply echoes the message back to the sender after 5 secs. Re-implement the callback for your custom business logic.

`virtual void handleNewUpstreamMessage(const QJsonDocument& upstream_message);`

There are various other callbacks provided for more customization. Implement the appropriate ones suitable for your application. There is also a convenience function provided for sending downstream messages to your mobile app.

`void sendDownstreamMessage(const QJsondocument& downstream_message);`

 