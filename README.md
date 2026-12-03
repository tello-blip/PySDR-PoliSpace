# PySDR

<p align="center">
  <img width="200" src="https://raw.githubusercontent.com/777arc/PySDR/master/_images/fft_logo_wide.gif" />
</p>

[PySDR: A Guide to SDR and DSP using Python](https://pysdr.org) is a guide to software-defined radio (SDR) and RF signal processing using Python code examples, live at https://pysdr.org.  It is a free online textbook that provides a gentle introduction to wireless communications and SDR using an abundance of diagrams, animations, and code examples. From FFTs to filters to digital modulation to receiving and transmitting from SDRs in Python, PySDR has you covered!  This repo specifically contains the source content used to generate the textbook, including the body text and Python scripts to generate the figures.  For questions/comments/suggestions feel free to submit an issue at the top of this page, or if you want to propose a change to the textbook (e.g. fix or improvement), you can use a Pull Request.  Those who submit valuable feedback/fixes be permanently added to the acknowledgments section.  Not good at Git but have changes to suggest?  Feel free to email Marc at marc@pysdr.org.

You can also support PySDR through the [PySDR Patreon page](https://www.patreon.com/c/PySDR) or a [one-time donation](https://www.paypal.com/donate/?hosted_button_id=FH3LQCJRUVPWL).

## Building

Note that the website is now automatically built and deployed with each push/merge into master branch, using the GitHub action [build-and-deploy.yml](https://github.com/777arc/PySDR/blob/master/.github/workflows/build-and-deploy.yml), which uploads the built site to Cloudflare Pages (project `pysdr`) with wrangler.  The build has to happen in the GitHub action rather than Cloudflare's own build system because it needs texlive/ghostscript/enchant.  To deploy by hand after building locally, run `npx wrangler pages deploy` from the repo root (settings come from [wrangler.toml](https://github.com/777arc/PySDR/blob/master/wrangler.toml)).

For testing changes to the textbook locally, you can build using the following steps:

### Ubuntu/Debian

Look at `.github/workflows/build-and-deploy.yml` and run the apt/pip installs, then:

```bash
make html
make html-fr
make html-nl
make html-ukraine
make html-zh
make html-ja
```

In _build there should be an index.html that represents the main page of the English site

Note: on one machine I had to add `~/.local/bin` to PATH

### Windows

Install Python 3.11, [MiKTeX](https://miktex.org/howto/install-miktex), and the
64-bit version of [Ghostscript](https://ghostscript.com/releases/gsdnld.html).
Enable automatic installation of missing packages in MiKTeX. Add the MiKTeX
and Ghostscript `bin` directories to `PATH` if the installers did not do so.
Open a new PowerShell terminal in the repository and check that Sphinx's TikZ
extension will be able to find both programs:

```powershell
Get-Command pdflatex.exe, gswin64.exe
```

Create the virtual environment and build the English HTML:

```powershell
py -3.11 -m venv .venv311
.\.venv311\Scripts\python.exe -m pip install -r requirements.txt
.\.venv311\Scripts\python.exe -m sphinx.cmd.build -b html . _build
```

If `.venv311` already exists and its `python.exe` reports Python 3.11, start
with the dependency installation command. The first build may take longer
while MiKTeX downloads packages. Open `_build/content/filters.html` to check
the rendered filter diagrams.

Test the javascript part with the following to avoid CORS errors:
```powershell
.\.venv311\Scripts\python.exe -m http.server --directory _build
```

## Creating a PDF Export

Not fully working yet due to animated gifs, they all need to be removed for this to not error out:

```
sudo apt-get install -y latexmk
sphinx-build -b latex . _build/latex
make latexpdf
```

## Misc

Ideas for future chapters:

* Equalization, would be the last step needed to finish the end-to-end communications link
* OFDM, simulating OFDM and CP, show via Python how it turns freq selective fading into flat fading
* How to create real-time SDR apps with GUIs in Python using pyqt and pyqtgraph, or even just matplotlib with updating
* Python code that lets the Pluto (or RTL-SDR) act as an FM receiver, like with sound output
* End-to-end example that shows how to detect start of packet and other concepts not covered in RDS chapter
* Intro to radar

<a rel="license" href="http://creativecommons.org/licenses/by-nc-sa/4.0/"><img alt="Creative Commons License" style="border-width:0" src="https://i.creativecommons.org/l/by-nc-sa/4.0/88x31.png" /></a><br />This work is licensed under a <a rel="license" href="http://creativecommons.org/licenses/by-nc-sa/4.0/">Creative Commons Attribution-NonCommercial-ShareAlike 4.0 Unported License</a>.
