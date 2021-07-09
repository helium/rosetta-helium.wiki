# Network
Reference: https://www.rosetta-api.org/docs/NetworkApi.html


***


### `/network/list`
https://www.rosetta-api.org/docs/NetworkApi.html#networklist

#### Request:

```
{}
```

#### Response:
[Schema](https://www.rosetta-api.org/docs/models/NetworkIdentifier.html)

```
{
    "network_identifiers": [
        {
            "blockchain": "Helium",
            "network": "Mainnet"
        }
    ]
}
```

***


### `/network/options`
https://www.rosetta-api.org/docs/NetworkApi.html#networkoptions

#### Request:
[Schema](https://www.rosetta-api.org/docs/models/NetworkRequest.html)

```
{
    "network_identifier": {
        "blockchain": "Helium",
        "network": "Mainnet"
    }
}
```

#### Response:
[Schema](https://www.rosetta-api.org/docs/models/NetworkOptionsResponse.html)

```
{
    "version": {
        "rosetta_version": "1.4.10",
        "node_version": "1.1.23"
    },
    "allow": {
        "operation_statuses": [
            {
                "status": "SUCCESS",
                "successful": true
            },
            {
                "status": "FAILURE",
                "successful": false
            }
        ],
        "operation_types": [
            "add_gateway_op",
            "assert_location_op",
            "create_htlc_op",
            "credit_op",
            "debit_op",
            "redeem_htlc_op"
        ],
        "errors": [
            {
                "code": 0,
                "message": "Endpoint not implemented",
                "retriable": false
            },
            {
                "code": 1,
                "message": "Object not found",
                "retriable": false
            },
            {
                "code": 2,
                "message": "Endpoint failed",
                "retriable": false
            },
            {
                "code": 3,
                "message": "Invalid parameter",
                "retriable": false
            },
            {
                "code": 4,
                "message": "InvalidPassword",
                "retriable": false
            },
            {
                "code": 5,
                "message": "Unable to derive address",
                "retriable": false
            },
            {
                "code": 6,
                "message": "Unable to parse intent",
                "retriable": false
            },
            {
                "code": 7,
                "message": "Unable to parse intermediate result",
                "retriable": false
            },
            {
                "code": 11,
                "message": "Unable to parse transaction into valid operations",
                "retriable": false
            },
            {
                "code": 8,
                "message": "Unable to decode address",
                "retriable": false
            },
            {
                "code": 9,
                "message": "Signature invalid",
                "retriable": false
            },
            {
                "code": 10,
                "message": "Environment variable missing",
                "retriable": false
            }
        ],
        "historical_balance_lookup": false,
        "call_methods": null,
        "balance_exemptions": null,
        "mempool_coins": false
    }
}
```

***


### `/network/status`
https://www.rosetta-api.org/docs/NetworkApi.html#networkstatus

#### Request:
[Schema](https://www.rosetta-api.org/docs/models/NetworkRequest.html)

```
{
    "network_identifier": {
        "blockchain": "Helium",
        "network": "Mainnet"
    }
}
```

#### Response:
[Schema](https://www.rosetta-api.org/docs/models/NetworkStatusResponse.html)

Helium specific notes:

| Object | Type | Description |
|--------|------|-------------|
| `genesis_block_identifier` | [BlockIdentifier](https://www.rosetta-api.org/docs/models/BlockIdentifier.html) | Earliest available block (usually the latest snapshot) |
| `oldest_block_identifier` | [BlockIdentifier](https://www.rosetta-api.org/docs/models/BlockIdentifier.html) | Same as `genesis_block_identifier` |
| `sync_status` | [SyncStatus](https://www.rosetta-api.org/docs/models/SyncStatus.html) | `current_index` is the local head, `target_index` is the remote head, `synced` is true if `current_index` is within 100 blocks of `target_index` |
| `peers` | [][Peers](https://www.rosetta-api.org/docs/models/Peer.html) | Peers identified by their p2p multiaddr |

```
{
    "current_block_identifier": {
        "index": 912081,
        "hash": "Ut8CyGiruO31fRdeymzH4nbhYXTZX7dtZCq3SHCvQvE"
    },
    "current_block_timestamp": 1625780220000,
    "genesis_block_identifier": {
        "index": 910531,
        "hash": "XDnrsImMJCyEKB6JtcS7VCBPrJbQAD4GsFQIv4VzZT8"
    },
    "oldest_block_identifier": {
        "index": 910531,
        "hash": "XDnrsImMJCyEKB6JtcS7VCBPrJbQAD4GsFQIv4VzZT8"
    },
    "sync_status": {
        "current_index": 912081,
        "target_index": 913827,
        "synced": false
    },
    "peers": [
        {
            "peer_id": "/p2p/1123Uv91jSzGAyksPkyphLf7vp6VnWRVTcZfi9kS1Hgr7GArYKzf"
        },
        {
            "peer_id": "/p2p/1123wkBL6LuPSGHhmNP8A1s8LcfdNLbzMcXj9G6ZdwjHYthvY3t8"
        },
        {
            "peer_id": "/p2p/1125PK3KHz3w8BSvQnTVKNgpP78Rz1fMd9BiypqVzfyRfnzXBNwU"
        }
    ]
}
```

