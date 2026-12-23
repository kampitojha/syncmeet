# SyncMeet

Peer-to-peer video calls in the browser. Pick a name and a room, share the room name, and you are in a call. There are no accounts.

![A call between two people with the chat panel open](docs/screenshot.png)

*Taken with Chrome's test camera, which is why both videos are green.*

## What it does

- Video and audio go directly between browsers over WebRTC
- Screen sharing
- Chat, emoji reactions and polls
- Live captions, in browsers that support speech recognition
- Recording of your own video and audio to a `.webm` file

## How it works

A small Socket.IO server keeps track of who is in each room and passes the WebRTC handshake between them. Once two browsers are connected, video and audio no longer touch the server. Chat, reactions and polls are relayed through it.

```
Browser A  <-- handshake, chat -->  Socket.IO server  <-- handshake, chat -->  Browser B
Browser A  <================ video and audio, direct ================>  Browser B
```

The client side of this is in `services/signaling.ts`, and the server is `server/index.js`.

## Run it

You need Node.js 18 or newer.

```sh
git clone https://github.com/kampitojha/syncmeet.git
cd syncmeet
npm install
npm install --prefix server
npm run dev
```

This starts the app on http://localhost:3000 and the signaling server on port 3001. Open the app in two tabs and join the same room to try a call. Use only lowercase letters and digits in the room name.

To use a signaling server hosted elsewhere, set `VITE_SIGNALING_SERVER` to its URL.

## Known issues

- The whiteboard and shared notes open, but changes don't reach the other person yet.
- There is no TURN server, so calls can fail between some strict networks.

## Built with

React, TypeScript, Vite, Tailwind CSS, simple-peer, Socket.IO and Express.
