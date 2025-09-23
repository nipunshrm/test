# test
import re
import json
import hashlib
import time
import datetime as dt
import csv
import argparse
import os
from random import uniform  # NEW
from typing import List, Optional, Dict, Any, Iterable, Tuple, Literal

import requests
from bs4 import BeautifulSoup
from pydantic import BaseModel, Field, ValidationError
from urllib.parse import urlparse, urljoin, urlunparse

USE_RENDER = False
DEBUG_SNAP = False

# Tighter timeout to reduce hangs (overridable via --timeout)
SESSION_TIMEOUT = 12
DEFAULT_TIMEOUT = SESSION_TIMEOUT  # NEW

HEADERS = {"User-Agent": "Mozilla/5.0 (compatible; JobScraper/1.3; +https://example.com/bot)"}
SESSION = requests.Session()
SESSION.headers.update(HEADERS)

ROLE_PATTERNS = [
    # Core DS/DA/DE (with common seniority prefixes)
    r"\b(?:(?:sr\.?|senior|staff|principal|lead|junior|jr\.?)\s+)?data\s*analyst(s)?\b",
    r"\b(?:(?:sr\.?|senior|staff|principal|lead|junior|jr\.?)\s+)?data\s*scientist(s)?\b",
    r"\b(?:(?:sr\.?|senior|staff|principal|lead)\s+)?data\s*engineer(s)?\b",

    # Data Science leadership
    r"\b(?:head|director|vp|manager)\s+of\s+data\s*science\b",
    r"\bdata\s*science\s*(?:manager|lead|director|head|vp)\b",

    # ML engineering + variants
    r"\b(?:(?:sr\.?|senior|staff|principal|lead)\s+)?(?:ml|machine\s*learning|ai|gen(?:erative)?\s*ai|llm)\s*engineer(s)?\b",
    r"\b(?:nlp|natural\s*language\s*processing|computer\s*vision|cv|deep\s*learning|recommendation|recommender|search\s*relevance)\s*engineer(s)?\b",
    r"\b(?:mlops|ml\s*ops|model\s*ops|model\s*operations)\s*engineer(s)?\b",
    r"\b(?:platform|infrastructure)\s*engineer\b.*\b(?:ml|machine\s*learning|ai|data)\b",

    # ML/AI science
    r"\b(?:applied|research|decision)\s*scientist(s)?\b",
    r"\b(?:ml|machine\s*learning|ai|gen(?:erative)?\s*ai|llm)\s*scientist(s)?\b",
    r"\bresearch\s*engineer\b.*\b(?:ml|machine\s*learning|ai|llm|nlp|computer\s*vision|deep\s*learning)\b",

    # Analytics / BI
    r"\banalytics\s*engineer(s)?\b",
    r"\b(?:business\s*intelligence|bi)\s*(?:analyst|engineer|developer|architect|manager)s?\b",
    r"\bdata\s*analyst\b.*\b(?:product|marketing|growth|insights?|strategy|risk|fraud|pricing|revenue|operations?)\b",
    r"\b(?:product|marketing|growth|insights?|strategy|risk|fraud|pricing|revenue|operations?)\s+analyst(s)?\b",
    r"\breporting\s*analyst(s)?\b",
    r"\bdata\s*visualization\s*analyst(s)?\b",

    # Data engineering variants
    r"\b(?:analytics|data\s*platform|data\s*infrastructure|data\s*warehouse|big\s*data)\s*engineer(s)?\b",
    r"\b(?:etl|elt)\s*engineer(s)?\b",
    r"\bdata\s*architect(s)?\b",

    # Data/ML leadership (analytics/BI/ML/AI)
    r"\b(?:head|director|vp|manager)\s+of\s+(?:analytics|business\s*intelligence|data\s*analytics)\b",
    r"\b(?:analytics|business\s*intelligence|data\s*analytics)\s*(?:manager|lead|director|head|vp)\b",
    r"\b(?:head|director|vp|manager)\s+of\s+(?:ml|machine\s*learning|ai|gen(?:erative)?\s*ai|llm)\b",
    r"\b(?:ml|machine\s*learning|ai|gen(?:erative)?\s*ai|llm)\s*(?:manager|lead|director|head|vp)\b",

    # Quant & stats (optional but helpful)
    r"\bquant(?:itative)?\s*analyst(s)?\b",
    r"\bstatistician(s)?\b",
]
ROLE_REGEX = re.compile("|".join(ROLE_PATTERNS), re.I)

