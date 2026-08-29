# สรุประบบ Build และ Raylib ของโปรเจกต์

เอกสารนี้อธิบายเฉพาะสิ่งที่ใช้ในโปรเจกต์ `zig-space-invaders` ได้แก่ `build.zig`, `build.zig.zon` และการเชื่อม `raylib-zig`

## ภาพรวม

```text
build.zig.zon
  ระบุข้อมูล package และ dependencies
          │
          ▼
build.zig
  เลือก source code และเชื่อม dependencies
          │
          ▼
src/main.zig + src/root.zig
  source code ของโปรแกรม
          │
          ▼
zig-out/bin/zig_space_invaders.exe
```

| ไฟล์ | หน้าที่ |
|---|---|
| `build.zig.zon` | ข้อมูล package, Zig version, dependencies และไฟล์ใน package |
| `build.zig` | กำหนดวิธี build, run, test และเชื่อม library |
| `src/main.zig` | จุดเริ่มต้นของ executable |
| `src/root.zig` | logic ที่นำกลับมาใช้และทดสอบแยกได้ |

---

# ส่วนที่ 1: `build.zig`

`build.zig` คือ build script ที่ Zig เรียกเมื่อใช้คำสั่ง `zig build` ภายในไฟล์จะสร้าง build graph ซึ่งเป็นรายการงานและความสัมพันธ์ระหว่างงาน

## 1. จุดเริ่มต้น

```zig
const std = @import("std");

pub fn build(b: *std.Build) void {
    // ประกาศงาน build ภายในนี้
}
```

- `std` คือ Standard Library ของ Zig
- `std.Build` คือ API สำหรับสร้างระบบ build
- `b` ใช้เพิ่ม module, executable, run step และ test step

คำสั่งอย่าง `b.addExecutable()` ไม่ได้ compile ทันที แต่เพิ่มงานลงใน build graph ก่อน

## 2. Target และ optimization

```zig
const target = b.standardTargetOptions(.{});
const optimize = b.standardOptimizeOption(.{});
```

`target` ระบุระบบปฏิบัติการและ CPU ที่โปรแกรมจะรัน ถ้าไม่กำหนดจะใช้เครื่องปัจจุบัน

`optimize` ระบุโหมดการ compile:

| โหมด | ใช้เมื่อ |
|---|---|
| `Debug` | กำลังพัฒนาและตรวจ bug |
| `ReleaseSafe` | ต้องการความเร็วพร้อมการตรวจสอบความปลอดภัย |
| `ReleaseFast` | เน้นความเร็วสูงสุด |
| `ReleaseSmall` | เน้นขนาด executable เล็ก |

ตัวอย่าง:

```powershell
zig build -Doptimize=ReleaseFast
```

## 3. Module จาก `root.zig`

```zig
const mod = b.addModule("zig_space_invaders", .{
    .root_source_file = b.path("src/root.zig"),
    .target = target,
});
```

ส่วนนี้สร้าง module ชื่อ `zig_space_invaders` จาก `src/root.zig`

Module เหมาะสำหรับเก็บ logic เช่น Player, Enemy, Bullet, collision และคะแนน โดย declaration ที่ต้องการให้ไฟล์อื่นเรียกใช้ต้องเป็น `pub`

## 4. Executable จาก `main.zig`

```zig
const exe = b.addExecutable(.{
    .name = "zig_space_invaders",
    .root_module = b.createModule(.{
        .root_source_file = b.path("src/main.zig"),
        .target = target,
        .optimize = optimize,
        .imports = &.{
            .{ .name = "zig_space_invaders", .module = mod },
            .{ .name = "raylib", .module = raylib },
        },
    }),
});
```

ความหมายของ fields สำคัญ:

| Field | หน้าที่ |
|---|---|
| `.name` | ชื่อ executable |
| `.root_source_file` | source file หลักที่มีฟังก์ชัน `main` |
| `.target` | ระบบและ CPU เป้าหมาย |
| `.optimize` | โหมด Debug หรือ Release |
| `.imports` | modules ที่ source code ของ executable import ได้ |

