FROM golang:1.22-alpine AS builder
WORKDIR /app
COPY go.mod ./
RUN go mod download

COPY main.go ./
RUN CGO_ENABLED=0 go build -o go-api .

FROM alpine:3.22
WORKDIR /app
COPY --from=builder /app/go-api .

EXPOSE 9090
CMD ["./go-api"]