# Detect common "Search jobs" CTAs on career pages
CAREER_CTA_RE = re.compile(
    r"(search jobs|view all jobs|find jobs|open positions|search openings|search careers|join our team)",
    re.I
)

WORK_TYPE_WORDS: Dict[str, str] = {
    "remote": "remote",
    "hybrid": "hybrid",
    "on-site": "onsite",
    "onsite": "onsite",
    "work from home": "remote",
    "wfh": "remote",
}

REQ_BULLET_SELECTORS = [
    "ul li", ".job-requirements li", ".requirements li", ".qualifications li", ".responsibilities li"
]
TITLE_SELECTORS = ["h1", ".job-title", "h1.job-title", "h1.title", "[data-testid=job-title]"]
LOC_SELECTORS = [".location", "[data-testid=location]", ".job-location", "[data-qa=location]"]
DESC_SELECTORS = [".job-description", "#job-description", ".description", ".content", "[data-qa=job-description]"]

class Job(BaseModel):
    source_company: str
    source_url: str
    job_title: Optional[str] = None
    location: Optional[str] = None
    experience_required: Optional[str] = None
    work_type: Optional[Literal["onsite", "hybrid", "remote"]] = None
    deadline: Optional[str] = None
    requirements: List[str] = Field(default_factory=list)
    posted_at: Optional[str] = None
    collected_at: str

def ensure_dirs(base_out: str):
    os.makedirs(os.path.join(base_out, "valid"), exist_ok=True)
    os.makedirs(os.path.join(base_out, "rejected"), exist_ok=True)
    if DEBUG_SNAP:
        os.makedirs("out/debug", exist_ok=True)

def debug_save(name: str, html: Optional[str]):
    if not DEBUG_SNAP or not html:
        return
    path = os.path.join("out", "debug", re.sub(r"[^a-z0-9]+", "-", name.lower())[:80] + ".html")
    with open(path, "w", encoding="utf-8") as f:
        f.write(html)

def domain_company(url: str) -> str:
    d = urlparse(url).netloc
    parts = d.split(".")
    return parts[-2].capitalize() if len(parts) >= 2 else d

def safe_text(el):
    try:
        return re.sub(r"\s+", " ", el.get_text(" ", strip=True)) if el else None
    except Exception:
        return None

def title_matches(text: str) -> bool:
    return bool(ROLE_REGEX.search(text or ""))

def guess_work_type(text: str) -> Optional[str]:
    t = (text or "").lower()
    for k, v in WORK_TYPE_WORDS.items():
        if k in t:
            return v
    return None

# ---------- Robust soup builder (avoids lxml namespace crash) ----------
def make_soup(html: str) -> BeautifulSoup:
    if html is None:
        html = ""
    html = html.replace("\x00", "")
    try:
        return BeautifulSoup(html, "lxml")
    except Exception:
        return BeautifulSoup(html, "html.parser")

# ---------- HTTP with retries/jitter ----------
def http_get(url: str, timeout: Optional[float] = None, tries: int = 3) -> Optional[requests.Response]:
    t = timeout or DEFAULT_TIMEOUT
    for attempt in range(1, tries + 1):
        try:
            r = SESSION.get(url, timeout=t, allow_redirects=True)
            if r.status_code in (429, 500, 502, 503, 504):
                time.sleep(min(6, 0.6 * attempt + uniform(0, 0.6)))
                continue
            if r.status_code >= 400:
                return None
            return r
        except Exception:
            time.sleep(min(6, 0.6 * attempt + uniform(0, 0.6)))
    return None

