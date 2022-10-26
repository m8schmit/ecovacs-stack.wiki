## Topics
### Vacuum bot subscribe to

```typescript
iot/p2p/+/+/+/+/${bot_id}/${bot_class}/${bot_resource}/q/+/+
```

to listen request

```typescript
iot/cfg/${bot_id}/${bot_class}/${bot_resource}/+/+
```

for **c**on**f**i**g**, to receive a `setting` object (`{"setting2":{"cfg":{"video":{"version":"35.02","isAccept":true},"improve":{"version":"56.04","isAccept":true}}}}`)

```typescript
iot/dtcfg/${bot_id}/${bot_class}/${bot_resource}/+/+
```

for **d**eebo**tc**on**f**i**g**, never received a message on it so far.

```typescript
iot/dtgcfg/${bot_id}/${bot_class}/${bot_resource}/+/+
```

for **d**eebo**t**(general?)**c**on**f**i**g**, to receive a Base64 encoded Lua script who define some ALC function, and the same `setting2` object than on `cfg`. 
### Vacuum bot will send messages to

```typescript
iot/p2p/${command}/${bot_id}/${bot_class}/${bot_resource}/${requester_name}/${env /*'ecosys'*/)/${4_char_id} /*'1234'*//p /*for resPonse*//${request_id}/${j /* for Json */}
```

to answer to requests.

```typescript
iot/atr/${command}/${bot_id}/${bot_class}/${bot_resource}/${request_id}/${j /* for Json */}
```

to send status update.

## Messages

### commands and responses
TODO
### status messages
TODO

### Events

### Error Events