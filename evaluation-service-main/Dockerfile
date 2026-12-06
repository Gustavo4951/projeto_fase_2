# Estagio 1: builder da aplicação
FROM golang:1.21-alpine AS builder

WORKDIR / app

# baixar as dependências para aproveitar o cache
COPY go.mod go.sum ./
RUN go mod download

# copiar o restante do codigo fonte
COPY . .

# compila o binario da aplicação para o sistema linux e arquitetura amd64
RUN CGO_ENABLED=0 GOOS=linux go build -o /app/server .

# Estagio 2: imagem final
FROM alpine:3.25

WORKDIR /app

# gerencia o pacote de instalação (apk), não deixa nenhum arquivo em cache deixando menor e mais limpo (--no-cache)
# add ca-certificates fornece uma base de certificações confiaveis para conexões HTTPS
RUN apk --no-cache add ca-certificates

# copia apenas os binarios compilados do estagio 1 para a imagem final
COPY --from=builder /app/server /app/server

# porta utilizada pela aplicação para expor o serviço
EXPOSE 8004

# define o comando que será executado quando a imagem for iniciada
CMD ["/app/server"]


