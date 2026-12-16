---
title: "Trust Protocol 2.0"
toc: true
toc_sticky: true
excerpt: Trust Protocol Specification for the swiyu Trust Infrastructure
header:
  teaser: ../assets/images/specification-trust-protocol.jpg
---
<div class="notice--info">
  Version 2.0 <br>
  Status: draft - content is under review and may still change <br>
  Last edited: 2026-12-15
</div>


# Introduction 

This document defines the publicly consumable technical specification of the Trust Protocol, is based on JWTs and was created for the swiyu Trust Infrastructure. The aim is to provide a straight-forward solution allowing a governing body (trust issuer) to confirm the identity of Issuers and Verifiers, as well as propagating further claims about the legitimacy of the actors actions (e.g., issuance and verification of a specific credential type).

The trust protocol is based on [JWTs](https://datatracker.ietf.org/doc/html/rfc7519), and on the flows defined in [Swiss Profile Issuance](../swiss-profile-issuance/) and [Swiss Profile Verification](../swiss-profile-verification/).

JWTs are signed by a root trust anchor to authenticate the corresponding statement.

In the context of the Trust Protocol, those JWTs are referred to as statements, and are further split in:

- Trust Statement:
  Statements issued by a trust root anchor of type "Trust statement issuer". 
  Those statements do require a manual verification process by a governing body and are issued to a specific actors identifier.
- Trust List Statement:
  Statements issued by a trust root anchor of type "Trust statement issuer" which apply to multiple subjects.
  Those statements are actively managed by a governing body.
- Public Statement:
  Statements issued by a trust root anchor of type "Public transparency statement issuer".
  Those statements do not require a manual verification process in most cases and are issued to a specific actors identifier.

**KEY WORDS** for this Trust Protocol expand on RFC 2119 "Key words for use in RFCs to Indicate Requirement Levels". They are explained in the [general introduction for the specifications](https://swiyu-admin-ch.github.io/specifications/introduction/#key-words). They are to be interpreted as such when, and only when, they appear **bold** and CAPITALIZED.

# Trust Protocol

## Trust Markers

Each Issuer and Verifier in the swiyu ecosystem can be provided with various statements by the governing actor, identified in the [Swiss Profile Trust](../swiss-profile-trust/).
Those statements can be resolved to trust markers to assess the trust relationship between the different actors in an ongoing interaction.

Every actor in the ecosystem **SHOULD** validate the trust relationship with the party they interact with.
Note: The trust relationship may also be established by other means, for example out of band. 

The [Swiss Profile Trust](../swiss-profile-trust/) does further define which trust markers are required for a trusted relationship in the swiyu ecosystem.



The following trust markers are described in this protocol:

### Verified Identity Trust Marker (viTM)
The presence of this marker indicates that the identity of the actor is validated by the governing actor.

### Compliant Actor Trust Marker (caTM)
The presence of this marker indicates that the actor was not identified as a non-compliant actor in the ecosystem.

### Transparent Verification Trust Marker (tvTM)
The presence of this marker indicates that the ongoing verification request is publicly transparent and can be reviewed by 3rd party actors.
This does not mean the individual verification - neither what data is requested, nor what data is exposed to the Verifier - is publicly available, only that the Verifier made the type of verifications they are performing public for review.

### Governed use case Trust Marker (gucTM)
The presence of this marker indicates that the issuance or verification is identified to be protected by an governing actor. A valid authorization needs to be presented to continue processing such use cases.

#### Protected issuance 

The swiyu ecosystem defines certain VC Types as protected and requires special authorization by Issuers to be able to issue VCs of those types.

A VC Type is protected if and only if its "vct" claim is listed in the "vct_values" claim of an active [Protected Issuance Trust List Statement](#protected-issuance-trust-list-statement-pitls).

Issuers who issue such a VC **MUST** have a [Protected Issuance Authorization Trust Statement](#protected-issuance-authorization-trust-statement-piats).

#### Protected verification 

The swiyu ecosystem defines certain fields in any VC as protected and requires special authorization for Verifiers to be able to request those fields during verifications.

Those fields are defined in the current [Swiss Profile Trust](../swiss-profile-trust/) and are simple strings which match fully any claim in any VC with the same key value.

For example, the protected field `personal_administrative_number` (containing the "AHV Nummer") as shown in the [implementation example](https://swiyu-admin-ch.github.io/cookbooks/trust-protocol-2-0-implementation/#guctm---protected-verification) requires a [Protected Verification Authorization Trust Statement](#protected-verification-authorization-trust-statement-pvats) for Verifiers to be able to request it during verification.

### Governed use case authorization Trust Marker (gucaTM)

The presence of this marker indicates that the Issuer or Verifier does have authorization by the governing actor to process this use case.

## Trust Flows
Each trust flow is bound to an interaction between two actors. The flow indicates how an actor to resolve the trust markers to establish trust relationship. Adherence to the Trust Protocol enhances the privacy for the Holder.

All actors which consume statements **MUST** validate the received statements (see [Statement provisioning](#statement-provisioning)), before they act upon the data provided by those statements.
If a statement is not valid the trust marker evaluated **MUST NOT** be set for the trust relationship.

### Issuance

To allow the Wallet to mark the trust relationship to the Issuer with the [Verified Identity Trust Marker](#verified-identity-trust-marker-vitm) the following needs to be provided by the Issuer:

- The Issuer **MUST** provide his [Identity Trust Statement](#identity-trust-statement-idts) in the issuer metadata, as described in [Statement provisioning](#issuer-metadata).
  
An additional trust statement must be provided if the Issuer offers credentials which are part of the [Protected Issuance Trust List Statement](#protected-issuance-trust-list-statement-pitls). To allow the Wallet to mark the trust relationship to the Issuer with the [Governed use case authorization Trust Marker](#governed-use-case-authorization-trust-marker-gucatm) the following needs to be provided by the Issuer:
- The Issuer **MUST** provide, for each protected VC Type to be issued, the [Protected Issuance Authorization Trust Statement](#protected-issuance-authorization-trust-statement-piats) in the issuer metadata, as described in [Statement provisioning](#issuer-metadata).

#### Wallet view
The Wallet **SHOULD** read the [Identity Trust Statement](#identity-trust-statement-idts) and [Protected Issuance Authorization Trust Statement](#protected-issuance-authorization-trust-statement-piats) from the [issuers metadata](#issuer-metadata).

To process this flow the Wallet needs a Protected Issuance Trust List Statement, the currently active Protected Issuance Trust List Statement **SHOULD** be fetched via Retrieving Protected Issuance Trust List Statements.
To process this flow the actor needs a Non-Compliance Trust List Statement, the currently active Non-Compliance Trust List Statement **SHOULD** be fetched via retrieving Non-Compliance Trust List Statements.

The Wallet **MUST** make sure the received VCs VC Type matches the validated VC Type during the issuance trust process.

The Wallet **SHOULD** mark the trust relationship to the Issuer with the following trust marks if the necessary validations are done.
When performing the necessary validations the Wallet **MUST** perform all steps as in the table below.



<table>
  <tr>
    <th>Trust Mark</th>
    <th>Necessary Validations</th>
  </tr>
  <tr>
    <td>Verified Identity Trust Mark</td> 	
    <td>
      <ol>
        <li>Make sure the issuer provides a valid Identity Trust Statement in his issuer metadata.</li>
        <li>Validate that the DID, resolved from the "kid" header claim of the issuers signed issuer metadata, matches the "sub" claim of the Identity Trust Statement.</li>
      </ol>
    </td> 
  </tr>
  <tr>
    <td>Governed use case Trust Mark</td> 	
    <td>
      <ol>
        <li>Act upon a Protected Issuance Trust List Statement which is valid at the time of the trust process.</li>
        <li>Make sure that the "vct" claim of the offered VC is listed in the "vct_values" of the Protected Issuance Trust List Statement.</li>
      </ol>
    </td> 
  </tr>
  <tr>
    <td>Governed use case authorization Trust Mark</td> 	
    <td>
      <ol>
        <li>Validate that the trust relationship is already marked with the Governed use case Trust Mark.</li>
        <li>Act upon a Protected Issuance Trust List Statement which is valid at the time of the trust process.</li>
        <li>Make sure the Issuer provides a valid Protected Issuance Authorization Trust Statement in his issuer metadata.</li>
        <li>Validate that the DID, resolved from the "kid" header claim of the Issuers signed issuer metadata, is equal to the "sub" claim of the Protected Issuance Authorization Trust Statement.</li>
        <li>Make sure that the "can_issue.vct" claim of the Protected Issuance Authorization Trust Statement is equal to the VC Type of the offered credential.</li>
      </ol>
    </td> 
  </tr>
  <tr>
    <td>Compliant actor Trust Mark</td> 	
    <td>
      <ol>
        <li>Act upon a Non-Compliance Trust List Statement which is valid at the time of the trust process.</li>
        <li>Validate that the DID, resolved from the "kid" header claim of the issuers signed issuer metadata, is not listed in any Non-Compliant Actor Objects "actor" claim of the root "non_compliant_actors" claim.</li>
      </ol>
    </td> 
  </tr>  
</table>    




The following diagram shows how the Wallet could resolve trust markers:

[![trust-relationship-holder-issuer](/assets/images/trust-relationship-holder-issuer.png)](/assets/images/trust-relationship-holder-issuer.png)

### Verification

To allow the Wallet to mark the trust relationship to the Verifier with the Verified Identity Trust Mark the following needs to be provided by the Verifier:
- The Verifier **MUST** provide his Identity Trust Statement to the Wallet as described in [Statement provisioning](#jwt-secured-authorization-request-request-object).

To allow the Wallet to mark the trust relationship to the Verifier with the Governed use case authorization Trust Mark the following needs to be provided by the Verifier:
- The Verifier **MUST** provide the relevant Verification Query Public Statement to the wallet, as described in [Statement provisioning](#jwt-secured-authorization-request-request-object).
- The Verifier **MUST** link to the "scope" claim of the Verification Query Public Statement via the scope parameter, as defined in section 5.5 of [OpenID4VP](https://openid.net/specs/openid-4-verifiable-presentations-1_0.html#section-5.5).

To allow the Wallet to mark the trust relationship to the Verifier with the Governed use case authorization Trust Marker the following needs to be provided by the Verifier:
- The Verifier **MUST** provide for each protected VC Type to be verified a matching Protected Verification Authorization Trust Statement as described in [Statement provisioning](#jwt-secured-authorization-request-request-object).


#### Wallet view

The Wallet **MUST NOT** send any data which is not explicitly requested by the Verifier or data technically required to perform the verification, to the Verifier.

The Wallet **MUST** get consent of the user before sharing data with the Verifier.

The Wallet **SHOULD** read the Identity Trust Statement and Protected Verification Authorization Trust Statement of the Verifier from the JWT-Secured Authorization Request (Request Object).

The Wallet **MUST NOT** send the values of any protected fields to the Verifier, if the trust relationship to the Verifier is not marked with the Governed use case authorization Trust Marker.

To process this flow the actor needs an Non-Compliance Trust List Statement, the currently active Non-Compliance Trust List Statement **SHOULD** be fetched via Retrieving Non-Compliance Trust List Statements.



The Wallet **SHOULD** mark the trust relationship to the Verifier with the following trust marks if the necessary validations are done.

When performing the necessary validations the wallet **MUST** perform all steps as in the table below.




<table>
  <tr>
    <th>Trust Mark</th>
    <th>Necessary Validations</th>
  </tr>
  <tr>
    <td>Verified Identity Trust Mark</td> 	
    <td>
      <ol>
        <li>Validate that the provided attestations do contain exactly one Identity Trust Statement.</li>
        <li>Validate that the "client_id" claim of the Verifiers JWT-Secured Authorization Request matches the "sub" claim of the Identity Trust Statement.</li>
      </ol>
      If the "client_id" contains the prefix "decentralized_identifier:" it <b>MUST</b> be removed before the comparison.
    </td> 
  </tr>
  <tr>
    <td>Transparent verification Trust Mark</td> 	
    <td>
      <ol>
        <li>Validate that the provided attestations contain exactly one Verification Query Public Statement.</li>
        <li>Validate that the presentation request contains a "scope" parameter, as defined in section 5.5 of <a href="https://openid.net/specs/openid-4-verifiable-presentations-1_0.html#section-5.5">OpenID4VP</a>.</li>
        <li>Validate that the "scope" claim of the Verification Query Public Statement is contained in the presentation request "scope" claim.</li>
      </ol>
    </td> 
  </tr>
  <tr>
    <td>Governed use case Trust Mark</td> 	
    <td><ol><li>Identify at least one protected field in the presentation, as defined in "Protected Verification".</li></ol></td>
  </tr>
  <tr>
    <td>Governed use case authorization Trust Mark</td> 	
    <td>
      <ol>
        <li>Validate that the trust relationship is already marked with the Governed use case Trust Mark.</li>
        <li>Identify each protected field in the presentation, as defined in "Protected Verification".</li>
        <li>Protected fields <b>MUST</b> be matched against all claims which are send from the Wallet to the Verifier.</li>
        <li>For each protected field the Wallet <b>MUST</b> adhere to the following process:
          <ul>
            <li>Make sure the protected field is listed in the "authorized_fields" claim of a Protected Verification Authorization Trust Statement.</li>
            <li>Validate that the "client_id" claim of the Verifiers JWT-Secured Authorization Request matches the "sub" claim of the Protected Verification Authorization Trust Statement.</li>
          </ul></li>
      </ol>
      If the "client_id" contains the prefix "decentralized_identifier:" it <b>MUST</b> be removed before the comparison.
    </td> 
  </tr>
  <tr>
    <td>Compliant actor Trust Mark</td> 	
    <td>
      <ol>
        <li>Act upon a Non-Compliance Trust List Statement which is valid at the time of the trust process.</li>
        <li>Validate that the "client_id" claim of the Verifiers JWT-Secured Authorization Request is not listed in any Non-Compliant Actor Objects "actor" claim of the root "non_compliant_actors" claim.</li>
      </ol>
      If the "client_id" contains the prefix "decentralized_identifier:" it <b>MUST</b> be removed before the comparison.
    </td>
  </tr>  
</table>    





The following diagram shows how the Wallet could resolve trust markers:

[![trust-relationship-holder-verifier](/assets/images/trust-relationship-holder-verifier.png)](/assets/images/trust-relationship-holder-verifier.png)

#### Verifier view

The Verifier **MUST NOT** make any requests, or notify by any other means, the Issuer about the individual verification.

To process this flow the Verifier needs an Protected Issuance Trust List Statement, the currently active Protected Issuance Trust List Statement **SHOULD** be fetched via Retrieving Protected Issuance Trust List Statements.

The Verifier **SHOULD** mark the trust relationship to the Issuer with the following trust marks if the necessary validations are done.

When performing the necessary validations the Verifier **MUST** process trust marks for each presented VC and perform all steps as in the table below.



<table>
  <tr>
    <th>Trust Mark</th>
    <th>Necessary Validations</th>
  </tr>
  <tr>
    <td>Verified Identity Trust Mark</td> 	
    <td>
      <ol>
        <li>Validate that a trust registry provides, through the process described in Retrieving Identity Trust Statements, an Identity Trust Statement for the Issuers identifier of the VC.</li>
      </ol>
      Note: The process to resolve the VC Issuers identifier is defined in the <a href="swiyu-admin-ch.github.io/specifications/swiss-profile-vc/">Swiss Profile VC</a>
    </td> 
  </tr>
  <tr>
    <td>Governed use case Trust Mark</td> 	
    <td>
      <ol>
        <li>Act upon a Protected Issuance Trust List Statement which is valid at the time of the trust process.</li>
        <li>Make sure that the "vct" claim of the VC is listed in the "vct_values" of the Protected Issuance Trust List Statement</li>
      </ol>
    </td> 
  </tr>
  <tr>
    <td>Governed use case authorization Trust Mark</td> 	
    <td>
      <ol>
        <li>Validate that the trust relationship is already marked with the Verified Identity Trust Mark.</li>
        <li>Validate that the trust relationship is already marked with the Governed use case Trust Mark.</li>
        <li>Fetch the Issuers Protected Issuance Authorization Trust Statement from the currently [active Trust Registry] via Retrieving Protected Issuance Authorization Trust Statements.</li>
        <li>Validate that the "sub" claim of the Issuers Protected Issuance Authorization Trust Statement matches the "sub" claim of the Identity Trust Statement.</li>
        <li>Make sure that the "can_issue.vct" claim of the Protected Issuance Authorization Trust Statement is equal to the VC Type of the VC.</li>
      </ol>
    </td> 
  </tr>
</table>  




The following diagram shows how the Wallet could resolve trust markers:

[![trust-relationship-verifier-issuer](/assets/images/trust-relationship-verifier-issuer.png)](/assets/images/trust-relationship-verifier-issuer.png)


## Statement provisioning
Issuer and Verifier **MUST** provide identification and permission statements via their respective provisioning channels to the wallet.

Issuer and Verifier **MUST** provide identification as soon as possible in their respective flows.

Issuer and Verifier **SHOULD** make sure the provided data is up to date.

### Issuer
### Issuer Metadata 

The Issuer metadata are provided as signed metadata as defined in the [Swiss Profile Issuance](../swiss-profile-issuance/). The trust statements are included in the signed metadata. The trust statements included in the signed metadata provide a cryptographic chain of trust, with which proves that the metadata was created by the Issuer without outside call beyond the trust statement revocation status list.

The Issuer **MUST** provide the serialized Identity Trust Statement in the Issuer metadata in the claim "credential_issuer_identity_trust_statement".

The Issuer **MUST** provide, for each protected VC Type to be issued, a "protected_issuance_authorization_trust_statement" claim below the respective credential key in the "credential_configurations_supported" claim, as defined in 12.2.4. of [OpenID4VCI](https://openid.net/specs/openid-4-verifiable-credential-issuance-1_0.html#name-credential-issuer-metadata-p) containing the serialized Protected Issuance Authorization Trust Statement.

[Issuer Metadata implementation example](/cookbooks/trust-protocol-2-0-implementation/#issuer-metadata)

### Verifier

#### JWT-Secured Authorization Request (Request Object)

The Verifier **MUST** add his Identity Trust Statement, the relevant Verification Query Public Statement for this verification and if needed the relevant Protected Verification Authorization Trust Statement as attestations to the `verifier_info` claim in the JWT-Secured Authorization Request as defined in [OpenID4VP](https://openid.net/specs/openid-4-verifiable-presentations-1_0.html).

Each of those attestations **MUST** have the `format` claim `jwt`.

Each of those attestations **MUST NOT** utilize the `credential_ids` claim.

[Secured Authorization Request implementation example](/cookbooks/trust-protocol-2-0-implementation/#jwt-secured-authorization-request)

### Trust Registry

A trust registry, identified in the [Swiss Profile Trust](../swiss-profile-trust/), provides statements to the public.

For examples please use the following OpenAPI Specification: [Trust Protocol 2.0 Trust Registry.yaml].

A trust registry **MUST** provide the following HTTP REST endpoints:

#### Retrieving Identity Trust Statements 



<table>
  <tr>
    <th>Path</th>
    <th>Method</th>
    <th>Description</th>
  </tr>
  <tr>
    <td> /api/v2/identity-trust-statement/	</td>
    <td>GET</td> 
    <td><b>MUST</b> return a List Response Object, The content objects are serialized Identity Trust Statements. <br>
        <b>MUST</b> support the following parameters: <br>
        <table>
            <tr>
                <th>Name</th>
                <th>Type</th>
                <th>Default</th>
                <th>Description</th>
            </tr>
            <tr>
                <td>sub</td>
                <td>Query</td>
                <td>No default</td>
                <td>If provided <b>MUST</b> be a string. The trust registry returns only statements where the sub claim matches exactly.</td>
            </tr>
            <tr>
                <td>filterActive</td>
                <td>Query</td>
                <td>true</td>
                <td><b>MUST</b> be a boolean. Indicates that the trust registry only returns trust statements it deems active. <br> Implementation Note: The client still needs to validate the statements and cannot assume that all statements returned are indeed active.</td>
            </tr>
            <tr>
                <td>page</td>
                <td>Query</td>
                <td>0</td>
                <td><b>MUST</b> be an integer. The zero-based page index (0..N) to retrieve.</td>
            </tr>
            <tr>
                <td>size</td>
                <td>Query</td>
                <td>20</td>
                <td><b>MUST</b> be an integer. The requested size of the page to be returned. actual returned size may differ.</td>
            </tr>
        </table>
    </td>
  </tr>
  <tr>    
    <td>/api/v2/identity-trust-statement/{identifier}</td>
    <td>GET</td> 
    <td><b>MUST</b> return a serialized Identity Trust Statement. <br>
        <b>MUST</b> support the following parameters: <br>
         <table>
            <tr>
                <th>Name</th>
                <th>Type</th>
                <th>Default</th>
                <th>Description</th>
            </tr>
            <tr>
                <td>identifier</td>
                <td>Path</td>
                <td>No default</td>
                <td>URL encoded identifier of the actor in a format defined in the <a href="../swiss-profile-anchor/">Swiss Profile Anchor</a></td>
            </tr>
           </table> 
    </td>
  </tr>         
</table> 


#### Retrieving Verification Query Public Statements


 <table>
  <tr>
    <th>Path</th>
    <th>Method</th>
    <th>Description</th>
  </tr>
  <tr>
    <td> /api/v2/verification-query-public-statement/	</td> 	
    <td>GET</td> 
    <td> <b>MUST</b> return a List Response Object, The content objects are serialized Verification Query Public Statements. <br>
         <b>MUST</b> support the following parameters:       <br>
        <table>
            <tr>
                <th>Name</th>
                <th>Type</th>
                <th>Default</th>
                <th>Description</th>
            </tr>
            <tr>
                <td>sub</td> 
                <td>Query</td>
                <td>No default</td>
                <td>If provided <b>MUST</b> be a string. The trust registry returns only statements where the sub claim matches exactly.</td>
            </tr>
            <tr>
                <td>filterActive</td> 
                <td>Query</td>
                <td>true</td>
                <td><b>MUST</b> be a boolean. Indicates that the trust registry only returns trust statements it deems active. <br> Implementation Note: The client still needs to validate the statements and cannot assume that all statements returned are indeed active.</td>
            </tr>
            <tr> 
                <td>page</td>
                <td>Query</td>
                <td>0</td>
                <td><b>MUST</b> be an integer. The zero-based page index (0..N) to retrieve.</td>
            </tr>
            <tr>
                <td>size</td> 
                <td>Query</td>
                <td>20</td>
                <td><b>MUST</b> be an integer. The requested size of the page to be returned. Actual returned size may differ.</td>
            </tr>
        </table> 
    </td>
  </tr>      
  <tr>
    <td>/api/v2/verification-query-public-statement/{jti}</td> 
    <td>GET</td> 
    <td><b>MUST</b> return a serialized Verification Query Public Statement. <br>
        <b>MUST</b> support the following parameters: <br>
         <table>
            <tr>
                <th>Name</th>
                <th>Type</th>
                <th>Default</th>
                <th>Description</th>
            </tr>
            <tr>
                <td>jti</td>
                <td>Path</td>
                <td>No default</td>
                <td><b>MUST</b> be a UUIDv4, see [RFC 9562], of the Verification Query Public Statement to return.</td>
            </tr>
           </table>
    </td>
   </tr>        
</table> 

#### Retrieving Protected Verification Authorization Trust Statements


<table>
  <tr>
    <th>Path</th>
    <th>Method</th>
    <th>Description</th>
  </tr>
  <tr>
    <td> /api/v2/protected-verification-authorization-trust-statement/	</td> 	
    <td>GET</td> 
    <td> <b>MUST</b> return a List Response Object, The content objects are serialized Protected Verification Authorization Trust Statements.  <br>
         <b>MUST</b> support the following parameters:       <br>
        <table>
            <tr>
                <th>Name</th>
                <th>Type</th>
                <th>Default</th>
                <th>Description</th>
            </tr>
            <tr>
                <td>sub</td> 
                <td>Query</td>
                <td>No default</td>
                <td>If provided <b>MUST</b> be a string. The trust registry returns only statements where the sub claim matches exactly.</td>
            </tr>
            <tr>
                <td>filterActive</td> 
                <td>Query</td>
                <td>true</td>
                <td><b>MUST</b> be a boolean. Indicates that the trust registry only returns trust statements it deems active. <br>
Implementation Note: The client still needs to validate the statements and cannot assume that all statements returned are indeed active.</td>
            </tr>
            <tr> 
                <td>page</td>
                <td>Query</td>
                <td>0</td>
                <td><b>MUST</b> be an integer. The zero-based page index (0..N) to retrieve.</td>
            </tr>
            <tr>
                <td>size</td> 
                <td>Query</td>
                <td>20</td>
                <td><b>MUST</b> be an integer. The requested size of the page to be returned. Actual returned size may differ.</td>
            </tr>
        </table> 
    </td>
  </tr>      
  <tr>
    <td>/api/v2/protected-verification-authorization-trust-statement/{jti}</td> 
    <td>GET</td> 
    <td><b>MUST</b> return a serialized Protected Verification Authorization Trust Statement. <br>
        <b>MUST</b> support the following parameters: <br>
         <table>
            <tr>
                <th>Name</th>
                <th>Type</th>
                <th>Default</th>
                <th>Description</th>
            </tr>
            <tr>
                <td>jti</td>
                <td>Path</td>
                <td>No default</td>
                <td><b>MUST</b> be a UUIDv4, see [RFC 9562], of the Protected Verification Authorization Trust Statement to return.</td>
            </tr>
         </table> 
    </td>
   </tr>        
   <tr>
    <td>/api/v2/protected-verification-authorization-trust-statement/latest</td> 
    <td>GET</td> 
    <td>This endpoint provides the verifier, or any interested actor, with information on the verification authorizations currently available to this actor. To achieve this, the endpoint
        <b>MUST</b> return an array of serialized Protected Verification Authorization Trust Statements. <br>
        <b>MUST</b> support the following parameters: <br>
         <table>
            <tr>
                <th>Name</th>
                <th>Type</th>
                <th>Default</th>
                <th>Description</th>
            </tr>
            <tr>
                <td>sub</td>
                <td>Query</td>
                <td>No default</td>
                <td>If provided, <b>MUST</b> be a string. The Trust Registry returns only statements where the sub claim matches exactly.</td>
            </tr>
            <tr>
                <td>maxStatementsPerGroup</td>
                <td>Query</td>
                <td>1</td>
                <td>If provided, <b>MUST</b> be a positive integer greater than 0. The Trust Registry will return at most that many statements per authorized fields group.</td>
            </tr>
         </table> 
    </td>
   </tr>        
</table> 

#### Retrieving Protected Issuance Authorization Trust Statements  

<table>
  <tr>
    <th>Path</th>
    <th>Method</th>
    <th>Description</th>
  </tr>
  <tr>
    <td> /api/v2/protected-issuance-trust-list-statement/	</td> 	
    <td>GET</td> 
    <td><b>MUST</b> return a List Response Object, The content objects are serialized Protected Issuance Trust List Statements.  <br>
         <b>MUST</b> support the following parameters:       <br>
        <table>
            <tr>
                <th>Name</th>
                <th>Type</th>
                <th>Default</th>
                <th>Description</th>
            </tr>
            <tr>
                <td>sub</td> 
                <td>Query</td>
                <td>No default</td>
                <td>If provided <b>MUST</b> be a string. The trust registry returns only statements where the sub claim matches exactly.</td>
            </tr>
            <tr>
                <td>filterActive</td> 
                <td>Query</td>
                <td>true</td>
                <td><b>MUST</b> be a boolean. Indicates that the trust registry only returns trust statements it deems active. <br>
Implementation Note: The client still needs to validate the statements and cannot assume that all statements returned are indeed active.</td>
            </tr>
            <tr>  
                <td>page</td>
                <td>Query</td>
                <td>0</td>
                <td><b>MUST</b> be an integer. The zero-based page index (0..N) to retrieve.</td>
            </tr>
            <tr>
                <td>size</td> 
                <td>Query</td>
                <td>20</td>
                <td><b>MUST</b> be an integer. The requested size of the page to be returned. Actual returned size may differ.</td>
            </tr>
        </table>
    </td>
  </tr>    
  <tr>
    <td>/api/v2/protected-issuance-authorization-trust-statement/{jti}</td> 
    <td>GET</td> 
    <td><b>MUST</b> return a serialized Protected Issuance Authorization Trust Statement.  <br>
        <b>MUST</b> support the following parameters: <br>
         <table>
            <tr>
                <th>Name</th>
                <th>Type</th>
                <th>Default</th>
                <th>Description</th>
            </tr>
            <tr>
                <td>jti</td>
                <td>Path</td>
                <td>No default</td>
                <td><b>MUST</b> be a UUIDv4, see [RFC 9562], of the Protected Issuance Authorization Trust Statement to return.</td>
            </tr>
         </table> 
    </td>
   </tr>
   <tr>
    <td>/api/v2/protected-issuance-authorization-trust-statement/latest</td> 
    <td>GET</td> 
    <td>This endpoint provides the issuer, or any interested actor, with information on the issuance authorizations currently available to this actor. To achieve this, the endpoint
        <b>MUST</b> return an array of serialized Protected Issuance Authorization Trust Statements as content.  <br>
        <b>MUST</b> support the following parameters: <br>
         <table>
            <tr>
                <th>Name</th>
                <th>Type</th>
                <th>Default</th>
                <th>Description</th>
            </tr>
            <tr>
                <td>sub</td>
                <td>Query</td>
                <td>No default</td>
                <td>If provided, <b>MUST</b> be a string. The Trust Registry returns only statements where the sub claim matches exactly.</td>
            </tr>
            <tr>
                <td>maxStatementsPerGroup</td>
                <td>Query</td>
                <td>1</td>
                <td>If provided, <b>MUST</b> be a positive integer greater than 0. The Trust Registry will return at most that many statements per vct group.</td>
            </tr>
         </table> 
    </td>
   </tr>
</table> 

#### Retrieving Protected Issuance Trust List Statements

<table>
  <tr>
    <th>Path</th>
    <th>Method</th>
    <th>Description</th>
  </tr>
  <tr>
    <td> /api/v2/protected-issuance-authorization-trust-statement/	</td> 	
    <td>GET</td> 
    <td><b>MUST</b> return a List Response Object, The content objects are serialized Protected Issuance Authorization Trust Statements.  <br>
         <b>MUST</b> support the following parameters:       <br>
        <table>
            <tr>
                <th>Name</th>
                <th>Type</th>
                <th>Default</th>
                <th>Description</th>
            </tr>
            <tr>
                <td>filterActive</td> 
                <td>Query</td>
                <td>true</td>
                <td><b>MUST</b> be a boolean. Indicates that the trust registry only returns trust statements it deems active.
Implementation Note: The client still needs to validate the statements and cannot assume that all statements returned are indeed active.</td>
            </tr>
            <tr> 
                <td>page</td>
                <td>Query</td>
                <td>0</td>
                <td><b>MUST</b> be an integer. The zero-based page index (0..N) to retrieve.</td>
            </tr>
            <tr>
                <td>size</td> 
                <td>Query</td>
                <td>20</td>
                <td><b>MUST</b> be an integer. The requested size of the page to be returned. Actual returned size may differ.</td>
            </tr>
        </table> 
    </td>
  </tr>      
  <tr>
    <td>/api/v2/protected-issuance-trust-list-statement/{jti}</td> 
    <td>GET</td> 
    <td><b>MUST</b> return are serialized Protected Issuance Trust List Statement  <br>
        <b>MUST</b> support the following parameters: <br>
         <table>
            <tr>
                <th>Name</th>
                <th>Type</th>
                <th>Default</th>
                <th>Description</th>
            </tr>
            <tr>
                <td>jti</td>
                <td>Path</td>
                <td>No default</td>
                <td><b>MUST</b> be a UUIDv4, see [RFC 9562], of the Protected Issuance Trust List Statement to return.</td>
            </tr>
         </table> 
    </td>
  </tr>         
  <tr>
          <td>/api/v2/protected-issuance-trust-list	</td> 	
          <td>GET</td> 
          <td><b>MUST</b> return are serialized Protected Issuance Trust List Statement</td>
  </tr>  
</table> 

#### Retrieving Non-Compliance Trust List Statements

| Path | Method | Description |
|--- |--- |--- |
| /api/v2/non-compliance-trust-list |	GET | **MUST** return are serialized Non-Compliance Trust List Statement. |

#### Shared object definitions

List Response Object 

| Field Name | Usage is | Value Description |
|--- |--- |--- |
| `content` | required | **MUST** be an array of objects. Objects are defined by the context of the endpoint utilizing the List Response Object. |
| `page` | required | **MUST** be an object. Fields detailed below |
| `page.size` | required | **MUST** be an integer depicting the size of the current page |
| `page.number` | required | **MUST** be an integer depicting the page number. |
| `page.totalPages` | required | **MUST** be an integer depicting the total count of pages |
| `page.totalElements` | required | **MUST** be an integer depicting the total count of elements over all pages |

[List Response Object implementation example](/cookbooks/trust-protocol-2-0-implementation/#trust-registry-list-response-object)

## Statements
### Representations
Statements **MUST** utilize the JWT format detailed below.

#### JWT Format
Statements **MUST** be valid in accordance to [RFC 7519].

If a statement needs to be serialized the JWS Compact Serialization **MUST** be used.

| Field Name | JWT location | Usage is | Claim Value Description |
|--- |--- |--- |--- |
| `typ` | Header | required | **MUST** be a string. Implementation Note: The specific statements define the typ string. |
| `alg` | Header | required | **MUST** be a cryptographic identifier string defined in the [Swiss Profile Trust](../swiss-profile-trust/) |
| `kid` | Header | required | **MUST** be an identifier which can be resolved to a specific cryptographic key as defined in the [Swiss Profile Anchor](../swiss-profile-anchor/). Implementation Note: The specific statements define the type of the Issuer, which are further defined in the [Swiss Profile Trust](../swiss-profile-trust/). |
| `jti` | Payload | required | **MUST** be a MUST be a UUIDv4, see [RFC 9562](https://www.rfc-editor.org/rfc/rfc9562). Identifies the statement. |
| `profile_version` | Header | required | **MUST** be a string identifying the trust protocol version to process the statement. **MUST** start with "swiss-profile-trust:" and afterward **MUST** contain a version string following the [Semantic Versioning](https://semver.org/lang/de/) standard. |
| `iat` | Payload | required | Issuance time, **MUST** be in accordance to [RFC 7519](https://datatracker.ietf.org/doc/html/rfc7519) |
| `exp` | Payload | required | Expiry of validity time, **MUST** be in accordance to [RFC 7519](https://datatracker.ietf.org/doc/html/rfc7519) |

To identify to which trust protocol a given statement belongs and how to process it the claims "profile_version" and "typ" **MUST** be evaluated.
The "profile_version" claim identifies the Trust Protocol version to utilize and the "typ" claim identifies the relevant statement of that trust protocol version.

#### Localization  

Certain claims of the statements need localization support.
To provide the localizated version of a string the following format is used:

`<claim name>#<language_tag>": "<localized value>`

language_tag **MUST** be a string in accordance to [BCP 47]

An application displaying a localized claim **SHOULD** display the localized value instead of the non localized value in accordance with the users preferences.<br>
If a claim is provided in a localized version it **SHOULD** also provide the locale of the default value.

[Localization implementation example](/cookbooks/trust-protocol-2-0-implementation/#localization)

## Statement types
### Identity Trust Statement (idTS)

This trust statement is provided by Issuers and Verifiers to link real-world identities to their cryptographic counterparts.

The trust statements contains the following fields:

| Field Name | JWT location | Usage is | Claim Value Description |
|--- |--- |--- |--- |
| `typ` | Header | required | **MUST** be "swiyu-identity-trust-statement+jwt" |
| `kid` | Header | required | This statement **MUST** be issued by an trust statement Issuer identified in the [Swiss Profile Trust](../swiss-profile-trust/). |
| `status` | Payload | required | **MUST** adhere to the status list revocation entry in a format defined by the [Swiss Profile VC](../swiss-profile-vc/). A statement **MUST** further be considered invalid when: status cannot be resolved status resolves does not resolve to valid the resolved status list is issued by a different identifier than the statement Implementation Note: A different key to the one used for the VC from the Issuer's identity is still acceptable. |
| `sub` | Payload | required | **MUST** be an identifier of the actor in a format defined in the [Swiss Profile Anchor](../swiss-profile-anchor/) |
| `entity_name` | Payload | required | **MUST** be a human readable string identifying the actor in the real world. MAY be [localized](#localization). |
| `is_state_actor` | Payload | required | **MUST** be a boolean (true/false) value. Indicates that the subject is considered a government approved state actor. |
| `registry_ids` | Payload | optional | **MUST** be an array of Registry ID Objects. |

Registry ID Object

| Field Name | Usage is | Claim Value Description |
|--- |--- |--- |
| `type` | required | **MUST** be a string defining the type of the registry identifier. We provide a non exhaustive list of well known types and corresponding information blow. |
| `value` | required | **MUST** be a string. Further requirements of the identifier might apply depending on the type of identifier. |

#### Well known registry IDs 

| Type Identifier | Example Value | Name | Owner | Spec |
|--- |--- |--- |--- |--- |
| `UID` | 123456789| Unternehmens-Identifikationsnummer | [Federal Statistical Office] | [FAQ] | 

[Identity trust statement implementation example](/cookbooks/trust-protocol-2-0-implementation/#identity-trust-statement)

### Verification Query Public Statement (vqPS)

This statement is provided by Verifiers to provide public transparency on their intended verification scope.

| Field Name | JWT Location | Usage is | Claim Value Description | 
|--- |--- |--- |--- |
| `typ` | Header | required |  **MUST** be "swiyu-verification-query-public-statement+jwt" | 
| `kid` | Header | required | This statement **MUST** be issued by a public transparency statement issuer identified in the [Swiss Profile Trust](../swiss-profile-trust/).| 
| `sub` |  Payload | required | **MUST** be an identifier of the Verifier in a format defined in the [Swiss Profile Anchor](../swiss-profile-anchor/) | 
| `purpose_name` | Payload |  required | **MUST** be a human readable string defining the purpose of this verification. **MUST NOT** contain more than 40 characters. MAY be localized | 
| `purpose_description` | Payload |  required | **MUST** be a human readable string defining the purpose of this verification. **MUST NOT** contain more than 1000 characters. MAY be localized. | 
| `request` |  Payload |  required | **MUST** be an Verification Request Object. | 

Verification Request Object 

| Field Name | Usage is| Claim Value Description | 
|--- |--- |--- |
| `type` | required | **MUST** be the string "DCQL"|
| `scope` | required | **MUST** be a string in accordance to the "scope" parameter defined in [OpenID4VP](https://openid.net/specs/openid-4-verifiable-presentations-1_0.html). |
| `query` | required | If the type "DCQL" is chosen **MUST** be complying to restrictions of Verification Type: DCQL |

Verification Type: DCQL

A query of type "DCQL" **MUST** comply with [OpenID4VP](https://openid.net/specs/openid-4-verifiable-presentations-1_0.html) and **MUST** contain for each Credential Query a "meta" field with an object containing at least the field "vct_values" with an non empty array.

[DCQL query implementation example](/cookbooks/trust-protocol-2-0-implementation/#verification-type-dcql)

[Verification Query Public Statement implementation example](/cookbooks/trust-protocol-2-0-implementation/#verification-query-public-statement)

### Protected Verification Authorization Trust Statement (pvaTS)

This statement is provided by Verifiers to provide authorization to request protected claims in a presentation from the holder.

| Field Name | JWT Location | Usage is | Claim Value Description | 
|--- |--- |--- |--- |
| `typ` | Header | required | **MUST** be "swiyu-protected-verification-authorization-trust-statement+jwt" | 
| `kid` | Header|  required | This statement **MUST** be issued by an trust statement issuer identified in the [Swiss Profile Trust](../swiss-profile-trust/). | 
| `status` | Payload |  required | **MUST** adhere to the status list revocation entry in a format defined by the [Swiss Profile VC](../swiss-profile-vc/).  A statement **MUST** further be considered invalid when: status cannot be resolved status resolves does not resolve to valid the resolved status list is issued by a different identifier than the statement; Implementation Note: A different key to the one used for the VC from the Issuer's identity is still acceptable. | 
| `sub` | Payload | required | **MUST** be an identifier of the Verifier in a format defined in the [Swiss Profile Anchor](../swiss-profile-anchor/) | 
| `authorized_fields` | Payload | required | **MUST** be a non-empty array of strings that specify the name of a field which is authorized to be verified. | 

A Protected Verification Authorization Trust Statement provides authorization to the Verifier identified in the "sub" claim if the protected field is listed in the "authorized_fields" claim.

[Protected Verification Authorization Trust Statement implementation example](/cookbooks/trust-protocol-2-0-implementation/#protected-verification-authorization-trust-statement)

### Protected Issuance Authorization Trust Statement (piaTS)

This statement is provided by Issuers as proof of state authorization to issue protected VCs .

| Field Name | JWT Location | Usage is | Claim Value Description | 
|--- |--- |--- |--- |
| `typ` | Header | required | **MUST** be "swiyu-protected-issuance-authorization-trust-statement+jwt" |
| `kid` | Header | required | This statement **MUST** be issued by an trust statement issuer identified in the [Swiss Profile Trust](../swiss-profile-trust/).|
| `status` | Payload | required | **MUST** adhere to the status list revocation entry in a format defined by the [Swiss Profile VC](../swiss-profile-vc/).  A statement **MUST** further be considered invalid when: status cannot be resolved status resolves does not resolve to valid the resolved status list is issued by a different identifier than the statement Implementation Note: A different key to the one used for the VC from the Issuer's identity is still acceptable. |
| `sub` | Payload | required | **MUST** be an identifier of the Issuer in a format defined in the [Swiss Profile Anchor](../swiss-profile-anchor/) |
| `can_issue` | Payload | required | **MUST** be a Protected Issuance Authorization Object |

Protected Issuance Authorization Object

Defines the scope and descriptive details of the authorization.

| Field Name | Usage is | Claim Value Description | 
|--- |--- |--- |
| `vct` | required | **MUST** be a String designating the type of the Credential, as defined for claim `vct` in [SD-JWT VC](/specifications/swiss-profile-vc/#sd-jwt-based-verifiable-credentials-sd-jwt-vc) |
| `vct_name` | required | **MUST** be a human readable string defining the name of the credential to be issued. **MUST NOT** contain more than 40 characters. **MAY** be localized. |
| `reason` | optional | **MUST** be a human readable string defining reason of why the subject is permitted to issue this credential. **MUST NOT** contain more than 1000 characters. **MAY** be localized. |

[Protected Issuance Authorization Trust Statement implementation example](/cookbooks/trust-protocol-2-0-implementation/#protected-issuance-authorization-trust-statement)

### Protected Issuance Trust List Statement (piTLS)

Information for actors which VCTs can be issued only by authorized Issuers.

| Field Name | JWT Location | Usage is | Claim Value Description | 
|--- |--- |--- |--- |
| `typ` | Header | required | **MUST** be "swiyu-protected-issuance-trust-list-statement+jwt" |
| `kid` | Header | required | This statement **MUST** be issued by an trust statement issuer identified in the [Swiss Profile Trust](../swiss-profile-trust/). |
| `status` | Payload | required | **MUST** adhere to the status list revocation entry in a format defined by the [Swiss Profile VC](../swiss-profile-vc/).  A statement **MUST** further be considered invalid when: status cannot be resolved status resolves does not resolve to valid the resolved status list is issued by a different identifier than the statement; Implementation Note: A different key to the one used for the VC from the Issuer's identity is still acceptable. |
| `vct_values` | Payload | required | **MUST** be an array of strings that **MUST** be valid type identifiers as defined in [SD-JWT VC](/specifications/swiss-profile-vc/#sd-jwt-based-verifiable-credentials-sd-jwt-vc) |

[Protected Issuance Trust List Statement implementation example](/cookbooks/trust-protocol-2-0-implementation/#protected-issuance-trust-list-statement-pitls)

### Non-Compliance Trust List Statement (ncTLS)

This statement is provided by a trust registry, identified in the [swiss-profile-trust](../swiss-profile-trust/), as a means to warn actors of known bad actors in the ecosystem.

| Field Name | JWT Location | Usage is | Claim Value Description | 
|--- |--- |--- |--- |
| `typ` | Header | required | **MUST** be "swiyu-non-compliance-trust-list-statement+jwt" |
| `kid` | Header | required | This statement **MUST** be issued by an trust statement issuer identified in the [Swiss Profile Trust](../swiss-profile-trust/). |
| `status` | Payload | required | **MUST** adhere to the status list revocation entry in a format defined by the [Swiss Profile VC](../swiss-profile-vc/)  A statement **MUST** further be considered invalid when: status cannot be resolved status resolves does not resolve to valid the resolved status list is issued by a different identifier than the statement; Implementation Note: A different key to the one used for the VC from the Issuer's identity is still acceptable. |
| `non_compliant_actors` | Payload | required | **MUST** be an array of Non-Compliant Actor Objects |

Non-Compliant Actor Object

Defines the scope of the state authorization.

| Field Name | Usage is | Claim Value Description | 
|--- |--- |--- |
| `actor` | required | **MUST** be an identifier of the bad actor in a format defined in the [Swiss Profile Anchor](../swiss-profile-anchor/) |
| `flagged_at` | required | **MUST** be a [RFC 3339] compliant String |
| `reason` | required | **MUST** be a human readable String with a description of why this actor was deemed a bad actor. MAY be localized (Frage) |  

[Non-Compliance Trust List Statement implementation example](/cookbooks/trust-protocol-2-0-implementation/#non-compliance-trust-list-statement)
