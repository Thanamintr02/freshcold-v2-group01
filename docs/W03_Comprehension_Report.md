# Program Comprehension & Code Smell Report

**Project:** FreshCold-v2 (Legacy system: ColdStore-v1)  
**Course:** ENGSE209 Software Evolution & Maintenance  
**Activity:** LAB-ENGSE209-W03  
**Source analysed:** `coldstore_legacy.py` (331 lines)  
**Branch for this work:** `docs/w03-comprehension-analysis`

> หมายเหตุ: หมายเลขบรรทัดในรายงานอ้างอิงไฟล์ `coldstore_legacy.py` ที่ได้รับในใบงาน (331 บรรทัด) หากมีการแก้ไขไฟล์ก่อนส่ง ให้ตรวจสอบเลขบรรทัดอีกครั้ง

## 1. System Execution Summary (Situation Model)

ColdStore-v1 เป็นโปรแกรมจัดการคลังสินค้าแบบ Monolithic สำหรับคลังควบคุมอุณหภูมิ เก็บข้อมูลสินค้าไว้ในตัวแปรส่วนกลาง `global_inventory` และบันทึกข้อมูลลงไฟล์ JSON ที่กำหนดด้วย `DATA_FILE_PATH` โปรแกรมเริ่มทำงานผ่าน `main_menu()` ซึ่งเรียก `load_data_from_disk()` ก่อนแสดงเมนูหลัก 6 เมนู

### 1.1 ลำดับการทำงานภาพรวม

1. เริ่มโปรแกรมที่ส่วน `if __name__ == "__main__"` (บรรทัด 330–331)
2. เรียก `main_menu()` และโหลดข้อมูลจากไฟล์ JSON (บรรทัด 294–295)
3. แสดงเมนูและรอผู้ใช้เลือก (บรรทัด 297–310)
4. เรียกฟังก์ชันตามเมนูที่เลือก
5. เมื่อมีการเปลี่ยนแปลง Inventory จะเรียก `save_data_to_disk()` ในหลายเส้นทาง
6. เมื่อเลือก Exit จะบันทึกข้อมูลอีกครั้งและจบโปรแกรมด้วย `sys.exit(0)`

### 1.2 สรุปเมนูทั้ง 6

| เมนู | ฟังก์ชัน/การทำงาน | ข้อมูลเข้าและการประมวลผล | ผลลัพธ์/ผลข้างเคียง |
|---|---|---|---|
| 1. View Current Warehouse Inventory & Storage Status | `view_inventory_status()` | อ่าน `global_inventory` วนดูสินค้า คำนวณมูลค่ารวมจาก quantity × price_per_unit | แสดง SKU ชื่อสินค้า โซน จำนวน ช่วงอุณหภูมิ วันหมดอายุ มูลค่ารวม และคำเตือน Shelf-Life Penalty |
| 2. Process Inbound Shipment | `process_inbound()` | รับ SKU และรายละเอียดสินค้า หาก SKU มีอยู่จะเพิ่มจำนวน หากไม่มีจะรับข้อมูลสินค้าใหม่และกำหนดช่วงอุณหภูมิตามโซน | แก้ไข `global_inventory` และบันทึก JSON ผ่าน `save_data_to_disk()` |
| 3. Process Outbound Order | `process_outbound_order()` | รับ SKU ตรวจสอบว่ามีสินค้า รับจำนวนที่ต้องการจ่าย ตรวจสอบจำนวนคงเหลือ แล้วหักสต็อก | แก้ไข quantity คำนวณมูลค่ารายการ และบันทึก JSON เมื่อจ่ายสินค้าได้ |
| 4. Ingest & Simulate IoT Edge Temperature Telemetry | `simulate_sensor_telemetry()` | สุ่มโซน อุณหภูมิ และความชื้น 5 รอบ สร้าง Sensor Reading และตรวจสอบกับช่วงอุณหภูมิของสินค้าในโซนเดียวกัน | เพิ่มข้อมูลใน `global_sensors`; หากอุณหภูมิสูงเกิน `temp_max` จะเพิ่ม `degradation_penalty_hours` ทีละ 24 ชั่วโมง; บันทึก Inventory ลง JSON หลังจบรอบ |
| 5. Force Emergency Data Sync to Disk | `save_data_to_disk()` | เขียน `global_inventory` ลง `coldstore_data.json` | บันทึกข้อมูลปัจจุบันลงดิสก์และแสดงข้อความยืนยัน |
| 6. Exit System | `save_data_to_disk()` และ `sys.exit(0)` | บันทึกข้อมูลก่อนปิดโปรแกรม | แสดงข้อความปิดระบบและยุติโปรแกรม |

