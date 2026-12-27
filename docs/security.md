# Security Considerations

- **Data minimisation:** the intake form asks only for information the
  practice needs to start work, with the purpose stated on the form.
- **Access control:** CRM and document access is role-based; questionnaire
  answers may contain sensitive personal context.
- **Credentials:** API keys and webhook secrets live in a secrets manager
  or environment variables, never in this repository or in screenshots.
- **Placeholders only:** documentation uses example values such as
  `client@example.com`. Real client names, addresses and answers are
  never committed.
- **Retention:** signed agreements and questionnaires have a defined
  retention period; working copies are deleted when no longer needed.
- **Consent:** welcome and reminder emails relate to the service the
  client signed up for; marketing emails remain a separate opt-in.
