<h1>Creating Groups in Okta </h1>
Manually created three security groups directly within the Okta environment. <br />
<h2>Environments and Technologies Used</h2>
- Okta
<h2>Operating Systems Used </h2>
- Windows 11
<h2>The groups are titled Sales, HR, IT for our Sales, HR, IT departments.</h2>
<p>
<img width="908" height="366" alt="Screenshot 2026-06-25 170829" src="https://github.com/user-attachments/assets/def8a226-abed-464f-892a-59870b316f1a" 
>


---

## Security objective and validation plan

**Okta security group management.** The lab presents an IAM administrative workflow relevant to secure access and identity operations.

### Existing evidence

The original README describes: Manually created three departmental groups. The public rendered README contains 1 image element(s). Preserve original evidence after redaction; this addendum does not claim an additional verified result.

### Enhancement

Add owners, membership and allowed/denied access test.

### Proposed reproduction and validation

1. Obtain approval for an isolated lab and disposable test accounts.
2. Verify membership with a non-admin test user then remove temporary access.
3. Capture pre-change and post-change state and correlate available audit events with the lab test.
4. Test an unapproved or unsupported case and record whether access is denied or routed for review.
5. Remove only temporary lab-created access/resources after approval; document cleanup.

| Control | Expected | Actual |
|---|---|---|
| Authorized test | Approved scope only | Not run |
| Negative test | Unapproved access not granted | Not run |
| Evidence | Relevant change and outcome traceable | Not run |
| Cleanup | Temporary lab access removed | Not run |

Keep screenshots free of personal identifiers, IPs, tenant IDs, phone numbers, credentials, authentication details and system secrets. Use least privilege. Record real outcomes, not illustrative expected results.