### 1.3 Situation Model: ผู้ใช้–การกระทำ–ข้อมูล–ผลลัพธ์

ผู้ใช้คลังสินค้าเป็นผู้เริ่มคำสั่งผ่านเมนูคอนโซล ข้อมูลหลักคือรหัสสินค้า จำนวนสินค้า ราคา โซนจัดเก็บ และค่าจากเซนเซอร์ ระบบใช้ `global_inventory` เป็นแหล่งข้อมูลกลาง และใช้ไฟล์ JSON เป็น Persistence ผู้ใช้รับรู้ผลผ่านข้อความบนหน้าจอ ส่วนการเปลี่ยนแปลงสำคัญเกิดกับจำนวนสินค้าและค่า degradation penalty

**ข้อสังเกต:** เมนู 4 สร้างข้อมูล Sensor ลง `global_sensors` แต่ฟังก์ชัน `save_data_to_disk()` บันทึกเฉพาะ `global_inventory` ดังนั้นจากโค้ดที่ตรวจสอบยังไม่พบการ Persist ค่า `global_sensors` ลงไฟล์ JSON

## 2. Dynamic Program Slicing ด้วย VS Code Debugger

ส่วนนี้เป็นแนวทางตั้งค่าและเก็บหลักฐานการทดลองจริง ไม่ใช่ผลการรันที่สร้างขึ้นแทนภาพหน้าจอของนักศึกษา

### 2.1 เตรียมการ

1. เปิดโฟลเดอร์ Repository `freshcold-v2-groupXX` ใน VS Code
2. เปิด Terminal และสลับไปยัง `develop`:
   ```bash
   git switch develop
   git pull origin develop
   git switch -c docs/w03-comprehension-analysis
   ```
3. ตรวจสอบว่าเลือก Python Interpreter ถูกต้อง โดยใช้คำสั่ง **Python: Select Interpreter**
4. เปิด `coldstore_legacy.py`

### 2.2 จุดตั้ง Breakpoint

| จุดทดลอง | ตำแหน่ง | เหตุผลที่เลือก | สิ่งที่ควรสังเกต |
|---|---|---|---|
| Inbound รับข้อมูล | บรรทัด 123 (`sku = input(...)`) และ/หรือบรรทัด 157 (เพิ่มสินค้าใหม่) | ติดตามข้อมูลจาก Input ไปสู่ Inventory | ค่า `sku`, `global_inventory`, `name`, `qty`, `zone`; เปรียบเทียบกรณี SKU ใหม่กับ SKU เดิม |
| Outbound ตัดสต็อก | บรรทัด 206 (`item["quantity"] -= req_qty`) | ตรวจสอบจุดที่จำนวนสินค้าถูกลด | ค่า `item`, `req_qty`, `item["quantity"]` ก่อนและหลังคำสั่ง |
| Sensor ตรวจอุณหภูมิ | บรรทัด 256 (เริ่มวน Inventory) และบรรทัด 259/263 (ตรวจเงื่อนไขและเพิ่ม penalty) | ติดตาม Sensor Reading ไปยังสินค้าที่อยู่โซนเดียวกัน | ค่า `reading`, `target_zone`, `sku`, `prod`, `temp_min`, `temp_max`, `degradation_penalty_hours` |

### 2.3 วิธีทดลองและบันทึกหลักฐาน

