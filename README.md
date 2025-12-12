# save as fetch_mobywatel_dane.py
# Требования: pip install requests

import requests
import os
from urllib.parse import urljoin

BASE = "https://api.dane.gov.pl/1.4/"
SEARCH_ENDPOINT = urljoin(BASE, "resources")  # поиск ресурсов
QUERY = "mobywatel"
OUT_DIR = "mobywatel_data"

os.makedirs(OUT_DIR, exist_ok=True)

def search_resources(query, page=1):
    params = {"query": query, "page": page}
    r = requests.get(SEARCH_ENDPOINT, params=params, timeout=15)
    r.raise_for_status()
    return r.json()

def download_url(url, dest_path):
    with requests.get(url, stream=True, timeout=30) as r:
        r.raise_for_status()
        with open(dest_path, "wb") as f:
            for chunk in r.iter_content(chunk_size=8192):
                if chunk:
                    f.write(chunk)

def main():
    print(f"Searching dane.gov.pl for '{QUERY}' ...")
    data = search_resources(QUERY)
    total = data.get("meta", {}).get("total", "unknown")
    print(f"Found {total} results (first page).")

    items = data.get("results", [])
    for i, item in enumerate(items, start=1):
        title = item.get("title") or item.get("name") or "untitled"
        print(f"\n[{i}] {title}")
        resources = item.get("resources") or []
        if not resources:
            print("  (no downloadable resources listed)")
            continue

        for res in resources:
            res_url = res.get("url")
            res_format = (res.get("format") or "").lower()
            print(f"  - resource: {res.get('name') or res_url}  format={res_format}")
            if res_url and res_format in ("csv", "json", "xml"):
                filename = os.path.join(OUT_DIR, f"{safe_filename(title)}.{res_format}")
                try:
                    print(f"    -> downloading to {filename} ...")
                    download_url(res_url, filename)
                    print("    done.")
                except Exception as e:
                    print("    download failed:", e)
            else:
                print("    skipping (not CSV/JSON/XML or no url).")

def safe_filename(s):
    return "".join(c if c.isalnum() or c in "._- " else "_" for c in s).strip()[:200]

if __name__ == "__main__":
    main()
