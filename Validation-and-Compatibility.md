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
* blockchain-certificates v1.3.0
  - expects pdf metadata with keys:
    - `version` (pdf metadata version, currently 1)
    - `issuer` (json object with name and identity)
      - address (bitcoin address is effectively the identity)
      - verification (array with different types of verifications - TODO)
      - example:
        ```json
           {
             "name": "University of Nicosia", 	
             "identity": { 
               "address": "1ffffaaaaa...", 
               "verification": [ { "dns": { "url": "http://example.com" } } ]  
             }
           }
        ```
    - `metadata` (json containing all custom client metadata)
      - for each metadata entry we have:  
        - label (what is displayed)
        - value (the value of the entry)
        - order (where it is displayed)
        - hide (whether to show in the validator)
      - example:
        ```json
           {
             "degree": {
                         "label": "Degree",
                         "order": 2,
                         "value": "Computer Science",
                         "hide": false
                       },
                       ...,
             "graduation_date": {
                                  "label": "Date of graduation",
                                  "order": 7,
                                  "value": "27/11/74",
                                  "hide": false
                                }
           }
        ```
    - `chainpoint_proof` (json as per chainpoint.org v2)
        