def fetch(url: str) -> Optional[str]:
    r = http_get(url)
    return r.text if r else None

def render_html(url: str) -> Optional[str]:
    if not USE_RENDER:
        return None
    try:
        from playwright.sync_api import sync_playwright
    except Exception:
        return None
    try:
        with sync_playwright() as p:
            browser = p.chromium.launch(headless=True)
            page = browser.new_page()
            page.goto(url, timeout=60000)
            page.wait_for_load_state("networkidle")
            html = page.content()
            browser.close()
            return html
    except Exception:
        return None

# -------- URL canonicalization + normalization (fixes google careers dupes) --------
def _normalize_joined_link(u: Optional[str]) -> Optional[str]:
    if not u:
        return u
    u = re.sub(r"(jobs/results/){2,}", "jobs/results/", u)  
    u = re.sub(r"(?<!:)/{2,}", "/", u)  
    return u

def canonicalize(base: str, href: str) -> Optional[str]:
    if not href:
        return None
    if href.startswith("jobs/results/"):  # some portals emit no leading slash
        href = "/" + href
    joined = urljoin(base, href)
    return _normalize_joined_link(joined)

def looks_like_job_link(url: str) -> bool:
    pats = [
        r"/jobs?/",
        # r"/job/+",
        r"/careers?/job",
        r"/position/",
        r"/opening/",
        r"boards?/greenhouse\.io",
        r"boards?/lever\.co",
        r"\.myworkdayjobs\.com",
        r"\.taleo\.net",
        r"\.icims\.com",
        r"smartrecruiters\.com",
        # allow google careers discovery; later we filter to detail links
        r"careers\.google\.com/jobs/results/",
        r"google\.com/about/careers/applications/jobs/results/",
    ]
    return any(re.search(p, url, re.I) for p in pats)

def safe_sleep(sec: float):
    time.sleep(max(0.1, sec + uniform(-0.4, 0.4)))

def parse_json_ld(soup: BeautifulSoup) -> Dict[str, Any]:
    data: Dict[str, Any] = {}

    def first_job(obj: Any) -> Optional[Dict[str, Any]]:
        if isinstance(obj, dict):
            t = obj.get("@type")
            if t == "JobPosting" or (isinstance(t, list) and "JobPosting" in t) or t == "Posting":
                return obj
            if "@graph" in obj and isinstance(obj["@graph"], list):
                for it in obj["@graph"]:
                    hit = first_job(it)
                    if hit:
                        return hit
        if isinstance(obj, list):
            for it in obj:
                hit = first_job(it)
                if hit:
                    return hit
        return None

    for tag in soup.find_all("script", type="application/ld+json"):
        try:
            payload = json.loads(tag.string or "{}")
            hit = first_job(payload)
            if hit:
                return hit
        except Exception:
            continue
    return data

def extract_requirements(soup: BeautifulSoup, fallback_text: str) -> List[str]:
    for sel in REQ_BULLET_SELECTORS:
        items = [safe_text(li) for li in soup.select(sel)]
        items = [i for i in items if i and len(i) > 3]
        if len(items) >= 3:
            return items[:5]
    text = fallback_text or soup.get_text(" ", strip=True)
    candidates = re.split(r"[\nâ¢\-â]\s+", text)
    items = [c.strip() for c in candidates if 10 < len(c.strip()) < 200]
    return items[:5]

DATE_RE = re.compile(r"^\d{4}-\d{2}-\d{2}$")

def normalize_date(s: Optional[str]) -> Optional[str]:
    if not s:
        return None
    s = s.strip()
    # ISO date like 2025-09-17T14:22:10Z
    m_iso = re.match(r"(\d{4})-(\d{2})-(\d{2})[T ]", s)
    if m_iso:
        y, mo, da = m_iso.groups()
        return f"{y}-{mo}-{da}"
    m = re.search(r"(\d{4})[-/.](\d{1,2})[-/.](\d{1,2})", s)
    if m:
        y, mo, da = m.groups()
        try:
            return f"{int(y):04d}-{int(mo):02d}-{int(da):02d}"
        except Exception:
            return None
    if DATE_RE.match(s):
        return s
    return None

