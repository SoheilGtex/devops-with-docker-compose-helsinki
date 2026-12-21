FROM golang:1.16 AS builder

WORKDIR /usr/src/app

COPY go.mod go.sum ./
RUN go mod download

COPY . .

RUN CGO_ENABLED=0 go build -o server

FROM alpine:3.21

WORKDIR /usr/src/app

COPY --from=builder /usr/src/app/server .

ENV REQUEST_ORIGIN=http://localhost:5001

EXPOSE 8080

CMD ["./server"]
