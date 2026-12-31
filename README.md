# slipmesh.github.io

The site of [slipmesh](https://github.com/slipmesh), <https://slipmesh.net>, built with [Hugo](https://gohugo.io).
Pages are in `content/`, the one template is `layouts/all.html`. The
[SvarogLab site](https://github.com/SvarogLab/svaroglab.github.io) uses the same template, styles and workflow: change
them in both repositories. What differs between the sites is in `hugo.toml` and `content/`.

## Preview

```bash
podman run --rm --userns=keep-id -p 1313:1313 -v "$PWD:/project" ghcr.io/gohugoio/hugo:v0.173.1 server --bind 0.0.0.0
```

The site is then at <http://localhost:1313>.

## Publishing

A push to `main` builds the site and publishes it to GitHub Pages. In the repository's settings, the source of
Pages has to be GitHub Actions and the custom domain `slipmesh.net`.

## License

MIT or Apache-2.0, at your option: [LICENSE-MIT](LICENSE-MIT), [LICENSE-APACHE](LICENSE-APACHE).
