The validation functionality has been augmented with new versions:

* blockchain-certificates v0.9.0
  - validates self-contained certificates with old pdf metadata structure
  - expects pdf metadata with keys: issuer, issuer_address and chainpoint_proof
* blockchain-certificates v0.10.0
  - validates self-contained certificates with new pdf metadata structure
  - expects pdf metadata with keys: metadata_object and chainpoint_proof
    - metadata_object is JSON that requires keys: issuer and issuer_address
* blockchain-certificates v1.0.0
  - validates self-contained certificates with CRED meta-protocol support
  - operations support (with hex code) are: op_issue, op_revoke_batch and op_revoke_creds
* blockchain-certificates v1.2.0
  - new CRED operation supported: op_issue_abs_expiry