- กด `F5` หรือเลือก **Run and Debug**
- เมื่อหยุดที่ Breakpoint ให้ดูแผง **Variables** และ **Call Stack**
- ใช้ Step Over (`F10`) เพื่อเดินทีละคำสั่ง และดูค่าตัวแปรก่อน/หลังการเปลี่ยนแปลง
- ใน Inbound ทดลองทั้ง SKU ใหม่และ SKU ที่มีอยู่แล้ว
- ใน Outbound ทดลองจำนวนที่น้อยกว่าหรือเท่ากับสต็อก และจำนวนที่มากกว่าสต็อก
- ใน Sensor เนื่องจากใช้ `random` ผลแต่ละครั้งอาจต่างกัน ให้รันซ้ำจนพบกรณีอุณหภูมิสูงกว่า `temp_max` หากต้องการหลักฐานเส้นทางเพิ่ม penalty

### ภาพ Debugger ที่ Breakpoint ของ Inbound พร้อม Variables และ Call Stack
 ![Inbound](screenshots/Inbound.png)
### ภาพ Debugger ที่บรรทัดตัดสต็อกของ Outbound พร้อมค่าก่อน/หลัง
 - #### Before
![Before](screenshots/outbound-before.png)
 - #### After
![After](screenshots/outbound-after.png)
### ภาพ Debugger ที่ Sensor loop พร้อม `reading`, `prod` และ Call Stack
![Sensor](screenshots/sensor.png)
 

**ข้อจำกัดของการวิเคราะห์:** รายงานนี้ระบุตำแหน่ง Breakpoint และค่าที่ควรติดตามจาก Source Code แต่ไม่ได้อ้างว่าได้รัน Debugger หรือจับภาพหน้าจอแทนนักศึกษาแล้ว

## 3. Static Data-Flow Tracing: Variable Usage Matrix

เกณฑ์: **R** = อ่านค่า, **W** = เขียน/แก้ไขค่า, **D** = ลบข้อมูลออกจากตัวแปร/โครงสร้างข้อมูล การแก้ไข nested dictionary ผ่าน alias เช่น `item` หรือ `prod` นับเป็นการเขียนผลต่อ `global_inventory` ด้วย

### 3.1 `global_inventory`

| ฟังก์ชัน | บรรทัด | R/W/D | รายละเอียดและ Side Effects |
|---|---:|:---:|---|
| ระดับโมดูล | 16 | W | สร้าง Global Dictionary เริ่มต้นเป็น `{}` |
| `init_system_data()` | 27–83 | W | กำหนด Dictionary ชุดข้อมูลตั้งต้นใหม่ทับค่าเดิมทั้งหมด |
| `load_data_from_disk()` | 90 | R | ตรวจสอบไฟล์ตาม `DATA_FILE_PATH`; ยังไม่อ่าน Inventory โดยตรงในบรรทัดนี้ |
| `load_data_from_disk()` | 95 | W | แทนที่ Inventory ด้วยข้อมูลที่อ่านจาก JSON |
| `save_data_to_disk()` | 111 | R | อ่าน Inventory เพื่อ serialize ลง JSON; มี Side Effect คือเขียนไฟล์ |
| `process_inbound()` | 129 | R | ตรวจสอบว่า SKU มีอยู่ใน Inventory หรือไม่ |
| `process_inbound()` | 133 | R/W | อ่าน quantity เดิมแล้วเพิ่ม `add_qty`; เปลี่ยนจำนวนสินค้า |
| `process_inbound()` | 135 | R | อ่าน quantity เพื่อแสดงผล |
| `process_inbound()` | 157–170 | W | เพิ่ม Dictionary ของสินค้าใหม่ภายใต้ SKU |
| `process_outbound_order()` | 187 | R | ตรวจสอบการมีอยู่ของ SKU |
| `process_outbound_order()` | 191 | R | อ่านสินค้าและสร้างตัวแปรอ้างอิง `item` ไปยัง Dictionary ย่อย |
| `process_outbound_order()` | 206 | W (ผ่าน alias `item`) | ลด `item["quantity"]`; เป็นการแก้ไขข้อมูลใน `global_inventory` โดยตรง |
| `simulate_sensor_telemetry()` | 256–267 | R/W (ผ่าน alias `prod`) | อ่านสินค้าใน Inventory และเพิ่ม `degradation_penalty_hours` เมื่ออุณหภูมิสูงกว่าเกณฑ์ |
| `view_inventory_status()` | 281–288 | R | วนอ่านข้อมูลสินค้าเพื่อแสดงสถานะ คำนวณมูลค่า และตรวจ penalty |

