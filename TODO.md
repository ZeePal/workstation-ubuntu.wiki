* add: https://rtyley.github.io/bfg-repo-cleaner/
* add: https://github.com/trufflesecurity/trufflehog
* add: trufflehog to git pre-commit hook like awslabs/git-secrets
* add: `go install mvdan.cc/sh/v3/cmd/shfmt@latest`
* create: cli to update all non-apt software (include easy opt-in update scripts)
* replace: install method for `bat` from cargo to apt  # Ubuntu 22.04 & symlink from bat to batcat
* look into: https://github.com/eth-p/bat-extras#scripts
* update: `delta` with new install method, https://dandavison.github.io/delta/installation.html
* look into: https://www.nerdfonts.com, for `starship` pre-reqs
* replace: "default" terraform install with apt: https://www.terraform.io/downloads
* update: `tfget` to use apt: `apt download "terraform=$VERSION" && ar p "terraform_${VERSION}_amd64.deb" data.tar.gz |tar xvzf - ./usr/bin/terraform --strip-components 3`
* add: `alias table="column -t"`
* add: `--follow` to `~/.ripgreprc`
* add: `export LESS=-i`
* update: bat theme to `TwoDark` (`~/.config/bat/config`)
* look into: https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager-working-with-install-plugin.html#install-plugin-verify
* add: "alias" `function jat() { jq . "${1:?}" |bat -l json; }`
* add: `howdoi` from pip
  * `alias h="howdoi -c"`
  * `alias hm="h -n5"`
  * `alias hs="h --save"`
  * `alias hv="h --view"`
  * `alias hr="h --remove"`
* start a regex library at `~/regex/*`
  * have `.*` as verbose and "compile" to non-hidden/. with https://stackoverflow.com/a/35641837 & jinja2
* look into: https://github.com/awslabs/awscli-aliases