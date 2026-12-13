# pharmadesk-ci

Public helper repo for building the private PharmaDesk Windows package.
It holds no product source; the workflow checks out Omarmohammed05/pharmadesk with the PHARMADESK_TOKEN secret.

Trigger: any commit to main.

Builds now run the project's own dist:win script, which never publishes.
