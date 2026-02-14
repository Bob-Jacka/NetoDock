FROM ubuntu:16.04
RUN apt update && apt install -y g++ vim
WORKDIR /app
COPY main.cpp .
RUN g++ main.cpp -o helloworld
CMD [ "./helloworld"]
