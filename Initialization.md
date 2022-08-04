# MusicPlayerPlus Initialization Times

Test MusicPlayerPlus initialization runs and resulting times.

Commands performed after a fresh install and library creation:

- `mppinit`
- `mppinit import`
- `mppinit metadata` or `mppinit -a metadata`

## Fedora Linux 35 with 10GB library

### Summary

- 10GB library with 700 tracks
- 10 minute import
- 40 minute extraction or 20 minute retrieval
- Approximate 1 hour initialization or 1/2 hour using AcousticBrainz

### System

- **OS**: Fedora Linux 35 (Workstation Edition)
- **CPU**: Intel i7-7700K (8) @ 4.500GHz
- **GPU**: AMD ATI Radeon RX 470/480/570/570X/580/58
- **Memory**: 872MiB / 11909MiB

### Library

**Total size**: 9.5 GiB

- **Tracks**:       704
- **Artists**:       64
- **Albums**:        50
- **Album artists**: 25

### Total elapsed times during mppinit

- **Duplicates**:          0 days 00 hr 04 min 26 sec
- **Import**:              0 days 00 hr 11 min 26 sec
- **Genre retrieval**:     0 days 00 hr 02 min 21 sec
- **Acoustic extraction**: 0 days 00 hr 39 min 27 sec

Using AcousticBrainz rather than computing acoustic analysis with Essentia:

- **Duplicates**:         0 days 00 hr 04 min 23 sec
- **Import**:             0 days 00 hr 08 min 38 sec
- **Genre retrieval**:    0 days 00 hr 02 min 23 sec
- **Acoustic retrieval**: 0 days 00 hr 16 min 04 sec
