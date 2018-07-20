# Application Emails
**Note:** The mail feature of this page is in constant development. As such this page maybe limited, contact @samuelgrant if you have questions or believe this page is missing something.

This application has several core functions that make use of emails. Emails can be sent via an SMTP or API driver. For information on setting up a development testing mail environment [Click Here](https://github.com/samuelgrant/fight4kidz/wiki/_new#testing-email-environment).

Current functions that use emails:
- N/A

The email system can be difficult to produce as global spam filters may flag emails as spam if certain conditions aren't met. For more information view: [https://serverfault.com/a/48439](https://serverfault.com/a/48439). 

## Testing Email Environment
[Mailtrap.io](https://mailtrap.io) is a free service that allows you to send test emails via a variety of ways including API and SMTP drivers. This is the best way to test your emails as it allows you to send emails to real (or fake) email addresses that will never be sent. Instead the emails go to a dashboard on your account, so you can see what they would look like. 

Mailtrap also allows you to view the message in a variety of formats including HTML, raw text and provides a spam check function.

### Setting up Your Environment
* Register an account [here](https://mailtrap.io/signin) - You can use your GitHub account.
* Create an inbox [here](https://mailtrap.io/inboxes).
* Find your [SMTP settings](https://mailtrap.io/inboxes/421728/messages). They should be on the main section of your screen.
* Setup the mail section your .env file so it looks like this:
```
MAIL_DRIVER=smtp
MAIL_HOST="smtp.mailtrap.io"
MAIL_PORT=2525
MAIL_USERNAME=<<YOUR USERNAME HERE>>
MAIL_PASSWORD=<<YOUR PASSWORD HERE>>
MAIL_ENCRYPTION=tls
```
_Use quotes around the username and password._

## Creating an Email

### Model SendMail method
//Todo
### Mailables
//Todo

#### Views
//Todo

#### Raw Text
//Todo

#### Markup
//Todo

---

Unit/Feature Tests: `tests/Feature/MailTest.php`