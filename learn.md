# เรียนรู้ `build.zig` แบบละเอียดและนำไปใช้จริง

เอกสารนี้อธิบาย `build.zig` ของโปรเจกต์ `zig-space-invaders` ตั้งแต่พื้นฐาน โดยไม่สมมติว่าผู้อ่านรู้จักระบบ build ของ Zig มาก่อน

## 1. `build.zig` คืออะไร

`build.zig` ไม่ใช่โค้ดเกม และไม่ได้เป็นจุดเริ่มต้นของเกมโดยตรง แต่เป็นไฟล์ที่บอก Zig ว่า:

- source code อยู่ที่ไหน
- ต้องสร้าง executable ชื่ออะไร
- โปรแกรมใช้ module ใดได้บ้าง
- คำสั่ง `zig build run` ต้องทำอะไร
- คำสั่ง `zig build test` ต้องทดสอบอะไร
- ต้อง build สำหรับระบบปฏิบัติการและ CPU แบบใด
- ต้องใช้โหมด Debug หรือ Release

เปรียบเทียบง่าย ๆ:

| สิ่งในโปรเจกต์ | เปรียบเหมือน |
|---|---|
| `src/root.zig` | กฎและความสามารถของเกม |
| `src/main.zig` | คนที่เริ่มเกมและควบคุมลำดับการทำงาน |
| `build.zig` | ใบสั่งประกอบโปรแกรม |
| Zig compiler | ช่างที่ประกอบ source code เป็นโปรแกรม |
| `zig-out/bin` | ที่เก็บโปรแกรมที่ประกอบเสร็จแล้ว |

เมื่อพิมพ์คำสั่งนี้:

```powershell
zig build
```

Zig จะค้นหา `build.zig` แล้วเรียกฟังก์ชัน `build` ภายในไฟล์นั้น

## 2. ภาพรวมโครงสร้างโปรเจกต์นี้

```text
zig-space-invaders/
├── build.zig       กำหนดวิธี build, run และ test
├── build.zig.zon   ข้อมูล package และ dependencies
└── src/
    ├── main.zig    จุดเริ่มทำงานของ executable
    └── root.zig    module ที่เก็บ logic ที่นำกลับมาใช้ได้
```

การเชื่อมต่อของไฟล์มีลักษณะดังนี้:

```text
src/root.zig
     │
     │ ถูกสร้างเป็น module ชื่อ "zig_space_invaders"
     ▼
src/main.zig นำ module ไปใช้ด้วย @import("zig_space_invaders")
     │
     ▼
zig-out/bin/zig_space_invaders.exe
```

## 3. จุดเริ่มต้นของ build script

```zig
const std = @import("std");

pub fn build(b: *std.Build) void {
    // รายละเอียดการ build อยู่ในนี้
}
```

### `@import("std")`

นำ Standard Library ของ Zig เข้ามาใช้ ในที่นี้ต้องการ `std.Build` ซึ่งเป็นเครื่องมือสร้าง build graph

### `pub fn build(...)`

เป็นฟังก์ชันที่ Zig เรียกเมื่อใช้ `zig build`

```zig
b: *std.Build
```

ตัวแปร `b` เป็นเครื่องมือสำหรับประกาศงาน เช่น สร้าง module, compile executable, run และ test

ข้อสำคัญคือคำสั่งอย่าง `b.addExecutable()` ไม่ได้ compile โปรแกรมทันที แต่เพิ่มงานลงใน **build graph** ก่อน จากนั้น Zig จึงเลือกทำเฉพาะงานที่จำเป็น

ตัวอย่างแนวคิด:

```text
run
 └── install
      └── compile executable
```

เพราะ `run` ขึ้นอยู่กับ `install` และ `install` ขึ้นอยู่กับการ compile เมื่อสั่ง `zig build run` Zig จึงทำตามลำดับนี้ให้อัตโนมัติ

## 4. การเลือก target

```zig
const target = b.standardTargetOptions(.{});
```

`target` ระบุว่าโปรแกรมที่สร้างขึ้นจะรันบนเครื่องประเภทใด โดยประกอบด้วยข้อมูลอย่าง:

- ระบบปฏิบัติการ เช่น Windows, Linux หรือ macOS
- สถาปัตยกรรม CPU เช่น x86_64 หรือ ARM

ถ้าไม่ระบุ target Zig จะ build สำหรับเครื่องปัจจุบัน:

```powershell
zig build
```

สามารถดู target ที่ Zig รองรับได้ด้วย:

```powershell
zig targets
```

ตัวอย่างการ cross-compile สำหรับ Linux x86_64:

```powershell
zig build -Dtarget=x86_64-linux
```

การประยุกต์กับเกม: ผู้พัฒนาอาจทำเกมบน Windows แต่ต้องการสร้างไฟล์สำหรับ Linux โดยไม่ต้องย้าย source code ไป build บน Linux

