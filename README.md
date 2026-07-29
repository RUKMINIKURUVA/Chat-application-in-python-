import socket
import threading

# Configuration constants
HOST = '127.0.0.1'  # Localhost (this computer)
PORT = 55555        # Arbitrary unprivileged port

# Initialize the TCP server socket
server = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
server.bind((HOST, PORT))
server.listen()

# Lists to keep track of active clients and their chosen nicknames
clients = []
nicknames = []

def broadcast(message, sender_client):
    """Sends a message to all connected clients except the sender."""
    for client in clients:
        if client != sender_client:
            try:
                client.send(message)
            except Exception:
                # Handle broken connections seamlessly
                remove_client(client)

def remove_client(client):
    """Safely removes a disconnected client."""
    if client in clients:
        index = clients.index(client)
        clients.remove(client)
        client.close()
        nickname = nicknames[index]
        nicknames.remove(nickname)
        broadcast(f"📢 {nickname} left the chat.".encode('utf-8'), None)
        print(f"[-] Connection severed with {nickname}")

def handle_client(client):
    """Continuously listens for messages from a specific client."""
    while True:
        try:
            # Receive data up to 1024 bytes
            message = client.recv(1024)
            if not message:
                break
            broadcast(message, client)
        except Exception:
            break
    remove_client(client)

def receive_connections():
    """Main loop to accept incoming client connection requests."""
    print(f"[+] Server is running and listening on {HOST}:{PORT}...")
    while True:
        try:
            client, address = server.accept()
            print(f"[+] Connected with physical address {str(address)}")

            # Ask the client for their preferred nickname
            client.send('NICKNAME_REQUEST'.encode('utf-8'))
            nickname = client.recv(1024).decode('utf-8')
            
            nicknames.append(nickname)
            clients.append(client)

            print(f"[+] Registered nickname of client as {nickname}")
            broadcast(f"🎉 {nickname} joined the chat!".encode('utf-8'), client)
            client.send("[+] Successfully connected to the server!".encode('utf-8'))

            # Start a dedicated background thread for managing this specific client
            thread = threading.Thread(target=handle_client, args=(client,))
            thread.daemon = True
            thread.start()
        except KeyboardInterrupt:
            print("\n[-] Server shutting down.")
            break

if __name__ == "__main__":
    receive_connections()
    