NAVY = {"about","benefits","culture","values","inclusion","belonging","hiring process","early talent","veteran","brands","our workplace"}

def clean_requirements(reqs: List[str]) -> List[str]:
    out: List[str] = []
    for r in reqs:
        t = (r or "").strip()
        if len(t) < 20:
            continue
        if sum(w in t.lower() for w in NAVY) >= 2:
            continue
        out.append(t)
    return out or reqs

def validate_job(job: Job) -> Tuple[List[str], List[str]]:
    # HARD errors for missing title and title-role mismatch; other checks warn.
    warnings: List[str] = []
    errors: List[str] = []

    if not job.source_url:
        errors.append("missing source_url")

    if not job.job_title:
        errors.append("missing job_title")

    if job.work_type and job.work_type not in {"onsite", "hybrid", "remote"}:
        warnings.append(f"unrecognized work_type: {job.work_type}")

    if job.posted_at:
        norm = normalize_date(job.posted_at)
        if norm:
            if norm != job.posted_at:
                warnings.append(f"posted_at normalized -> {norm}")
            job.posted_at = norm
        else:
            warnings.append(f"unrecognized posted_at format: {job.posted_at}")
            job.posted_at = None

    if job.deadline:
        norm = normalize_date(job.deadline)
        if norm:
            if norm != job.deadline:
                warnings.append(f"deadline normalized -> {norm}")
            job.deadline = norm
        else:
            warnings.append(f"unrecognized deadline format: {job.deadline}")
            job.deadline = None

    # HARD requirement: title must match target roles
    title_ok = ROLE_REGEX.search(job.job_title or "")
    if not title_ok:
        errors.append("title does not match target roles")

    return warnings, errors

def clean_url(u: str) -> str:
    if not u:
        return u
    u = u.strip()
    u = re.sub(r"[;,\s]+$", "", u)
    return u

KNOWN_CAREER_OVERRIDES: Dict[str, List[str]] = {
    "amazon": ["https://www.amazon.jobs/en/"],
    "apple": ["https://jobs.apple.com/en-us/search"],
    "microsoft": ["https://jobs.careers.microsoft.com/global/en"],
    "walmart": ["https://careers.walmart.com/"],
    "cvs health": ["https://jobs.cvshealth.com/"],
    "unitedhealth group": ["https://careers.unitedhealthgroup.com/"],
    "jpmorgan chase": ["https://careers.jpmorgan.com/global/en/search-jobs"],
    "costco wholesale": ["https://www.costco.com/jobs.html"],
    "exxon mobil": ["https://jobs.exxonmobil.com/"],
    "alphabet": ["https://careers.google.com/jobs/results/"],
}

# CSV loader tailored to your CSV (company_name, careers_url_guess, website_url)
def read_companies(csv_path: str) -> List[Dict[str, str]]:
    rows: List[Dict[str, str]] = []
    with open(csv_path, newline="", encoding="utf-8") as f:
        reader = csv.DictReader(f, delimiter=",")
        for r in reader:
            rows.append({
                "company_name": (r.get("company_name", "") or "").strip(),
                "website_url": clean_url(r.get("website_url", "") or ""),
                "careers_url_guess": clean_url(r.get("careers_url_guess", "") or ""),
                # Defaults for absent columns
                "careers_url_alternates": "",
                "ats_type_guess": "",
                "confidence": "",
            })
    return rows

def expand_career_urls(row: Dict[str, str]) -> List[str]:
   
    cname = (row.get("company_name") or "").strip().lower()
    guess = clean_url(row.get("careers_url_guess") or "")
    if guess:
        return [guess]
    if cname in KNOWN_CAREER_OVERRIDES and KNOWN_CAREER_OVERRIDES[cname]:
        return [KNOWN_CAREER_OVERRIDES[cname][0]]
    site = clean_url(row.get("website_url") or "")
    return [urljoin(site, "/careers")] if site else []

