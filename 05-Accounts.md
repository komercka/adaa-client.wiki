# Accounts

## Request Accounts

```bash
curl --location --request GET 'https://api-gateway.kb.cz/adaa/v2/accounts' \
--header 'x-correlation-id: 9f1670dd-db08-4cbb-aa31-ac0454b42657' \
--header 'apiKey: eyJ4NXQiOiJPVFl5T0RCa1l6YzNNemhpWkdVd05XWmpNemhqWlRsbU1EaGhPRFU0WVRJMk5qUTFPVE5sTkE9PSIsImtpZCI6InByb2RfYXBpbSIsInR5cCI6IkpXVCIsImFsZyI6IlJTMjU2In0=.eyJzdWIiOiJLQi1DVVNcL21pbG9zQHNvbnRhay5ldUBjYXJib24uc3VwZXIiLCJhcHBsaWNhdGlvbiI6eyJvd25lciI6IktCLUNVU1wvbWlsb3NAc29udGFrLmV1IiwidGllclF1b3RhVHlwZSI6bnVsbCwidGllciI6IlVubGltaXRlZCIsIm5hbWUiOiJDbGllbnQtUmVnaXN0cmF0aW9uLVNhbmRib3hfdjJfMSIsImlkIjozMywidXVpZCI6IjhmZDY4MmI4LWM3MmYtNGMwMS1iNmRlLWZmMjU1MjhlZDMxMSJ9LCJpc3MiOiJodHRwczpcL1wvYXBpbS5wcm9kLm9iLW91dGJvdW5kLmtiY2xvdWRcL29hdXRoMlwvdG9rZW4iLCJ0aWVySW5mbyI6eyJVbmxpbWl0ZWQiOnsidGllclF1b3RhVHlwZSI6InJlcXVlc3RDb3VudCIsImdyYXBoUUxNYXhDb21wbGV4aXR5IjowLCJncmFwaFFMTWF4RGVwdGgiOjAsInN0b3BPblF1b3RhUmVhY2giOnRydWUsInNwaWtlQXJyZXN0TGltaXQiOjAsInNwaWtlQXJyZXN0VW5pdCI6bnVsbH19LCJrZXl0eXBlIjoiUFJPRFVDVElPTiIsInN1YnNjcmliZWRBUElzIjpbeyJzdWJzY3JpYmVyVGVuYW50RG9tYWluIjoiY2FyYm9uLnN1cGVyIiwibmFtZSI6IkNsaWVudC1SZWdpc3RyYXRpb24tU2FuZGJveCIsImNvbnRleHQiOiJcL3NhbmRib3hcL2NsaWVudC1yZWdpc3RyYXRpb25cL3YyIiwicHVibGlzaGVyIjoiYWRtaW4iLCJ2ZXJzaW9uIjoidjIiLCJzdWJzY3JpcHRpb25UaWVyIjoiVW5saW1pdGVkIn1dLCJpYXQiOjE3MDIwNDEzNDcsImp0aSI6IjNjNDZkNGJiLTEyZWMtNDI2Ni04MmQxLWNlZjZjMzUzM2M2MyJ9.QXaJy0rqw9S2XLRtDEpQExoSs3IE_0pJWvZ_5en4EdYiKnK5p2wSL6z51xzAuVVGvqUivF_akRF3NHnMMy44pURty5dnWDl8rCaIvGzyWHqawnNunD8bqHzYzEi6ilh399v_Xi4XEIZvj6GL8thSXpNa4cEMAagtxVHb_ljqLV5EwIirbEGbeRQlWPO6dfSZ83qyF_XrADMzEv5dnZu9wJ0uJrQ0ooXQaArjLxz2RyRQkbKLy-fAXZ0aFAdGomV9Kdzsq3UZd5Ll74rJM0DBUq1YONr7JVc_IxOuG3IbrydA0lbA9CQxCCrl9ZT-b8YteUSVaQObhzlnCPI5FwZXLw==' \
--header 'Content-Type: application/json' \
--header 'Authorization: Bearer eyJ0eXAiOiJKV1QiLCJraWQiOiJ3RjJTa1I3NWMxamZsZ1VIOWJ6Wno3Tzllemc9IiwiYWxnIjoiUlMyNTYifQ.eyJzdWIiOiJBUElJRD01MmYwNDgyNjM3OTM0ZGZmOWY5MjE1MTBhMjlhMWYwYSIsImN0cyI6Ik9BVVRIMl9TVEFURUxFU1NfR1JBTlQiLCJhdXRoX2xldmVsIjo2LCJhdWRpdFRyYWNraW5nSWQiOiJjODA1OTU2Ni1mZmIwLTQ1MGItOTA5Ny1iMTRhMjVhNWFiMWMtMjU3MDUwNjIiLCJpc3MiOiJodHRwczovL2NhYXMua2IuY3ovb3BlbmFtL29hdXRoMiIsInRva2VuTmFtZSI6ImFjY2Vzc190b2tlbiIsInRva2VuX3R5cGUiOiJCZWFyZXIiLCJhdXRoR3JhbnRJZCI6IkFRNzBZcFduekpKTmFnc1h4S3BucmoxVWd3NCIsImF1ZCI6IktpZmxpLTE2MzUiLCJuYmYiOjE2NTUzMDE3MjUsImdyYW50X3R5cGUiOiJyZWZyZXNoX3Rva2VuIiwic2NvcGUiOlsiYWRhYSJdLCJhdXRoX3RpbWUiOjE2MjM3NTczOTIsInJlYWxtIjoiLyIsImV4cCI6MTY1NTMwMTkwNSwiaWF0IjoxNjU1MzAxNzI1LCJleHBpcmVzX2luIjoxODAsImp0aSI6Ik5JRVMydVpsTk1teWNQSXNjRHVCQVAtRElHQSJ9.wEMoI5IMETzyBkJl6DMkqLCbsJgaLaKMeN1WuHvNwfZUs53aCgkWh9133PWCi36GrrySoNRWVO-lXhb-rgnwr984tXj9I6HgnoQWwvtGkPyh5sVe7pTVdomhpIue9aqAO-r0HlRRex_deDBEMwGXRhGuBmBpJNM3NI4kPCNL44OS4-120Qguhjoxv3XftYI8M8v94fqUqvj_tIew0Ms1FZzMfnzdiUStE87j8-jt5hrXMqP6w5riEagpzpUsCPmc4uedsn3uaL7GHoOe3hi1YNV7wOaQprA8xRhj751dG9xE5HCqjbB9wsjZO2Q17NOmIrnDyBKtwMlKnfEv-TLvfg' \
```

