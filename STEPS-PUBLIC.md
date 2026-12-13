# PUBLIC repo (Rafiullah-1980/car-mechanic-ai-file-) - steps

The package adds `terms.html`, `notices.html`, `privacy-addition.md` and a README. It never touches your live
`knowledge.json`, your `privacy.html` or `license_server.txt` (they are only created if missing, and the package does not contain them).

## Before you push: fill in notices.html
Open `notices.html` in the unzipped package on the phone (or edit it on GitHub afterwards) and replace every [BRACKETED TEXT] in the
"Book" section: title, authors, year, link, licence name, licence link. Do not publish the brackets.

## Method A - Colab push (same token as the private repo; it must include this repo)
Cell 1:
```
!rm -rf pkgpub PUBLIC-repo-FULL*.zip
from google.colab import files
files.upload()
```
Cell 2 (dry run):
```
import os
from google.colab import userdata
os.environ["GITHUB_TOKEN"] = userdata.get("GITHUB_TOKEN")
!unzip -oq PUBLIC-repo-FULL.zip -d pkgpub
!python pkgpub/push_to_github.py Rafiullah-1980/car-mechanic-ai-file-
```
Cell 3 (apply):
```
!python pkgpub/push_to_github.py Rafiullah-1980/car-mechanic-ai-file- --push
```
Do not run this while you are approving rows in the sheet at the same moment: the script only adds files, but keep the repo quiet for a minute.

## Method B - by hand
Repo page > Add file > Upload files > terms.html, notices.html (after editing) > Commit.

## After the push
1. Add the text of `privacy-addition.md` to your existing `privacy.html` (edit on GitHub, pencil icon).
2. Open these in the phone browser and check they load (GitHub Pages must be on: repo Settings > Pages):
   https://rafiullah-1980.github.io/car-mechanic-ai-file-/terms.html
   https://rafiullah-1980.github.io/car-mechanic-ai-file-/notices.html
   https://rafiullah-1980.github.io/car-mechanic-ai-file-/privacy.html
   If your pages use another address, use that style in the Uptodown form.
3. Licence server address: when the Termux tunnel is running, create a file `license_server.txt` containing only the https address
   (no slash at the end). Edit it whenever the tunnel address changes.
