# Strider CLI

The `strider` command tells Strider what you run. Strider then says when a part
of it has a known vulnerability. The command does 2 things:

- `strider report` sends the dependencies of a Git repo, from its lockfiles.
- `strider vitals` sends the CPU, load, memory and disk use of a machine.

This repo holds the released command and a GitHub Action. You need an account on
a Strider server to use them. A maintainer of that server gives you its address
and the token of your target.

## Report a repo from GitHub Actions

1. In Strider, create a target of the kind Repo, and copy its token.
2. In the settings of your repo, under **Secrets and variables**, **Actions**, add
   the secret `STRIDER_TOKEN` and the variable `STRIDER_URL`.
3. Add this file to your repo as `.github/workflows/strider.yml`:

   ```yaml
   name: Strider

   on:
       push:
           branches: [main]
       schedule:
           - cron: '0 4 * * 1'
       workflow_dispatch:

   permissions:
       contents: read

   jobs:
       report:
           name: Report the dependencies
           if: github.ref == 'refs/heads/main'
           runs-on: ubuntu-latest
           timeout-minutes: 5
           steps:
               - uses: actions/checkout@v7
                 with:
                     persist-credentials: false

               - uses: Vaalies-Inc/strider-cli@v0.2.0
                 with:
                     url: ${{ vars.STRIDER_URL }}
                     token: ${{ secrets.STRIDER_TOKEN }}
   ```

When your default branch is not `main`, change it in both places. The weekly run
keeps a quiet repo from looking silent in Strider.

| Input     | Holds                                                               |
| --------- | ------------------------------------------------------------------- |
| `url`     | The address of Strider                                              |
| `token`   | The token of the target                                             |
| `ref`     | The Git ref to report. The default is the branch of the run.        |
| `dry-run` | Set it to `true` to print the report and send nothing               |

### Lockfiles

The command reads each of these files that is in the root of the repo:

- `Gemfile.lock`
- `yarn.lock`, only of Yarn v1
- `Cargo.lock`
- `package-lock.json`, only with `lockfileVersion` 2 or 3

To read other lockfiles, or fewer, commit a `strider.toml` in the root:

```toml
lockfiles = [
    "Cargo.lock",
    "web/package-lock.json",
]
```

## Install the command on a machine

The command runs on Linux with amd64. It needs no libraries. Only `strider report`
needs Git.

```sh
curl -fsSLO https://github.com/Vaalies-Inc/strider-cli/releases/download/v0.2.0/strider-linux-amd64
curl -fsSLO https://github.com/Vaalies-Inc/strider-cli/releases/download/v0.2.0/strider-linux-amd64.sha256
sha256sum --check strider-linux-amd64.sha256
sudo install -m 755 strider-linux-amd64 /usr/local/bin/strider
strider --version
```

Stop when the check of the file does not print `OK`.

The command reads the address from `STRIDER_URL`, and the token from
`STRIDER_TOKEN`. For a machine, the page of the host in Strider gives the settings
and the line for cron. Add `--dry-run` to see what the command would send.

## Safety

- The token of a target can only send data for that target. It cannot read
  anything from Strider. When a token leaks, replace it in Strider.
- The action checks the command against the checksum in this repo before it runs
  it. To pin both, use the full commit SHA in place of `v0.2.0`.
- The action refuses to send a report from a pull request.
- A report holds the names and versions of your packages, the paths of the
  lockfiles, the ref and the commit SHA. It holds no code.
