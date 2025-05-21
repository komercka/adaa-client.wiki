# Balances

- `PREVIOUSLY_CLOSED_BOOK` - the accounting balance
- `CLOSING_AVAILABLE` - available balance

## Request Balances

```bash
curl --location --request GET 'https://api-gateway.kb.cz/adaa/v2/accounts/SU1iL3NaSmR1b3NYWEZLOTk2MG8rNVV6VzB4MzAvV3ExTWpHQVRmL2JNT2N3RWVCa0VXQVA3MnNabkJTc3BteldvNWNGT1U4U1VBbDREWXY1WlZMOGc9PQ/balances' \
--header 'x-correlation-id: 0595d8f5-c4be-4402-9d11-69dd934a7805' \
--header 'apiKey:  eyJ4NXQiOiJPVFl5T0RCa1l6YzNNemhpWkdVd05XWmpNemhqWlRsbU1EaGhPRFU0WVRJMk5qUTFPVE5sTkE9PSIsImtpZCI6InByb2RfYXBpbSIsInR5cCI6IkpXVCIsImFsZyI6IlJTMjU2In0=.eyJzdWIiOiJLQi1DVVNcL21pbG9zQHNvbnRhay5ldUBjYXJib24uc3VwZXIiLCJhcHBsaWNhdGlvbiI6eyJvd25lciI6IktCLUNVU1wvbWlsb3NAc29udGFrLmV1IiwidGllclF1b3RhVHlwZSI6bnVsbCwidGllciI6IlVubGltaXRlZCIsIm5hbWUiOiJDbGllbnQtUmVnaXN0cmF0aW9uLVNhbmRib3hfdjJfMSIsImlkIjozMywidXVpZCI6IjhmZDY4MmI4LWM3MmYtNGMwMS1iNmRlLWZmMjU1MjhlZDMxMSJ9LCJpc3MiOiJodHRwczpcL1wvYXBpbS5wcm9kLm9iLW91dGJvdW5kLmtiY2xvdWRcL29hdXRoMlwvdG9rZW4iLCJ0aWVySW5mbyI6eyJVbmxpbWl0ZWQiOnsidGllclF1b3RhVHlwZSI6InJlcXVlc3RDb3VudCIsImdyYXBoUUxNYXhDb21wbGV4aXR5IjowLCJncmFwaFFMTWF4RGVwdGgiOjAsInN0b3BPblF1b3RhUmVhY2giOnRydWUsInNwaWtlQXJyZXN0TGltaXQiOjAsInNwaWtlQXJyZXN0VW5pdCI6bnVsbH19LCJrZXl0eXBlIjoiUFJPRFVDVElPTiIsInN1YnNjcmliZWRBUElzIjpbeyJzdWJzY3JpYmVyVGVuYW50RG9tYWluIjoiY2FyYm9uLnN1cGVyIiwibmFtZSI6IkNsaWVudC1SZWdpc3RyYXRpb24tU2FuZGJveCIsImNvbnRleHQiOiJcL3NhbmRib3hcL2NsaWVudC1yZWdpc3RyYXRpb25cL3YyIiwicHVibGlzaGVyIjoiYWRtaW4iLCJ2ZXJzaW9uIjoidjIiLCJzdWJzY3JpcHRpb25UaWVyIjoiVW5saW1pdGVkIn1dLCJpYXQiOjE3MDIwNDEzNDcsImp0aSI6IjNjNDZkNGJiLTEyZWMtNDI2Ni04MmQxLWNlZjZjMzUzM2M2MyJ9.QXaJy0rqw9S2XLRtDEpQExoSs3IE_0pJWvZ_5en4EdYiKnK5p2wSL6z51xzAuVVGvqUivF_akRF3NHnMMy44pURty5dnWDl8rCaIvGzyWHqawnNunD8bqHzYzEi6ilh399v_Xi4XEIZvj6GL8thSXpNa4cEMAagtxVHb_ljqLV5EwIirbEGbeRQlWPO6dfSZ83qyF_XrADMzEv5dnZu9wJ0uJrQ0ooXQaArjLxz2RyRQkbKLy-fAXZ0aFAdGomV9Kdzsq3UZd5Ll74rJM0DBUq1YONr7JVc_IxOuG3IbrydA0lbA9CQxCCrl9ZT-b8YteUSVaQObhzlnCPI5FwZXLw==' \
--header 'Authorization: Bearer eyJ0eXAiOiJKV1QiLCJraWQiOiJ3RjJTa1I3NWMxamZsZ1VIOWJ6Wno3Tzllemc9IiwiYWxnIjoiUlMyNTYifQ.eyJzdWIiOiJBUElJRD01MmYwNDgyNjM3OTM0ZGZmOWY5MjE1MTBhMjlhMWYwYSIsImN0cyI6Ik9BVVRIMl9TVEFURUxFU1NfR1JBTlQiLCJhdXRoX2xldmVsIjo2LCJhdWRpdFRyYWNraW5nSWQiOiJlYmI0YTJmZS0yNjA3LTQ2OTUtOGU3Mi05OGU3Nzg5MmMwOGQtMjk5NjQ0MzEiLCJpc3MiOiJodHRwczovL2NhYXMua2IuY3ovb3BlbmFtL29hdXRoMiIsInRva2VuTmFtZSI6ImFjY2Vzc190b2tlbiIsInRva2VuX3R5cGUiOiJCZWFyZXIiLCJhdXRoR3JhbnRJZCI6IjF1bzJ1ZHNjS0dLSWQwVjFFT2ZzRW1sUUtQcyIsImF1ZCI6IktpZmxpLTE2MzUiLCJuYmYiOjE2NTUzNzc2MjAsImdyYW50X3R5cGUiOiJyZWZyZXNoX3Rva2VuIiwic2NvcGUiOlsiYWRhYSJdLCJhdXRoX3RpbWUiOjE2NTUzNzcyNzMsInJlYWxtIjoiLyIsImV4cCI6MTY1NTM3NzgwMCwiaWF0IjoxNjU1Mzc3NjIwLCJleHBpcmVzX2luIjoxODAsImp0aSI6IkludkM0TWRNYkw2aEVHbU16NVRHaTBNSnVmZyIsImNhYXNPcGVyYXRpb25JZCI6IjUyNzYyMTc3NmRiODQ0MTg5MGJjM2MzM2RkZjYzYmVlIn0.iHa9qv-sXNvAaBRMH-gPT6c554sLkKmwOouQ6z7rmjv1J3uhppDsyE9GPex-N5bUMX7qCJZuzVap4nUtR5FBXhrCBAl3LjnAc1qvB3SmG79s9VlK7khAOn4YIdmspQ5QoytTTebuDazAQd5GoXFKnnOyxbsfglhjQbH6lM9A-v_vL9WNwnmAq1Wra2U7S0iLzdkGr3gMKszT5sFAk3T1nC5fxrwZBCAsk5JR9Cy4mrPATNtpHqPiPphvFtj3ahg4fvw_ZBD_zl3Do-gbsDvgbij30mIa9DY6F89MqKS-HPI11KjbniJ0M1fPj2RUMzsMKVFn-UA6QZqZj2ArKXPB9Q'
```

## Response Balances

```json
[
  {
    "type": "CLOSING_AVAILABLE",
    // the accounting balance
    "creditDebitIndicator": "CREDIT",
    "amount": {
      "value": 85061.41,
      "currency": "CZK"
    },
    "validAt": "2022-06-16T11:07:03.156Z",
    "creditLine": {
      "value": 0.0,
      "currency": "CZK"
    }
  },
  {
    "type": "PREVIOUSLY_CLOSED_BOOK",
    // available balance
    "creditDebitIndicator": "CREDIT",
    "amount": {
      "value": 85061.41,
      "currency": "CZK"
    },
    "validAt": "2022-06-16T11:07:03.156Z",
    "creditLine": {
      "value": 0.0,
      "currency": "CZK"
    }
  }
]
```

---

[Continue to Transaction...](./07-Transactions)