**สรุป:** ไม่พบคำสั่งลบรายการสินค้าออกจาก `global_inventory` ใน Source Code ที่ตรวจสอบ จึงไม่มีรายการ D ที่ยืนยันได้ การประกาศ `global global_inventory` ที่บรรทัด 25, 88, 107, 118, 181, 218 และ 275 เป็นการประกาศการอ้างอิง Global ในฟังก์ชัน ไม่ใช่การอ่านหรือแก้ไขข้อมูลด้วยตัวมันเอง

### 3.2 `DATA_FILE_PATH`

| ฟังก์ชัน | บรรทัด | R/W/D | รายละเอียดและ Side Effects |
|---|---:|:---:|---|
| ระดับโมดูล | 21 | W | กำหนดค่าเริ่มต้นเป็น `"coldstore_data.json"` |
| `load_data_from_disk()` | 90 | R | ใช้ Path ตรวจสอบว่าไฟล์มีอยู่หรือไม่ |
| `load_data_from_disk()` | 92 | R | ใช้ Path เปิดไฟล์เพื่ออ่าน JSON |
| `save_data_to_disk()` | 110 | R | ใช้ Path เปิดไฟล์โหมด `"w"` เพื่อเขียนทับข้อมูล |
| `main_menu()` | 300 | R | อ่าน Path เพื่อแสดงชื่อไฟล์ฐานข้อมูลในเมนู |

**สรุป:** ไม่พบการเปลี่ยนค่า `DATA_FILE_PATH` หลังประกาศที่บรรทัด 21 และไม่พบการลบตัวแปรนี้ (D) ใน Source Code ที่ตรวจสอบ ผลข้างเคียงสำคัญเกิดจากการใช้ Path เปิดไฟล์อ่านและเขียน ไม่ใช่จากการอ่านตัวแปร Path เอง

## 4. Code Smell Inventory

รายการต่อไปนี้อ้างอิงลักษณะที่เห็นได้จาก Source Code โดยแยก Code Smell ออกจากความเสี่ยงเชิงเทคนิคที่เป็นผลตามมา

