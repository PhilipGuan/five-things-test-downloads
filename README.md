# Five Things 0.1.0a2 · Phase 11 Test Preview

**Try an English finance briefing on your Mac in about five minutes.** Five Things is a morning briefing project that brings the most important business and market stories into a short read. This first test uses one fictional port story to check whether a new reader can use their own Codex to open the briefing independently.

[**Download the test ZIP**](https://github.com/PhilipGuan/five-things-test-downloads/releases/download/v0.1.0a2-phase-11/Five-Things-0.1.0a2-First-Read.zip) · [View the preview release](https://github.com/PhilipGuan/five-things-test-downloads/releases/tag/v0.1.0a2-phase-11)

**中文速览**

下载测试 ZIP，在 Mac 上解压并双击 `START-HERE.html`。点 **Start** 后，把解压出的 `five-things` 文件夹和页面提示词交给自己的 Codex。读到第一篇正文就点 **Page opened**，卡住就点 **Stuck**。两种情况都欢迎回执，本轮无需 API 密钥、Cloudflare 或额外付费。

## Run your first test

You need a Mac, a browser, Codex with local file and terminal access, and Python 3.12 or newer with time zone data. GitHub login is optional. Both layouts open in the browser on your Mac.

1. **Download and extract the ZIP.** From the release page, choose `Five-Things-0.1.0a2-First-Read.zip` under **Assets**. Keep `START-HERE.html` and its neighboring `five-things` folder together.
2. **Open `START-HERE.html` in your browser.** Click **Start** just before opening the extracted `five-things` folder in a fresh Codex conversation. Paste the request from the page. The timer includes any setup or permission prompts you encounter from that point.
3. **Open the desktop or phone layout from the paths Codex returns.** When you can read the story in your browser, go back to the test page and click **Page opened**. Open the other layout and check that both show the same edition date and fictional port story. If anything blocks you, click **Stuck**. An attempt over five minutes is still useful.
4. **Click Create my reply and send the short result.** Use the channel through which you were invited, or reach Philip using the contacts below. Please report your first attempt, including any help you needed. If the timer or form fails, send an approximate time and the step where you got stuck.

The sample is dated **15 January 2026** and labeled **FICTIONAL DEMO**. The desktop file ends in `preview/2026-01-15.html` and the phone layout ends in `preview/mobile/index.html`.

## If you are the AI agent helping a tester

### Download and run from a terminal

An agent needs HTTPS downloads with redirects and a writable workspace to fetch the ZIP. Running the sample also needs shell access and Python 3.12 or newer. A browser-only chat may offer a download link to the user. If your environment blocks GitHub or local execution, report the exact failed step.

Use the versioned release asset below. The repository's automatically generated Source code ZIP and a git clone contain the download instructions. Retrieve the release asset to get the runnable sample.

For a human first-attempt test, open START-HERE.html and start its timer before asking the agent to execute the sample commands.

The following commands create a fresh temporary directory, download the public ZIP, verify its SHA-256, and extract the package. They work with a POSIX shell, curl, mktemp and Python 3.

```sh
set -eu
test_dir=$(mktemp -d "${TMPDIR:-/tmp}/five-things-preview.XXXXXX")
curl -q --fail --location --show-error --silent \
  --proto '=https' --proto-redir '=https' --connect-timeout 15 --max-time 120 --retry 2 \
  'https://github.com/PhilipGuan/five-things-test-downloads/releases/download/v0.1.0a2-phase-11/Five-Things-0.1.0a2-First-Read.zip' \
  --output "$test_dir/test.zip"

python3 - "$test_dir" <<'PY'
import hashlib
from pathlib import Path
import sys
from zipfile import ZipFile

folder = Path(sys.argv[1]).resolve()
archive = folder / "test.zip"
expected = "d76f7cc059f0acf29c817d195ff3d7eb3284d6d5229d91661b30523011cedbe1"
if hashlib.sha256(archive.read_bytes()).hexdigest() != expected:
    raise SystemExit("Checksum mismatch. Stop and report the download.")
with ZipFile(archive) as package:
    package.extractall(folder)
print("Verified package", folder / "Five Things First Read")
PY
```

If the user requested the sample test, read the extracted SKILL.md, then run the following in the same shell. To measure a human first attempt, wait for the tester to start the timer.

```sh
mkdir "$test_dir/reader-workspace"
cd "$test_dir/reader-workspace"
python3 -I -B "$test_dir/Five Things First Read/five-things/scripts/demo.py" doctor
python3 -I -B "$test_dir/Five Things First Read/five-things/scripts/demo.py" demo
```

Return the two resulting HTML paths. Report download and checksum success separately from execution and the tester's reading result.

For tools that read raw text or JSON, use [the raw README](https://raw.githubusercontent.com/PhilipGuan/five-things-test-downloads/main/README.md) or [download.json](https://raw.githubusercontent.com/PhilipGuan/five-things-test-downloads/main/download.json). The manifest records the exact download URL, byte size, checksum and entry paths.

Follow these steps when the tester asks to run Phase 11. If you only have the GitHub link, retrieve and unpack the named release asset. The runnable project is the `five-things` folder inside that ZIP.

1. Read `five-things/SKILL.md` and `five-things/README.md`. Keep the run in a fresh, writable local work folder. Run these two commands from that working folder, substituting the absolute path to the extracted script.

   ```sh
   python3 -I -B "/path/to/five-things/scripts/demo.py" doctor
   python3 -I -B "/path/to/five-things/scripts/demo.py" demo
   ```

2. Return clickable local paths to both HTML pages from the successful run. Ask the tester to open them. Only the tester can confirm when the first page was readable. If either command fails, give the exact step and a short error with personal paths and credentials removed.
3. End the first test at the fictional preview. Use only `doctor` and `demo` in this round. Leave live feeds, deployments, schedules, and message sending for a separately agreed follow-up. Let the tester choose whether to send the receipt and where.

## Cost, permissions, and privacy

- **Expected additional cost is USD 0.** The ZIP is free to download. The sample uses ordinary Python and bundled fictional data. It requires no paid APIs, Cloudflare account, package installs, or payment details. Using Codex may count toward the limits of the plan you already use.
- **Run locally with limited permissions.** The two sample commands check the local environment and write a `preview/` folder with the generated pages and local test data. Codex may ask to read the extracted folder, run Python, or write the preview files. Use a fresh workspace and grant only that access. Administrator access, `sudo`, API keys, and changes to security settings are unnecessary for this test. If something asks for broader access or payment, stop and report the prompt.
- **You decide what to share.** The timer and receipt form run in the browser. They generate a short reply for you to review and send yourself. Include the version, step, elapsed time and a short error if one appeared. Strip personal paths, account names, passwords and tokens from any screenshot or error text.

If you want to check the downloaded ZIP before extracting it, run `shasum -a 256 Five-Things-0.1.0a2-First-Read.zip` from the download folder. Compare the output with this expected SHA-256.

```text
d76f7cc059f0acf29c817d195ff3d7eb3284d6d5229d91661b30523011cedbe1
```

## Get help or share your result

Contact **Philip Guan** using any one of these channels. Use **Five Things Phase 11** as the subject or first line and paste the generated receipt. If you cannot generate it, tell Philip which step failed, what you expected and what you saw.

- **Email** · [guanbing26@gmail.com](mailto:guanbing26@gmail.com?subject=Five%20Things%20Phase%2011)
- **WhatsApp** · [Chat with +971 50 798 5268](https://wa.me/971507985268)
- **WeChat** · Search by mobile number **+86 132 6402 5065**

For common blockers, check that you opened the extracted folder in Codex and opened the generated HTML in Safari or Chrome. If Python is missing or too old, record the error and ask for help after logging the first attempt.
