Title: ⚙️ Technical Setup

This app requires a specific environment to handle live video processing and firewall bypass.

1. Environment Requirements
To avoid conflicts with MediaPipe, the app must run on Python 3.11.

Framework: Streamlit

Vision Engine: MediaPipe 0.10.11

Streaming: streamlit-webrtc

Networking: STUN/TURN via Metered.ca

2. Streamlit Secrets Configuration
For the video stream to work behind corporate firewalls, you must add your Metered API key to the Secrets tab in your Streamlit dashboard:

Ini, TOML

METERED_API_KEY = "your_pk_key_here"
3. Firewall Bypass (WebRTC)
The app uses a TURN (Traversal Using Relays around NAT) server. This ensures that even if a user is on a strict factory Wi-Fi, the video data can "punch through" to the processing server.