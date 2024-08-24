Tools dealing with AI manipulation


Prior to isolating the setup from the boilerplate, the endpoints for... were being housed in the boilerplate. To make the video processing independent of the boilerplate, a new repo was to be setup.

The repository can be found at https://github.com/hngprojects/aivideo_be_java. 

The FFMPEG for video encoding and decoding. FFMPEG is a suite of libraries that lets you carry out video manipulation. So all our features use ffmpeg to work.
It communicates with the application in this [repo](https://github.com/hngprojects/Hng_videoSuite_java) for video processing.
The background processes are things like using ffmpeg to merge two videos together. Or using ffmpeg to extract audio from a video. we call anything that uses ffmpeg for the core part of the feature a background process

The core product: https://staging.tifi.tv/. This houses all other features being built by Team Anchor.

The application is accessible at this endpoint: https://staging.tifi.tv/videosuite/

