---
title: How to integrate the swiyu Generic Verifier
toc: true
toc_sticky: true
excerpt: Learn how to deploy the swiyu Generic Verifier Management Service
header:
  teaser: ../assets/images/cookbook_generic_verifier.jpg
---

{% capture notice-text %}

Please be advised that the current system and its operations are provided on a best-effort basis and will continue to evolve over time. The security of the system and its overall maturity remain under development.

{% endcapture %}

<div class="notice--danger">
  <h4 class="no_toc">Sandbox</h4>
  {{ notice-text | markdownify }}
</div>

The swiyu Generic Verifier is a web server implementing the technical standards as specified in the ["Swiss Profile Verification"](https://swiyu-admin-ch.github.io/specifications/swiss-profile-verification/). Together with the other generic components provided, this software forms a collection of APIs allowing issuance and verification of verifiable credentials without the need to reimplement the standards. You'll find additional documentation in this [GitHub repository](https://github.com/swiyu-admin-ch/swiyu-verifier).


[![ecosystem components](https://swiyu-admin-ch.github.io/assets/images/components.png)](https://swiyu-admin-ch.github.io/assets/images/components.png)

# Deployment instructions


> ⚙️ Please make sure that you did the following steps before starting the deployment:
>
> - Registered yourself on the swiyu Service Portal
> - Registered yourself on the API self-service Portal
> - Generated signing keys e.g. using the `didtoolbox.jar`
> - Generated a DID which is registered on the identifier registry
> - Verifier is trusted in swiyu Service Portal -> Follow the steps in [Start trust onboarding process in swiyu portal](https://swiyu-admin-ch.github.io/cookbooks/onboarding-base-and-trust-registry/#4-start-trust-onboarding-process-in-swiyu-portal) and [Create the Proof of Possession](https://swiyu-admin-ch.github.io/cookbooks/onboarding-base-and-trust-registry/#5-create-proof-of-possession-for-initial-did). The swiyu Profile and Business Partner ID combination must be marked as "Verified" in swiyu Service Portal.
> - Set the required environment variables in the next chapter. The following vqPS-related environment variables are optional, but it is recommended to configure them, as otherwise the wallet will display a warning: `SWIYU_TMS_AUTHORING_URL`, `SWIYU_TMS_OAUTH_TOKEN_URL`, `SWIYU_TMS_OAUTH_CLIENT_ID`, `SWIYU_TMS_OAUTH_CLIENT_SECRET` and `SWIYU_TMS_BOOTSTRAP_REFRESH_TOKEN`
>
> The required steps are also more thoroughly explained in the [Base- and Trust Registry Cookbook](https://swiyu-admin-ch.github.io/cookbooks/onboarding-base-and-trust-registry/)

## Set the environment variables

A sample compose file can be found in [`sample.compose.yml`](https://github.com/swiyu-admin-ch/swiyu-verifier/blob/main/sample.compose.yml) file. You also need to configure a list of environment variables in the `.env` file and adapt the
[verifier metadata](https://github.com/swiyu-admin-ch/swiyu-verifier/blob/main/sample.compose.yml#L40) to your use case.
The metadata information will be provided to the holder on a dedicated endpoint (`/oid4vp/api/openid-client-metadata.json`) serving as metadata information of your verifier.

| Name                          | Description                                                                                                                                                                                                                                                                                                     | Example                                                                                                                                                          |
|-------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `EXTERNAL_URL`                | This will be used to build the correct verification_deeplink. You must provide the /oid4vp endpoints there, which must use https-protocol otherwise the wallet will refuse to connect.                                                                                                                          | https://yourorganisation.com/yourverifier                                                                                                                        |
| `VERIFIER_DID`                | DID you created during the [onboarding](https://swiyu-admin-ch.github.io/cookbooks/onboarding-base-and-trust-registry/#3-create-your-first-did)                                                                                                                                 | did:webvh:mySCID12345213:identifier-reg.trust-infra.swiyu-int.admin.ch:api:v1:did:00000000-0000-0000-0000-000000000000             |
| `DID_VERIFICATION_METHOD`     | Verification method, which can be taken from the did DID log response. The Verification Method must match the selected SIGNING_KEY! [onboarding process](https://swiyu-admin-ch.github.io/cookbooks/onboarding-base-and-trust-registry/#32-generate-the-did-log) method             | did:webvh:mySCID12345213:identifier-reg.trust-infra.swiyu-int.admin.ch:api:v1:did:00000000-0000-0000-0000-000000000000#assert-key-01 |
| `SIGNING_KEY`                 | EC Private key, which can be taken from [onboarding process](https://swiyu-admin-ch.github.io/cookbooks/onboarding-base-and-trust-registry/#32-generate-the-did-log) you can use any generated key but it must match the `DID_VERIFICATION_METHOD`                              |
| `OPENID_CLIENT_METADATA_FILE` | Path to the OpenID client metadata file. An example can be found [here](https://github.com/swiyu-admin-ch/swiyu-verifier/blob/main/verifier-application/src/main/resources/client_metadata.json) or in the [sample_compose](https://github.com/swiyu-admin-ch/swiyu-verifier/blob/main/sample.compose.yml#L40). |
| `SWIYU_TMS_AUTHORING_URL`     | Base URL of the TMS CBS Authoring API used for On-the-Fly vqPS (Verification Query Public Statement) registration. When absent, the vqPS registration flow is disabled and no vqPS will be injected. | https://trust-reg-api.trust-infra.swiyu.admin.ch |
| `SWIYU_TMS_OAUTH_TOKEN_URL`   | OAuth2 token endpoint URL for obtaining a bearer token to authenticate against the TMS Authoring API. | https://keymanager-prd.api.admin.ch/keycloak/realms/APIGW/protocol/openid-connect/token |
| `SWIYU_TMS_OAUTH_CLIENT_ID`   | `SWIYU_TRUST_REGISTRY_CUSTOMER_KEY` from [Trust Registry API](https://swiyu-admin-ch.github.io/cookbooks/onboarding-base-and-trust-registry/#23-save-your-tokens) | |
| `SWIYU_TMS_OAUTH_CLIENT_SECRET` | `SWIYU_TRUST_REGISTRY_CUSTOMER_SECRET` from [Trust Registry API](https://swiyu-admin-ch.github.io/cookbooks/onboarding-base-and-trust-registry/#23-save-your-tokens) | |
| `SWIYU_TMS_BOOTSTRAP_REFRESH_TOKEN` | `SWIYU_TRUST_REGISTRY_BOOTSTRAP_REFRESH_TOKEN` from [Trust Registry API](https://swiyu-admin-ch.github.io/cookbooks/onboarding-base-and-trust-registry/#23-save-your-tokens) | |

> 💡 **Note:** `vqPS` stands for **Verification Query Public Statement**. If these variables are not set, the vqPS registration flow is disabled, and the wallet shows an "Unregistered Request" Warning, but the verification works.

Please note that in the default configuration the verifier service is set up in a way to easily gain experience with the verification process, not intended for production use. For additional information on how to securely deploy the swiyu-verifier check out the [Deployment considerations](https://github.com/swiyu-admin-ch/swiyu-verifier/blob/main/README.md#deployment-considerations) in the readme.

The provided images can be used with ARM based processors, but they are not optimized for ARM. To run them on ARM, either add `platform: linux/amd64` to the service definitions in `sample.compose.yml` or set `DOCKER_DEFAULT_PLATFORM=linux/amd64` when running Docker Compose, e.g. `DOCKER_DEFAULT_PLATFORM=linux/amd64 docker compose -f sample.compose.yml up`.

## Get started

Preconditions:

- The environment variables are set as described in the section above.
- The metadata is provided in the `sample.compose.yml` file. It can be edited by changing `configs -> openid_client_metadata_sample -> content`. The named config openid_client_metadata_sample is defined with inline JSON content and is then mounted as /openid_client_metadata_sample.json inside the container.

Please note that the `sample.compose.yml` is intended to be used for testing with the [swiyu Sandbox Wallet](https://github.com/swiyu-admin-ch/eidch-android-wallet#swiyu-sandbox-wallet) app. If you want to use it with the swiyu app instead, you need to remove the `DEEPLINK_SCHEMA` variable, which otherwise overrides the deep link schema; without it, the verifier falls back to the default `swiyu-verify`.

To run it, use for example Docker Compose:

```bash
docker compose -f sample.compose.yml up
```

A swiyu Sandbox Wallet for testing can be found here: <https://github.com/swiyu-admin-ch/eidch-android-wallet#swiyu-sandbox-wallet>

## Creating a verification

> 💡 For a detailed understanding of the verification process and the data structure of verification please consult the [Verification Process](https://github.com/swiyu-admin-ch/swiyu-verifier/blob/main/docs/verification_process.md) or the [documentation](https://github.com/swiyu-admin-ch/swiyu-verifier/blob/main/docs/architecture_generic_verifier.pdf).

Once the service is deployed you can create your first verification request.

Below you find an example for a verification request to check the age_over_18 from a [Beta Credential Service (BCS) Credential](https://www.bcs.admin.ch/bcs-web/#/)
The following request can be performed by using the [swagger endpoint](http://localhost:8083/swagger-ui/index.html) for the sample environment.

**Request**

>  ⚠️ The example below is only a bare minimum working example.

```bash
curl -X 'POST' 'http://localhost:8083/management/api/verifications' \
  -H "Content-Type: application/json" \
  -d '{
  "jwt_secured_authorization_request": true,
  "response_mode": "direct_post.jwt",
  "dcql_query": {
    "credentials": [
      {
        "id": "age_check_dcql",
        "format": "dc+sd-jwt",
        "meta": {
          "vct_values": [
            "betaid-sdjwt",
            "urn:ch.admin.fedpol.eid",
            "urn:ch.admin.fedpol.betaid",
            "urn:vct:ch.admin.bcs.betaid"
          ]
        },
        "claims": [
          {
            "path": [
              "age_over_18"
            ]
          }
        ],
        "require_cryptographic_holder_binding": true,
        "trusted_authorities": [
          {
            "type": "did",
            "values": [
              "did:webvh:QmdPxnNc9MzGYZ6qcHuvi8YpDVYWW7mmefnCTPcKapNEL5:identifier-reg.trust-infra.swiyu-int.admin.ch:api:v1:did:5f8a3c95-1772-4ebf-ada0-c88bafb258e1"
            ]
          }
        ]
      }
    ]
  }
}
'
```


### Request with vqPS (Verification Query Public Statement)

The following example includes a `verification_purpose` with a unique `scope`. The `scope` should be changed to a unique value for your organisation and use case, but it can be reused for all requests with the same `dcql_query`.

```bash
curl -X 'POST' 'http://localhost:8083/management/api/verifications' \
  -H "Content-Type: application/json" \
  -d '{
  "jwt_secured_authorization_request": true,
  "response_mode": "direct_post.jwt",
  "verification_purpose": {
    "scope": "ch.your.organisation.scope",
    "purpose_name": {
      "default": "Test"
    },
    "purpose_description": {
      "default": "This is a test and this is its description"
    }
  },
  "dcql_query": {
    "credentials": [
      {
        "id": "age_check_dcql",
        "format": "dc+sd-jwt",
        "meta": {
          "vct_values": [
            "betaid-sdjwt",
            "urn:ch.admin.fedpol.eid",
            "urn:ch.admin.fedpol.betaid",
            "urn:vct:ch.admin.bcs.betaid"
          ]
        },
        "claims": [
          {
            "path": [
              "age_over_18"
            ]
          }
        ],
        "require_cryptographic_holder_binding": true,
        "trusted_authorities": [
          {
            "type": "did",
            "values": [
              "did:webvh:QmdPxnNc9MzGYZ6qcHuvi8YpDVYWW7mmefnCTPcKapNEL5:identifier-reg.trust-infra.swiyu-int.admin.ch:api:v1:did:5f8a3c95-1772-4ebf-ada0-c88bafb258e1"
            ]
          }
        ]
      }
    ]
  }
}'
```

> ⚠️ Please store the value of <code>"id"</code> field from the response above into shell variable <code>VERIFICATION_ID</code>, as it is required in the "Get the verification result" call.

> 💡 The field <strong><code>trusted_authorities</code>:</strong> contains a list of DIDs from credential issuers whose credentials your verifier will accept. Replace the BCS did<code>did:webvh:QmdPxnNc9MzGYZ6qc...</code> placeholder with the actual DID of your issuer. For quick testing with the Beta Credential Service (BCS), you can use the provided example call. Then issue a credential using <a href="https://www.bcs.admin.ch/bcs-web/#/">Beta-ID</a> and verify it with your own verifier.

**Response**

The response contains a `"verification_deeplink"` field which points to the verification request, that you have created. To use the link, create a deep-link QR code from the `"verification_deeplink"` response field and scan it with the swiyu-Wallet app.

```json
{
    "id": "4d7c91e9....",
    "request_nonce": "hqxN8V...",
    "state": "PENDING",
    "verification_url": "http://localhost:8083/oid4vp/api/request-object/4d7c91e9....",
    "verification_deeplink": "swiyu-verify://?client_id=did%3Aexample%3A12345&request_uri=http%3A%2F%2F%24%7Bserver.host%7D%3A8083%2Foid4vp%2Fapi%2Frequest-object%2F4d7c91e9...."
}
```

## Get the verification result

**Request**

> ⚠️ This is an example for the sample environment. Please replace the placeholder `${VERIFICATION_ID}` with the actual ID of the verification, or just ensure the shell variable `VERIFICATION_ID` has already been set accordingly.

```bash
curl -X GET \
  -H "Accept: application/json" \
  http://localhost:8083/management/api/verifications/${VERIFICATION_ID}
```

# Testing your instance

We provide a [test application](https://github.com/swiyu-admin-ch/swiyu-generic-application-test) for running end-to-end tests and a [test wallet](https://github.com/swiyu-admin-ch/swiyu-generic-test-wallet) to validate your instance of the generic components.

# Keep up to date

As the Sandbox environment is constantly being developed, we recommend that you subscribe to our release announcements on [GitHub](https://github.com/orgs/swiyu-admin-ch/discussions/11?sort=new) or on the [technical documentation website](https://swiyu-admin-ch.github.io/) so that you stay informed about new versions. 

# Your Feedback?

We would be pleased if you spend about 3 additional minutes and give us feedback on the swiyu Sandbox Trust Infrastructure and your onboarding process! With the Sandbox, we want to give ecosystem stakeholders the opportunity to gain initial experience and build their own use cases on the trust infrastructure of the future e-ID. Your [feedback](https://findmind.ch/c/feedback_publicbeta_infr_en) will help us to further develop and improve the touchpoints, and we greatly appreciate your support.
