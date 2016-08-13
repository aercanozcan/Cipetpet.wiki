It's a container environment.

In the container, we have a Linux environment, that has everything we need to build our Android app. It is defined by our `.travis.yml`.

It is automatically connected to our github account. When we push, it creates the environment.

It eventually runs the commands run in `.travis.yml`, i.e.: 

    script:
    - ./gradlew build

We get an email notification if it fails. The fun button on in `README.md` also changes to red.