## 5. การเลือก optimization mode

```zig
const optimize = b.standardOptimizeOption(.{});
```

ตัวแปรนี้รับโหมดการ compile จาก command line:

| โหมด | จุดประสงค์ |
|---|---|
| `Debug` | ใช้ระหว่างพัฒนา ตรวจปัญหาง่าย และ compile เร็ว |
| `ReleaseSafe` | เร็วขึ้น แต่ยังคงการตรวจสอบความปลอดภัยหลายอย่าง |
| `ReleaseFast` | เน้นความเร็วในการทำงาน |
| `ReleaseSmall` | เน้นให้ executable มีขนาดเล็ก |

ตัวอย่าง:

```powershell
zig build -Doptimize=ReleaseFast
```

การประยุกต์กับเกม:

- ระหว่างเขียนระบบยิงและ collision ใช้ `Debug`
- เมื่อแจกเกมให้ผู้เล่น อาจใช้ `ReleaseFast`
- ถ้าต้องลดขนาดไฟล์ อาจใช้ `ReleaseSmall`

## 6. การสร้าง module จาก `root.zig`

```zig
const mod = b.addModule("zig_space_invaders", .{
    .root_source_file = b.path("src/root.zig"),
    .target = target,
});
```

### Module คืออะไร

Module คือชุดโค้ดที่ไฟล์หรือโปรแกรมอื่นสามารถ import ไปใช้ได้ เหมาะกับ logic ที่ต้องการแยกออกจากขั้นตอนเปิดโปรแกรม เช่น:

- Player
- Enemy
- Bullet
- การตรวจ collision
- คะแนน
- กฎการชนะและแพ้

ในโปรเจกต์นี้ module มีชื่อว่า:

```text
zig_space_invaders
```

และมีไฟล์รากคือ:

```text
src/root.zig
```

`b.path("src/root.zig")` สร้าง path โดยอ้างอิงจากโฟลเดอร์รากของโปรเจกต์ ไม่ได้อ้างอิงจากตำแหน่งที่ผู้ใช้เปิด terminal

ใน `root.zig` ปัจจุบันมีฟังก์ชันนี้:

```zig
pub fn add(a: i32, b: i32) i32 {
    return a + b;
}
```

คำว่า `pub` ทำให้โค้ดภายนอก module สามารถเรียกฟังก์ชันได้ หากเอา `pub` ออก `main.zig` จะเรียกฟังก์ชันนั้นจากภายนอกไม่ได้

## 7. การสร้าง executable จาก `main.zig`

```zig
const exe = b.addExecutable(.{
    .name = "zig_space_invaders",
    .root_module = b.createModule(.{
        .root_source_file = b.path("src/main.zig"),
        .target = target,
        .optimize = optimize,
        .imports = &.{
            .{ .name = "zig_space_invaders", .module = mod },
        },
    }),
});
```

### `.name`

```zig
.name = "zig_space_invaders"
```

กำหนดชื่อ executable บน Windows จะได้ประมาณนี้:

```text
zig_space_invaders.exe
```

### `.root_source_file`

```zig
.root_source_file = b.path("src/main.zig")
```

บอกว่า source file หลักของ executable คือ `src/main.zig` ซึ่งมีฟังก์ชัน `main` เป็นจุดเริ่มต้นของโปรแกรม

### `.target` และ `.optimize`

```zig
.target = target,
.optimize = optimize,
```

นำค่าที่ผู้ใช้เลือกจาก command line มาใช้กับ executable

### `.imports`

```zig
.imports = &.{
    .{ .name = "zig_space_invaders", .module = mod },
},
```

ส่วนนี้แปลว่า: ภายใน `main.zig` ถ้าพบการ import ชื่อ `zig_space_invaders` ให้เชื่อมไปยังตัวแปร `mod` ที่สร้างจาก `root.zig`

ดังนั้นบรรทัดนี้ใน `main.zig` จึงทำงานได้:

```zig
const zig_space_invaders = @import("zig_space_invaders");
```

ชื่อสามตำแหน่งนี้เกี่ยวข้องกัน:

```zig
b.addModule("zig_space_invaders", ...)
.{ .name = "zig_space_invaders", .module = mod }
@import("zig_space_invaders")
```

ชื่อ import สามารถเปลี่ยนได้ ตัวอย่างเช่น ถ้า build script ใช้:

```zig
.{ .name = "game", .module = mod }
```

ใน `main.zig` ต้องเปลี่ยนเป็น:

```zig
const game = @import("game");
```

## 8. การติดตั้ง executable ลง `zig-out`

```zig
b.installArtifact(exe);
```

บรรทัดนี้ทำให้ executable เป็นผลลัพธ์ของ default build step เมื่อสั่ง:

