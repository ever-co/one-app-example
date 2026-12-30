# One App Example

This is a minimal, signed static App for testing a direct GitHub install. The page and its JSON health check run on your computer. No account, catalog entry or build step is required.

## Try it

Use a preview build of Ever One that lists `install` in `ever-one --help`. With the Ever CLI on your path, run this from any folder.

```sh
ever one install https://github.com/ever-co/one-app-example
```

With only the product binary, use `ever-one install` and the same URL.

1. On first use, paste the full SHA-256 fingerprint of the publisher's public key when prompted. Get it independently from someone you trust. One fetches the key from the release tag and verifies the signed App before starting it. If you cannot confirm the fingerprint, leave the prompt blank to cancel.
2. Choose whether to remember the publisher for this repository. If you do, run the same command next time or use `ever one app run one-app-example` to open the saved copy offline.
3. Open the loopback address printed by One. Follow **View health check** and look for `{"status":"ok"}`. Keep the terminal open while using the App. Press Ctrl+C to stop.

### Verify without starting

If you already have the [public verification key](https://github.com/ever-co/one-app-example/blob/v1.0.0/publisher.pem) and have checked its fingerprint independently, save it as `publisher.pem` and run the following command.

```sh
ever one install https://github.com/ever-co/one-app-example/releases/tag/v1.0.0 \
  --publisher-key publisher.pem --dry-run --json
```

For offline verification, download `ever-app-release.json` from the [release](https://github.com/ever-co/one-app-example/releases/tag/v1.0.0) and add `--release-file ever-app-release.json` to that command. The package digest for this release is `sha256:d27e82d8a6dc2fa06e46de109a163f8606c46f6dec1ff10dceff7b77aa200e8f`.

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
