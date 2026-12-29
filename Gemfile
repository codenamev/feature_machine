source "https://rubygems.org"

# The engine's own bundle, for running its suite against test/dummy. The host
# never reads this file; it loads the gem by path from its own Gemfile.
gemspec

gem "pg"
gem "minitest"

# Ruby bundles a psych with known advisories. rdoc 8 no longer depends on psych,
# so without this line the bundled copy loads and bundler-audit can't see it.
gem "psych", ">= 5.5.4", require: false

# Checks Gemfile.lock for known vulnerabilities; CI runs it.
gem "bundler-audit", require: false
