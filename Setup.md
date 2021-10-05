# Setup 
First, add GGRS to your dependencies:

```toml
[dependencies]
ggrs = "0.5"
```

## NAT Traversal

GGRS assumes that you have addresses and ports of every client you want to synchronize with. It does not handle NAT traversal nor does does it provide a signalling server. Check out 👉[this article](https://keithjohnston.wordpress.com/2014/02/17/nat-punch-through-for-multiplayer-games/) or 👉[this article](https://bford.info/pub/net/p2pnat/) for more information on the topic.

## Determinism

TODO