def detect_ats_from_html(html: str) -> Optional[str]:
    hints = {
        "greenhouse": "greenhouse.io",
        "lever": "lever.co",
        "workday": "myworkdayjobs.com",
        "icims": "icims.com",
        "taleo": "taleo.net",
        "smartrecruiters": "smartrecruiters.com",
        # extra common vendors
        "ashby": "ashbyhq.com",
        "workable": "workable.com",
        "breezy": "breezy.hr",
        "jazzhr": "applytojob.com",
        "pinpoint": "pinpoint.xyz",
        "jobvite": "jobs.jobvite.com",
    }
    lhtml = html.lower()
    for key, needle in hints.items():
        if needle in lhtml:
            return key
    return None

# ---------- ATS-specific + generic link extraction ----------
def extract_links_generic(base_url: str, html: str) -> Iterable[Tuple[str, str]]:
    soup = make_soup(html)
    for a in soup.find_all("a", href=True):
        href = canonicalize(base_url, a["href"])
        text = safe_text(a) or ""
        if not href:
            continue
        if looks_like_job_link(href) or title_matches(text):
            yield href, text

def extract_links_ats(base: str, html: str, domain_hint: str) -> Iterable[Tuple[str, str]]:
    soup = make_soup(html)
    for a in soup.select(f"a[href*='{domain_hint}']"):
        href = canonicalize(base, a["href"])
        t = safe_text(a) or ""
        if href:
            yield href, t

SEARCH_TEXT = re.compile(r"(search jobs|view all jobs|find jobs|open positions|search openings|search careers)", re.I)

def find_search_pages(base_url: str, html: str) -> List[str]:
    soup = make_soup(html)
    hits: List[str] = []
    for a in soup.find_all("a", href=True):
        txt = (a.get_text(" ", strip=True) or "")
        if SEARCH_TEXT.search(txt):
            href = canonicalize(base_url, a["href"])
            if href:
                hits.append(href)
    seen: set = set()
    ordered: List[str] = []
    for u in hits:
        if u not in seen:
            ordered.append(u)
            seen.add(u)
    return ordered

# --- BAD-career-URL checker (more permissive) ---
def is_career_url_bad(career_url: str) -> Tuple[bool, str]:
    
    html = fetch(career_url)
    if not html and USE_RENDER:
        html = render_html(career_url)
    if not html:
        return True, "fetch failed (no HTML)"

    lhtml = html.lower()
    if re.search(r"\b(404|not\s+found|forbidden|access\s+denied|unavailable)\b", lhtml):
        return True, "page error text detected"

    ats = detect_ats_from_html(html)
    if ats:
        return False, f"ATS detected: {ats}"

    if CAREER_CTA_RE.search(lhtml):
        return False, "found 'search jobs' CTA"

    jobish = 0
    soup = None
    try:
        soup = make_soup(html)
        for a in soup.find_all("a", href=True):
            abs_href = canonicalize(career_url, a["href"])
            txt = safe_text(a) or ""
            if not abs_href:
                continue
            if looks_like_job_link(abs_href) or title_matches(txt):
                jobish += 1
                if jobish >= 3:
                    return False, f"{jobish} job-ish links"
    except Exception:
        pass

    if soup:
        try:
            for el in soup.select("a, button"):
                txt = (el.get_text(" ", strip=True) or "").lower()
                if CAREER_CTA_RE.search(txt):
                    href = el.get("href")
                    if canonicalize(career_url, href):
                        return False, "CTA element present"
        except Exception:
            pass

    return True, "no ATS/CTA/job links found"

# --------- Pagination-aware discovery (same-site crawl) ----------
def _same_host(u: str, host: str) -> bool:
    try:
        return urlparse(u).netloc == host
    except Exception:
        return False

