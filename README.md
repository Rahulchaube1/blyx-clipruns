<img src="assets/logo.png" width="112" height="112" alt="Blyx penguin measuring the longest clipped audio plateau with calipers.">

# ClipRuns

Count overloaded samples and the longest continuous run. This Blyx library is part of the vision, audio and speech collection.

Identical peak readings can represent a single transient or a sustained overload. Inspect run length alongside frame energy. [librosa, frame energy](https://librosa.org/doc/0.11.0/generated/librosa.feature.rms.html)

<!-- blyx-repository-traffic -->
[![GitHub views, clones, stars and forks for blyx-clipruns](https://raw.githubusercontent.com/Rahulchaube1/blyxxxx/refs/heads/codex/github-traffic/cards/blyx-clipruns.svg)](https://github.com/Rahulchaube1/blyxxxx/blob/codex/github-traffic/README.md#blyx-clipruns)

## Install and run

Install [Blyx 0.2.1](https://www.blyx-lang.space/download) with a Rust toolchain and host linker for native builds.

```sh
git clone --depth 1 --branch v0.1.1 https://github.com/Rahulchaube1/blyx-clipruns.git
cd blyx-clipruns
blyxc native-run example.blyx
blyxc native-run tests.blyx
```

[Run the editable browser example](https://www.blyx-lang.space/play?example=package-clipruns) · [Package page](https://www.blyx-lang.space/packages/clipruns) · [Handbook](https://doc.blyx-lang.space/guide/warbler)

## Import the module

Run this in the directory containing your application's entry file.

```sh
git clone --depth 1 --branch v0.1.1 https://github.com/Rahulchaube1/blyx-clipruns.git vendor/clipruns
```

```blyx
use vendor::clipruns::clipruns;

fn main() {
    let samples = [1, -1, 0, 1];
    let ceiling = 1.0;
    let result = clipruns_count(samples, ceiling);
    if len(result) == 0 { println!("invalid"); return; }
    let mut i = 0;
    while i < len(result) {
        println!(at(result, i));
        i += 1;
    }
}
```

Expected output

```text
3
2
2
```

## API

`clipruns_count(samples, ceiling)`

Returns [samples at or above the absolute ceiling, longest run, run count]. Equality counts as a clipped sample. Invalid arguments and nonfinite results return an empty vector. Integers carried in numeric vectors use the exact range from −(2^53−1) to 2^53−1.

| Argument | Domain |
| --- | --- |
| samples | Vector of values, each a finite number |
| ceiling | A positive finite number |

## In use

[Warbler](https://github.com/Rahulchaube1/blyx-warbler) uses this module to flag sustained clipping while reporting the energy of an audio frame.

## Verification and contributions

The regression suite in [tests.blyx](tests.blyx) checks the example, boundary cases and invalid inputs. Include a short reproducer and your compiler version in [an issue](https://github.com/Rahulchaube1/blyx-clipruns/issues). The source is dual-licensed under [MIT](LICENSE-MIT) or [Apache-2.0](LICENSE-APACHE). Read the [artwork notice](assets/NOTICE.txt) for credits.

## Connect with Rahul Chaube

[Portfolio](https://www.rahulchaube1.com/) · [GitHub](https://github.com/Rahulchaube1) · [LinkedIn](https://www.linkedin.com/in/rahulchaube1) · [Hugging Face](https://huggingface.co/oncody) · [X](https://x.com/RahulChaube_) · [EverestQ](https://www.everestqai.com/) · [Contact](https://www.rahulchaube1.com/contact)

[Blyx website](https://www.blyx-lang.space/) · [BlyxTorch](https://www.blyx-lang.space/packages/blyxtorch) · [Handbook](https://doc.blyx-lang.space/) · [Community](https://www.blyx-lang.space/community)

Support Rahul’s open-source work through [GitHub Sponsors](https://github.com/sponsors/Rahulchaube1) or [Buy Me a Coffee](https://buymeacoffee.com/rahulchaube).
