# Contributing to Compañía San Miguel Website

Thank you for contributing to the Compañía San Miguel website project! This document provides guidelines for development.

## 📋 Code of Conduct

- Be respectful and professional
- Provide clear commit messages
- Test your changes before submitting
- Follow mobile-first design principles

## 🚀 Getting Started

1. **Clone the repository**
   ```bash
   git clone https://github.com/jonralonso-dev/ciasanmiguel.git
   cd ciasanmiguel
   ```

2. **Create a feature branch**
   ```bash
   git checkout -b feature/your-feature-name
   ```

3. **Make your changes**
   - Follow the mobile-first design approach
   - Update documentation if needed
   - Test thoroughly

4. **Commit with clear messages**
   ```bash
   git commit -m "feature: Add new feature description"
   ```

5. **Push to your branch**
   ```bash
   git push origin feature/your-feature-name
   ```

6. **Create a Pull Request**
   - Describe what changes you made
   - Explain why the changes are needed
   - Reference any related issues

## 🎨 Design Principles

All contributions must follow these principles:

- **Mobile-First**: Design for mobile first, then enhance for larger screens
- **Responsive**: Test on multiple device sizes (320px - 1920px)
- **Accessible**: Follow WCAG 2.1 guidelines
- **Performance**: Optimize images and code
- **Touch-Friendly**: Minimum 48px × 48px for interactive elements

## 📝 Commit Message Format

```
<type>: <subject>

<body>

<footer>
```

### Type
- `feature`: New feature
- `fix`: Bug fix
- `docs`: Documentation
- `style`: CSS/styling changes
- `refactor`: Code refactoring
- `performance`: Performance improvements
- `test`: Adding/updating tests

### Subject
- Use imperative mood ("add" not "added")
- Don't capitalize first letter
- No period (.) at the end
- Maximum 50 characters

### Example
```
feature: Add responsive navigation menu

- Implement hamburger menu for mobile
- Add touch-friendly button sizing (48px minimum)
- Ensure accessibility with ARIA labels

Closes #123
```

## 🧪 Testing Checklist

Before submitting a PR, ensure:

- [ ] Tested on mobile device (320px)
- [ ] Tested on tablet (768px)
- [ ] Tested on desktop (1024px+)
- [ ] All buttons are 48px × 48px minimum
- [ ] All images are responsive
- [ ] No horizontal scroll on mobile
- [ ] Navigation works correctly
- [ ] Forms are touch-optimized
- [ ] Accessibility standards met
- [ ] Performance is acceptable

## 📱 Testing Tools

- **Chrome DevTools** - Press F12, toggle device toolbar
- **Lighthouse** - DevTools → Lighthouse for performance audit
- **Mobile Device** - Test on real phones/tablets
- **Wave** - Browser extension for accessibility testing

## 📚 Documentation

When adding new features, please update:
- README.md - If major feature
- Relevant documentation files in `/documentation`
- Code comments - For complex logic

## 🐛 Reporting Issues

When reporting bugs, include:
- Device and screen size
- Browser used
- Steps to reproduce
- Expected behavior
- Actual behavior
- Screenshots/videos if applicable

## ❓ Questions?

- Check existing issues and documentation
- Ask in PR comments
- Create a new issue with your question

---

**Thank you for contributing! 🎉**
