FROM golang:1.16
WORKDIR /app

COPY go.mod go.sum ./
COPY . .

RUN go build

EXPOSE 8080

ENV REQUEST_ORIGIN=http://example.com

RUN go test ./...

CMD ["./server"]
