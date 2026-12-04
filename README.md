# robert-wienroeder.de

Static site, no build step. Open index.html or serve the folder.

- index.html: the page (English default, German via the button)
- impressum.html: Impressum und Datenschutz
- samples/: piano samples (Salamander Grand Piano by Alexander Holm, CC BY 3.0)
- img/: photos
- fonts/: Archivo (SIL Open Font License), self-hosted

## GitHub Pages

1. Put these files in the root of a public repo and push.
2. Repo Settings > Pages > Deploy from branch > main, / (root).
3. Once DNS is set: Settings > Pages > Custom domain: www.robert-wienroeder.de, then tick "Enforce HTTPS".

## DNS (at the domain provider)

Remove the existing redirect to robert-wienroeder.jimdosite.com first. Leave MX records untouched.

    www   CNAME   row56.github.io.
    @     A       185.199.108.153
    @     A       185.199.109.153
    @     A       185.199.110.153
    @     A       185.199.111.153
