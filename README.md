# YasKween Convert

A standalone, offline Windows application for converting, preserving and maintaining ChatGPT conversation archives.

## Download

[Download YasKween Convert](https://github.com/agiletheagile/YasKween-Convert-releases/releases/latest)

## Features

- Convert conversation exports to JSON, HTML, PDF or Markdown.
- Combine multiple exports into a single archive.
- Preserve historical conversations, including deleted and archived chats.
- Reconstruct project organisation.
- Recover images, attachments and other media.
- Browse recovered files through a searchable media index.
- Verify archive integrity.
- Change document formats without reimporting original exports.
- Safely cancel ongoing conversions.
- Put back the previous archive if an update was interrupted while saving.

## Getting started

1. Download the ZIP file from the latest release.
2. Extract it, keeping the files together.
3. Double-click YasKween Convert.exe. The app is not code-signed, so Windows may say "Windows protected your PC": click **More info**, then **Run anyway**.
4. Choose your ChatGPT export and the folder where your archive is kept (or where a new one should be made), then click Next.

No separate Python installation or online account is required.

## Privacy

All processing takes place locally on your computer. The application does not upload your conversations or retrieve external content.

## Requirements

- 64-bit Windows 11 (the app's window uses Microsoft Edge WebView2, which is built into Windows 11)
- Sufficient storage for the archive and temporary processing files

## Important

Always preserve the hidden `.admin` directory within your generated archive. It contains the original conversation records and import history required for future updates and integrity verification.

This application is independently developed and is not affiliated with OpenAI.

## Licence

YasKween Convert is released under the MIT licence; see [LICENSE](LICENSE). It includes third-party components under their own licences, listed in the `Third-party notices` folder of each download.
