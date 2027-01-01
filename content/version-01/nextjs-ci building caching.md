---
date: 2026-12-28T09:00:00+07:00
title: "CI Build Caching"
group: "Next.js"
sorts: 8
terms: "programming"
owner: Syaqira Putri Hardianti
description: "Next.js menyimpan cache di .next/cache yang dipakai antar-build. Di lingkungan CI, folder ini perlu disimpan antar-build."
---

## General

Next.js menyimpan cache di `.next/cache` yang dipakai antar-build. Di lingkungan CI, folder ini perlu disimpan antar-build.

## Attribute

| Atribut | Nilai |
| --- | --- |
| Folder cache | `.next/cache` |
| Tujuan | Mempercepat build |

Jika tidak dipertahankan, bisa muncul error **No Cache Detected**. Di Vercel, pengaturan ini otomatis.

## Example

### code snippet 1

**GitHub Actions**

```yaml filename="github-actions.yml"
- uses: actions/cache@v4
  with:
    path: |
      ~/.npm
      ${{ github.workspace }}/.next/cache
    # cache baru bila dependensi atau kode sumber berubah
    key: ${{ runner.os }}-nextjs-${{ hashFiles('**/package-lock.json') }}-${{ hashFiles('**/*.js', '**/*.jsx', '**/*.ts', '**/*.tsx') }}
    restore-keys: |
      ${{ runner.os }}-nextjs-${{ hashFiles('**/package-lock.json') }}-
```

### code snippet 2

**GitLab CI**

```yaml filename=".gitlab-ci.yml"
cache:
  key: ${CI_COMMIT_REF_SLUG}
  paths:
    - node_modules/
    - .next/cache/
```

### code snippet 3

**CircleCI**

```yaml filename="circleci-config.yml"
steps:
  - save_cache:
      key: dependency-cache-{{ checksum "yarn.lock" }}
      paths:
        - ./node_modules
        - ./.next/cache
```

### code snippet 4

**AWS CodeBuild**

```yaml filename="buildspec.yml"
cache:
  paths:
    - 'node_modules/**/*'
    - '.next/cache/**/*'
```

### code snippet 5

**Heroku**

```json filename="package.json"
{
  "cacheDirectories": [".next/cache"]
}
```

## Security and Privacy

- Halaman sumber tidak membahas keamanan. Saran penyusun: jangan menyimpan file rahasia (mis. `.env`) di dalam path cache CI.

## Technical Summary

- Cukup pertahankan `.next/cache` (dan cache paket manager bila perlu).
- Kunci cache sebaiknya mengikuti perubahan lockfile.

## Specifications

- Konfigurasi berbentuk YAML atau JSON sesuai penyedia CI.

## Compatibility

| Penyedia CI | Cara |
| --- | --- |
| Vercel | Otomatis |
| CircleCI | `save_cache` |
| Travis CI, GitLab CI, AWS CodeBuild | Blok `cache` |
| GitHub Actions | `actions/cache` |
| Netlify | `@netlify/plugin-nextjs` |
| Bitbucket Pipelines | `definitions.caches` |
| Heroku | `cacheDirectories` |
| Azure Pipelines | Task `Cache@2` |
| Jenkins | Plugin Job Cacher |

## Reference

- Vercel. (n.d.). *How to configure continuous integration (CI) build caching*. Next.js. Diakses 27 Desember 2026, dari https://nextjs.org/docs/app/guides/ci-build-caching
