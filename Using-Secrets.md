There are times you need to run a test using a secret. Similar to a branch, this can be done using environment variables.

You can set these variables either manually, or in your shell profile: `.zprofile / .profile / etc.`.

They can also be stored easily in your github project's secrets screen.

## IMS User
```bash
export IMS_EMAIL="penny@adobetest.com"

export IMS_PASS="Just4mE!!"

export IMS_NAME="Penny Sue"
```
**Note:** the above is not a real user or password.

Once defined, you can use these values in your test:

```js
page.locator(selectors['@email']).fill(process.env.IMS_EMAIL);
```

It is recommended to write your test in a way that can detect the presence of your variables and not run if they are not present.

