@'
# Lab L1 · answers.md (TH)

ชื่อ-สกุล: Sareeya Nakapit
รหัสนักศึกษา: 67121368
ลิงก์ repo: https://github.com/0858819875za-sudo/lab01_profile.git

## Q1 · เครื่องมือ
คุณเจอปัญหาอะไรใน `flutter doctor` และใช้เครื่องมือหรือหน้าเอกสารทางการใดช่วยแก้? (ถ้าไม่มีปัญหา บอกว่าตรวจบรรทัดไหน และบรรทัดนั้นหมายถึงอะไร)
> เจอปัญหา `Unable to locate Android SDK` เนื่องจากไม่ได้ติดตั้ง Android Studio/SDK เต็มรูปแบบ จึงแก้ปัญหาโดยใช้เอกสารทางการของ Flutter และเลือกพัฒนา/รันแอปพลิเคชันผ่านเว็บเบราว์เซอร์ Google Chrome แทน (`flutter run -d chrome`) ซึ่งระบบตรวจสอบยืนยันว่าพร้อมใช้งาน (`[✓] Chrome`)

## Q2 · Reload
Likes เป็น 3 อยู่ `r` และ `R` ทำอะไรกับค่านี้ และเพราะอะไร?
> - **`r` (Hot Reload):** จะคงค่าตัวเลข Likes ไว้ที่ 3 เหมือนเดิม เพราะเป็นการอัปเดตเฉพาะโค้ด UI โดยรักษาสถานะ (State) ปัจจุบันเอาไว้  
> - **`R` (Hot Restart):** จะรีเซ็ตค่า Likes กลับเป็น 0 เพราะเป็นการรีสตาร์ทแอปพลิเคชันใหม่ทั้งหมด ทำให้สถานะในหน่วยความจำถูกล้างค่าเริ่มต้นใหม่

## Q3 · โค้ดและ Git
ทำไม `_likes++` ต้องอยู่ใน `setState`? เลือก commit ของคุณหนึ่งครั้ง (วางข้อความ commit) แล้วบอกว่าเปลี่ยนอะไร
> - **ทำไมต้องอยู่ใน `setState`:** เพราะ `setState` ทำหน้าที่แจ้งเตือนเฟรมเวิร์ก Flutter ว่าข้อมูล (State) มีการเปลี่ยนแปลง และสั่งให้วิดเจ็ตเรนเดอร์หน้าจอใหม่เพื่ออัปเดตตัวเลข Likes ให้แสดงผลบน UI ทันที  
> - **Commit ตัวอย่าง:** `Add profile card UI and Like counter`  
> - **สิ่งที่เปลี่ยน:** แก้ไขไฟล์ `lib/main.dart` โดยเพิ่มโครงสร้างหน้าโปรไฟล์ (ไอคอน, ชื่อ, รหัสนักศึกษา), เพิ่มตัวแปรนับจำนวน Likes และปุ่ม FilledButton สำหรับกดเพิ่มค่า

## ตารางทดสอบ

| ประเภท | input หรือการกระทำ | ผลที่คาดหวัง | ผลจริง |
|---|---|---|---|
| Normal | เปิดแอป | title มีรหัส ไอคอน ชื่อ “Likes: 0” | ผ่าน (Pass) |
| Normal | กด Like หนึ่งครั้ง | “Likes: 1” | ผ่าน (Pass) |
| Boundary | กด Like เร็ว ๆ 20 ครั้ง | “Likes: 20” ไม่มี error | ผ่าน (Pass) |
| Boundary | หมุนจอเป็นแนวนอน | ยังอยู่กลางจอ ไม่ overflow | ผ่าน (Pass) |
| Reload | กด 3 ครั้ง แล้ว r แล้ว R | หลัง r ได้ 3 · หลัง R ได้ 0 | ผ่าน (Pass) |
| Failure | ปิด emulator แล้ว `flutter run` | “No supported devices connected.” | ผ่าน (Pass) |

## การใช้ AI
ใช้ Gemini ช่วยในการเขียนโครงสร้างโค้ด Flutter และแนะนำขั้นตอนการแก้ปัญหาการตั้งค่า Environment

---

# Lab L1 · answers.md (EN)

Name: Sareeya Nakapit
Student ID: 67121368
Repo link: https://github.com/0858819875za-sudo/lab01_profile.git

## Q1 · Tools
What problem did `flutter doctor` show, and which tool or official docs page helped you fix it? (No problem: which line did you check, and what does it mean?)
> It showed `Unable to locate Android SDK`. This was resolved by referring to official Flutter documentation and opting to run and test the application on Google Chrome (`flutter run -d chrome`) since the Chrome toolchain was successfully verified (`[✓] Chrome`).

## Q2 · Reload
Likes is 3. What do `r` and `R` do to this value, and why?
> - **`r` (Hot Reload):** Preserves the Likes value at 3 because it only injects updated UI source code while maintaining the current app state.  
> - **`R` (Hot Restart):** Resets the Likes value back to 0 because it performs a full app restart, clearing the current runtime state.

## Q3 · Code and Git
Why must `_likes++` be inside `setState`? Pick one of your commits (paste its message) and say what it changed.
> - **Why inside `setState`:** It notifies the Flutter framework that the state has changed and triggers a UI rebuild to immediately reflect the updated like count on the screen.  
> - **Commit Example:** `Add profile card UI and Like counter`  
> - **What it changed:** Modified `lib/main.dart` to implement the profile UI layout (avatar icon, name, student ID), state variable for likes, and the interactive Like button.

## Test table

| Type | Input or action | Expected | Actual |
|---|---|---|---|
| Normal | open the app | title with ID, icon, name, “Likes: 0” | Pass |
| Normal | tap Like once | “Likes: 1” | Pass |
| Boundary | tap Like quickly 20 times | “Likes: 20”, no error | Pass |
| Boundary | rotate to landscape | still centred, no overflow | Pass |
| Reload | tap 3 times, then r, then R | after r: 3 · after R: 0 | Pass |
| Failure | close the emulator, then `flutter run` | “No supported devices connected.” | Pass |

## AI use
Used Gemini for coding assistance and troubleshooting environment setup workflows.
