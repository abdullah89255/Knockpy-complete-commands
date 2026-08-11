# Knockpy-complete-commands
**Knockpy 9.0.0**, here is the complete command/option reference from the current Debian man page. Use these only against domains you own or are authorized to assess. ([Debian Manpages][1])

## 1. See all available options

```bash
knockpy --help
```

or:

```bash
knockpy -h
```

---

# 2. Scan a single domain

Basic:

```bash
knockpy -d example.com
```

Equivalent:

```bash
knockpy --domain example.com
```

If `-d` is supplied without a value, Knockpy can read the domain from stdin. ([Debian Manpages][1])

---

# 3. Scan domains from a file

Create:

```bash
nano domains.txt
```

Example:

```text
example.com
example.org
example.net
```

Run:

```bash
knockpy -f domains.txt
```

or:

```bash
knockpy --file domains.txt
```

The file format is one domain per line. ([Debian Manpages][1])

---

# 4. Reconnaissance

Enable reconnaissance:

```bash
knockpy -d example.com --recon
```

You can also test the individual reconnaissance services:

```bash
knockpy -d example.com --recon --test
```

`--test` is specifically intended to show which recon service fails or returns data. ([Debian Manpages][1])

---

# 5. Subdomain brute-force

```bash
knockpy -d example.com --bruteforce
```

Short form:

```bash
knockpy -d example.com --brute
```

---

# 6. Wildcard DNS testing

```bash
knockpy -d example.com --wildcard
```

This tests whether wildcard DNS is present and exits afterward. ([Debian Manpages][1])

---

# 7. Verbose mode

For a single-domain scan:

```bash
knockpy -d example.com --verbose
```

Shorter:

```bash
knockpy -d example.com -v
```

This gives more detailed checking information. ([Debian Manpages][1])

---

# 8. Exclude unwanted results

You can exclude results based on:

* HTTP status
* response length
* response body

For example:

```bash
knockpy -d example.com --exclude status 404
```

Exclude a response length:

```bash
knockpy -d example.com --exclude length 275
```

You can repeat `--exclude`:

```bash
knockpy -d example.com \
  --exclude status 404 \
  --exclude length 275
```

You can also exclude based on body content:

```bash
knockpy -d example.com --exclude body "Page not found"
```

The documented exclusion types are `status`, `length` (also accepted as `lenght`), and `body`. ([Debian Manpages][1])

---

# 9. Change DNS server

Use Google's DNS:

```bash
knockpy -d example.com --dns 8.8.8.8
```

Cloudflare:

```bash
knockpy -d example.com --dns 1.1.1.1
```

This overrides the saved DNS setting. ([Debian Manpages][1])

---

# 10. Change User-Agent

Specify your own:

```bash
knockpy -d example.com \
  --useragent "Mozilla/5.0"
```

Or let Knockpy use a random User-Agent:

```bash
knockpy -d example.com --useragent random
```

([Debian Manpages][1])

---

# 11. Change timeout

For example, 5 seconds:

```bash
knockpy -d example.com --timeout 5
```

Your screenshot showed:

```text
Timeout : 3.0
```

You can increase it if you have network/DNS timeouts.

---

# 12. Change number of threads

For example:

```bash
knockpy -d example.com --threads 50
```

Your screenshot showed:

```text
Threads : 250
```

For reliability, I'd generally start around:

```bash
--threads 25
```

or:

```bash
--threads 50
```

rather than immediately using very high concurrency.

---

# 13. Specify a wordlist

```bash
knockpy -d example.com \
  --wordlist /path/to/wordlist.txt
```

For example, if you have your own authorized testing wordlist:

```bash
knockpy -d example.com \
  --wordlist ~/wordlists/subdomains.txt
```

`--wordlist` overrides the saved setup. ([Debian Manpages][1])

---

# 14. Silent mode

```bash
knockpy -d example.com --silent
```

This hides progress output.

Useful when scripting.

---

# 15. JSON output

```bash
knockpy -d example.com --json
```

According to the current documentation, `--json` forces silent mode and produces JSON-only output. ([Debian Manpages][1])

For example, save the result:

```bash
knockpy -d example.com --json > result.json
```

Then inspect:

```bash
cat result.json
```

Or:

```bash
jq . result.json
```

---

# 16. Check current Knockpy configuration

This is particularly useful for your API-key setup:

```bash
knockpy --status
```

It displays the effective runtime configuration, including saved setup information. ([Debian Manpages][1])

---

# 17. Interactive setup

Instead of manually configuring everything:

```bash
knockpy --setup
```

The setup interface can save runtime defaults and API keys in Knockpy's local database. ([Debian Manpages][1])

For your situation, this is worth trying.

```bash
knockpy --setup
```

Then:

```bash
knockpy --status
```

---

