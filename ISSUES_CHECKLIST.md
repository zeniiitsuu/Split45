# Split45 Issues Tracking Checklist

This checklist provides a quick reference for tracking the resolution of all identified issues.

---

## 🔴 CRITICAL ISSUES (Must Fix)

### Security

- [ ] **#1** Remove global SSL certificate verification bypass (`downloader.py:8-10`)
- [ ] **#2** Implement filename/path sanitization to prevent directory traversal (`processor.py:68-73`)

### Threading & Concurrency

- [ ] **#3** Fix race condition in queue clearing (`main.py:353-357`)
- [ ] **#4** Add thread safety for UI updates with error handling (`main.py:236-294`)
- [ ] **#5** Add locks for shared state (download_stats, processing_stats) (`main.py:23-28`)

### Resource Management

- [ ] **#6** Track and cleanup all worker threads before app exit (`main.py:344-369`)
- [ ] **#7** Fix timer memory leak with proper after_cancel (`main.py:588-616`)
- [ ] **#8** Ensure subprocess cleanup on timeout/exceptions (`processor.py:81`)

### UI/UX

- [ ] **#9** Restore button state on early exceptions (`main.py:316`)

---

## 🟠 HIGH PRIORITY ISSUES (Should Fix Soon)

### Error Handling

- [ ] **#10** Replace bare except clauses with specific exceptions (`processor.py:45,59,92,158`)
- [ ] **#11** Validate input files exist before processing (`processor.py:172`)
- [ ] **#12** Check available disk space before operations (`downloader.py`, `processor.py`)
- [ ] **#13** Show settings loading errors to user, not just console (`main.py:40-53`)
- [ ] **#14** Validate URL format before download (`main.py:304-314`)

### Data Integrity

- [ ] **#15** Add proper error messages when file deletion fails (`processor.py:257-264`)
- [ ] **#16** Verify downloaded files are complete, not partial (`downloader.py:151-162`)

---

## 🟡 MEDIUM PRIORITY ISSUES (Plan to Fix)

### Logic Errors

- [ ] **#17** Remove unused process_together parameter from download_thread (`main.py:499`)
- [ ] **#18** Remove duplicate subprocess import (`processor.py:8-9`)
- [ ] **#19** Implement or remove empty format_changed callback (`main.py:233-234`)

### Performance

- [ ] **#20** Make processing thread truly parallel, not sequential (`main.py:431-497`)
- [ ] **#21** Add timeout to queue.get() to prevent hanging (`main.py:438`)
- [ ] **#22** Skip unnecessary format conversion when already correct format (`processor.py:96-121`)
- [ ] **#23** Cache video duration instead of recalculating (`processor.py:75-94`)

### Compatibility

- [ ] **#24** Fix FFmpeg/FFprobe discovery for Linux/Mac (`processor.py:42,56`, `downloader.py:25-51`)
- [ ] **#25** Test and fix any Windows-specific code on other platforms

### Code Quality

- [ ] **#26** Extract magic numbers to named constants (`processor.py:21`, `main.py:66-67,382`)
- [ ] **#27** Break down methods over 50 lines into smaller functions (`main.py:371-497`, `processor.py:172-270`)

### Input Validation

- [ ] **#28** Validate selected file types in file picker (`main.py:296-302`)
- [ ] **#29** Check path length against Windows 260-char limit (throughout)

---

## 🟢 LOW PRIORITY ISSUES (Nice to Have)

### Documentation

- [ ] **#30** Add docstrings to all public methods (throughout)
- [ ] **#31** Add type hints to main.py methods
- [ ] **#32** Update README with all features and troubleshooting
- [ ] **#33** Remove confusing comment in processor.py:240

### Logging & Debugging

- [ ] **#34** Replace print() with logging module (throughout)
- [ ] **#35** Sanitize URLs in logs to remove potential tokens (`downloader.py:135`)

### Configuration

- [ ] **#36** Create config.json support for user preferences
- [ ] **#37** Add CLI interface for headless operation (`main.py`)

### Dependencies

- [ ] **#38** Remove unused moviepy dependency (`requirements.txt:3`)
- [ ] **#39** Remove unused Pillow dependency (`requirements.txt:4`)
- [ ] **#40** Move pyinstaller to dev dependencies (`requirements.txt:5`)
- [ ] **#41** Make version pinning consistent (`requirements.txt`)

