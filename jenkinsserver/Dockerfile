FROM jenkins/jenkins:lts

USER root

RUN apt-get update && \
    apt-get install -y python3 python3-pip sshpass ansible python3-requests

RUN jenkins-plugin-cli --plugins \
    workflow-aggregator \
    git \
    ssh-slaves

USER jenkins