| รหัส | Code Smell | ตำแหน่งที่พบ | คำอธิบายและผลกระทบหากไม่แก้ไข |
|---|---|---|---|
| SMELL-01 | **Global Data** | ตัวแปร `global_inventory` บรรทัด 16; ใช้/แก้ไขใน `init_system_data()` 24–83, `load_data_from_disk()` 87–104, `save_data_to_disk()` 106–114, `process_inbound()` 117–179, `process_outbound_order()` 180–214, `simulate_sensor_telemetry()` 217–272, `view_inventory_status()` 274–292 | หลายฟังก์ชันพึ่งพาและแก้ไขข้อมูลชุดเดียวกัน ทำให้ Coupling สูง การเปลี่ยนแปลงจากฟังก์ชันหนึ่งอาจกระทบอีกฟังก์ชัน และทดสอบแยกส่วนได้ยาก |
| SMELL-02 | **Long Method** | `process_inbound()` บรรทัด 117–179; `simulate_sensor_telemetry()` บรรทัด 217–272 | ฟังก์ชันทำหลายหน้าที่ในที่เดียว ทั้งรับ Input ตรวจสอบข้อมูล ประมวลผล แสดงผล และบันทึกข้อมูล ทำให้เข้าใจ ทดสอบ และแก้ไขได้ยากขึ้น |
| SMELL-03 | **Primitive Obsession** | `process_inbound()` บรรทัด 138–168; โครงสร้างสินค้าใน `init_system_data()` บรรทัด 27–83 | ข้อมูลสินค้าและหน่วยงานโดเมนถูกแทนด้วย String, Integer, Float และ Dictionary ทั่วไป โดยไม่มี Domain Model หรือชนิดข้อมูลเฉพาะ ทำให้ validation กระจายและเสี่ยงต่อการใช้ key/ชนิดข้อมูลไม่สอดคล้องกัน |
| SMELL-04 | **Magic Numbers** | `process_inbound()` บรรทัด 147, 149, 151; `simulate_sensor_telemetry()` บรรทัด 227, 233–241, 263, 268 | ค่าขอบเขตอุณหภูมิ จำนวนรอบจำลอง ค่า penalty และเวลาหน่วงถูกฝังไว้ในโค้ด การปรับนโยบายคลังต้องค้นหาและแก้หลายจุด และอาจเกิดค่าที่ไม่สอดคล้องกัน |
| SMELL-05 | **Switch Statements** | `main_menu()` บรรทัด 312–328 | การเลือกการทำงานใช้ชุด `if/elif` ตามหมายเลขเมนู หากเพิ่มเมนูต้องแก้ Controller เดิม ทำให้ส่วนควบคุมเติบโตและมีโอกาสเกิดเงื่อนไขตกหล่น |
| SMELL-06 | **Comments** (คำอธิบายที่สะท้อนปัญหา/พึ่งพาคอมเมนต์) | `load_data_from_disk()` บรรทัด 89, 98; `save_data_to_disk()` บรรทัด 108; `process_outbound_order()` บรรทัด 202; `simulate_sensor_telemetry()` บรรทัด 255, 262 | มีคอมเมนต์อธิบายข้อบกพร่องและความเสี่ยงของการทำงาน แต่ตัวโค้ดยังไม่ได้แก้ปัญหาตามที่ระบุ หากพึ่งพาคอมเมนต์แทนการออกแบบที่ชัดเจน ผู้ดูแลอาจเข้าใจข้อจำกัดแต่ยังเผชิญความเสี่ยงเดิม ทั้งนี้ Comments เป็นกลุ่ม Code Smell ที่ต้องพิจารณาบริบท ไม่ใช่คอมเมนต์ทุกบรรทัดเป็นกลิ่นโค้ด |
| SMELL-07 | **Inappropriate Intimacy** (tight coupling) | `simulate_sensor_telemetry()` บรรทัด 255–267 | ฟังก์ชันรับข้อมูล Sensor แต่เข้าถึงและแก้ไขรายละเอียดภายใน Dictionary ของสินค้าโดยตรง ทำให้ Logic ของ Sensor ผูกกับโครงสร้าง Inventory หากเปลี่ยนรูปแบบข้อมูลสินค้า ต้องแก้โค้ด Sensor ตาม |
| SMELL-08 | **Data Clumps** | `process_inbound()` บรรทัด 138–154 และ Dictionary สินค้าใน `init_system_data()` บรรทัด 28–40, 42–54, 56–68, 70–82 | ข้อมูลสินค้าเป็นกลุ่ม field ที่เดินทางและถูกจัดเก็บร่วมกันซ้ำ ๆ เช่น name, category, quantity, unit, price, zone และช่วงอุณหภูมิ หากเพิ่มหรือเปลี่ยนข้อมูลสินค้า ต้องดูแล field หลายตำแหน่ง เสี่ยงต่อ schema ไม่ตรงกัน |

### 4.1 ข้อสังเกตเพิ่มเติมด้านคุณภาพและความเสี่ยง

ประเด็นต่อไปนี้เป็นข้อบกพร่อง/ความเสี่ยงที่พบจากโค้ด แต่ไม่จำเป็นต้องจัดเป็นชื่อ Code Smell ตาม Fowler โดยตรง

