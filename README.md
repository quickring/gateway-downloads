# gateway-downloads

Public download host for the Quickring household gateway daemon binaries
(source lives in the private [`quickring/gateway`](https://github.com/quickring/gateway)
repo). A separate repo from [`quickring/downloads`](https://github.com/quickring/downloads)
(which hosts Courier) so each product's GitHub "latest" release resolves
independently — `releases/latest/download/<asset>` only tracks one release
per repo, and Courier's existing `/download/*` links already depend on that.

Install the gateway on any machine you want to join to your Quickring
household network. See the [gateway README](https://github.com/quickring/gateway)
for setup.
