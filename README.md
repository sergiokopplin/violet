# Emma Abraham — Personal Portfolio

A personal portfolio website built with Jekyll, hosted on GitHub Pages.

🔗 **Live site**: [emmaabraham04.github.io](https://emmaabraham04.github.io/)

---

## About

This site showcases my experience, campus involvement, projects, and skills as a Computer Science student at Clemson University with minors in Cybersecurity and Artificial Intelligence.

---

## Built With

- [Jekyll](https://jekyllrb.com/) — static site generator
- [Sass](http://sass-lang.com/) — CSS preprocessing
- [GitHub Pages](https://pages.github.com/) — hosting

---

## Local Development

1. Install [Jekyll](http://jekyllrb.com), [NodeJS](https://nodejs.org/), and [Bundler](http://bundler.io/)
2. Clone the repo
3. Run `bundle install`
4. Run `bundle exec jekyll serve --config _config.yml,_config_dev.yml`
5. Open `http://localhost:4000` in your browser

---

## Project Structure

```
├── _layouts/        # HTML layout templates
├── _includes/       # Reusable HTML partials (favicon, styles)
├── _sass/           # Sass stylesheets
│   ├── variables.sass
│   ├── home.sass
│   ├── header.sass
│   └── section.sass
├── assets/          # Images and other static files
├── _config.yml      # Site configuration
└── index.md         # Main page content
```

---

## Customization

Edit `_config.yml` to update your name, bio, and site URL:

```yaml
title: "Your Name"
description: "Your Title"
url: https://yourusername.github.io/
```

Edit `index.md` to update your content — experience, projects, skills, and links.

---

## License

[MIT](http://kopplin.mit-license.org/)