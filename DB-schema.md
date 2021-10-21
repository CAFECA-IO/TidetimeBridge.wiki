# DB schema

## level DB

tableName.key = JsonObject

- key: table.pk
- JsonObject: data contain each the table column

## bridgeDetail

| name | type | description |
| ---- | ---- | ---- |
| pk | string | srcChainID-srcTxHash |
| accountId  | string | account uuid from TideWalletJs |
| srcChainId | string | blockchainId like 8000003C |
| srcTokenAddress | string | token contract address, if not token, set it address(0) |
| destChainId | string | blockchainId like 8000003C |
| destTokenAddress | string | token contract address, if not token, set it address(0) |
| amount | string | amount in smallest unit |
| srcAddress | string | srcChain tx sent from |
| destAddress | string | destChain tx will send to |
| srcTxHash | string | srcChain tx hash |
| destTxHash | string | destChain tx hash |
| mintOrBurnTxHash | string | record mint or burn |
| receivedTimestamp | number | receive and create job timestamp |
| finalized | boolean | check is finalized |
| triggerData | string | stringify trigger data |


## jobListItem

| name | type | description |
| ---- | ---- | ---- |
| pk | string | state.srcChainID-srcTxHash |
| srcChainId | string | blockchainId like 8000003C |
| srcTxHash | string | srcChain tx hash |
| destTxHash | string | destChain tx hash |
| mintOrBurnTxHash | string | record mint or burn |
| step | number | record now step, for retry |
| finalized | boolean |
