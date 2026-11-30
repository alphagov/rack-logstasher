# 3.0.1

* Update dependencies

# 3.0.0

* **BREAKING** Drop support for Ruby 3.1 and 3.2
* Bump Ruby to 4.0.10

# 2.2.5

* Update dependencies

# 2.2.4

* Name GitHub Actions for [govuk-dependabot-merger](https://github.com/alphagov/govuk-dependabot-merger) to automerge

# 2.2.3 
* Set dependency cooldowns for Dependabot

# 2.2.2

* Configure CI workflow to handle concurrent releases ([#75](https://github.com/alphagov/rack-logstasher/pull/75))

# 2.2.1

* Ratchet version number for Action Linting change

# 2.2.0

* Drop support for Ruby 3.0

# 2.1.0

* Drop support for Ruby 2.7.

# 2.0.0

- Add support for Rack 3
- **BREAKING** Only allows lower case header keys due to [underlying Rack spec change at 3.0.0beta1](https://github.com/rack/rack/blob/main/CHANGELOG.md#300beta1---2022-08-08).

# 1.1.0

- Require Ruby 2.7 and greater

# 1.0.2

- Fix logging error where Rack uses the system monotonic clock.

# 1.0.1

- *Changes logging format* to drop the "@fields" prefix and rename "@tags" to "tags".
- Updates development dependencies

# 1.0.0

- Add support for Rack 2 (thanks @anicholson https://github.com/alphagov/rack-logstasher/issues/5)
- Drop support for Rack < 2
