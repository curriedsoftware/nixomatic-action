# Nixomatic GitHub Action

A GitHub Action for setting up reproducible Nix environments with packages from specific nixpkgs revisions.

This action uses [nixomatic.com](https://nixomatic.com) to generate Nix flakes on-demand, allowing you to mix and match packages from different nixpkgs revisions in your CI/CD workflows.

## Usage

```yaml
- uses: curriedsoftware/nixomatic-action@v0.0.3
  with:
    packages: python3@3.13.4 nodejs@24.13.0 jq
    run: python --version
```

## Inputs

| Input         | Description                                                                                                                                    | Required | Default |
|---------------|------------------------------------------------------------------------------------------------------------------------------------------------|----------|---------|
| `packages`    | Packages to install (space or comma-separated). May be empty with a custom `domain` whose profile brings packages of its own.                  | No       | -       |
| `domain`      | The domain to get the environment from. Set it to a [custom domain](#with-a-custom-domain) to get the profile linked to it, shell hook included. Only use a domain you trust. | No       | `nixomatic.com` |
| `accept-flake-config` | Whether to accept the Nix settings the served flake carries, which is how a profile's binary caches take effect.                       | No       | `false` |
| `install-nix` | Whether to install Nix. Set to `false` if Nix is already available.                                                                            | No       | `true`  |
| `run`         | Script to run inside the Nix environment. If provided, runs the script and exits. If not provided, adds packages to PATH for subsequent steps. | Yes      | -       |

## Package Formats

- `package` - Latest from nixos-unstable (e.g., `jq`, `ripgrep`)
- `package@version` - Specific version resolved against [nixpkgs-multiverse](https://github.com/fzakaria/nixpkgs-multiverse) (e.g., `python3@3.13.4`)
- `package:revision` - Exact nixpkgs commit hash (e.g., `python3:3b93cf5`)

Only versions the index actually has can be pinned, and an unknown one fails the
workflow at evaluation time. Check what a package can be pinned to before using
`@version`:

```console
$ curl -s 'https://nixomatic.com/versions?p=nodejs'
{"nodejs":["0.10.21","0.12.7","…","24.18.1"]}
```

The answer is always an object keyed by the spec as it was asked for, whether
one package was requested or many, and each list is ordered oldest first — an
empty one when the package is not in the index at all:

```console
$ curl -s 'https://nixomatic.com/versions?p=jq,hello'
{"hello":["2.8","…","2.12.3"],"jq":["1.3","…","1.8.2"]}
```

Asking about a revision instead gives the one version that revision ships, or
`null` when it ships none:

```console
$ curl -s 'https://nixomatic.com/versions?p=nodejs:6a55e4c'
{"nodejs:6a55e4c":"20.15.1"}
```

## Examples

### Basic usage

```yaml
steps:
  - uses: actions/checkout@v4
  - uses: curriedsoftware/nixomatic-action@v0.0.3
    with:
      packages: cowsay jq ripgrep
      run: |
        cowsay "Hello from nixomatic!"
        jq --version
        rg --version
```

### Specific package versions

```yaml
steps:
  - uses: actions/checkout@v4
  - uses: curriedsoftware/nixomatic-action@v0.0.3
    with:
      packages: python3@3.13.4 nodejs@24.13.0
      run: |
        python3 --version
        node --version
```

### Multi-line package list

```yaml
steps:
  - uses: actions/checkout@v4
  - uses: curriedsoftware/nixomatic-action@v0.0.3
    with:
      packages: |
        cowsay
        jq
        ripgrep
      run: |
        cowsay "Hello from nixomatic!"
        jq --version
        rg --version
```

### With Nix already installed

```yaml
steps:
  - uses: actions/checkout@v4
  - uses: cachix/install-nix-action@v31
  - uses: curriedsoftware/nixomatic-action@v0.0.3
    with:
      packages: hello
      install-nix: false
      run: hello
```

### With a custom domain

A domain [claimed on nixomatic](https://docs.nixomatic.com/custom-domains) serves
the [profile](https://docs.nixomatic.com/profiles) linked to it: packages present
in every environment, whether unfree packages and CUDA are allowed, binary
caches, and a shell hook run when the environment is opened. Point the action at
the domain and CI gets the same environment the team does:

```yaml
- uses: curriedsoftware/nixomatic-action@v0.0.3
  with:
    domain: nix.example.com
    packages: jq
    accept-flake-config: true
    run: python --version
```

`packages` are added to the profile's own, and can be left out when the profile
already brings everything the job needs.

`accept-flake-config` is what lets the profile's binary caches be used; without
it Nix ignores them and builds or fetches from the default cache instead. A
binary cache can substitute any package with a build of its own, so only turn it
on for a domain you trust — your own.

The profile's shell hook needs no such switch. It is a script that the owner of
the domain wrote, and it runs in the job before `run` does, with everything the
job has access to, secrets included. The owner can change it at any time. Only
point the action at a domain whose owner you trust.

## How It Works

1. Installs Nix using [cachix/install-nix-action](https://github.com/cachix/install-nix-action) (unless `install-nix: false`)
2. Builds a URL with the specified packages pointing to `nixomatic.com`, or to the custom `domain`
3. Runs the provided script inside `nix develop` (if `run` is specified)
