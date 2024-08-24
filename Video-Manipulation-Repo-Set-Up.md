## Core Product Video Manipulation with FFMPEG

This boilerplate repo initially housed the endpoints (audio extraction, video concatenation, video watermark, etc,) for the core product video manipulation. To make the video processing endpoints independent of the boilerplate, a [aivideo repo](https://github.com/hngprojects/aivideo_be_java) was set up. The repository can be found at https://github.com/hngprojects/aivideo_be_java.


The aivideo repository now houses the endpoints that communicate with the background processes at https://github.com/hngprojects/Hng_videoSuite_java through RabbitMQ and a shared database connection. When a client sends a video request to audio extraction endpoint for example, this application converts the video into bytes and then JSON strings and sends it through RabbitMQ on video concat queue.


The second application which is the background process then manipulates the video and extracts the audio, and sends it through finished concat queue. This repository also has a listener on that queue and converts the received audio from JSON string to bytes and saves it on the server pending when the client requests for the file and converts it to the expected media format.
<img width="1680" alt="Screenshot 2024-08-24 at 23 06 32" src="https://github.com/user-attachments/assets/59d786db-9e8c-4a57-8f22-7f2e512f10b4">


It communicates with the application in this [repo](https://github.com/hngprojects/Hng_videoSuite_java) for video processing.


The core product: https://staging.tifi.tv/. This houses all other features being built by Team Anchor.

The application is accessible at this endpoint: https://staging.tifi.tv/videosuite/