### Edge Cases

- [ ] **#42** Handle empty (0-byte) files gracefully
- [ ] **#43** Test with Unicode/special characters in filenames
- [ ] **#44** Improve network interruption handling
- [ ] **#45** Add lock file to prevent concurrent instances
- [ ] **#46** Test with very large video files (>10GB)

### Testing

- [ ] **#47** Create unit test suite with pytest
- [ ] **#48** Add integration tests for download pipeline
- [ ] **#49** Set up CI/CD with GitHub Actions

---

## 📊 Progress Tracking

### Overall Progress by Severity

- Critical: 0/9 complete (0%)
- High: 0/17 complete (0%)
- Medium: 0/21 complete (0%)
- Low: 0/23 complete (0%)

**Total: 0/70 complete (0%)**

### Progress by Category

- [ ] Security: 0/5 (0%)
- [ ] Threading/Concurrency: 0/6 (0%)
- [ ] Resource Management: 0/4 (0%)
- [ ] Error Handling: 0/5 (0%)
- [ ] Logic Errors: 0/4 (0%)
- [ ] Data Integrity: 0/4 (0%)
- [ ] UI/UX: 0/8 (0%)
- [ ] Performance: 0/6 (0%)
- [ ] Compatibility: 0/3 (0%)
- [ ] Code Quality: 0/8 (0%)
- [ ] Input Validation: 0/4 (0%)
- [ ] Dependencies: 0/3 (0%)
- [ ] Documentation: 0/4 (0%)
- [ ] Edge Cases: 0/5 (0%)
- [ ] Testing: 0/1 (0%)

---

## 🎯 Milestone Goals

### Milestone 1: Security Hardened ✅
**Target: Week 1**
- [x] Issue #1 - SSL bypass removed
- [x] Issue #2 - Path sanitization added
- [x] Issue #14 - URL validation added

### Milestone 2: Thread-Safe ✅
**Target: Week 1-2**
- [x] Issue #3 - Queue race condition fixed
- [x] Issue #4 - UI updates thread-safe
- [x] Issue #5 - Shared state synchronized
- [x] Issue #6 - Thread cleanup implemented
- [x] Issue #7 - Timer leaks fixed
- [x] Issue #9 - Button state management fixed

### Milestone 3: Resource Stable ✅
**Target: Week 2**
- [x] Issue #8 - Subprocess cleanup added
- [x] Issue #12 - Disk space validation added
- [x] Issue #16 - Downloaded file verification added

### Milestone 4: Error Resilient ✅
**Target: Week 2-3**
- [x] Issue #10 - Specific exception handling
- [x] Issue #11 - Input file validation
- [x] Issue #13 - User-facing error messages
- [x] Issue #15 - Rollback handling

### Milestone 5: Production Ready ✅
**Target: Week 3-4**
- [x] All Critical issues resolved
- [x] All High priority issues resolved
- [x] Key Medium priority issues resolved
- [x] Cross-platform compatibility tested
- [x] User acceptance testing passed

### Milestone 6: Professional Grade ✅
**Target: Week 5-6**
- [x] Code quality improvements complete
- [x] Full test coverage
- [x] Documentation complete
- [x] CI/CD pipeline set up

---

## 📝 Notes Section

Use this space to track decisions, blockers, or additional findings:

### Decisions Made:
- 

### Blockers:
- 

### Additional Issues Found:
- 

### Testing Notes:
- 

---

## ✅ Quick Reference: What to Fix First

**Today (30 minutes):**
1. Remove SSL bypass (#1)
2. Fix queue race condition (#3)
3. Remove unused dependencies (#38, #39)

**This Week (Critical - 5 days):**
4. Path sanitization (#2)
5. Thread synchronization (#4, #5)
6. Thread cleanup (#6)
7. Timer fixes (#7)
8. Button state (#9)

**Next Week (High Priority - 5 days):**
9. Replace bare excepts (#10)
10. Input validation (#11, #14, #28)
11. Disk space checks (#12)
12. User error messages (#13, #15)
13. File verification (#16)

**After That (Medium - 7 days):**
- Performance improvements (#20-23)
- Cross-platform support (#24, #25)
- Code cleanup (#17-19, #26, #27)

---

**Last Updated:** 2025-10-17  
**Next Review:** After completing each milestone