```powershell
zig build
```

ผลลัพธ์บน Windows จะอยู่โดยทั่วไปที่:

```text
zig-out/bin/zig_space_invaders.exe
```

คำว่า install ใน build system หมายถึงการคัดลอก artifact ไปยัง install prefix ซึ่งค่าเริ่มต้นคือ `zig-out` ไม่ได้หมายถึงการติดตั้งโปรแกรมลง Windows

## 9. การสร้างคำสั่ง `zig build run`

```zig
const run_step = b.step("run", "Run the app");
const run_cmd = b.addRunArtifact(exe);
run_step.dependOn(&run_cmd.step);
run_cmd.step.dependOn(b.getInstallStep());
```

แยกความหมายทีละบรรทัด:

```zig
const run_step = b.step("run", "Run the app");
```

สร้าง top-level step ชื่อ `run` ทำให้ผู้ใช้พิมพ์ `zig build run` ได้ ส่วน `Run the app` เป็นข้อความที่แสดงใน `zig build --help`

```zig
const run_cmd = b.addRunArtifact(exe);
```

สร้างงานที่เปิด executable `exe`

```zig
run_step.dependOn(&run_cmd.step);
```

กำหนดว่าเมื่อเรียก `run` ต้องทำงาน `run_cmd`

```zig
run_cmd.step.dependOn(b.getInstallStep());
```

กำหนดว่าก่อนเปิดโปรแกรม ต้อง build และ install โปรแกรมก่อน

ลำดับจริงคือ:

```text
zig build run
      │
      ▼
compile executable
      │
      ▼
install ลง zig-out/bin
      │
      ▼
เปิด executable
```

## 10. การส่ง command-line arguments

```zig
if (b.args) |args| {
    run_cmd.addArgs(args);
}
```

ส่วนนี้ส่งข้อมูลหลัง `--` ไปให้โปรแกรม เช่น:

```powershell
zig build run -- player-one hard
```

แบ่งออกเป็น:

```text
zig build run       คำสั่งของ build system
--                  จุดแบ่ง
player-one hard     arguments ของเกม
```

`main.zig` ในโปรเจกต์นี้อ่าน arguments แล้วแสดงทีละค่าอยู่แล้ว จึงทดลองคำสั่งด้านบนและดู output ได้ทันที

การประยุกต์กับเกมสามารถใช้ arguments สำหรับ:

- `--fullscreen`
- `--debug-hitbox`
- `--difficulty=hard`
- เลือกฉากสำหรับทดสอบ

หมายเหตุ: build script มีหน้าที่เพียงส่ง argument ส่วน `main.zig` ต้องเขียน logic สำหรับตีความ argument เอง

## 11. ระบบ test

### ทดสอบ module จาก `root.zig`

```zig
const mod_tests = b.addTest(.{
    .root_module = mod,
});

const run_mod_tests = b.addRunArtifact(mod_tests);
```

`b.addTest` สร้าง test executable ที่รวบรวม `test` blocks จาก module ส่วน `b.addRunArtifact` สร้างงานที่รัน test executable นั้น

`root.zig` มี test จริงดังนี้:

```zig
test "basic add functionality" {
    try std.testing.expect(add(3, 7) == 10);
}
```

### ทดสอบ executable จาก `main.zig`

```zig
const exe_tests = b.addTest(.{
    .root_module = exe.root_module,
});

const run_exe_tests = b.addRunArtifact(exe_tests);
```

ส่วนนี้รวบรวม tests จาก root module ของ executable ซึ่งก็คือฝั่ง `main.zig`

### รวม tests เป็นคำสั่งเดียว

```zig
const test_step = b.step("test", "Run tests");
test_step.dependOn(&run_mod_tests.step);
test_step.dependOn(&run_exe_tests.step);
```

เมื่อพิมพ์:

```powershell
zig build test
```

จะเกิดงานสองสาย:

```text
zig build test
      ├── build และ run tests ของ root.zig
      └── build และ run tests ของ main.zig
```

สองงานไม่ได้ขึ้นต่อกัน Zig จึงสามารถทำพร้อมกันได้

## 12. ความแตกต่างระหว่างค่าที่มักสับสน

| คำ | ความหมาย |
|---|---|
| module | ชุดโค้ดที่ import ไปใช้ได้ |
| executable | โปรแกรมที่ระบบปฏิบัติการเปิดได้ |
| artifact | ผลลัพธ์จาก compiler เช่น executable หรือ library |
| step | งานหนึ่งงานในระบบ build |
| dependency ของ step | งานที่ต้องทำก่อนหรือทำร่วมเพื่อให้อีกงานสำเร็จ |
| build graph | แผนผังความสัมพันธ์ของงานทั้งหมด |
| root module | module หลักของ executable หรือ test executable |
| install step | งานนำ artifact ไปวางใน install prefix |

