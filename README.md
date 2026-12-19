# linkmic.github.io

Hosts the public key for a personal Tesla Fleet API app, at
`/.well-known/appspecific/com.tesla.3p.public-key.pem` as Tesla requires.

Only the public half of the key pair is here. The private key never leaves the
Home Assistant server. `.nojekyll` makes GitHub Pages publish the `.well-known`
folder (Jekyll skips folders whose names start with a dot).
