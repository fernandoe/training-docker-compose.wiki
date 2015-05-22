# Install python3 and hovercraft

    sudo apt-get install python3-dev
    mkvirtualenv -p /usr/bin/python3 training
    pip install hovercraft

# Building the HTML slides

    hovercraft slides.rst ../../fernandoe.github.io/training-docker-compose