## 13. วิธีประยุกต์: เพิ่ม logic เกมใน `root.zig`

หลักที่เหมาะกับโปรเจกต์นี้คือเก็บ logic ที่ทดสอบได้ไว้ใน `root.zig` แล้วให้ `main.zig` เรียกใช้

ตัวอย่างเพิ่มระบบคะแนนใน `src/root.zig`:

```zig
pub fn scoreForEnemy(enemy_level: u32) u32 {
    return enemy_level * 100;
}

test "enemy score depends on level" {
    try std.testing.expectEqual(@as(u32, 300), scoreForEnemy(3));
}
```

จากนั้นเรียกใน `src/main.zig` ผ่าน module ที่ build script เชื่อมไว้แล้ว:

```zig
const game = @import("zig_space_invaders");

pub fn main(init: std.process.Init) !void {
    _ = init;
    const score = game.scoreForEnemy(3);
    std.debug.print("score = {d}\n", .{score});
}
```

จากนั้นทดลอง:

```powershell
zig build test
zig build run
```

ไม่ต้องแก้ `build.zig` เพราะ `main.zig` เชื่อมกับ `root.zig` อยู่แล้ว

## 14. วิธีประยุกต์: เพิ่ม build option ของเกม

สมมติต้องการเปิด debug mode ผ่านคำสั่ง:

```powershell
zig build run -Dgame-debug=true
```

สามารถเพิ่มใน `build.zig` หลัง `optimize`:

```zig
const game_debug = b.option(
    bool,
    "game-debug",
    "Enable game debugging features",
) orelse false;

const options = b.addOptions();
options.addOption(bool, "game_debug", game_debug);
```

แล้วเพิ่ม module options เข้า root module ของ executable หลังสร้าง `exe`:

```zig
exe.root_module.addOptions("build_options", options);
```

ใน `main.zig` อ่านค่าได้ด้วย:

```zig
const build_options = @import("build_options");

if (build_options.game_debug) {
    std.debug.print("Game debug mode enabled\n", .{});
}
```

ตรวจว่าตัวเลือกปรากฏใน help:

```powershell
zig build --help
```

แนวทางนี้นำไปใช้กับตัวเลือกอย่าง debug hitbox, developer menu หรือ logging ได้ แต่ไม่ควรใช้แทน setting ที่ผู้เล่นต้องเปลี่ยนขณะเกมกำลังทำงาน เพราะ build option ถูกกำหนดตั้งแต่ตอน compile

## 15. วิธีประยุกต์: เพิ่ม top-level step ใหม่

หากต้องการคำสั่งสำหรับตรวจ source code โดยเฉพาะ สามารถสร้าง step เพิ่มได้ เช่น:

```zig
const check_step = b.step("check", "Check whether the app compiles");
check_step.dependOn(&exe.step);
```

จากนั้นใช้:

```powershell
zig build check
```

แนวคิดสำคัญคือ:

1. สร้างงานหรือ artifact ที่ต้องการ
2. สร้าง top-level step ด้วย `b.step`
3. เชื่อมด้วย `dependOn`

## 16. เมื่อใดต้องแก้ `build.zig`

ควรแก้ `build.zig` เมื่อ:

- เพิ่ม dependency หรือ library ใหม่
- เพิ่ม executable อีกตัว เช่น editor หรือ map tool
- เพิ่ม build option
- เพิ่มคำสั่งใหม่ เช่น `check` หรือ `benchmark`
- เพิ่ม asset installation
- เปลี่ยนชื่อ executable
- เปลี่ยน source file หลัก

โดยทั่วไปไม่ต้องแก้ `build.zig` เมื่อ:

- เพิ่มฟังก์ชันใน `root.zig`
- เพิ่ม struct เช่น `Player` หรือ `Enemy`
- แก้ game loop ใน `main.zig`
- เพิ่ม test block ใน module ที่ระบบ test รู้จักอยู่แล้ว

## 17. คำสั่งที่ควรทดลองตามลำดับ

### ดูคำสั่งและ options ทั้งหมด

```powershell
zig build --help
```

### Build แบบ Debug

```powershell
zig build
```

จากนั้นดูไฟล์ใน:

```text
zig-out/bin/
```

### Build และเปิดโปรแกรม

```powershell
zig build run
```

### ส่ง arguments ให้โปรแกรม

```powershell
zig build run -- hello hard-mode
```

### รัน tests ทั้งสองฝั่ง

```powershell
zig build test
```

### Build แบบเน้นความเร็ว

```powershell
zig build -Doptimize=ReleaseFast
```

### ดูรายละเอียดคำสั่ง compiler ที่ build system เรียก

```powershell
zig build --verbose
```

