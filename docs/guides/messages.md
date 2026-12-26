# Building request and response messages

A KMIP message consists of a header and one or more batch items.
Request messages use `RequestHeader` and `RequestBatchItem`, while
responses use `ResponseHeader` and `ResponseBatchItem`.

The version-specific classes live in `model/v1x2/structure` and
`model/v2x1/structure` (KMIP 2.1); KMIP 3.0 has its own classes under
`model/v3x0`. Each batch item contains an `Operation` and its
corresponding payload or result information.

## Create request (KMIP 2.1)

```java
KmipInitializer.initialize();
KmipContext.setSpec(KmipSpec.V2_1);

CreateOpRequestPayload payload = CreateOpRequestPayload.builder()
    .objectType(ObjectType.Standard.SYMMETRIC_KEY.inst())
    .attributes(Attributes.builder().build())          // add KmipAttribute values here
    .build();

RequestBatchItem item = RequestBatchItem.builder()
    .operation(Operation.Standard.CREATE.inst())
    .requestPayloadStructure(payload)
    .build();

RequestHeader header = RequestHeader.builder()
    .protocolVersion(ProtocolVersion.of(2, 1))
    .batchCount(BatchCount.of(1))
    .build();

RequestMessage message = RequestMessage.builder()
    .requestHeader(header)
    .requestBatchItem(item)
    .requestBatchItemError(new Exception("placeholder")) // see quirks
    .build();

byte[] wire = KmipCodecManager.createTtlvMapper().writeValueAsBytes(message);
```

JSON output (shortened):

```json
{"tag":"RequestMessage","type":"Structure","value":[
  {"tag":"RequestHeader","type":"Structure","value":[
    {"tag":"ProtocolVersion", ...2.1...},
    {"tag":"BatchCount","type":"Integer","value":1}]},
  {"tag":"BatchItem","type":"Structure","value":[
    {"tag":"Operation","type":"Enumeration","value":"Create"},
    {"tag":"RequestPayload","type":"Structure","value":[
      {"tag":"ObjectType","type":"Enumeration","value":"SymmetricKey"},
      {"tag":"Attributes","type":"Structure","value":[]}]}]}]}
```

Executed by `DocumentationExamplesTest#createRequestMessageForKmip21`, which also reads the
message back in all three formats.

## Create response (KMIP 2.1)

A `ResponseMessage` contains a `ResponseHeader` and one or more
`ResponseBatchItem`s. Each batch item contains an `Operation`, a
`ResultStatus`, and, depending on the result, a response payload or
a result reason.

### Successful Create response

```java
KmipContext.setSpec(KmipSpec.V2_1);

ResponseHeader header = ResponseHeader.builder()
    .protocolVersion(ProtocolVersion.of(2, 1))
    .timeStamp(TimeStamp.of(OffsetDateTime.now()))
    .batchCount(BatchCount.of(1))
    .build();

CreateOpResponsePayload payload = CreateOpResponsePayload.builder()
    .objectType(ObjectType.Standard.SYMMETRIC_KEY.inst())
    .uniqueIdentifier(UniqueIdentifier.of("key-001"))
    .build();

ResponseBatchItem item = ResponseBatchItem.builder()
    .operation(Operation.Standard.CREATE.inst())
    .resultStatus(ResultStatus.Standard.SUCCESS.inst())
    .responsePayloadStructure(payload)
    .build();

ResponseMessage response = ResponseMessage.builder()
    .responseHeader(header)
    .responseBatchItem(item)
    .responseBatchItemError(new Exception("placeholder"))
    .build();
```

### Failed Create response

A failed operation contains a `ResultStatus` and `ResultReason` instead of a response payload.

```java
ResponseBatchItem item = ResponseBatchItem.builder()
    .operation(Operation.Standard.CREATE.inst())
    .resultStatus(ResultStatus.Standard.OPERATION_FAILED.inst())
    .resultReason(ResultReason.Standard.OBJECT_ALREADY_EXISTS.inst())
    .build();

ResponseMessage response = ResponseMessage.builder()
    .responseHeader(header)
    .responseBatchItem(item)
    .responseBatchItemError(new Exception("placeholder"))
    .build();
```

Executed by `DocumentationExamplesTest#successMessage` and
`DocumentationExamplesTest#failedMessage`, which verify JSON
serialization and deserialization into `ResponseMessage`.

## Reading messages

Read into the **concrete** class for the negotiated version:

```java
RequestMessage back = ttlv.readValue(wire, RequestMessage.class);
```

## Quirks to know

- **Batch item errors.** `RequestMessage` and `ResponseMessage` keep a parallel
  `List<Exception>` that is never serialized, and their constructors require it
  to have the same size as the batch item list. Supply one placeholder per item
  when building by hand. Because exceptions compare by identity,
  `message.equals(readBack)` is `false`; compare the re-serialized output instead.
- **Do not read through the interface in TTLV.** `ttlv.readValue(bytes, RequestMessageStructure.class)`
  resolves the header with the generic `SimpleRequestHeaderTtlvDeserializer`, which does not know
  `BatchCount`, and fails with `No class registered for tag 4325389`. JSON and XML resolve
  correctly; use the concrete class everywhere.
- **`Simple*` classes** (`SimpleRequestMessage`, ...) are generic scaffolding registered for
  `UnknownVersion` only, with a header that carries just a `ProtocolVersion`. Use the versioned
  classes above for real messages.
- **Version limits.** `BatchCount` is tagged for 1.2 and 2.1 only (not 3.0); `v3x0` has its own
  header and batch item.

## Operation payloads

Payload classes are named `<Operation>Op{Request,Response}Payload` and register against
`(spec, Operation)` via `RequestPayloadStructure.register`. Find the one for your operation:

```bash
ls src/main/java/org/purplebean/kmip/model/v2x1/structure/request/payload
```

Operations added in 1.2 live in `model/v1x2/.../payload`, those added in 3.0 in `model/v3x0/...`.
Known gap: the Query response does not yet include capability, profile and validation information
(see the [roadmap](../roadmap.md)).
