# Speech models for Wispim

Copies of speech models for the [Vosk](https://alphacephei.com/vosk/) offline speech recognition toolkit, as
they are published at <https://alphacephei.com/vosk/models>. The files are unchanged.

[Wispim](https://wispim.com), a teleprompter for Windows, downloads a model from alphacephei.com when you ask it
to follow your voice in a language. Where that site cannot be reached, Wispim takes the same file from the
[release](../../releases/tag/v1) of this repository and checks its SHA-256 before using it.

If you want a Vosk model for something else, please take it from <https://alphacephei.com/vosk/models>: newer and
larger ones are there too. This repository is not affiliated with Alpha Cephei.

## Licences

- Most of the models are by Alpha Cephei, under the [Apache License 2.0](LICENSE-APACHE-2.0.txt). The Greek
  model's README names AC Technologies LLC as its copyright holder.
- The Czech and Swedish models come from the Rhasspy project and the Breton model from the vosk-br project, under
  the [MIT License](LICENSE-MIT.txt).

Each file also carries the README its authors put in it.

## Files

| Language | File | Bytes | Licence | SHA-256 |
|---|---|---:|---|---|
| Arabic | `vosk-model-ar-mgb2-0.4.zip` | 333241610 | Apache-2.0 | `357469ae1bb4d7a3810c9cd6b86d33bc135898dfc134e6df8bc2ddd28c5fe77a` |
| Breton | `vosk-model-br-0.8.zip` | 81838714 | MIT | `b54d9984c5b9dace1be7fbc62c46f23fc64c69a1e5ce7dd0c331f52bc3f632a0` |
| Catalan | `vosk-model-small-ca-0.4.zip` | 43405881 | Apache-2.0 | `99f90bfff5c2b187c705ddbc20aaa2600eddc359466f404404f1db6029fba5d4` |
| Chinese (Simplified) | `vosk-model-small-cn-0.22.zip` | 43898754 | Apache-2.0 | `3af8b0e7e0f835ae9d414ce5df580237a3cfb08d586c9fbbb0f7ff29ad5b14ba` |
| Czech | `vosk-model-small-cs-0.4-rhasspy.zip` | 46088666 | MIT | `287c3bbefc8ad67b4ab9636eecef3d62acc3719990777d03e226db5a7f19fbda` |
| Dutch | `vosk-model-small-nl-0.22.zip` | 40441176 | Apache-2.0 | `039811c3b829de64e4f123a9f684a53784005b212a346ac0b899dc7efce2ed0a` |
| English | `vosk-model-small-en-us-0.15.zip` | 41205931 | Apache-2.0 | `30f26242c4eb449f948e42cb302dd7a686cb29a3423a8367f99ff41780942498` |
| Esperanto | `vosk-model-small-eo-0.42.zip` | 43839401 | Apache-2.0 | `4459ca908f7eae862a5975305f2a720735f5205a9884d8f559dc46fe70034636` |
| French | `vosk-model-small-fr-0.22.zip` | 42233323 | Apache-2.0 | `cabf6180e177eb9b3a9a9d43a437bd5e549f3a7d09525e5d69a3fed787be12ad` |
| Georgian | `vosk-model-small-ka-0.42.zip` | 45682310 | Apache-2.0 | `a4aa25c879c479428694d6839bbdfcaf1e879361f34f6a9301d750e95cc63b6d` |
| German | `vosk-model-small-de-0.15.zip` | 46499967 | Apache-2.0 | `b7e53c90b1f0a38456f4cd62b366ecd58803cd97cd42b06438e2c131713d5e43` |
| Greek | `vosk-model-el-gr-0.7.zip` | 1115076503 | Apache-2.0 | `59684f024e1db4ab63587c3cd5cc7ea3096b69a086cb275dbe017d7732e148e4` |
| Gujarati | `vosk-model-small-gu-0.42.zip` | 108054987 | Apache-2.0 | `e87b7055e52b38a493a8308cf815b6fc05b9a89ef8aee18b4cbc2867cfc5f42a` |
| Hindi | `vosk-model-small-hi-0.22.zip` | 44458845 | Apache-2.0 | `7c50a10866889f0ac21d912c20537a055a597ed09fc1d3e5bcd798f9f0017e48` |
| Italian | `vosk-model-small-it-0.22.zip` | 49665141 | Apache-2.0 | `9ec65e75861d1c6c2e457cccd932705340dcdf233f5b239f00733b4de0bf3267` |
| Japanese | `vosk-model-small-ja-0.22.zip` | 49704573 | Apache-2.0 | `efa092d280153a77615e9e0c7d7283e93e600de3d19d3bec686c57ef19d52eac` |
| Kazakh | `vosk-model-small-kz-0.42.zip` | 59697294 | Apache-2.0 | `b6d6bfe6195c866805bd18b1f56723e4d2ba4866e81df1481006d0c5704fda4f` |
| Korean | `vosk-model-small-ko-0.22.zip` | 86914329 | Apache-2.0 | `eea36124087fed26c59996a4761519458e3bd185e8ea9d9865ad8760c4a1d989` |
| Kyrgyz | `vosk-model-small-ky-0.42.zip` | 51041096 | Apache-2.0 | `7a3595e6a6bd138e1f82689e7b13bdc838d84d96a83cbb1848658ee5094307b2` |
| Persian | `vosk-model-small-fa-0.42.zip` | 53431220 | Apache-2.0 | `977cb5faa538f3a835ccfd35f5f6d8284b5c450b89c700b9bd4736b66536ad46` |
| Polish | `vosk-model-small-pl-0.22.zip` | 52979372 | Apache-2.0 | `c4cd16498ea544f446f9e9a55cbd602b71cfe5a2b6f2b0834d81e1b6fce15f0d` |
| Portuguese | `vosk-model-small-pt-0.3.zip` | 32453112 | Apache-2.0 | `6e1ce909032e1afa7a88e68a3d628ecafff302bdf195befab308826c395e93b7` |
| Russian | `vosk-model-small-ru-0.22.zip` | 46236750 | Apache-2.0 | `961d5ff98a17f4aa6de69864d0aa71fa5bac682301d2b5d17a3f24c5c99a46d4` |
| Spanish | `vosk-model-small-es-0.42.zip` | 39817833 | Apache-2.0 | `09b239888f633ef2f0b4e09736e3d9936acfd810bc65d53fad45261762c6511f` |
| Swedish | `vosk-model-small-sv-rhasspy-0.15.zip` | 303504931 | MIT | `5b54f2ca8cacf9766588d05f6c8ca7e8921f054f050726e29d3516e78aefe054` |
| Tajik | `vosk-model-small-tg-0.22.zip` | 51879043 | Apache-2.0 | `870a7e0051e0cdc019e8d5f03acd89b44ef32f8d3935e2cf4e834d61921f0175` |
| Telugu | `vosk-model-small-te-0.42.zip` | 60544249 | Apache-2.0 | `3e77b05becc7599a596ccebd8b22cb95eb4eca0cfca524827cdfbfd66af09497` |
| Turkish | `vosk-model-small-tr-0.3.zip` | 36855784 | Apache-2.0 | `8c8d07cec1bce31add14967c16891c84152cdf76d391e33c08278119b9ea96e5` |
| Ukrainian | `vosk-model-small-uk-v3-nano.zip` | 77622640 | Apache-2.0 | `d6b50be0a2d20f891720f3a83c98290bb2d396fd666142dbf716e8ad302f8233` |
| Uzbek | `vosk-model-small-uz-0.22.zip` | 51061189 | Apache-2.0 | `ffb77328df64f222a3fac6e368e0baff9dc1258f11b6b5ca5deaa82e5f688e6a` |
| Vietnamese | `vosk-model-small-vn-0.4.zip` | 33656337 | Apache-2.0 | `efe5c8494212110471a79befc48c79da679e5b1fc52a4ffb500222ff86d622e5` |