คำสั่ง `--verbose` มีประโยชน์เมื่อ build ไม่ผ่าน เพราะจะแสดงคำสั่ง compiler ที่เกิดขึ้นเบื้องหลัง

## 18. แบบฝึกหัดเพื่อให้เข้าใจจริง

### แบบฝึกหัด 1: เรียกฟังก์ชันข้าม module

1. ดูฟังก์ชัน `add` ใน `root.zig`
2. เรียก `zig_space_invaders.add(5, 8)` ใน `main.zig`
3. แสดงผลด้วย `std.debug.print`
4. รัน `zig build run`

สิ่งที่ได้เรียนรู้: `.imports` เชื่อม `main.zig` กับ module อย่างไร

### แบบฝึกหัด 2: ทำ test ให้ล้มเหลว

เปลี่ยน test ชั่วคราวจาก:

```zig
try std.testing.expect(add(3, 7) == 10);
```

เป็น:

```zig
try std.testing.expect(add(3, 7) == 99);
```

แล้วรัน:

```powershell
zig build test
```

หลังสังเกต error แล้วให้เปลี่ยนกลับ สิ่งที่ได้เรียนรู้คือ `test_step` รวบรวมและรัน test อย่างไร

### แบบฝึกหัด 3: เปลี่ยนชื่อ executable

เปลี่ยน:

```zig
.name = "zig_space_invaders"
```

เป็น:

```zig
.name = "space_game"
```

แล้วรัน `zig build` และตรวจ `zig-out/bin` สิ่งที่ได้เรียนรู้คือ `.name` มีผลกับ artifact อย่างไร

## 19. สรุป `build.zig` ทั้งไฟล์เป็นภาษาคน

ไฟล์นี้สั่ง Zig ว่า:

1. รับ target และ optimization mode จากผู้ใช้
2. สร้าง module ชื่อ `zig_space_invaders` จาก `src/root.zig`
3. สร้าง executable ชื่อ `zig_space_invaders` จาก `src/main.zig`
4. อนุญาตให้ executable import module จาก `root.zig`
5. เมื่อลงมือ build ให้วาง executable ใน `zig-out/bin`
6. สร้างคำสั่ง `zig build run` สำหรับ build และเปิดโปรแกรม
7. ส่ง arguments หลัง `--` ไปยังโปรแกรม
8. สร้าง test executable สำหรับ `root.zig`
9. สร้าง test executable สำหรับ `main.zig`
10. รวมทั้งสองชุดไว้ภายใต้คำสั่ง `zig build test`

แก่นสำคัญที่สุดมีเพียงสามเรื่อง:

```text
module      = โค้ดที่นำไปใช้
executable  = โปรแกรมที่เปิดได้
step        = งานที่สั่งผ่าน zig build
```

เมื่อเข้าใจสามคำนี้ `build.zig` จะอ่านได้เหมือนรายการว่า “สร้างอะไร เชื่อมกับอะไร และจะเรียกงานนั้นด้วยคำสั่งใด”

---

# ส่วนที่ 2: เรียนรู้ `build.zig.zon`

ส่วนแรกอธิบายว่า `build.zig` ใช้กำหนด **วิธีสร้างโปรแกรม** ส่วนนี้จะอธิบาย `build.zig.zon` ซึ่งใช้เก็บ **ข้อมูลประจำตัว รายการ dependency และขอบเขตไฟล์ของ package**

## 20. สรุปความแตกต่างระหว่างไฟล์หลัก

| ไฟล์ | ตอบคำถามว่าอะไร |
|---|---|
| `build.zig.zon` | package นี้คืออะไร ใช้ Zig รุ่นใด ต้องดาวน์โหลดอะไร และประกอบด้วยไฟล์ใด |
| `build.zig` | จะนำ source code และ dependencies มาสร้าง executable, run และ test อย่างไร |
| `src/main.zig` | เมื่อเปิด executable แล้ว โปรแกรมเริ่มทำอะไร |
| `src/root.zig` | มี logic ใดให้ส่วนอื่นนำไปใช้ได้ |

จำสั้น ๆ ได้ว่า:

```text
build.zig.zon = ข้อมูลและวัตถุดิบของ package
build.zig     = วิธีนำวัตถุดิบมาประกอบ
main.zig      = จุดเริ่มทำงานของโปรแกรม
root.zig      = logic ที่นำไปใช้
```

`build.zig.zon` มีบทบาทคล้าย `package.json` ของ Node.js, `Cargo.toml` ของ Rust หรือ `go.mod` ของ Go แต่ใช้รูปแบบข้อมูลของ Zig ที่เรียกว่า **Zig Object Notation (ZON)**

## 21. โครงสร้างปัจจุบันของ `build.zig.zon`

หากตัด comments ออก ไฟล์ของโปรเจกต์นี้เหลือโครงสร้างสำคัญดังนี้:

