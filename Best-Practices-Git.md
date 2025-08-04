# Git & GitHub Best Practices Guide

## Commit Messages

### Structure
```
<type>(<scope>): <subject>

<body>

<footer>
```

### Commit Types
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation changes
- `style`: Changes that don't affect code (formatting, etc.)
- `refactor`: Code change that neither fixes a bug nor adds a feature
- `perf`: Performance improvements
- `test`: Adding or modifying tests
- `chore`: Changes to build process or auxiliary tools

### Best Practices for Commits
1. Keep commits atomic (one logical change per commit)
2. Write clear, concise commit messages
3. Use present tense ("Add feature" not "Added feature")
4. First line should be 50 characters or less
5. Capitalize the subject line
6. Don't end the subject line with a period
7. Use the body to explain what and why vs. how

Example:
```
feat(auth): Add OAuth2 authentication

Implement OAuth2 authentication using GitHub provider.
- Add authentication middleware
- Create user session management
- Handle token refresh

Closes #123
```

## Pull Requests (PRs)

### PR Title Format
- Follow the same convention as commit messages
- Be descriptive and concise
- Include issue reference if applicable

### PR Description Template
```markdown
## Description
[Describe the changes made and why they're needed]

## Type of Change
- [ ] Bug fix
- [ ] New feature
- [ ] Breaking change
- [ ] Documentation update

## How Has This Been Tested?
[Describe the testing process]

## Checklist
- [ ] My code follows the project's style guidelines
- [ ] I have performed a self-review
- [ ] I have commented my code, particularly in hard-to-understand areas
- [ ] I have updated the documentation
- [ ] My changes generate no new warnings
- [ ] I have added tests that prove my fix/feature works
```

### PR Best Practices
1. Keep PRs small and focused
2. Write clear descriptions
3. Include relevant tests
4. Link related issues
5. Use draft PRs for work in progress
6. Add screenshots/GIFs for UI changes
7. Respond promptly to review comments
8. Squash commits before merging if needed

## Issues

### Issue Types
1. Bug Reports
2. Feature Requests
3. Documentation Updates
4. Questions/Support

### Bug Report Template
```markdown
## Bug Description
[Clear and concise description of the bug]

## Steps to Reproduce
1. [First Step]
2. [Second Step]
3. [and so on...]

## Expected Behavior
[What you expected to happen]

## Actual Behavior
[What actually happened]

## Environment
- OS: [e.g., Windows 10]
- Browser: [e.g., Chrome 91]
- Version: [e.g., v1.2.3]
```

### Feature Request Template
```markdown
## Feature Description
[Clear and concise description of the feature]

## Problem It Solves
[Describe the problem this feature would solve]

## Proposed Solution
[Describe your proposed solution]

## Alternative Solutions
[Describe any alternative solutions you've considered]
```

### Issue Best Practices
1. Search for existing issues before creating new ones
2. Use clear, descriptive titles
3. Include all relevant information
4. Add appropriate labels
5. Follow up with additional information when requested
6. Close resolved issues
7. Use issue templates when available

## General Tips
1. Always pull before starting new work
2. Keep branches up to date with main
3. Delete branches after merging
4. Use meaningful branch names (e.g., `feature/auth-system`, `fix/login-error`)
5. Write documentation as you go
6. Follow the project's coding style guide
7. Review your own code before requesting reviews

## Additional Resources
- [Conventional Commits](https://www.conventionalcommits.org/)
- [GitHub Flow](https://guides.github.com/introduction/flow/)
- [Writing good commit messages](https://chris.beams.io/posts/git-commit/)
- [GitHub's PR best practices](https://github.blog/2015-01-21-how-to-write-the-perfect-pull-request/)

