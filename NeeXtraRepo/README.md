# NeeXtra Repo

NeeXtra Repo hosts community packages for Termux. The package index is in
`Packages`, with installable `.deb` files under `pool/`.

The repository landing page is `index.html` and uses TuiCss. To rebuild its
local stylesheet and assets:

```sh
npm install
npm run build
```

In Termux, install the repository with:

```sh
pkg install wget -y
wget -O install_neextra.sh https://superchavo.is-a.dev/NeeXtraRepo/install_neextra.sh
bash install_neextra.sh
```
