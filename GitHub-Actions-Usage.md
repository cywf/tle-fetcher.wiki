# GitHub Actions Usage  
This page describes how to use the `tle_fetcher.py` script in a CI workflow with GitHub Actions to automatically refresh TLE files on a regular schedule.  

## Nightly Refresh Workflow  
The repository includes a workflow file `.github/workflows/fetch-tles.yml` that runs nightly (03:27 UTC by default) or on manual dispatch. The workflow uses the `schedule` event with POSIX cron syntax ([[Events that trigger workflows](https://docs.github.com/actions/learn-github-actions/events-that-trigger-workflows#:~:text=Events%20that%20trigger%20workflows%20,workflow%20at%20a%20scheduled%20time)](https://docs.github.com/actions/learn-github-actions/events-that-trigger-workflows#:~:text=Events%20that%20trigger%20workflows%20,workflow%20at%20a%20scheduled%20time)), so it always runs on the latest commit of the default branch.  

### Workflow steps  
1. **Checkout code** – Checks out the repository.  
2. **Set up Python** – Installs the specified Python version.  
3. **Public sources refresh** – Runs `python tle_fetcher.py --ids-file ids.txt --source-order celestrak,ivan --timeout 12 --retries 3 --no-name -o "tles/{id}.tle" --quiet` to fetch TLEs from public sources (CelesTrak and Ivan’s API).  
4. **Optional fallback** – If Space‑Track or N2YO credentials are configured as repository secrets (`SPACETRACK_USER`, `SPACETRACK_PASS`, `N2YO_API_KEY`), the workflow runs a second pass to fetch from these sources and verify results.  
5. **Commit changes** – Commits updated `.tle` files in the `tles/` directory only if content has changed, preserving deterministic outputs and avoiding unnecessary commits.  

### Configuring Secrets  
To use Space‑Track and/or N2YO as fallback sources, store your credentials as [[encrypted secrets](https://docs.github.com/en/actions/security-guides/encrypted-secrets)](https://docs.github.com/en/actions/security-guides/encrypted-secrets) in the repository:  

- `SPACETRACK_USER`  
- `SPACETRACK_PASS`  
- `N2YO_API_KEY`  

The workflow masks these secrets to prevent leaking them in logs.  

### Scheduling & Manual Runs  
The schedule is defined using a five‑field POSIX cron string in UTC. For example, the default `'27 3 * * *'` runs at 03:27 UTC every day. You can edit the cron string in `.github/workflows/fetch-tles.yml` to suit your needs ([[Events that trigger workflows](https://docs.github.com/actions/learn-github-actions/events-that-trigger-workflows#:~:text=Events%20that%20trigger%20workflows%20,workflow%20at%20a%20scheduled%20time)](https://docs.github.com/actions/learn-github-actions/events-that-trigger-workflows#:~:text=Events%20that%20trigger%20workflows%20,workflow%20at%20a%20scheduled%20time)). You can also trigger the workflow manually from the “Actions” tab in GitHub.  

### Adding or Removing IDs  
The workflow reads IDs from `ids.txt` in the repository root. To add a new satellite to the refresh queue, append its NORAD ID to `ids.txt` (one ID per line). On the next scheduled run, the workflow will fetch and cache the new TLE in `tles/{id}.tle`.  

### Troubleshooting  
If the workflow fails:  

- Check the Actions tab for logs.  
- Ensure that `ids.txt` contains valid NORAD IDs.  
- Verify that network access to the TLE sources is available.  
- Confirm that optional secrets are correctly configured and not expired.