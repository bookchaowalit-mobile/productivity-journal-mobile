# SPEC-001 บันทึกประจำวันและนั่งสมาธิ (MindSpace)

เกณฑ์รับงานของสิ่งที่ใช้อยู่จริง เขียนย้อนหลัง 2026-12-31 จาก `PRODUCT.md` และการทดสอบที่มี ไม่ได้เพิ่มความต้องการใหม่

ข้อมูลอยู่ในเครื่อง

## เกณฑ์รับงาน (acceptance criteria)

| ข้อ | ต้องเป็นจริง | พิสูจน์ด้วย |
|---|---|---|
| AC-01 | นับถอยหลังจบแล้วบันทึกสถิติ | `Tests/MindSpaceCoreTests/MeditationSessionTests.swift`: "testCountdownCompletesAndRecordsStats" |
| AC-02 | หยุดพัก ทำต่อ และเริ่มใหม่ได้ | `Tests/MindSpaceCoreTests/MeditationSessionTests.swift`: "testPauseResumeAndReset" |
| AC-03 | เปลี่ยนเวลาระหว่างนับไม่ได้ | `Tests/MindSpaceCoreTests/MeditationSessionTests.swift`: "testSelectIsIgnoredWhileRunningOrInvalid" |
| AC-04 | วันต่อเนื่องไม่ขาดจนกว่าจะหมดวันนี้ | `Tests/MindSpaceCoreTests/JournalStatsTests.swift`: "testStreakSurvivesUntilTodaysEntry" |
| AC-05 | บันทึกที่เก็บไว้เดิมยังอ่านได้ | `Tests/MindSpaceCoreTests/MoodAndEntryTests.swift`: "testDecodesTheStoredEntryFormat" |
| AC-06 | ค้นหาแล้วเรียงใหม่สุดก่อน | `Tests/MindSpaceCoreTests/JournalStatsTests.swift`: "testSearchNewestFirst" |

## นอกขอบเขต

การให้คำแนะนำด้านสุขภาพจิต
