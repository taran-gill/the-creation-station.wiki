After installing [Docker for Windows](https://docs.docker.com/toolbox/), you'll have access to the Docker Quickstart Terminal. Open it and go to your project directory.

Go to the project directory and build a new image,

$ `docker build -t the-creation-station:latest .`

To run the image,

$ `docker run --rm the-creation-station:latest <enter your command here>`

For example,

$ `docker run --rm the-creation-station:latest python src/packages/audio_intensity/audio_intensity.py`

Note that you'll have to rebuild the image again (using the same command above) to record your code changes.