```zig
.{
    .name = .zig_space_invaders,
    .version = "0.0.0",
    .fingerprint = 0x3f4b0ab79c8a39f9,
    .minimum_zig_version = "0.16.0",
    .dependencies = .{},
    .paths = .{
        "build.zig",
        "build.zig.zon",
        "src",
    },
}
```

เครื่องหมาย `.{ ... }` คือ object literal ของ Zig ภายในประกอบด้วย fields เช่น `.name`, `.version` และ `.dependencies`

## 22. `.name`: ชื่อของ package

```zig
.name = .zig_space_invaders,
```

กำหนดชื่อเริ่มต้นของ package ว่า `zig_space_invaders` ชื่อนี้มีประโยชน์เมื่อโปรเจกต์อื่นนำ package นี้ไปเป็น dependency

อย่าสับสนกับชื่อ executable ใน `build.zig`:

```zig
// build.zig.zon: ชื่อ package
.name = .zig_space_invaders,

// build.zig: ชื่อ executable ที่สร้างออกมา
.name = "zig_space_invaders",
```

ปัจจุบันทั้งสองชื่อเหมือนกัน แต่ไม่จำเป็นต้องเหมือนกัน ตัวอย่างเช่น package อาจชื่อ `.space_game` แต่สร้าง executable ชื่อ `invaders.exe` ได้

## 23. `.version`: เวอร์ชันของ package

```zig
.version = "0.0.0",
```

เป็นเวอร์ชันของโปรเจกต์ ไม่ใช่เวอร์ชันของ Zig โดยมักใช้หลัก Semantic Versioning:

```text
MAJOR.MINOR.PATCH
  1  .  4  .  2
```

| ส่วน | เปลี่ยนเมื่อ |
|---|---|
| `MAJOR` | เปลี่ยนครั้งใหญ่จนผู้ใช้เดิมอาจต้องแก้โค้ด |
| `MINOR` | เพิ่มความสามารถโดยของเดิมยังใช้ได้ |
| `PATCH` | แก้ bug โดยไม่เปลี่ยนวิธีใช้งานหลัก |

ตัวอย่างลำดับเวอร์ชันระหว่างพัฒนาเกม:

```text
0.1.0  เกมรุ่นทดลองแรก
0.2.0  เพิ่มระบบศัตรู
0.2.1  แก้ bug ศัตรูไม่หายเมื่อถูกยิง
1.0.0  รุ่นพร้อมเผยแพร่ครั้งแรก
```

ค่า `0.0.0` ปัจจุบันสื่อว่าโปรเจกต์ยังอยู่ในระยะเริ่มต้นมาก สามารถเปลี่ยนเป็น `0.1.0` เมื่อเริ่มกำหนดเวอร์ชันจริงได้

## 24. `.fingerprint`: รหัสประจำตัวของ package

```zig
.fingerprint = 0x3f4b0ab79c8a39f9,
```

Fingerprint เป็นรหัสประจำตัวถาวรของ package เพราะชื่อ package อาจซ้ำกันได้ Zig จึงใช้ทั้งชื่อและ fingerprint เพื่อแยก package แต่ละตัว

เปรียบเทียบได้ว่า:

```text
name        = ชื่อคน ซึ่งอาจซ้ำกันได้
fingerprint = เลขประจำตัวที่ใช้แยกแต่ละคน
```

กฎใช้งาน:

- โปรเจกต์ปัจจุบันควรเก็บค่าเดิมไว้
- ไม่ควรสุ่มหรือแก้ค่าเองโดยไม่มีเหตุผล
- ถ้า fork package ของผู้อื่นเพื่อสร้าง package ใหม่ที่แยกจากต้นฉบับจริง ๆ จึงค่อยลบ field แล้วให้ Zig สร้าง fingerprint ใหม่

การเปลี่ยน fingerprint โดยไม่ตั้งใจมีผลต่อ identity และความน่าเชื่อถือของ package

## 25. `.minimum_zig_version`: Zig รุ่นต่ำสุดที่รองรับ

```zig
.minimum_zig_version = "0.16.0",
```

หมายความว่า package นี้รองรับ Zig ตั้งแต่รุ่น `0.16.0` ขึ้นไป หากใช้ compiler รุ่นเก่ากว่า ระบบสามารถแจ้งว่าเวอร์ชันไม่รองรับได้ตั้งแต่ต้น

ตรวจสอบ Zig ที่ติดตั้งอยู่ด้วย:

```powershell
zig version
```

อย่าสับสนระหว่างสอง field นี้:

| Field | ความหมาย |
|---|---|
| `.version` | เวอร์ชันของเกมหรือ package ของเรา |
| `.minimum_zig_version` | เวอร์ชันต่ำสุดของ Zig compiler ที่ใช้ build ได้ |

