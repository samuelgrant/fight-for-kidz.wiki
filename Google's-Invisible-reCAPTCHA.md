# Google's Invisible reCAPTCHA
This application makes use of the Google [Invisible reCaptcha](https://www.google.com/recaptcha/admin#list) service to help protect the site from being spammed.

Current functions that use Google's Invisible reCAPTCHA:
- Register
- Subscribe
- Apply

### Setting up the reCAPTCHA
___[Offical Documentation](https://developers.google.com/recaptcha/docs/invisible) | [albertcht/invisible-recaptcha - docs](https://github.com/albertcht/invisible-recaptcha)___
- Login to [https://www.google.com/recaptcha/admin#list](https://www.google.com/recaptcha/admin#list) with your google account. 
- Create a new reCAPTCHA service using the websites URL. This service must use the **Invisible** CAPTCHA.
- Setup the reCAPTCHA section of your .env file so it looks like this:
```
INVISIBLE_RECAPTCHA_SITEKEY={SITE FROM GOOGLE}
INVISIBLE_RECAPTCHA_SECRETKEY={SECRETKEY FROM GOOGLE}
INVISIBLE_RECAPTCHA_DEBUG=true
```

### Usage
To render the reCAPTCHA use `{!! app('captcha')->render(); !!}`.

In the @store method _or equivelent_ use the following validation rule `'g-recaptcha-response' => 'required|captcha'`.
Full example:

```
$validate = Validator::make(Input::all(), [
      'g-recaptcha-response' => 'required|captcha'
]);
```