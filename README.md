# flask-flask-socketio
<!DOCTYPE html>
<html>
<head>
    <title>💬 Real-Time Chat</title>
    <script src="https://cdn.socket.io/4.5.4/socket.io.min.js"></script>
    <style>
        body { font-family: Arial; background: #0f172a; color: #f1f5f9; text-align: center; padding: 40px; }
        #chat-box { width: 60%; margin: 0 auto; background: #1e293b; padding: 20px; border-radius: 10px; height: 400px; overflow-y: auto; }
        input { padding: 10px; width: 60%; border: none; border-radius: 5px; }
        button { padding: 10px; background: #2563eb; color: white; border: none; border-radius: 5px; cursor: pointer; }
        button:hover { background: #1d4ed8; }
        .msg { text-align: left; padding: 8px; border-bottom: 1px solid #334155; }
    </style>
</head>
<body>
    <h1>💬 Real-Time Chat App</h1>
    <div id="chat-box"></div><br>
    <input id="message" placeholder="Type your message...">
    <button onclick="sendMessage()">Send</button>

    <script>
        const socket = io();

        socket.on('message', (msg) => {
            const box = document.getElementById('chat-box');
            const div = document.createElement('div');
            div.classList.add('msg');
            div.textContent = msg;
            box.appendChild(div);
            box.scrollTop = box.scrollHeight;
        });

        function sendMessage() {
            const input = document.getElementById('message');
            const msg = input.value.trim();
            if (msg !== "") {
                socket.send(msg);
                input.value = "";
            }
        }
    </script>
</body>
</html>
