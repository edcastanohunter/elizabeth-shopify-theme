# :wave: Say hi to Elizabeth :wave:

[![Generic badge](https://img.shields.io/badge/course%20available%3F-yes-green.svg)](https://shields.io/)

This project is created and intended to be used for the [Shopify Theme Development – Online Store 2.0 + TailwindCSS course](https://weeklyhow.com/courses/)

[Get the course!](https://weeklyhow.com/) | [Lessons covered](#lessons-covered) |
[How to use](#how-to-use) | [Not a student?](#not-a-student)

## Lessons covered

| Status             | Lectures                     |
| ------------------ | ---------------------------- |
| :heavy_check_mark: | Installing Development Tools |
| :heavy_check_mark: | Navigational Bar             |
| :heavy_check_mark: | 404 Page                     |
| :heavy_check_mark: | Article Page                 |
| :heavy_check_mark: | Blog Page                    |
| :heavy_check_mark: | Cart Page                    |
| :heavy_check_mark: | Product Collection Page      |
| :heavy_check_mark: | Collections Page             |
| :heavy_check_mark: | Homepage (Index)             |
| :heavy_check_mark: | Pages (About & Contact)      |
| :heavy_check_mark: | Advanced Product Page        |
| :heavy_check_mark: | Search Page                  |
| :hourglass:        | More lessons coming          |

## How to use

To use this repository for making Shopify themes, use the following command of Shopify CLI.

```sh
shopify theme init [ NAME OF YOUR THEME ] --clone-url https://github.com/polidario/Elizabeth_Clean
```

If you don't have Shopify CLI installed to your computer, navigate to the [installation page of Shopify CLI](https://shopify.dev/themes/tools/cli/installation).

## Not a student

If you're not a student, you can still use this repository to start a new Shopify theme project. However, any issues that you will encounter throughout your development will not be supported as the instructor will only answer questions through the course's QnA page.

# Shopify CLI

```bash

# login into dev space
shopify theme dev --store ed-development-online-store --port 9293

```

## Installing Tailwind CSS

```bash
npm install tailwindcss @tailwindcss/cli

# 2. @import "tailwindcss"; in the css filw


npx @tailwindcss/cli -i ./src/tailwind.css -o ./assets/application.css --watch

npx @tailwindcss/cli -i ./src/tailwind.css -o ./assets/application.css
```

## SEO (Search Engine Optimization)

- Effective SEO in shopify themes
- https://schema.org/BlogPosting
- https://search.google.com/test/rich-results

### Microdata vs JSON Structured Schema

- The difference is the way you implement them to a page
- Microdata
  - Appply the attributes *itemscope* *itemtype* and *itemprop*
- JSON Structured Schema
  - use an script tag to descrbe your page
  ```html
  <script type="application/Id+json">
    {
      "@contexts": "http://chema.org",
      "@type"
    }
  </script>
  ```
- Can be used at the same time