รายการนี้:

```zig
.{ .name = "zig_space_invaders", .module = mod }
```

ทำให้ `main.zig` ใช้ module จาก `root.zig` ได้ด้วย:

```zig
const game = @import("zig_space_invaders");
```

ส่วนรายการของ `raylib` จะอธิบายในส่วนที่ 3

## 5. ติดตั้ง executable

```zig
b.installArtifact(exe);
```

ทำให้คำสั่งนี้สร้าง executable ลงใน `zig-out/bin`:

```powershell
zig build
```

คำว่า install ในที่นี้หมายถึงนำผลลัพธ์ไปวางใน install prefix ซึ่งค่าเริ่มต้นคือ `zig-out` ไม่ใช่การติดตั้งลง Windows

## 6. คำสั่ง `zig build run`

```zig
const run_step = b.step("run", "Run the app");
const run_cmd = b.addRunArtifact(exe);

run_step.dependOn(&run_cmd.step);
run_cmd.step.dependOn(b.getInstallStep());
```

- `b.step("run", ...)` สร้าง top-level step ชื่อ `run`
- `b.addRunArtifact(exe)` สร้างงานสำหรับเปิด executable
- `dependOn` เชื่อมลำดับงานเข้าด้วยกัน

ลำดับเมื่อสั่ง `zig build run` คือ:

```text
compile → install ลง zig-out → เปิดโปรแกรม
```

## 7. ส่ง arguments ให้โปรแกรม

```zig
if (b.args) |args| {
    run_cmd.addArgs(args);
}
```

ทำให้ข้อมูลหลัง `--` ถูกส่งให้ executable:

```powershell
zig build run -- hello hard-mode
```

`hello` และ `hard-mode` เป็น arguments ของโปรแกรม ไม่ใช่ arguments ของ build system

## 8. Tests

```zig
const mod_tests = b.addTest(.{
    .root_module = mod,
});
const run_mod_tests = b.addRunArtifact(mod_tests);

const exe_tests = b.addTest(.{
    .root_module = exe.root_module,
});
const run_exe_tests = b.addRunArtifact(exe_tests);

const test_step = b.step("test", "Run tests");
test_step.dependOn(&run_mod_tests.step);
test_step.dependOn(&run_exe_tests.step);
```

- `b.addTest` สร้าง test executable
- `b.addRunArtifact` รัน test executable
- `test_step` รวม tests ของ `root.zig` และ `main.zig`

ใช้งานด้วย:

```powershell
zig build test
```

## 9. สรุปคำสั่ง Build

```powershell
zig build                          # Build โปรแกรม
zig build run                      # Build และเปิดโปรแกรม
zig build test                     # รัน tests
zig build -Doptimize=ReleaseFast   # Build แบบเน้นความเร็ว
zig build --help                   # ดู steps และ options
```

---

# ส่วนที่ 2: `build.zig.zon`

`build.zig.zon` เก็บข้อมูลประจำ package และรายการ dependencies ไม่ได้กำหนดวิธี compile หรือ run โปรแกรม

## 10. โครงสร้างหลัก

```zig
.{
    .name = .zig_space_invaders,
    .version = "0.0.0",
    .fingerprint = 0x3f4b0ab79c8a39f9,
    .minimum_zig_version = "0.16.0",
    .dependencies = .{
        // dependencies
    },
    .paths = .{
        "build.zig",
        "build.zig.zon",
        "src",
    },
}
```

## 11. ข้อมูล package

| Field | ความหมาย |
|---|---|
| `.name` | ชื่อ package |
| `.version` | เวอร์ชันของ package |
| `.fingerprint` | รหัสประจำตัวของ package ไม่ควรแก้เอง |
| `.minimum_zig_version` | Zig compiler รุ่นต่ำสุดที่รองรับ |

`.version` กับ `.minimum_zig_version` มีหน้าที่ต่างกัน:

```text
.version             = เวอร์ชันของเกมหรือ package
.minimum_zig_version = เวอร์ชันต่ำสุดของ Zig compiler
```

