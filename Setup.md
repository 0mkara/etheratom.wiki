## Configure WebSocket & RPC endpoints
#### Find out WebSocket & RPC endpoints from your client

<img width="1430" alt="geth_client_scale" src="https://user-images.githubusercontent.com/13261372/45592292-a59baf80-b986-11e8-8bfa-744bec9a382b.png">

**Geth** provides WebSocket, RPC or IPC endpoint. To enable RPC & Websocket endpoints start get with following flags.
```
geth --rpc --ws --rpcapi="eth,web3,personal" --wsorigins="*" --wsapi="eth,web3,personal"
```