<h1>Script Overview</h1><p>This page describes the purpose and functionality of the <code>tle_fetcher.py</code> script in the <strong>tle‭fetcher</strong> repository. The script is designed to fetch Two‭Line Element (TLE) data for Earth‭orbiting satellites using multiple public sources. It can be run interactively, in batch mode, or from automated workflows (e.g. GitHub Actions).</p><h2>Features</h2><ul><li><strong>Multi-source fallback</strong>: The script supports several TLE sources – including the <a href="https://tle.ivanstanojevic.me">TLE API</a> (<a href="https://publicapi.dev/tle-api#:~:text=on%20certain%20criteria%2C%20and%20more,%7D%20Search%20for%20Satellites">publicapi.dev</a>), CelesTrak, Space‭Track and N2YO – and will fall back through the configured order if a source fails.</li><li><strong>Validation &amp; caching</strong>: The script validates checksums and catalogue numbers, handles both two-line and three-line formats, and caches results locally (<code>~/.cache/tle-fetcher</code>) to avoid redundant network calls.</li><li><strong>Flexible CLI</strong>: It offers both interactive prompts and a range of command-line options to customize behaviour.</li></ul><h2>Command-line Usage</h2><p>You can run the script directly with Python 3:</p><pre><code>python3 tle_fetcher.py [ID ...] [options]</code></pre><p>Examples:</p><ul><li>Fetch TLE for a single satellite (e.g., the ISS, NORAD ID 25544):</li></ul><pre><code>python3 tle_fetcher.py 25544</code></pre><ul><li>Fetch TLEs for multiple satellites and output them to separate files in the <code>tles/</code> directory:</li></ul><pre><code>python3 tle_fetcher.py 25544 43013 \
  --source-order celestrak,ivan \
  --no-name \
  -o &quot;tles/{id}.tle&quot;</code></pre><ul><li>Use a queue file (e.g., <code>ids.txt</code>) and de‑duplicate IDs:</li></ul><pre><code>python3 tle_fetcher.py --ids-file ids.txt --source-order celestrak,ivan --no-name -o &quot;tles/{id}.tle&quot;</code></pre><h2>Important Options</h2>
Option | Description
-- | --
--ids-file / -f | Path to a newline‑delimited file of NORAD IDs. Lines starting with # and blank lines are ignored.
--source-order | Comma‑separated list specifying which sources to try and in what order (e.g. celestrak,ivan,n2yo,spacetrack).
--verify N | If set to 1 or higher, fetch from additional sources to cross‑validate results.
-o, --output | Pattern for saving each TLE to a file. You can use placeholders like {id}, {name}, and {epoch}.
--no-name | Do not include the satellite name in output files.
--timeout | Timeout (seconds) for network calls.
--retries | Number of retries before giving up on a source.
--quiet | Suppress progress messages for cleaner logs.

<h2>Environment Variables</h2><p>The script can optionally fetch from Space‑Track and N2YO if you set the following environment variables:</p><ul><li><code>SPACETRACK_USER</code> and <code>SPACETRACK_PASS</code> – your Space‑Track credentials.</li><li><code>N2YO_API_KEY</code> – your N2YO API key.</li></ul><p>These variables should be set in your environment or as repository secrets in GitHub Actions. <strong>Never commit your credentials to the repository.</strong></p><h2>Caching</h2><p>Fetched TLEs are cached under <code>~/.cache/tle-fetcher</code>. You can adjust the cache TTL via the <code>--cache-ttl</code> argument (default is 12 hours).</p><h2>Error Handling</h2><ul><li>The script returns a non‑zero exit code if any requested ID fails to fetch.</li><li>Network errors or invalid IDs are reported to stderr.</li></ul># Script Overview  
This page describes the purpose and functionality of the `tle_fetcher.py` script in the **tle‭fetcher** repository. The script is designed to fetch Two‭Line Element (TLE) data for Earth‭orbiting satellites using multiple public sources. It can be run interactively, in batch mode, or from automated workflows (e.g. GitHub Actions).  

## Features  
- **Multi-source fallback**: The script supports several TLE sources – including the [[TLE API](https://tle.ivanstanojevic.me/)](https://tle.ivanstanojevic.me) ([[publicapi.dev](https://publicapi.dev/tle-api#:~:text=on%20certain%20criteria%2C%20and%20more,%7D%20Search%20for%20Satellites)](https://publicapi.dev/tle-api#:~:text=on%20certain%20criteria%2C%20and%20more,%7D%20Search%20for%20Satellites)), CelesTrak, Space‭Track and N2YO – and will fall back through the configured order if a source fails.  
- **Validation & caching**: The script validates checksums and catalogue numbers, handles both two-line and three-line formats, and caches results locally (`~/.cache/tle-fetcher`) to avoid redundant network calls.  
- **Flexible CLI**: It offers both interactive prompts and a range of command-line options to customize behaviour.  

## Command-line Usage  
You can run the script directly with Python 3:  

```
python3 tle_fetcher.py [ID ...] [options]
```  

Examples:  

- Fetch TLE for a single satellite (e.g., the ISS, NORAD ID 25544):  

```
python3 tle_fetcher.py 25544
```  

- Fetch TLEs for multiple satellites and output them to separate files in the `tles/` directory:  

```
python3 tle_fetcher.py 25544 43013 \
  --source-order celestrak,ivan \
  --no-name \
  -o "tles/{id}.tle"
```  

- Use a queue file (e.g., `ids.txt`) and de‑duplicate IDs:  

```
python3 tle_fetcher.py --ids-file ids.txt --source-order celestrak,ivan --no-name -o "tles/{id}.tle"
```  

## Important Options  
| Option | Description |  
|-------|-------------|  
| `--ids-file / -f` | Path to a newline‑delimited file of NORAD IDs. Lines starting with `#` and blank lines are ignored. |  
| `--source-order` | Comma‑separated list specifying which sources to try and in what order (e.g. `celestrak,ivan,n2yo,spacetrack`). |  
| `--verify N` | If set to `1` or higher, fetch from additional sources to cross‑validate results. |  
| `-o`, `--output` | Pattern for saving each TLE to a file. You can use placeholders like `{id}`, `{name}`, and `{epoch}`. |  
| `--no-name` | Do not include the satellite name in output files. |  
| `--timeout` | Timeout (seconds) for network calls. |  
| `--retries` | Number of retries before giving up on a source. |  
| `--quiet` | Suppress progress messages for cleaner logs. |  

## Environment Variables  
The script can optionally fetch from Space‑Track and N2YO if you set the following environment variables:  

- `SPACETRACK_USER` and `SPACETRACK_PASS` – your Space‑Track credentials.  
- `N2YO_API_KEY` – your N2YO API key.  

These variables should be set in your environment or as repository secrets in GitHub Actions. **Never commit your credentials to the repository.**  

## Caching  
Fetched TLEs are cached under `~/.cache/tle-fetcher`. You can adjust the cache TTL via the `--cache-ttl` argument (default is 12 hours).  

## Error Handling  
- The script returns a non‑zero exit code if any requested ID fails to fetch.  
- Network errors or invalid IDs are reported to stderr.