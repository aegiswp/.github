# Aegis

**Aegis is a WordPress framework**: a block theme and design system, a core plugin, and add-ons that build on both. It is made for creative projects, blogs, publications, documentation and shops.

![AegisWP](https://github.com/user-attachments/assets/4a923c3a-fada-4400-9345-bffe949d31f1)

[![Aegis Theme](https://img.shields.io/badge/aegis-theme-green)](https://github.com/aegiswp/aegis)
[![Aegis Dash](https://img.shields.io/badge/aegis-dash-black)](https://github.com/aegiswp/aegis-dash)
[![Five for the Future](https://img.shields.io/badge/wordpress-five_for_the_future-blue)](https://wordpress.org/five-for-the-future/pledge/atmostfear-entertainment/)

## The framework

| Part | What it does | Needs |
|------|--------------|-------|
| [**Aegis**](https://github.com/aegiswp/aegis) (theme) | Block theme and theme.json design system | WordPress |
| [**Aegis Dash**](https://github.com/aegiswp/aegis-dash) | Dashboard, blocks, conditional logic, code snippets and integrations | The Aegis theme |
| **Add-ons** | Features for specific jobs, below | The Aegis theme and Aegis Dash |

### Add-ons

| Add-on | What it does |
|--------|--------------|
| [**Aegis Pro**](https://www.atmostfear-entertainment.com/docs/aegis/plugins/pro/) | Licence that unlocks the Pro features across the framework |
| [**Aegis Ads**](https://github.com/aegiswp/aegis-ads) | Ads, ad networks, placements, ads.txt and Insights |
| **Aegis Press** | Publishing tools, such as sponsorship disclosure and an editorial calendar |
| [**Aegis Docs**](https://github.com/aegiswp/aegis-docs) | Documentation builder, Doc Sets and docs blocks |
| **Aegis Forms** | Block forms, entries and email notifications |
| **Aegis Audio** | Enhances the core Audio block: library and podcasts |
| **Aegis Video** | Enhances the core Video block: player and schema |

Add-ons without a link are not yet available publicly.

**Requirements:** WordPress 7.0+ and PHP 8.1+ (Aegis Press needs PHP 8.2+).

## The theme

Aegis is a block theme built with the future of WordPress in mind. It leverages WordPress’s [**Full Site Editing**](https://wordpress.org/documentation/article/site-editor/) features to give users granular control over their website's appearance without writing a single line of code. With a theme.json design system and the flexibility to create custom layouts, Aegis is designed to be accessible, fast, and easy to extend.

Some key features include:
- **Full Site Editing**: Complete control over templates, template parts and Global Styles.
- **232 Block Patterns**: Ready-made sections and full pages (headers, footers, heroes, blogs, portfolios, pricing, testimonials and more) in 28 categories.
- **60 Style Variations**: Tailwind-aligned color palettes with dark mode support.
- **Fluid Design System**: Fluid typography, spacing, shadow and gradient presets, all driven by theme.json.
- **Custom Blocks**: Countdown, Slider, Toggle and Related Posts, plus enhanced core blocks. Map and Modal blocks come with the Aegis Dash plugin.
- **Accessibility Ready**: Built toward WCAG 2.2 AA, with landmarks, skip links, visible focus styles, reduced-motion support and keyboard-friendly blocks.
- **Performance First**: Vanilla JavaScript and conditionally loaded CSS, so assets load only when a page needs them.
- **Plugin Integrations**: Styling for WooCommerce, Fluent Forms, Gravity Forms, LearnDash, Easy Digital Downloads and more.

Find the latest version and release notes on the [Releases](https://github.com/aegiswp/aegis/releases) page.

## How to install

Install the theme first, then Aegis Dash, then any add-ons.

1. Download the latest zip from the [Releases](https://github.com/aegiswp/aegis/releases) page, or clone the repository:
   ```bash
   git clone https://github.com/aegiswp/aegis.git
   ```

2. If you cloned the repository, install the PHP dependencies from the theme directory. The theme will not load without the `vendor/` folder:
   ```bash
   composer install --no-dev
   ```

3. Place the theme in your WordPress themes directory:
   ```
   wp-content/themes/aegis
   ```

4. Activate Aegis from **Appearance → Themes** in your WordPress dashboard.
5. Install Aegis Dash from its [Releases](https://github.com/aegiswp/aegis-dash/releases) page under **Plugins → Add New → Upload Plugin**, and activate it.

## Documentation

- [Theme](https://www.atmostfear-entertainment.com/docs/aegis/themes/theme/)
- [Aegis Dash](https://www.atmostfear-entertainment.com/docs/aegis/plugins/dash/)
- [Aegis Pro](https://www.atmostfear-entertainment.com/docs/aegis/plugins/pro/)
- [Aegis Ads](https://www.atmostfear-entertainment.com/docs/aegis/plugins/ads/)

## Support

- Community: [Aegis on Facebook](https://www.facebook.com/groups/aegiswp)
- Pro licence holders: [support tickets](https://www.atmostfear-entertainment.com/account/support-tickets/)
- Donate: [paypal.me/aedonation](https://paypal.me/aedonation)

## Contributing

We welcome contributions from developers, designers, testers and the wider WordPress community. Please read the [Contributing guide](https://github.com/aegiswp/aegis/blob/main/CONTRIBUTING.md) and the [Code of Conduct](https://github.com/aegiswp/aegis/blob/main/CODE_OF_CONDUCT.md) first. To contribute code (to the theme here; each plugin repository works the same way):

1. Fork the [aegis](https://github.com/aegiswp/aegis) repository.
2. Create a branch for your feature or fix:
   ```bash
   git checkout -b feature-name
   ```
3. Commit your changes:
   ```bash
   git commit -m "Add new feature"
   ```
4. Push the branch:
   ```bash
   git push origin feature-name
   ```
5. Open a [pull request](https://github.com/aegiswp/aegis/pulls), preferably linked to an existing [issue](https://github.com/aegiswp/aegis/issues). We will review it as soon as possible.

## About Atmostfear Entertainment

**Atmostfear Entertainment** is the company behind Aegis. Founded in the Azores, Portugal, Atmostfear Entertainment has grown into a multinational, pioneering the intersection of **gothic horror, extreme metal, and alternative culture** in academic publications and digital media.

We are proud contributors to the [**Five for the Future**](https://wordpress.org/five-for-the-future/) initiative, actively supporting the development and sustainability of the WordPress project. [Learn more about our pledge](https://wordpress.org/five-for-the-future/pledge/atmostfear-entertainment/).

Aegis is one of our open-source projects aimed at empowering developers and content creators who share our passion for exploring creativity through an alternative lens. We believe in fostering an inclusive and collaborative environment where the community can grow and contribute.

Explore our website: [Atmostfear Entertainment](https://www.atmostfear-entertainment.com/)

## License

Aegis is open source. See the LICENSE file in each repository for its terms.
