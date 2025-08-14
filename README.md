# Socket Communication Project

A simple client-server application demonstrating basic socket communication in Python.

## Overview

This project consists of two Python scripts that establish a TCP connection between a client and server. The server listens for incoming connections and echoes back any messages received from the client.

## Files

- `server.py` - The server script that listens for connections
- `client.py` - The client script that connects to the server and sends messages

## Features

- **TCP Socket Communication**: Uses Python's built-in `socket` library
- **Real-time Messaging**: Client can send messages that are immediately echoed by the server
- **Connection Handling**: Server accepts connections and handles client communication
- **Interactive Interface**: Client provides a command-line interface for user input

## Requirements

- Python 3.x
- No external dependencies (uses built-in libraries only)

## Usage

### Running the Server

1. Open a terminal and navigate to the project directory
2. Run the server script:
```bash
python server.py
```
3. The server will start listening on `localhost:3000`
4. You should see: "Server is running on port 3000...."

### Running the Client

1. Open a **new terminal** (keep the server running in the first terminal)
2. Navigate to the project directory
3. Run the client script:
```bash
python client.py
```
4. You can now type messages that will be sent to the server
5. The server will echo back each message with "Received: " prefix

### Example Interaction

**Server Terminal:**
```
Server is running on port 3000....
Connected with ('127.0.0.1', 54321)
Client: Hello World!
Client: How are you?
```

**Client Terminal:**
```
You: Hello World!
Server: Received: Hello World!
You: How are you?
Server: Received: How are you?
You: 
```

## How It Works

### Server (`server.py`)
1. Creates a socket and binds it to localhost on port 3000
2. Listens for incoming connections
3. Accepts a client connection
4. Receives messages from the client in a loop
5. Echoes back each message with "Received: " prefix
6. Closes the connection when the client disconnects

### Client (`client.py`)
1. Creates a socket and connects to the server at localhost:3000
2. Prompts the user for input in a loop
3. Sends each message to the server
4. Receives and displays the server's response

## Stopping the Application

- **Client**: Press `Ctrl+C` or close the terminal
- **Server**: Press `Ctrl+C` or close the terminal

## Notes

- The server currently handles only one client connection at a time
- Both scripts run in infinite loops until manually terminated
- Make sure to start the server before starting the client
- The server will need to be restarted after each client disconnection

## Potential Improvements

- Add support for multiple concurrent clients using threading
- Implement graceful shutdown handling
- Add error handling for network issues
- Create a GUI interface for the client
- Add message logging functionality
- Implement different message protocols beyond simple echo
