# Reliable UDP File Transfer

A Python-based file transfer application that provides reliable file transmission over UDP using a custom Go-Back-N ARQ protocol.

The application uses sequence numbers, acknowledgements, a sliding window, and retransmissions to improve reliability over UDP, with a simple Streamlit web interface.
  
## Working Procedure
---------------------
1. Run the main file "app.py" using "streamlit run app.py" from the command prompt.
2. On web page, select Sender mode on one system and Receiver mode on the other.
3. Set the IP Number and Port No. of the receiver.
4. Click "Start Receiver" first so the receiver starts listening first on the specified port.
5. Now click "Send File" on the sender to start sending file.
6. Enable Log to see all the sending and receiving info on the console.
