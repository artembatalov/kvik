# kvik
## About
**kvik** is key-value in-memory storage with support of strings, lists, sets, geospatial-indexes and TTL.

## AI Policy
- All changes to the code base are implemented by human,
- All engineering decisions are made by human developer who bear full responsibility for them,
- AI is used exclusively for code review, issue detection, technical analysis, suggestions for improvements.
- AI must not autonomously modify files, create commits, push changes or merge pull requests.

## Vision
- [ ] Architectural clean up,
- [ ] Invariant verification and tests,
- [ ] Performance research (benchmarks).

## Documentation
[Doxygen documentation](https://artembatalov.github.io/kvik)

## Development notes
1. Use clang-format not to think about code style (all git staged files wth listed extensions will be formated):
```bash
clang-format -i $(git ls-files '*.cpp' '*.hpp' '*.h')
```
2. Use Doxygen for generating local documentation:
```bash
doxygen Doxyfile
```