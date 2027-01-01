# minimages

Minimal multi-arch container images for various tools based on Wolfi.

## Images
<table>
<tr>
<th>Image</th>
<th>Tags</th>
</tr>
<tr>

<td>
    <a href="//ghcr.io/minimages/aws-cli"><code>ghcr.io/minimages/aws-cli</code></a>
</td>

<td>
    <code>2</code>
    <code>2-dev</code>
    <code>2.44</code>
    <code>2.44-dev</code>
    <code>2.44.11</code>
    <code>2.44.11-dev</code>
    <code>latest</code>
    <code>latest-dev</code>
</td>
</tr>

<tr>

<td>
    <a href="//ghcr.io/minimages/curl"><code>ghcr.io/minimages/curl</code></a>
</td>

<td>
    <code>8</code>
    <code>8-dev</code>
    <code>8.24</code>
    <code>8.24-dev</code>
    <code>8.24.0</code>
    <code>8.24.0-dev</code>
    <code>latest</code>
    <code>latest-dev</code>
</td>
</tr>

<tr>

<td>
    <a href="//ghcr.io/minimages/docker-cli"><code>ghcr.io/minimages/docker-cli</code></a>
</td>

<td>
    <code>29</code>
    <code>29-dev</code>
    <code>29.10</code>
    <code>29.10-dev</code>
    <code>29.10.2</code>
    <code>29.10.2-dev</code>
    <code>latest</code>
    <code>latest-dev</code>
</td>
</tr>

<tr>

<td>
    <a href="//ghcr.io/minimages/gcloud"><code>ghcr.io/minimages/gcloud</code></a>
</td>

<td>
    <code>596</code>
    <code>596-dev</code>
    <code>latest</code>
    <code>latest-dev</code>
</td>
</tr>

<tr>

<td>
    <a href="//ghcr.io/minimages/git"><code>ghcr.io/minimages/git</code></a>
</td>

<td>
    <code>2</code>
    <code>2-dev</code>
    <code>2.98</code>
    <code>2.98-dev</code>
    <code>2.98.0</code>
    <code>2.98.0-dev</code>
    <code>latest</code>
    <code>latest-dev</code>
</td>
</tr>

<tr>

<td>
    <a href="//ghcr.io/minimages/kubectl"><code>ghcr.io/minimages/kubectl</code></a>
</td>

<td>
    <code>1</code>
    <code>1-dev</code>
    <code>1.38</code>
    <code>1.38-dev</code>
    <code>1.38.0</code>
    <code>1.38.0-dev</code>
    <code>latest</code>
    <code>latest-dev</code>
</td>
</tr>

<tr>

<td>
    <a href="//ghcr.io/minimages/traefik"><code>ghcr.io/minimages/traefik</code></a>
</td>

<td>
    <code>3</code>
    <code>3-dev</code>
    <code>3.6</code>
    <code>3.6-dev</code>
    <code>3.6.16</code>
    <code>3.6.16-dev</code>
    <code>latest</code>
    <code>latest-dev</code>
</td>
</tr>

</table>

## Image Configuration

All images run as `nonroot` user with UID/GID 65532. The directory `/src` is provided as the working directory and is owned by the same user.

## Tags
### `-dev` tags
These images contain `busybox` to provide a minimal shell and `apk-tools` to install additional packages.

### Semver tags
The images get tagged with the components of semver version of the upstream package they are based on.

## Verifying Signatures

The images are signed using [cosign](https://github.com/sigstore/cosign). The signature of an image can be verified using the following command:

```bash
cosign verify ghcr.io/minimages/curl \
  --certificate-identity 'https://github.com/minimages/catalog/.github/workflows/build.yml@refs/heads/main' \
  --certificate-oidc-issuer 'https://token.actions.githubusercontent.com'
```
