# Folio for Windows

Ask questions about your files, read the cited passages alongside each answer and save useful findings in a notebook. Folio runs document search and AI on your computer. The full installer includes the local runtime, a Qwen3 1.7B chat model and an embedding model.

**[Download the latest Windows installer](https://github.com/ttgrex1/Folio-Releases/releases/latest)** · [All releases](https://github.com/ttgrex1/Folio-Releases/releases)

## Getting started

1. Use a 64-bit Windows 10 or 11 PC with Microsoft Edge WebView2 Runtime. For the bundled model, plan for 8 GB RAM and at least 6 GB of free disk space, plus space for documents, backups and optional models. Performance depends on your hardware.
2. Under **Assets**, choose **Folio-Preview-…-x64.msi** for a first installation. No GitHub account, Python, separate AI service or other release files are needed. Compare the SHA-256 from `Get-FileHash .\Folio-Preview-…-x64.msi` using the actual filename with the release notes.
3. Close any running copy and double-click the MSI. Setup installs for the current Windows account. Open **Folio Preview** from Start or the desktop shortcut.
4. Try the sample library, or select **My library** and add files or a folder. Ask a question, then select a citation to review the original passage. AI can make mistakes. Check important answers against your sources.

## Privacy and connectivity

Your library, extracted text, embeddings and chats stay on your PC. New libraries use encryption tied to your Windows account. Original files and exported conversations have their own protections. Use a password-protected library backup before changing computers.

Local chat and search work offline. Update checks and downloads contact GitHub and its download infrastructure, which receive normal web request information such as your IP address. Optional model downloads contact the model registry separately. Extended AI uses the local model and may include information beyond your documents.

## Updates and Windows trust

Open **Settings → Check for updates** and choose **GitHub Releases** if you previously used a folder. Review the version and notes. Choose **Get installer** and then **Install and close Folio** when ready. Folio verifies the signed release information and the package hash. Let Folio prepare your models and select the smaller update automatically. Keep your existing installation in place.

This preview lacks Windows Authenticode signing. You may see an unknown publisher warning. Setup normally needs no administrator rights, but managed computers may require IT approval or block installation. Follow your organization's policy and contact IT if Windows requests elevation or blocks setup. Do not disable protections.

This repository distributes Windows packages and signed release information. GitHub's automatic source archives contain only the public repository files.
