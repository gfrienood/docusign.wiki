Welcome to the docusign wiki!

1.Envelope

2.Recipient

3.Document

4.Template

5.OAuth 2.0
  Authorization Code
  JWT Grant
  Access Token
  Refresh Token

6.DocuSign API

7.Connect

8.Integration

  DocuSign ↔ Salesforce
  DocuSign ↔ SharePoint
  Customer Application ↔ DocuSign API

9.Architecture

                    ┌──────────────┐
                    │   End User   │
                    └──────┬───────┘
                           │
                           ▼
                    ┌──────────────┐
                    │   DocuSign   │
                    │   Envelope   │
                    └──────┬───────┘
                           │
              ┌────────────┼────────────┐
              ▼            ▼            ▼
          Document      Recipient     Template
              │
              ▼
         Signature Flow
              │
              ▼
        Envelope Status
              │
              ▼
         ┌──────────┐
         │  Connect │
         └────┬─────┘
              │
      ┌───────┼────────┐
      ▼       ▼        ▼
 Salesforce  SharePoint  Customer API



