Welcome to the mist-miner wiki!

## Building
### Protocol Buffer
```bash
protoc \
  --go_out=. \
  --go_opt=paths=source_relative \
  --go-grpc_out=. \
  --go-grpc_opt=paths=source_relative \
  --go-grpc_opt=require_unimplemented_servers=false \
  proto/miner.proto
```
### Core
```bash
go build -o mine
```
### Plugin
```bash
go build -o mine-plugin ./plugin
```