- **Blind Exception Handling / Broad Catch:** `load_data_from_disk()` บรรทัด 97 จับ `Exception` แบบกว้าง; `save_data_to_disk()` บรรทัด 113 และ `process_inbound()` บรรทัด 177 ก็จับ Exception กว้าง ทำให้จัดประเภทและกู้คืนจากข้อผิดพลาดเฉพาะชนิดได้ยาก
- **File Handling Risk:** `load_data_from_disk()` และ `save_data_to_disk()` เปิดไฟล์ด้วย `open()` และปิดด้วย `close()` เอง (บรรทัด 92–94, 110–112) หากเกิด Exception ก่อน `close()` อาจจัดการ resource ไม่เหมาะสม; การเขียนโหมด `"w"` โดยตรงมีความเสี่ยงต่อไฟล์เสียหายหากการเขียนหยุดกลางคัน
- **Concurrency / Race Condition Risk:** `process_outbound_order()` ตรวจสต็อกก่อนหน่วงเวลาและหักจำนวน (บรรทัด 203–206) แต่ไม่มี lock หรือ transaction ในโค้ดนี้ จึงมีความเสี่ยงหากมีการทำงานพร้อมกันหลาย execution context
- **Input Validation:** รับจำนวนด้วย `int()` และราคา `float()` แต่ไม่ได้ตรวจทุกเงื่อนไขทางธุรกิจ เช่น จำนวนรับเข้าเป็นค่าบวกหรือไม่ และวันที่อยู่ในรูปแบบ/ช่วงเวลาที่ถูกต้องหรือไม่
- **Persistence Gap:** `save_data_to_disk()` บันทึกเฉพาะ `global_inventory` ไม่ได้บันทึก `global_sensors` และ `global_system_logs`

### 4.2 แนวทางปรับปรุงเบื้องต้น

1. ห่อหุ้ม Inventory ไว้ในคลาสหรือ Repository แทนการใช้ Global Data
2. แยก Input/Output, Business Logic และ Persistence ออกจากกัน
3. สร้าง Product Domain Model และกำหนด validation ของ field
4. ย้ายค่าขอบเขตอุณหภูมิและค่าคงที่ไปไว้ใน Configuration
5. แยก `process_inbound()` และ `simulate_sensor_telemetry()` เป็นฟังก์ชันย่อยตามความรับผิดชอบ
6. ใช้ `with open(...)` และจัดการ Exception เฉพาะชนิด พร้อมแนวทางกู้คืนที่ชัดเจน
7. เพิ่มกลไก transaction/locking หากระบบรองรับการใช้งานพร้อมกัน
8. กำหนดนโยบายการบันทึก Sensor Telemetry และ System Logs ให้ชัดเจน

## 5. สรุปผลการทำ Program Comprehension

จากการอ่าน Source Code พบว่า ColdStore-v1 ทำงานแบบ Monolithic โดยใช้ Global State เป็นศูนย์กลาง ฟังก์ชันเมนูทำหน้าที่รับ Input ประมวลผล และแสดงผลในบริเวณเดียวกัน การจัดเก็บข้อมูลใช้ JSON File โดยตรง ส่วน Sensor Simulation เชื่อมโยงกับ Inventory อย่างแน่นหนา

Code Smell ที่ระบุ 8 รายการสะท้อนปัญหาหลักด้าน Coupling, Cohesion, การจัดการข้อมูลโดเมน และการขยายระบบ รายงานนี้จึงใช้เป็น Baseline สำหรับวางแผน Refactoring ในขั้นตอนถัดไปได้

## 6. หลักฐานและการส่งงาน

ก่อนส่งให้กลุ่มเติมหลักฐานจากการทดลองจริงดังนี้

- [x] Screenshot 1: Inbound Breakpoint — Variables และ Call Stack
- [x] Screenshot 2: Outbound Breakpoint — จำนวนสินค้าก่อนและหลังตัดสต็อก
- [x] Screenshot 3: Sensor Breakpoint — Reading, Product และ Call Stack
- [x] ตรวจสอบเลขบรรทัดกับไฟล์ที่อยู่ใน Branch ปัจจุบัน
- [x] Export/ตรวจสอบ PDF และ Markdown

### Git workflow

```bash
git switch develop
git pull origin develop
git switch -c docs/w03-comprehension-analysis

# วางรายงานไว้ที่ docs/W03_Comprehension_Report.md
git add docs/W03_Comprehension_Report.md
git commit -m "docs(w03): add program comprehension and code smell report"
git push -u origin docs/w03-comprehension-analysis
```

จากนั้นเปิด Pull Request โดยกำหนด:
- **Base:** `develop`
- **Compare:** `docs/w03-comprehension-analysis`

ให้สมาชิกอีกคน Review และ Approve ก่อน Merge ตาม Branch Protection Rule ของ Repository
