# Asah Social for Asah Cloud

The Asah Social website, packed for the Asah Cloud server. `npm run cloud:setup` in asah-stage makes
`asah-social-<fingerprint>.tar.br`; the server downloads it from here while it sets itself up, and checks
its fingerprint. Keep older files until every server has been rebuilt with a newer setup file.
