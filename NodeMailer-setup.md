We use nodemailer with gmail as of now for simplicity - refer to work in https://github.com/UoaWDCC/uasc-web/pull/513

Required env:

```ts
      /**
       * The email from which NodeMailer emails should be sent from
       *
       * You will need to have access to this account to obtain the password
       */
      NODE_MAILER_EMAIL: string
      /**
       * The **App Password** for the gmail account specified by `NODE_MAILER_EMAIL`.
       *
       * Refer to https://knowledge.workspace.google.com/kb/how-to-create-app-passwords-000009237
       */
      NODE_MAILER_PASSWORD: string
```