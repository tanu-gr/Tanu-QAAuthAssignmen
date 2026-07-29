| 1. Name Length             |                                     |                                |                                                   |
| -------------------------- | ----------------------------------- | ------------------------------ | ------------------------------------------------  |
| TC_ID                      | Input Length                        | Example                        | Expected Result                                   |
| TC_01                      | 4 characters                        | "Tanu"                         | Fail – below minimum, 400 Bad Request             |
| TC_02                      | 5 characters                        | "Tanu1"                        | Pass – minimum boundary accepted                  |
| TC_03                      | 24 characters                       | "Tanugrashwinikumaridevi123"   | Pass – maximum boundary accepted                  |
| TC_04                      | 25 characters                       | "Tanugrashwinikumaridevi12389" | Fail – above boundary accepted                    |
| 2. Password Length         |                                     |                                |                                                   |
| TC_ID                      | Input Length                        | Example                        | Expected Result                                   |
| TC_05                      | 11 characters                       | "Pass1234567"                  | Fail – below minimum,  400 Bad Request            |
| TC_06                      | 12 characters                       | "Pass12345678"                 | Pass – minimum boundary                           |
| 3. Email Edge Cases        |                                     |                                |                                                   |
| TC_ID                      | Input Length                        | Example                        | Expected Result                                   |
| TC_07                      | Uppercase email                     | Uset@Test.COM                  | Accepted, normalized/stored as lowercase          |
| TC_08                      | Email with leading/ trailing spaces | user@test.com                  | Trimmed and valiodated, or rejected consistently  |
| TC_09                      | Email with internal spaces          | "us er@test.com"               | Fail – invalid format, 400 Bad Request            |
| TC_10                      | Very long email (>254 chars)        | "a…...a@test.com" (255 chars)  | Fail – exceeds max length, 400 Bad Request        |
| TC_11                      | Missing "@" symbol                  | "usertest.com"                 | Fail – invalid format                             |
| TC_12                      | Missing domain                      | "user@"                        | Fail – invalid format                             |
| 4. Rate Limiting Threshold |                                     |                                |                                                   |
| TC_ID                      | Attempt Number                      | Expected Result                |                                                   |
| TC_13                      | 1st – 10th attempt                  | Expected Result                |                                                   |
| TC_14                      | 10th attempt (exact limit)          | Pass – still processed         |                                                   |
| TC_15                      | 11th attempt (exceeds limit)        | Fail – 429 Too many Requests   |                                                   |
