# Simple Web Server — TCP/IP Protocol Suite

This project serves a small HTML page that introduces the TCP/IP protocol layers and gives examples of protocols in each layer.

## Run locally

Requires Python 3. In PowerShell, run:

    python server.py

Open http://127.0.0.1:8000 in a browser. Stop the server with Ctrl+C.

The server listens only on the local loopback address (127.0.0.1).

## Contents

- server.py — small Python HTTP server using the standard library.
- index.html — responsive page with student details, protocol layers, and a web-request example.

The protocol list follows the common four-layer TCP/IP model: Application, Transport, Internet, and Network Access/Link. Layer names can vary slightly between textbooks.

Course reference: https://lms2.ai.saveetha.in/mod/hvp/view.php?id=45637
