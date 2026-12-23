<a href="https://opsd.io/">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://opsd.io/logo_white.svg">
    <img src="https://opsd.io/logo_dark.svg" alt="OPSd" width="136" height="44">
  </picture>
</a>

# Build your infrastructure. Keep the code.

Describe your environment in YAML. OPSd generates Terraform or OpenTofu
files you can review in Git, deploy in your cloud account and maintain
with your team, even if you stop using OPSd.

[Configure a project](https://opsd.io/configure) · [Watch the demo](https://opsd.io/demo) · [Read the quickstart](https://opsd.io/docs/quickstart)

## Start with DigitalOcean Kubernetes

Generate the code for a cluster and private network on your machine.
See what changes when you add a managed database or scale the workers.
You can inspect the code without a cloud account. Deploying it creates
billable resources.

DigitalOcean is the supported cloud today. See [cloud capabilities and limits](https://opsd.io/docs/digitalocean/cloud-providers#capabilities)
before planning a deployment.

## Explore the project

| Repository | What you can do |
| --- | --- |
| [OPSd CLI](https://github.com/opsd-io/opsd-cli) | Generate a project, compare changes and export the files. |
| [DigitalOcean modules](https://github.com/opsd-io/modules-digitalocean) | Inspect the blueprint and the infrastructure modules it uses. |
| [Kubernetes modules](https://github.com/opsd-io/modules-kubernetes) | Review GitOps, networking, monitoring and application charts. |
| [asdf plugin](https://github.com/opsd-io/opsd-asdf) | Select a CLI release for a project. |
| [Integration tests](https://github.com/opsd-io/integration-tests) | See which scenarios are tested and how to reproduce a local check. |

## Get help or contribute

For a bug, open an issue in the affected repository. Include the versions
and steps to reproduce it. Remove credentials, tokens and private
infrastructure details from any logs. See our [contribution guide](https://github.com/opsd-io/.github/blob/main/CONTRIBUTING.md)
before opening a pull request.

For help integrating an application, adapting OPSd to your workflow or
training your team, [talk to the people behind OPSd](https://opsd.io/support).
