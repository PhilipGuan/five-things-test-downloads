# Five Things test downloads

When a user supplies this repository link, read README.md and download.json. Use download_url from the manifest to retrieve the versioned ZIP with an HTTPS client that follows redirects. Verify sha256, then extract into a fresh writable directory.

The runnable project lives at archive_root/five-things inside the downloaded release asset. Read its SKILL.md. If asked to run the offline sample, run scripts/demo.py doctor and demo using Python 3.12 or newer from a separate working directory, then return the two generated HTML paths.

The cloned repository holds the download instructions. The release asset holds the test project. Use an explicit release asset URL for the sample.

For a timed human test, have the reader open START-HERE.html and press Start before executing the sample. Report unavailable network, filesystem or execution capability and the exact failed step. Follow the user’s scope and the sample’s local permissions. Send feedback only when the user asks you to.
