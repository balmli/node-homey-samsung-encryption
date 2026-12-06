# @balmli/homey-samsung-encryption

Encryption for the pairing and remote control protocol of older Samsung TVs that use encrypted pairing, used by the [Samsung Smart TV Homey app](https://github.com/balmli/com.samsung.smart).

The code comes from [samsungctl issue #22](https://github.com/Ape/samsungctl/issues/22#issuecomment-359063253).

## Install

The package is published on the public npm registry, so no token is needed:

```bash
npm install @balmli/homey-samsung-encryption
```

Requires Node.js 24 or later.

## Publishing

Publishing a GitHub release runs the `Publish to npm` workflow, which publishes to npmjs.org with npm trusted publishing. Bump `version` in `package.json` first.
