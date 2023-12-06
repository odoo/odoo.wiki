The version of wkhtmltopdf available in Debian/Ubuntu repositories does not support headers and footers (requires patched QT version), so it must be downloaded from the project's page.


# Version status

* ``0.12.0[.*]``: not recommended, minimal supported version as of Odoo 8.
  - Several known issues fixed in 0.12.1.
* **``0.12.1[.*]``**: **recommended** for Odoo 9.0 and earlier ([.deb](https://download.odoo.com/extra/) for Debian jessie, [.deb](https://download.odoo.com/deb/xenial/wkhtmltox-0.12.1_linux-trusty-amd64.deb) for Ubuntu Trusty/Xenial,  [.deb (0.12.3.1)](https://download.odoo.com/deb/bionic/wkhtmltox_0.12.1.3-1~bionic_amd64.deb) for Ubuntu Bionic (18.04)).  
  Known problems:
  - Some rare crashes during layout of multi-page tables (workaround: play with margins and/or dpi settings: 96, 100, 110dpi). Appears to be fixed in 0.12.2, but this version has worse problems.
  - Known exponential memory usage and file descriptors usage when rendering documents with many pages (500+). Workaround: increase fd limit with `ulimit`, remove header/footers (internal layout). Experimental horrible  patch: [split the long table in smaller chunks and use `pyPdf` to merge the pages](https://github.com/odoo-dev/odoo/commits/8.0-report-pagination-sle).
  - **Debian**: no official release of 0.12.1 for Debian. We've built one for Jessie [here](http://nightly.odoo.com/extra/)
* ``0.12.2[.*]``: not recommended.  
  Known problems:
  - `--dpi` parameter [broken](https://github.com/wkhtmltopdf/wkhtmltopdf/issues/2156), causes ugly/broken layout (using `zoom` could be a partial workaround but requires complex ratio computations on win32 due to default dpi)
  - [fails to execute external JS file in header/footer](https://github.com/wkhtmltopdf/wkhtmltopdf/issues/2183)  (Supposedly fixed in 0.12.3)
* ``0.12.3``: not recommended.
  Known problems:
  - `--dpi` parameter still [broken](https://github.com/wkhtmltopdf/wkhtmltopdf/issues/2156), see 0.12.2
* ``0.12.4``: not recommended. Was [announced](https://github.com/wkhtmltopdf/wkhtmltopdf/issues/2156#issuecomment-262456302) to include a fix for the ``--dpi`` bug (see 0.12.2) which [is better than the ``zoom`` workaround](https://github.com/odoo/odoo/pull/16385#issuecomment-297442859), but apparently doesn't work on Linux. Some [users report](https://www.odoo-community.org/groups/contributors-15/contributors-56096?mode=date&date_begin=&date_end=) have tried to use option ``--disable-smart-shrinking`` but it still does not give the exact same result as 0.12.1.  
[Broken on mac OS](https://github.com/wkhtmltopdf/wkhtmltopdf/issues/3241) (fix coming in 0.12.5).

* **``0.12.5-1``**: **recommended for Odoo 10 to 15** or on **older** systems.
  - `--dpi` parameter behaves differently than with 0.12.1. It is however possible to obtain the exact same rendering than with 0.12.1, at the same DPI level, by adding ``--zoom 96/DPI``. For example for the default 90 DPI, add `--zoom 1.0666`.  
    This [workaround is now enabled by default in Odoo 10 and later](https://github.com/odoo/odoo/pull/28864)
  - The ``--disable-smart-shrinking`` option is not necessary and should **not** be used.
  - **Debian**: [official builds](https://github.com/wkhtmltopdf/wkhtmltopdf/releases/tag/0.12.5) for older Debian ranging from Jessy and up to Buster (see discussion [on issue #14127](https://github.com/odoo/odoo/issues/14127) for older builds).
  - The [Odoo 11.0 Docker image](https://github.com/odoo/docker/blob/1bddcda4b2ef30c7443ebe0cae43d17f92aa43cd/11.0/Dockerfile#L35) is based on stretch and uses wkthmltopdf 0.12.5-1. Binary and libs are extracted in `/usr/local/{bin,lib}`.

  - Known problems:
    - `opacity` CSS directive seems [broken](https://github.com/wkhtmltopdf/wkhtmltopdf/issues/4232), can be emulated with RGBA value

* **``0.12.6.1-3``**: **recommended for Odoo 16 and later** and on **newer** systems.
  - `--disable-local-file-access` parameter is enabled by default.
  - **Debian**: [official builds](https://github.com/wkhtmltopdf/packaging/releases/tag/0.12.6.1-3) for Debian and Ubuntu versions starting at Debian 9 Stretch and Ubuntu 16.04 Xenial.
  - The [Odoo 16.0 Docker image](https://github.com/odoo/docker/blob/d98cfdf610867e4d01487913112f12722f3f0513/16.0/Dockerfile#L45) is based on Ubuntu 22.04 "Jammy" and uses wkhtmltopdf 0.12.6-3.