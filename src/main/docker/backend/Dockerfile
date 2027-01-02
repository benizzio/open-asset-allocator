# Builds the standalone API-only backend from the Go source context.
# Co-authored by: OpenCode and Igor Benicio de Mesquita
FROM cosmtrek/air@sha256:c0ebbbe489d1dff5142f10c7a1cbdc13e70ab0206f66e7e2e61dc1fc4134ddb4 AS dev

RUN go install github.com/go-delve/delve/cmd/dlv@v1.27.0

FROM golang:1.27.5
LABEL authors="benizzio, OpenCode"

WORKDIR /backend/src
COPY go.mod go.sum ./
RUN go mod download

COPY . ./
RUN CGO_ENABLED=0 GOOS=linux go build -o ../bin/open-asset-allocator

ENV API_ONLY=true

CMD ["/backend/bin/open-asset-allocator"]
