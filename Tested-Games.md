# Tested Games

This page lists games and URLs that have been verified to work with itch-dl v0.6.4+.

## ✅ Verified Individual Games

These games have been tested and confirmed to download successfully:

### Popular Games
- **Manic Miners** (LEGO Rock Raiders remake) - `https://baraklava.itch.io/manic-miners`
- **HoloCure** - `https://kay-yu.itch.io/holocure`
- **Our Life: Beginnings & Always** - `https://gbpatch.itch.io/our-life`
- **Blooming Panic** - `https://robobarbie.itch.io/blooming-panic`

### Free Games
- **Anxiety** - `https://ncase.itch.io/anxiety`
- **Shift at Midnight** - `https://bunmuen.itch.io/shiftatmidnight`
- **04:01am** - `https://comigo.itch.io/0401am`
- **Summer of '25** - `https://danka-dobric.itch.io/summer-of-25`
- **Hachi: Eight Feet Tall** - `https://ookii-tsuki.itch.io/hachi-eight-feet-tall`
- **Me and I** - `https://triple-dev.itch.io/me-and-i`
- **Haunt of the House** - `https://amine-developer.itch.io/haunt-of-the-house`

## ✅ Verified Creator Pages

These creator pages work and will download all their available games:

- **ncase** - `https://ncase.itch.io` (4 games)
- **bunmuen** - `https://bunmuen.itch.io` (10 games)
- **baraklava** - `https://baraklava.itch.io`

## ✅ Verified Collections

These public collections have been tested:

- **Public Collection by goings** - `https://itch.io/c/215689/public-collection` (5 games)
  - Includes: Barbershop Simulator, Halen, Pet the Pup, Hot Date, A Day in the Life of a Slice of Bread

## ✅ Verified Browse Pages

These browse pages work for bulk downloading:

- **All Games** - `https://itch.io/games`
- **Tools** - `https://itch.io/tools`
- **Game Assets** - `https://itch.io/game-assets`
- **Comics** - `https://itch.io/comics`
- **Books** - `https://itch.io/books`
- **Physical Games** - `https://itch.io/physical-games`
- **Soundtracks** - `https://itch.io/soundtracks`
- **Game Mods** - `https://itch.io/game-mods`
- **Misc** - `https://itch.io/misc`

## ✅ Verified Game Jams

- **GMTK Game Jam 2023** - `https://itch.io/jam/gmtk-2023`

## 📝 Testing Notes

- All tests performed with itch-dl v0.6.4
- Tests used both `--urls-only` and actual downloads
- All individual games downloaded successfully with proper file structure
- Collections and creator pages parsed correctly
- Game jams work but may contain many entries (use with caution)

## 🚫 Known Non-Working URLs

- **Bundles** - Not yet supported (e.g., `https://itch.io/b/123456/bundle-name`)
- **Private Collections** - Only work if you have access
- **Access-restricted games** - Not supported

## 🧪 Help Wanted: Advanced Testing

### 💰 We Need Testers with Paid Games!

**Current limitation**: We've only tested free games so far. We need community help to test:

- **Individual paid games** you own
- **My Purchases** functionality with real purchased games
- **File filtering** with paid game downloads
- **Different file types** from paid games

**How to help**: If you have purchased games on itch.io, please test them with itch-dl and report your results!

### 📦 Bundle Testing Needed

**Current status**: Bundles are marked as "not supported" but we need real-world testing to confirm:

- What errors occur with bundle URLs?
- Do any workarounds exist?
- Are there bundle types that might work?

**How to help**: Try bundle URLs like `https://itch.io/b/1234/bundle-name` and report what happens.

### 🔐 Access-Restricted Games

If you have access to games with special download restrictions, we'd love to know how itch-dl behaves with them.

## 🤝 Contributing Test Results

Found a game that works (or doesn't work) with itch-dl? Please:

1. Test with the latest version
2. Report your findings in the [GitHub Issues](https://github.com/Wal33D/itch-dl/issues) or [Discussions](https://github.com/Wal33D/itch-dl/discussions)
3. Include the exact URL and any error messages
4. **For paid games**: Feel free to anonymize URLs if you're not comfortable sharing game names

### 🛡️ Privacy Note
- Your API key stays with you - never share it
- Only share what you're comfortable with
- Error messages and general results are most helpful

---

**Last Updated**: 2025-07-15 (v0.6.5)