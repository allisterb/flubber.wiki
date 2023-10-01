Welcome to the flubber wiki!
![img](https://onedrive.live.com/embed?resid=AD82B1C4B2B162D5%212548&authkey=%21AKBWBtZGxP5prGE&width=494&height=124)

## Inspiration
There are many different commercial offerings for cloud-based real-time pub/sub messaging and data streaming like [Ably](https://ably.com/docs) and [PubNub](https://www.pubnub.com/docs) and [Google PubSub](https://cloud.google.com/pubsub). However there doesn't seem to be an open-source library that allows users to easily build their own peer-peer messaging and data storage network using the capabilities of libp2p and IPFS. Right now in order to use libp2p [PubSub](https://github.com/libp2p/specs/tree/master/pubsub) messaging in their apps for instance, a developer must either:

* Use an [implemention](https://github.com/libp2p) of libp2p in their target language. These have varying levels of maturity and capability e.g the [Python](https://github.com/libp2p/py-libp2p) implementation is currently under development.
* Run a Kubo node and use the pubsub [RPC APIs](https://docs.ipfs.tech/reference/kubo/rpc/) of the node.

The 2nd method is easier but both these methods still leave the chores of implementing necessary things like authentication and push-based message delivery up to the developer.

## What it does
Flubber provides a language-agnostic API for creating a peer-peer authenticated messaging and data storage fabric using libp2p and IPFS. Flubber embeds an IPFS node and runs as a REST and WebSocket server and provides a simple-to-use API for the following tasks

* Authentication using [DIDs](https://en.wikipedia.org/wiki/Decentralized_identifier) 
* Authenticated direct messaging between nodes
* Pub-sub message queues
* Binary and linked data storage and retrieval
* Using IPFS data pinning services like Pinata

The goal of Flubber is to make it easy for developers across all languages and platforms to use the peer-peer communication abilities of libp2p and IPFS in their own apps and services. Flubber can be used to to add peer-peer communication to apps apps or as a low-level service API for building enterprise or commercial peer-peer communication and data storage services, without having to wrangle with integration of the native libp2p and IPFS libraries or building out a server around the Kubo RPC API. 

## How it works

### Overview
* Written in Go
* Embeds an IPFS node using the Kubo package and related packages
* Exposes a REST server for server control and pull-based message delivery. A Swagger spec is generated from code and [included](https://github.com/allisterb/flubber/blob/master/swagger.json) for easy generation of client interfaces to the API in any language: ![img](https://onedrive.live.com/embed?resid=AD82B1C4B2B162D5%212550&authkey=%21AOK-40OWBQSSxaU&width=1918&height=983)
* Exposes a WebSocket server for push-based message delivery.

### Authentication
Rather than rely on a centralized authentication service or identity provider, Flubber uses [DIDs](https://en.wikipedia.org/wiki/Decentralized_identifier) for authentication, provided by [ENS](https://ens.domains/), Each ENS name used by a node contains a text record with the IPFS public key of the identity the node runs under...checking the a IPFS node identity matches the text record of the ENS name verifies that this node is under the control of the associated ENS name.
![img](https://onedrive.live.com/embed?resid=AD82B1C4B2B162D5%212544&authkey=%21AD592FFNGGCVB0U&width=1281&height=479)

Flubber nodes look up this text record during communication with another node and verify that the keys match.
![img](https://onedrive.live.com/embed?resid=AD82B1C4B2B162D5%212546&authkey=%21AFKVt44y9Foa60A&width=1585&height=665)

### Direct messaging
Flubber nodes can direct message each other using libp2p message streams. The nodes' identity is verified during communication.

### Pubsub messaging
Nodes can publish messages to topics and other nodes can subscribe to topics and be notified when messages are posted in-order to the topics. Pubsub messaging uses a flexible datatype:
````go
type SubscriptionMessage struct {
	Did   string
	Type  string
	Data  string
	Time  time.Time
	Topic string
	Read  bool
}
````
The `Type` field indicates the type of data being carried by the message e.g. a message of type "float64" would have data that can be parsed into an array of floats.

### IPFS file storage
Nodes can store file using IPFS and pin files using the [Pinata](https://www.pinata.cloud/) pinning service