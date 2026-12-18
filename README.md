# terraform-cloudflare-lz-zerotrust

The Zero Trust organisation, identity providers, service tokens, Access groups, policies and applications.

A module of the [Cloudflare Landing Zone](https://github.com/CloudflareLandingZone/cflz-management), where the `zerotrust` layer calls it. It knows nothing about accounts, layers or customers: it takes real Cloudflare IDs and validated inputs, and manages one resource group. To manage many, call it with `for_each`.

## Usage

```hcl
module "zerotrust" {
  source  = "CloudflareLandingZone/lz-zerotrust/cloudflare"
  version = "~> 1.0"

  account_id = "0123456789abcdef0123456789abcdef"

  organization = {
    team_name        = "example"
    session_duration = "24h"
    is_ui_read_only  = true
  }

  # One-time PIN needs no client secret, so the fixture stays free of credentials.
  identity_providers = [
    {
      name = "Email PIN"
      type = "onetimepin"
    },
  ]

  service_tokens = [
    {
      name     = "CI deploy"
      duration = "8760h"
    },
  ]

  # Every cross-reference below is by name, so the name-to-ID resolution and
  # its unknown-reference preconditions are exercised within a single plan.
  access_groups = [
    {
      name = "Staff"
      include = {
        email_domains = ["example.com"]
      }
    },
  ]

  access_policies = [
    {
      name     = "Staff via email PIN"
      decision = "allow"
      include = {
        group_names = ["Staff"]
      }
      require = {
        login_method_names = ["Email PIN"]
      }
    },
    {
      name     = "CI service token"
      decision = "non_identity"
      include = {
        service_token_names = ["CI deploy"]
      }
    },
  ]

  access_applications = [
    {
      name         = "Internal dashboard"
      domain       = "dashboard.example.com"
      policy_names = ["Staff via email PIN", "CI service token"]
    },
  ]
}
```

The values are placeholders, taken from [examples/basic](examples/basic/main.tf). Every input is documented in its description in [variables.tf](variables.tf), which the Registry shows under Inputs. The module declares no provider block: configure `provider "cloudflare" {}` in the calling root module.

## Requirements

| Name | Version |
|---|---|
| terraform | `>= 1.12.0` |
| cloudflare/cloudflare | `~> 5.7` |

## Examples

- [basic](examples/basic) - planned offline by this repository's CI on every push

## Versioning

Releases are SemVer tags. A major version makes existing input invalid, removes an output, or changes resource addresses so that something is replaced. Minor versions add inputs, still backwards compatible; patch versions fix. The next version is set by `#major`, `#minor` or `#patch` in the commits since the last tag.

## Contributing

The module is developed here: open issues and pull requests in this repository. Commit messages and pull request titles follow Conventional Commits and carry `#major`, `#minor` or `#patch`, which sets the next version. The conventions every module follows are in [terraform-cloudflare-lz-template](https://github.com/CloudflareLandingZone/terraform-cloudflare-lz-template). The layers in [cflz-management](https://github.com/CloudflareLandingZone/cflz-management) take a new version when their pinned `version` is bumped.

## Licence

Apache License 2.0 - see [LICENSE](LICENSE) and [NOTICE](NOTICE).

Cloudflare is a trademark of Cloudflare, Inc. This is an independent community project, not affiliated with, endorsed by or sponsored by Cloudflare, Inc.
