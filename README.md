# StormCore Collector — official distribution

Storm And Me LLC publishes signed collector release artifacts here. This repository is a download channel, not the private hosted platform source repository.

## Release channel

[Release downloads](https://github.com/wscott2k26/stormcore-collector-releases/releases). The first planned distribution is the Linux container release candidate `0.2.0-rc.1`. A release candidate is not commercial general availability; hosted enrollment and live cross-product integration are separately gated.

## Verify before running

For a published release, download the image archive, SHA-256 manifest, detached OpenPGP signature and Storm And Me public signing key. Confirm the signing key fingerprint independently against the company's trusted distribution channel: `3F884AF5ED7C2CDF3648C96C8ECD414CBF31B14A`. In an isolated GnuPG keyring, verify the detached signature on the manifest and then verify the image checksum. Do not load the image if either fails.

```sh
gpg --verify stormcore-collector-0.2.0-rc.1.SHA256SUMS.asc stormcore-collector-0.2.0-rc.1.SHA256SUMS
sha256sum -c stormcore-collector-0.2.0-rc.1.SHA256SUMS
docker load -i collector-image.tar.gz
docker run --rm --network none --read-only --cap-drop ALL --security-opt no-new-privileges stormcore-collector:0.2.0-rc.1 --help
```

Only use the collector on infrastructure you own or have explicit authority to administer. Do not expose collector listeners publicly or provide credentials on the command line. Cloud upload requires separately approved, scoped enrollment. The Linux image does not provide a native Windows installer or universal hardware compatibility.

## Third-party components and original code

Each published image will be accompanied by its corresponding third-party source archive and license notices. Upstream licenses remain in effect. The collector JavaScript embedded in the distributed image is readable; private cloud-side source and customer data are not release assets. Publication does not change existing license rights or grant a new license to the private hosted platform.