## 12. Dependencies

```zig
.dependencies = .{
    .raylib_zig = .{
        .url = "git+https://github.com/raylib-zig/raylib-zig?ref=devel#...",
        .hash = "raylib_zig-6.0.0-...",
    },
},
```

| Field | ความหมาย |
|---|---|
| `.raylib_zig` | ชื่อที่ `build.zig` ใช้อ้าง dependency |
| `.url` | แหล่งดาวน์โหลด package |
| `.hash` | ยืนยันว่าเนื้อหา package ตรงกับที่กำหนด |

Local dependency สามารถใช้ `.path` แทน `.url` และ `.hash`:

```zig
.my_library = .{
    .path = "../my-library",
},
```

## 13. Package paths

```zig
.paths = .{
    "build.zig",
    "build.zig.zon",
    "src",
},
```

กำหนดว่าไฟล์และโฟลเดอร์ใดเป็นส่วนหนึ่งของ package ถ้าเกมต้องใช้ `assets` ตอน build หรือเผยแพร่ package ควรเพิ่ม:

```zig
"assets",
```

การเพิ่มใน `.paths` ไม่ได้ copy assets ไป `zig-out` อัตโนมัติ การ copy ต้องกำหนดใน `build.zig`

---

# ส่วนที่ 3: การเชื่อม `raylib-zig`

## 14. ดาวน์โหลด dependency

```powershell
zig fetch --save git+https://github.com/raylib-zig/raylib-zig#devel
```

คำสั่งนี้:

1. ดาวน์โหลด `raylib-zig` ไปยัง Zig package cache
2. ตรวจสอบข้อมูล package
3. คำนวณ hash
4. เพิ่ม dependency ลงใน `build.zig.zon`

`--save` หมายถึงให้แก้ `build.zig.zon` อัตโนมัติ

คำสั่งนี้ยังไม่ได้เชื่อม raylib เข้ากับ executable จึงยัง `@import("raylib")` ไม่ได้ทันที

## 15. โหลด dependency ใน `build.zig`

```zig
const raylib_dep = b.dependency("raylib_zig", .{
    .target = target,
    .optimize = optimize,
});
```

`b.dependency` โหลด package ชื่อ `raylib_zig` จาก `build.zig.zon` เข้าสู่ build graph

การส่ง `target` และ `optimize` ทำให้ raylib ถูก build ด้วยค่าที่เข้ากับ executable ของเกม

## 16. เลือก module และ artifact

```zig
const raylib = raylib_dep.module("raylib");
const raylib_artifact = raylib_dep.artifact("raylib");
```

ทั้งสองส่วนมีหน้าที่ต่างกัน:

| ส่วน | หน้าที่ |
|---|---|
| `module("raylib")` | Zig API ที่ทำให้ compiler รู้จักฟังก์ชันและชนิดข้อมูล |
| `artifact("raylib")` | compiled library ที่มี implementation จริง |

จำง่าย ๆ:

```text
module   = รู้ว่าฟังก์ชันเรียกอย่างไร
artifact = มีโค้ดจริงของฟังก์ชันให้โปรแกรมใช้
```

### ชื่อ `raylib_zig` กับ `raylib` มาจากไหน

โค้ดนี้มีชื่ออยู่คนละระดับ:

```zig
const raylib_dep = b.dependency("raylib_zig", .{});
const raylib_module = raylib_dep.module("raylib");
```

| ชื่อ | มาจากไหน | หน้าที่ |
|---|---|---|
| `"raylib_zig"` | ชื่อใน `.dependencies` ของ `build.zig.zon` เรา | เลือก package |
| `"raylib"` | ชื่อที่ `build.zig` ของ raylib-zig เปิดเผยด้วย `b.addModule` | เลือก module ภายใน package |
| `raylib_module` | ชื่อตัวแปรใน `build.zig` ของเรา | ตั้งชื่อใหม่ได้ตามต้องการ |

อ่านเป็นภาษาคนได้ว่า:

```text
เลือก package ชื่อ raylib_zig
แล้วหยิบ module ชื่อ raylib ออกจาก package
```

ภายใน `build.zig` ของ package raylib-zig มีการประกาศประมาณนี้:

```zig
b.addModule("raylib", .{
    .root_source_file = b.path("lib/raylib.zig"),
    // ...
});
```

จึงต้องขอด้วย `.module("raylib")` ไม่ใช่ `.module("raylib_zig")`

เราไม่ควรเดาชื่อ module จากชื่อ dependency หากต้องการรู้ชื่อที่ถูกต้อง ให้ดู README หรือตรวจ `b.addModule("ชื่อ", ...)` ใน `build.zig` ของ dependency

ชื่อตัวแปรด้านซ้ายเปลี่ยนได้:

```zig
const raylib_gg = raylib_dep.module("raylib");
```

แต่ข้อความใน `.module("raylib")` ต้องตรงกับชื่อที่เจ้าของ package เปิดเผย

## 17. ส่ง module และ link artifact

ส่ง module ให้ executable ผ่าน `.imports`:

```zig
.imports = &.{
    .{ .name = "zig_space_invaders", .module = mod },
    .{ .name = "raylib", .module = raylib },
},
```

ชื่อใน `.name = "raylib"` เป็นชื่อ import ที่โปรเจกต์เรากำหนดเอง และต้องตรงกับ `@import` ใน `main.zig`:

```text
.name = "raylib"  →  @import("raylib")
```

หากต้องการเปลี่ยนชื่อ import สามารถทำได้:

```zig
.{ .name = "raylib_gg", .module = raylib_gg }
```

แล้วเปลี่ยนใน `main.zig` ให้ตรงกัน:

```zig
const rl = @import("raylib_gg");
```

สรุปชื่อทั้งสามระดับ:

```text
b.dependency("raylib_zig")  เลือก package
.module("raylib")           เลือก module ที่ package เปิดเผย
@import("raylib")           ใช้ชื่อ import ที่เรากำหนดให้ executable
```

แล้ว link compiled library หลังสร้าง `exe`:

```zig
exe.root_module.linkLibrary(raylib_artifact);
```

ใน Zig 0.16 ต้องใช้ `exe.root_module.linkLibrary(...)`

โค้ดนี้ผิด:

```zig
exe.linkLibrary(raylib_artifact);
```

เพราะ `exe` เป็น `Build.Step.Compile` และไม่มี member function ชื่อ `linkLibrary` การ link จัดการผ่าน root module

## 18. ใช้งานใน `main.zig`

เมื่อ `build.zig` เชื่อม module และ artifact แล้วจึง import ได้:

```zig
const rl = @import("raylib");
```

จากนั้นจึงเรียก API ของ raylib เช่น:

```zig
rl.initWindow(800, 450, "Zig Space Invaders");
defer rl.closeWindow();
```

เปิดโปรแกรมด้วย:

```powershell
zig build run
```

## 19. ลำดับทั้งหมดของ dependency

```text
zig fetch --save
  ดาวน์โหลดและบันทึก dependency
          │
          ▼
b.dependency("raylib_zig", ...)
  โหลด package เข้าสู่ build graph
          │
          ├── module("raylib")
          │     └── ส่งด้วย .imports
          │
          └── artifact("raylib")
                └── linkLibrary
          │
          ▼
@import("raylib") ใน main.zig
          │
          ▼
zig build run
```

สรุปสั้นที่สุด:

```text
fetch       = ดาวน์โหลด package
dependency  = โหลด package เข้า build
module      = นำ Zig API มาใช้
artifact    = นำ library ตัวจริงมา link
```

## 20. ไฟล์ที่ควรเก็บใน Git

ควร commit:

```text
build.zig
build.zig.zon
src/
README.md
learn.md
```

ควร ignore:

```gitignore
.zig-cache/
zig-out/
zig-pkg/
```

`build.zig.zon` ต้อง commit เพราะเก็บ URL และ hash ของ dependencies ส่วน cache และ build output สามารถสร้างใหม่ได้
