# DiscMate

**English** · [简体中文](README.zh-CN.md)

DiscMate is a free optical disc burner for Apple Silicon Macs. Use it to burn a blank data DVD+R or add files and folders to an appendable disc. Each new session writes the new files and an updated directory. Existing files keep their original locations on the disc.

## Can I append to my disc?

**Three DVD+R filesystem layouts have passed physical append and readback tests.** The table also records coverage for the `DVD-ROM` Book Type variant of ISO 9660 with Joliet. Photos, ZIP archives and documents can all be burned as ordinary files.

### Filesystems and directory layouts

| Existing disc layout | Append scope | DiscMate verification |
| --- | --- | --- |
| ISO 9660 with Joliet | Files and folders, including nested folders, Chinese names and empty directories. Each new file and the new session image must be under 4 GiB. | Across multiple appends, file hashes matched after readback and existing files kept their original locations. |
| ISO 9660 with Joliet on DVD+R with `DVD-ROM` Book Type | Append preparation tested with one new regular file. | On 2026-12-03, build `2026120303` identified one existing file and about 4.69 GB of writable space. It built a 900 KiB incremental image referencing the existing file extent and rechecked the next write location. Writing, finalizing and readback after reinsertion remain unverified. |
| Hybrid ISO / UDF 1.02 | Files in the root directory, up to 32 files in total. Each new file must be nonempty and under 1 GiB. The UDF root directory must fit in one sector. | After reinsertion, both directories were checked for filenames and the old and new files were read back and verified by hash. |
| Pure UDF 1.02, single physical partition | Files and directories. Each existing file must occupy one contiguous extent. Each new file must be nonempty and under 1 GiB. | One photo was added to a disc containing 89 files. After reinsertion, all 90 file hashes matched. |
| ISO 9660 with only a primary directory | Offline incremental image verified. | Files extracted from an offline multisession image matched their hashes. Physical append and readback after reinsertion are pending. |
| ISO 9660 with Rock Ridge | Preservation of Rock Ridge names and POSIX attributes is pending. | No dedicated append verification recorded. |
| UDF 1.50 | Pending. | No dedicated append verification recorded. |
| UDF 2.00 | Pending. | No dedicated append verification recorded. |
| UDF 2.01 with a virtual allocation table (VAT) | Offline incremental image verified for a restricted layout. | Five existing files were read from a physical DVD+R. The new file was verified in an offline image. A physical append, finalization and readback after reinsertion are pending. |
| UDF 2.50 | Pending. | No dedicated append verification recorded. |
| UDF 2.60 | Pending. | No dedicated append verification recorded. |

UDF verification depends on the revision, partition map and hybrid directory layout. The UDF 1.02 results apply to the layouts shown above, and the UDF 2.01 results apply to the tested VAT layout. [ECMA-119 on ISO 9660, Joliet and Rock Ridge](https://ecma-international.org/wp-content/uploads/ECMA-119_5th_edition_december_2024.pdf#page=75) · [Ecma UDF specifications](https://ecma-international.org/publications-and-standards/technical-reports/ecma-tr-112/)

### Recordable media

The first 10 entries come from Microsoft's multisession media list. The last four are additional documented media variants. The results cover physical append and readback after reinsertion in DiscMate. [Microsoft multisession media list](https://learn.microsoft.com/en-us/windows/win32/imapi/creating-a-multisession-disc) · [Microsoft IMAPI media overview](https://learn.microsoft.com/en-us/windows/win32/imapi/about-imapi) · [Blu-ray Disc Association physical specifications](https://us.blu-raydisc.com/jp/latest_news/physical-spec/)

| Media type | DiscMate append verification |
| --- | --- |
| CD-R | Pending |
| CD-RW | Pending |
| DVD+R (single layer) | Passed for the three layouts above. The `DVD-ROM` Book Type variant was tested through prewrite checks. |
| DVD-R (single layer) | Pending |
| DVD+R DL (dual layer) | Pending |
| DVD-RW | Pending |
| DVD+RW | Pending |
| DVD-RAM | Pending |
| BD-R | Pending |
| BD-RE | Pending |
| DVD-R DL (dual layer) | Pending |
| BD-R LTH | Pending |
| BD-R BDXL (triple or quad layer) | Pending |
| BD-RE BDXL (triple layer) | Pending |

The disc must allow another session and have enough free space. DiscMate checks the session, directory and available space when you review the burn summary.

## Burn, append and verify

1. **Add files.** In the data disc view (数据光盘), select files or folders, drag them from Finder, or paste them with ⌘V. Pasting plain text creates a TXT file of up to 1 MiB.
2. **Review the burn summary** (查看刻录摘要). For a blank disc, leave multisession enabled if you plan to add files later. For an existing disc, select only the new items. DiscMate reads the old directory and file locations, so preparing an append does not require reading all the old file contents. Folders at the same path can merge. Existing files cannot be overwritten.
3. **Confirm and burn.** System verification after writing is optional and off by default. Keep the drive connected and powered through writing and finalization. If the final drive state is unclear, use the device recheck action (重新检查设备).
4. **Reinsert the disc and check the files.** If Finder shows an earlier session, choose 在访达打开最新内容 and authorize a read-only mount. Readback verification (读回校验) can check just the new files or read the whole disc. Files with a source manifest can be verified against their SHA-256 hashes.

## Other features

- Create audio CDs, burn disc images or existing VIDEO_TS folders, erase rewritable media, and inspect disc information.
- Manually close a recognized unfinished DVD+R session or write to an eligible blank reserved track. Closing a reserved track consumes its full capacity. The burn summary shows the space required before you confirm.
- Choose a burn speed and follow the current stage and elapsed time. If a task fails, preview or export its redacted diagnostic report to check drive state, USB errors and finalization events.

## Install and update

Requires an Apple Silicon Mac running macOS 13 or later and a burner compatible with your media.

```sh
brew install --cask loprx/tap/discmate
```

To update an existing installation, run

```sh
brew update
brew upgrade --cask loprx/tap/discmate
```

You can also check for updates in DiscMate settings. The app in the downloadable ZIP is ad hoc signed and has not been notarized by Apple. If macOS prompts on first launch, follow Apple’s instructions for opening an individual app. [Downloads and checksums](https://github.com/loprx/discmate/releases) · [Apple’s instructions](https://support.apple.com/102445)

## Build from source

Install the Xcode Command Line Tools, then run the commands below. Tests use local images. The build produces `build/DiscMate.app`.

```sh
zsh test.sh
zsh test.sh --large-iso  # Optional 1.12 GB offline regression
zsh build.sh
```

[Changelog (Chinese)](CHANGELOG.md) · [MIT license](LICENSE)

## Contributing and releases

Branch from the public repository’s `main` branch and open a pull request. Describe the user-visible change in the title, which appears in the release notes. Use `bug` for fixes, `enhancement` or `accessibility` for improvements, and `documentation` for docs. Other pull requests appear under “Other updates”.

After merging the release’s pull requests, tag the release commit on public `main` (for example, `v0.5.2`). GitHub Actions tests, builds and publishes the package, generates release notes from merged pull requests, and updates the Homebrew cask.