### Response Accounts

- We recommend saving the `accountId`.
- It is not necessary to generate a new `accountId` every time /transaction or other endpoints are called again.

```json
[
  {
    "accountId": "SU1iL3NaSmR1b3NYWEZLOTk2MG8rNVV6VzB4MzAvV3ExTWpHQVRmL2JNT2N3RWVCa0VXQVA3MnNabkJTc3BteldvNWNGT1U4U1VBbDREWXY1WlZMOGc9PQ",
    "iban": "CZ3201000000863596610267",
    "currency": "CZK",
    "nameI18N": "MůjÚčet 1",
    "productI18N": "MůjÚčet/MyAccount"
  },
  {
    "accountId": "aGZ0dCtjeTAzQjRabXN5OE9wYVZFeFA1Rk1Oa3hiQmNLMDVnTWdHRjJ2bWF6YVNZbTdhN04rWDdMYUV2aWVFbW1JZy94ckE1SlRJdys3bVpoSy93bHc9PQ",
    "iban": "CZ5401000001154933990227",
    "currency": "CZK",
    "nameI18N": "MůjÚčet 2",
    "productI18N": "MůjÚčet/MyAccount"
  },
  {
    "accountId": "eXBCcDBLUEFCT0Y0MUFSS2x6b0RNZUJHZzJHdk5wSlhFWWdKeWEySFlabkU4OEZJQTcxU05kLzc1SnFKa0dlZmF2RzRQbHgrVDY1QXZvZHhNWXZ1Vnc9PQ",
    "iban": "CZ0301000001158830140287",
    "currency": "CZK",
    "nameI18N": "MůjÚčet 3",
    "productI18N": "MůjÚčet/MyAccount"
  },
  {
    "accountId": "MlU5bnduTlVrY3p2S1NLd1UrWXc4QVNsbUhwaGVTcHVlaVJFbGFlWVM2OERBc2psMi9TcXQrV0dOUTZSN1oxOVFUSW80Njd6RW5MbFlPbEN5MkdmUUE9PQ",
    "iban": "CZ7901000001232334800277",
    "currency": "CZK",
    "nameI18N": "MůjÚčet operativní",
    "productI18N": "MůjÚčet/MyAccount"
  },
  {
    "accountId": "VlNyQjNMekpwMXo4WGJ4LzdQS2x3cm5iY3FIUHJ5djVIbkRWaHVkdHlRVjFWTnVTRzNUMzN2UHBjMERhaS9GbnE3aTlnSTVBUjdZWGR6MG1GeThFalE9PQ",
    "iban": "CZ2301000001071660240207",
    "currency": "CZK",
    "nameI18N": "MůjÚčet fakturační",
    "productI18N": "MůjÚčet/MyAccount"
  }
]
```

---

[Continue to Balances...](./06-Balances)
