# One App Example

This is a minimal, signed static App for testing a direct GitHub install. The page and its JSON health check run on your computer. No account, catalog entry or build step is required.

## Try it

Use a build of Ever One that lists `install` in `ever-one --help`. With the Ever CLI on your path, `ever one` runs the same command. This example uses a preview feature.

1. Obtain the [public verification key](publisher.pem) and save it as `publisher.pem`. Confirm its fingerprint through a channel you trust independently of this repository. A key distributed beside a package cannot establish trust on its own.
2. Run the command below. Open the loopback address it prints, follow **View health check** and look for `{"status":"ok"}`. Keep the terminal open while using the app. Press Ctrl+C to stop.

```sh
ever one install https://github.com/ever-co/one-app-example --publisher-key publisher.pem
```

Add `--dry-run --json` to verify without starting the app. To select a version, use `https://github.com/ever-co/one-app-example/releases/tag/v1.0.0`. Use `--release-file ever-app-release.json` with that URL to check a downloaded release offline.

## Check the key

The SHA-256 fingerprint of the DER-encoded public key for v1.0.0 is `361043043e1dc834192949c2151d35fba68c982c7670fa8eda163de73a571454`. You can calculate it with OpenSSL.

```sh
openssl pkey -pubin -in publisher.pem -outform DER | openssl dgst -sha256
```

## Make your own app

Run `ever one app new my-app` in an empty parent directory. Edit `public/index.html` inside the new app. The shared document in `.works/works.yml` identifies the static output folder. Run `ever one app check` there and commit your changes.

Use `ever one app keygen --out ../my-publisher.der` to create your own publisher key pair outside the app. Keep the private DER file confidential. Replace the repository URL in this command with your own.

```sh
ever one app pack --repository https://github.com/OWNER/REPOSITORY \
  --tag v1.0.0 --commit "$(git rev-parse HEAD)" --key ../my-publisher.der
```

Attach the generated `ever-app-release.json` to the corresponding GitHub release. Share the public PEM and its fingerprint through a trusted channel. Only files intended for visitors belong under `public/`.
