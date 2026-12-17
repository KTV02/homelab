# Application delivery

> Self-developed applications are built and tested in GitHub Actions. The pipeline reaches the server through the private VPN mesh, and the server decides what the pipeline may do.

## PdfSearch: from push to production

```mermaid
flowchart LR
    P["Push to main<br/>(public repository)"] --> T["Tests and<br/>ARM64 image build"]
    T --> A{"Manual approval"}
    A --> V["Runner joins the VPN mesh<br/>short-lived identity"]
    V --> G["Restricted entry point<br/>on the server"]
    G --> D["Pull images, start,<br/>health and access tests"]
    D -->|failed| R["Previous version"]
    D -->|passed| N["Message to my phone"]
```

A [public repository](https://github.com/KTV02/Pdf-SearchEngine) that can deploy to a server at home needs care:

- **No stored VPN secret.** The runner proves its identity with OpenID Connect. The trust is bound to this repository and its production environment.
- **One port, one command.** The VPN policy lets the runner reach a single port. Behind it, the SSH key can only start the deployment command: no shell, no file transfer, no forwarding. Policy tests make sure that everything else is denied.
- **The server owns the recipe.** Compose files and deployment scripts are installed on the server by hand after a review. A push can deliver a new image, but not a new way to deploy.
- **Approval.** Production credentials are released to the job only after I approve it.
- **Verified start.** After the switch, health checks and an access test run. It confirms that users still cannot read each other's indexes.

## Other applications

The mail archive, the forest hut dashboard and one more service have their own private repositories with tests on ARM64. Their pipelines deliver a checksummed source archive to a staging area on the server, each with its own account, key and VPN identity. They cannot activate anything yet. Activation and rollback will be added once both have been rehearsed.

## Off-the-shelf software

Container images are updated by a script with a dry-run mode, never automatically by the containers themselves. See [security principles](security.md).
