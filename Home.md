Welcome to the armv7l-wheels wiki!

# device list

* Synology DS215j

# application

## Python 3.8 + calibreweb 0.6.21

    PYPIURL1="https://huhongjun.github.io/armv7l-wheels"
    PYPIURL2="https://bjia56.github.io/armv7l-wheels"
    pip install lxml==4.5.0 cryptography==41.0.4 netifaces backports.zoneinfo --extra-index-url ${PYPIURL1} --extra-index-url ${PYPIURL2} --prefer-binary
    pip install calibreweb==0.6.21

## Python 3.8 + paramiko

    PYPIURL1="https://huhongjun.github.io/armv7l-wheels"
    PYPIURL2="https://bjia56.github.io/armv7l-wheels"
    pip install paramiko --extra-index-url ${PYPIURL1} --extra-index-url ${PYPIURL2} --prefer-binary
