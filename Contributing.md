# How to release

- Check that a required reviewer of the `release` environment (_Settings_ > _Environments_) is available
- Create a tag and push it
- Run the [Release workflow](https://github.com/camel-tooling/vscode-camel-extension-pack/actions/workflows/release.yml) on the tag (_Use workflow from_ > _Tags_) with _publishToMarketPlace_ and _publishToOVSX_ checked
- When the _publish_ job is waiting for the `release` environment, the vsix can be downloaded from the run's artifacts and tested a last time before publishing it to public. You can install it from VSCode -> Extensions -> "..." at the top -> Install from VSIX
- For a required reviewer of the `release` environment: click _Review deployments_ in the run and approve it
- Wait few minutes and check that it has been published on [VS Code Marketplace](https://marketplace.visualstudio.com/items?itemName=redhat.apache-camel-extension-pack) and [Open VSX Registry](https://open-vsx.org/extension/redhat/apache-camel-extension-pack)
- Update package.json and Changelog.md with next version to prepare for new iteration release (via a Pull Request)

Publishing uses trusted publishing: the VS Code Marketplace and the Open VSX Registry accept an OIDC token from the `release.yml` workflow in the `release` environment of this repository, so no access token is stored. Renaming the workflow file or the environment needs the trusted publisher registrations updated by an owner of the `redhat` publisher.
