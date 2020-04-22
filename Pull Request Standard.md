For pull requests to meet a high-quality standard, we suggest you follow the best practice provided below. If you're willing to improve this page, follow our [call for contributions](https://github.com/418sec/huntr/wiki/Contribute-to-the-huntr-wiki).

## Comment and description

- [ ] Describe code changed in a high-level abstract
  -comment should be readable, understandable and accurate to a large public
  -description should introduce code changed
  - description should introduce the engineering you've used to fix the issue

## Code style and integration

- [ ] Check for typos
  - [ ] use a linter and handle errors
- [ ] Adopt the code style of the repository owner:
  - camelCase (userLoginCount)
  - PascalCase (UserLoginCount)
  - snake_case (user_login_count)
  - kebab-case (user-login-count)
- [ ] Avoid logging on standard ouput
  - avoid console.log and prefer to throw an error

## Proof of Fix (PoF), testing and reliability

- [ ] Run unit test if it provides within the project
  - If the project doesn't provide unit tests, run the application with a normal use case
- [ ] Prove that the fix successfully mitigate the security issue
  - Run the software with a proof of vulnerability
- [ ] Prove everything with materials
  - confirm test and mitigation with a screenshot or text capture from CLI
