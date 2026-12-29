# J0SEC — Wayback URL Collector

A lightweight Bash-based reconnaissance tool that collects archived URLs from the **Internet Archive Wayback Machine** and filters potentially interesting endpoints and files.

J0SEC queries both the target's apex domain and its subdomains, removes duplicate URLs, and separates interesting results into organized output files.

> Built for security research and authorized reconnaissance.

## Features

- Collect archived URLs using the Wayback Machine CDX API.
- Query both:
  - `example.com/*`
  - `*.example.com/*`
- Remove duplicate URLs automatically.
- Identify potentially interesting file extensions and paths.
- Separate results into different output files.
- Display a custom ASCII banner using Python and PyFiglet.
- Simple command-line interface.

## Requirements

Make sure the following dependencies are installed:

- Bash
- Python 3
- PyFiglet
- curl
- grep
- sort
- tee
- awk
- wc

### Install dependencies

```bash
sudo apt update
sudo apt install curl grep coreutils gawk python3 python3-pip
```

Install PyFiglet:

```bash
python3 -m pip install pyfiglet
```

If your system prevents global Python package installation, use a virtual environment:

```bash
python3 -m venv venv
source venv/bin/activate
pip install pyfiglet
```

## Installation

Clone the repository:

```bash
git clone https://github.com/YOUR_USERNAME/J0SEC.git
cd J0SEC
```

Make the Bash script executable:

```bash
chmod +x j0sec.sh
```

### Project structure

```text
J0SEC/
├── j0sec.sh
├── j0sec.py
└── README.md
```

## Usage

Run the script:

```bash
./j0sec.sh
```

You will be prompted to enter a domain:

```text
Domain (example.com):
```

Or provide the target directly:

```bash
./j0sec.sh example.com
```

You can also provide a URL:

```bash
./j0sec.sh https://example.com
```

## Output

J0SEC automatically creates an output directory for each target.

Example:

```text
example.com_wayback/
├── all-urls.txt
├── interesting-original.txt
├── interesting-extra-paths.txt
└── interesting-all.txt
```

| File | Description |
|---|---|
| `all-urls.txt` | All unique archived URLs collected from Wayback Machine. |
| `interesting-original.txt` | URLs matching the configured file-extension patterns. |
| `interesting-extra-paths.txt` | URLs matching potentially interesting paths and filenames. |
| `interesting-all.txt` | Combined and deduplicated interesting results. |

## How It Works

1. Accepts a domain from the command line or interactive input.
2. Normalizes the supplied domain.
3. Queries the Wayback Machine CDX API for the apex domain and subdomains.
4. Collects original archived URLs.
5. Removes duplicate entries.
6. Applies regular expressions to identify potentially interesting URLs.
7. Saves the results into organized text files.

## Important Notes

- Archived URLs are historical records. They do not necessarily represent currently accessible resources.
- A matching URL does not automatically indicate a vulnerability.
- Review results manually before testing.
- Use this tool only against domains you own or are explicitly authorized to assess.
- The tool does not perform vulnerability exploitation or automatically access discovered sensitive files.

## Disclaimer

J0SEC is intended for educational purposes and authorized security testing only.

The author is not responsible for any misuse or damage caused by this tool.

---

**J0SEC** — Reconnaissance starts with information.