def _pager_links(soup: BeautifulSoup, base_url: str) -> List[str]:
    candidates = []
    # rel=next or ânext/more/olderâ UI
    for a in soup.select('a[rel="next"], a[aria-label*="next" i], a[aria-label*="more" i], a[href]'):
        txt = (a.get_text(" ", strip=True) or "").lower()
        if "next" in txt or "older" in txt or "more" in txt or ("rel" in a.attrs and "next" in a.get("rel", [])):
            href = canonicalize(base_url, a.get("href"))
            if href:
                candidates.append(href)
    # simple numeric pager
    for a in soup.select("a[href]"):
        txt = (a.get_text(" ", strip=True) or "")
        if txt.isdigit():
            href = canonicalize(base_url, a.get("href"))
            if href:
                candidates.append(href)
    # dedupe
    seen = set(); out = []
    for u in candidates:
        if u not in seen:
            out.append(u); seen.add(u)
    return out

def _jobish_links_from_page(base_url: str, html: str) -> List[Tuple[str, str]]:
    soup = make_soup(html)
    found = []
    for a in soup.find_all("a", href=True):
        href = canonicalize(base_url, a["href"])
        if not href:
            continue
        text = safe_text(a) or ""
        if looks_like_job_link(href) or title_matches(text):
            found.append((href, text))
    return found

def discover_job_links(career_url: str, ats_hint: Optional[str]) -> List[str]:
    html = fetch(career_url)
    if DEBUG_SNAP:
        debug_save(f"loaded-{career_url}", html)
    if not html:
        rh = render_html(career_url)
        if DEBUG_SNAP:
            debug_save(f"rendered-{career_url}", rh)
        html = rh or ""
        if not html:
            return []

    found: List[Tuple[str, str]] = []

    # 1) ATS-first
    ats = ats_hint or detect_ats_from_html(html)
    if ats:
        ats_domain_map = {
            "greenhouse": "greenhouse.io",
            "lever": "lever.co",
            "workday": "myworkdayjobs.com",
        }
        dom = ats_domain_map.get(ats)
        if dom:
            for href, text in extract_links_ats(career_url, html, dom):
                found.append((href, text))

    # 2) Generic links on landing page
    for href, text in _jobish_links_from_page(career_url, html):
        found.append((href, text))

    # 3) If still light, follow âsearch jobsâ subpages
    if len(found) < 5:
        for sp in find_search_pages(career_url, html)[:3]:
            sh = fetch(sp) or (render_html(sp) if USE_RENDER else None)
            if DEBUG_SNAP:
                debug_save(f"search-{sp}", sh)
            if sh:
                for href, text in _jobish_links_from_page(sp, sh):
                    found.append((href, text))

    # 4) Same-host pagination crawl (e.g., Walmart)
    start_host = urlparse(career_url).netloc
    try:
        soup0 = make_soup(html)
        queue = _pager_links(soup0, career_url)[:5]
    except Exception:
        queue = []
    seen_pages = set([career_url])
    pages_crawled = 0
    MAX_PAGES = 8
    while queue and pages_crawled < MAX_PAGES:
        page_url = queue.pop(0)
        if page_url in seen_pages or not _same_host(page_url, start_host):
            continue
        seen_pages.add(page_url)
        ph = fetch(page_url) or (render_html(page_url) if USE_RENDER else None)
        if DEBUG_SNAP:
            debug_save(f"page-{page_url}", ph)
        if not ph:
            continue
        pages_crawled += 1
        for href, text in _jobish_links_from_page(page_url, ph):
            found.append((href, text))
        try:
            soupP = make_soup(ph)
            for nxt in _pager_links(soupP, page_url):
                if _same_host(nxt, start_host) and nxt not in seen_pages:
                    queue.append(nxt)
        except Exception:
            pass

    # Dedup by normalized URL (drop query/fragment for duping)
    dedup: Dict[str, str] = {}
    for href, text in found:
        pu = urlparse(href)
        norm = urlunparse((pu.scheme, pu.netloc, pu.path, "", "", ""))
        dedup[norm] = href
    return list(dedup.values())

