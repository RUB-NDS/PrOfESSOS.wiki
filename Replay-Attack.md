```json
Header:   { "alg": "HS256" }
Body:     {
      "iss": "http://openidConnectProvider.com/",
      "sub": "user1",
  --> "exp": 1444148908,       <--
  --> "iat": 1444148308,       <--
  --> "nonce": "40c6b33b9a2e", <--
      "aud": "http://client.com/",
      }
Signature: AF45JF93LKD76D....
```

#### Attack Scenario & Impact

Replay attacks allow to reuse an ID token in order to authenticate the attacker as a victim. As a prerequisite, the attacker needs to get in possession of an old token and submit it to the Client. One example of retrieving old tokens is by crawling support forums or using a web search engine like Google.

#### Attack Defense

The listing above highlights three parameters that are used to prevent replay attacks. The parameter `iat` (issued at) indicates the time on which the ID token is created. The parameter `exp` (expires) indicates the latest time on which the ID token is valid. A Client implementation must verify if the current time is after `iat` but before `exp`.

#### Attack Defense: Code Flow

The parameters `iat` and `exp` MUST be checked according to the OIDC Specification, Section 3.1.3.7, Steps 9-10. The specification also advices to check the `nonce` parameter to prevent replay attacks (see OIDC Specification, Section 3.1.3.7, Step 11), but lacks in giving details how to do this properly.

#### Attack Defense: Implicit Flow

The parameters `iat` and `exp` do not directly prevent replay attacks, since the token can be submitted multiple times during the valid time frame. To get real reply protection, the specification offers the use of the `nonce` parameter (OIDC Specification, Section 3.2.2.11). Unfortunately, the specification states checking the `nonce` as a *SHOULD* (although the parameter *MUST* be present, OIDC Specifcation Section 3.2.2.10).

Checking nonces is a non-trivial problem. A very short hint on implementing `nonce` validation is given in .

#### Summary: Replay Attacks

Although the specification gives clear instructions to prevent replay attacks, checking nonces and token expiration parameters is still a problem due to our research in investigating implementations. Detailed evaluation results will be provided soon.

