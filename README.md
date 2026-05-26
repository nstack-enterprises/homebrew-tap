# homebrew-tap

Homebrew tap for [concierto](https://github.com/nstack-enterprises/concierto-agent-platform), the Concierto agent platform CLI.

## Install

```bash
brew install nstack-enterprises/tap/concierto
```

## How this tap is updated

Formula bumps land here automatically when a new tag is cut on the
canonical repo: GoReleaser (running in
`nstack-enterprises/concierto-agent-platform/.github/workflows/release.yml`)
publishes the CLI archives to that repo's GitHub Releases and pushes a
corresponding `Formula/concierto.rb` update here.

Do not edit `Formula/concierto.rb` by hand; changes will be overwritten
on the next release.