def scrape_detail(url: str) -> Optional[Job]:
    html = fetch(url)
    if not html and USE_RENDER:
        html = render_html(url)
    if DEBUG_SNAP:
        debug_save(f"detail-{url}", html)
    if not html:
        return None

    # Some endpoints return JSON; skip those for now.
    stripped = html.lstrip()
    if stripped.startswith("{") or stripped.startswith("["):
        return None

    soup = make_soup(html)
    jsonld = parse_json_ld(soup)
    title = None; location = None; experience = None
    work_type = None; deadline = None; posted_at = None
    if jsonld:
        title = jsonld.get("title") or jsonld.get("name")
        jl = jsonld.get("jobLocation")
        if isinstance(jl, list) and jl:
            addr = jl[0].get("address", {}) if isinstance(jl[0], dict) else {}
            location = (addr.get("addressLocality") or addr.get("addressRegion") or addr.get("addressCountry"))
        elif isinstance(jl, dict):
            addr = jl.get("address", {})
            location = (addr.get("addressLocality") or addr.get("addressRegion") or addr.get("addressCountry"))
        posted_at = jsonld.get("datePosted")
        valid_through = jsonld.get("validThrough")
        deadline = valid_through[:10] if isinstance(valid_through, str) else None
    if not title:
        for sel in TITLE_SELECTORS:
            el = soup.select_one(sel)
            if el:
                title = safe_text(el); break
    if not location:
        for sel in LOC_SELECTORS:
            el = soup.select_one(sel)
            if el:
                location = safe_text(el); break
    desc_el = None
    for sel in DESC_SELECTORS:
        el = soup.select_one(sel)
        if el:
            desc_el = el; break
    description_text = safe_text(desc_el) if desc_el else soup.get_text(" ", strip=True)
    work_type = guess_work_type(description_text or "") or work_type
    exp_match = re.search(r"(\d+\+?\s*(?:years|yrs))\s*(?:of)?\s*(?:experience|exp)", (description_text or ""), re.I)
    if exp_match:
        experience = exp_match.group(1)
    reqs = clean_requirements(extract_requirements(soup, description_text or ""))
    job = Job(
        source_company=domain_company(url),
        source_url=url,
        job_title=title,
        location=location,
        experience_required=experience,
        work_type=work_type,
        deadline=deadline,
        requirements=reqs,
        posted_at=posted_at[:10] if posted_at else None,
        collected_at=dt.datetime.utcnow().isoformat()
    )
    return job

def save_valid_with_warnings(job: Job, base_out: str, warnings: List[str]) -> str:
    data = json.loads(job.model_dump_json())
    if warnings:
        data["_quality_warnings"] = warnings
    title_slug = re.sub(r"[^a-z0-9]+", "-", (job.job_title or "job").lower())
    company_slug = re.sub(r"[^a-z0-9]+", "-", (job.source_company or "company").lower())
    h = hashlib.md5(job.source_url.encode("utf-8")).hexdigest()[:10]
    path = os.path.join(base_out, "valid", f"{company_slug}{title_slug}{h}.json")
    with open(path, "w", encoding="utf-8") as f:
        json.dump(data, f, ensure_ascii=False, indent=2)
    return path

def save_rejected(job: Job, base_out: str, reason: str) -> str:
    data = json.loads(job.model_dump_json())
    data["_reject_reason"] = reason
    title_slug = re.sub(r"[^a-z0-9]+", "-", (job.job_title or "job").lower())
    company_slug = re.sub(r"[^a-z0-9]+", "-", (job.source_company or "company").lower())
    h = hashlib.md5(job.source_url.encode("utf-8")).hexdigest()[:10]
    path = os.path.join(base_out, "rejected", f"{company_slug}{title_slug}{h}.json")
    with open(path, "w", encoding="utf-8") as f:
        json.dump(data, f, ensure_ascii=False, indent=2)
    return path

