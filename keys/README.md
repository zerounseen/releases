# Keys

| File | What it signs | How to recognise it |
|---|---|---|
| `mg-group-packages.gpg` | the APT repository (apt.zerounseen.com) | fingerprint `85B7 E20F 0325 57DC E1DA 4D5D 6882 6405 F59B A7E5` |
| `release-zurel1.pem` | the release manifest (`stable.txt`), Ed25519 | the raw key in base64: `VuMgRQlth8uQqo/4TtyzRTpRW33eWtC2FHJjB6rqMQg=` |

The same two values are on https://zerounseen.com/security.html. If they ever differ, trust neither and write to info@mg-group.ltd.
