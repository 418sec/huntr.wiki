For Pull Requests to meet a high-quality standard, follow these best practices:

## Description
- Describe code changed in a high-level summary
  - comment should be readable, understandable and accurate to a large public
  - description should introduce code changed
  - description should introduce the engineering you've used to fix the issue
---
## Code style
- Check for typos
  - use a linter and handle errors
- Adopt the code style of the repository owner:
  - camelCase (userLoginCount)
  - PascalCase (UserLoginCount)
  - snake_case (user_login_count)
  - kebab-case (user-login-count)
---
## Unit testing and Proof of Fix
- Run unit testing if it provides
  - If the project doesn't provide unit tests, run the application with a normal use case
- Prove that the fix successfully mitigate the security issue
  - Run the software with the proof of vulnerability
- Prove everything with a image or text capture
  - confirm testing and mitigation with screenshots or text
  - Take screenshot or copy/paste command-line interface
- Avoid using console.log and prefer to throw an error
