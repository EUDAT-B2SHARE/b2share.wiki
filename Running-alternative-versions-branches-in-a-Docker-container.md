4. Running different versions within a docker container
=======================================================

    * checkout the version you want from git to a folder
    * from there you run

        $ docker build -t "image_name" -f dockerize/Dockerfile .

    * checkout the dockerize repository (link see below)
    * [In the docker-compose.yml](https://github.com/EUDAT-B2SHARE/dockerize/blob/ab530cdb0368e86532bcf09b5194c9f19ddd1246/docker-compose.yml#L15) file, change the "b2share" container's `image` line to `build` and reference the new image name.

    Example: Change this

        image: eudatb2share/b2share:2.0.1

    to this

        image: image_name

    where "image_name" is the string that you provided in the docker build command above.
    Now you can run docker-compose up from that directory.
  