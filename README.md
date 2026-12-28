# Email client and server

A desktop email client and its server, written in Java with JavaFX. Developed for the Programming III course at the University of Turin, 2023/24.

It is a self-contained system: messages travel between the client and this server only, not over real email protocols.

## What it does

**Client**

- Sign in, then browse received and sent messages
- Write to one or more recipients, reply, reply to all, forward and delete
- Check for new messages every 20 seconds
- Retry up to three times when the server cannot be reached

**Server**

- A window to start and stop the server and read its log
- One thread per connection, with separate locks for each user's sent and received mail
- Token-based sessions, at most 10 per user
- Messages, accounts and sessions kept in text files

## How it works

Client and server exchange serialized Java objects over a socket on port 4445. After signing in, the client receives a token and sends it with every request. Each request opens a new connection.

The client follows the model-view-controller pattern: the message list notifies its observers, so the window updates when mail arrives or is deleted.

```text
src/main/java/it/unito/prog3progetto/
├── Client/     windows, controllers and the connection to the server
├── Server/     server window, connection handling and storage
└── Model/      classes shared by both sides
```

## Run it

You need JDK 21 or later.

1. Open the project in an IDE with Maven support, such as IntelliJ IDEA.
2. Run `it.unito.prog3progetto.Server.ServerView` from the project folder, then start the server from its window.
3. Start the client from the IDE with `it.unito.prog3progetto.Client.ClientView`, or from a terminal:

   ```bash
   ./mvnw javafx:run
   ```

4. Sign in with one of the sample accounts in `Server/credentials.txt`.

The client connects to `127.0.0.1`. To use another machine, change the address in `LoginController.java`.

## Limits

This is coursework, not a mail server to use for real. Passwords are stored in plain text and connections are not encrypted. The sample accounts are made up.
