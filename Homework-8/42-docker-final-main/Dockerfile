FROM golang:1.22 

WORKDIR /app 

COPY go.mod go.sum ./ 

RUN go mod tidy

COPY *.go ./ 

COPY *.db ./

RUN go get modernc.org/sqlite@v1.36.0

RUN go build -o app . 

CMD ["./app"]
