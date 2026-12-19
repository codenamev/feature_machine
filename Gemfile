source "https://rubygems.org"

# The engine's own bundle, for running its suite against test/dummy. The host
# never reads this file; it loads the gem by path from its own Gemfile.
gemspec

gem "pg"
gem "minitest"

# Checks Gemfile.lock for known vulnerabilities; CI runs it.
gem "bundler-audit", require: false
