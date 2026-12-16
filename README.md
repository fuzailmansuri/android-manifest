# LineageOS 24.0 for Nothing Phone (3a) / (3a) Pro (asteroids)

### 1. Initialize LineageOS (needs `git-lfs`)

```bash
repo init -u https://github.com/LineageOS/android.git -b lineage-24.0 --git-lfs
```

### 2. Add the local manifest

```bash
curl -fL --create-dirs -o .repo/local_manifests/asteroids.xml https://raw.githubusercontent.com/fuzailmansuri/android-manifest/lineage-24.0/asteroids.xml
```

### 3. Sync

```bash
repo sync -c -j8 --no-tags
```

### 4. Build

```bash
. build/envsetup.sh
brunch asteroids
```
