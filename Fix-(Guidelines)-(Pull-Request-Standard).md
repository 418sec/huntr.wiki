For your pull request to meet a high-quality standard, we suggest you follow the guidelines below. Whilst this is not compulsory, following these standards will improve your chances of winning a bounty and helps us get your fix accepted by the package author, sooner. **Quicker rewards, faster security!** 🔒 💵 

## Comments and Description 📝 

- [x] Describe your code change in a high-level description

  📘 Your comments should be readable, understandable and accurate to a wide range of readers

  🔀 Your description should explain the code changes and the reasoning behind them

  📦 Your description should explain which libraries or packages have been utilised or removed to fix the issue

## Code Style and Integration

- [x] Watch out for typos
  
  ⌨️ Your fix should not introduce a breaking change through a mistyped variable or function, e.g. `functin` instead of `function`


- [x] Try to adopt the code style of the repository

  🐫 Camel case, e.g. `userLoginCount`

  🔢 Pascal case, e.g. `UserLoginCount`

  🐍 Snake case, e.g. `user_login_count`

  🥘 Kebab case, e.g. `user-login-count`

- [x] Avoid using logging statements

  📢 Avoid `console.log` / `print` statements where possible - instead try to `throw` an error

- [x] Use [**linting**](https://en.wikipedia.org/wiki/Lint_(software)) tools

  ✨ This will help you capture syntax mistakes and cleanly format your code, e.g. [**ESLint**](https://eslint.org/)

## Proof of Concept (PoC)

- [x] Provide `code` or screenshot examples that demonstrate/reproduce the vulnerability

  🖼️ Your screenshot should show the visual result of a PoC, if relevant

  👩‍💻 Your code should be submitted in [GitHub Flavored Markdown](https://github.github.com/gfm/) _code style_, e.g.

```js
// JavaScript Example - poc.js
const Repo = require('vulnerable_package')
var myRepo = new Repo('.')
myRepo.do('test; touch HACKED; #', function(){console.log('Finished!')})
```

## Proof of Fix (PoF)

- [x] Prove that your fix successfully mitigates the vulnerability

  🔬 Run a PoC or relevant test case against your fix, clearly demonstrating how the vulnerability is handled

- [x] Prove your success with screenshots/examples

  👍 Screenshots or text capture from your CLI help us understand your fix, e.g.

  <img src="https://cliapp.store/images/terminal_screenshot.png" width="60%"></img>

## User Acceptance Testing (UAT)

- [x] Run unit tests provided by the repository

  🧪 If the project does not provide unit tests, run your fix against a relevant test/use case
