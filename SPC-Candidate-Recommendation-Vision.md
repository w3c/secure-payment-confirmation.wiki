Status: This is a vision for Secure Payment Confirmation (SPC) at Candidate Recommendation. This vision does not (yet) represent any consensus. Questions? <ij@w3.org>.

Note that process requirements to advance to CR are described in [section 6.3.7](https://www.w3.org/2021/Process-20211102/#transition-cr) of the W3C Process Document.

## Requirements

Process: "must show that the specification has met all [Working Group](https://www.w3.org/2021/Process-20211102/#GroupsWG) requirements, or explain why the requirements have changed or been deferred."

TODO: Evaluate SPC against the Working Group's [requirements](https://github.com/w3c/secure-payment-confirmation/blob/main/requirements.md).

## Dependencies

Process: "must document changes to dependencies during the development of the specification." 

The [Working Group Charter](https://www.w3.org/Payments/WG/charter-201912.html#coordination) names groups for coordination. The Working Group has liaised on a regular basis with these: 

* Web Authentication WG
* Web Payment Security IG
* EMVCo (especially their 3-D Secure Working Group)
* Various open banking API organizations: Open Banking UK, Berlin Group, and STET.

The WPWG has not found it necessary to liase with the Web Application Security WG or ISO TC 68.

## Issues

## Wide Review

Process: "must show that the specification has received [wide review](https://www.w3.org/2021/Process-20211102/#dfn-wide-review)."

The specification has been reviewed (at least) by:

* Implementers (Adyen, Stripe, Modirum)
* Horizontal Groups
* Other standards bodies (EMVCo)

In addition, because SPC depends heavily on Web Authentication / FIDO, there have been many discussions about features and interoperability among WPSIG and the Web Authentication WG.

### Horizontal Reviews

#### Accessibility 

* APA [concluded](https://github.com/w3c/a11y-request/issues/14) there was no need to review the specification.
* Subsequently, Ian Jacobs raised an issue ([127](https://github.com/w3c/secure-payment-confirmation/issues/127)) on icon accessibility and sought APA review; they [indicated satisfaction](https://github.com/w3c/secure-payment-confirmation/issues/127#issuecomment-1111067507).

#### Technical Architecture Group

* The TAG conducted a positive review of SPC; see [issue 675](https://github.com/w3ctag/design-reviews/issues/675#issuecomment-1039354818).

#### Privacy

* 

#### Internationalization

#### Security

* [Issue 14](https://github.com/w3c/security-request/issues/14) raised 7 September 2021; no responses so far.

## Implementation Experience

Process: "must document how [adequate implementation experience](https://www.w3.org/2021/Process-20211102/#adequate-implementation) will be demonstrated"

## Test Suite