# 18. Reports

Enter report mode:

```bash
knockpy --report
```

You can also specify a report:

```bash
knockpy --report REPORT
```

The interactive report mode provides options such as viewing, deleting, exporting, searching, and finding findings. ([Debian Manpages][1])

---

# 19. Update web-server version catalog

```bash
knockpy --update-versions
```

This updates Knockpy's local web-server versions catalog. ([Debian Manpages][1])

---

# 20. Check for Knockpy updates

```bash
knockpy --check-update
```

This checks whether a newer Knockpy version is available online. ([Debian Manpages][1])

---

# 21. Useful combinations

### Basic authorized assessment

```bash
knockpy -d example.com --verbose
```

### Recon

```bash
knockpy -d example.com --recon --test
```

### Brute-force discovery

```bash
knockpy -d example.com --bruteforce
```

### Recon + brute-force

```bash
knockpy -d example.com --recon --bruteforce
```

### Custom DNS + timeout

```bash
knockpy -d example.com \
  --dns 1.1.1.1 \
  --timeout 5
```

### Custom wordlist + controlled concurrency

```bash
knockpy -d example.com \
  --bruteforce \
  --wordlist ~/wordlists/subdomains.txt \
  --threads 50
```

### JSON report

```bash
knockpy -d example.com \
  --json > knockpy-result.json
```

### Multiple domains + JSON

```bash
knockpy -f domains.txt --json > results.json
```

### Check configuration

```bash
knockpy --status
```

---

## Complete option cheat sheet

| Option              | Purpose                           |
| ------------------- | --------------------------------- |
| `-h`, `--help`      | Show help                         |
| `-d`, `--domain`    | Scan a domain                     |
| `-f`, `--file`      | Read domains from file            |
| `--recon`           | Reconnaissance                    |
| `--bruteforce`      | Brute-force subdomain discovery   |
| `--brute`           | Alias for brute-force             |
| `--wildcard`        | Test wildcard DNS                 |
| `--exclude`         | Exclude matching results          |
| `--verbose`         | Detailed output                   |
| `--test`            | Test recon services               |
| `--setup`           | Configure Knockpy                 |
| `--report`          | Manage reports                    |
| `--update-versions` | Update web-server version catalog |
| `--check-update`    | Check Knockpy update              |
| `--dns`             | Select DNS server                 |
| `--useragent`       | Set User-Agent                    |
| `--timeout`         | Set timeout                       |
| `--threads`         | Set concurrent workers            |
| `--wordlist`        | Specify wordlist                  |
| `--silent`          | Suppress progress                 |
| `--json`            | JSON output                       |
| `--status`          | Show effective configuration      |

These are the documented **Knockpy 9.0.0** CLI options. ([Debian Manpages][1])

### For your Parrot OS setup

I'd use this workflow:

```bash
knockpy --setup
```

then:

```bash
knockpy --status
```

then test an authorized domain:

```bash
knockpy -d example.com --recon --verbose
```

and save machine-readable results with:

```bash
knockpy -d example.com --json > result.json
```


### 1. Configure the API keys

The easiest method is:

```bash
knockpy --setup
```

Follow the interactive prompts and enter your:

* VirusTotal API key
* Shodan API key

Then verify the saved configuration:

```bash
knockpy --status
```

`--status` displays the effective runtime configuration, including saved setup. ([Debian Manpages][1])

### 2. Test the recon services

Use:

```bash
knockpy -d example.com --recon --test
```

This is particularly useful because `--test` tells Knockpy to test the individual reconnaissance services and indicate which ones return data or fail. ([Debian Manpages][1])

### 3. Run normal reconnaissance

Once the keys are configured:

```bash
knockpy -d example.com --recon
```

For more detailed output:

```bash
knockpy -d example.com --recon --test
```

You don't normally need to provide the API keys on every command—the saved configuration is used by Knockpy.

### 4. If you already put the keys in `.zshrc`

You can also use environment variables:

```bash
export API_KEY_VIRUSTOTAL="YOUR_VT_KEY"
export API_KEY_SHODAN="YOUR_SHODAN_KEY"
```

Then reload:

```bash
source ~/.zshrc
```

Verify without exposing the keys:

```bash
[ -n "$API_KEY_VIRUSTOTAL" ] && echo "VirusTotal: loaded" || echo "VirusTotal: missing"
[ -n "$API_KEY_SHODAN" ] && echo "Shodan: loaded" || echo "Shodan: missing"
```

Then:

```bash
knockpy -d example.com --recon --test
```

### Recommended workflow

```bash
# 1. Configure
knockpy --setup

# 2. Check configuration
knockpy --status

# 3. Test VT/Shodan reconnaissance
knockpy -d example.com --recon --test

# 4. Run reconnaissance
knockpy -d example.com --recon
```