def scrape_company_to_files(company_row: Dict[str, str], out_dir: str, per_company_limit: int = 40, dry_run: bool=False):
    company = company_row.get("company_name") or company_row.get("website_url") or "Unknown"
    career_urls = expand_career_urls(company_row)  # Option B: at most one URL
    ats_hint = company_row.get("ats_type_guess") or None

    print(f"\n==> {company} | careers: {len(career_urls)}")
    seen_links: set = set()
    saved, rejected = 0, 0

    for cu in career_urls:
        # Check if the careers URL looks bad; if so, skip
        is_bad, reason = is_career_url_bad(cu)
        if is_bad:
            print(f"  [skip] BAD career URL: {cu}  â {reason}")
            print(f"   Summary {company}: saved=0, rejected=0")
            return 0, 0

        job_links = discover_job_links(cu, ats_hint)
        print(f"  {cu} -> {len(job_links)} target links")
        if dry_run:
            for jl in job_links[:20]:
                print("   -", jl)
            break  # only one URL anyway
        for jl in job_links:
            if jl in seen_links:
                continue
            seen_links.add(jl)
            if saved >= per_company_limit:
                break
            job = scrape_detail(jl)
            if not job:
                rejected += 1
                continue
            job.source_company = company
            try:
                job = Job(**job.model_dump())
            except ValidationError as ve:
                save_rejected(job, out_dir, reason=f"pydantic: {ve.errors()[:2]}")
                rejected += 1
                continue
            warnings, errors = validate_job(job)
            if errors:
                save_rejected(job, out_dir, reason="; ".join(errors))
                rejected += 1
                continue
            save_valid_with_warnings(job, out_dir, warnings)
            saved += 1
            print(f"   â Saved: {job.job_title or '(no title)'} @ {company}" + ("  [warnings]" if warnings else ""))
        break  # Option B: stop after the single portal

    print(f"   Summary {company}: saved={saved}, rejected={rejected}")
    return saved, rejected

def run(csv_path: str, out_dir: str, max_companies: Optional[int], per_company_limit: int, dry_run: bool):
    ensure_dirs(out_dir)
    rows = read_companies(csv_path)
    total_saved, total_rejected = 0, 0
    processed = 0
    for row in rows:
        s, r = scrape_company_to_files(row, out_dir, per_company_limit=per_company_limit, dry_run=dry_run)
        total_saved += s; total_rejected += r
        processed += 1
        if max_companies and processed >= max_companies:
            break
        safe_sleep(1.2)
    print("\n============================")
    print("DONE")
    print(f"Companies processed: {processed}")
    print(f"Valid JSON files:    {total_saved}  (in {os.path.join(out_dir, 'valid')})")
    print(f"Rejected JSON files: {total_rejected} (in {os.path.join(out_dir, 'rejected')})")
    print("============================")

def main():
    global USE_RENDER, DEBUG_SNAP, SESSION_TIMEOUT, DEFAULT_TIMEOUT
    ap = argparse.ArgumentParser(description="Scrape careers -> JSON files (role-matched)")
    ap.add_argument("csv", help="companies.csv")
    ap.add_argument("--out", default="out", help="output folder")
    ap.add_argument("--max-companies", type=int, default=None, help="limit number of companies")
    ap.add_argument("--per-company-limit", type=int, default=200, help="max jobs per company")
    ap.add_argument("--dry-run", action="store_true", help="discover links only (no scraping/files)")
    ap.add_argument("--render", action="store_true", help="use Playwright rendering fallback (chromium)")
    ap.add_argument("--debug", action="store_true", help="save HTML snapshots to out/debug")
    ap.add_argument("--timeout", type=float, default=SESSION_TIMEOUT, help="HTTP timeout per request (seconds)")
    args = ap.parse_args()
    USE_RENDER = args.render
    DEBUG_SNAP = args.debug
    SESSION_TIMEOUT = args.timeout
    DEFAULT_TIMEOUT = SESSION_TIMEOUT
    run(args.csv, args.out, args.max_companies, args.per_company_limit, args.dry_run)

if _name_ == "_main_":
    main()