หากในอนาคตนำ API ใหม่ของ Zig 0.17 มาใช้ ก็ควรพิจารณาเปลี่ยนค่า minimum ให้ตรงกับความต้องการจริง

## 26. `.dependencies`: รายการ package ภายนอก

```zig
.dependencies = .{
},
```

Dependencies คือ packages ภายนอกที่โปรเจกต์ต้องใช้ ปัจจุบัน object นี้ว่างอยู่ แสดงว่าโปรเจกต์ยังไม่มี dependency ภายนอก

สำหรับเกม dependencies อาจเป็น library สำหรับ:

- เปิดหน้าต่าง
- วาดภาพและ sprite
- เล่นเสียง
- อ่านไฟล์รูปภาพ
- จัดการ input จาก keyboard หรือ controller

Dependency จากอินเทอร์เน็ตมีโครงสร้างโดยทั่วไปดังนี้:

```zig
.dependencies = .{
    .some_library = .{
        .url = "https://example.com/some-library.tar.gz",
        .hash = "...",
    },
},
```

### `.url`: แหล่งดาวน์โหลด

```zig
.url = "https://example.com/some-library.tar.gz",
```

บอก Zig ว่าสามารถดาวน์โหลด package ได้จากที่ใด

### `.hash`: ยืนยันเนื้อหาที่ถูกต้อง

```zig
.hash = "...",
```

Hash ใช้ยืนยันว่าไฟล์ที่ดาวน์โหลดมาตรงกับ package ที่ผู้พัฒนาคาดหวัง หากข้อมูลใน URL ถูกเปลี่ยนแต่ hash ไม่ตรง Zig จะปฏิเสธ package นั้น

แนวคิดสำคัญคือ URL บอกว่า **ดาวน์โหลดจากไหน** ส่วน hash บอกว่า **ต้องได้เนื้อหาใด**

โดยทั่วไปควรให้ Zig เพิ่ม dependency และคำนวณ hash ให้ด้วยคำสั่ง:

```powershell
zig fetch --save <URL>
```

หลังจาก fetch สำเร็จ Zig จะเก็บ package ใน cache การ build ครั้งต่อไปจึงอาจไม่ต้องใช้อินเทอร์เน็ต

## 27. Local dependency ด้วย `.path`

ถ้า dependency เป็นอีกโปรเจกต์หนึ่งในเครื่อง สามารถใช้ `.path` แทน `.url` และ `.hash`:

```zig
.dependencies = .{
    .my_library = .{
        .path = "../my-library",
    },
},
```

ตัวอย่างโครงสร้างโฟลเดอร์:

```text
Projects/
├── zig-space-invaders/
│   └── build.zig.zon
└── my-library/
    ├── build.zig
    └── build.zig.zon
```

Path จะอ้างอิงจากรากของ package ปัจจุบัน ในตัวอย่าง `../my-library` จึงหมายถึงโฟลเดอร์ที่อยู่ข้าง ๆ `zig-space-invaders`

ข้อควรจำ:

- ใช้ `.url` พร้อม `.hash` สำหรับ package ที่ดาวน์โหลด
- ใช้ `.path` สำหรับ package ที่อยู่ในเครื่อง
- dependency เดียวกันไม่ควรกำหนด `.url` และ `.path` พร้อมกัน

## 28. `.lazy`: ดาวน์โหลดเมื่อจำเป็น

Dependency สามารถมี field นี้ได้:

```zig
.lazy = true,
```

ถ้าเป็น `true` Zig จะยังไม่ดึง dependency จนกว่า build configuration จะเลือกใช้งานจริง เหมาะกับ dependency ที่เป็นทางเลือก

ตัวอย่างแนวคิดสำหรับเกม:

```text
เลือก OpenGL -> ใช้ dependency ของ OpenGL
เลือก Vulkan -> ใช้ dependency ของ Vulkan
```

ผู้ที่เลือก OpenGL จึงไม่จำเป็นต้องดาวน์โหลด package สำหรับ Vulkan หากตั้ง dependency เหล่านั้นเป็น lazy และ `build.zig` เลือกใช้อย่างถูกต้อง

โปรเจกต์เริ่มต้นที่ยังไม่มี optional dependencies ยังไม่จำเป็นต้องใช้ field นี้

## 29. `.paths`: ไฟล์ที่เป็นส่วนหนึ่งของ package

```zig
.paths = .{
    "build.zig",
    "build.zig.zon",
    "src",
},
```

กำหนดขอบเขตของ package ปัจจุบัน ซึ่งประกอบด้วย:

- `build.zig`
- `build.zig.zon`
- ทุกไฟล์ภายใน `src`

รายการนี้มีผลเมื่อคำนวณ hash และเมื่อ package ถูกนำไปใช้หรือเผยแพร่ ไฟล์ที่โปรเจกต์จำเป็นต้องใช้ควรอยู่ในรายการ

