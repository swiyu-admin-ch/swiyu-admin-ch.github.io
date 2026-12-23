---
title: Onboarding the swiyu Base & Trust Registry
toc: true
toc_sticky: true
excerpt: Detailed steps for the onboarding to the swiyu Sandbox Trust Infrastructure
header:
  teaser: ../../assets/images/cookbook_base_trust_registry.jpg
---

{% capture notice-text %}

Please be advised that the current system and its operations are provided on a best-effort basis and will continue to evolve over time. The security of the system and its overall maturity remain under development.

{% endcapture %}

<div class="notice--danger">
  <h4 class="no_toc">Public Beta/Sandbox</h4>
  {{ notice-text | markdownify }}
</div>

# 1. General Information & First Steps
The [swiyu Service Portal](https://portal.trust-infra.swiyu-int.admin.ch) is our application for onboarding to the Base and Trust Registry. To start the onboarding, go to this application and follow the instructions there. The service portal will guide you through the onboarding process. This cookbook will provide you with additional instructions where needed.

When onboarding and using the swiyu Trust Infrastructure, please be aware of the following restrictions and entitlements:

| Entity | Restrictions / Entitlements |
|---|---|
| Business Partner (BP) | max. 50 BPs per ePortal account |
| DIDs hosted on the Base Registry | max. 100 DIDs per BP (note: a fee is charged for each DID) |
| Status lists | max. 200 status lists per BP |

# 2. Subscribe to swiyu Trust Infrastructure APIs

Go to the API [self-service portal](https://selfservice.api.admin.ch/api-selfservice/apis) to subscribe to the swiyu Trust Infrastructure APIs.

## 2.1. Select Your Business Partner

If you are registered with multiple business partners, click the business partner ID in the top-right corner of the self-service portal to select the one you want to subscribe with.

[![API self-service list of APIs](../../assets/images/api_selfservice.png)](../../assets/images/api_selfservice.png)

## 2.2. Subscribe to the APIs

The swiyu Trust Infrastructure consists of three APIs. Subscribe your business partner to each of them:

**swiyucorebusiness_identifier:** Use this API to manage your public key material on the Base Registry.

**swiyucorebusiness_status:** Use this API to manage your [credential status lists](https://swiyu-admin-ch.github.io/specifications/swiss-profile-vc/#4-status-list).

**swiyucorebusiness_trust:** Use this API to manage your organisation's trust verification submissions.

For each API, select it and press **Subscribe**. You will be prompted to create a new application or select an existing one.

[![create or select an application](../../assets/images/create_select_application.png)](../../assets/images/create_select_application.png)

[![create application](../../assets/images/create_application.png)](../../assets/images/create_application.png)

{% capture subscription-hint %}

<p> ⚙️ One application and its token set grants access to all APIs it is subscribed to. However, the application must be individually subscribed to each API.</p>
<p> ⚙️ We suggest creating separate applications for each service you are running — e.g. one for your issuer service and one for your verifier service.</p>
<p> ⚙️ When subscribing an existing application to an additional API, you will need to refresh its tokens so they include the new subscription scope.</p>

{% endcapture %}

<div class="notice--warning">
  <h4 class="no_toc">Note:</h4>
  {{ subscription-hint | markdownify }}
</div>

## 2.3. Save Your Tokens

After subscribing, copy and securely store the access and refresh tokens shown for your application.

[![access tokens and customer key](../../assets/images/access_token.png)](../../assets/images/access_token.png)

{% capture token-notice %}

<p> ⚙️ The output of the application creation will be referenced as: <br>
SWIYU_IDENTIFIER_REGISTRY_CUSTOMER_KEY <br>
SWIYU_IDENTIFIER_REGISTRY_CUSTOMER_SECRET <br>
SWIYU_IDENTIFIER_REGISTRY_BOOTSTRAP_REFRESH_TOKEN <br>
SWIYU_IDENTIFIER_REGISTRY_ACCESS_TOKEN <br>
<hr>
SWIYU_STATUS_REGISTRY_CUSTOMER_KEY <br>
SWIYU_STATUS_REGISTRY_CUSTOMER_SECRET <br>
SWIYU_STATUS_REGISTRY_BOOTSTRAP_REFRESH_TOKEN <br>
SWIYU_STATUS_REGISTRY_ACCESS_TOKEN <br>
<hr>
SWIYU_TRUST_REGISTRY_CUSTOMER_KEY <br>
SWIYU_TRUST_REGISTRY_CUSTOMER_SECRET <br>
SWIYU_TRUST_REGISTRY_BOOTSTRAP_REFRESH_TOKEN <br>
SWIYU_TRUST_REGISTRY_ACCESS_TOKEN <br>
</p>
Safely store your keys, secrets, and tokens — this is the only time they are shown to you. It is possible to create new ones if necessary.<br>
The ACCESS_TOKEN expires after 24 hours and can be refreshed using the REFRESH_TOKEN. The REFRESH_TOKEN is valid for 168 hours. You can always create new tokens if you lose them or both expire.

{% endcapture %}

<div class="notice--warning">
  <h4 class="no_toc">Important:</h4>
  {{ token-notice | markdownify }}
</div>

## 2.4. API Documentation

Interactive API reference documentation is available for each of the three APIs:

- [swiyucorebusiness_identifier API reference](/api-docs/identifier/)
- [swiyucorebusiness_status API reference](/api-docs/status/)
- [swiyucorebusiness_trust API reference](/api-docs/trust/)

# 3. Create Your First DID

Creating a DID involves fetching your provisioned DID space, generating the DID log locally with the DID Toolbox, and uploading it. DID spaces are provisioned for you during the swiyu onboarding process.

## 3.1. Fetch Your DID Spaces

Call the **swiyucorebusiness_identifier** API to list the DID spaces provisioned for your business partner. Each entry represents a DID space on the Base Registry.

```sh
# Parameter
curl -X GET \
  "https://identifier-reg-api.trust-infra.swiyu-int.admin.ch/api/v1/identifier/business-entities/$PARTNER_ID/identifier/" \
  -H "Authorization: Bearer $SWIYU_IDENTIFIER_REGISTRY_ACCESS_TOKEN"

# Example response
{
  "content": [
    {
      "id": "18fa7c77-9dd1-4e20-a147-fb1bec146085",
      "identifierRegistryUrl": "https://identifier-reg.trust-infra.swiyu-int.admin.ch/api/v1/did/18fa7c77-9dd1-4e20-a147-fb1bec146085",
      "status": "NOT_INITIALIZED"
    }
  ],
  ...
}
```

<div class="notice--warning">
  Select an entry with <code>status: NOT_INITIALIZED</code> — this is the space that has not yet been populated with a DID log. Save its <code>id</code> and <code>identifierRegistryUrl</code>, referenced below as <code>IDENTIFIER_REGISTRY_ENTRY_ID</code> and <code>IDENTIFIER_REGISTRY_URL</code>.
</div>

## 3.2. Generate the DID Log

Use the [DID Toolbox](https://github.com/swiyu-admin-ch/didtoolbox-java/releases/latest) to generate a DID log for your reserved space. Pass the `identifierRegistryUrl` from step 3.1 as the `--identifier-registry-url` parameter.

When no key material is supplied, the DID Toolbox automatically generates Ed25519 key pairs and saves them as PEM files in a `.didtoolbox/` directory relative to your working directory. The DID log is written to stdout.

```sh
# Parameter
java -jar didtoolbox.jar create \
  --identifier-registry-url $IDENTIFIER_REGISTRY_URL \
  > did.jsonl

# Example
java -jar didtoolbox-2.3.0.jar create \
  --identifier-registry-url "https://identifier-reg.trust-infra.swiyu-int.admin.ch/api/v1/did/18fa7c77-9dd1-4e20-a147-fb1bec146085" \
  > did.jsonl
```

{% capture did-toolbox-hint %}

<p> ⚙️ The generated key files in <code>.didtoolbox/</code> are required for subsequent operations such as updating your DID or creating a Proof of Possession. Store them securely.</p>
<p> ⚙️ If you already have existing Ed25519 key pairs, supply them with <code>--signing-key-file</code> and <code>--verifying-key-files</code>. See the <a href="https://github.com/swiyu-admin-ch/didtoolbox-java">DID Toolbox documentation</a> for advanced key management options including Java KeyStore (PKCS12) and Securosys Primus HSM support.</p>

{% endcapture %}

<div class="notice--warning">
  <h4 class="no_toc">Note:</h4>
  {{ did-toolbox-hint | markdownify }}
</div>

## 3.3. Upload the DID Log

Upload the generated `did.jsonl` to your reserved DID space using the `PUT` endpoint. Use the `IDENTIFIER_REGISTRY_ENTRY_ID` from [step 3.1](#31-fetch-your-did-spaces).

```sh
# Parameter
curl -X PUT \
  "https://identifier-reg-api.trust-infra.swiyu-int.admin.ch/api/v1/identifier/business-entities/$PARTNER_ID/identifier-entries/$IDENTIFIER_REGISTRY_ENTRY_ID" \
  -H "Authorization: Bearer $SWIYU_IDENTIFIER_REGISTRY_ACCESS_TOKEN" \
  -H "Content-Type: application/jsonl+json" \
  --data-binary @did.jsonl

# Example
curl -X PUT \
  "https://identifier-reg-api.trust-infra.swiyu-int.admin.ch/api/v1/identifier/business-entities/8432e1f3-8119-4fb9-a879-190ab2cb9deb/identifier-entries/18fa7c77-9dd1-4e20-a147-fb1bec146085" \
  -H "Authorization: Bearer $SWIYU_IDENTIFIER_REGISTRY_ACCESS_TOKEN" \
  -H "Content-Type: application/jsonl+json" \
  --data-binary @did.jsonl
```

A `200 OK` response confirms your DID is now published on the Base Registry and resolvable at the `identifierRegistryUrl`.

{% capture did-upload-hint %}

<p> The Base Registry will reject uploads larger than 1 MB.</p>
<p> The Base Registry will reject the upload of a DID Log if the HTTPS URL derived from the DID does not match the URL of your assigned DID space.</p>

{% endcapture %}

<div class="notice--warning">
  <h4 class="no_toc">Note:</h4>
  {{ did-upload-hint | markdownify }}
</div>

## 3.4. Update an Existing DID Log

Use the `update` command to rotate keys or change the verification methods of an existing DID. The command appends a new version entry to the DID log and writes the updated log to stdout.

{% capture update-warning %}
The `update` command requires you to supply **all** keys that should be present in the new version — not just the changed ones. Any key omitted from the update will be removed from the DID document.
{% endcapture %}

<div class="notice--danger">
  <h4 class="no_toc">Important:</h4>
  {{ update-warning | markdownify }}
</div>

```sh
# Parameter
java -jar didtoolbox.jar update \
  --did-log-file $DID_LOG_PATH \
  --assert $ASSERT_KEY_NAME,$ASSERT_PUBLIC_KEY_PEM \
  --auth $AUTH_KEY_NAME,$AUTH_PUBLIC_KEY_PEM \
  --signing-key-file $SIGNING_KEY_PEM \
  --verifying-key-files $VERIFYING_KEY_PEM \
  > did-updated.jsonl

# Example (using the key files generated in step 3.2)
java -jar didtoolbox-2.3.0.jar update \
  -d did.jsonl \
  -a assert-key-01,.didtoolbox/assert-key-01.pub \
  -t auth-key-01,.didtoolbox/auth-key-01.pub \
  -s .didtoolbox/id_ed25519 \
  -v .didtoolbox/id_ed25519.pub \
  > did-updated.jsonl
```

Upload the updated log to the Base Registry using the same `PUT` endpoint as in [step 3.3](#33-upload-the-did-log):

```sh
curl -X PUT \
  "https://identifier-reg-api.trust-infra.swiyu-int.admin.ch/api/v1/identifier/business-entities/$PARTNER_ID/identifier-entries/$IDENTIFIER_REGISTRY_ENTRY_ID" \
  -H "Authorization: Bearer $SWIYU_IDENTIFIER_REGISTRY_ACCESS_TOKEN" \
  -H "Content-Type: application/jsonl+json" \
  --data-binary @did-updated.jsonl
```

# 4. Start the Trust Onboarding Process in the swiyu Service Portal
{: id="4-start-trust-onboarding-process-in-swiyu-portal"}
Once you have uploaded your DID log ([step 3.3](#33-upload-the-did-log)), you can start your trust onboarding process in the [swiyu Service Portal](https://portal.trust-infra.swiyu-int.admin.ch) via the "Start profile verification" button. Please follow the on-screen instructions until you need to provide the proof of possession.

[![Business partner detail view with "Start profile verification" button](../../assets/images/cookbook_start_trust_onboarding.png)](../../assets/images/cookbook_start_trust_onboarding.png)


# 5. Create Proof of Possession for Initial DID
During the trust onboarding process, you must prove to the Trust Registry that you control the private key corresponding to your DID's assertion method. A proof of possession (PoP) is a [JSON Web Token (JWT)](https://www.jwt.io/introduction#what-is-json-web-token) signed with a private key from your DID document. It can be created with the [DID Toolbox](https://github.com/swiyu-admin-ch/didtoolbox-java/releases/latest).

Prerequisites:

* A valid DID log containing at least one public key.
* The corresponding private key for that public key.
* A nonce — a unique challenge string provided by the Trust Registry.

<div class="notice--warning">
  The generated PoP is only valid for 24 hours.
</div>

## 5.1. Fetch the Challenge

Call the **swiyucorebusiness_trust** API to retrieve the pending trust onboarding submission for your business partner. The response provides the DID and a one-time `nonce`.

```sh
# Parameter
curl -X GET \
  "https://trust-reg-api.trust-infra.swiyu-int.admin.ch/api/v1/trust/trust-onboarding-submission/proof-of-possessions" \
  -H "Authorization: Bearer $SWIYU_TRUST_REGISTRY_ACCESS_TOKEN"

# Example response
[
  {
    "did": "did:webvh:QmfNchmAvY4EJ7WrxaiWRyrspV9B8dSRzUgcs4CWUggiBD:identifier-reg.trust-infra.swiyu-int.admin.ch:api:v1:did:18fa7c77-9dd1-4e20-a147-fb1bec146085",
    "nonce": "99A2BF79-3575-4824-87A5-8F66E6E8C2C7"
  }
]
```

Save the `did` and `nonce` values — they are referenced below as `DID` and `NONCE`.

## 5.2. Create the Proof of Possession

Use the DID Toolbox to sign the nonce with your assertion private key.

```sh
# Parameter
java -jar didtoolbox.jar create-pop \
  -d $DID_LOG_PATH \
  -k $ID_OF_PUBLIC_KEY \
  -s $PRIVATE_KEY_PEM_FILE_PATH \
  -n $NONCE

# Example
java -jar didtoolbox-2.3.0.jar create-pop \
  -d did.jsonl \
  -k "did:webvh:QmfNchmAvY4EJ7WrxaiWRyrspV9B8dSRzUgcs4CWUggiBD:identifier-reg.trust-infra.swiyu-int.admin.ch:api:v1:did:18fa7c77-9dd1-4e20-a147-fb1bec146085#assert-key-01" \
  -s .didtoolbox/assert-key-01 \
  -n "99A2BF79-3575-4824-87A5-8F66E6E8C2C7"
```

Save the output JWT as `POP_JWT`.

## 5.3. Submit the Proof of Possession

Upload the signed JWT to complete the trust onboarding submission.

```sh
# Parameter
curl -X POST \
  "https://trust-reg-api.trust-infra.swiyu-int.admin.ch/api/v1/trust/trust-onboarding-submission/proof-of-possessions" \
  -H "Authorization: Bearer $SWIYU_TRUST_REGISTRY_ACCESS_TOKEN" \
  -H "Content-Type: application/json" \
  -d "{\"proofOfPossessions\": [\"$POP_JWT\"]}"

# Example
curl -X POST \
  "https://trust-reg-api.trust-infra.swiyu-int.admin.ch/api/v1/trust/trust-onboarding-submission/proof-of-possessions" \
  -H "Authorization: Bearer $SWIYU_TRUST_REGISTRY_ACCESS_TOKEN" \
  -H "Content-Type: application/json" \
  -d "{\"proofOfPossessions\": [\"eyJhbGciOiJFZERTQSIsInR5cCI6IkpXVCJ9...\"]}"
```

A `200 OK` response confirms that your proof of possession has been received. Check the `status` field in the response: your DID is only registered in the Trust Registry once the submission reaches `SUCCEEDED`.

# 6. Adding Additional DIDs

Once your first DID is onboarded in the Trust Registry, you can register additional DIDs under the same business partner. Each new DID must be accompanied by a **trust-add-dids submission** containing proofs of possession from **both** your existing (permission) DID and every new DID being added.

## 6.1. Create a New DID Space
{: id="61-create-a-new-identifier-entry"}

Request a new DID space for your business partner via the **swiyucorebusiness_identifier** API.

```sh
# Parameter
curl -X POST \
  "https://identifier-reg-api.trust-infra.swiyu-int.admin.ch/api/v1/identifier/business-entities/$PARTNER_ID/identifier-entries/" \
  -H "Authorization: Bearer $SWIYU_IDENTIFIER_REGISTRY_ACCESS_TOKEN" \
  -H "Content-Type: application/json"

# Example response
{
  "id": "a3c9e12f-0451-4bde-bf7c-3a0f918db20e",
  "identifierRegistryUrl": "https://identifier-reg.trust-infra.swiyu-int.admin.ch/api/v1/did/a3c9e12f-0451-4bde-bf7c-3a0f918db20e",
  "status": "NOT_INITIALIZED"
}
```

Save the `id` as `IDENTIFIER_REGISTRY_ENTRY_ID_2` and `identifierRegistryUrl` as `IDENTIFIER_REGISTRY_URL_2`.

## 6.2. Generate and Upload the DID Log

Repeat [step 3.2](#32-generate-the-did-log) and [step 3.3](#33-upload-the-did-log) for the new DID space, using `IDENTIFIER_REGISTRY_URL_2` as the `--identifier-registry-url` argument and `IDENTIFIER_REGISTRY_ENTRY_ID_2` in the `PUT` request path. Store the resulting key files in a separate working directory (e.g. `did2/`) to keep them distinct from your first DID's keys.

Save the new DID as `NEW_DID`. It is the `id` of the DID document contained in the new DID log.

## 6.3. Create the Trust Add DIDs Submission

Submit a request to add the new DID to the Trust Registry. Provide your existing **permission DID** (the DID already registered in the Trust Registry) and the list of new DID(s) to add. The response contains a shared `nonce` that must be signed by all DIDs involved.

```sh
# Parameter
curl -X POST \
  "https://trust-reg-api.trust-infra.swiyu-int.admin.ch/api/v1/trust/trust-add-dids-submissions" \
  -H "Authorization: Bearer $SWIYU_TRUST_REGISTRY_ACCESS_TOKEN" \
  -H "Content-Type: application/json" \
  -d "{\"permissionDid\": \"$DID\", \"didsToAdd\": [\"$NEW_DID\"]}"

# Example response
{
  "id": "b7f3a1c5-9e24-4d61-a8c0-2e5f7b3d1a9e",
  "nonce": "A1B2C3D4-E5F6-7890-ABCD-EF1234567890"
}
```

Save the `id` as `TRUST_ADD_SUBMISSION_ID` and the `nonce` as `NONCE_2`.

## 6.4. Create Proof of Possession JWTs

Create one PoP JWT for **each DID** involved — your existing permission DID and every new DID being added. All PoPs use the same `NONCE_2`.

```sh
# PoP for the existing permission DID (authorises the addition)
java -jar didtoolbox.jar create-pop \
  -d did.jsonl \
  -k "$DID#assert-key-01" \
  -s .didtoolbox/assert-key-01 \
  -n "$NONCE_2"

# PoP for the new DID
java -jar didtoolbox.jar create-pop \
  -d did2.jsonl \
  -k "$NEW_DID#assert-key-01" \
  -s did2/.didtoolbox/assert-key-01 \
  -n "$NONCE_2"
```

Save the outputs as `POP_JWT_1` (permission DID) and `POP_JWT_2` (new DID).

## 6.5. Submit All Proofs of Possession

Upload all PoP JWTs in a single call to the trust-add-dids submission endpoint.

```sh
# Parameter
curl -X POST \
  "https://trust-reg-api.trust-infra.swiyu-int.admin.ch/api/v1/trust/trust-add-dids-submissions/$TRUST_ADD_SUBMISSION_ID" \
  -H "Authorization: Bearer $SWIYU_TRUST_REGISTRY_ACCESS_TOKEN" \
  -H "Content-Type: application/json" \
  -d "{\"proofOfPossessions\": [\"$POP_JWT_1\", \"$POP_JWT_2\"]}"

# Example
curl -X POST \
  "https://trust-reg-api.trust-infra.swiyu-int.admin.ch/api/v1/trust/trust-add-dids-submissions/b7f3a1c5-9e24-4d61-a8c0-2e5f7b3d1a9e" \
  -H "Authorization: Bearer $SWIYU_TRUST_REGISTRY_ACCESS_TOKEN" \
  -H "Content-Type: application/json" \
  -d "{\"proofOfPossessions\": [\"eyJhbGciOiJFZERTQSIsInR5cCI6IkpXVCJ9...\", \"eyJhbGciOiJFZERTQSIsInR5cCI6IkpXVCJ9...\"]}"
```

A `200 OK` response confirms that the proofs of possession have been received. Check the `status` field in the response: the new DID(s) are only added to the Trust Registry once the submission reaches `SUCCEEDED`. You can retrieve the current status with a `GET` request to the same URL.

# 7. Updating an Existing DID

To update an existing DID — for example to rotate keys — generate a new DID log using the `update` command of the DID Toolbox (see [step 3.4](#34-update-an-existing-did-log)) and upload it to the Base Registry using the `PUT` endpoint. The new log replaces the existing one for that DID space.

```sh
# Parameter
curl -X PUT \
  "https://identifier-reg-api.trust-infra.swiyu-int.admin.ch/api/v1/identifier/business-entities/$PARTNER_ID/identifier-entries/$IDENTIFIER_REGISTRY_ENTRY_ID" \
  -H "Authorization: Bearer $SWIYU_IDENTIFIER_REGISTRY_ACCESS_TOKEN" \
  -H "Content-Type: application/jsonl+json" \
  --data-binary @did-updated.jsonl

# Example
curl -X PUT \
  "https://identifier-reg-api.trust-infra.swiyu-int.admin.ch/api/v1/identifier/business-entities/8432e1f3-8119-4fb9-a879-190ab2cb9deb/identifier-entries/18fa7c77-9dd1-4e20-a147-fb1bec146085" \
  -H "Authorization: Bearer $SWIYU_IDENTIFIER_REGISTRY_ACCESS_TOKEN" \
  -H "Content-Type: application/jsonl+json" \
  --data-binary @did-updated.jsonl
```

A `200 OK` response confirms the updated DID log is published and the DID document is resolved from the new log.

# 8. Create a Verification Query Public Statement (vqPS)

A **Verification Query Public Statement (vqPS)** is a signed JWT published to the Trust Registry that declares the purpose and credential query a verifier intends to use. It is the technical mechanism by which verifiers transparently communicate what data they request from holders, as required by the swiyu [Trust Protocol](https://swiyu-admin-ch.github.io/specifications/trust-protocol-v2-0/).

Prerequisites:

* Your business partner is subscribed to the **swiyucorebusiness_trust** API (see [step 2](#2-subscribe-to-swiyu-trust-infrastructure-apis)).
* Your verifier DID is registered in the Trust Registry (see [step 5](#5-create-proof-of-possession-for-initial-did)).
* You have a valid `SWIYU_TRUST_REGISTRY_ACCESS_TOKEN`.

<div class="notice--warning">
The generic verifier can manage the vqPS independently. To do this, you need to provide the appropriate API credentials, but you do not need to follow the manual steps below.<br/>

For more information, please see the <a href="https://github.com/swiyu-admin-ch/swiyu-verifier#environment-variables">generic verifier documentation</a>.</div>


## 8.1. Submit the vqPS

Call the **swiyucorebusiness_trust** API to create a new vqPS submission. The system will sign and publish the statement to the Trust Registry on your behalf.

The request body contains:

| Field | Type | Required | Description |
|---|---|---|---|
| `waitForPublication` | boolean | ✓ | `true` to wait for the publication result in the response, `false` to return immediately and fetch the result later (see [step 8.2](#82-check-submission-status)) |
| `sub` | string | ✓ | Your verifier DID (`VERIFIER_DID`) — the subject the vqPS is issued for |
| `purpose_name` | localized map | ✓ | Human-readable name of the verification purpose, max 40 chars per locale |
| `purpose_description` | localized map | ✓ | Human-readable description of the verification purpose, max 1000 chars per locale |
| `scope` | string | ✓ | OpenID4VP scope string identifying this verification query |
| `query` | JSON object | ✓ | DCQL query describing the credential(s) and claims being requested |

Localized maps must include a `"default"` key and may include BCP 47 language tags (e.g. `"de-CH"`, `"fr-CH"`, `"it-CH"`, `"en"`).

```sh
# Parameter
curl -X POST \
  "https://trust-reg-api.trust-infra.swiyu-int.admin.ch/api/v1/trust/vqps-submissions" \
  -H "Authorization: Bearer $SWIYU_TRUST_REGISTRY_ACCESS_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
   "waitForPublication": true,
   "sub": "did:webvh:DEADBEEF0000000000000000000000000000000000000000000000000000000000000000000000000000000000000:identifier-data-service-d.bit.admin.ch:api:v1:did:00000000-0000-0000-0000-000000000000",
    "purpose_name": {"default": "Purpose name", "de-CH": "Zweckname", "fr-CH": "Nom de l'\''objectif"},
    "purpose_description": {"default": "This purpose allows verification of identity", "de-CH": "Dieser Zweck ermöglicht die Identitätsprüfung", "fr-CH": "Cet objectif permet la vérification d'\''identité"},
    "scope": "com.example.identityCardCredential_presentation",
    "query": {
      "credentials": [
        {
          "id": "some_identity_credential",
          "format": "dc+sd-jwt",
          "meta": {
            "vct_values": ["https://credentials.example.com/identity_credential"]
          },
          "claims": [
            {"path": ["last_name"]},
            {"path": ["first_name"]}
          ]
        }
      ]
    }
  }'

# Example response — HTTP 201 Created (status: PUBLICATION_SUCCEEDED)
{
  "id": "f8a8ced4-d11e-4a05-ac76-57f95eba36cd",
  "partnerId": "8432e1f3-8119-4fb9-a879-190ab2cb9deb",
  "version": 1,
  "status": "PUBLICATION_SUCCEEDED",
  "publicationResult": {
    "jti": "07f289d5-8b1f-4604-bf72-53bdcb71ee05",
    "jwt": "eyJhbGciOiJFUzI1NiIsInR5cCI6InN3aXl1LXZlcmlmaWNhdGlvbi1xdWVyeS1wdWJsaWMtc3RhdGVtZW50K2p3dCIsImtpZCI6ImRpZDpleGFtcGxlOnZlcmlmaWNhdGlvbi1zdGF0bWVudC1pc3N1ZXIja2V5LTEiLCJwcm9maWxlX3ZlcnNpb24iOiJzd2lzcy1wcm9maWxlLXRydXN0OjEuMC4wIn0.eyJqdGkiOiIwN2YyODlkNS04YjFmLTQ2MDQtYmY3Mi01M2JkY2I3MWVlMDUiLCJzdWIiOiJkaWQ6ZXhhbXBsZTp2ZXJpZmllciIsImlhdCI6MTY5MDM2MDk2OCwiZXhwIjoxNzUzNDMyOTY4LCJwdXJwb3NlX25hbWUiOiJiZWlzcGllbCBhYmZyYWdlIiwicHVycG9zZV9uYW1lI2RlLWNoIjoiYmVpc3BpZWwgYWJmcmFnZSIsInB1cnBvc2VfZGVzY3JpcHRpb24iOiJmcmFnZSBhYiB6dW0gYmVpc3BpZWwiLCJwdXJwb3NlX2Rlc2NyaXB0aW9uI2RlLWNoIjoiZnJhZ2UgYWIgenVtIGJlaXNwaWVsIiwicmVxdWVzdCI6eyJ0eXBlIjoiRENRTCIsInNjb3BlIjoiY29tLmV4YW1wbGUuaWRlbnRpdHlDYXJkQ3JlZGVudGlhbF9wcmVzZW50YXRpb24iLCJxdWVyeSI6eyJjcmVkZW50aWFscyI6W3siaWQiOiJteV9jcmVkZW50aWFsIiwiZm9ybWF0IjoiZGMrc2Qtand0IiwibWV0YSI6eyJ2Y3RfdmFsdWVzIjpbImh0dHBzOi8vY3JlZGVudGlhbHMuZXhhbXBsZS5jb20vaWRlbnRpdHlfY3JlZGVudGlhbCJdfSwiY2xhaW1zIjpbeyJwYXRoIjpbImxhc3RfbmFtZSJdfV19XX19fQ.<signature>",
    "expiresAt": "2024-10-29T09:35:16.809924Z"
  },
  "createdAt": "2024-10-29T09:35:16.809924Z",
  "updatedAt": "2024-10-29T09:35:16.809924Z"
}
```

Save the `id` field as `VQPS_SUBMISSION_ID`.

{% capture vqps-hint %}

<p> ⚙️ The POST request waits synchronously for publication if  `waitForPublication` is set to `true`. If the Trust Registry does not confirm publication within the expected time frame, a <code>504 Gateway Timeout</code> is returned. In that case, find your submission and its <code>id</code> with <a href="#83-list-all-vqps-submissions">step 8.3</a>, then use <a href="#82-check-submission-status">step 8.2</a> to poll the submission status until it reaches <code>PUBLICATION_SUCCEEDED</code> or <code>PUBLICATION_FAILED</code>.</p>
<p> ⚙️ Each unique verification query requires its own vqPS. If your verification purpose or the requested claims change, submit a new vqPS.</p>

{% endcapture %}

<div class="notice--warning">
  <h4 class="no_toc">Note:</h4>
  {{ vqps-hint | markdownify }}
</div>

## 8.2. Check Submission Status

If the initial POST request timed out, if you set `waitForPublication` to `false`, or if you need to inspect an existing submission, retrieve its current status by ID. If you do not have the ID, look it up with [step 8.3](#83-list-all-vqps-submissions).

```sh
# Parameter
curl -X GET \
  "https://trust-reg-api.trust-infra.swiyu-int.admin.ch/api/v1/trust/vqps-submissions/$VQPS_SUBMISSION_ID" \
  -H "Authorization: Bearer $SWIYU_TRUST_REGISTRY_ACCESS_TOKEN"

# Example response — HTTP 200 OK (status: PUBLICATION_SUCCEEDED)
{
  "id": "f8a8ced4-d11e-4a05-ac76-57f95eba36cd",
  "partnerId": "8432e1f3-8119-4fb9-a879-190ab2cb9deb",
  "version": 1,
  "status": "PUBLICATION_SUCCEEDED",
  "publicationResult": {
    "jti": "07f289d5-8b1f-4604-bf72-53bdcb71ee05",
    "jwt": "eyJhbGciOiJFUzI1NiIsInR5cCI6InN3aXl1LXZlcmlmaWNhdGlvbi1xdWVyeS1wdWJsaWMtc3RhdGVtZW50K2p3dCIsImtpZCI6ImRpZDpleGFtcGxlOnZlcmlmaWNhdGlvbi1zdGF0bWVudC1pc3N1ZXIja2V5LTEiLCJwcm9maWxlX3ZlcnNpb24iOiJzd2lzcy1wcm9maWxlLXRydXN0OjEuMC4wIn0.eyJqdGkiOiIwN2YyODlkNS04YjFmLTQ2MDQtYmY3Mi01M2JkY2I3MWVlMDUiLCJzdWIiOiJkaWQ6ZXhhbXBsZTp2ZXJpZmllciIsImlhdCI6MTY5MDM2MDk2OCwiZXhwIjoxNzUzNDMyOTY4LCJwdXJwb3NlX25hbWUiOiJiZWlzcGllbCBhYmZyYWdlIiwicHVycG9zZV9uYW1lI2RlLWNoIjoiYmVpc3BpZWwgYWJmcmFnZSIsInB1cnBvc2VfZGVzY3JpcHRpb24iOiJmcmFnZSBhYiB6dW0gYmVpc3BpZWwiLCJwdXJwb3NlX2Rlc2NyaXB0aW9uI2RlLWNoIjoiZnJhZ2UgYWIgenVtIGJlaXNwaWVsIiwicmVxdWVzdCI6eyJ0eXBlIjoiRENRTCIsInNjb3BlIjoiY29tLmV4YW1wbGUuaWRlbnRpdHlDYXJkQ3JlZGVudGlhbF9wcmVzZW50YXRpb24iLCJxdWVyeSI6eyJjcmVkZW50aWFscyI6W3siaWQiOiJteV9jcmVkZW50aWFsIiwiZm9ybWF0IjoiZGMrc2Qtand0IiwibWV0YSI6eyJ2Y3RfdmFsdWVzIjpbImh0dHBzOi8vY3JlZGVudGlhbHMuZXhhbXBsZS5jb20vaWRlbnRpdHlfY3JlZGVudGlhbCJdfSwiY2xhaW1zIjpbeyJwYXRoIjpbImxhc3RfbmFtZSJdfV19XX19fQ.<signature>",
    "expiresAt": "2024-10-29T09:35:16.809924Z"
  },
  "createdAt": "2024-10-29T09:35:16.809924Z",
  "updatedAt": "2024-10-29T09:35:16.809924Z"
}
```

The `status` field reflects the current state of the submission:

| Status | Meaning |
|---|---|
| `ACCEPTED` | The submission has been received and is awaiting publication |
| `PUBLICATION_SUCCEEDED` | The vqPS has been published in the Trust Registry; the signed JWT is available in `publicationResult.jwt` |
| `PUBLICATION_FAILED` | Publication failed; the reason is available in `publicationFailureReason` |

## 8.3. List All vqPS Submissions

To retrieve all vqPS submissions for your business partner, use the paginated list endpoint.

```sh
# Parameter
curl -X GET \
  "https://trust-reg-api.trust-infra.swiyu-int.admin.ch/api/v1/trust/vqps-submissions" \
  -H "Authorization: Bearer $SWIYU_TRUST_REGISTRY_ACCESS_TOKEN"
```

Results are sorted by `updatedAt` descending by default. Use standard pagination parameters (`page`, `size`, `sort`) to navigate through the results.

# 9. Variable Reference

The following variables are used in the commands and examples throughout this guide.

## 9.1. API Credentials

Obtained from the [self-service portal](https://selfservice.api.admin.ch/api-selfservice/apis) during [step 2.3](#23-save-your-tokens).

| Variable | Description |
|---|---|
| `SWIYU_IDENTIFIER_REGISTRY_CUSTOMER_KEY` | OAuth2 client ID for the `swiyucorebusiness_identifier` API |
| `SWIYU_IDENTIFIER_REGISTRY_CUSTOMER_SECRET` | OAuth2 client secret for the `swiyucorebusiness_identifier` API |
| `SWIYU_IDENTIFIER_REGISTRY_BOOTSTRAP_REFRESH_TOKEN` | Initial refresh token for the `swiyucorebusiness_identifier` API (valid 168 h) |
| `SWIYU_IDENTIFIER_REGISTRY_ACCESS_TOKEN` | Bearer token for the `swiyucorebusiness_identifier` API (valid 24 h) |
| `SWIYU_STATUS_REGISTRY_CUSTOMER_KEY` | OAuth2 client ID for the `swiyucorebusiness_status` API |
| `SWIYU_STATUS_REGISTRY_CUSTOMER_SECRET` | OAuth2 client secret for the `swiyucorebusiness_status` API |
| `SWIYU_STATUS_REGISTRY_BOOTSTRAP_REFRESH_TOKEN` | Initial refresh token for the `swiyucorebusiness_status` API (valid 168 h) |
| `SWIYU_STATUS_REGISTRY_ACCESS_TOKEN` | Bearer token for the `swiyucorebusiness_status` API (valid 24 h) |
| `SWIYU_TRUST_REGISTRY_CUSTOMER_KEY` | OAuth2 client ID for the `swiyucorebusiness_trust` API |
| `SWIYU_TRUST_REGISTRY_CUSTOMER_SECRET` | OAuth2 client secret for the `swiyucorebusiness_trust` API |
| `SWIYU_TRUST_REGISTRY_BOOTSTRAP_REFRESH_TOKEN` | Initial refresh token for the `swiyucorebusiness_trust` API (valid 168 h) |
| `SWIYU_TRUST_REGISTRY_ACCESS_TOKEN` | Bearer token for the `swiyucorebusiness_trust` API (valid 24 h) |

All credentials are shown once in the self-service portal when you create an application. The `ACCESS_TOKEN` can be refreshed using the `REFRESH_TOKEN`. Both can be regenerated in the portal at any time if lost.

## 9.2. Business Partner & DID Space

| Variable | Description | Where to get it |
|---|---|---|
| `PARTNER_ID` | UUID identifying your business partner | Shown in the top-right corner of the [self-service portal](https://selfservice.api.admin.ch/api-selfservice/apis) |
| `IDENTIFIER_REGISTRY_ENTRY_ID` | UUID of a specific DID space | The `id` field in the GET `/identifier/` response ([step 3.1](#31-fetch-your-did-spaces)) |
| `IDENTIFIER_REGISTRY_URL` | Public URL where your DID log is hosted | The `identifierRegistryUrl` field in the GET `/identifier/` response ([step 3.1](#31-fetch-your-did-spaces)) |

## 9.3. DID Toolbox

Generated by `didtoolbox create` in [step 3.2](#32-generate-the-did-log). All key files are written to the `.didtoolbox/` directory in your working directory.

| Variable | Description | Default location |
|---|---|---|
| `DID_LOG_PATH` | Path to your local DID log file | `did.jsonl` (stdout redirect from `didtoolbox create`) |
| `SIGNING_KEY_PEM` | Ed25519 private key used to sign DID log entries | `.didtoolbox/id_ed25519` |
| `VERIFYING_KEY_PEM` | Ed25519 public key corresponding to the signing key | `.didtoolbox/id_ed25519.pub` |
| `ASSERT_KEY_NAME` | Name you assign to the assertion verification method | Chosen by you (e.g. `assert-key-01`) |
| `ASSERT_PUBLIC_KEY_PEM` | Public key PEM file for the assertion method | `.didtoolbox/assert-key-01.pub` |
| `AUTH_KEY_NAME` | Name you assign to the authentication verification method | Chosen by you (e.g. `auth-key-01`) |
| `AUTH_PUBLIC_KEY_PEM` | Public key PEM file for the authentication method | `.didtoolbox/auth-key-01.pub` |

## 9.4. Proof of Possession

| Variable | Description | Where to get it |
|---|---|---|
| `ID_OF_PUBLIC_KEY` | Full DID key ID used to sign the PoP (e.g. `did:webvh:...#assert-key-01`) | The `id` field of a verification method in your DID document |
| `PRIVATE_KEY_PEM_FILE_PATH` | Private key corresponding to the chosen public key | In `.didtoolbox/` (e.g. `.didtoolbox/assert-key-01`) |
| `NONCE` | Unique challenge string provided by the Trust Registry | Provided by the Trust Registry when initiating a trust submission |
| `POP_JWT` | Signed JWT produced by `didtoolbox create-pop` | Output of [step 5](#5-create-proof-of-possession-for-initial-did) |
| `NEW_DID` | The additional DID to add to the Trust Registry | The `id` of the DID document in the DID log generated in [step 6.2](#62-generate-and-upload-the-did-log) |
| `TRUST_ADD_SUBMISSION_ID` | UUID of the trust-add-dids submission | The `id` field in the POST `/trust-add-dids-submissions` response ([step 6.3](#63-create-the-trust-add-dids-submission)) |
| `NONCE_2` | Challenge string signed by all DIDs in a trust-add-dids submission | The `nonce` field in the POST `/trust-add-dids-submissions` response ([step 6.3](#63-create-the-trust-add-dids-submission)) |

## 9.5. Verification Query Public Statement (vqPS)

| Variable | Description | Where to get it |
|---|---|---|
| `VERIFIER_DID` | The DID of the verifier submitting the vqPS | Your registered DID from [step 3](#3-create-your-first-did) or [step 6](#6-adding-additional-dids) |
| `VQPS_SUBMISSION_ID` | UUID of the created vqPS submission | The `id` field in the POST `/vqps-submissions` response ([step 8.1](#81-submit-the-vqps)) |