สมมติภายหลังเกมมีไฟล์เหล่านี้:

```text
assets/
├── sprites/
├── sounds/
└── fonts/
LICENSE
README.md
```

สามารถเพิ่มได้ดังนี้:

```zig
.paths = .{
    "build.zig",
    "build.zig.zon",
    "src",
    "assets",
    "LICENSE",
    "README.md",
},
```

ข้อสำคัญ: การเพิ่ม `assets` ใน `.paths` ไม่ได้ copy assets ไป `zig-out` อัตโนมัติ มันเพียงทำให้ assets เป็นส่วนหนึ่งของ package หากต้องการติดตั้ง assets ข้าง executable ต้องสร้าง install step ใน `build.zig` เพิ่มอีกส่วนหนึ่ง

## 30. การใช้ dependency ต้องเชื่อมสามชั้น

การเพิ่ม dependency ใน `.zon` เพียงอย่างเดียวยังไม่ทำให้ `main.zig` import ได้ โดยทั่วไปต้องเชื่อมสามชั้น:

```text
build.zig.zon
      │ ประกาศว่าจะเอา package มาจากไหน
      ▼
build.zig
      │ เลือก module จาก package และส่งให้ executable
      ▼
main.zig หรือ root.zig
      │ import และเรียก API
      ▼
โปรแกรมใช้งาน dependency ได้
```

สมมติ `.zon` มี dependency ชื่อ `graphics`:

```zig
.dependencies = .{
    .graphics = .{
        .url = "...",
        .hash = "...",
    },
},
```

ใน `build.zig` ดึง dependency เข้าสู่ build graph:

```zig
const graphics_dep = b.dependency("graphics", .{
    .target = target,
    .optimize = optimize,
});
```

จากนั้นนำ module ของ dependency ไปให้ executable:

```zig
exe.root_module.addImport(
    "graphics",
    graphics_dep.module("graphics"),
);
```

สุดท้ายจึง import ใน `main.zig`:

```zig
const graphics = @import("graphics");
```

ชื่อ module ที่ package ภายนอกเปิดเผยจริงอาจไม่เหมือนชื่อ dependency จึงควรอ่านเอกสารและ `build.zig` ของ package นั้นก่อนนำมาใช้

## 31. `build.zig.zon` ไม่ได้ทำหน้าที่อะไร

ไฟล์นี้ไม่ได้:

- สร้าง executable
- กำหนดว่า `main.zig` อยู่ที่ไหน
- เปิดเกม
- รัน tests
- copy assets ไป `zig-out`
- กำหนด game loop
- ทำให้ dependency import ได้โดยอัตโนมัติ

หน้าที่ข้างต้นเป็นของ `build.zig` หรือ source code

## 32. เมื่อใดต้องแก้ `build.zig.zon`

ควรแก้เมื่อ:

- เปลี่ยนชื่อหรือเวอร์ชันของ package
- เปลี่ยน Zig เวอร์ชันต่ำสุดที่รองรับ
- เพิ่ม อัปเดต หรือลบ dependency
- เพิ่มโฟลเดอร์สำคัญ เช่น `assets` ในขอบเขต package
- เพิ่ม `LICENSE` หรือ `README.md` ที่ต้องการให้ไปพร้อม package

โดยทั่วไปไม่ต้องแก้เมื่อ:

- เพิ่มฟังก์ชันใน `root.zig`
- เพิ่ม enemy หรือ player struct
- แก้ game loop
- เพิ่ม test block ใน source เดิม
- เปลี่ยนข้อความที่โปรแกรมแสดง

## 33. สรุป `build.zig.zon` ปัจจุบันเป็นภาษาคน

ไฟล์ปัจจุบันกำลังบอก Zig ว่า:

1. package ชื่อ `zig_space_invaders`
2. package อยู่ที่เวอร์ชัน `0.0.0`
3. package มี fingerprint ประจำตัว `0x3f4b0ab79c8a39f9`
4. ต้องใช้ Zig ตั้งแต่ `0.16.0` ขึ้นไป
5. ยังไม่มี dependency ภายนอก
6. package ประกอบด้วย `build.zig`, `build.zig.zon` และโฟลเดอร์ `src`

สรุปความสัมพันธ์ครั้งสุดท้าย:

```text
build.zig.zon
  บอกว่า: package คือใคร ต้องใช้ของอะไร และมีไฟล์ใด

build.zig
  บอกว่า: นำไฟล์และ dependencies เหล่านั้นมาสร้างอะไร

src/root.zig
  บอกว่า: มี logic อะไรให้โปรแกรมใช้

src/main.zig
  บอกว่า: เมื่อเปิดโปรแกรมแล้วให้เริ่มทำอะไร
```
