# 🚀 کانتکست جامع نرم‌افزار سوزن

## 📌 اطلاعات کلی
- سرور: FastAPI (پورت 8000)
- دیتابیس: SQLite (app_database.db)
- اپلیکیشن: Capacitor (اندروید) - آنلاین
- ربات بله: @StitchBackup_bot

## ⚙️ منطق محاسبه
(همون منطقی که توی کانتکست قبلی نوشتی رو اینجا کپی کن)

## 💻 سورس بک‌اند (api.py)
import aiosqlite
import jdatetime
import os
import jwt
import hashlib
import re
from datetime import datetime, timezone, timedelta
from fastapi import FastAPI, File, UploadFile, HTTPException, Depends, Header, Form
from fastapi.responses import HTMLResponse, FileResponse
from fastapi.middleware.cors import CORSMiddleware
from fastapi.staticfiles import StaticFiles
from pydantic import BaseModel, Field
from typing import Literal, Optional, List
from contextlib import asynccontextmanager

SECRET_KEY = "super_secret_golduzi_key_2026"
ALGORITHM = "HS256"
DB_NAME = "app_database.db"
PHOTO_DIR = "app_photos"

if not os.path.exists(PHOTO_DIR):
    os.makedirs(PHOTO_DIR)

def hash_password(password: str): return hashlib.sha256(password.encode()).hexdigest()

def get_day_name(date_str: str) -> str:
    try:
        ds = clean_date(date_str)
        y, m, d = map(int, ds.split('-'))
        days = ["شنبه", "یکشنبه", "دوشنبه", "سه‌شنبه", "چهارشنبه", "پنجشنبه", "جمعه"]
        return days[jdatetime.date(y, m, d).weekday()]
    except: return ""

def clean_date(d: str) -> str:
    if not d: return ""
    d = str(d).translate(str.maketrans("۰۱۲۳۴۵۶۷۸۹", "0123456789"))
    d = re.sub(r'[/\\.]', '-', d.strip())
    parts = d.split('-')
    if len(parts) == 3:
        try: return f"{int(parts[0])}-{int(parts[1]):02d}-{int(parts[2]):02d}"
        except: pass
    return d

async def init_db():
    async with aiosqlite.connect(DB_NAME) as db:
        await db.execute("PRAGMA journal_mode=WAL;")
        await db.execute("PRAGMA synchronous=NORMAL;")
        await db.execute("""CREATE TABLE IF NOT EXISTS users (id INTEGER PRIMARY KEY AUTOINCREMENT, phone TEXT UNIQUE, password_hash TEXT, name TEXT, role TEXT DEFAULT 'operator', shift_type TEXT)""")
        await db.execute("""CREATE TABLE IF NOT EXISTS shifts (id INTEGER PRIMARY KEY, operator_id INTEGER, operator_name TEXT, date TEXT, shift_type TEXT, machine TEXT, counter INTEGER, design_code TEXT, set_number INTEGER, parts TEXT, photo_path TEXT, status TEXT, zero_reason TEXT, admin_note TEXT, zero_note TEXT, jig_bonus INTEGER DEFAULT 0, is_chador INTEGER DEFAULT 0, chador_count INTEGER DEFAULT 0, chador_invoice TEXT)""")
        await db.execute("""CREATE TABLE IF NOT EXISTS machines (name TEXT PRIMARY KEY, reset_period INTEGER, start_counter INTEGER DEFAULT 0)""")
        await db.execute("""CREATE TABLE IF NOT EXISTS monthly_prices (year INTEGER, month INTEGER, price REAL, chador_price REAL DEFAULT 0, show_salary INTEGER, show_opposite_salary INTEGER DEFAULT 0, min_daily INTEGER DEFAULT 300000, min_weekly INTEGER DEFAULT 1800000, min_monthly INTEGER DEFAULT 7800000, PRIMARY KEY (year, month))""")
        await db.execute("""CREATE TABLE IF NOT EXISTS monthly_shift_financials (year INTEGER, month INTEGER, operator_name TEXT, shift_type TEXT, reward INTEGER DEFAULT 0, reward_title TEXT, penalty INTEGER DEFAULT 0, penalty_title TEXT, PRIMARY KEY (year, month, operator_name, shift_type))""")
        await db.execute("""CREATE TABLE IF NOT EXISTS monthly_machine_financials (year INTEGER, month INTEGER, operator_name TEXT, shift_type TEXT, machine TEXT, reward INTEGER DEFAULT 0, reward_title TEXT, penalty INTEGER DEFAULT 0, penalty_title TEXT, PRIMARY KEY (year, month, operator_name, shift_type, machine))""")
        
        for col in ["zero_note TEXT", "jig_bonus INTEGER DEFAULT 0", "is_chador INTEGER DEFAULT 0", "chador_count INTEGER DEFAULT 0", "chador_invoice TEXT", "is_repair INTEGER DEFAULT 0", "repair_data TEXT"]:
            try: await db.execute(f"ALTER TABLE shifts ADD COLUMN {col};")
            except: pass
        for col in ["chador_price REAL DEFAULT 0", "show_opposite_salary INTEGER DEFAULT 0", "min_daily INTEGER DEFAULT 300000", "min_weekly INTEGER DEFAULT 1800000", "min_monthly INTEGER DEFAULT 7800000"]:
            try: await db.execute(f"ALTER TABLE monthly_prices ADD COLUMN {col};")
            except: pass
            
        for m in ['10 کله', '12 کله', 'چادری']:
            await db.execute("INSERT OR IGNORE INTO machines (name, reset_period, start_counter) VALUES (?, 5000000, 0)", (m,))
        await db.execute("INSERT OR IGNORE INTO users (phone, password_hash, name, role, shift_type) VALUES (?, ?, ?, ?, ?)", ("09120143502", hash_password("2864"), "مدیر کل", "admin", None))
        await db.commit()

@asynccontextmanager
async def lifespan(app: FastAPI):
    await init_db(); yield

app = FastAPI(title="Embroidery Workshop API", lifespan=lifespan)
app.add_middleware(CORSMiddleware, allow_origins=["*"], allow_credentials=True, allow_methods=["*"], allow_headers=["*"])
app.mount("/static", StaticFiles(directory="static"), name="static")
app.mount("/app_photos", StaticFiles(directory=PHOTO_DIR), name="app_photos")

class LoginData(BaseModel): phone_number: str; password: str
class CreateUserData(BaseModel): phone_number: str; name: str; role: Literal["admin", "operator"]; password: str = Field(..., min_length=4); shift_type: Optional[Literal["صبح", "شب"]] = None
class UpdateUserData(BaseModel): name: str; shift_type: Optional[Literal["صبح", "شب"]] = None; password: Optional[str] = None
class MachineData(BaseModel): name: str; reset_period: int = 5000000; start_counter: int = 0
class UpdateMachineData(BaseModel): reset_period: int; start_counter: int

def normalize_phone(phone: str) -> str:
    phone = phone.replace(" ", "").replace("-", "")
    if phone.startswith("+98"): return "0" + phone[3:]
    if phone.startswith("98"): return "0" + phone[2:]
    return phone

def verify_token(authorization: str = Header(...)):
    try: return jwt.decode(authorization.split(" ")[1], SECRET_KEY, algorithms=[ALGORITHM])
    except: raise HTTPException(status_code=401, detail="نشست شما منقضی شده است.")

def verify_admin(payload: dict = Depends(verify_token)):
    if payload.get("role") != "admin": raise HTTPException(status_code=403, detail="دسترسی مدیریتی ندارید.")
    return payload

async def get_machine_info(machine_name):
    async with aiosqlite.connect(DB_NAME) as db:
        async with db.execute("SELECT reset_period, start_counter FROM machines WHERE name=?", (machine_name,)) as cursor:
            return await cursor.fetchone() or (5000000, 0)

async def get_immediate_previous_shift(machine, date_str, shift_type):
    target_date = clean_date(date_str)
    async with aiosqlite.connect(DB_NAME) as db:
        async with db.execute("SELECT * FROM shifts WHERE machine=? AND status='approved' ORDER BY id DESC", (machine,)) as cursor:
            rows = await cursor.fetchall()
    if shift_type == 'شب':
        for r in rows:
            if clean_date(r[3]) == target_date and r[4] == 'صبح': return r
    else:
        try:
            y, m, d = map(int, target_date.split('-'))
            prev_date_str = (jdatetime.date(y, m, d) - jdatetime.timedelta(days=1)).strftime("%Y-%m-%d")
        except: return None
        for r in rows:
            if clean_date(r[3]) == prev_date_str and r[4] == 'شب': return r
    return None

async def get_last_valid_shift_before(machine, date_str, shift_type):
    target_date = clean_date(date_str)
    async with aiosqlite.connect(DB_NAME) as db:
        async with db.execute("SELECT * FROM shifts WHERE machine=? AND status='approved' AND zero_reason IS NULL", (machine,)) as cursor:
            rows = await cursor.fetchall()
    valid_rows = [(clean_date(r[3]), r[4], r) for r in rows]
    valid_rows.sort(key=lambda x: (x[0], '2' if x[1]=='شب' else '1'), reverse=True)
    for r_date, r_shift, r in valid_rows:
        if r_date < target_date: return r
        elif r_date == target_date and shift_type == 'شب' and r_shift == 'صبح': return r
    return None

def calculate_work(prev_counter, curr_counter, reset_period, is_first_shift, start_counter):
    if prev_counter is None:
        if is_first_shift: prev_counter = start_counter
        else: return None 
    if curr_counter >= prev_counter: work = curr_counter - prev_counter
    else: work = (reset_period - prev_counter) + curr_counter
    if not is_first_shift and work > 600000: return None
    return work

async def calculate_work_logic(machine, date_str, shift_type, counter, set_number, parts_str, stored_bonus=0, is_chador=0, is_repair=0):
    if stored_bonus is None: stored_bonus = 0
    if is_chador or is_repair: return 0, False
    target_date = clean_date(date_str)
    reset, start = await get_machine_info(machine)
    immediate_prev = await get_immediate_previous_shift(machine, target_date, shift_type)
    prev_counter = None; is_first = False
    if immediate_prev:
        if immediate_prev[12]: 
            last_valid = await get_last_valid_shift_before(machine, target_date, shift_type)
            if last_valid: prev_counter = last_valid[6]
            else: is_first = True 
        else: prev_counter = immediate_prev[6]
    else:
        last_valid = await get_last_valid_shift_before(machine, target_date, shift_type)
        if last_valid: prev_counter = last_valid[6]
        else: is_first = True 
    work = calculate_work(prev_counter, counter, reset, is_first, start)
    if work is not None: work += stored_bonus
    return work, is_first

async def get_set_monthly_rank(machine, date_str, design_code=None, set_number=None):
    last_date = clean_date(date_str)
    if not last_date: return 1
    try:
        y, m, d = map(int, last_date.split('-')); first_day_str = f"{y}-{m:02d}-01"
    except: return 1
    async with aiosqlite.connect(DB_NAME) as db:
        async with db.execute("SELECT date, jig_bonus FROM shifts WHERE machine=? AND status='approved'", (machine,)) as cursor: rows = await cursor.fetchall()
    count = 0
    for r in rows:
        c_date = clean_date(r[0])
        if c_date and first_day_str <= c_date <= last_date:
            bonus_val = int(r[1]) if r[1] else 0
            if bonus_val > 0: count += 1
    return count if count > 0 else 1

async def check_missing_shifts(operator_id: int, new_date_str: str, machine: str, new_shift: str):
    new_date_clean = clean_date(new_date_str)
    async with aiosqlite.connect(DB_NAME) as db:
        async with db.execute("SELECT date FROM shifts WHERE operator_id=? AND machine=? AND shift_type=? AND status IN ('approved', 'pending', 'rejected')", (operator_id, machine, new_shift)) as cursor:
            rows = await cursor.fetchall()
    recorded_dates = {clean_date(r[0]) for r in rows if r[0]}
    if not recorded_dates: return
    min_date_str = min(recorded_dates)
    try:
        y, m, d = map(int, min_date_str.split('-')); curr = jdatetime.date(y, m, d)
        y2, m2, d2 = map(int, new_date_clean.split('-')); target_date = jdatetime.date(y2, m2, d2)
    except: return
    while curr < target_date:
        curr_str = curr.strftime("%Y-%m-%d")
        if curr_str not in recorded_dates and curr.weekday() != 6: 
            raise HTTPException(400, f"شما شیفت {new_shift} تاریخ {curr_str} را ثبت نکرده‌اید.")
        curr += jdatetime.timedelta(days=1)

@app.get("/api/today")
async def get_today(): return {"date": jdatetime.date.today().strftime("%Y-%m-%d")}

@app.post("/api/login")
async def login(data: LoginData):
    clean_phone = normalize_phone(data.phone_number)
    async with aiosqlite.connect(DB_NAME) as db:
        async with db.execute("SELECT id, name, role, shift_type FROM users WHERE phone=? AND password_hash=?", (clean_phone, hash_password(data.password))) as cursor:
            row = await cursor.fetchone()
            if not row: raise HTTPException(status_code=401, detail="شماره یا رمز اشتباه است")
            user_id, name, role, shift_type = row
            payload = {"sub": str(user_id), "name": name, "role": role, "exp": datetime.now(timezone.utc) + timedelta(days=3650)}
            if role == 'operator': payload["shift_type"] = shift_type
            return {"status": "ok", "token": jwt.encode(payload, SECRET_KEY, algorithm=ALGORITHM), "name": name, "role": role, "shift_type": shift_type}

@app.post("/api/change_password")
async def change_password(data: dict, payload: dict = Depends(verify_token)):
    old_pass, new_pass = data.get("old_password"), data.get("new_password")
    if not old_pass or not new_pass or len(new_pass) < 4: raise HTTPException(400, "رمز جدید نامعتبر است.")
    async with aiosqlite.connect(DB_NAME) as db:
        async with db.execute("SELECT id FROM users WHERE id=? AND password_hash=?", (int(payload["sub"]), hash_password(old_pass))) as cursor:
            if not await cursor.fetchone(): raise HTTPException(400, "رمز فعلی اشتباه است.")
        await db.execute("UPDATE users SET password_hash=? WHERE id=?", (hash_password(new_pass), int(payload["sub"])))
        await db.commit()
    return {"status": "ok"}

@app.get("/api/machines")
async def get_machines_public(payload: dict = Depends(verify_token)):
    async with aiosqlite.connect(DB_NAME) as db:
        async with db.execute("SELECT name FROM machines") as cursor: return {"machines": [r[0] for r in await cursor.fetchall()]}

@app.get("/api/operator/check_shift")
async def check_shift(date: str, machine: str, shift_type: Optional[str] = None, target_operator_id: Optional[int] = None, payload: dict = Depends(verify_token)):
    date = clean_date(date)
    op_id = target_operator_id if target_operator_id else int(payload["sub"])
    effective_shift = shift_type if shift_type else payload.get("shift_type")
    if not effective_shift: raise HTTPException(400, "نوع شیفت نامشخص است.")
    async with aiosqlite.connect(DB_NAME) as db:
        async with db.execute("SELECT id, operator_id, operator_name, status, date, shift_type FROM shifts WHERE machine=? AND shift_type=? AND status IN ('approved', 'pending', 'rejected')", (machine, effective_shift)) as cursor:
            rows = await cursor.fetchall()
    for row in rows:
        if clean_date(row[4]) == date:
            return {"status": "exists", "shift_id": row[0], "owner_id": row[1], "owner_name": row[2], "is_mine": (str(row[1]) == str(op_id)), "shift_status": row[3]}
    return {"status": "new"}

@app.get("/api/operator/shift/{shift_id}")
async def get_shift_detail(shift_id: int, payload: dict = Depends(verify_token)):
    async with aiosqlite.connect(DB_NAME) as db:
        async with db.execute("SELECT * FROM shifts WHERE id=?", (shift_id,)) as cursor:
            row = await cursor.fetchone()
            if row: return {"status": "ok", "data": {"id": row[0], "machine": row[5], "counter": row[6], "design": row[7], "set_number": row[8], "parts": row[9], "photo_path": row[10], "date": row[3], "zero_reason": row[12], "zero_note": row[14] if len(row)>14 else "", "request_bonus": row[15] if len(row)>15 else 0, "is_chador": row[16] if len(row)>16 else 0, "chador_count": row[17] if len(row)>17 else 0, "chador_invoice": row[18] if len(row)>18 else ""}}
            raise HTTPException(404, "یافت نشد")

@app.get("/api/operator/last_shifts")
async def get_last_shifts(machine: Optional[str] = None, target_operator_id: Optional[int] = None, target_shift_type: Optional[str] = None, payload: dict = Depends(verify_token)):
    op_id = target_operator_id if target_operator_id else int(payload["sub"])
    shift = target_shift_type if target_shift_type else payload.get("shift_type")
    async with aiosqlite.connect(DB_NAME) as db:
        query_same = "SELECT date, shift_type, machine, counter, design_code, set_number, parts, status, zero_reason FROM shifts WHERE operator_id=? AND shift_type=? "
        params_same = [op_id, shift]
        if machine: query_same += "AND machine=? "; params_same.append(machine)
        query_same += "ORDER BY date DESC LIMIT 1"
        opp_shift = 'شب' if shift == 'صبح' else 'صبح'
        query_opp = "SELECT date, shift_type, machine, counter, design_code, set_number, parts, status, zero_reason, operator_name FROM shifts WHERE shift_type=? AND status IN ('approved', 'pending') "
        params_opp = [opp_shift]
        if machine: query_opp += "AND machine=? "; params_opp.append(machine)
        query_opp += "ORDER BY date DESC LIMIT 1"
        async with db.execute(query_same, tuple(params_same)) as cursor: row_same = await cursor.fetchone()
        async with db.execute(query_opp, tuple(params_opp)) as cursor: row_opp = await cursor.fetchone()
        def format_row(r):
            if not r: return {"exists": False}
            return {"exists": True, "data": {"date": r[0], "day_name": get_day_name(r[0]), "shift_type": r[1], "machine": r[2], "counter": r[3], "design": r[4], "set_number": r[5], "parts": r[6], "status": r[7], "zero_reason": r[8], "op_name": r[9] if len(r)>9 else ""}}
        return {"same": format_row(row_same), "opposite": format_row(row_opp)}

@app.get("/api/operator/immediate_prev_info")
async def get_immediate_prev_info(date: str, machine: str, shift_type: str, target_operator_id: Optional[int] = None, payload: dict = Depends(verify_token)):
    date = clean_date(date)
    try:
        y, m, d = map(int, date.split('-')); curr_date = jdatetime.date(y, m, d)
        if 'شب' in shift_type: expected_date = date; expected_shift = 'صبح'
        else: expected_date = (curr_date - jdatetime.timedelta(days=1)).strftime("%Y-%m-%d"); expected_shift = 'شب'
    except: return {"exists": False}
    async with aiosqlite.connect(DB_NAME) as db:
        async with db.execute("SELECT date, shift_type, machine, counter, design_code, set_number, parts, status, zero_reason, operator_name, jig_bonus FROM shifts WHERE machine LIKE ? AND shift_type LIKE ?", (f"%{machine.strip()}%", f"%{expected_shift.strip()}%")) as cursor:
            rows = await cursor.fetchall()
    for r in rows:
        if clean_date(r[0]) == expected_date:
            if r[7] == 'rejected': return {"exists": False, "rejected": True, "expected_date": expected_date, "expected_shift": expected_shift}
            return {"exists": True, "data": {"date": r[0], "day_name": get_day_name(r[0]), "shift_type": r[1], "machine": r[2], "counter": r[3], "design": r[4], "set_number": r[5], "parts": r[6], "status": r[7], "zero_reason": r[8], "operator_name": r[9], "jig_bonus": r[10] if len(r)>10 and r[10] else 0}}
    return {"exists": False, "expected_date": expected_date, "expected_shift": expected_shift}

@app.get("/api/operator/suggest_date")
async def suggest_date(machine: Optional[str] = None, target_operator_id: Optional[str] = None, target_shift_type: Optional[str] = None, payload: dict = Depends(verify_token)):
    op_id = int(target_operator_id) if target_operator_id else int(payload["sub"])
    shift = target_shift_type if target_shift_type else payload.get("shift_type")
    async with aiosqlite.connect(DB_NAME) as db:
        query = "SELECT date FROM shifts WHERE operator_id=? AND shift_type=? "
        params = [op_id, shift]
        if machine: query += "AND machine=? "; params.append(machine)
        async with db.execute(query, params) as cursor: rows = await cursor.fetchall()
    valid_dates = []
    for r in rows:
        if not r[0]: continue
        try:
            y, m, d = map(int, clean_date(r[0]).split('-')); valid_dates.append(jdatetime.date(y, m, d))
        except: pass
    if not valid_dates: return {"date": jdatetime.date.today().strftime("%Y-%m-%d")}
    valid_dates.sort()
    today = jdatetime.date.today()
    check_date = valid_dates[0]
    while check_date <= today:
        if check_date not in valid_dates and check_date.weekday() != 6: return {"date": check_date.strftime("%Y-%m-%d")}
        check_date += jdatetime.timedelta(days=1)
    next_date = max(valid_dates) + jdatetime.timedelta(days=1)
    while next_date.weekday() == 6: next_date += jdatetime.timedelta(days=1)
    return {"date": next_date.strftime("%Y-%m-%d")}

@app.post("/api/operator/preview_work")
async def preview_work(machine: str = Form(...), date: str = Form(...), counter: int = Form(...), set_number: int = Form(0), parts: str = Form(""), is_chador: str = Form("false"), request_bonus: str = Form("false"), target_operator_id: Optional[int] = None, target_shift_type: Optional[str] = None, payload: dict = Depends(verify_token)):
    try:
        date = clean_date(date)
        op_id = target_operator_id if target_operator_id else int(payload["sub"])
        shift = target_shift_type if target_shift_type else payload.get("shift_type")
        await check_missing_shifts(op_id, date, machine, shift)
        is_chador_val = 1 if is_chador == "true" else 0
        immediate_prev = await get_immediate_previous_shift(machine, date, shift)
        pending_warning = False; missing_prev_error = False
        if not immediate_prev:
            if shift == 'شب': q, p = "SELECT id FROM shifts WHERE machine=? AND date=? AND shift_type='صبح'", (machine, date)
            else:
                try:
                    y, m, d = map(int, date.split('-')); prev_d = (jdatetime.date(y, m, d) - jdatetime.timedelta(days=1)).strftime("%Y-%m-%d")
                    q, p = "SELECT id FROM shifts WHERE machine=? AND date=? AND shift_type='شب'", (machine, prev_d)
                except: q, p = "", ()
            has_prev_record = False
            if q:
                async with aiosqlite.connect(DB_NAME) as db:
                    async with db.execute(q, p) as cursor:
                        if await cursor.fetchone(): has_prev_record = True
            if not has_prev_record: missing_prev_error = True
        work, is_first = await calculate_work_logic(machine, date, shift, counter, set_number, parts, is_chador=is_chador_val)
        if missing_prev_error: work = None
        if work is not None and work < 0: raise HTTPException(400, "کارکرد منفی است!")
        if work is not None and work > 600000: raise HTTPException(400, "کارکرد غیرعادی است.")
        return {"work": work, "pending_warning": pending_warning, "missing_prev_error": missing_prev_error}
    except Exception as e:
        if isinstance(e, HTTPException): raise e
        raise HTTPException(500, str(e))

@app.post("/api/submit_shift")
async def submit_shift(machine: str = Form(...), date: str = Form(...), design_code: str = Form(""), counter: int = Form(...), set_number: int = Form(0), parts: str = Form(""), photo: UploadFile = File(...), request_bonus: str = Form("false"), is_chador: str = Form("false"), chador_count: int = Form(0), chador_invoice: Optional[str] = Form(None), is_repair: str = Form("false"), repair_data: Optional[str] = Form(None), payload: dict = Depends(verify_token)):
    if payload.get("role") != "operator": raise HTTPException(403, "دسترسی غیرمجاز")
    try:
        date = clean_date(date)
        await check_missing_shifts(int(payload["sub"]), date, machine, payload["shift_type"])
        
        if not photo:
            raise HTTPException(400, "عکس دستگاه الزامی است.")
            
        contents = await photo.read()
        if len(contents) > 5 * 1024 * 1024: 
            raise HTTPException(400, "حجم عکس بیشتر از ۵ مگابایت است. لطفا عکس کم‌حجم‌تری انتخاب کنید.")
            
        safe_name = machine.replace(" ", "-")
        photo_path = f"{PHOTO_DIR}/{date}_{payload['shift_type']}_{payload['sub']}_{safe_name}.jpg"
        with open(photo_path, "wb") as buffer: buffer.write(contents)
        
        is_chador_val = 1 if is_chador == "true" else 0
        is_repair_val = 1 if is_repair == "true" else 0
        work, _ = await calculate_work_logic(machine, date, payload["shift_type"], counter, set_number, parts, is_chador=is_chador_val, is_repair=is_repair_val)
        if work is not None and work < 0: raise HTTPException(400, "کارکرد منفی است!")
        if work is not None and work > 600000: raise HTTPException(400, "کارکرد غیرعادی است.")
        
        bonus_val = 60000 if request_bonus == "true" else 0
        async with aiosqlite.connect(DB_NAME) as db:
            async with db.execute("SELECT id, date FROM shifts WHERE machine=? AND shift_type=? AND status IN ('approved', 'pending', 'rejected')", (machine, payload["shift_type"])) as cursor:
                for r in await cursor.fetchall():
                    if clean_date(r[1]) == date: raise HTTPException(400, "قبلا ثبت شده است.")
            await db.execute("INSERT INTO shifts (operator_id, operator_name, date, shift_type, machine, counter, design_code, set_number, parts, photo_path, status, jig_bonus, is_chador, chador_count, chador_invoice, is_repair, repair_data) VALUES (?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?)", (payload["sub"], payload["name"], date, payload["shift_type"], machine, counter, design_code, set_number, parts, photo_path, "pending", bonus_val, is_chador_val, chador_count, chador_invoice, is_repair_val, repair_data))
            await db.commit()
        return {"status": "ok"}
    except Exception as e:
        if isinstance(e, HTTPException): raise e
        raise HTTPException(500, f"خطای سرور: {str(e)}")

@app.post("/api/operator/submit_zero")
async def submit_zero(data: dict, payload: dict = Depends(verify_token)):
    try:
        date = clean_date(data.get("date")); machine = data.get("machine"); shift_type = data.get("shift_type", payload.get("shift_type"))
        await check_missing_shifts(int(payload["sub"]), date, machine, shift_type)
        async with aiosqlite.connect(DB_NAME) as db:
            async with db.execute("SELECT id, date FROM shifts WHERE machine=? AND shift_type=? AND status IN ('approved', 'pending', 'rejected')", (machine, shift_type)) as cursor:
                for r in await cursor.fetchall():
                    if clean_date(r[1]) == date: raise HTTPException(400, "قبلا ثبت شده است.")
            await db.execute("INSERT INTO shifts (operator_id, operator_name, date, shift_type, machine, counter, design_code, set_number, parts, photo_path, status, zero_reason, zero_note) VALUES (?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?)", (payload["sub"], payload["name"], date, shift_type, machine, 0, "000", 0, "", "", "pending", data.get("zero_reason"), data.get("zero_note", "")))
            await db.commit()
        return {"status": "ok"}
    except Exception as e:
        if isinstance(e, HTTPException): raise e
        raise HTTPException(500, str(e))

@app.get("/api/admin/all_shifts")
async def get_all_shifts(start_date: str, end_date: str, payload: dict = Depends(verify_admin)):
    async with aiosqlite.connect(DB_NAME) as db:
        async with db.execute("SELECT * FROM shifts WHERE date BETWEEN ? AND ? ORDER BY date DESC, CASE shift_type WHEN 'صبح' THEN 1 ELSE 2 END ASC", (clean_date(start_date), clean_date(end_date))) as cursor:
            rows = await cursor.fetchall()
    shifts = []
    for r in rows:
        work_val = None if r[12] else (await calculate_work_logic(r[5], r[3], r[4], r[6], r[8], r[9], r[15] if len(r)>15 else 0, r[16] if len(r)>16 else 0))[0]
        shifts.append({"id": r[0], "op_id": r[1], "op_name": r[2], "date": r[3], "day_name": get_day_name(r[3]), "shift": r[4], "machine": r[5], "counter": r[6], "design": r[7], "set_num": r[8], "parts": r[9], "photo": r[10], "status": r[11], "zero_reason": r[12], "zero_note": r[14] if len(r)>14 else "", "is_chador": r[16] if len(r)>16 else 0, "chador_count": r[17] if len(r)>17 else 0, "chador_invoice": r[18] if len(r)>18 else "", "work": work_val})
    return {"status": "ok", "shifts": shifts}

@app.get("/api/admin/pending_shifts")
async def get_pending_shifts(payload: dict = Depends(verify_admin)):
    async with aiosqlite.connect(DB_NAME) as db:
        async with db.execute("SELECT * FROM shifts WHERE status='pending' ORDER BY date DESC, CASE shift_type WHEN 'صبح' THEN 1 ELSE 2 END ASC") as cursor:
            rows = await cursor.fetchall()
    result = []
    for r in rows:
        work_val = None if r[12] else (await calculate_work_logic(r[5], r[3], r[4], r[6], r[8], r[9], r[15] if len(r)>15 else 0, r[16] if len(r)>16 else 0))[0]
        prev_info = None
        immediate_prev = await get_immediate_previous_shift(r[5], r[3], r[4])
        if immediate_prev:
            prev_work = None if immediate_prev[12] else (await calculate_work_logic(immediate_prev[5], immediate_prev[3], immediate_prev[4], immediate_prev[6], immediate_prev[8], immediate_prev[9], immediate_prev[15] if len(immediate_prev)>15 else 0, immediate_prev[16] if len(immediate_prev)>16 else 0))[0]
            prev_info = {"date": immediate_prev[3], "shift_type": immediate_prev[4], "counter": immediate_prev[6], "design": immediate_prev[7], "set_num": immediate_prev[8], "parts": immediate_prev[9], "status": immediate_prev[11], "work": prev_work, "zero_reason": immediate_prev[12]}
        rank = await get_set_monthly_rank(r[5], r[3])
        result.append({"id": r[0], "op_name": r[2], "date": r[3], "day_name": get_day_name(r[3]), "shift": r[4], "machine": r[5], "counter": r[6], "design": r[7], "set_num": r[8], "parts": r[9], "photo": r[10], "status": r[11], "zero_reason": r[12], "zero_note": r[14] if len(r)>14 else "", "work": work_val, "potential_bonus": r[15] if len(r)>15 else 0, "is_chador": r[16] if len(r)>16 else 0, "chador_count": r[17] if len(r)>17 else 0, "monthly_set_rank": rank, "prev_info": prev_info})
    return {"status": "ok", "shifts": result}

@app.post("/api/admin/approve_shift/{shift_id}")
async def approve_shift(shift_id: int, apply_bonus: bool = False, payload: dict = Depends(verify_admin)):
    async with aiosqlite.connect(DB_NAME) as db:
        await db.execute("UPDATE shifts SET status='approved', jig_bonus=? WHERE id=?", (60000 if apply_bonus else 0, shift_id))
        await db.commit(); return {"status": "ok"}

@app.post("/api/admin/reject_shift/{shift_id}")
async def reject_shift(shift_id: int, payload: dict = Depends(verify_admin)):
    async with aiosqlite.connect(DB_NAME) as db:
        await db.execute("UPDATE shifts SET status='rejected' WHERE id=?", (shift_id,)); await db.commit(); return {"status": "ok"}

@app.delete("/api/admin/delete_shift/{shift_id}")
async def delete_shift(shift_id: int, payload: dict = Depends(verify_admin)):
    async with aiosqlite.connect(DB_NAME) as db:
        await db.execute("DELETE FROM shifts WHERE id=?", (shift_id,)); await db.commit(); return {"status": "ok"}

@app.post("/api/admin/manual_shift")
async def manual_shift(operator_id: int = Form(...), date: str = Form(...), shift_type: str = Form(...), machine: str = Form(...), counter: int = Form(...), design_code: str = Form(""), set_number: int = Form(0), parts: str = Form(""), is_chador: str = Form("false"), chador_count: int = Form(0), chador_invoice: Optional[str] = Form(None), is_repair: str = Form("false"), repair_data: Optional[str] = Form(None), zero_reason: Optional[str] = Form(None), zero_note: Optional[str] = Form(None), request_bonus: str = Form("false"), photo: Optional[UploadFile] = File(None), payload: dict = Depends(verify_admin)):
    try:
        date = clean_date(date)
        async with aiosqlite.connect(DB_NAME) as db:
            async with db.execute("SELECT name FROM users WHERE id=?", (operator_id,)) as cursor:
                row = await cursor.fetchone(); op_name = row[0] if row else "نامشخص"
            final_photo = ""
            if photo:
                safe_name = machine.replace(" ", "-"); photo_path = f"{PHOTO_DIR}/{date}_{shift_type}_{operator_id}_{safe_name}.jpg"
                contents = await photo.read()
                if len(contents) > 10 * 1024 * 1024: raise HTTPException(400, "حجم عکس بیشتر از ۱۰ مگابایت است.")
                with open(photo_path, "wb") as buffer: buffer.write(contents)
                final_photo = photo_path
            await db.execute("INSERT INTO shifts (operator_id, operator_name, date, shift_type, machine, counter, design_code, set_number, parts, photo_path, status, admin_note, zero_reason, zero_note, jig_bonus, is_chador, chador_count, chador_invoice, is_repair, repair_data) VALUES (?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?)", (operator_id, op_name, date, shift_type, machine, counter, design_code, set_number, parts, final_photo, "approved", "ثبت دستی", zero_reason, zero_note, 60000 if request_bonus == "true" else 0, 1 if is_chador == "true" else 0, chador_count, chador_invoice, 1 if is_repair == "true" else 0, repair_data))
            await db.commit(); return {"status": "ok"}
    except Exception as e: raise HTTPException(500, str(e))

@app.put("/api/admin/edit_shift/{shift_id}")
async def admin_edit_shift(shift_id: int, operator_id: int = Form(...), date: str = Form(...), shift_type: str = Form(...), machine: str = Form(...), counter: int = Form(...), design_code: str = Form(""), set_number: int = Form(0), parts: str = Form(""), is_chador: str = Form("false"), chador_count: int = Form(0), chador_invoice: Optional[str] = Form(None), is_repair: str = Form("false"), repair_data: Optional[str] = Form(None), zero_reason: Optional[str] = Form(None), zero_note: Optional[str] = Form(None), request_bonus: str = Form("false"), photo: Optional[UploadFile] = File(None), payload: dict = Depends(verify_admin)):
    try:
        date = clean_date(date)
        async with aiosqlite.connect(DB_NAME) as db:
            async with db.execute("SELECT name FROM users WHERE id=?", (operator_id,)) as cursor:
                row = await cursor.fetchone(); op_name = row[0] if row else "نامشخص"
            async with db.execute("SELECT photo_path FROM shifts WHERE id=?", (shift_id,)) as c:
                old_row = await c.fetchone(); final_photo = old_row[0] if old_row and old_row[0] else ""
            if photo:
                safe_name = machine.replace(" ", "-"); photo_path = f"{PHOTO_DIR}/{date}_{shift_type}_{operator_id}_{safe_name}.jpg"
                contents = await photo.read()
                if len(contents) > 10 * 1024 * 1024: raise HTTPException(400, "حجم عکس بیشتر از ۱۰ مگابایت است.")
                with open(photo_path, "wb") as buffer: buffer.write(contents)
                final_photo = photo_path
            await db.execute("UPDATE shifts SET operator_id=?, operator_name=?, machine=?, date=?, shift_type=?, counter=?, design_code=?, set_number=?, parts=?, photo_path=?, is_chador=?, chador_count=?, chador_invoice=?, is_repair=?, repair_data=?, zero_reason=?, zero_note=?, jig_bonus=?, status='approved' WHERE id=?", (operator_id, op_name, machine, date, shift_type, counter, design_code, set_number, parts, final_photo, 1 if is_chador == "true" else 0, chador_count, chador_invoice, 1 if is_repair == "true" else 0, repair_data, zero_reason, zero_note, 60000 if request_bonus == "true" else 0, shift_id))
            await db.commit(); return {"status": "ok"}
    except Exception as e: raise HTTPException(500, str(e))

@app.get("/api/admin/machines")
async def get_machines_admin(payload: dict = Depends(verify_admin)):
    async with aiosqlite.connect(DB_NAME) as db:
        async with db.execute("SELECT name, reset_period, start_counter FROM machines") as cursor:
            return {"machines": [{"name": r[0], "reset_period": r[1], "start_counter": r[2]} for r in await cursor.fetchall()]}

@app.post("/api/admin/machines")
async def add_machine(data: MachineData, payload: dict = Depends(verify_admin)):
    async with aiosqlite.connect(DB_NAME) as db:
        try:
            await db.execute("INSERT INTO machines (name, reset_period, start_counter) VALUES (?, ?, ?)", (data.name, data.reset_period, data.start_counter))
            await db.commit(); return {"status": "ok"}
        except: raise HTTPException(400, "چرخ تکراری است")

@app.put("/api/admin/machines/{machine_name}")
async def update_machine(machine_name: str, data: UpdateMachineData, payload: dict = Depends(verify_admin)):
    async with aiosqlite.connect(DB_NAME) as db:
        await db.execute("UPDATE machines SET reset_period=?, start_counter=? WHERE name=?", (data.reset_period, data.start_counter, machine_name)); await db.commit(); return {"status": "ok"}

@app.get("/api/admin/duration_analysis")
async def get_duration_analysis(year: int, month: int, payload: dict = Depends(verify_admin)):
    start_str = f"{year}-{month:02d}-01"; days_in_month = 31 if month <= 6 else (30 if month <= 11 else (29 if not jdatetime.date(year, 12, 1).isleap() else 30)); end_str = jdatetime.date(year, month, days_in_month).strftime("%Y-%m-%d")
    async with aiosqlite.connect(DB_NAME) as db:
        async with db.execute("SELECT machine, design_code, set_number, COUNT(id) FROM shifts WHERE status='approved' AND zero_reason IS NULL AND date >= ? AND date <= ? GROUP BY machine, design_code, set_number", (start_str, end_str)) as cursor:
            rows = await cursor.fetchall()
    stats = {}
    for r in rows:
        mach, design, set_num, shifts = r; days_taken = shifts / 2.0
        if mach not in stats: stats[mach] = {}
        if design not in stats[mach]: stats[mach][design] = {'shifts': 0, 'days': 0, 'sets': 0}
        stats[mach][design]['shifts'] += shifts; stats[mach][design]['days'] += days_taken; stats[mach][design]['sets'] += 1
    result = {}
    for mach, designs in stats.items():
        result[mach] = {}
        for design, d in designs.items():
            result[mach][design] = {"avg_shifts": round(d['shifts'] / d['sets'], 1), "avg_days": round(d['days'] / d['sets'], 1), "total_sets": d['sets'], "total_shifts": d['shifts']}
    return {"status": "ok", "data": result}

@app.get("/api/admin/search_shifts")
async def search_shifts(design_code: Optional[str] = None, set_number: Optional[int] = None, parts: Optional[str] = None, machine: Optional[str] = None, shift: Optional[str] = None, start_date: Optional[str] = None, end_date: Optional[str] = None, sort_order: str = "desc", payload: dict = Depends(verify_admin)):
    query = "SELECT * FROM shifts WHERE 1=1"; params = []
    if design_code: query += " AND design_code LIKE ?"; params.append(f"%{design_code}%")
    if set_number is not None and set_number > 0: query += " AND set_number = ?"; params.append(set_number)
    if parts: query += " AND parts LIKE ?"; params.append(f"%{parts}%")
    if machine and machine != "all": query += " AND machine = ?"; params.append(machine)
    if shift and shift != "all": query += " AND shift_type = ?"; params.append(shift)
    if start_date: query += " AND date >= ?"; params.append(clean_date(start_date))
    if end_date: query += " AND date <= ?"; params.append(clean_date(end_date))
    query += f" ORDER BY date {('DESC' if sort_order == 'desc' else 'ASC')}, CASE shift_type WHEN 'صبح' THEN 1 ELSE 2 END ASC"
    async with aiosqlite.connect(DB_NAME) as db:
        async with db.execute(query, params) as cursor: rows = await cursor.fetchall()
    shifts = []
    for r in rows:
        work_val = None if r[12] else (await calculate_work_logic(r[5], r[3], r[4], r[6], r[8], r[9], r[15] if len(r)>15 else 0, r[16] if len(r)>16 else 0))[0]
        shifts.append({"id": r[0], "op_name": r[2], "date": r[3], "day_name": get_day_name(r[3]), "shift": r[4], "machine": r[5], "counter": r[6], "design": r[7], "set_num": r[8], "parts": r[9], "photo": r[10], "status": r[11], "zero_reason": r[12], "zero_note": r[14] if len(r)>14 else "", "is_chador": r[16] if len(r)>16 else 0, "chador_count": r[17] if len(r)>17 else 0, "chador_invoice": r[18] if len(r)>18 else "", "work": work_val})
    return {"status": "ok", "shifts": shifts, "total": len(shifts)}

@app.get("/api/admin/users")
async def get_users(payload: dict = Depends(verify_admin)):
    async with aiosqlite.connect(DB_NAME) as db:
        async with db.execute("SELECT id, name, phone, role, shift_type FROM users") as cursor:
            return {"users": [{"id": r[0], "name": r[1], "phone": r[2], "role": r[3], "shift_type": r[4]} for r in await cursor.fetchall()]}

@app.post("/api/admin/create_user")
async def create_user(data: CreateUserData, payload: dict = Depends(verify_admin)):
    async with aiosqlite.connect(DB_NAME) as db:
        try:
            await db.execute("INSERT INTO users (phone, password_hash, name, role, shift_type) VALUES (?, ?, ?, ?, ?)", (normalize_phone(data.phone_number), hash_password(data.password), data.name, data.role, data.shift_type if data.role == "operator" else None))
            await db.commit(); return {"status": "ok"}
        except: raise HTTPException(400, "شماره تکراری است")

@app.put("/api/admin/users/{user_id}")
async def update_user(user_id: int, data: UpdateUserData, payload: dict = Depends(verify_admin)):
    async with aiosqlite.connect(DB_NAME) as db:
        if data.password: await db.execute("UPDATE users SET name=?, shift_type=?, password_hash=? WHERE id=?", (data.name, data.shift_type, hash_password(data.password), user_id))
        else: await db.execute("UPDATE users SET name=?, shift_type=? WHERE id=?", (data.name, data.shift_type, user_id))
        await db.commit(); return {"status": "ok"}

@app.get("/api/get_weeks")
async def get_weeks(year: int, month: int, payload: dict = Depends(verify_token)):
    month_names = ['فروردین', 'اردیبهشت', 'خرداد', 'تیر', 'مرداد', 'شهریور', 'مهر', 'آبان', 'آذر', 'دی', 'بهمن', 'اسفند']; m_name = month_names[month-1]
    try: first_day = jdatetime.date(year, month, 1)
    except: return {"weeks": []}
    wd = first_day.weekday(); start_of_week1 = first_day + jdatetime.timedelta(days=1) if wd == 6 else first_day - jdatetime.timedelta(days=wd)
    days_in_month = 31 if month <= 6 else (30 if month <= 11 else (29 if not jdatetime.date(year, 12, 1).isleap() else 30)); last_day = jdatetime.date(year, month, days_in_month)
    weeks = []; curr = start_of_week1; week_num = 1
    while curr <= last_day:
        end_of_week = curr + jdatetime.timedelta(days=6); overlap_days = (min(end_of_week, last_day) - max(curr, first_day)).days + 1
        if overlap_days > 0:
            if not (overlap_days == 1 and curr < first_day):
                label = f"هفته {['اول','دوم','سوم','چهارم','پنجم','ششم'][week_num-1]}"
                if curr.month != month: label += f" ({overlap_days} روز اول {m_name})"
                elif end_of_week.month != month: label += f" ({overlap_days} روز آخر {m_name})"
                weeks.append({"value": f"{week_num}", "label": label}); week_num += 1
        curr = end_of_week + jdatetime.timedelta(days=1)
    return {"weeks": weeks}

@app.get("/api/admin/salary_settings")
async def get_salary_settings(year: int, month: int, payload: dict = Depends(verify_admin)):
    async with aiosqlite.connect(DB_NAME) as db:
        async with db.execute("SELECT price, chador_price, show_salary, show_opposite_salary, min_daily, min_weekly, min_monthly, min_daily_morning, min_daily_night, min_weekly_morning, min_weekly_night, min_monthly_morning, min_monthly_night FROM monthly_prices WHERE year=? AND month=?", (year, month)) as cursor:
            row = await cursor.fetchone()
            if row: 
                return {
                    "price": row[0], "chador_price": row[1], "show_salary": bool(row[2]), "show_opposite_salary": bool(row[3]),
                    "min_daily": row[4], "min_weekly": row[5], "min_monthly": row[6],
                    "min_daily_morning": row[7], "min_daily_night": row[8],
                    "min_weekly_morning": row[9], "min_weekly_night": row[10],
                    "min_monthly_morning": row[11], "min_monthly_night": row[12]
                }
    return {"price": 0, "chador_price": 0, "show_salary": False, "show_opposite_salary": False, "min_daily": 300000, "min_weekly": 1800000, "min_monthly": 7800000, "min_daily_morning": 200000, "min_daily_night": 400000, "min_weekly_morning": 1200000, "min_weekly_night": 2400000, "min_monthly_morning": 5200000, "min_monthly_night": 10400000}

@app.post("/api/admin/salary_settings")
async def save_salary_settings(year: int, month: int, price: float, chador_price: float, show_salary: bool, show_opposite_salary: bool, min_daily: int = 300000, min_weekly: int = 1800000, min_monthly: int = 7800000, min_daily_morning: int = 200000, min_daily_night: int = 400000, min_weekly_morning: int = 1200000, min_weekly_night: int = 2400000, min_monthly_morning: int = 5200000, min_monthly_night: int = 10400000, payload: dict = Depends(verify_admin)):
    async with aiosqlite.connect(DB_NAME) as db:
        await db.execute("INSERT OR REPLACE INTO monthly_prices (year, month, price, chador_price, show_salary, show_opposite_salary, min_daily, min_weekly, min_monthly, min_daily_morning, min_daily_night, min_weekly_morning, min_weekly_night, min_monthly_morning, min_monthly_night) VALUES (?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?)", (year, month, price, chador_price, 1 if show_salary else 0, 1 if show_opposite_salary else 0, min_daily, min_weekly, min_monthly, min_daily_morning, min_daily_night, min_weekly_morning, min_weekly_night, min_monthly_morning, min_monthly_night))
        await db.commit(); return {"status": "ok"}

@app.post("/api/admin/salary_settings")
async def save_salary_settings(year: int, month: int, price: float, chador_price: float, show_salary: bool, show_opposite_salary: bool, min_daily: int = 300000, min_weekly: int = 1800000, min_monthly: int = 7800000, payload: dict = Depends(verify_admin)):
    async with aiosqlite.connect(DB_NAME) as db:
        await db.execute("INSERT OR REPLACE INTO monthly_prices (year, month, price, chador_price, show_salary, show_opposite_salary, min_daily, min_weekly, min_monthly) VALUES (?, ?, ?, ?, ?, ?, ?, ?, ?)", (year, month, price, chador_price, 1 if show_salary else 0, 1 if show_opposite_salary else 0, min_daily, min_weekly, min_monthly))
        await db.commit(); return {"status": "ok"}

@app.get("/api/admin/monthly_financials")
async def get_monthly_financials(year: int, month: int, payload: dict = Depends(verify_admin)):
    async with aiosqlite.connect(DB_NAME) as db:
        async with db.execute("SELECT name, shift_type FROM users WHERE role='operator'") as cursor: users = await cursor.fetchall()
        async with db.execute("SELECT DISTINCT operator_name, shift_type, machine FROM shifts WHERE status='approved' AND date LIKE ?", (f"{year}-{month:02d}-%",)) as cursor: worked_machines = await cursor.fetchall()
        machines_by_op = {}
        for wm in worked_machines:
            machines_by_op.setdefault(f"{wm[1]} {wm[0]}", set()).add(wm[2])
        result = []
        for u in users:
            op_name, op_shift = u; key = f"{op_shift} {op_name}"
            async with db.execute("SELECT reward, reward_title, penalty, penalty_title FROM monthly_shift_financials WHERE year=? AND month=? AND operator_name=? AND shift_type=?", (year, month, op_name, op_shift)) as cursor:
                fin = await cursor.fetchone(); r = fin[0] if fin else 0; r_t = fin[1] if fin else ""; p = fin[2] if fin else 0; p_t = fin[3] if fin else ""
            machines_data = []
            for mach in machines_by_op.get(key, []):
                async with db.execute("SELECT reward, reward_title, penalty, penalty_title FROM monthly_machine_financials WHERE year=? AND month=? AND operator_name=? AND shift_type=? AND machine=?", (year, month, op_name, op_shift, mach)) as cursor:
                    m_fin = await cursor.fetchone(); machines_data.append({"machine": mach, "reward": m_fin[0] if m_fin else 0, "reward_title": m_fin[1] if m_fin else "", "penalty": m_fin[2] if m_fin else 0, "penalty_title": m_fin[3] if m_fin else ""})
            result.append({"op_name": op_name, "shift_type": op_shift, "reward": r, "reward_title": r_t, "penalty": p, "penalty_title": p_t, "machines": machines_data})
        return {"status": "ok", "details": result}

@app.post("/api/admin/monthly_financials")
async def save_monthly_financials(data: dict, year: int, month: int, payload: dict = Depends(verify_admin)):
    async with aiosqlite.connect(DB_NAME) as db:
        await db.execute("DELETE FROM monthly_shift_financials WHERE year=? AND month=?", (year, month))
        await db.execute("DELETE FROM monthly_machine_financials WHERE year=? AND month=?", (year, month))
        for shift_item in data.get("shift_financials", []):
            await db.execute("INSERT INTO monthly_shift_financials (year, month, operator_name, shift_type, reward, reward_title, penalty, penalty_title) VALUES (?, ?, ?, ?, ?, ?, ?, ?)", (year, month, shift_item["op_name"], shift_item["shift_type"], shift_item.get("reward", 0), shift_item.get("reward_title", ""), shift_item.get("penalty", 0), shift_item.get("penalty_title", "")))
        for mach_item in data.get("machine_financials", []):
            await db.execute("INSERT INTO monthly_machine_financials (year, month, operator_name, shift_type, machine, reward, reward_title, penalty, penalty_title) VALUES (?, ?, ?, ?, ?, ?, ?, ?, ?)", (year, month, mach_item["op_name"], mach_item["shift_type"], mach_item["machine"], mach_item.get("reward", 0), mach_item.get("reward_title", ""), mach_item.get("penalty", 0), mach_item.get("penalty_title", "")))
        await db.commit(); return {"status": "ok"}

@app.get("/api/reports/weekly")
async def get_weekly_report(year: int, month: int, week_num: int, payload: dict = Depends(verify_token)):
    month_names = ['فروردین', 'اردیبهشت', 'خرداد', 'تیر', 'مرداد', 'شهریور', 'مهر', 'آبان', 'آذر', 'دی', 'بهمن', 'اسفند']
    week_names = ['اول', 'دوم', 'سوم', 'چهارم', 'پنجم', 'ششم']
    try: first_day = jdatetime.date(year, month, 1)
    except: return {"status": "empty"}
    wd = first_day.weekday()
    start_of_week1 = first_day + jdatetime.timedelta(days=1) if wd == 6 else first_day - jdatetime.timedelta(days=wd)
    days_in_month = 31 if month <= 6 else (30 if month <= 11 else (29 if not jdatetime.date(year, 12, 1).isleap() else 30))
    last_day = jdatetime.date(year, month, days_in_month)
    target_start = None; target_end = None; curr = start_of_week1; w_num = 1
    while curr <= last_day:
        end_of_week = curr + jdatetime.timedelta(days=6)
        overlap_days = (min(end_of_week, last_day) - max(curr, first_day)).days + 1
        if overlap_days > 0:
            if not (overlap_days == 1 and curr < first_day):
                if w_num == week_num: target_start = curr; target_end = end_of_week; break
                w_num += 1
        curr = end_of_week + jdatetime.timedelta(days=1)
    if not target_start: return {"status": "empty"}
    start_str = target_start.strftime("%Y-%m-%d"); end_str = target_end.strftime("%Y-%m-%d")
    week_title = f"هفته {week_names[week_num-1]} {month_names[month-1]}"
    
    is_admin = payload.get("role") == "admin"
    async with aiosqlite.connect(DB_NAME) as db:
        async with db.execute("SELECT price, chador_price, show_salary, show_opposite_salary, min_daily, min_weekly, min_daily_morning, min_daily_night, min_weekly_morning, min_weekly_night FROM monthly_prices WHERE year=? AND month=?", (year, month)) as c:
            price_row = await c.fetchone()
            
        if price_row:
            price = price_row[0] or 0; chador_price = price_row[1] or 0
            show_salary = True if is_admin else bool(price_row[2]); show_opposite_salary = True if is_admin else bool(price_row[3])
            min_daily = price_row[4] or 300000; min_weekly = price_row[5] or 1800000
            min_daily_morning = price_row[6] or 200000; min_daily_night = price_row[7] or 400000
            min_weekly_morning = price_row[8] or 1200000; min_weekly_night = price_row[9] or 2400000
        else:
            price = 0; chador_price = 0; show_salary = is_admin; show_opposite_salary = is_admin
            min_daily = 300000; min_weekly = 1800000
            min_daily_morning = 200000; min_daily_night = 400000
            min_weekly_morning = 1200000; min_weekly_night = 2400000

        async with db.execute("SELECT operator_name, shift_type, machine, counter, design_code, set_number, date, jig_bonus, id, parts, is_chador, chador_count, zero_reason FROM shifts WHERE status='approved'") as cursor: all_rows = await cursor.fetchall()
        
    rows = [r for r in all_rows if start_str <= clean_date(r[6]) <= end_str]
    if not rows: return {"status": "empty", "week_title": week_title, "start_date": start_str, "end_date": end_str, "min_daily": min_daily, "min_weekly": min_weekly, "min_daily_morning": min_daily_morning, "min_daily_night": min_daily_night, "min_weekly_morning": min_weekly_morning, "min_weekly_night": min_weekly_night}
    
    total_all = 0; total_salary = 0; machine_totals = {}; machine_days = {}; operator_shifts = {}; sets_by_machine = {}
    op_totals = {}; op_days = {}; op_machine_totals = {}; op_machine_days = {}; op_salaries = {}; op_machine_salaries = {}
    chador_counts = {}; chador_salaries = {}; clothes_salaries = {}; user_shift = payload.get("shift_type")

    for r in rows:
        op_name, shift, machine, counter, design, set_num, date, bonus, sid, parts, is_chador, chador_count, zero_reason = r
        machine = machine or ""; chador_count = chador_count or 0; is_chador = is_chador or 0
        work_val = 0 if zero_reason else (await calculate_work_logic(machine, date, shift, counter, set_num, parts, bonus, is_chador))[0] or 0
        is_opposite = (shift != user_shift); can_see_salary = True
        if not is_admin:
            if not show_salary: can_see_salary = False
            if is_opposite and not show_opposite_salary: can_see_salary = False
        op_key = f"{shift} {op_name}"; sal_val = 0
        if can_see_salary:
            if is_chador:
                sal_val = int(round(chador_count * (chador_price or 0))); chador_salaries[op_key] = chador_salaries.get(op_key, 0) + sal_val; chador_counts[op_key] = chador_counts.get(op_key, 0) + chador_count
            else:
                sal_val = int(round(work_val * (price or 0))); clothes_salaries[op_key] = clothes_salaries.get(op_key, 0) + sal_val
        total_all += work_val; total_salary += sal_val
        machine_totals[machine] = machine_totals.get(machine, 0) + work_val
        if work_val > 0:
            if machine not in machine_days: machine_days[machine] = set()
            machine_days[machine].add(clean_date(date))
        if op_key not in operator_shifts: operator_shifts[op_key] = {}
        operator_shifts[op_key][machine] = operator_shifts[op_key].get(machine, 0) + work_val
        op_totals[op_key] = op_totals.get(op_key, 0) + work_val; op_salaries[op_key] = op_salaries.get(op_key, 0) + sal_val
        if work_val > 0:
            if op_key not in op_days: op_days[op_key] = set()
            op_days[op_key].add(clean_date(date))
        if op_key not in op_machine_totals: op_machine_totals[op_key] = {}
        op_machine_totals[op_key][machine] = op_machine_totals[op_key].get(machine, 0) + work_val
        if op_key not in op_machine_salaries: op_machine_salaries[op_key] = {}
        op_machine_salaries[op_key][machine] = op_machine_salaries[op_key].get(machine, 0) + sal_val
        if work_val > 0:
            if op_key not in op_machine_days: op_machine_days[op_key] = {}
            if machine not in op_machine_days[op_key]: op_machine_days[op_key][machine] = set()
            op_machine_days[op_key][machine].add(clean_date(date))
        if machine not in sets_by_machine: sets_by_machine[machine] = {"list": [], "bonus_count": 0}
        if design and set_num: sets_by_machine[machine]["list"].append((str(design), str(set_num)))
        if bonus and int(bonus) > 0: sets_by_machine[machine]["bonus_count"] += 1

    sets_summary = []
    for machine, data in sets_by_machine.items():
        if not data["list"]: continue
        unique_sets = list(dict.fromkeys(data["list"]))
        rank = await get_set_monthly_rank(machine, end_str)
        sets_summary.append({"machine": machine, "count": data["bonus_count"], "sets_list": unique_sets, "rank": rank})
        
    today = jdatetime.date.today(); days_passed = 0
    if target_start <= today:
        end_check = min(today, target_end); check_date = target_start
        while check_date <= end_check:
            if check_date.weekday() != 6: days_passed += 1
            check_date += jdatetime.timedelta(days=1)
    if days_passed == 0: days_passed = 1 

    final_machine_totals = {m: {"total": w, "avg": w // days_passed} for m, w in machine_totals.items()}
    operator_averages = {k: v // days_passed for k, v in op_totals.items()}
    op_machine_averages = {k: {m: v // days_passed for m, v in mchs.items()} for k, mchs in op_machine_totals.items()}
        
    return {"status": "ok", "week_title": week_title, "start_date": start_str, "end_date": end_str, "total_all": total_all, "total_salary": total_salary, "show_salary": show_salary, "show_opposite_salary": show_opposite_salary, "machine_totals": final_machine_totals, "operator_shifts": operator_shifts, "sets_summary": sets_summary, "operator_averages": operator_averages, "op_machine_averages": op_machine_averages, "op_salaries": op_salaries, "op_machine_salaries": op_machine_salaries, "min_daily": min_daily, "min_weekly": min_weekly, "min_daily_morning": min_daily_morning, "min_daily_night": min_daily_night, "min_weekly_morning": min_weekly_morning, "min_weekly_night": min_weekly_night, "chador_counts": chador_counts, "chador_salaries": chador_salaries, "clothes_salaries": clothes_salaries, "price": price, "chador_price": chador_price}

@app.get("/api/reports/monthly")
async def get_monthly_report(year: int, month: int, payload: dict = Depends(verify_token)):
    month_names = ['فروردین', 'اردیبهشت', 'خرداد', 'تیر', 'مرداد', 'شهریور', 'مهر', 'آبان', 'آذر', 'دی', 'بهمن', 'اسفند']; m_name = month_names[month-1]
    try: first_day = jdatetime.date(year, month, 1)
    except: return {"status": "empty"}
    days_in_month = 31 if month <= 6 else (30 if month <= 11 else (29 if not jdatetime.date(year, 12, 1).isleap() else 30))
    start_str = first_day.strftime("%Y-%m-%d"); end_str = jdatetime.date(year, month, days_in_month).strftime("%Y-%m-%d")
    is_admin = payload.get("role") == "admin"
    
    async with aiosqlite.connect(DB_NAME) as db:
        async with db.execute("SELECT price, chador_price, show_salary, show_opposite_salary, min_daily, min_monthly, min_daily_morning, min_daily_night, min_monthly_morning, min_monthly_night FROM monthly_prices WHERE year=? AND month=?", (year, month)) as c:
            price_row = await c.fetchone()
            
        if price_row:
            price = price_row[0] or 0; chador_price = price_row[1] or 0
            show_salary = True if is_admin else bool(price_row[2]); show_opposite_salary = True if is_admin else bool(price_row[3])
            min_daily = price_row[4] or 300000; min_monthly = price_row[5] or 7800000
            min_daily_morning = price_row[6] or 200000; min_daily_night = price_row[7] or 400000
            min_monthly_morning = price_row[8] or 5200000; min_monthly_night = price_row[9] or 10400000
        else:
            price = 0; chador_price = 0; show_salary = is_admin; show_opposite_salary = is_admin
            min_daily = 300000; min_monthly = 7800000
            min_daily_morning = 200000; min_daily_night = 400000
            min_monthly_morning = 5200000; min_monthly_night = 10400000

        async with db.execute("SELECT operator_name, shift_type, machine, counter, design_code, set_number, date, jig_bonus, id, parts, is_chador, chador_count, zero_reason FROM shifts WHERE status='approved'") as cursor: all_rows = await cursor.fetchall()
        async with db.execute("SELECT operator_name, shift_type, reward, reward_title, penalty, penalty_title FROM monthly_shift_financials WHERE year=? AND month=?", (year, month)) as c: shift_fin_rows = await c.fetchall()
        async with db.execute("SELECT operator_name, shift_type, machine, reward, reward_title, penalty, penalty_title FROM monthly_machine_financials WHERE year=? AND month=?", (year, month)) as c: machine_fin_rows = await c.fetchall()
            
    rows = [r for r in all_rows if start_str <= clean_date(r[6]) <= end_str]
    if not rows: return {"status": "empty", "month_title": m_name, "min_daily": min_daily, "min_monthly": min_monthly, "min_daily_morning": min_daily_morning, "min_daily_night": min_daily_night, "min_monthly_morning": min_monthly_morning, "min_monthly_night": min_monthly_night}
    
    total_all = 0; total_salary = 0; machine_totals = {}; machine_days = {}; operator_shifts = {}; sets_by_machine = {}
    op_totals = {}; op_days = {}; op_machine_totals = {}; op_machine_days = {}; op_salaries = {}; op_machine_salaries = {}
    chador_counts = {}; chador_salaries = {}; clothes_salaries = {}; user_shift = payload.get("shift_type")
    
    shift_financials = {f"{fr[1]} {fr[0]}": {"reward": fr[2] or 0, "reward_title": fr[3], "penalty": fr[4] or 0, "penalty_title": fr[5]} for fr in shift_fin_rows}
    machine_financials = {}
    for mf in machine_fin_rows:
        machine_financials.setdefault(f"{mf[1]} {mf[0]}", {})[mf[2]] = {"reward": mf[3] or 0, "reward_title": mf[4], "penalty": mf[5] or 0, "penalty_title": mf[6]}

    for r in rows:
        op_name, shift, machine, counter, design, set_num, date, bonus, sid, parts, is_chador, chador_count, zero_reason = r
        machine = machine or ""; chador_count = chador_count or 0; is_chador = is_chador or 0
        work_val = 0 if zero_reason else (await calculate_work_logic(machine, date, shift, counter, set_num, parts, bonus, is_chador))[0] or 0
        is_opposite = (shift != user_shift); can_see_salary = True
        if not is_admin:
            if not show_salary: can_see_salary = False
            if is_opposite and not show_opposite_salary: can_see_salary = False
        op_key = f"{shift} {op_name}"; sal_val = 0
        if can_see_salary:
            if is_chador:
                sal_val = int(round(chador_count * (chador_price or 0))); chador_salaries[op_key] = chador_salaries.get(op_key, 0) + sal_val; chador_counts[op_key] = chador_counts.get(op_key, 0) + chador_count
            else:
                sal_val = int(round(work_val * (price or 0))); clothes_salaries[op_key] = clothes_salaries.get(op_key, 0) + sal_val
        total_all += work_val; total_salary += sal_val
        machine_totals[machine] = machine_totals.get(machine, 0) + work_val
        if work_val > 0:
            if machine not in machine_days: machine_days[machine] = set()
            machine_days[machine].add(clean_date(date))
        if op_key not in operator_shifts: operator_shifts[op_key] = {}
        operator_shifts[op_key][machine] = operator_shifts[op_key].get(machine, 0) + work_val
        op_totals[op_key] = op_totals.get(op_key, 0) + work_val; op_salaries[op_key] = op_salaries.get(op_key, 0) + sal_val
        if work_val > 0:
            if op_key not in op_days: op_days[op_key] = set()
            op_days[op_key].add(clean_date(date))
        if op_key not in op_machine_totals: op_machine_totals[op_key] = {}
        op_machine_totals[op_key][machine] = op_machine_totals[op_key].get(machine, 0) + work_val
        if op_key not in op_machine_salaries: op_machine_salaries[op_key] = {}
        op_machine_salaries[op_key][machine] = op_machine_salaries[op_key].get(machine, 0) + sal_val
        if work_val > 0:
            if op_key not in op_machine_days: op_machine_days[op_key] = {}
            if machine not in op_machine_days[op_key]: op_machine_days[op_key][machine] = set()
            op_machine_days[op_key][machine].add(clean_date(date))
        if machine not in sets_by_machine: sets_by_machine[machine] = {"list": [], "bonus_count": 0}
        if design and set_num: sets_by_machine[machine]["list"].append((str(design), str(set_num)))
        if bonus and int(bonus) > 0: sets_by_machine[machine]["bonus_count"] += 1

    for op_key in op_machine_salaries:
        op_shift = op_key.split(' ', 1)[0]; is_opposite = (op_shift != user_shift); can_see_this_op = True
        if not is_admin:
            if not show_salary: can_see_this_op = False
            if is_opposite and not show_opposite_salary: can_see_this_op = False
        if not can_see_this_op: continue
        for mach in op_machine_salaries[op_key]:
            if op_key in machine_financials and mach in machine_financials[op_key]:
                m_fin = machine_financials[op_key][mach]
                op_machine_salaries[op_key][mach] += m_fin["reward"] - m_fin["penalty"]
                op_salaries[op_key] += m_fin["reward"] - m_fin["penalty"]

    for op_key in op_salaries.keys():
        op_shift = op_key.split(' ', 1)[0]; is_opposite = (op_shift != user_shift); can_see_this_op = True
        if not is_admin:
            if not show_salary: can_see_this_op = False
            if is_opposite and not show_opposite_salary: can_see_this_op = False
        if can_see_this_op and op_key in shift_financials:
            s_fin = shift_financials[op_key]; op_salaries[op_key] += s_fin["reward"] - s_fin["penalty"]

    total_salary = sum(op_salaries.values())
    sets_summary = []
    for machine, data in sets_by_machine.items():
        if not data["list"]: continue
        unique_sets = list(dict.fromkeys(data["list"])); rank = await get_set_monthly_rank(machine, end_str)
        sets_summary.append({"machine": machine, "count": data["bonus_count"], "sets_list": unique_sets, "rank": rank})
        
    today = jdatetime.date.today(); days_passed = 0
    if first_day <= today:
        end_check = min(today, jdatetime.date(year, month, days_in_month)); check_date = first_day
        while check_date <= end_check:
            if check_date.weekday() != 6: days_passed += 1
            check_date += jdatetime.timedelta(days=1)
    if days_passed == 0: days_passed = 1 

    final_machine_totals = {m: {"total": w, "avg": w // days_passed} for m, w in machine_totals.items()}
    operator_averages = {k: v // days_passed for k, v in op_totals.items()}
    op_machine_averages = {k: {m: v // days_passed for m, v in mchs.items()} for k, mchs in op_machine_totals.items()}
        
    return {"status": "ok", "month_title": m_name, "start_date": start_str, "end_date": end_str, "total_all": total_all, "total_salary": total_salary, "show_salary": show_salary, "show_opposite_salary": show_opposite_salary, "machine_totals": final_machine_totals, "operator_shifts": operator_shifts, "sets_summary": sets_summary, "operator_averages": operator_averages, "op_machine_averages": op_machine_averages, "op_salaries": op_salaries, "op_machine_salaries": op_machine_salaries, "shift_financials": shift_financials, "machine_financials": machine_financials, "min_daily": min_daily, "min_monthly": min_monthly, "min_daily_morning": min_daily_morning, "min_daily_night": min_daily_night, "min_monthly_morning": min_monthly_morning, "min_monthly_night": min_monthly_night, "chador_counts": chador_counts, "chador_salaries": chador_salaries, "clothes_salaries": clothes_salaries, "price": price, "chador_price": chador_price}

@app.get("/api/operator/reports")
async def get_operator_reports(start_date: str, end_date: str, machine: str = "all", payload: dict = Depends(verify_token)):
    start_date = clean_date(start_date)
    end_date = clean_date(end_date)
    
    async with aiosqlite.connect(DB_NAME) as db:
        # خواندن تمام ستون‌ها به صورت امن
        async with db.execute("SELECT * FROM shifts WHERE operator_id=?", (payload["sub"],)) as cursor:
            rows = await cursor.fetchall()

    filtered_rows = []
    for r in rows:
        r_date = clean_date(r[3]) # اندیس تاریخ
        if start_date <= r_date <= end_date:
            if machine == "all" or r[5] == machine: # اندیس چرخ
                filtered_rows.append(r)
                
    filtered_rows.sort(key=lambda x: (clean_date(x[3]), '1' if x[4]=='صبح' else '2'), reverse=True)
    rows = filtered_rows

    total_work = 0
    detailed_list = []
    machine_sets_dict = {}

    for r in rows:
        # استخراج امن مقادیر با چک کردن طول ردیف
        r_id = r[0]; r_date = r[3]; r_shift = r[4]; r_mach = r[5]; r_counter = r[6]
        r_design = r[7]; r_set = r[8]; r_parts = r[9]; r_photo = r[10]; r_status = r[11]; r_zero = r[12]
        r_zero_note = r[14] if len(r)>14 else ""
        r_bonus = r[15] if len(r)>15 else 0
        r_is_chador = r[16] if len(r)>16 else 0
        r_chador_count = r[17] if len(r)>17 else 0
        r_chador_inv = r[18] if len(r)>18 else ""
        r_is_repair = r[19] if len(r)>19 else 0

        prev_work = None
        prev_counter = None
        
        immediate_prev = await get_immediate_previous_shift(r_mach, r_date, r_shift)
        if immediate_prev:
            prev_counter = immediate_prev[6]
            if immediate_prev[12]: 
                prev_work = 0
            else:
                w, _ = await calculate_work_logic(immediate_prev[5], immediate_prev[3], immediate_prev[4], immediate_prev[6], immediate_prev[8], immediate_prev[9], immediate_prev[15] if len(immediate_prev)>15 else 0)
                prev_work = w

        if r_zero:
            work_val = 0
            rank = 0
        elif r_is_chador or r_is_repair:
            work_val = 0
            rank = 1
        else:
            w, _ = await calculate_work_logic(r_mach, r_date, r_shift, r_counter, r_set, r_parts, r_bonus, r_is_chador)
            work_val = w
            rank = await get_set_monthly_rank(r_mach, r_date, r_design, r_set)

        is_missing_prev = False
        if not r_zero and not r_is_chador and not r_is_repair:
            if not immediate_prev:
                if r_shift == 'شب': 
                    q, p = "SELECT id FROM shifts WHERE machine=? AND date=? AND shift_type='صبح'", (r_mach, r_date)
                else:
                    try:
                        y, m, d = map(int, r_date.split('-')); 
                        prev_d = (jdatetime.date(y, m, d) - jdatetime.timedelta(days=1)).strftime("%Y-%m-%d")
                        q, p = "SELECT id FROM shifts WHERE machine=? AND date=? AND shift_type='شب'", (r_mach, prev_d)
                    except: q, p = "", ()
                has_prev_record = False
                if q:
                    async with aiosqlite.connect(DB_NAME) as db:
                        async with db.execute(q, p) as c:
                            if await c.fetchone(): has_prev_record = True
                if not has_prev_record: is_missing_prev = True

        if is_missing_prev:
            work_val = None

        if r_mach not in machine_sets_dict: 
            machine_sets_dict[r_mach] = {'bonus': 0}
        if r_bonus and r_bonus > 0: 
            machine_sets_dict[r_mach]['bonus'] += 1

        if work_val is not None: 
            total_work += work_val

        detailed_list.append({
            "id": r_id, "date": r_date, "day_name": get_day_name(r_date), "shift_type": r_shift, "machine": r_mach,
            "counter": r_counter, "design_code": r_design, "set_number": r_set, "parts": r_parts, "photo_path": r_photo,
            "work": work_val, "monthly_set_rank": rank, "zero_reason": r_zero, "status": r_status,
            "zero_note": r_zero_note, "jig_bonus": r_bonus, "is_chador": r_is_chador,
            "chador_count": r_chador_count, "chador_invoice": r_chador_inv,
            "is_repair": r_is_repair, "prev_work": prev_work, "prev_counter": prev_counter
        })

    final_machine_sets = {}
    total_sets = 0
    for mach, data in machine_sets_dict.items():
        cnt = data['bonus']
        final_machine_sets[mach] = cnt
        total_sets += cnt
        
    return {"summary": {"total_work": total_work, "total_sets": total_sets, "machine_sets": final_machine_sets}, "details": detailed_list}

@app.post("/api/submit_shift")
async def submit_shift(machine: str = Form(...), date: str = Form(...), design_code: str = Form(""), counter: int = Form(...), set_number: int = Form(0), parts: str = Form(""), photo: UploadFile = File(...), request_bonus: str = Form("false"), is_chador: str = Form("false"), chador_count: int = Form(0), chador_invoice: Optional[str] = Form(None), is_repair: str = Form("false"), repair_data: Optional[str] = Form(None), payload: dict = Depends(verify_token)):
    if payload.get("role") != "operator": raise HTTPException(403, "دسترسی غیرمجاز")
    try:
        date = clean_date(date)
        await check_missing_shifts(int(payload["sub"]), date, machine, payload["shift_type"])
        
        if not photo:
            raise HTTPException(400, "عکس دستگاه الزامی است.")
            
        contents = await photo.read()
        if len(contents) > 5 * 1024 * 1024: 
            raise HTTPException(400, "حجم عکس بیشتر از ۵ مگابایت است. لطفا عکس کم‌حجم‌تری انتخاب کنید.")
            
        safe_name = machine.replace(" ", "-")
        photo_path = f"{PHOTO_DIR}/{date}_{payload['shift_type']}_{payload['sub']}_{safe_name}.jpg"
        with open(photo_path, "wb") as buffer: buffer.write(contents)
        
        is_chador_val = 1 if is_chador == "true" else 0
        is_repair_val = 1 if is_repair == "true" else 0
        work, _ = await calculate_work_logic(machine, date, payload["shift_type"], counter, set_number, parts, is_chador=is_chador_val, is_repair=is_repair_val)
        if work is not None and work < 0: raise HTTPException(400, "کارکرد منفی است!")
        if work is not None and work > 600000: raise HTTPException(400, "کارکرد غیرعادی است.")
        
        bonus_val = 60000 if request_bonus == "true" else 0
        async with aiosqlite.connect(DB_NAME) as db:
            async with db.execute("SELECT id, date FROM shifts WHERE machine=? AND shift_type=? AND status IN ('approved', 'pending', 'rejected')", (machine, payload["shift_type"])) as cursor:
                for r in await cursor.fetchall():
                    if clean_date(r[1]) == date: raise HTTPException(400, "قبلا ثبت شده است.")
            await db.execute("INSERT INTO shifts (operator_id, operator_name, date, shift_type, machine, counter, design_code, set_number, parts, photo_path, status, jig_bonus, is_chador, chador_count, chador_invoice, is_repair, repair_data) VALUES (?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?)", (payload["sub"], payload["name"], date, payload["shift_type"], machine, counter, design_code, set_number, parts, photo_path, "pending", bonus_val, is_chador_val, chador_count, chador_invoice, is_repair_val, repair_data))
            await db.commit()
        return {"status": "ok"}
    except Exception as e:
        if isinstance(e, HTTPException): raise e
        raise HTTPException(500, f"خطای سرور: {str(e)}")

@app.post("/api/operator/submit_zero")
async def submit_zero(data: dict, payload: dict = Depends(verify_token)):
    try:
        date = clean_date(data.get("date")); machine = data.get("machine"); shift_type = data.get("shift_type", payload.get("shift_type"))
        await check_missing_shifts(int(payload["sub"]), date, machine, shift_type)
        async with aiosqlite.connect(DB_NAME) as db:
            async with db.execute("SELECT id, date FROM shifts WHERE machine=? AND shift_type=? AND status IN ('approved', 'pending', 'rejected')", (machine, shift_type)) as cursor:
                for r in await cursor.fetchall():
                    if clean_date(r[1]) == date: raise HTTPException(400, "قبلا ثبت شده است.")
            await db.execute("INSERT INTO shifts (operator_id, operator_name, date, shift_type, machine, counter, design_code, set_number, parts, photo_path, status, zero_reason, zero_note) VALUES (?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?)", (payload["sub"], payload["name"], date, shift_type, machine, 0, "000", 0, "", "", "pending", data.get("zero_reason"), data.get("zero_note", "")))
            await db.commit()
        return {"status": "ok"}
    except Exception as e:
        if isinstance(e, HTTPException): raise e
        raise HTTPException(500, str(e))

@app.get("/api/admin/all_shifts")
async def get_all_shifts(start_date: str, end_date: str, payload: dict = Depends(verify_admin)):
    async with aiosqlite.connect(DB_NAME) as db:
        async with db.execute("SELECT * FROM shifts WHERE date BETWEEN ? AND ? ORDER BY date DESC, CASE shift_type WHEN 'صبح' THEN 1 ELSE 2 END ASC", (clean_date(start_date), clean_date(end_date))) as cursor:
            rows = await cursor.fetchall()
    shifts = []
    for r in rows:
        work_val = None if r[12] else (await calculate_work_logic(r[5], r[3], r[4], r[6], r[8], r[9], r[15] if len(r)>15 else 0, r[16] if len(r)>16 else 0))[0]
        shifts.append({"id": r[0], "op_id": r[1], "op_name": r[2], "date": r[3], "day_name": get_day_name(r[3]), "shift": r[4], "machine": r[5], "counter": r[6], "design": r[7], "set_num": r[8], "parts": r[9], "photo": r[10], "status": r[11], "zero_reason": r[12], "zero_note": r[14] if len(r)>14 else "", "is_chador": r[16] if len(r)>16 else 0, "chador_count": r[17] if len(r)>17 else 0, "chador_invoice": r[18] if len(r)>18 else "", "work": work_val})
    return {"status": "ok", "shifts": shifts}

@app.get("/api/admin/pending_shifts")
async def get_pending_shifts(payload: dict = Depends(verify_admin)):
    async with aiosqlite.connect(DB_NAME) as db:
        async with db.execute("SELECT * FROM shifts WHERE status='pending' ORDER BY date DESC, CASE shift_type WHEN 'صبح' THEN 1 ELSE 2 END ASC") as cursor:
            rows = await cursor.fetchall()
    result = []
    for r in rows:
        work_val = None if r[12] else (await calculate_work_logic(r[5], r[3], r[4], r[6], r[8], r[9], r[15] if len(r)>15 else 0, r[16] if len(r)>16 else 0))[0]
        prev_info = None
        immediate_prev = await get_immediate_previous_shift(r[5], r[3], r[4])
        if immediate_prev:
            prev_work = None if immediate_prev[12] else (await calculate_work_logic(immediate_prev[5], immediate_prev[3], immediate_prev[4], immediate_prev[6], immediate_prev[8], immediate_prev[9], immediate_prev[15] if len(immediate_prev)>15 else 0, immediate_prev[16] if len(immediate_prev)>16 else 0))[0]
            prev_info = {"date": immediate_prev[3], "shift_type": immediate_prev[4], "counter": immediate_prev[6], "design": immediate_prev[7], "set_num": immediate_prev[8], "parts": immediate_prev[9], "status": immediate_prev[11], "work": prev_work, "zero_reason": immediate_prev[12]}
        rank = await get_set_monthly_rank(r[5], r[3])
        result.append({"id": r[0], "op_name": r[2], "date": r[3], "day_name": get_day_name(r[3]), "shift": r[4], "machine": r[5], "counter": r[6], "design": r[7], "set_num": r[8], "parts": r[9], "photo": r[10], "status": r[11], "zero_reason": r[12], "zero_note": r[14] if len(r)>14 else "", "work": work_val, "potential_bonus": r[15] if len(r)>15 else 0, "is_chador": r[16] if len(r)>16 else 0, "chador_count": r[17] if len(r)>17 else 0, "monthly_set_rank": rank, "prev_info": prev_info})
    return {"status": "ok", "shifts": result}

@app.post("/api/admin/approve_shift/{shift_id}")
async def approve_shift(shift_id: int, apply_bonus: bool = False, payload: dict = Depends(verify_admin)):
    async with aiosqlite.connect(DB_NAME) as db:
        await db.execute("UPDATE shifts SET status='approved', jig_bonus=? WHERE id=?", (60000 if apply_bonus else 0, shift_id))
        await db.commit(); return {"status": "ok"}

@app.post("/api/admin/reject_shift/{shift_id}")
async def reject_shift(shift_id: int, payload: dict = Depends(verify_admin)):
    async with aiosqlite.connect(DB_NAME) as db:
        await db.execute("UPDATE shifts SET status='rejected' WHERE id=?", (shift_id,)); await db.commit(); return {"status": "ok"}

@app.delete("/api/admin/delete_shift/{shift_id}")
async def delete_shift(shift_id: int, payload: dict = Depends(verify_admin)):
    async with aiosqlite.connect(DB_NAME) as db:
        await db.execute("DELETE FROM shifts WHERE id=?", (shift_id,)); await db.commit(); return {"status": "ok"}

@app.post("/api/admin/manual_shift")
async def manual_shift(operator_id: int = Form(...), date: str = Form(...), shift_type: str = Form(...), machine: str = Form(...), counter: int = Form(...), design_code: str = Form(""), set_number: int = Form(0), parts: str = Form(""), is_chador: str = Form("false"), chador_count: int = Form(0), chador_invoice: Optional[str] = Form(None), is_repair: str = Form("false"), repair_data: Optional[str] = Form(None), zero_reason: Optional[str] = Form(None), zero_note: Optional[str] = Form(None), request_bonus: str = Form("false"), photo: Optional[UploadFile] = File(None), payload: dict = Depends(verify_admin)):
    try:
        date = clean_date(date)
        async with aiosqlite.connect(DB_NAME) as db:
            async with db.execute("SELECT name FROM users WHERE id=?", (operator_id,)) as cursor:
                row = await cursor.fetchone(); op_name = row[0] if row else "نامشخص"
            final_photo = ""
            if photo:
                safe_name = machine.replace(" ", "-"); photo_path = f"{PHOTO_DIR}/{date}_{shift_type}_{operator_id}_{safe_name}.jpg"
                contents = await photo.read()
                if len(contents) > 10 * 1024 * 1024: raise HTTPException(400, "حجم عکس بیشتر از ۱۰ مگابایت است.")
                with open(photo_path, "wb") as buffer: buffer.write(contents)
                final_photo = photo_path
            await db.execute("INSERT INTO shifts (operator_id, operator_name, date, shift_type, machine, counter, design_code, set_number, parts, photo_path, status, admin_note, zero_reason, zero_note, jig_bonus, is_chador, chador_count, chador_invoice, is_repair, repair_data) VALUES (?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?)", (operator_id, op_name, date, shift_type, machine, counter, design_code, set_number, parts, final_photo, "approved", "ثبت دستی", zero_reason, zero_note, 60000 if request_bonus == "true" else 0, 1 if is_chador == "true" else 0, chador_count, chador_invoice, 1 if is_repair == "true" else 0, repair_data))
            await db.commit(); return {"status": "ok"}
    except Exception as e: raise HTTPException(500, str(e))

@app.put("/api/admin/edit_shift/{shift_id}")
async def admin_edit_shift(shift_id: int, operator_id: int = Form(...), date: str = Form(...), shift_type: str = Form(...), machine: str = Form(...), counter: int = Form(...), design_code: str = Form(""), set_number: int = Form(0), parts: str = Form(""), is_chador: str = Form("false"), chador_count: int = Form(0), chador_invoice: Optional[str] = Form(None), is_repair: str = Form("false"), repair_data: Optional[str] = Form(None), zero_reason: Optional[str] = Form(None), zero_note: Optional[str] = Form(None), request_bonus: str = Form("false"), photo: Optional[UploadFile] = File(None), payload: dict = Depends(verify_admin)):
    try:
        date = clean_date(date)
        async with aiosqlite.connect(DB_NAME) as db:
            async with db.execute("SELECT name FROM users WHERE id=?", (operator_id,)) as cursor:
                row = await cursor.fetchone(); op_name = row[0] if row else "نامشخص"
            async with db.execute("SELECT photo_path FROM shifts WHERE id=?", (shift_id,)) as c:
                old_row = await c.fetchone(); final_photo = old_row[0] if old_row and old_row[0] else ""
            if photo:
                safe_name = machine.replace(" ", "-"); photo_path = f"{PHOTO_DIR}/{date}_{shift_type}_{operator_id}_{safe_name}.jpg"
                contents = await photo.read()
                if len(contents) > 10 * 1024 * 1024: raise HTTPException(400, "حجم عکس بیشتر از ۱۰ مگابایت است.")
                with open(photo_path, "wb") as buffer: buffer.write(contents)
                final_photo = photo_path
            await db.execute("UPDATE shifts SET operator_id=?, operator_name=?, machine=?, date=?, shift_type=?, counter=?, design_code=?, set_number=?, parts=?, photo_path=?, is_chador=?, chador_count=?, chador_invoice=?, is_repair=?, repair_data=?, zero_reason=?, zero_note=?, jig_bonus=?, status='approved' WHERE id=?", (operator_id, op_name, machine, date, shift_type, counter, design_code, set_number, parts, final_photo, 1 if is_chador == "true" else 0, chador_count, chador_invoice, 1 if is_repair == "true" else 0, repair_data, zero_reason, zero_note, 60000 if request_bonus == "true" else 0, shift_id))
            await db.commit(); return {"status": "ok"}
    except Exception as e: raise HTTPException(500, str(e))

@app.get("/api/admin/machines")
async def get_machines_admin(payload: dict = Depends(verify_admin)):
    async with aiosqlite.connect(DB_NAME) as db:
        async with db.execute("SELECT name, reset_period, start_counter FROM machines") as cursor:
            return {"machines": [{"name": r[0], "reset_period": r[1], "start_counter": r[2]} for r in await cursor.fetchall()]}

@app.post("/api/admin/machines")
async def add_machine(data: MachineData, payload: dict = Depends(verify_admin)):
    async with aiosqlite.connect(DB_NAME) as db:
        try:
            await db.execute("INSERT INTO machines (name, reset_period, start_counter) VALUES (?, ?, ?)", (data.name, data.reset_period, data.start_counter))
            await db.commit(); return {"status": "ok"}
        except: raise HTTPException(400, "چرخ تکراری است")

@app.put("/api/admin/machines/{machine_name}")
async def update_machine(machine_name: str, data: UpdateMachineData, payload: dict = Depends(verify_admin)):
    async with aiosqlite.connect(DB_NAME) as db:
        await db.execute("UPDATE machines SET reset_period=?, start_counter=? WHERE name=?", (data.reset_period, data.start_counter, machine_name)); await db.commit(); return {"status": "ok"}

@app.get("/api/admin/duration_analysis")
async def get_duration_analysis(year: int, month: int, payload: dict = Depends(verify_admin)):
    start_str = f"{year}-{month:02d}-01"; days_in_month = 31 if month <= 6 else (30 if month <= 11 else (29 if not jdatetime.date(year, 12, 1).isleap() else 30)); end_str = jdatetime.date(year, month, days_in_month).strftime("%Y-%m-%d")
    async with aiosqlite.connect(DB_NAME) as db:
        async with db.execute("SELECT machine, design_code, set_number, COUNT(id) FROM shifts WHERE status='approved' AND zero_reason IS NULL AND date >= ? AND date <= ? GROUP BY machine, design_code, set_number", (start_str, end_str)) as cursor:
            rows = await cursor.fetchall()
    stats = {}
    for r in rows:
        mach, design, set_num, shifts = r; days_taken = shifts / 2.0
        if mach not in stats: stats[mach] = {}
        if design not in stats[mach]: stats[mach][design] = {'shifts': 0, 'days': 0, 'sets': 0}
        stats[mach][design]['shifts'] += shifts; stats[mach][design]['days'] += days_taken; stats[mach][design]['sets'] += 1
    result = {}
    for mach, designs in stats.items():
        result[mach] = {}
        for design, d in designs.items():
            result[mach][design] = {"avg_shifts": round(d['shifts'] / d['sets'], 1), "avg_days": round(d['days'] / d['sets'], 1), "total_sets": d['sets'], "total_shifts": d['shifts']}
    return {"status": "ok", "data": result}

@app.get("/api/admin/search_shifts")
async def search_shifts(design_code: Optional[str] = None, set_number: Optional[int] = None, parts: Optional[str] = None, machine: Optional[str] = None, shift: Optional[str] = None, start_date: Optional[str] = None, end_date: Optional[str] = None, sort_order: str = "desc", payload: dict = Depends(verify_admin)):
    query = "SELECT * FROM shifts WHERE 1=1"; params = []
    if design_code: query += " AND design_code LIKE ?"; params.append(f"%{design_code}%")
    if set_number is not None and set_number > 0: query += " AND set_number = ?"; params.append(set_number)
    if parts: query += " AND parts LIKE ?"; params.append(f"%{parts}%")
    if machine and machine != "all": query += " AND machine = ?"; params.append(machine)
    if shift and shift != "all": query += " AND shift_type = ?"; params.append(shift)
    if start_date: query += " AND date >= ?"; params.append(clean_date(start_date))
    if end_date: query += " AND date <= ?"; params.append(clean_date(end_date))
    query += f" ORDER BY date {('DESC' if sort_order == 'desc' else 'ASC')}, CASE shift_type WHEN 'صبح' THEN 1 ELSE 2 END ASC"
    async with aiosqlite.connect(DB_NAME) as db:
        async with db.execute(query, params) as cursor: rows = await cursor.fetchall()
    shifts = []
    for r in rows:
        work_val = None if r[12] else (await calculate_work_logic(r[5], r[3], r[4], r[6], r[8], r[9], r[15] if len(r)>15 else 0, r[16] if len(r)>16 else 0))[0]
        shifts.append({"id": r[0], "op_name": r[2], "date": r[3], "day_name": get_day_name(r[3]), "shift": r[4], "machine": r[5], "counter": r[6], "design": r[7], "set_num": r[8], "parts": r[9], "photo": r[10], "status": r[11], "zero_reason": r[12], "zero_note": r[14] if len(r)>14 else "", "is_chador": r[16] if len(r)>16 else 0, "chador_count": r[17] if len(r)>17 else 0, "chador_invoice": r[18] if len(r)>18 else "", "work": work_val})
    return {"status": "ok", "shifts": shifts, "total": len(shifts)}

@app.get("/api/admin/users")
async def get_users(payload: dict = Depends(verify_admin)):
    async with aiosqlite.connect(DB_NAME) as db:
        async with db.execute("SELECT id, name, phone, role, shift_type FROM users") as cursor:
            return {"users": [{"id": r[0], "name": r[1], "phone": r[2], "role": r[3], "shift_type": r[4]} for r in await cursor.fetchall()]}

@app.post("/api/admin/create_user")
async def create_user(data: CreateUserData, payload: dict = Depends(verify_admin)):
    async with aiosqlite.connect(DB_NAME) as db:
        try:
            await db.execute("INSERT INTO users (phone, password_hash, name, role, shift_type) VALUES (?, ?, ?, ?, ?)", (normalize_phone(data.phone_number), hash_password(data.password), data.name, data.role, data.shift_type if data.role == "operator" else None))
            await db.commit(); return {"status": "ok"}
        except: raise HTTPException(400, "شماره تکراری است")

@app.put("/api/admin/users/{user_id}")
async def update_user(user_id: int, data: UpdateUserData, payload: dict = Depends(verify_admin)):
    async with aiosqlite.connect(DB_NAME) as db:
        if data.password: await db.execute("UPDATE users SET name=?, shift_type=?, password_hash=? WHERE id=?", (data.name, data.shift_type, hash_password(data.password), user_id))
        else: await db.execute("UPDATE users SET name=?, shift_type=? WHERE id=?", (data.name, data.shift_type, user_id))
        await db.commit(); return {"status": "ok"}

@app.get("/api/get_weeks")
async def get_weeks(year: int, month: int, payload: dict = Depends(verify_token)):
    month_names = ['فروردین', 'اردیبهشت', 'خرداد', 'تیر', 'مرداد', 'شهریور', 'مهر', 'آبان', 'آذر', 'دی', 'بهمن', 'اسفند']; m_name = month_names[month-1]
    try: first_day = jdatetime.date(year, month, 1)
    except: return {"weeks": []}
    wd = first_day.weekday(); start_of_week1 = first_day + jdatetime.timedelta(days=1) if wd == 6 else first_day - jdatetime.timedelta(days=wd)
    days_in_month = 31 if month <= 6 else (30 if month <= 11 else (29 if not jdatetime.date(year, 12, 1).isleap() else 30)); last_day = jdatetime.date(year, month, days_in_month)
    weeks = []; curr = start_of_week1; week_num = 1
    while curr <= last_day:
        end_of_week = curr + jdatetime.timedelta(days=6); overlap_days = (min(end_of_week, last_day) - max(curr, first_day)).days + 1
        if overlap_days > 0:
            if not (overlap_days == 1 and curr < first_day):
                label = f"هفته {['اول','دوم','سوم','چهارم','پنجم','ششم'][week_num-1]}"
                if curr.month != month: label += f" ({overlap_days} روز اول {m_name})"
                elif end_of_week.month != month: label += f" ({overlap_days} روز آخر {m_name})"
                weeks.append({"value": f"{week_num}", "label": label}); week_num += 1
        curr = end_of_week + jdatetime.timedelta(days=1)
    return {"weeks": weeks}

@app.get("/api/admin/salary_settings")
async def get_salary_settings(year: int, month: int, payload: dict = Depends(verify_admin)):
    async with aiosqlite.connect(DB_NAME) as db:
        async with db.execute("SELECT price, chador_price, show_salary, show_opposite_salary, min_daily, min_weekly, min_monthly, min_daily_morning, min_daily_night, min_weekly_morning, min_weekly_night, min_monthly_morning, min_monthly_night FROM monthly_prices WHERE year=? AND month=?", (year, month)) as cursor:
            row = await cursor.fetchone()
            if row: 
                return {
                    "price": row[0], "chador_price": row[1], "show_salary": bool(row[2]), "show_opposite_salary": bool(row[3]),
                    "min_daily": row[4], "min_weekly": row[5], "min_monthly": row[6],
                    "min_daily_morning": row[7], "min_daily_night": row[8],
                    "min_weekly_morning": row[9], "min_weekly_night": row[10],
                    "min_monthly_morning": row[11], "min_monthly_night": row[12]
                }
    return {"price": 0, "chador_price": 0, "show_salary": False, "show_opposite_salary": False, "min_daily": 300000, "min_weekly": 1800000, "min_monthly": 7800000, "min_daily_morning": 200000, "min_daily_night": 400000, "min_weekly_morning": 1200000, "min_weekly_night": 2400000, "min_monthly_morning": 5200000, "min_monthly_night": 10400000}

@app.post("/api/admin/salary_settings")
async def save_salary_settings(year: int, month: int, price: float, chador_price: float, show_salary: bool, show_opposite_salary: bool, min_daily: int = 300000, min_weekly: int = 1800000, min_monthly: int = 7800000, min_daily_morning: int = 200000, min_daily_night: int = 400000, min_weekly_morning: int = 1200000, min_weekly_night: int = 2400000, min_monthly_morning: int = 5200000, min_monthly_night: int = 10400000, payload: dict = Depends(verify_admin)):
    async with aiosqlite.connect(DB_NAME) as db:
        await db.execute("INSERT OR REPLACE INTO monthly_prices (year, month, price, chador_price, show_salary, show_opposite_salary, min_daily, min_weekly, min_monthly, min_daily_morning, min_daily_night, min_weekly_morning, min_weekly_night, min_monthly_morning, min_monthly_night) VALUES (?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?)", (year, month, price, chador_price, 1 if show_salary else 0, 1 if show_opposite_salary else 0, min_daily, min_weekly, min_monthly, min_daily_morning, min_daily_night, min_weekly_morning, min_weekly_night, min_monthly_morning, min_monthly_night))
        await db.commit(); return {"status": "ok"}

@app.post("/api/admin/salary_settings")
async def save_salary_settings(year: int, month: int, price: float, chador_price: float, show_salary: bool, show_opposite_salary: bool, min_daily: int = 300000, min_weekly: int = 1800000, min_monthly: int = 7800000, payload: dict = Depends(verify_admin)):
    async with aiosqlite.connect(DB_NAME) as db:
        await db.execute("INSERT OR REPLACE INTO monthly_prices (year, month, price, chador_price, show_salary, show_opposite_salary, min_daily, min_weekly, min_monthly) VALUES (?, ?, ?, ?, ?, ?, ?, ?, ?)", (year, month, price, chador_price, 1 if show_salary else 0, 1 if show_opposite_salary else 0, min_daily, min_weekly, min_monthly))
        await db.commit(); return {"status": "ok"}

@app.get("/api/admin/monthly_financials")
async def get_monthly_financials(year: int, month: int, payload: dict = Depends(verify_admin)):
    async with aiosqlite.connect(DB_NAME) as db:
        async with db.execute("SELECT name, shift_type FROM users WHERE role='operator'") as cursor: users = await cursor.fetchall()
        async with db.execute("SELECT DISTINCT operator_name, shift_type, machine FROM shifts WHERE status='approved' AND date LIKE ?", (f"{year}-{month:02d}-%",)) as cursor: worked_machines = await cursor.fetchall()
        machines_by_op = {}
        for wm in worked_machines:
            machines_by_op.setdefault(f"{wm[1]} {wm[0]}", set()).add(wm[2])
        result = []
        for u in users:
            op_name, op_shift = u; key = f"{op_shift} {op_name}"
            async with db.execute("SELECT reward, reward_title, penalty, penalty_title FROM monthly_shift_financials WHERE year=? AND month=? AND operator_name=? AND shift_type=?", (year, month, op_name, op_shift)) as cursor:
                fin = await cursor.fetchone(); r = fin[0] if fin else 0; r_t = fin[1] if fin else ""; p = fin[2] if fin else 0; p_t = fin[3] if fin else ""
            machines_data = []
            for mach in machines_by_op.get(key, []):
                async with db.execute("SELECT reward, reward_title, penalty, penalty_title FROM monthly_machine_financials WHERE year=? AND month=? AND operator_name=? AND shift_type=? AND machine=?", (year, month, op_name, op_shift, mach)) as cursor:
                    m_fin = await cursor.fetchone(); machines_data.append({"machine": mach, "reward": m_fin[0] if m_fin else 0, "reward_title": m_fin[1] if m_fin else "", "penalty": m_fin[2] if m_fin else 0, "penalty_title": m_fin[3] if m_fin else ""})
            result.append({"op_name": op_name, "shift_type": op_shift, "reward": r, "reward_title": r_t, "penalty": p, "penalty_title": p_t, "machines": machines_data})
        return {"status": "ok", "details": result}

@app.post("/api/admin/monthly_financials")
async def save_monthly_financials(data: dict, year: int, month: int, payload: dict = Depends(verify_admin)):
    async with aiosqlite.connect(DB_NAME) as db:
        await db.execute("DELETE FROM monthly_shift_financials WHERE year=? AND month=?", (year, month))
        await db.execute("DELETE FROM monthly_machine_financials WHERE year=? AND month=?", (year, month))
        for shift_item in data.get("shift_financials", []):
            await db.execute("INSERT INTO monthly_shift_financials (year, month, operator_name, shift_type, reward, reward_title, penalty, penalty_title) VALUES (?, ?, ?, ?, ?, ?, ?, ?)", (year, month, shift_item["op_name"], shift_item["shift_type"], shift_item.get("reward", 0), shift_item.get("reward_title", ""), shift_item.get("penalty", 0), shift_item.get("penalty_title", "")))
        for mach_item in data.get("machine_financials", []):
            await db.execute("INSERT INTO monthly_machine_financials (year, month, operator_name, shift_type, machine, reward, reward_title, penalty, penalty_title) VALUES (?, ?, ?, ?, ?, ?, ?, ?, ?)", (year, month, mach_item["op_name"], mach_item["shift_type"], mach_item["machine"], mach_item.get("reward", 0), mach_item.get("reward_title", ""), mach_item.get("penalty", 0), mach_item.get("penalty_title", "")))
        await db.commit(); return {"status": "ok"}

@app.get("/api/reports/weekly")
async def get_weekly_report(year: int, month: int, week_num: int, payload: dict = Depends(verify_token)):
    month_names = ['فروردین', 'اردیبهشت', 'خرداد', 'تیر', 'مرداد', 'شهریور', 'مهر', 'آبان', 'آذر', 'دی', 'بهمن', 'اسفند']
    week_names = ['اول', 'دوم', 'سوم', 'چهارم', 'پنجم', 'ششم']
    try: first_day = jdatetime.date(year, month, 1)
    except: return {"status": "empty"}
    wd = first_day.weekday()
    start_of_week1 = first_day + jdatetime.timedelta(days=1) if wd == 6 else first_day - jdatetime.timedelta(days=wd)
    days_in_month = 31 if month <= 6 else (30 if month <= 11 else (29 if not jdatetime.date(year, 12, 1).isleap() else 30))
    last_day = jdatetime.date(year, month, days_in_month)
    target_start = None; target_end = None; curr = start_of_week1; w_num = 1
    while curr <= last_day:
        end_of_week = curr + jdatetime.timedelta(days=6)
        overlap_days = (min(end_of_week, last_day) - max(curr, first_day)).days + 1
        if overlap_days > 0:
            if not (overlap_days == 1 and curr < first_day):
                if w_num == week_num: target_start = curr; target_end = end_of_week; break
                w_num += 1
        curr = end_of_week + jdatetime.timedelta(days=1)
    if not target_start: return {"status": "empty"}
    start_str = target_start.strftime("%Y-%m-%d"); end_str = target_end.strftime("%Y-%m-%d")
    week_title = f"هفته {week_names[week_num-1]} {month_names[month-1]}"
    
    is_admin = payload.get("role") == "admin"
    async with aiosqlite.connect(DB_NAME) as db:
        async with db.execute("SELECT price, chador_price, show_salary, show_opposite_salary, min_daily, min_weekly, min_daily_morning, min_daily_night, min_weekly_morning, min_weekly_night FROM monthly_prices WHERE year=? AND month=?", (year, month)) as c:
            price_row = await c.fetchone()
            
        if price_row:
            price = price_row[0] or 0; chador_price = price_row[1] or 0
            show_salary = True if is_admin else bool(price_row[2]); show_opposite_salary = True if is_admin else bool(price_row[3])
            min_daily = price_row[4] or 300000; min_weekly = price_row[5] or 1800000
            min_daily_morning = price_row[6] or 200000; min_daily_night = price_row[7] or 400000
            min_weekly_morning = price_row[8] or 1200000; min_weekly_night = price_row[9] or 2400000
        else:
            price = 0; chador_price = 0; show_salary = is_admin; show_opposite_salary = is_admin
            min_daily = 300000; min_weekly = 1800000
            min_daily_morning = 200000; min_daily_night = 400000
            min_weekly_morning = 1200000; min_weekly_night = 2400000

        async with db.execute("SELECT operator_name, shift_type, machine, counter, design_code, set_number, date, jig_bonus, id, parts, is_chador, chador_count, zero_reason FROM shifts WHERE status='approved'") as cursor: all_rows = await cursor.fetchall()
        
    rows = [r for r in all_rows if start_str <= clean_date(r[6]) <= end_str]
    if not rows: return {"status": "empty", "week_title": week_title, "start_date": start_str, "end_date": end_str, "min_daily": min_daily, "min_weekly": min_weekly, "min_daily_morning": min_daily_morning, "min_daily_night": min_daily_night, "min_weekly_morning": min_weekly_morning, "min_weekly_night": min_weekly_night}
    
    total_all = 0; total_salary = 0; machine_totals = {}; machine_days = {}; operator_shifts = {}; sets_by_machine = {}
    op_totals = {}; op_days = {}; op_machine_totals = {}; op_machine_days = {}; op_salaries = {}; op_machine_salaries = {}
    chador_counts = {}; chador_salaries = {}; clothes_salaries = {}; user_shift = payload.get("shift_type")

    for r in rows:
        op_name, shift, machine, counter, design, set_num, date, bonus, sid, parts, is_chador, chador_count, zero_reason = r
        machine = machine or ""; chador_count = chador_count or 0; is_chador = is_chador or 0
        work_val = 0 if zero_reason else (await calculate_work_logic(machine, date, shift, counter, set_num, parts, bonus, is_chador))[0] or 0
        is_opposite = (shift != user_shift); can_see_salary = True
        if not is_admin:
            if not show_salary: can_see_salary = False
            if is_opposite and not show_opposite_salary: can_see_salary = False
        op_key = f"{shift} {op_name}"; sal_val = 0
        if can_see_salary:
            if is_chador:
                sal_val = int(round(chador_count * (chador_price or 0))); chador_salaries[op_key] = chador_salaries.get(op_key, 0) + sal_val; chador_counts[op_key] = chador_counts.get(op_key, 0) + chador_count
            else:
                sal_val = int(round(work_val * (price or 0))); clothes_salaries[op_key] = clothes_salaries.get(op_key, 0) + sal_val
        total_all += work_val; total_salary += sal_val
        machine_totals[machine] = machine_totals.get(machine, 0) + work_val
        if work_val > 0:
            if machine not in machine_days: machine_days[machine] = set()
            machine_days[machine].add(clean_date(date))
        if op_key not in operator_shifts: operator_shifts[op_key] = {}
        operator_shifts[op_key][machine] = operator_shifts[op_key].get(machine, 0) + work_val
        op_totals[op_key] = op_totals.get(op_key, 0) + work_val; op_salaries[op_key] = op_salaries.get(op_key, 0) + sal_val
        if work_val > 0:
            if op_key not in op_days: op_days[op_key] = set()
            op_days[op_key].add(clean_date(date))
        if op_key not in op_machine_totals: op_machine_totals[op_key] = {}
        op_machine_totals[op_key][machine] = op_machine_totals[op_key].get(machine, 0) + work_val
        if op_key not in op_machine_salaries: op_machine_salaries[op_key] = {}
        op_machine_salaries[op_key][machine] = op_machine_salaries[op_key].get(machine, 0) + sal_val
        if work_val > 0:
            if op_key not in op_machine_days: op_machine_days[op_key] = {}
            if machine not in op_machine_days[op_key]: op_machine_days[op_key][machine] = set()
            op_machine_days[op_key][machine].add(clean_date(date))
        if machine not in sets_by_machine: sets_by_machine[machine] = {"list": [], "bonus_count": 0}
        if design and set_num: sets_by_machine[machine]["list"].append((str(design), str(set_num)))
        if bonus and int(bonus) > 0: sets_by_machine[machine]["bonus_count"] += 1

    sets_summary = []
    for machine, data in sets_by_machine.items():
        if not data["list"]: continue
        unique_sets = list(dict.fromkeys(data["list"]))
        rank = await get_set_monthly_rank(machine, end_str)
        sets_summary.append({"machine": machine, "count": data["bonus_count"], "sets_list": unique_sets, "rank": rank})
        
    today = jdatetime.date.today(); days_passed = 0
    if target_start <= today:
        end_check = min(today, target_end); check_date = target_start
        while check_date <= end_check:
            if check_date.weekday() != 6: days_passed += 1
            check_date += jdatetime.timedelta(days=1)
    if days_passed == 0: days_passed = 1 

    final_machine_totals = {m: {"total": w, "avg": w // days_passed} for m, w in machine_totals.items()}
    operator_averages = {k: v // days_passed for k, v in op_totals.items()}
    op_machine_averages = {k: {m: v // days_passed for m, v in mchs.items()} for k, mchs in op_machine_totals.items()}
        
    return {"status": "ok", "week_title": week_title, "start_date": start_str, "end_date": end_str, "total_all": total_all, "total_salary": total_salary, "show_salary": show_salary, "show_opposite_salary": show_opposite_salary, "machine_totals": final_machine_totals, "operator_shifts": operator_shifts, "sets_summary": sets_summary, "operator_averages": operator_averages, "op_machine_averages": op_machine_averages, "op_salaries": op_salaries, "op_machine_salaries": op_machine_salaries, "min_daily": min_daily, "min_weekly": min_weekly, "min_daily_morning": min_daily_morning, "min_daily_night": min_daily_night, "min_weekly_morning": min_weekly_morning, "min_weekly_night": min_weekly_night, "chador_counts": chador_counts, "chador_salaries": chador_salaries, "clothes_salaries": clothes_salaries, "price": price, "chador_price": chador_price}

@app.get("/api/reports/monthly")
async def get_monthly_report(year: int, month: int, payload: dict = Depends(verify_token)):
    month_names = ['فروردین', 'اردیبهشت', 'خرداد', 'تیر', 'مرداد', 'شهریور', 'مهر', 'آبان', 'آذر', 'دی', 'بهمن', 'اسفند']; m_name = month_names[month-1]
    try: first_day = jdatetime.date(year, month, 1)
    except: return {"status": "empty"}
    days_in_month = 31 if month <= 6 else (30 if month <= 11 else (29 if not jdatetime.date(year, 12, 1).isleap() else 30))
    start_str = first_day.strftime("%Y-%m-%d"); end_str = jdatetime.date(year, month, days_in_month).strftime("%Y-%m-%d")
    is_admin = payload.get("role") == "admin"
    
    async with aiosqlite.connect(DB_NAME) as db:
        async with db.execute("SELECT price, chador_price, show_salary, show_opposite_salary, min_daily, min_monthly, min_daily_morning, min_daily_night, min_monthly_morning, min_monthly_night FROM monthly_prices WHERE year=? AND month=?", (year, month)) as c:
            price_row = await c.fetchone()
            
        if price_row:
            price = price_row[0] or 0; chador_price = price_row[1] or 0
            show_salary = True if is_admin else bool(price_row[2]); show_opposite_salary = True if is_admin else bool(price_row[3])
            min_daily = price_row[4] or 300000; min_monthly = price_row[5] or 7800000
            min_daily_morning = price_row[6] or 200000; min_daily_night = price_row[7] or 400000
            min_monthly_morning = price_row[8] or 5200000; min_monthly_night = price_row[9] or 10400000
        else:
            price = 0; chador_price = 0; show_salary = is_admin; show_opposite_salary = is_admin
            min_daily = 300000; min_monthly = 7800000
            min_daily_morning = 200000; min_daily_night = 400000
            min_monthly_morning = 5200000; min_monthly_night = 10400000

        async with db.execute("SELECT operator_name, shift_type, machine, counter, design_code, set_number, date, jig_bonus, id, parts, is_chador, chador_count, zero_reason FROM shifts WHERE status='approved'") as cursor: all_rows = await cursor.fetchall()
        async with db.execute("SELECT operator_name, shift_type, reward, reward_title, penalty, penalty_title FROM monthly_shift_financials WHERE year=? AND month=?", (year, month)) as c: shift_fin_rows = await c.fetchall()
        async with db.execute("SELECT operator_name, shift_type, machine, reward, reward_title, penalty, penalty_title FROM monthly_machine_financials WHERE year=? AND month=?", (year, month)) as c: machine_fin_rows = await c.fetchall()
            
    rows = [r for r in all_rows if start_str <= clean_date(r[6]) <= end_str]
    if not rows: return {"status": "empty", "month_title": m_name, "min_daily": min_daily, "min_monthly": min_monthly, "min_daily_morning": min_daily_morning, "min_daily_night": min_daily_night, "min_monthly_morning": min_monthly_morning, "min_monthly_night": min_monthly_night}
    
    total_all = 0; total_salary = 0; machine_totals = {}; machine_days = {}; operator_shifts = {}; sets_by_machine = {}
    op_totals = {}; op_days = {}; op_machine_totals = {}; op_machine_days = {}; op_salaries = {}; op_machine_salaries = {}
    chador_counts = {}; chador_salaries = {}; clothes_salaries = {}; user_shift = payload.get("shift_type")
    
    shift_financials = {f"{fr[1]} {fr[0]}": {"reward": fr[2] or 0, "reward_title": fr[3], "penalty": fr[4] or 0, "penalty_title": fr[5]} for fr in shift_fin_rows}
    machine_financials = {}
    for mf in machine_fin_rows:
        machine_financials.setdefault(f"{mf[1]} {mf[0]}", {})[mf[2]] = {"reward": mf[3] or 0, "reward_title": mf[4], "penalty": mf[5] or 0, "penalty_title": mf[6]}

    for r in rows:
        op_name, shift, machine, counter, design, set_num, date, bonus, sid, parts, is_chador, chador_count, zero_reason = r
        machine = machine or ""; chador_count = chador_count or 0; is_chador = is_chador or 0
        work_val = 0 if zero_reason else (await calculate_work_logic(machine, date, shift, counter, set_num, parts, bonus, is_chador))[0] or 0
        is_opposite = (shift != user_shift); can_see_salary = True
        if not is_admin:
            if not show_salary: can_see_salary = False
            if is_opposite and not show_opposite_salary: can_see_salary = False
        op_key = f"{shift} {op_name}"; sal_val = 0
        if can_see_salary:
            if is_chador:
                sal_val = int(round(chador_count * (chador_price or 0))); chador_salaries[op_key] = chador_salaries.get(op_key, 0) + sal_val; chador_counts[op_key] = chador_counts.get(op_key, 0) + chador_count
            else:
                sal_val = int(round(work_val * (price or 0))); clothes_salaries[op_key] = clothes_salaries.get(op_key, 0) + sal_val
        total_all += work_val; total_salary += sal_val
        machine_totals[machine] = machine_totals.get(machine, 0) + work_val
        if work_val > 0:
            if machine not in machine_days: machine_days[machine] = set()
            machine_days[machine].add(clean_date(date))
        if op_key not in operator_shifts: operator_shifts[op_key] = {}
        operator_shifts[op_key][machine] = operator_shifts[op_key].get(machine, 0) + work_val
        op_totals[op_key] = op_totals.get(op_key, 0) + work_val; op_salaries[op_key] = op_salaries.get(op_key, 0) + sal_val
        if work_val > 0:
            if op_key not in op_days: op_days[op_key] = set()
            op_days[op_key].add(clean_date(date))
        if op_key not in op_machine_totals: op_machine_totals[op_key] = {}
        op_machine_totals[op_key][machine] = op_machine_totals[op_key].get(machine, 0) + work_val
        if op_key not in op_machine_salaries: op_machine_salaries[op_key] = {}
        op_machine_salaries[op_key][machine] = op_machine_salaries[op_key].get(machine, 0) + sal_val
        if work_val > 0:
            if op_key not in op_machine_days: op_machine_days[op_key] = {}
            if machine not in op_machine_days[op_key]: op_machine_days[op_key][machine] = set()
            op_machine_days[op_key][machine].add(clean_date(date))
        if machine not in sets_by_machine: sets_by_machine[machine] = {"list": [], "bonus_count": 0}
        if design and set_num: sets_by_machine[machine]["list"].append((str(design), str(set_num)))
        if bonus and int(bonus) > 0: sets_by_machine[machine]["bonus_count"] += 1

    for op_key in op_machine_salaries:
        op_shift = op_key.split(' ', 1)[0]; is_opposite = (op_shift != user_shift); can_see_this_op = True
        if not is_admin:
            if not show_salary: can_see_this_op = False
            if is_opposite and not show_opposite_salary: can_see_this_op = False
        if not can_see_this_op: continue
        for mach in op_machine_salaries[op_key]:
            if op_key in machine_financials and mach in machine_financials[op_key]:
                m_fin = machine_financials[op_key][mach]
                op_machine_salaries[op_key][mach] += m_fin["reward"] - m_fin["penalty"]
                op_salaries[op_key] += m_fin["reward"] - m_fin["penalty"]

    for op_key in op_salaries.keys():
        op_shift = op_key.split(' ', 1)[0]; is_opposite = (op_shift != user_shift); can_see_this_op = True
        if not is_admin:
            if not show_salary: can_see_this_op = False
            if is_opposite and not show_opposite_salary: can_see_this_op = False
        if can_see_this_op and op_key in shift_financials:
            s_fin = shift_financials[op_key]; op_salaries[op_key] += s_fin["reward"] - s_fin["penalty"]

    total_salary = sum(op_salaries.values())
    sets_summary = []
    for machine, data in sets_by_machine.items():
        if not data["list"]: continue
        unique_sets = list(dict.fromkeys(data["list"])); rank = await get_set_monthly_rank(machine, end_str)
        sets_summary.append({"machine": machine, "count": data["bonus_count"], "sets_list": unique_sets, "rank": rank})
        
    today = jdatetime.date.today(); days_passed = 0
    if first_day <= today:
        end_check = min(today, jdatetime.date(year, month, days_in_month)); check_date = first_day
        while check_date <= end_check:
            if check_date.weekday() != 6: days_passed += 1
            check_date += jdatetime.timedelta(days=1)
    if days_passed == 0: days_passed = 1 

    final_machine_totals = {m: {"total": w, "avg": w // days_passed} for m, w in machine_totals.items()}
    operator_averages = {k: v // days_passed for k, v in op_totals.items()}
    op_machine_averages = {k: {m: v // days_passed for m, v in mchs.items()} for k, mchs in op_machine_totals.items()}
        
    return {"status": "ok", "month_title": m_name, "start_date": start_str, "end_date": end_str, "total_all": total_all, "total_salary": total_salary, "show_salary": show_salary, "show_opposite_salary": show_opposite_salary, "machine_totals": final_machine_totals, "operator_shifts": operator_shifts, "sets_summary": sets_summary, "operator_averages": operator_averages, "op_machine_averages": op_machine_averages, "op_salaries": op_salaries, "op_machine_salaries": op_machine_salaries, "shift_financials": shift_financials, "machine_financials": machine_financials, "min_daily": min_daily, "min_monthly": min_monthly, "min_daily_morning": min_daily_morning, "min_daily_night": min_daily_night, "min_monthly_morning": min_monthly_morning, "min_monthly_night": min_monthly_night, "chador_counts": chador_counts, "chador_salaries": chador_salaries, "clothes_salaries": clothes_salaries, "price": price, "chador_price": chador_price}

@app.get("/api/operator/reports")
async def get_operator_reports(start_date: str, end_date: str, machine: str = "all", payload: dict = Depends(verify_token)):
    start_date = clean_date(start_date)
    end_date = clean_date(end_date)
    
    async with aiosqlite.connect(DB_NAME) as db:
        async with db.execute("SELECT id, date, shift_type, machine, counter, design_code, set_number, parts, photo_path, zero_reason, status, zero_note, jig_bonus, is_chador, chador_count, chador_invoice, is_repair, repair_data FROM shifts WHERE operator_id=?", (payload["sub"],)) as cursor:
            rows = await cursor.fetchall()

    filtered_rows = []
    for r in rows:
        r_date = clean_date(r[1])
        if start_date <= r_date <= end_date:
            if machine == "all" or r[3] == machine:
                filtered_rows.append(r)
                
    # مرتب‌سازی: تاریخ جدید به قدیم، و در هر تاریخ شیفت صبح بالاتر از شب
    filtered_rows.sort(key=lambda x: (clean_date(x[1]), '1' if x[2]=='صبح' else '2'), reverse=True)
    rows = filtered_rows

    total_work = 0
    detailed_list = []
    machine_sets_dict = {}

    for r in rows:
        prev_work = None
        prev_counter = None
        
        immediate_prev = await get_immediate_previous_shift(r[3], r[1], r[2])
        if immediate_prev:
            prev_counter = immediate_prev[6]
            if immediate_prev[12]: 
                prev_work = 0
            else:
                w, _ = await calculate_work_logic(immediate_prev[5], immediate_prev[3], immediate_prev[4], immediate_prev[6], immediate_prev[8], immediate_prev[9], immediate_prev[15] if len(immediate_prev)>15 else 0)
                prev_work = w

        is_repair = r[16] if len(r) > 16 else 0
        is_chador = r[13] if len(r) > 13 else 0

        if r[9]: # zero_reason exists
            work_val = 0
            rank = 0
        elif is_chador or is_repair:
            work_val = 0
            rank = 1
        else:
            w, _ = await calculate_work_logic(r[3], r[1], r[2], r[4], r[6], r[7], r[12] if len(r)>12 else 0, is_chador)
            work_val = w
            rank = await get_set_monthly_rank(r[3], r[1], r[5], r[6])

        is_missing_prev = False
        if not r[9] and not is_chador and not is_repair:
            if not immediate_prev:
                if r[2] == 'شب': 
                    q, p = "SELECT id FROM shifts WHERE machine=? AND date=? AND shift_type='صبح'", (r[3], r[1])
                else:
                    try:
                        y, m, d = map(int, r[1].split('-')); 
                        prev_d = (jdatetime.date(y, m, d) - jdatetime.timedelta(days=1)).strftime("%Y-%m-%d")
                        q, p = "SELECT id FROM shifts WHERE machine=? AND date=? AND shift_type='شب'", (r[3], prev_d)
                    except: q, p = "", ()
                has_prev_record = False
                if q:
                    async with aiosqlite.connect(DB_NAME) as db:
                        async with db.execute(q, p) as c:
                            if await c.fetchone(): has_prev_record = True
                if not has_prev_record: 
                    is_missing_prev = True

        if is_missing_prev:
            work_val = None

        mach = r[3]
        if mach not in machine_sets_dict: 
            machine_sets_dict[mach] = {'bonus': 0}
        if r[12] and r[12] > 0: 
            machine_sets_dict[mach]['bonus'] += 1

        if work_val is not None: 
            total_work += work_val

        detailed_list.append({
            "id": r[0], "date": r[1], "day_name": get_day_name(r[1]), "shift_type": r[2], "machine": r[3],
            "counter": r[4], "design_code": r[5], "set_number": r[6], "parts": r[7], "photo_path": r[8],
            "work": work_val, "monthly_set_rank": rank, "zero_reason": r[9], "status": r[10],
            "zero_note": r[11], "jig_bonus": r[12] if len(r)>12 else 0, "is_chador": is_chador,
            "chador_count": r[14] if len(r)>14 else 0, "chador_invoice": r[15] if len(r)>15 else "",
            "is_repair": is_repair, "prev_work": prev_work, "prev_counter": prev_counter
        })

    final_machine_sets = {}
    total_sets = 0
    for mach, data in machine_sets_dict.items():
        cnt = data['bonus']
        final_machine_sets[mach] = cnt
        total_sets += cnt
        
    return {"summary": {"total_work": total_work, "total_sets": total_sets, "machine_sets": final_machine_sets}, "details": detailed_list}

@app.get("/", response_class=HTMLResponse)
async def read_root():
    return FileResponse("static/index.html")

## 🖥 سورس فرانت‌اند (static/index.html)
```html
<!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <meta name="theme-color" content="#2c3e50">
    <meta http-equiv="Cache-Control" content="no-cache, no-store, must-revalidate">
    <link rel="manifest" href="/static/manifest.json">
    <script src="https://cdn.jsdelivr.net/npm/jquery@3.6.0/dist/jquery.min.js"></script>
    <script src="https://cdn.jsdelivr.net/npm/persian-date@1.1.0/dist/persian-date.min.js"></script>
    <script src="https://cdn.jsdelivr.net/npm/persian-datepicker@1.2.0/dist/js/persian-datepicker.min.js"></script>
    <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/persian-datepicker@1.2.0/dist/css/persian-datepicker.min.css">
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
    <title>سیستم گلدوزی (نسخه ۱۶.۶)</title>
    <style>
        @import url('https://cdn.jsdelivr.net/gh/rastikerdar/vazirmatn@v33.003/Vazirmatn-font-face.css');
        body { font-family: 'Vazirmatn', sans-serif; background-color: #ecf0f1; margin: 0; padding: 20px; color: #333; }
        .container { background-color: white; padding: 20px; border-radius: 15px; box-shadow: 0 4px 15px rgba(0,0,0,0.1); max-width: 800px; margin: auto; display: none; position: relative; }
        .container.active { display: block; }
        h2 { text-align: center; color: #2c3e50; margin-bottom: 20px; font-size: 20px;}
        .logout-btn { position: absolute; top: 15px; left: 15px; background: #e74c3c; color: white; border: none; padding: 5px 10px; border-radius: 5px; font-size: 12px; cursor: pointer; width: auto; z-index: 10; }
        input, select { width: 100%; padding: 12px; margin-bottom: 15px; border: 1px solid #ccc; border-radius: 8px; box-sizing: border-box; font-family: inherit; font-size: 16px; }
        button { width: 100%; padding: 12px; background-color: #27ae60; color: white; border: none; border-radius: 8px; font-size: 16px; font-weight: bold; cursor: pointer; transition: background 0.3s; margin-bottom: 10px; }
        button:disabled { background-color: #95a5a6; cursor: not-allowed; }
        .admin-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 10px; margin-top: 20px; }
        .admin-grid button { height: 70px; display: flex; flex-direction: column; justify-content: center; align-items: center; font-size: 14px;}
        .admin-grid button span { font-size: 24px; margin-bottom: 5px;}
        .btn-confirm { background: #2980b9; } .btn-manual { background: #8e44ad; } .btn-report { background: #d35400; } .btn-analysis { background: #16a085; } .btn-machine { background: #7f8c8d; } .btn-users { background: #2c3e50; } .btn-delete { background: #c0392b; }
        .section-header { display: flex; justify-content: space-between; align-items: center; margin-bottom: 15px;}
        .section-header h3 { margin: 0; }
        .back-btn { background: #95a5a6; width: auto; padding: 8px 15px; margin: 0; font-size: 14px;}
        .chart-container { width: 100%; height: 250px; margin-bottom: 20px; }
        .card { background: #f9f9f9; border: 1px solid #ddd; border-radius: 8px; padding: 15px; margin-bottom: 15px; }
        .card-header { display: flex; justify-content: space-between; margin-bottom: 10px; border-bottom: 1px solid #eee; padding-bottom: 10px;}
        .card-img { width: 100%; max-height: 200px; object-fit: contain; border-radius: 8px; margin-bottom: 10px; background: #000; cursor: pointer; }
        .card-actions { display: flex; gap: 10px; margin-top: 10px;}
        .card-actions button { margin: 0; padding: 8px; }
        .tabs { display: flex; gap: 10px; border-bottom: 2px solid #ddd; margin-bottom: 20px; }
        .tab { padding: 10px 20px; cursor: pointer; font-weight: bold; color: #777; }
        .tab.active { color: #2980b9; border-bottom: 3px solid #2980b9; margin-bottom: -2px; }
        .report-item { display: flex; justify-content: space-between; padding: 15px; border-radius: 8px; margin-bottom: 10px; color: white; cursor: pointer;}
        .status-low { background: #e74c3c; } .status-good { background: #2ecc71; } .status-high { background: #f39c12; }
        .modal { display: none; position: fixed; top: 0; left: 0; width: 100%; height: 100%; background: rgba(0,0,0,0.7); z-index: 1000; justify-content: center; align-items: center; }
        .modal-content { background: white; padding: 20px; border-radius: 10px; width: 90%; max-width: 500px; max-height: 90vh; overflow-y: auto; }
        .close-modal { background: #e74c3c; margin-top: 15px; }
        .machine-row { display: flex; justify-content: space-between; align-items: center; background: #f1f2f6; padding: 10px; border-radius: 5px; margin-bottom: 10px;}
        .shift-badge { display: inline-block; background: #d1f2eb; color: #117a65; padding: 5px 10px; border-radius: 5px; font-weight: bold; margin-bottom: 15px; font-size: 14px; }
        
        .dashboard-btns { display: grid; grid-template-columns: 1fr 1fr; gap: 15px; margin-top: 30px; }
        .dashboard-btns button { margin: 0; height: 110px; font-size: 16px; display: flex; flex-direction: column; justify-content: center; align-items: center; border-radius: 12px; border: none; color: white; font-weight: bold; cursor: pointer; }
        .dashboard-btns .btn-full { grid-column: span 2; }

        .today-btn { background: #3498db; padding: 8px; font-size: 14px; margin-top: -10px; margin-bottom: 15px; }
        .datepicker-plot-area { font-family: 'Vazirmatn', sans-serif !important; z-index: 99999 !important; }
        #editPhotoPreview { width: 100%; max-height: 150px; object-fit: contain; border-radius: 8px; margin-bottom: 15px; background: #000; display: none;}
        
        .zero-checkbox { display: flex; align-items: center; background: #fdf2f2; border: 1px solid #f5c6cb; padding: 10px; border-radius: 8px; margin-bottom: 15px; cursor: pointer;}
        .zero-checkbox input { width: auto; margin: 0; margin-left: 10px; scale: 1.5; }
        .zero-checkbox label { margin: 0; color: #721c24; cursor: pointer; }
    </style>

    <script>
        const realFetch = window.fetch.bind(window);
        window.fetch = function(url, options) {
            if (typeof url === 'string' && url.startsWith('/api/')) {
                url = 'http://185.222.163.15:8000' + url;
            }
            return realFetch(url, options);
        };
    </script>


    <style>
        #toastBanner {
            position: fixed;
            top: -100px; /* مخفی در بالا */
            left: 0;
            width: 100%;
            padding: 15px;
            text-align: center;
            color: white;
            font-weight: bold;
            font-family: 'Vazirmatn', sans-serif;
            z-index: 9999999;
            transition: top 0.3s ease-in-out;
            box-shadow: 0 4px 10px rgba(0,0,0,0.2);
            border-radius: 0 0 15px 15px;
            display: flex;
            justify-content: center;
            align-items: center;
            gap: 10px;
        }
    </style>

</head>
<body>

    


    <div id="appSplash" style="position: fixed; top: 0; left: 0; width: 100%; height: 100%; z-index: 99999; background-image: url('main.png'); background-size: cover; background-position: center; display: flex; flex-direction: column; justify-content: flex-end; align-items: center;">
        <button onclick="document.getElementById('appSplash').style.display='none';" style="background: linear-gradient(90deg, #7b2cbf, #5a189a); color: white; border: none; border-radius: 12px; padding: 15px 50px; font-size: 18px; font-weight: bold; width: 80%; max-width: 300px; box-shadow: 0 5px 15px rgba(103, 58, 183, 0.4); cursor: pointer; font-family: 'Vazirmatn', sans-serif; margin-bottom: 22%; z-index: 100000;">شروع کنید</button>
    </div>


    <div class="container active" id="loginScreen" style="max-width: 400px;">
        
        <div style="text-align: center; margin-bottom: 25px;">
            <h3 style="color: #4a148c; font-size: 15px; margin-bottom: 8px; font-weight: bold;">سامانه مدیریت و محاسبه کارکرد سوزن‌های گلدوزی</h3>
            <p style="color: #666; font-size: 12px; line-height: 1.6;">ثبت کارکرد، محاسبه تولید و گزارش عملکرد شیفت‌های ماه روچ استایل</p>
        </div>

        <input type="tel" id="phone" placeholder="۰۹۱۲۳۴۵۶۷۸۹">
        <input type="password" id="password" placeholder="****">
        <button onclick="doLogin()">ورود</button>
        <div id="loginStatus" style="color: red; text-align:center;"></div>
        <div style="text-align: center; margin-top: 25px; color: #888; font-size: 12px;">
            <p style="margin-bottom: 5px; font-weight: bold; color: #673ab7;">دقت در ثبت، نظم در تولید</p>
            <p style="margin-bottom: 10px; font-size: 10px; letter-spacing: 1px; color: #999;">MAHROCH STYLE | EMBROIDERY MANAGEMENT</p>
            <p style="font-size: 11px;">نسخه ۱.۰ آزمایشی</p>
        </div>

    </div>

    <div class="container" id="operatorDashboard" style="max-width: 400px;">
        <button class="logout-btn" onclick="doLogout()">خروج</button>
        <h2 id="opWelcomeName" style="color:#2c3e50; text-align:center; font-size:18px; margin-bottom:20px;"></h2>
        <div id="opNotifAlert" style="display:none; background:#f8d7da; color:#721c24; padding:10px; border-radius:8px; margin-bottom:15px; text-align:center; font-weight:bold; cursor:pointer; border: 1px solid #f5c6cb;" onclick="goToRejectedShifts()"></div>
        <div id="operatorShiftDisplay" style="text-align: center;"></div>
        <div class="dashboard-btns">
            <button class="btn-manual" style="background:#8e44ad;" onclick="showSection('registerSection')">📝<br>ثبت کارکرد</button>
            <button class="btn-view" style="background: #2980b9;" onclick="openOpShiftList()">📋<br>مشاهده کارکردها</button>
            <button class="btn-report" style="background: #27ae60; grid-column: span 1;" onclick="showSection('weeklyReportSection'); initWeeklyReport()">📅<br>گزارش هفتگی</button>
            <button class="btn-report" style="background: #2980b9; grid-column: span 1;" onclick="showSection('monthlyReportSection'); initMonthlyReport()">📅<br>گزارش ماهانه</button>
            <button class="btn-manual" style="background: #e74c3c; grid-column: span 2;" onclick="showSection('changePasswordSection')">🔐<br>تغییر رمز عبور</button>
            
        </div>
    </div>

    <div class="container" id="registerSection" style="max-width: 500px;">
        <div class="section-header">
            <h3 id="formTitle">📝 ثبت کارکرد</h3>
            <button class="back-btn" onclick="showSection('operatorDashboard')">بازگشت</button>
        </div>
        <div id="lastShiftDisplay" style="margin-bottom: 15px;"></div>
        <div id="immediatePrevDisplay" style="margin-bottom: 15px;"></div>
        <div id="checkShiftAlert" style="display: none; background: #f8d7da; color: #721c24; padding: 15px; border-radius: 8px; margin-bottom: 15px; text-align: center;">
            ⚠️ برای این چرخ و تاریخ قبلا ثبت شده! <button id="editExistingBtn" style="background: #c82333; margin-top:10px;">✏️ ویرایش کارکرد قبلی</button>
        </div>
        <form id="shiftForm">
            <label>چرخ</label>
            <select id="machine" onchange="handleMachineChange()"></select>

            <label>تاریخ (برای تقویم کلیک کنید)</label>
            <input type="text" id="date" required placeholder="۱۴۰۵-۰۷-۰۱" style="direction: ltr; text-align: right;" onchange="checkExistingShift(); loadImmediatePrev();">
            <button type="button" class="today-btn" onclick="setTodayDate()">📅 درج سریع تاریخ امروز</button>
            
            <div class="zero-checkbox">
                <input type="checkbox" id="isZeroWork" onchange="toggleZeroMode()">
                <label for="isZeroWork">دستگاه امروز کار نکرده (ثبت کارکرد صفر)</label>
            </div>

            <div id="normalFields">
                <img id="editPhotoPreview" src="">
                <label>شمارنده سوزن</label>
                <input type="text" id="counter" placeholder="۱,۲۵۰,۰۰۰" oninput="formatCounterInput(this)" dir="ltr" style="text-align:right;">
                
                
                <div class="zero-checkbox" id="repairCheckboxContainer" style="background:#fff3cd; border-color:#ffc107; margin-top:10px; margin-bottom:15px;">
                    <input type="checkbox" id="isRepairWork" onchange="toggleRepairMode()">
                    <label for="isRepairWork" style="color:#856404; cursor:pointer;">🔧 اصلاح خرابی (بدون محاسبه حقوق)</label>
                </div>

                <div id="repairFields" style="display: none; background: #fff3cd; padding: 15px; border-radius: 8px; margin-bottom: 15px; border: 1px solid #ffc107;">
                    <p style="margin-top:0; color:#856404; font-size:13px; font-weight:bold;">اطلاعات خرابی‌های اصلاح شده:</p>
                    <div style="display:grid; grid-template-columns: 1fr 1fr; gap:10px;">
                        <input type="text" id="repairPart1" placeholder="تکه خرابی ۱"  style="margin-bottom:5px;">
                        <input type="text" id="repairInvoice1" placeholder="شماره فاکتور ۱" oninput="formatPersianInput(this)" style="margin-bottom:5px;">
                        <input type="text" id="repairPart2" placeholder="تکه خرابی ۲"  style="margin-bottom:5px;">
                        <input type="text" id="repairInvoice2" placeholder="شماره فاکتور ۲" oninput="formatPersianInput(this)" style="margin-bottom:5px;">
                        <input type="text" id="repairPart3" placeholder="تکه خرابی ۳"  style="margin-bottom:5px;">
                        <input type="text" id="repairInvoice3" placeholder="شماره فاکتور ۳" oninput="formatPersianInput(this)" style="margin-bottom:5px;">
                        <input type="text" id="repairPart4" placeholder="تکه خرابی ۴"  style="margin-bottom:5px;">
                        <input type="text" id="repairInvoice4" placeholder="شماره فاکتور ۴" oninput="formatPersianInput(this)" style="margin-bottom:5px;">
                        <input type="text" id="repairPart5" placeholder="تکه خرابی ۵"  style="margin-bottom:5px;">
                        <input type="text" id="repairInvoice5" placeholder="شماره فاکتور ۵" oninput="formatPersianInput(this)" style="margin-bottom:5px;">
                    </div>
                </div>
<div class="zero-checkbox" id="chadorCheckboxContainer" style="display:none; background:#e8f4f8; border-color:#3498db; margin-top:10px; margin-bottom:15px;">
                    <input type="checkbox" id="isChadorWork" onchange="toggleChadorMode()">
                    <label for="isChadorWork" style="color:#2980b9; cursor:pointer;">دوخت چادر</label>
                </div>

                <div id="designWrapper">
                    <label>کد طرح</label>
                    <input type="text" id="design_code" placeholder="۲۰۶" oninput="formatPersianInput(this)">
                </div>
                <div id="setNumberWrapper">
                    <label>شماره ست</label>
                    <input type="text" id="set_number" placeholder="۱۱۲" oninput="formatPersianInput(this)">
                </div>
                <div id="partsWrapper">
                    <label>تکه‌های دوخته شده</label>
                    <div class="parts-container" id="parts-container" style="display:flex; flex-wrap:wrap; gap:10px; margin-bottom:15px;"></div>
                </div>
                
                <div id="chadorFields" style="display: none; background: #e8f4f8; padding: 15px; border-radius: 8px; margin-bottom: 15px; border: 1px solid #3498db;">
                    <label style="color: #2980b9;">تعداد چادر دوخته شده</label>
                    <input type="text" id="chadorCount" placeholder="۱۲" oninput="formatPersianInput(this)">
                    <label style="color: #2980b9; margin-top:10px; display:block;">شماره فاکتورها (حداقل یکی الزامی است)</label>
                    <div style="display:grid; grid-template-columns: 1fr 1fr; gap:10px;">
                        <input type="text" id="chadorInvoice1" placeholder="فاکتور ۱ (اجباری)" oninput="formatPersianInput(this)" style="margin-bottom:5px;">
                        <input type="text" id="chadorInvoice2" placeholder="فاکتور ۲" oninput="formatPersianInput(this)" style="margin-bottom:5px;">
                        <input type="text" id="chadorInvoice3" placeholder="فاکتور ۳" oninput="formatPersianInput(this)" style="margin-bottom:5px;">
                        <input type="text" id="chadorInvoice4" placeholder="فاکتور ۴" oninput="formatPersianInput(this)" style="margin-bottom:5px;">
                        <input type="text" id="chadorInvoice5" placeholder="فاکتور ۵" oninput="formatPersianInput(this)" style="margin-bottom:5px;">
                        <input type="text" id="chadorInvoice6" placeholder="فاکتور ۶" oninput="formatPersianInput(this)" style="margin-bottom:5px;">
                    </div>
                </div>

                <div id="bonusContainer" class="zero-checkbox" style="background:#e8f8f5; border-color:#1abc9c; margin-top:10px; flex-direction: column; align-items: flex-start; padding: 12px;">
                    <div style="display:flex; align-items:center; width:100%;">
                        <input type="checkbox" id="requestBonus" style="margin-left:10px; margin-bottom:0; scale:1.5;">
                        <label for="requestBonus" style="color:#16a085; font-weight:bold; cursor:pointer; margin:0; font-size:16px;">ست جدید</label>
                    </div>
                    <div style="font-size:12px; color:#7f8c8d; margin-top:5px; margin-right: 25px;">(درخواست ۶۰,۰۰۰ سوزن پاداش - پس از تایید مدیر)</div>
                </div>

                <label>عکس صفحه دستگاه (دوربین یا گالری)</label>
                <input type="file" id="photo" accept="image/*" style="border:2px dashed #ccc;">
            </div>

            <div id="zeroFields" style="display: none; background: #fff3cd; padding: 15px; border-radius: 8px; margin-bottom: 15px;">
                <label style="color: #856404;">علت توقف کار</label>
                <select id="zeroReason">
                    <option value="غیبت">غیبت</option>
                    <option value="خرابی دستگاه">خرابی دستگاه</option>
                    <option value="نبود ست">نبود ست برای دوخت</option>
                    <option value="سایر">سایر</option>
                </select>
                <label style="color: #856404;">توضیحات بیشتر (اختیاری)</label>
                <input type="text" id="zeroNote" placeholder="توضیح دهید...">
            </div>

            <button type="submit" id="submitBtn">ارسال به مدیر</button>
        </form>
    </div>

    <div class="container" id="opShiftListSection">
        <div class="section-header"><h3>📋 کارکردهای من</h3><button class="back-btn" onclick="showSection('operatorDashboard')">بازگشت</button></div>
        <div style="margin-bottom:15px; background:#ecf0f1; padding:12px; border-radius:8px; border: 1px solid #bdc3c7;">
            <label style="font-weight:bold; margin-bottom:8px; display:block; color:#2c3e50; font-size:15px;">🔍 انتخاب چرخ برای مشاهده:</label>
            <select id="opListMachine" style="margin-bottom:10px; background:white; font-weight:bold; border: 1px solid #95a5a6; padding: 10px; font-size:16px;">
                <option value="all">همه چرخ‌ها</option>
            </select>
            <label style="font-weight:bold; margin-bottom:8px; display:block; color:#2c3e50; font-size:15px;">↕ ترتیب:</label>
            <select id="opListSortOrder" style="margin-bottom:0; background:white; font-weight:bold; border: 1px solid #95a5a6; padding: 10px; font-size:16px;">
                <option value="desc">جدید به قدیم</option>
                <option value="asc">قدیم به جدید</option>
            </select>
        </div>
        <div style="display:flex; gap:10px; margin-bottom:15px;">
            <input type="text" id="opListStartDate" placeholder="از تاریخ" style="font-size:14px; text-align:center;">
            <input type="text" id="opListEndDate" placeholder="تا تاریخ" style="font-size:14px; text-align:center;">
            <button style="margin:0; width:80px; background:#2980b9; font-size:14px;" onclick="loadOpShiftList()">جستجو</button>
        </div>
        <div id="opShiftListData"></div>
    </div>

    <div class="container" id="monthlyReportSection">
        <div class="section-header"><h3>📅 گزارش ماهانه</h3><button class="back-btn" onclick="backFromMonthly()">بازگشت</button></div>
        
        <div style="display:flex; gap:10px; margin-bottom:20px; background:#ecf0f1; padding:15px; border-radius:8px; border:1px solid #bdc3c7;">
            <div style="flex:1;">
                <label style="font-weight:bold; font-size:14px; margin-bottom:5px; display:block;">سال:</label>
                <select id="monthlyYear" onchange="loadMonthlyReport()" style="margin-bottom:0; padding:8px; font-size:14px;"></select>
            </div>
            <div style="flex:1;">
                <label style="font-weight:bold; font-size:14px; margin-bottom:5px; display:block;">ماه:</label>
                <select id="monthlyMonth" onchange="loadMonthlyReport()" style="margin-bottom:0; padding:8px; font-size:14px;">
                    <option value="1">فروردین</option>
                    <option value="2">اردیبهشت</option>
                    <option value="3">خرداد</option>
                    <option value="4">تیر</option>
                    <option value="5">مرداد</option>
                    <option value="6">شهریور</option>
                    <option value="7">مهر</option>
                    <option value="8">آبان</option>
                    <option value="9">آذر</option>
                    <option value="10">دی</option>
                    <option value="11">بهمن</option>
                    <option value="12">اسفند</option>
                </select>
            </div>
        </div>
        <div id="monthlyReportContent" style="line-height: 2.2; font-size: 15px;"></div>
    </div>

    <div class="container" id="weeklyReportSection">
        <div class="section-header"><h3>📅 گزارش هفتگی</h3><button class="back-btn" onclick="backFromWeekly()">بازگشت</button></div>
        
        <div style="display:flex; gap:10px; margin-bottom:20px; background:#ecf0f1; padding:15px; border-radius:8px; border:1px solid #bdc3c7;">
            <div style="flex:1;">
                <label style="font-weight:bold; font-size:14px; margin-bottom:5px; display:block;">سال:</label>
                <select id="reportYear" onchange="updateWeekDropdown()" style="margin-bottom:0; padding:8px; font-size:14px;"></select>
            </div>
            <div style="flex:1;">
                <label style="font-weight:bold; font-size:14px; margin-bottom:5px; display:block;">ماه:</label>
                <select id="reportMonth" onchange="updateWeekDropdown()" style="margin-bottom:0; padding:8px; font-size:14px;">
                    <option value="1">فروردین</option>
                    <option value="2">اردیبهشت</option>
                    <option value="3">خرداد</option>
                    <option value="4">تیر</option>
                    <option value="5">مرداد</option>
                    <option value="6">شهریور</option>
                    <option value="7">مهر</option>
                    <option value="8">آبان</option>
                    <option value="9">آذر</option>
                    <option value="10">دی</option>
                    <option value="11">بهمن</option>
                    <option value="12">اسفند</option>
                </select>
            </div>
            <div style="flex:2;">
                <label style="font-weight:bold; font-size:14px; margin-bottom:5px; display:block;">هفته:</label>
                <select id="reportWeek" onchange="loadWeeklyReport()" style="margin-bottom:0; padding:8px; font-size:14px;">
                    <option value="">در حال بارگذاری...</option>
                </select>
            </div>
        </div>

        <div id="weeklyReportContent" style="line-height: 2; font-size: 15px;"></div>
    </div>

    <div class="container" id="adminScreen">
        <button class="logout-btn" onclick="doLogout()">خروج</button>
        <h2 id="adminWelcomeName" style="color:#2c3e50; text-align:center; font-size:18px; margin-bottom:20px;"></h2>
        <div id="adminAlertBanner" style="display:none; background:#f8d7da; color:#721c24; padding:10px; border-radius:8px; margin-bottom:15px; text-align:center; font-weight:bold; cursor:pointer; border: 1px solid #f5c6cb;" onclick="showSection('adminConfirmSection'); loadPendingShifts()">
            ⚠️ توجه: شما <span id="adminAlertCount">۰</span> کارکرد مشکوک برای بررسی دارید!
        </div>
        <!-- v16.6 Dashboard -->
        <div class="admin-grid">
            <!-- عملیات روزانه -->
            <button class="btn-confirm" onclick="showSection('adminConfirmSection'); loadPendingShifts()"><span>✅</span> تایید کارکرد</button>
            <button class="btn-manual" onclick="showSection('adminManualSection')"><span>📝</span> ثبت دستی</button>
            <button class="btn-view" style="background: #3498db;" onclick="showSection('adminViewShiftsSection'); initAdminViewShifts()"><span>📋</span> مشاهده کارکرد</button>
            <button class="btn-view" style="background: #9b59b6;" onclick="showSection('adminSearchSection'); initAdminSearch()"><span>🔍</span> جستجوی کارکرد</button>
            
            <!-- گزارشات -->
            <button class="btn-report" style="background: #27ae60;" onclick="showSection('weeklyReportSection'); initWeeklyReport()"><span>📅</span> گزارش هفتگی</button>
            <button class="btn-report" style="background: #2980b9;" onclick="showSection('monthlyReportSection'); initMonthlyReport()"><span>📅</span> گزارش ماهانه</button>
            <button class="btn-analysis" style="background: #d35400;" onclick="showSection('adminAnalysisSection'); initAdminAnalysis()"><span>⏱</span> تحلیل زمان دوخت</button>
            <button class="btn-analysis" style="background: #8e44ad;" onclick="showSection('adminMonthlyFinancialsSection'); initMonthlyFinancials()"><span>💵</span> مالی ماهانه</button>
            
            <!-- تنظیمات -->
            <button class="btn-analysis" style="background: #16a085;" onclick="showSection('adminSalarySection'); initSalarySettings()"><span>💰</span> تنظیمات حقوق</button>
            <button class="btn-machine" onclick="showSection('adminMachineSection'); loadAdminMachines()"><span>⚙️</span> تنظیمات چرخ</button>
            <button class="btn-users" onclick="showSection('adminUserSection'); loadUsers()"><span>👥</span> تنظیمات کاربران</button>
            
            
            <button class="btn-delete" onclick="showSection('adminDeleteSection'); initAdminDelete()"><span>🗑</span> حذف کارکرد</button>
        </div>
    </div>

    <div class="container" id="adminConfirmSection">
        <div class="section-header"><h3>✅ تایید کارکرد</h3><button class="back-btn" onclick="showSection('adminScreen')">بازگشت</button></div>
        
        <div style="margin-bottom:15px; background:#ecf0f1; padding:12px; border-radius:8px; border: 1px solid #bdc3c7;">
            <div style="display:flex; gap:10px;">
                <div style="flex:1;">
                    <label style="font-weight:bold; font-size:14px; color:#2c3e50; margin-bottom:5px; display:block;">چرخ:</label>
                    <select id="admFilterMachine" onchange="loadPendingShifts()" style="margin-bottom:0; padding:8px; font-size:14px;">
                        <option value="all">همه چرخ‌ها</option>
                    </select>
                </div>
                <div style="flex:1;">
                    <label style="font-weight:bold; font-size:14px; color:#2c3e50; margin-bottom:5px; display:block;">شیفت:</label>
                    <select id="admFilterShift" onchange="loadPendingShifts()" style="margin-bottom:0; padding:8px; font-size:14px;">
                        <option value="all">همه شیفت‌ها</option>
                        <option value="صبح">صبح</option>
                        <option value="شب">شب</option>
                    </select>
                </div>
                <div style="flex:1;">
                    <label style="font-weight:bold; font-size:14px; color:#2c3e50; margin-bottom:5px; display:block;">ترتیب:</label>
                    <select id="admSortOrder" onchange="loadPendingShifts()" style="margin-bottom:0; padding:8px; font-size:14px;">
                        <option value="desc">جدید به قدیم</option>
                        <option value="asc">قدیم به جدید</option>
                    </select>
                </div>
            </div>
        </div>

        <div id="pendingList"></div>
    </div>

    <div class="container" id="adminManualSection" style="max-width: 500px;">
        <div class="section-header"><h3 id="manFormTitle">📝 ثبت دستی / ویرایش</h3><button class="back-btn" onclick="showSection('adminScreen')">بازگشت</button></div>
        
        <div id="manLastShiftDisplay" style="margin-bottom: 15px;"></div>
        <div id="manImmediatePrevDisplay" style="margin-bottom: 15px;"></div>
        <div id="manCheckShiftAlert" style="display: none; background: #f8d7da; color: #721c24; padding: 15px; border-radius: 8px; margin-bottom: 15px; text-align: center;"></div>

        <form id="manualForm">
            <label>شیفت</label>
            <select id="manShift" required onchange="triggerManFetch(true)">
                <option value="صبح">صبح</option>
                <option value="شب">شب</option>
            </select>

            <label>چرخ</label>
            <select id="manMachine" required onchange="handleManMachineChange(true)"></select>

            <label>تاریخ (برای تقویم کلیک کنید)</label>
            <input type="text" id="manDate" required placeholder="۱۴۰۵-۰۷-۰۱" style="direction: ltr; text-align: right;" onchange="triggerManFetch(false)">
            <button type="button" class="today-btn" onclick="setManTodayDate()">📅 درج سریع تاریخ امروز</button>
            
            <div class="zero-checkbox" id="manZeroCheckboxContainer">
                <input type="checkbox" id="manIsZeroWork" onchange="toggleManZeroMode()">
                <label for="manIsZeroWork">دستگاه امروز کار نکرده (ثبت کارکرد صفر)</label>
            </div>

            <div id="manNormalFields">
                <label>شمارنده سوزن</label>
                <input type="text" id="manCounter" oninput="formatCounterInput(this)" dir="ltr" style="text-align:right;">
                
                
            <div class="zero-checkbox" id="manRepairCheckboxContainer" style="background:#fff3cd; border-color:#ffc107; margin-top:10px; margin-bottom:15px;">
                <input type="checkbox" id="manIsRepairWork" onchange="toggleManRepairMode()">
                <label for="manIsRepairWork" style="color:#856404; cursor:pointer;">🔧 اصلاح خرابی (بدون محاسبه حقوق)</label>
            </div>

            <div id="manRepairFields" style="display: none; background: #fff3cd; padding: 15px; border-radius: 8px; margin-bottom: 15px; border: 1px solid #ffc107;">
                <p style="margin-top:0; color:#856404; font-size:13px; font-weight:bold;">اطلاعات خرابی‌های اصلاح شده:</p>
                <div style="display:grid; grid-template-columns: 1fr 1fr; gap:10px;">
                    <input type="text" id="manRepairPart1" placeholder="تکه خرابی ۱"  style="margin-bottom:5px;">
                    <input type="text" id="manRepairInvoice1" placeholder="شماره فاکتور ۱" oninput="formatPersianInput(this)" style="margin-bottom:5px;">
                    <input type="text" id="manRepairPart2" placeholder="تکه خرابی ۲"  style="margin-bottom:5px;">
                    <input type="text" id="manRepairInvoice2" placeholder="شماره فاکتور ۲" oninput="formatPersianInput(this)" style="margin-bottom:5px;">
                    <input type="text" id="manRepairPart3" placeholder="تکه خرابی ۳"  style="margin-bottom:5px;">
                    <input type="text" id="manRepairInvoice3" placeholder="شماره فاکتور ۳" oninput="formatPersianInput(this)" style="margin-bottom:5px;">
                    <input type="text" id="manRepairPart4" placeholder="تکه خرابی ۴"  style="margin-bottom:5px;">
                    <input type="text" id="manRepairInvoice4" placeholder="شماره فاکتور ۴" oninput="formatPersianInput(this)" style="margin-bottom:5px;">
                    <input type="text" id="manRepairPart5" placeholder="تکه خرابی ۵"  style="margin-bottom:5px;">
                    <input type="text" id="manRepairInvoice5" placeholder="شماره فاکتور ۵" oninput="formatPersianInput(this)" style="margin-bottom:5px;">
                </div>
            </div>
<div class="zero-checkbox" id="manChadorCheckboxContainer" style="display:none; background:#e8f4f8; border-color:#3498db; margin-top:10px; margin-bottom:15px;">
                    <input type="checkbox" id="manIsChadorWork" onchange="toggleManChadorMode()">
                    <label for="manIsChadorWork" style="color:#2980b9; cursor:pointer;">دوخت چادر</label>
                </div>

                <div id="manDesignWrapper">
                    <label>کد طرح</label>
                    <input type="text" id="manDesign" placeholder="۲۰۶" oninput="formatPersianInput(this)">
                </div>
                <div id="manSetNumberWrapper">
                    <label>شماره ست</label>
                    <input type="text" id="manSetNum" placeholder="۱۱۲" oninput="formatPersianInput(this)">
                </div>
                <div id="manPartsWrapper">
                    <label>تکه‌های دوخته شده</label>
                    <div class="parts-container" id="manPartsContainer" style="display:flex; flex-wrap:wrap; gap:10px; margin-bottom:15px;"></div>
                </div>

                <div id="manChadorFields" style="display: none; background: #e8f4f8; padding: 15px; border-radius: 8px; margin-bottom: 15px; border: 1px solid #3498db;">
                    <label style="color: #2980b9;">تعداد چادر دوخته شده</label>
                    <input type="text" id="manChadorCount" placeholder="۱۲" oninput="formatPersianInput(this)">
                    <label style="color: #2980b9; margin-top:10px; display:block;">شماره فاکتورها (حداقل یکی الزامی است)</label>
                    <div style="display:grid; grid-template-columns: 1fr 1fr; gap:10px;">
                        <input type="text" id="manChadorInv1" placeholder="فاکتور ۱ (اجباری)" oninput="formatPersianInput(this)" style="margin-bottom:5px;">
                        <input type="text" id="manChadorInv2" placeholder="فاکتور ۲" oninput="formatPersianInput(this)" style="margin-bottom:5px;">
                        <input type="text" id="manChadorInv3" placeholder="فاکتور ۳" oninput="formatPersianInput(this)" style="margin-bottom:5px;">
                        <input type="text" id="manChadorInv4" placeholder="فاکتور ۴" oninput="formatPersianInput(this)" style="margin-bottom:5px;">
                        <input type="text" id="manChadorInv5" placeholder="فاکتور ۵" oninput="formatPersianInput(this)" style="margin-bottom:5px;">
                        <input type="text" id="manChadorInv6" placeholder="فاکتور ۶" oninput="formatPersianInput(this)" style="margin-bottom:5px;">
                    </div>
                </div>

                <div id="manBonusContainer" class="zero-checkbox" style="background:#e8f8f5; border-color:#1abc9c; margin-top:10px; flex-direction: column; align-items: flex-start; padding: 12px;">
                    <div style="display:flex; align-items:center; width:100%;">
                        <input type="checkbox" id="manRequestBonus" style="margin-left:10px; margin-bottom:0; scale:1.5;">
                        <label for="manRequestBonus" style="color:#16a085; font-weight:bold; cursor:pointer; margin:0; font-size:16px;">ست جدید</label>
                    </div>
                    <div style="font-size:12px; color:#7f8c8d; margin-top:5px; margin-right: 25px;">(درخواست ۶۰,۰۰۰ سوزن پاداش - پس از تایید مدیر)</div>
                </div>

                <label>عکس صفحه دستگاه (دوربین یا گالری)</label>
                <input type="file" id="manPhoto" accept="image/*" style="border:2px dashed #ccc;">
            </div>

            <div id="manZeroFields" style="display: none; background: #fff3cd; padding: 15px; border-radius: 8px; margin-bottom: 15px;">
                <label style="color: #856404;">علت توقف کار</label>
                <select id="manZeroReason">
                    <option value="غیبت">غیبت</option>
                    <option value="خرابی دستگاه">خرابی دستگاه</option>
                    <option value="نبود ست">نبود ست برای دوخت</option>
                    <option value="سایر">سایر</option>
                </select>
                <label style="color: #856404;">توضیحات بیشتر (اختیاری)</label>
                <input type="text" id="manZeroNote" placeholder="توضیح دهید...">
            </div>

            <button type="submit" id="manSubmitBtn" style="background:#8e44ad;">ثبت</button>
        </form>
    </div>

<div class="container" id="adminSalarySection">
        <div class="section-header"><h3>💰 تنظیمات حقوق</h3><button class="back-btn" onclick="showSection('adminScreen')">بازگشت</button></div>
        
        <div style="display:flex; gap:10px; margin-bottom:20px; background:#ecf0f1; padding:15px; border-radius:8px; border:1px solid #bdc3c7;">
            <div style="flex:1;">
                <label style="font-weight:bold; font-size:14px; margin-bottom:5px; display:block;">سال:</label>
                <select id="salaryYear" onchange="loadSalarySettings()" style="margin-bottom:0; padding:8px; font-size:14px;"></select>
            </div>
            <div style="flex:1;">
                <label style="font-weight:bold; font-size:14px; margin-bottom:5px; display:block;">ماه:</label>
                <select id="salaryMonth" onchange="loadSalarySettings()" style="margin-bottom:0; padding:8px; font-size:14px;">
                    <option value="1">فروردین</option>
                    <option value="2">اردیبهشت</option>
                    <option value="3">خرداد</option>
                    <option value="4">تیر</option>
                    <option value="5">مرداد</option>
                    <option value="6">شهریور</option>
                    <option value="7">مهر</option>
                    <option value="8">آبان</option>
                    <option value="9">آذر</option>
                    <option value="10">دی</option>
                    <option value="11">بهمن</option>
                    <option value="12">اسفند</option>
                </select>
            </div>
        </div>

        <div class="card">
            
            <div style="background:#e3f2fd; padding:10px; border-radius:8px; margin-bottom:15px; border:1px solid #90caf9;">
                <h4 style="margin-top:0; color:#1565c0; font-size:14px; margin-bottom:10px;">☀️ شیفت صبح</h4>
                <div style="display:flex; gap:10px; margin-bottom:5px;">
                    <div style="flex:1;"><label style="font-size:12px;">روزانه:</label><input type="text" id="minDailyMorning" oninput="formatCounterInput(this)" dir="ltr" style="text-align:right;"></div>
                    <div style="flex:1;"><label style="font-size:12px;">هفتگی:</label><input type="text" id="minWeeklyMorning" oninput="formatCounterInput(this)" dir="ltr" style="text-align:right;"></div>
                    <div style="flex:1;"><label style="font-size:12px;">ماهانه:</label><input type="text" id="minMonthlyMorning" oninput="formatCounterInput(this)" dir="ltr" style="text-align:right;"></div>
                </div>
            </div>
            <div style="background:#f3e5f5; padding:10px; border-radius:8px; margin-bottom:15px; border:1px solid #ce93d8;">
                <h4 style="margin-top:0; color:#8e44ad; font-size:14px; margin-bottom:10px;">🌙 شیفت شب</h4>
                <div style="display:flex; gap:10px; margin-bottom:5px;">
                    <div style="flex:1;"><label style="font-size:12px;">روزانه:</label><input type="text" id="minDailyNight" oninput="formatCounterInput(this)" dir="ltr" style="text-align:right;"></div>
                    <div style="flex:1;"><label style="font-size:12px;">هفتگی:</label><input type="text" id="minWeeklyNight" oninput="formatCounterInput(this)" dir="ltr" style="text-align:right;"></div>
                    <div style="flex:1;"><label style="font-size:12px;">ماهانه:</label><input type="text" id="minMonthlyNight" oninput="formatCounterInput(this)" dir="ltr" style="text-align:right;"></div>
                </div>
            </div>
    <label style="font-weight:bold; font-size:14px; margin-bottom:5px; display:block;">قیمت هر سوزن (تومان):</label>
            <input type="text" id="pricePerStitch" placeholder="مثلا ۳.۸۴۶" oninput="formatDecimalInput(this)" dir="ltr" style="text-align:right; font-size:18px; margin-bottom:15px;">
            
            <label style="font-weight:bold; font-size:14px; margin-bottom:5px; display:block;">نرخ هر چادر (تومان):</label>
            <input type="text" id="pricePerChador" placeholder="مثلا ۵۰,۰۰۰" oninput="formatCounterInput(this)" dir="ltr" style="text-align:right; font-size:18px; margin-bottom:15px;">
            
            <div class="zero-checkbox" style="background:#f8f9fa; border-color:#ced4da; margin-bottom:10px;">
                <input type="checkbox" id="showSalaryToOp">
                <label for="showSalaryToOp" style="color:#495057; cursor:pointer; font-weight:bold;">نمایش حقوق به اپراتورها در گزارشات</label>
            </div>
            
            <div class="zero-checkbox" style="background:#f8f9fa; border-color:#ced4da; margin-bottom:15px;">
                <input type="checkbox" id="showOppositeSalaryToOp">
                <label for="showOppositeSalaryToOp" style="color:#495057; cursor:pointer; font-weight:bold;">نمایش حقوق شیفت مخالف به اپراتورها</label>
            </div>
            
            <button style="background:#16a085;" onclick="saveSalarySettings()">💾 ذخیره تنظیمات</button>
        </div>
    </div>

    <div class="container" id="adminMonthlyFinancialsSection">
        <div class="section-header"><h3>💵 مالی ماهانه (پاداش و جریمه)</h3><button class="back-btn" onclick="showSection('adminScreen')">بازگشت</button></div>
        
        <div style="display:flex; gap:10px; margin-bottom:20px; background:#ecf0f1; padding:15px; border-radius:8px; border:1px solid #bdc3c7;">
            <div style="flex:1;">
                <label style="font-weight:bold; font-size:14px; margin-bottom:5px; display:block;">سال:</label>
                <select id="finYear" onchange="loadMonthlyFinancials()" style="margin-bottom:0; padding:8px; font-size:14px;"></select>
            </div>
            <div style="flex:1;">
                <label style="font-weight:bold; font-size:14px; margin-bottom:5px; display:block;">ماه:</label>
                <select id="finMonth" onchange="loadMonthlyFinancials()" style="margin-bottom:0; padding:8px; font-size:14px;">
                    <option value="1">فروردین</option>
                    <option value="2">اردیبهشت</option>
                    <option value="3">خرداد</option>
                    <option value="4">تیر</option>
                    <option value="5">مرداد</option>
                    <option value="6">شهریور</option>
                    <option value="7">مهر</option>
                    <option value="8">آبان</option>
                    <option value="9">آذر</option>
                    <option value="10">دی</option>
                    <option value="11">بهمن</option>
                    <option value="12">اسفند</option>
                </select>
            </div>
        </div>

        <div id="monthlyFinancialsList"></div>
    </div>

    <div class="container" id="adminAnalysisSection">
        <div class="section-header"><h3>⏱ تحلیل زمان دوخت</h3><button class="back-btn" onclick="showSection('adminScreen')">بازگشت</button></div>
        
        <div style="display:flex; gap:10px; margin-bottom:20px; background:#ecf0f1; padding:15px; border-radius:8px; border:1px solid #bdc3c7;">
            <div style="flex:1;">
                <label style="font-weight:bold; font-size:14px; margin-bottom:5px; display:block;">سال:</label>
                <select id="analysisYear" onchange="loadAnalysis()" style="margin-bottom:0; padding:8px; font-size:14px;"></select>
            </div>
            <div style="flex:1;">
                <label style="font-weight:bold; font-size:14px; margin-bottom:5px; display:block;">ماه:</label>
                <select id="analysisMonth" onchange="loadAnalysis()" style="margin-bottom:0; padding:8px; font-size:14px;">
                    <option value="1">فروردین</option>
                    <option value="2">اردیبهشت</option>
                    <option value="3">خرداد</option>
                    <option value="4">تیر</option>
                    <option value="5">مرداد</option>
                    <option value="6">شهریور</option>
                    <option value="7">مهر</option>
                    <option value="8">آبان</option>
                    <option value="9">آذر</option>
                    <option value="10">دی</option>
                    <option value="11">بهمن</option>
                    <option value="12">اسفند</option>
                </select>
            </div>
        </div>
        <div id="analysisData"></div>
    </div>

    <div class="container" id="adminViewShiftsSection">
        <div class="section-header"><h3>📋 مشاهده کل کارکردها</h3><button class="back-btn" onclick="showSection('adminScreen')">بازگشت</button></div>
        
        <div style="margin-bottom:15px; background:#ecf0f1; padding:12px; border-radius:8px; border: 1px solid #bdc3c7;">
            <div style="display:flex; gap:10px; margin-bottom:10px;">
                <div style="flex:1;">
                    <label style="font-weight:bold; font-size:14px; color:#2c3e50; margin-bottom:5px; display:block;">چرخ:</label>
                    <select id="admViewMachineFilter" onchange="loadAdminViewShifts()" style="margin-bottom:0; padding:8px; font-size:14px;">
                        <option value="all">همه چرخ‌ها</option>
                    </select>
                </div>
                <div style="flex:1;">
                    <label style="font-weight:bold; font-size:14px; color:#2c3e50; margin-bottom:5px; display:block;">شیفت:</label>
                    <select id="admViewShiftFilter" onchange="loadAdminViewShifts()" style="margin-bottom:0; padding:8px; font-size:14px;">
                        <option value="all">همه شیفت‌ها</option>
                        <option value="صبح">صبح</option>
                        <option value="شب">شب</option>
                    </select>
                </div>
                <div style="flex:1;">
                    <label style="font-weight:bold; font-size:14px; color:#2c3e50; margin-bottom:5px; display:block;">ترتیب:</label>
                    <select id="admViewSortOrder" onchange="loadAdminViewShifts()" style="margin-bottom:0; padding:8px; font-size:14px;">
                        <option value="desc">جدید به قدیم</option>
                        <option value="asc">قدیم به جدید</option>
                    </select>
                </div>
            </div>
        </div>
        <div style="display:flex; gap:10px; margin-bottom:15px;">
            <input type="text" id="admViewStartDate" placeholder="از تاریخ" style="font-size:14px; text-align:center;">
            <input type="text" id="admViewEndDate" placeholder="تا تاریخ" style="font-size:14px; text-align:center;">
            <button style="margin:0; width:80px; background:#2980b9; font-size:14px;" onclick="loadAdminViewShifts()">جستجو</button>
        </div>
        <div id="adminViewShiftsList"></div>
    </div>

    <div class="container" id="adminSearchSection">
        <div class="section-header"><h3>🔍 جستجوی کارکرد</h3><button class="back-btn" onclick="showSection('adminScreen')">بازگشت</button></div>
        
        <div style="margin-bottom:15px; background:#ecf0f1; padding:15px; border-radius:8px; border: 1px solid #bdc3c7;">
            <div style="display:grid; grid-template-columns: 1fr 1fr; gap:10px;">
                <div>
                    <label style="font-weight:bold; font-size:14px; color:#2c3e50; margin-bottom:5px; display:block;">کد طرح:</label>
                    <input type="text" id="srchDesign" placeholder="مثلا ۲۰۶" oninput="formatPersianInput(this)" style="margin-bottom:0; padding:8px; font-size:14px;">
                </div>
                <div>
                    <label style="font-weight:bold; font-size:14px; color:#2c3e50; margin-bottom:5px; display:block;">شماره ست:</label>
                    <input type="text" id="srchSetNum" placeholder="مثلا ۱۱۲" oninput="formatPersianInput(this)" style="margin-bottom:0; padding:8px; font-size:14px;">
                </div>
                <div>
                    <label style="font-weight:bold; font-size:14px; color:#2c3e50; margin-bottom:5px; display:block;">تکه دوخته شده:</label>
                    <select id="srchParts" style="margin-bottom:0; padding:8px; font-size:14px;">
                        <option value="">همه</option>
                        <option value="جیگ">جیگ</option>
                        <option value="پشت بدن">پشت بدن</option>
                        <option value="آستین">آستین</option>
                        <option value="تک">تک</option>
                        <option value="شلوار">شلوار</option>
                        <option value="پندول">پندول</option>
                        <option value="سریگ">سریگ</option>
                    </select>
                </div>
                <div>
                    <label style="font-weight:bold; font-size:14px; color:#2c3e50; margin-bottom:5px; display:block;">چرخ:</label>
                    <select id="srchMachine" style="margin-bottom:0; padding:8px; font-size:14px;">
                        <option value="">همه</option>
                    </select>
                </div>
                <div>
                    <label style="font-weight:bold; font-size:14px; color:#2c3e50; margin-bottom:5px; display:block;">شیفت:</label>
                    <select id="srchShift" style="margin-bottom:0; padding:8px; font-size:14px;">
                        <option value="">همه</option>
                        <option value="صبح">صبح</option>
                        <option value="شب">شب</option>
                    </select>
                </div>
                <div>
                    <label style="font-weight:bold; font-size:14px; color:#2c3e50; margin-bottom:5px; display:block;">ترتیب:</label>
                    <select id="srchSortOrder" style="margin-bottom:0; padding:8px; font-size:14px;">
                        <option value="desc">جدید به قدیم</option>
                        <option value="asc">قدیم به جدید</option>
                    </select>
                </div>
                <div>
                    <label style="font-weight:bold; font-size:14px; color:#2c3e50; margin-bottom:5px; display:block;">از تاریخ:</label>
                    <input type="text" id="srchStartDate" placeholder="۱۴۰۵-۰۱-۰۱" style="margin-bottom:0; padding:8px; font-size:14px; direction:ltr; text-align:right;">
                </div>
                <div>
                    <label style="font-weight:bold; font-size:14px; color:#2c3e50; margin-bottom:5px; display:block;">تا تاریخ:</label>
                    <input type="text" id="srchEndDate" placeholder="۱۴۰۵-۱۲-۲۹" style="margin-bottom:0; padding:8px; font-size:14px; direction:ltr; text-align:right;">
                </div>
            </div>
            <button style="margin-top:15px; margin-bottom:0; background:#9b59b6;" onclick="loadAdminSearch()">🔍 جستجو</button>
        </div>
        
        <div id="adminSearchResults"></div>
    </div>

    <div class="container" id="adminMachineSection">
        <div class="section-header"><h3>⚙️ چرخ‌ها</h3><button class="back-btn" onclick="showSection('adminScreen')">بازگشت</button></div>
        <div style="display:flex; gap:10px; margin-bottom:15px;">
            <input type="text" id="newMachineName" placeholder="نام چرخ" style="margin:0;">
            <button style="margin:0; width:100px;" onclick="addMachine()">افزودن</button>
        </div>
        <div id="machineList"></div>
    </div>

    <div class="container" id="adminUserSection">
        <div class="section-header"><h3>👥 کاربران</h3><button class="back-btn" onclick="showSection('adminScreen')">بازگشت</button></div>
        <div class="card" style="background:#e8f8f5;">
            <input type="text" id="newName" placeholder="نام">
            <input type="tel" id="newPhone" placeholder="شماره">
            <input type="password" id="newPassword" placeholder="رمز">
            <select id="newRole" onchange="toggleCreateShift()"><option value="operator">اپراتور</option><option value="admin">مدیر</option></select>
            <div id="createShiftDiv"><select id="newShift"><option value="صبح">صبح</option><option value="شب">شب</option></select></div>
            <button style="background:#2c3e50;" onclick="createUser()">ایجاد</button>
        </div>
        <button class="btn-analysis" style="background: #e74c3c; margin-top: 15px;" onclick="showSection('changePasswordSection')"><span>🔐</span> تغییر رمز عبور (مدیر)</button>
        <div id="usersList"></div>
    </div>

    <div class="container" id="adminDeleteSection">
        <div class="section-header"><h3>🗑 حذف</h3><button class="back-btn" onclick="showSection('adminScreen')">بازگشت</button></div>
        
        <div style="margin-bottom:15px; background:#ecf0f1; padding:12px; border-radius:8px; border: 1px solid #bdc3c7;">
            <div style="display:flex; gap:10px;">
                <div style="flex:1;">
                    <label style="font-weight:bold; font-size:14px; color:#2c3e50; margin-bottom:5px; display:block;">چرخ:</label>
                    <select id="delFilterMachine" onchange="loadDeleteList()" style="margin-bottom:0; padding:8px; font-size:14px;">
                        <option value="all">همه چرخ‌ها</option>
                    </select>
                </div>
                <div style="flex:1;">
                    <label style="font-weight:bold; font-size:14px; color:#2c3e50; margin-bottom:5px; display:block;">شیفت:</label>
                    <select id="delFilterShift" onchange="loadDeleteList()" style="margin-bottom:0; padding:8px; font-size:14px;">
                        <option value="all">همه شیفت‌ها</option>
                        <option value="صبح">صبح</option>
                        <option value="شب">شب</option>
                    </select>
                </div>
            </div>
        </div>
        
        <div id="deleteList"></div>
    </div>

    
    <div class="container" id="changePasswordSection" style="max-width: 400px;">
        <div class="section-header"><h3>🔐 تغییر رمز عبور</h3><button class="back-btn" onclick="backFromChangePass()">بازگشت</button></div>
        
        <div class="card" style="background:#f9f9f9;">
            <label style="font-weight:bold; font-size:14px; margin-bottom:5px; display:block;">رمز عبور فعلی:</label>
            <input type="password" id="oldPassword" placeholder="****" style="margin-bottom:15px;">
            
            <label style="font-weight:bold; font-size:14px; margin-bottom:5px; display:block;">رمز عبور جدید:</label>
            <input type="password" id="newPassword" placeholder="****" style="margin-bottom:15px;">
            
            <label style="font-weight:bold; font-size:14px; margin-bottom:5px; display:block;">تکرار رمز عبور جدید:</label>
            <input type="password" id="confirmPassword" placeholder="****" style="margin-bottom:20px;">
            
            <div id="changePassStatus" style="text-align:center; font-weight:bold; margin-bottom:15px;"></div>
            
            <button style="background:#2980b9;" onclick="submitChangePassword()">💾 ذخیره رمز جدید</button>
        </div>
    </div>

<div class="modal" id="imageZoomModal" style="background: rgba(0,0,0,0.95); z-index: 9999; position: fixed; top: 0; left: 0; width: 100%; height: 100%; align-items: center; justify-content: center;" onclick="this.style.display='none'">
        <span style="position:absolute; top:15px; right:20px; color:white; font-size:45px; font-weight:bold; cursor:pointer; z-index:10000;">&times;</span>
        <img id="zoomedImage" src="" style="width: 100%; max-height: 95vh; object-fit: contain; pointer-events: none;">
    </div>

    <div class="modal" id="previewModal">
        <div class="modal-content">
            <h3 style="text-align:center; color:#2c3e50;">🔍 پیش‌نمایش ثبت کارکرد</h3>
            <div id="previewContent" style="margin: 20px 0; font-size: 16px; line-height: 2;"></div>
            <button style="background:#2ecc71;" onclick="confirmSubmitShift()">✅ تایید و ارسال به مدیر</button>
            <button class="close-modal" onclick="document.getElementById('previewModal').style.display='none'">✏️ ویرایش اطلاعات</button>
        </div>
    </div>

    <div class="modal" id="detailModal">
        <div class="modal-content">
            <img id="modalPhoto" src="" style="width:100%; border-radius:8px; margin-bottom:15px; cursor:pointer;">
            <div id="modalDetails" style="font-size:14px; line-height: 1.8;"></div>
            <button class="close-modal" onclick="document.getElementById('detailModal').style.display='none'">بستن</button>
        </div>
    </div>

    <script>
        let authToken = localStorage.getItem('token');
        let userRole = localStorage.getItem('role');
        let userShift = localStorage.getItem('shift_type');
        let adminChartInst = null, opChartInst = null;
        let editingShiftId = null;
        let editingAdminShiftId = null;
        let shiftToSubmit = null;
        let lastRejectedDate = null;
        let isEditingDateLoading = false;

        function handleMachineChange() {
            checkExistingShift();
            loadLastShifts();
            loadImmediatePrev();
            fetchAndSetSuggestedDate();
            
            const mach = document.getElementById('machine').value;
            if (mach.includes('چادر')) {
                document.getElementById('chadorCheckboxContainer').style.display = 'flex';
            } else {
                document.getElementById('chadorCheckboxContainer').style.display = 'none';
                document.getElementById('isChadorWork').checked = false;
                toggleChadorMode();
            }
        }

        function toggleChadorMode() {
            const isChador = document.getElementById('isChadorWork').checked;
            if (isChador) {
                document.getElementById('designWrapper').style.display = 'none';
                document.getElementById('setNumberWrapper').style.display = 'none';
                document.getElementById('partsWrapper').style.display = 'none';
                document.getElementById('bonusContainer').style.display = 'none';
                document.getElementById('chadorFields').style.display = 'block';
                document.getElementById('requestBonus').checked = false;
            } else {
                document.getElementById('designWrapper').style.display = 'block';
                document.getElementById('setNumberWrapper').style.display = 'block';
                document.getElementById('partsWrapper').style.display = 'block';
                document.getElementById('bonusContainer').style.display = 'flex';
                document.getElementById('chadorFields').style.display = 'none';
            }
        }

        function toEnglishDigits(str) {
            if (str === null || str === undefined) return '';
            const persian = [/۰/g, /۱/g, /۲/g, /۳/g, /۴/g, /۵/g, /۶/g, /۷/g, /۸/g, /۹/g];
            const english = ['0', '1', '2', '3', '4', '5', '6', '7', '8', '9'];
            str = str.toString();
            for (let i = 0; i < 10; i++) { str = str.replace(persian[i], english[i]); }
            return str;
        }

        function toPersianDigits(str) {
            if (str === null || str === undefined) return '';
            const persian = ['۰','۱','۲','۳','۴','۵','۶','۷','۸','۹'];
            return str.toString().replace(/\d/g, x => persian[x]);
        }

        function formatNum(num) {
            if (num === null || num === undefined) return 'نامشخص';
            return toPersianDigits(Number(num).toLocaleString('en-US'));
        }

        function formatDate(dateStr) {
            if (!dateStr) return '';
            let cleanStr = toEnglishDigits(dateStr.toString()).replace(/\//g, '-');
            let parts = cleanStr.split('-');
            if (parts.length !== 3) return dateStr;
            let months = ['فروردین', 'اردیبهشت', 'خرداد', 'تیر', 'مرداد', 'شهریور', 'مهر', 'آبان', 'آذر', 'دی', 'بهمن', 'اسفند'];
            let m = parseInt(parts[1]);
            let d = parseInt(parts[2]);
            let y = parts[0];
            if (isNaN(m) || isNaN(d) || isNaN(parseInt(y))) return dateStr;
            let dayStr = d < 10 ? '0'+d : d;
            return toPersianDigits(`${dayStr} ${months[m-1]} ${y}`);
        }

        function formatCounterInput(input) {
            let raw = toEnglishDigits(input.value).replace(/[^\d]/g, '');
            if (raw) { input.value = toPersianDigits(Number(raw).toLocaleString('en-US')); } else { input.value = ''; }
        }

        function formatDecimalInput(input) {
            let value = input.value;
            let englishStr = toEnglishDigits(value);
            englishStr = englishStr.replace(/٫/g, '.');
            englishStr = englishStr.replace(/[^\d\.]/g, '');
            
            let parts = englishStr.split('.');
            let integerPart = parts[0];
            let decimalPart = parts.length > 1 ? parts[1] : null;
            
            let formattedInteger = integerPart ? Number(integerPart).toLocaleString('en-US') : '';
            let finalStr = formattedInteger;
            if (decimalPart !== null) {
                finalStr += '.' + decimalPart;
            }
            
            input.value = toPersianDigits(finalStr);
        }

        function formatPersianInput(input) {
            let raw = toEnglishDigits(input.value).replace(/[^\d]/g, '');
            input.value = toPersianDigits(raw);
        }

        function parseError(detail) {
            if (!detail) return "مشکلی پیش آمد";
            if (typeof detail === 'string') return detail;
            if (Array.isArray(detail)) {
                return detail.map(e => {
                    if (typeof e === 'string') return e;
                    if (e.msg) {
                        const field = e.loc ? e.loc.filter(x => x !== 'body').join('.') : '';
                        return field ? `${field}: ${e.msg}` : e.msg;
                    }
                    return JSON.stringify(e);
                }).join(' | ');
            }
            return String(detail);
        }

        $(document).ready(function() {
            try {
                $('#date').persianDatepicker({ format: 'YYYY-MM-DD', autoClose: true, initialValue: false, persianDigit: true, onSelect: function() { checkExistingShift(); loadImmediatePrev(); } });
                $('#opListStartDate, #opListEndDate').persianDatepicker({ format: 'YYYY-MM-DD', autoClose: true, initialValue: false, persianDigit: true });
                $('#manDate').persianDatepicker({ format: 'YYYY-MM-DD', autoClose: true, initialValue: false, persianDigit: true, onSelect: function() { triggerManFetch(); } });
                $('#admViewStartDate, #admViewEndDate').persianDatepicker({ format: 'YYYY-MM-DD', autoClose: true, initialValue: false, persianDigit: true });
                $('#srchStartDate, #srchEndDate').persianDatepicker({ format: 'YYYY-MM-DD', autoClose: true, initialValue: false, persianDigit: true });
                $('#srchStartDate, #srchEndDate').on('click', function() { $(this).persianDatepicker('show'); });
                $('#date, #opListStartDate, #opListEndDate, #manDate, #admViewStartDate, #admViewEndDate').on('click', function() { $(this).persianDatepicker('show'); });
            } catch (e) { console.log("Datepicker error", e); }

            const partsList = ["جیگ", "پشت بدن", "آستین", "تک", "شلوار", "پندول", "سریگ"];
            const partsContainer = document.getElementById('parts-container');
            const manPartsContainer = document.getElementById('manPartsContainer');
            partsList.forEach(part => {
                const label = document.createElement('label');
                label.innerHTML = `<input type="checkbox" value="${part}"> ${part}`;
                partsContainer.appendChild(label);
                
                const manLabel = document.createElement('label');
                manLabel.innerHTML = `<input type="checkbox" value="${part}"> ${part}`;
                manPartsContainer.appendChild(manLabel);
            });

            routeUser();
        });

        function showSection(id) {
            document.querySelectorAll('.container').forEach(c => c.classList.remove('active'));
            document.getElementById(id).classList.add('active');
            if(id === 'adminScreen') { loadAdminDashboard(); }
            if(id === 'registerSection') {
                if (!editingShiftId) {
                    clearFields();
                    document.getElementById('formTitle').innerText = "📝 ثبت کارکرد";
                    document.getElementById('submitBtn').innerText = "ارسال به مدیر";
                    document.getElementById('checkShiftAlert').style.display = 'none';
                    document.getElementById('editPhotoPreview').style.display = 'none';
                }
                loadLastShifts();
                if (!editingShiftId) fetchAndSetSuggestedDate();
            }
            if(id === 'adminManualSection') {
                if (!editingAdminShiftId) {
                    document.getElementById('manualForm').reset();
                    document.getElementById('manFormTitle').innerText = "📝 ثبت دستی";
                    document.getElementById('manSubmitBtn').innerText = "ثبت";
                    window.currentEditingOpId = null;
                    window.currentEditingOpName = null;
                    const infoDiv = document.getElementById('manEditingInfo');
                    if (infoDiv) infoDiv.style.display = 'none';
                }
                loadAdminUsersAndMachines();
            }
        }

        function doLogout() { localStorage.clear(); location.reload(); }

        async function doLogin() {
            const btn = document.querySelector('#loginScreen button');
            const statusEl = document.getElementById('loginStatus');
            if (!btn || !statusEl) return;
            
            btn.disabled = true;
            statusEl.innerText = "در حال بررسی...";
            statusEl.style.color = "blue";

            try {
                const res = await fetch('http://185.222.163.15:8000/api/login', {
                    method: 'POST', headers: {'Content-Type': 'application/json'},
                    body: JSON.stringify({
                        phone_number: toEnglishDigits(document.getElementById('phone').value), 
                        password: toEnglishDigits(document.getElementById('password').value)
                    })
                });
                const data = await res.json();
                
                if (res.ok) {
                    localStorage.setItem('token', data.token); 
                    localStorage.setItem('role', data.role); 
                    localStorage.setItem('shift_type', data.shift_type || '');
                    localStorage.setItem('userName', data.name);
                    
                    statusEl.innerText = "✅ ورود موفق. در حال انتقال...";
                    statusEl.style.color = "green";
                    setTimeout(() => { window.location.reload(); }, 300);
                } else { 
                    statusEl.innerText = data.detail || "خطا در ورود"; 
                    statusEl.style.color = "red";
                    btn.disabled = false;
                }
            } catch(e) {
                statusEl.innerText = "خطای شبکه: " + e.message;
                statusEl.style.color = "red";
                btn.disabled = false;
            }
        }

        function routeUser() {
            document.querySelectorAll('.container').forEach(c => c.classList.remove('active'));
            if (!authToken) showSection('loginScreen');
            else if (userRole === 'admin') {
                showSection('adminScreen');
                document.getElementById('adminWelcomeName').innerText = `👋 خوش آمدید ${localStorage.getItem('userName') || 'مدیر'}`;
            }
            else {
                showSection('operatorDashboard');
                document.getElementById('opWelcomeName').innerText = `👋 خوش آمدید ${localStorage.getItem('userName') || 'اپراتور'}`;
                document.getElementById('operatorShiftDisplay').innerHTML = `<div class="shift-badge">شیفت شما: ${userShift}</div>`;
                loadMachines();
                checkOperatorNotifications();
            }
        }

        function setTodayDate() {
            fetch('http://185.222.163.15:8000/api/today').then(r => r.json()).then(d => {
                document.getElementById('date').value = toPersianDigits(d.date);
                $('#date').persianDatepicker('setDate', d.date);
                checkExistingShift();
                loadImmediatePrev();
            });
        }

        function clearFields() {
            document.getElementById('counter').value = '';
            document.getElementById('design_code').value = '';
            document.getElementById('set_number').value = '';
            document.querySelectorAll('#parts-container input').forEach(cb => cb.checked = false);
            document.getElementById('photo').value = '';
            document.getElementById('isZeroWork').checked = false;
            document.getElementById('zeroReason').value = 'غیبت';
            document.getElementById('zeroNote').value = '';
            document.getElementById('requestBonus').checked = false;
            document.getElementById('isChadorWork').checked = false;
            document.getElementById('chadorCount').value = '';
            for (let i = 1; i <= 6; i++) document.getElementById('chadorInvoice' + i).value = '';
            toggleZeroMode();
            toggleChadorMode();
        }

        async function fetchAndSetSuggestedDate() {
            try {
                const machineVal = document.getElementById('machine') ? document.getElementById('machine').value : '';
                let url = 'http://185.222.163.15:8000/api/operator/suggest_date?t=' + Date.now();
                if (machineVal) url += `&machine=${encodeURIComponent(machineVal)}`;
                
                const res = await fetch(url, { headers: { 'Authorization': `Bearer ${authToken}` } });
                const data = await res.json();
                
                if (data && data.date) {
                    const dateInput = document.getElementById('date');
                    dateInput.value = toPersianDigits(data.date);
                    setTimeout(() => {
                        try {
                            $('#date').persianDatepicker('setDate', data.date);
                            dateInput.value = toPersianDigits(data.date);
                        } catch(e) { console.error(e); }
                    }, 100);
                    checkExistingShift();
                    loadImmediatePrev();
                } else {
                    // فال‌بک: اگر سرور تاریخ نداد، تاریخ امروز را بگذار
                    const today = new Date();
                    const y = today.getFullYear();
                    const m = String(today.getMonth() + 1).padStart(2, '0');
                    const d = String(today.getDate()).padStart(2, '0');
                    document.getElementById('date').value = toPersianDigits(`${y}-${m}-${d}`);
                }
            } catch (e) { 
                console.error("Date suggest failed", e); 
            }
        }

        async function loadImmediatePrev() {
            const dateInput = document.getElementById('date').value;
            const date = toEnglishDigits(dateInput);
            const machine = document.getElementById('machine').value;
            const shift = userShift || localStorage.getItem('shift_type');
            if (!date || !machine || !shift) return;

            try {
                const res = await fetch(`http://185.222.163.15:8000/api/operator/immediate_prev_info?date=${date}&machine=${encodeURIComponent(machine)}&shift_type=${encodeURIComponent(shift)}&t=${Date.now()}`, { headers: { 'Authorization': `Bearer ${authToken}` } });
                const data = await res.json();
                const div = document.getElementById('immediatePrevDisplay');
                if (!div) return;
                
                if (data.exists) {
                    const s = data.data;
                    let workHtml = s.zero_reason ? `<span style="color:#e74c3c;">⚠️ کارکرد صفر: ${s.zero_reason}</span>` : `طرح: ${toPersianDigits(s.design)} | ست: ${toPersianDigits(s.set_number)} | شمارنده: ${formatNum(s.counter)}`;
                    
                    if (s.jig_bonus > 0) {
                        workHtml += ` | <span style="color:#27ae60; font-weight:bold;">🎁 ست جدید</span>`;
                    }
                    
                    let statusText = s.status === 'pending' ? '<span style="color:#e67e22;"> (در انتظار تایید)</span>' : '';
                    div.innerHTML = `
                        <div style="background:#fff8e1; padding:12px; border-radius:8px; border:1px solid #ffe082;">
                            <div style="font-weight:bold; color:#f57f17; margin-bottom:5px; font-size:15px;">📋 شیفت قبلی (${s.shift_type} ${s.day_name}):</div>
                            <div style="font-size:13px; line-height:1.6; color:#2c3e50;">
                                <strong>تاریخ:</strong> ${formatDate(s.date)}${statusText}<br>
                                <strong>چرخ:</strong> ${toPersianDigits(s.machine)} | <strong>اپراتور:</strong> ${s.operator_name}<br>
                                ${workHtml}
                            </div>
                        </div>`;
                } else {
                    let missingText = "شیفت قبلی ثبت نشده است.";
                    if (data.expected_date && data.expected_shift) {
                        if (data.rejected) {
                            missingText = `شیفت ${data.expected_shift} تاریخ ${formatDate(data.expected_date)} رد شده است.`;
                        } else {
                            missingText = `شیفت ${data.expected_shift} تاریخ ${formatDate(data.expected_date)} ثبت نشده است.`;
                        }
                    }
                    div.innerHTML = `
                        <div style="background:#fdf2f2; padding:12px; border-radius:8px; border:1px solid #f5c6cb;">
                            <div style="font-weight:bold; color:#c0392b; font-size:14px; text-align:center;">
                                ⚠️ ${missingText}
                            </div>
                        </div>`;
                }
            } catch (e) { console.error(e); }
        }

        async function loadLastShifts() {
            const machineVal = document.getElementById('machine') ? document.getElementById('machine').value : '';
            if (!machineVal) return;
            try {
                const res = await fetch(`http://185.222.163.15:8000/api/operator/last_shifts?machine=${encodeURIComponent(machineVal)}&t=${Date.now()}`, { headers: { 'Authorization': `Bearer ${authToken}` } });
                const data = await res.json();
                const div = document.getElementById('lastShiftDisplay');
                if (!div) return;
                
                let html = '';
                if (data.same.exists) {
                    const s = data.same.data;
                    let workHtml = s.zero_reason ? `<span style="color:#e74c3c;">⚠️ کارکرد صفر: ${s.zero_reason}</span>` : `طرح: ${toPersianDigits(s.design)} | ست: ${toPersianDigits(s.set_number)} | شمارنده: ${formatNum(s.counter)}`;
                    html += `<div style="background:#e8f8f5; padding:12px; border-radius:8px; border:1px solid #1abc9c; margin-bottom:10px;">
                        <div style="font-weight:bold; color:#16a085; margin-bottom:5px; font-size:15px;">📌 آخرین شیفت (${s.shift_type}) شما:</div>
                        <div style="font-size:13px; line-height:1.6; color:#2c3e50;">
                            <strong>تاریخ:</strong> ${formatDate(s.date)} (${s.day_name})<br>
                            <strong>چرخ:</strong> ${toPersianDigits(s.machine)}<br>
                            ${workHtml}
                        </div>
                    </div>`;
                } else {
                    html += `<div style="background:#e8f8f5; padding:10px; border-radius:8px; border:1px solid #1abc9c; text-align:center; color:#16a085; font-size:14px; margin-bottom:10px;">هنوز شیفتی برای این چرخ ثبت نکرده‌اید.</div>`;
                }
                
                if (data.opposite.exists) {
                    const s = data.opposite.data;
                    let workHtml = s.zero_reason ? `<span style="color:#e74c3c;">⚠️ کارکرد صفر: ${s.zero_reason}</span>` : `طرح: ${toPersianDigits(s.design)} | ست: ${toPersianDigits(s.set_number)} | شمارنده: ${formatNum(s.counter)}`;
                    html += `<div style="background:#f4f6f7; padding:12px; border-radius:8px; border:1px solid #bdc3c7;">
                        <div style="font-weight:bold; color:#7f8c8d; margin-bottom:5px; font-size:15px;">🔄 آخرین شیفت مخالف (${s.shift_type}) این چرخ:</div>
                        <div style="font-size:13px; line-height:1.6; color:#2c3e50;">
                            <strong>تاریخ:</strong> ${formatDate(s.date)} (${s.day_name})<br>
                            <strong>چرخ:</strong> ${toPersianDigits(s.machine)}<br>
                            <strong>اپراتور:</strong> ${s.op_name}<br>
                            ${workHtml}
                        </div>
                    </div>`;
                } else {
                    html += `<div style="background:#f4f6f7; padding:10px; border-radius:8px; border:1px solid #bdc3c7; text-align:center; color:#7f8c8d; font-size:14px;">هنوز شیفت مخالفی برای این چرخ ثبت نشده است.</div>`;
                }
                div.innerHTML = html;
            } catch(e) { console.error(e); }
        }

        async function loadMachines() {
            try {
                const res = await fetch('http://185.222.163.15:8000/api/machines', { headers: { 'Authorization': `Bearer ${authToken}` } });
                const data = await res.json();
                const select = document.getElementById('machine');
                if(select) select.innerHTML = data.machines.map(m => `<option value="${m}">${toPersianDigits(m)}</option>`).join('');
                
                const filterSelect = document.getElementById('opListMachine');
                if (filterSelect) {
                    filterSelect.innerHTML = '<option value="all">همه چرخ‌ها</option>' + data.machines.map(m => `<option value="${m}">${toPersianDigits(m)}</option>`).join('');
                }
            } catch (e) { console.error(e); }
            checkExistingShift();
        }

        async function checkOperatorNotifications() {
            try {
                const res = await fetch('http://185.222.163.15:8000/api/operator/notifications', { headers: { 'Authorization': `Bearer ${authToken}` } });
                const data = await res.json();
                if (data.rejected_count > 0) {
                    lastRejectedDate = data.last_rejected_date;
                    document.getElementById('opNotifAlert').style.display = 'block';
                    document.getElementById('opNotifAlert').innerText = `⚠️ شما ${toPersianDigits(data.rejected_count)} کارکرد رد شده دارید! برای اصلاح کلیک کنید.`;
                } else {
                    document.getElementById('opNotifAlert').style.display = 'none';
                }
            } catch(e) { console.error(e); }
        }

        async function goToRejectedShifts() {
            showSection('opShiftListSection');
            await loadMachines();
            
            if (lastRejectedDate) {
                document.getElementById('opListStartDate').value = lastRejectedDate;
                document.getElementById('opListEndDate').value = lastRejectedDate;
                $('#opListStartDate').persianDatepicker('setDate', lastRejectedDate);
                $('#opListEndDate').persianDatepicker('setDate', lastRejectedDate);
            }
            $('#opListMachine').off('change').on('change', function() { loadOpShiftList(); });
            $('#opListSortOrder').off('change').on('change', function() { loadOpShiftList(); });
            loadOpShiftList();
        }

        async function openOpShiftList() {
            showSection('opShiftListSection');
            let today = new Date();
            let tenDaysAgo = new Date(today.getTime() - 10 * 24 * 60 * 60 * 1000);
            let startStr = new persianDate(tenDaysAgo).format('YYYY-MM-DD');
            let endStr = new persianDate(today).format('YYYY-MM-DD');
            
            document.getElementById('opListStartDate').value = startStr;
            document.getElementById('opListEndDate').value = endStr;
            $('#opListStartDate').persianDatepicker('setDate', startStr);
            $('#opListEndDate').persianDatepicker('setDate', endStr);
            
            await loadMachines();
            $('#opListMachine').off('change').on('change', function() { loadOpShiftList(); });
            $('#opListSortOrder').off('change').on('change', function() { loadOpShiftList(); });
            loadOpShiftList();
        }

        async function loadOpShiftList() {
            let start = toEnglishDigits(document.getElementById('opListStartDate').value);
            let end = toEnglishDigits(document.getElementById('opListEndDate').value);
            let mach = document.getElementById('opListMachine').value;
            let sortOrder = document.getElementById('opListSortOrder') ? document.getElementById('opListSortOrder').value : 'desc';
            if (!start || !end) return;
            try {
                const res = await fetch(`http://185.222.163.15:8000/api/operator/reports?start_date=${start}&end_date=${end}&machine=${encodeURIComponent(mach)}`, { headers: { 'Authorization': `Bearer ${authToken}` } });
                const data = await res.json();
                if (sortOrder === 'asc') data.details.reverse();
                const div = document.getElementById('opShiftListData'); div.innerHTML = '';
                if (data.details.length === 0) {
                    div.innerHTML = '<p style="text-align:center; color:#7f8c8d;">هیچ کارکردی در این بازه یافت نشد.</p>'; return;
                }
                
                let currentMachine = null;
                data.details.forEach(d => {
                    if (mach !== 'all' && currentMachine !== d.machine) {
                        div.innerHTML += `<h3 style="text-align:right; color:#2c3e50; margin-top:20px; padding-bottom:5px; border-bottom:2px solid #bdc3c7;">🧵 چرخ: ${toPersianDigits(d.machine)}</h3>`;
                        currentMachine = d.machine;
                    }
                    
                    let statusBadge = d.status === 'pending' ? '<span style="color:#e67e22;">(در انتظار تایید)</span>' : (d.status === 'rejected' ? '<span style="color:#e74c3c;">(رد شده)</span>' : '<span style="color:#2ecc71;">(تایید شده)</span>');
                    let editBtn = (d.status === 'pending' || d.status === 'rejected') ? `<button style="background:#f39c12; margin-top:10px; padding:8px; font-size:14px;" onclick="editFromList(${d.id})">✏️ ویرایش</button>` : '';
                    
                    if(d.zero_reason) {
                        div.innerHTML += `<div class="card"><div class="card-header"><strong>${formatDate(d.date)} (${d.day_name}) | ${d.shift_type}</strong> ${statusBadge}</div><div style="color:#e74c3c; font-size:14px; margin-bottom:10px;">⚠️ کارکرد صفر: ${d.zero_reason}</div>${editBtn}</div>`;
                    } else {
                        let prevWorkHtml = d.prev_work !== null ? `<br><span style="color:#7f8c8d; font-size:12px;">کارکرد شیفت مخالف: ${formatNum(d.prev_work)}</span>` : '';
                        div.innerHTML += `
                        <div class="card">
                            <div class="card-header"><strong>${formatDate(d.date)} (${d.day_name}) | ${d.shift_type}</strong> ${statusBadge}</div>
                            <img class="card-img" src="http://185.222.163.15:8000/${d.photo_path || 'static/placeholder.png'}" onclick="showImageZoom('http://185.222.163.15:8000/${d.photo_path || 'static/placeholder.png'}')">
                            <div style="font-size:13px; line-height:1.6; margin-top:10px; margin-bottom:5px;">
                                ${mach === 'all' ? `<strong>چرخ: ${toPersianDigits(d.machine)}</strong><br>` : ''}
                                شمارنده: ${formatNum(d.counter)}<br>طرح: ${toPersianDigits(d.design_code)} | ست: ${toPersianDigits(d.set_number)}<br>تکه‌ها: ${d.parts || 'ثبت نشده'}<br>
                                ${d.is_chador ? `<strong style="font-size:14px; color:#2980b9;">🧵 دوخت چادر: ${toPersianDigits(d.chador_count)} عدد ${d.chador_invoice ? '(فاکتور: '+toPersianDigits(d.chador_invoice).replace(/,/g, ' - ')+')' : ''}</strong>` : 
                                (d.work !== null ? (() => {
                                    let color = "#2ecc71"; let label = "عادی";
                                    if (d.work < 270000) { color = "#e74c3c"; label = "کم"; }
                                    else if (d.work > 300000) { color = "#f39c12"; label = "بالا"; }
                                    return `<strong style="font-size:14px; color:${color};">کارکرد: ${formatNum(d.work)} (${label})</strong>`;
                                })() : '<strong style="font-size:14px; color:#e74c3c;">کارکرد: نامشخص</strong>')}
                                ${d.jig_bonus > 0 ? `<br><span style="color:#27ae60; font-size:12px;">🎁 پاداش ${formatNum(d.jig_bonus)} بابت شروع ست جدید.</span>` : ''}
                                ${d.work === null ? `<br><span style="color:#e74c3c; font-size:12px;">⚠️ اخطار: شیفت ${d.shift_type === 'صبح' ? 'شب' : 'صبح'} ثبت/تایید نشده است.</span>` : ''}
                                ${prevWorkHtml}
                            </div>${editBtn}
                        </div>`;
                    }
                });
            } catch(e) { console.error(e); }
        }

        async function checkExistingShift() {
            loadImmediatePrev();
            
            if (editingShiftId || isEditingDateLoading) return;

            const date = toEnglishDigits(document.getElementById('date').value);
            const machine = document.getElementById('machine').value;
            if (!date || !machine) return;
            try {
                const res = await fetch(`http://185.222.163.15:8000/api/operator/check_shift?date=${date}&machine=${encodeURIComponent(machine)}`, { headers: { 'Authorization': `Bearer ${authToken}` } });
                const data = await res.json();
                const alertBox = document.getElementById('checkShiftAlert');
                const btn = document.getElementById('submitBtn');
                
                if (data.status === 'exists') {
                    alertBox.style.display = 'block';
                    if (data.is_mine) {
                        alertBox.innerHTML = `⚠️ شما برای این چرخ و تاریخ قبلا ثبت کرده‌اید! <br><button id="editExistingBtn" style="background: #c82333; margin-top:10px;">✏️ ویرایش کارکرد قبلی</button>`;
                        document.getElementById('editExistingBtn').onclick = () => loadShiftForEdit(data.shift_id);
                    } else {
                        alertBox.innerHTML = `⚠️ برای این چرخ و تاریخ، اپراتور <strong>${data.owner_name}</strong> قبلا ثبت کرده است!`;
                    }
                    btn.disabled = true; btn.innerText = "این شیفت قبلا ثبت شده است";
                } else { 
                    resetForm(); 
                }
            } catch(e) {}
        }

        function resetForm() {
            document.getElementById('checkShiftAlert').style.display = 'none';
            document.getElementById('formTitle').innerText = "📝 ثبت کارکرد";
            editingShiftId = null;
            document.getElementById('date').disabled = false;
            const btn = document.getElementById('submitBtn');
            btn.disabled = false; btn.innerText = "ارسال به مدیر";
            document.getElementById('photo').required = true;
            document.getElementById('editPhotoPreview').style.display = 'none';
            clearFields();
        }

        function toggleZeroMode() {
            const isZero = document.getElementById('isZeroWork').checked;
            if (isZero) {
                document.getElementById('normalFields').style.display = 'none';
                document.getElementById('zeroFields').style.display = 'block';
                document.getElementById('photo').required = false;
            } else {
                document.getElementById('normalFields').style.display = 'block';
                document.getElementById('zeroFields').style.display = 'none';
                document.getElementById('photo').required = !editingShiftId;
            }
        }

        async function loadShiftForEdit(id) {
            editingShiftId = id;
            isEditingDateLoading = true;
            document.getElementById('date').disabled = true;
            try {
                const res = await fetch(`http://185.222.163.15:8000/api/operator/shift/${id}`, { headers: { 'Authorization': `Bearer ${authToken}` } });
                const data = await res.json();
                if (res.ok) {
                    document.getElementById('formTitle').innerText = "✏️ ویرایش کارکرد";
                    let enDate = toEnglishDigits(data.data.date);
                    document.getElementById('date').value = toPersianDigits(enDate);
                    
                    setTimeout(() => {
                        try {
                            $('#date').persianDatepicker('setDate', enDate);
                            document.getElementById('date').value = toPersianDigits(enDate);
                        } catch(e) { console.error(e); }
                        isEditingDateLoading = false;
                    }, 100);
                    
                    document.getElementById('machine').value = data.data.machine;
                    
                    if(data.data.zero_reason) {
                        document.getElementById('isZeroWork').checked = true;
                        document.getElementById('zeroReason').value = data.data.zero_reason;
                        document.getElementById('zeroNote').value = data.data.zero_note || '';
                        toggleZeroMode();
                    } else {
                        document.getElementById('isZeroWork').checked = false;
                        document.getElementById('requestBonus').checked = (data.data.request_bonus > 0);
                        
                        if (document.getElementById('machine').value.includes('چادر')) {
                            document.getElementById('chadorCheckboxContainer').style.display = 'flex';
                            document.getElementById('isChadorWork').checked = (data.data.is_chador > 0);
                            document.getElementById('chadorCount').value = toPersianDigits(data.data.chador_count || '');
                            
                            let invoices = (data.data.chador_invoice || '').split(',');
                            for (let i = 1; i <= 6; i++) {
                                document.getElementById('chadorInvoice' + i).value = invoices[i-1] ? toPersianDigits(invoices[i-1]) : '';
                            }
                        }
                        toggleChadorMode();
                        toggleZeroMode();
                        document.getElementById('counter').value = toPersianDigits(Number(data.data.counter).toLocaleString('en-US'));
                        document.getElementById('design_code').value = toPersianDigits(data.data.design);
                        document.getElementById('set_number').value = toPersianDigits(data.data.set_number);
                        document.querySelectorAll('#parts-container input').forEach(cb => cb.checked = false);
                        if (data.data.parts) {
                            const savedParts = data.data.parts.split(',').map(s => s.trim());
                            document.querySelectorAll('#parts-container input').forEach(cb => {
                                if (savedParts.includes(cb.value)) cb.checked = true;
                            });
                        }
                    }

                    if(data.data.photo_path) {
                        document.getElementById('editPhotoPreview').src = '/' + data.data.photo_path;
                        document.getElementById('editPhotoPreview').style.display = 'block';
                    } else { document.getElementById('editPhotoPreview').style.display = 'none'; }

                    document.getElementById('checkShiftAlert').style.display = 'none';
                    const btn = document.getElementById('submitBtn');
                    btn.disabled = false; btn.innerText = "ذخیره تغییرات";
                }
            } catch(e) { isEditingDateLoading = false; }
        }

        document.getElementById('shiftForm').addEventListener('submit', async (e) => {
            e.preventDefault();
            const btn = document.getElementById('submitBtn');
            const dateVal = toEnglishDigits(document.getElementById('date').value);
            const machineVal = document.getElementById('machine').value;
            const isZero = document.getElementById('isZeroWork').checked;
            if (!dateVal) { showToast("تاریخ را وارد کنید", 'info'); return; }
            btn.disabled = true; btn.innerText = "در حال بررسی...";

            try {
                if (isZero) {
                    if (editingShiftId) {
                        const fd = new FormData();
                        fd.append("machine", machineVal); fd.append("counter", 0); fd.append("design_code", "000"); fd.append("set_number", 0); fd.append("parts", "");
                        fd.append("zero_reason", document.getElementById('zeroReason').value);
                        fd.append("zero_note", document.getElementById('zeroNote').value);
                        const res = await fetch(`http://185.222.163.15:8000/api/operator/edit_shift/${editingShiftId}`, { method: 'PUT', headers: { 'Authorization': `Bearer ${authToken}` }, body: fd });
                        if (!res.ok) { const d = await res.json().catch(()=>({})); showToast("❌ خطا: " + parseError(d.detail), "error"); }
                        else { showToast("✅ کارکرد صفر ویرایش شد!", 'success'); showSection('operatorDashboard'); }
                    } else {
                        const zeroPayload = { date: dateVal, machine: machineVal, zero_reason: document.getElementById('zeroReason').value, zero_note: document.getElementById('zeroNote').value };
                        const res = await fetch('http://185.222.163.15:8000/api/operator/submit_zero', { method: 'POST', headers: { 'Content-Type': 'application/json', 'Authorization': `Bearer ${authToken}` }, body: JSON.stringify(zeroPayload) });
                        if (!res.ok) { const d = await res.json().catch(()=>({})); showToast("❌ خطا: " + parseError(d.detail), "error"); }
                        else { showToast("✅ کارکرد صفر ثبت شد!", 'success'); showSection('operatorDashboard'); }
                    }
                } else {
                    const photoFile = document.getElementById('photo').files[0];
                    if (!photoFile && !editingShiftId) { showToast("لطفا عکس را انتخاب کنید", 'info'); btn.disabled = false; btn.innerText = "ارسال به مدیر"; return; }

                    const counterRaw = toEnglishDigits(document.getElementById('counter').value).replace(/,/g, '');
                    const setNumberRaw = toEnglishDigits(document.getElementById('set_number').value).replace(/,/g, '');
                    const designCodeRaw = toEnglishDigits(document.getElementById('design_code').value);

                    const isChador = document.getElementById('isChadorWork').checked;
                    const fd = new FormData();
                    fd.append("date", dateVal); fd.append("machine", machineVal); fd.append("counter", counterRaw); 
                    fd.append("design_code", isChador ? "" : designCodeRaw); 
                    fd.append("set_number", isChador ? 0 : setNumberRaw);
                    const checkboxes = document.querySelectorAll('#parts-container input:checked');
                    const partsStr = isChador ? "" : Array.from(checkboxes).map(cb => cb.value).join(",");
                    fd.append("parts", partsStr);
                    fd.append("request_bonus", document.getElementById('requestBonus').checked ? 'true' : 'false');
                    fd.append("is_chador", isChador ? 'true' : 'false');
                    fd.append("chador_count", isChador ? toEnglishDigits(document.getElementById('chadorCount').value) : 0);
                    
                    let invoiceArr = [];
                    if (isChador) {
                        for (let i = 1; i <= 6; i++) {
                            let val = toEnglishDigits(document.getElementById('chadorInvoice' + i).value).trim();
                            if (val) invoiceArr.push(val);
                        }
                        if (invoiceArr.length === 0) {
                            showToast("لطفا حداقل یک شماره فاکتور را وارد کنید.", 'info');
                            btn.disabled = false; btn.innerText = editingShiftId ? "ذخیره تغییرات" : "ارسال به مدیر";
                            return;
                        }
                    }
                    fd.append("chador_invoice", invoiceArr.join(','));
                    const isRepair = document.getElementById('isRepairWork').checked;
                    let repairData = [];
                    if (isRepair) {
                        for(let i=1; i<=5; i++) {
                            let p = toEnglishDigits(document.getElementById('repairPart'+i).value).trim();
                            let inv = toEnglishDigits(document.getElementById('repairInvoice'+i).value).trim();
                            if(p || inv) repairData.push({part: p, invoice: inv});
                        }
                    }
                    fd.append("is_repair", isRepair ? 'true' : 'false');
                    fd.append("repair_data", JSON.stringify(repairData));
                    
                    
if (photoFile) {
                        try {
                            const compressedFile = await compressImage(photoFile);
                            fd.append("photo", compressedFile);
                        } catch (e) {
                            console.error("Compression failed, sending original", e);
                            fd.append("photo", photoFile);
                        }
                    }


                    const pvRes = await fetch('http://185.222.163.15:8000/api/operator/preview_work', { method: 'POST', headers: { 'Authorization': `Bearer ${authToken}` }, body: fd });
                    const pvData = await pvRes.json().catch(()=>({}));
                    
                    if (!pvRes.ok) { 
                        let errMsg = "خطا در بررسی (پاسخ نامعتبر از سرور)";
                        try { if (pvData && pvData.detail) errMsg = pvData.detail; } catch(e) {}
                        alert("❌ خطا: " + parseError(errMsg)); 
                        btn.disabled = false; btn.innerText = editingShiftId ? "ذخیره تغییرات" : "ارسال به مدیر"; 
                        return; 
                    }

                    let work = pvData.work;
                    let workHtml = "";
                    if (work === null) {
                        if (pvData.missing_prev_error) {
                            workHtml = `<span style="color:#e74c3c; font-weight:bold;">نامشخص (شیفت قبلی ثبت نشده است)</span>`;
                        } else if (pvData.pending_warning) {
                            workHtml = `<span style="color:#e74c3c; font-weight:bold;">نامشخص (در انتظار تایید شیفت قبلی)</span>`;
                        } else {
                            workHtml = `<span style="color:#e74c3c; font-weight:bold;">نامشخص (شیفت مخالف ثبت نشده)</span>`;
                        }
                    } else {
                        let color = "#2ecc71"; let label = "عادی";
                        if (work < 270000) { color = "#e74c3c"; label = "کم"; }
                        else if (work > 300000) { color = "#f39c12"; label = "بالا"; }
                        workHtml = `<span style="color:${color}; font-size:20px; font-weight:bold;">${formatNum(work)} (${label})</span>`;
                    }

                    let bonusHtml = document.getElementById('requestBonus').checked ? `<br><span style="color:#856404; background:#fff3cd; padding:5px; border-radius:5px; display:inline-block; margin-top:10px;">🎁 شما درخواست <strong>ست جدید</strong> را ثبت کرده‌اید. (${formatNum(60000)} سوزن پس از تایید مدیر اضافه می‌شود)</span>` : "";
                    let pendingHtml = "";
                    if (pvData.missing_prev_error) {
                        pendingHtml = `<br><span style="color:#e74c3c; background:#f8d7da; padding:5px; border-radius:5px; display:inline-block; margin-top:10px;">⚠️ اخطار: شیفت قبلی شما ثبت نشده است. کارکرد شما نامشخص خواهد بود اما رکورد ثبت می‌شود.</span>`;
                    } else if (pvData.pending_warning) {
                        pendingHtml = `<br><span style="color:#e74c3c; background:#f8d7da; padding:5px; border-radius:5px; display:inline-block; margin-top:10px;">⚠️ اخطار: شیفت قبلی شما در انتظار تایید مدیر است. کارکرد شما نامشخص خواهد بود تا زمانی که تایید شود.</span>`;
                    }
                    let warningHtml = "";
                    if (work !== null && work > 400000) {
                        warningHtml = `<br><div style="color:#e74c3c; background:#f8d7da; padding:10px; border-radius:5px; margin-top:15px; font-weight:bold; border: 1px solid #f5c6cb;">⚠️ هشدار: کارکرد محاسبه شده بسیار غیرعادی است! آیا مطمئن هستید تاریخ انتخاب شده (${formatDate(dateVal)}) و شمارنده درست است؟</div>`;
                    }
                    
                    let detailsHtml = "";
                    if (isChador) {
                        detailsHtml = `
                            <strong>چرخ:</strong> ${toPersianDigits(machineVal)} <br>
                            <strong>تاریخ:</strong> ${formatDate(dateVal)} <br>
                            <strong>شمارنده:</strong> ${formatNum(counterRaw)} <br>
                            <strong>تعداد چادر دوخته شده:</strong> ${toPersianDigits(document.getElementById('chadorCount').value)} <br>
                            <strong>شماره فاکتورها:</strong> ${invoiceArr.map(i => toPersianDigits(i)).join(' - ') || 'ثبت نشده'} <br>
                            <hr style="border:0; border-top:1px solid #eee; margin:15px 0;">
                            <strong style="color:#2980b9; font-size:18px;">✅ ثبت کارکرد چادر (بدون محاسبه سوزن)</strong>
                        `;
                    } else {
                        detailsHtml = `
                            <strong>چرخ:</strong> ${toPersianDigits(machineVal)} <br>
                            <strong>تاریخ:</strong> ${formatDate(dateVal)} <br>
                            <strong>شمارنده:</strong> ${formatNum(counterRaw)} <br>
                            <strong>کد طرح:</strong> ${toPersianDigits(designCodeRaw)} <br>
                            <strong>شماره ست:</strong> ${toPersianDigits(setNumberRaw)} <br>
                            <strong>تکه‌های دوخته شده:</strong> ${partsStr || 'ثبت نشده'} <br>
                            <hr style="border:0; border-top:1px solid #eee; margin:15px 0;">
                            <strong>کارکرد محاسبه شده:</strong> ${workHtml}
                            ${bonusHtml}
                            ${pendingHtml}
                            ${warningHtml}
                        `;
                    }
                    document.getElementById('previewContent').innerHTML = detailsHtml;
                    
                    shiftToSubmit = { fd, url: editingShiftId ? `http://185.222.163.15:8000/api/operator/edit_shift/${editingShiftId}` : '/api/submit_shift', method: editingShiftId ? 'PUT' : 'POST' };
                    document.getElementById('previewModal').style.display = 'flex';
                    btn.disabled = false; btn.innerText = editingShiftId ? "ذخیره تغییرات" : "ارسال به مدیر";
                }
            } catch (err) { showToast("❌ خطای شبکه.", 'error'); btn.disabled = false; btn.innerText = editingShiftId ? "ذخیره تغییرات" : "ارسال به مدیر"; }
        });

        async function confirmSubmitShift() {
            if (!shiftToSubmit) return;
            document.getElementById('previewModal').style.display = 'none';
            const btn = document.getElementById('submitBtn');
            btn.disabled = true; btn.innerText = "در حال ارسال...";

            try {
                const res = await fetch(shiftToSubmit.url, { method: shiftToSubmit.method, headers: { 'Authorization': `Bearer ${authToken}` }, body: shiftToSubmit.fd });
                if (res.ok) { 
                    showToast("✅ با موفقیت ثبت شد! در انتظار تایید مدیر.", 'success'); 
                    editingShiftId = null;
                    isEditingDateLoading = false;
                    document.getElementById('formTitle').innerText = "📝 ثبت کارکرد";
                    document.getElementById('submitBtn').innerText = "ارسال به مدیر";
                    document.getElementById('editPhotoPreview').style.display = 'none';
                    document.getElementById('date').disabled = false;
                    clearFields();
                    fetchAndSetSuggestedDate();
                    return; 
                }
                let errorDetail = "خطا در ثبت";
                try { const d = await res.json(); errorDetail = d.detail; } catch (jsonErr) { errorDetail = "خطای سرور " + res.status; }
                showToast("❌ خطا از سمت سرور: " + parseError(errorDetail), "error"); 
            } catch(e) { 
                let errMsg = e.message || "ارتباط با سرور قطع شد (احتمالا به دلیل ضعف اینترنت یا حجم عکس).";
                showToast("❌ خطای شبکه: " + errMsg, "error"); 
            } finally {
                btn.disabled = false; btn.innerText = editingShiftId ? "ذخیره تغییرات" : "ارسال به مدیر";
            }
        }

        async function checkAdminNotifications() {
            try {
                const res = await fetch('http://185.222.163.15:8000/api/admin/notifications', { headers: { 'Authorization': `Bearer ${authToken}` } });
                const data = await res.json();
                if (data.suspicious_alerts > 0) {
                    document.getElementById('adminAlertBanner').style.display = 'block';
                    document.getElementById('adminAlertCount').innerText = toPersianDigits(data.suspicious_alerts);
                } else { document.getElementById('adminAlertBanner').style.display = 'none'; }
            } catch(e) {}
        }

        async function loadAdminDashboard() {
            checkAdminNotifications();
        }

        function approveShift(id) {
            const cb = document.getElementById(`bonus_${id}`);
            const apply = cb ? cb.checked : false;
            fetch(`http://185.222.163.15:8000/api/admin/approve_shift/${id}?apply_bonus=${apply}`, {method:'POST', headers:{'Authorization':'Bearer ' + authToken}}).then(() => loadPendingShifts());
        }

        async function loadPendingShifts() {
            const div = document.getElementById('pendingList'); 
            if (!div) return;
            div.innerHTML = '<p style="text-align:center;">در حال دریافت اطلاعات...</p>';
            
            try {
                const res = await fetch('/api/admin/pending_shifts', { headers: { 'Authorization': `Bearer ${authToken}` } });
                if (!res.ok) throw new Error("خطای سرور: " + res.status);
                const data = await res.json();
                
                div.innerHTML = '';
                if (!data.shifts || data.shifts.length === 0) {
                    div.innerHTML = '<p style="text-align:center; color:#7f8c8d; padding: 20px;">هیچ کارکردی در انتظار تایید نیست.</p>';
                    return;
                }

                const machSelect = document.getElementById('admFilterMachine');
                const shiftSelect = document.getElementById('admFilterShift');
                
                let machines = new Set();
                data.shifts.forEach(s => machines.add(s.machine));
                let currentMach = machSelect.value;
                let opts = '<option value="all">همه چرخ‌ها</option>';
                machines.forEach(m => opts += `<option value="${m}">${toPersianDigits(m)}</option>`);
                machSelect.innerHTML = opts;
                if (machSelect.querySelector(`option[value="${currentMach}"]`)) machSelect.value = currentMach;

                let filteredShifts = data.shifts.filter(s => {
                    let matchMach = (machSelect.value === 'all' || s.machine === machSelect.value);
                    let matchShift = (shiftSelect.value === 'all' || s.shift === shiftSelect.value);
                    return matchMach && matchShift;
                });

                const sortOrder = document.getElementById('admSortOrder').value;
                const cleanD = (d) => d.toString().replace(/[۰-۹]/g, x => '۰۱۲۳۴۵۶۷۸۹'.indexOf(x)).replace(/\//g, '-');
                filteredShifts.sort((a, b) => {
                    let dateA = cleanD(a.date); let dateB = cleanD(b.date);
                    if (dateA !== dateB) return sortOrder === 'desc' ? dateB.localeCompare(dateA) : dateA.localeCompare(dateB);
                    let shiftA = a.shift === 'شب' ? 2 : 1; let shiftB = b.shift === 'شب' ? 2 : 1;
                    return shiftA - shiftB; // همیشه صبح بالا باشه
                });

                if (filteredShifts.length === 0) {
                    div.innerHTML = '<p style="text-align:center;">هیچ کارکردی با این فیلتر یافت نشد.</p>';
                    return;
                }
                
                filteredShifts.forEach(s => {
                    let content = "", bonusHtml = "";
                    let prevHtml = "";
                    if (s.prev_info) {
                        let prevWorkText = s.prev_info.work !== null ? formatNum(s.prev_info.work) : 'نامشخص';
                        let statusText = s.prev_info.status !== 'approved' ? '<span style="color:#e74c3c; font-weight:bold;">(تایید نشده)</span>' : '';
                        if (s.prev_info.zero_reason) {
                            prevHtml = `<div style="margin-top:10px; padding:10px; background:#fff3cd; border-radius:5px; font-size:12px; color:#856404;"><strong>شیفت قبلی (${s.prev_info.shift_type}):</strong> ${statusText}<br>⚠️ کارکرد صفر: ${s.prev_info.zero_reason}</div>`;
                        } else {
                            prevHtml = `<div style="margin-top:10px; padding:10px; background:#f4f6f7; border-radius:5px; font-size:12px; color:#2c3e50; border:1px solid #bdc3c7;"><strong>شیفت قبلی (${s.prev_info.shift_type}):</strong> ${statusText}<br>شمارنده: ${formatNum(s.prev_info.counter)} | طرح: ${toPersianDigits(s.prev_info.design)} | ست: ${toPersianDigits(s.prev_info.set_num)}<br>تکه‌ها: ${s.prev_info.parts || 'ثبت نشده'}<br>کارکرد محاسبه شده: <strong style="color:#2980b9;">${prevWorkText}</strong></div>`;
                        }
                    }

                    if (s.zero_reason) {
                        content = `<div style="font-size:14px; line-height: 1.6; color:#c0392b;">چرخ: <strong>${toPersianDigits(s.machine)}</strong><br>⚠️ ثبت کارکرد صفر: <strong>${s.zero_reason}</strong><br>توضیحات: ${s.zero_note || 'ندارد'}</div>`;
                    } else {
                        if (s.potential_bonus > 0) {
                            bonusHtml = `<div style="margin-top:10px; background:#fff3cd; padding:10px; border-radius:5px; border:1px solid #ffeeba;"><label style="display:flex; align-items:center; cursor:pointer; margin:0; color:#856404;"><input type="checkbox" id="bonus_${s.id}" checked style="width:20px; height:20px; margin-left:10px; margin-bottom:0;">اعمال پاداش (تایید ست جدید)</label></div>`;
                        }
                        let workHtml = s.is_chador ? `<br>کارکرد: <strong style="color:#2980b9;">🧵 دوخت چادر: ${toPersianDigits(s.chador_count)} عدد</strong>` : 
                            (s.work !== null ? `<br>کارکرد: <strong style="color:#2ecc71;">${formatNum(s.work)}</strong>` : '<br>کارکرد: <strong style="color:#e74c3c;">نامشخص</strong>');
                        let imgHtml = "";
                        if (s.photo) {
                            const photoSrc = s.photo.startsWith('http') ? s.photo : 'http://185.222.163.15:8000/' + s.photo;
                            imgHtml = `<img class="card-img" src="${photoSrc}" onclick="showImageZoom('${photoSrc}')" style="cursor:pointer; max-height:200px; object-fit:contain; width:100%; border-radius:8px; margin-bottom:10px; background:#000;">`;
                        }
                        content = `${imgHtml}<div style="font-size:14px; line-height: 1.6;">چرخ: <strong>${toPersianDigits(s.machine)}</strong> | شمارنده: ${formatNum(s.counter)}<br>طرح: ${toPersianDigits(s.design)} | ست: ${toPersianDigits(s.set_num)}<br>تکه‌ها: <strong>${s.parts || 'ثبت نشده'}</strong>${workHtml}</div>${prevHtml}${bonusHtml}`;
                    }
                    div.innerHTML += `<div class="card"><div class="card-header"><strong>${s.op_name}</strong><span>${formatDate(s.date)} | ${s.shift}</span></div>${content}<div class="card-actions"><button style="background:#2ecc71;" onclick="approveShift(${s.id})">✅ تایید</button><button style="background:#e74c3c;" onclick="fetch('/api/admin/reject_shift/${s.id}',{method:'POST',headers:{'Authorization':'Bearer ' + authToken}}).then(()=>loadPendingShifts())">❌ رد</button></div></div>`;
                });
            } catch(e) {
                if(div) div.innerHTML = `<p style="text-align:center; color:#e74c3c; padding: 20px;">خطا در دریافت لیست: ${e.message}</p>`;
            }
        }

        function showImageZoom(src) {
            document.getElementById('zoomedImage').src = src;
            document.getElementById('imageZoomModal').style.display = 'flex';
        }

        function openModal(d) {
            if(d.zero_reason) {
                document.getElementById('modalPhoto').style.display = 'none';
                document.getElementById('modalDetails').innerHTML = `<strong>تاریخ:</strong> ${formatDate(d.date)} (${d.day_name}) | ${d.shift_type}<br><strong>چرخ:</strong> ${toPersianDigits(d.machine)}<br><strong style="color:red;">⚠️ کارکرد صفر: ${d.zero_reason}</strong><br><strong>توضیحات:</strong> ${d.zero_note || 'ندارد'}`;
            } else {
                document.getElementById('modalPhoto').style.display = 'block';
                document.getElementById('modalPhoto').src = '/' + (d.photo_path || 'static/placeholder.png');
                document.getElementById('modalPhoto').onclick = function() { showImageZoom(this.src); };
                const missingShift = d.shift_type === 'صبح' ? 'شب' : 'صبح';
                const workDisplay = d.work !== null ? formatNum(d.work) : `<span style="color:#e74c3c;">نامشخص (شیفت ${missingShift} ثبت نشده)</span>`;
                const bonusDisplay = d.jig_bonus > 0 ? `<br><strong style="color:#27ae60;">🎁 پاداش شروع ست جدید:</strong> ${formatNum(d.jig_bonus)}` : '';
                document.getElementById('modalDetails').innerHTML = `<strong>تاریخ:</strong> ${formatDate(d.date)} (${d.day_name}) | ${d.shift_type}<br><strong>چرخ:</strong> ${toPersianDigits(d.machine)}<br><strong>کارکرد:</strong> ${workDisplay}${bonusDisplay}<br><strong>شمارنده:</strong> ${formatNum(d.counter)}<br><strong>طرح/ست:</strong> ${toPersianDigits(d.design_code)} / ${toPersianDigits(d.set_number)}<br><strong>تکه‌ها:</strong> ${d.parts || 'ثبت نشده'}`;
            }
            document.getElementById('detailModal').style.display = 'flex';
        }

        function editFromList(id) { showSection('registerSection'); loadShiftForEdit(id); }

        async function loadAdminUsersAndMachines() {
            try {
                const resMach = await fetch('/api/machines', { headers: { 'Authorization': `Bearer ${authToken}` } });
                const dataMach = await resMach.json();
                const manMachineSelect = document.getElementById('manMachine');
                if(manMachineSelect) manMachineSelect.innerHTML = dataMach.machines.map(m => `<option value="${m}">${toPersianDigits(m)}</option>`).join('');

                const resUsers = await fetch('/api/admin/users', { headers: { 'Authorization': `Bearer ${authToken}` } });
                const dataUsers = await resUsers.json();
                
                window.allOperators = dataUsers.users.filter(u => u.role === 'operator');
                
                // صدا زدن با true برای گرفتن تاریخ درست
                triggerManFetch(true); 
            } catch(e) { console.error(e); }
        }

        async function triggerManFetch(forceDateUpdate = false) {
            const shift = document.getElementById('manShift').value;
            const machine = document.getElementById('manMachine').value;
            let date = toEnglishDigits(document.getElementById('manDate').value);
            
            const op = window.allOperators ? window.allOperators.find(u => u.shift_type === shift) : null;
            const opId = op ? op.id : null;
            
            if (!opId || !shift || !machine) return;

            // اگر چرخ یا شیفت عوض شد یا تاریخ خالی بود، تاریخ را از سرور بگیر
            if (forceDateUpdate || !date) {
                try {
                    const resSug = await fetch(`/api/operator/suggest_date?machine=${encodeURIComponent(machine)}&target_operator_id=${opId}&target_shift_type=${shift}`, { headers: { 'Authorization': `Bearer ${authToken}` } });
                    const dataSug = await resSug.json();
                    if (dataSug.date) {
                        date = dataSug.date;
                        document.getElementById('manDate').value = toPersianDigits(date);
                        try { $('#manDate').persianDatepicker('setDate', date); } catch(e){}
                    }
                } catch(e) { console.error("Error fetching suggested date:", e); }
            }

            // بقیه کدها برای آپدیت باکس‌های اطلاعاتی
            try {
                const res = await fetch(`/api/operator/check_shift?date=${date}&machine=${encodeURIComponent(machine)}&shift_type=${shift}&target_operator_id=${opId}`, { headers: { 'Authorization': `Bearer ${authToken}` } });
                const data = await res.json();
                const alertBox = document.getElementById('manCheckShiftAlert');
                const btn = document.getElementById('manSubmitBtn');
                
                if (data.status === 'exists') {
                    alertBox.style.display = 'block';
                    alertBox.innerHTML = `⚠️ برای این چرخ، تاریخ و شیفت قبلا اپراتور <strong>${data.owner_name}</strong> ثبت کرده است!`;
                    btn.disabled = true; btn.innerText = "این شیفت قبلا ثبت شده است";
                } else {
                    alertBox.style.display = 'none';
                    btn.disabled = false; btn.innerText = editingAdminShiftId ? "ذخیره تغییرات" : "ثبت";
                }
            } catch(e) {}

            try {
                const resLast = await fetch(`/api/operator/last_shifts?machine=${encodeURIComponent(machine)}&target_operator_id=${opId}&target_shift_type=${shift}&t=${Date.now()}`, { headers: { 'Authorization': `Bearer ${authToken}` } });
                const dataLast = await resLast.json();
                const divLast = document.getElementById('manLastShiftDisplay');
                let htmlLast = '';
                if (dataLast.same.exists) {
                    const s = dataLast.same.data;
                    let workHtml = s.zero_reason ? `<span style="color:#e74c3c;">⚠️ کارکرد صفر: ${s.zero_reason}</span>` : `طرح: ${toPersianDigits(s.design)} | ست: ${toPersianDigits(s.set_number)} | شمارنده: ${formatNum(s.counter)}`;
                    htmlLast += `<div style="background:#e8f8f5; padding:12px; border-radius:8px; border:1px solid #1abc9c; margin-bottom:10px;">
                        <div style="font-weight:bold; color:#16a085; margin-bottom:5px; font-size:15px;">📌 آخرین شیفت (${s.shift_type}) این اپراتور:</div>
                        <div style="font-size:13px; line-height:1.6; color:#2c3e50;">
                            <strong>تاریخ:</strong> ${formatDate(s.date)} (${s.day_name})<br>
                            <strong>چرخ:</strong> ${toPersianDigits(s.machine)}<br>
                            ${workHtml}
                        </div>
                    </div>`;
                } else {
                    htmlLast += `<div style="background:#e8f8f5; padding:10px; border-radius:8px; border:1px solid #1abc9c; text-align:center; color:#16a085; font-size:14px; margin-bottom:10px;">هنوز شیفتی برای این چرخ ثبت نکرده‌اید.</div>`;
                }
                
                if (dataLast.opposite.exists) {
                    const s = dataLast.opposite.data;
                    let workHtml = s.zero_reason ? `<span style="color:#e74c3c;">⚠️ کارکرد صفر: ${s.zero_reason}</span>` : `طرح: ${toPersianDigits(s.design)} | ست: ${toPersianDigits(s.set_number)} | شمارنده: ${formatNum(s.counter)}`;
                    htmlLast += `<div style="background:#f4f6f7; padding:12px; border-radius:8px; border:1px solid #bdc3c7;">
                        <div style="font-weight:bold; color:#7f8c8d; margin-bottom:5px; font-size:15px;">🔄 آخرین شیفت مخالف (${s.shift_type}) این چرخ:</div>
                        <div style="font-size:13px; line-height:1.6; color:#2c3e50;">
                            <strong>تاریخ:</strong> ${formatDate(s.date)} (${s.day_name})<br>
                            <strong>چرخ:</strong> ${toPersianDigits(s.machine)}<br>
                            <strong>اپراتور:</strong> ${s.op_name}<br>
                            ${workHtml}
                        </div>
                    </div>`;
                } else {
                    htmlLast += `<div style="background:#f4f6f7; padding:10px; border-radius:8px; border:1px solid #bdc3c7; text-align:center; color:#7f8c8d; font-size:14px;">هنوز شیفت مخالفی برای این چرخ ثبت نشده است.</div>`;
                }
                divLast.innerHTML = htmlLast;

                const resPrev = await fetch(`/api/operator/immediate_prev_info?date=${date}&machine=${encodeURIComponent(machine)}&shift_type=${shift}&target_operator_id=${opId}&t=${Date.now()}`, { headers: { 'Authorization': `Bearer ${authToken}` } });
                const dataPrev = await resPrev.json();
                const divPrev = document.getElementById('manImmediatePrevDisplay');
                if (dataPrev.exists) {
                    const s = dataPrev.data;
                    let workHtml = s.zero_reason ? `<span style="color:#e74c3c;">⚠️ کارکرد صفر: ${s.zero_reason}</span>` : `طرح: ${toPersianDigits(s.design)} | ست: ${toPersianDigits(s.set_number)} | شمارنده: ${formatNum(s.counter)}`;
                    if (s.jig_bonus > 0) workHtml += ` | <span style="color:#27ae60; font-weight:bold;">🎁 ست جدید</span>`;
                    
                    divPrev.innerHTML = `
                        <div style="background:#fff8e1; padding:12px; border-radius:8px; border:1px solid #ffe082;">
                            <div style="font-weight:bold; color:#f57f17; margin-bottom:5px; font-size:15px;">📋 شیفت قبلی (${s.shift_type} ${s.day_name}):</div>
                            <div style="font-size:13px; line-height:1.6; color:#2c3e50;">
                                <strong>تاریخ:</strong> ${formatDate(s.date)}<br>
                                <strong>چرخ:</strong> ${toPersianDigits(s.machine)}<br>
                                ${workHtml}
                            </div>
                        </div>`;
                } else {
                    let missingText = "شیفت قبلی ثبت نشده است.";
                    if (dataPrev.expected_date && dataPrev.expected_shift) {
                        missingText = `شیفت ${dataPrev.expected_shift} تاریخ ${formatDate(dataPrev.expected_date)} ثبت نشده است.`;
                    }
                    divPrev.innerHTML = `
                        <div style="background:#fdf2f2; padding:12px; border-radius:8px; border:1px solid #f5c6cb;">
                            <div style="font-weight:bold; color:#c0392b; font-size:14px; text-align:center;">⚠️ ${missingText}</div>
                        </div>`;
                }
            } catch(e) { console.error(e); }
        }

        function handleManMachineChange(forceUpdate = false) {
            const mach = document.getElementById('manMachine').value;
            if (mach && mach.includes('چادر')) {
                document.getElementById('manChadorCheckboxContainer').style.display = 'flex';
            } else {
                document.getElementById('manChadorCheckboxContainer').style.display = 'none';
                document.getElementById('manIsChadorWork').checked = false;
                toggleManChadorMode();
            }
            triggerManFetch(forceUpdate);
        }

        function toggleManChadorMode() {
            const isChador = document.getElementById('manIsChadorWork').checked;
            if (isChador) {
                document.getElementById('manDesignWrapper').style.display = 'none';
                document.getElementById('manSetNumberWrapper').style.display = 'none';
                document.getElementById('manPartsWrapper').style.display = 'none';
                document.getElementById('manBonusContainer').style.display = 'none';
                document.getElementById('manChadorFields').style.display = 'block';
                document.getElementById('manRequestBonus').checked = false;
            } else {
                document.getElementById('manDesignWrapper').style.display = 'block';
                document.getElementById('manSetNumberWrapper').style.display = 'block';
                document.getElementById('manPartsWrapper').style.display = 'block';
                document.getElementById('manBonusContainer').style.display = 'flex';
                document.getElementById('manChadorFields').style.display = 'none';
            }
        }

        function toggleManZeroMode() {
            const isZero = document.getElementById('manIsZeroWork').checked;
            if (isZero) {
                document.getElementById('manNormalFields').style.display = 'none';
                document.getElementById('manZeroFields').style.display = 'block';
            } else {
                document.getElementById('manNormalFields').style.display = 'block';
                document.getElementById('manZeroFields').style.display = 'none';
            }
        }

        function setManTodayDate() {
            fetch('http://185.222.163.15:8000/api/today').then(r => r.json()).then(d => {
                document.getElementById('manDate').value = toPersianDigits(d.date);
                $('#manDate').persianDatepicker('setDate', d.date);
                triggerManFetch();
            });
        }

        document.getElementById('manualForm').addEventListener('submit', async (e) => {
            e.preventDefault();
            const shift = document.getElementById('manShift').value;
            let opId;
            
            if (editingAdminShiftId && window.currentEditingOpId) {
                opId = window.currentEditingOpId;
            } else {
                const op = window.allOperators ? window.allOperators.find(u => u.shift_type === shift) : null;
                if (!op) { showToast("اپراتوری برای این شیفت یافت نشد.", 'info'); return; }
                opId = op.id;
            }
            
            const dateVal = toEnglishDigits(document.getElementById('manDate').value);
            const machine = document.getElementById('manMachine').value;
            const isZero = document.getElementById('manIsZeroWork').checked;
            
            const isChador = document.getElementById('manIsChadorWork').checked;
            const counter = isZero ? 0 : toEnglishDigits(document.getElementById('manCounter').value).replace(/,/g, '');
            const design = (isChador || isZero) ? "" : toEnglishDigits(document.getElementById('manDesign').value);
            const setNum = (isChador || isZero) ? 0 : toEnglishDigits(document.getElementById('manSetNum').value);
            const parts = (isChador || isZero) ? "" : Array.from(document.querySelectorAll('#manPartsContainer input:checked')).map(cb => cb.value).join(",");
            const chadorCount = isChador ? toEnglishDigits(document.getElementById('manChadorCount').value) : 0;
            
            let invoiceArr = [];
            if (isChador) {
                for (let i=1; i<=6; i++) {
                    let val = toEnglishDigits(document.getElementById('manChadorInv'+i).value).trim();
                    if (val) invoiceArr.push(val);
                }
                if (invoiceArr.length === 0) { showToast("لطفا حداقل یک شماره فاکتور را وارد کنید.", 'info'); return; }
            }
            const chadorInvoices = invoiceArr.join(',');
            const zeroReason = isZero ? document.getElementById('manZeroReason').value : null;
            const zeroNote = isZero ? document.getElementById('manZeroNote').value : null;

            const fd = new FormData();
            fd.append("operator_id", opId);
            fd.append("date", dateVal);
            fd.append("shift_type", shift);
            fd.append("machine", machine);
            fd.append("counter", counter);
            fd.append("design_code", design);
            fd.append("set_number", setNum);
            fd.append("parts", parts);
            fd.append("is_chador", isChador ? 'true' : 'false');
            fd.append("chador_count", chadorCount);
            fd.append("chador_invoice", chadorInvoices);
            fd.append("zero_reason", zeroReason || "");
            fd.append("zero_note", zeroNote || "");
            fd.append("request_bonus", document.getElementById('manRequestBonus').checked ? 'true' : 'false');
            const isRepair = document.getElementById('manIsRepairWork').checked;
            let repairData = [];
            if (isRepair) {
                for(let i=1; i<=5; i++) {
                    let p = toEnglishDigits(document.getElementById('manRepairPart'+i).value).trim();
                    let inv = toEnglishDigits(document.getElementById('manRepairInvoice'+i).value).trim();
                    if(p || inv) repairData.push({part: p, invoice: inv});
                }
            }
            fd.append("is_repair", isRepair ? 'true' : 'false');
            fd.append("repair_data", JSON.stringify(repairData));
            fd.append("is_chador", document.getElementById('manIsChadorWork').checked ? 'true' : 'false');
            fd.append("chador_count", document.getElementById('manIsChadorWork').checked ? toEnglishDigits(document.getElementById('manChadorCount').value) : 0);
            fd.append("chador_invoice", document.getElementById('manIsChadorWork').checked ? toEnglishDigits(document.getElementById('manChadorInvoice').value) : "");
            
            fd.append("is_chador", document.getElementById('manIsChadorWork').checked ? 'true' : 'false');
            fd.append("chador_count", document.getElementById('manIsChadorWork').checked ? toEnglishDigits(document.getElementById('manChadorCount').value) : 0);
            fd.append("chador_invoice", document.getElementById('manIsChadorWork').checked ? toEnglishDigits(document.getElementById('manChadorInvoice').value) : "");
            
            fd.append("is_chador", document.getElementById('manIsChadorWork').checked ? 'true' : 'false');
            fd.append("chador_count", document.getElementById('manIsChadorWork').checked ? toEnglishDigits(document.getElementById('manChadorCount').value) : 0);
            fd.append("chador_invoice", document.getElementById('manIsChadorWork').checked ? toEnglishDigits(document.getElementById('manChadorInvoice').value) : "");
            
            fd.append("is_chador", document.getElementById('manIsChadorWork').checked ? 'true' : 'false');
            fd.append("chador_count", document.getElementById('manIsChadorWork').checked ? toEnglishDigits(document.getElementById('manChadorCount').value) : 0);
            fd.append("chador_invoice", document.getElementById('manIsChadorWork').checked ? toEnglishDigits(document.getElementById('manChadorInvoice').value) : "");
            
            fd.append("is_chador", document.getElementById('manIsChadorWork').checked ? 'true' : 'false');
            fd.append("chador_count", document.getElementById('manIsChadorWork').checked ? toEnglishDigits(document.getElementById('manChadorCount').value) : 0);
            fd.append("chador_invoice", document.getElementById('manIsChadorWork').checked ? toEnglishDigits(document.getElementById('manChadorInvoice').value) : "");
            
            
            const photoFile = document.getElementById('manPhoto').files[0];
            
if (photoFile) {
                        try {
                            const compressedFile = await compressImage(photoFile);
                            fd.append("photo", compressedFile);
                        } catch (e) {
                            console.error("Compression failed, sending original", e);
                            fd.append("photo", photoFile);
                        }
                    }

            
            const url = editingAdminShiftId ? `http://185.222.163.15:8000/api/admin/edit_shift/${editingAdminShiftId}` : '/api/admin/manual_shift';
            const method = editingAdminShiftId ? 'PUT' : 'POST';
            
            try {
                const res = await fetch(url, { method, headers: { 'Authorization': `Bearer ${authToken}` }, body: fd });
                if(res.ok) { showToast("✅ ثبت شد", 'success'); editingAdminShiftId = null; window.currentEditingOpId = null; window.currentEditingOpName = null; showSection('adminScreen'); }
                else { const d = await res.json(); showToast("❌ خطا: " + parseError(d.detail), "error"); }
            } catch(e) { showToast("❌ خطای شبکه.", 'error'); }
        });

        function toggleCreateShift() { document.getElementById('createShiftDiv').style.display = document.getElementById('newRole').value === 'operator' ? 'block' : 'none'; }
        
        async function loadUsers() {
            try {
                const res = await fetch('http://185.222.163.15:8000/api/admin/users', { headers: { 'Authorization': `Bearer ${authToken}` } });
                const data = await res.json();
                const div = document.getElementById('usersList'); div.innerHTML = '';
                data.users.forEach(u => {
                    div.innerHTML += `<div class="machine-row"><div><strong>${u.name}</strong><br>${toPersianDigits(u.phone)} | ${u.role} ${u.shift_type ? '| '+u.shift_type : ''}</div><button style="background:#f39c12; width:60px;" onclick="editUser(${u.id},'${u.name}','${u.shift_type}','${u.role}')">ویرایش</button></div>`;
                });
            } catch(e) {}
        }

        function editUser(id, name, shift, role) {
            const newName = prompt("نام جدید را وارد کنید:", name);
            if (newName) {
                const newShift = role === 'operator' ? prompt("شیفت جدید (صبح یا شب):", shift) : null;
                if (role !== 'operator' || (newShift === 'صبح' || newShift === 'شب')) {
                    fetch(`http://185.222.163.15:8000/api/admin/users/${id}`, {method:'PUT', headers:{'Content-Type':'application/json', 'Authorization':'Bearer ' + authToken}, body: JSON.stringify({name: newName, shift_type: newShift})}).then(()=>loadUsers());
                }
            }
        }

        async function createUser() {
            const body = {
                name: document.getElementById('newName').value,
                phone_number: toEnglishDigits(document.getElementById('newPhone').value),
                password: toEnglishDigits(document.getElementById('newPassword').value),
                role: document.getElementById('newRole').value,
                shift_type: document.getElementById('createShiftDiv').style.display !== 'none' ? document.getElementById('newShift').value : null
            };
            try {
                const res = await fetch('http://185.222.163.15:8000/api/admin/create_user', {method:'POST', headers:{'Content-Type':'application/json', 'Authorization':'Bearer ' + authToken}, body: JSON.stringify(body)});
                if(res.ok) loadUsers(); else showToast("خطا در ساخت", 'error');
            } catch(e) {}
        }

        function backFromWeekly() {
            if (userRole === 'admin') showSection('adminScreen');
            else showSection('operatorDashboard');
        }

        function initWeeklyReport() {
            let today = new persianDate();
            let currentYear = today.year();
            let currentMonth = today.month();
            
            const yearSelect = document.getElementById('reportYear');
            let yearsHtml = '';
            for (let y = currentYear - 1; y <= currentYear + 1; y++) {
                yearsHtml += `<option value="${y}" ${y === currentYear ? 'selected' : ''}>${toPersianDigits(y)}</option>`;
            }
            yearSelect.innerHTML = yearsHtml;
            document.getElementById('reportMonth').value = currentMonth;
            
            updateWeekDropdown();
        }

        async function updateWeekDropdown() {
            const year = document.getElementById('reportYear').value;
            const month = document.getElementById('reportMonth').value;
            const weekSelect = document.getElementById('reportWeek');
            
            weekSelect.innerHTML = '<option value="">در حال دریافت...</option>';
            try {
                const res = await fetch(`http://185.222.163.15:8000/api/get_weeks?year=${year}&month=${month}`, { headers: { 'Authorization': `Bearer ${authToken}` } });
                const data = await res.json();
                
                weekSelect.innerHTML = '';
                if (data.weeks && data.weeks.length > 0) {
                    data.weeks.forEach(w => {
                        weekSelect.innerHTML += `<option value="${w.value}">${w.label}</option>`;
                    });
                    loadWeeklyReport();
                } else {
                    weekSelect.innerHTML = '<option value="">هفته‌ای یافت نشد</option>';
                    document.getElementById('weeklyReportContent').innerHTML = '<p style="text-align:center;">هفته‌ای یافت نشد.</p>';
                }
            } catch(e) { 
                console.error(e);
                weekSelect.innerHTML = '<option value="">خطا</option>';
            }
        }

        async function loadWeeklyReport() {
            const year = document.getElementById('reportYear').value;
            const month = document.getElementById('reportMonth').value;
            const week = document.getElementById('reportWeek').value;
            
            if (!week) return;
            
            const div = document.getElementById('weeklyReportContent');
            div.innerHTML = '<p style="text-align:center;">در حال دریافت اطلاعات...</p>';
            
            try {
                const res = await fetch(`/api/reports/weekly?year=${year}&month=${month}&week_num=${week}&t=${Date.now()}`, { headers: { 'Authorization': `Bearer ${authToken}` } });
                if (!res.ok) throw new Error("HTTP " + res.status);
                const data = await res.json();
                
                if (data.status === 'empty') {
                    div.innerHTML = `<div style="text-align:center; padding:20px;"><h3>${data.week_title || ''}</h3><p>هیچ کارکردی در این هفته ثبت نشده است.</p></div>`;
                    return;
                }
                
                let html = `<h3 style="text-align:center; color:#2980b9; margin-bottom:20px;">${data.week_title}</h3>`;
                html += `<p style="text-align:center; font-size:13px; color:#7f8c8d; margin-bottom:20px;">(${formatDate(data.start_date)} تا ${formatDate(data.end_date)})</p>`;
                
                const days = 6;
                const price = data.price || 0;
                const chadorPrice = data.chador_price || 0;
                
                let totalClothesWork = 0; let totalChadorCount = 0;

                const sortedWeeklyOps = Object.entries(data.operator_shifts).sort((a, b) => {
                    if (a[0].includes('صبح') && !b[0].includes('صبح')) return -1;
                    if (!a[0].includes('صبح') && b[0].includes('صبح')) return 1;
                    return 0;
                });

                for (const [op_key, machines] of sortedWeeklyOps) {
                    let opAvg = data.operator_averages && data.operator_averages[op_key] ? data.operator_averages[op_key] : 0;
                    const isOpposite = userShift && !op_key.includes(userShift);
                    const canSee = userRole === 'admin' || (data.show_salary && (!isOpposite || data.show_opposite_salary));
                    
                    html += `<div style="background:#f9f9f9; padding:15px; border-radius:8px; margin-bottom:15px; border:1px solid #ddd;">`;
                    html += `<h4 style="margin-top:0; color:#2c3e50; border-bottom:2px solid #bdc3c7; padding-bottom:5px;">👤 ${op_key} <span style="font-size:12px; color:#7f8c8d; font-weight:normal;">(میانگین روزانه: ${formatNum(opAvg)} سوزن)</span></h4>`;
                    
                    let isMorning = op_key.includes('صبح');
                    let currentMinDaily = isMorning ? data.min_daily_morning : data.min_daily_night;
                    let currentMinWeekly = isMorning ? data.min_weekly_morning : data.min_weekly_night;
                    let minDailyStr = currentMinDaily ? formatNum(currentMinDaily) : 'نامشخص';
                    let minWeeklyStr = currentMinWeekly ? formatNum(currentMinWeekly) : 'نامشخص';
                    html += `<div style="font-size:12px; color:#d35400; margin-bottom:10px; background:#fff3cd; padding:8px; border-radius:5px; display:flex; gap:15px; justify-content:center;">
                        <span>⚠️ حداقل روزانه: <strong>${minDailyStr}</strong></span>
                        <span>⚠️ حداقل هفتگی: <strong>${minWeeklyStr}</strong></span>
                    </div>`;

                    // Render Normal Machines as Boxes
                    for (const [mach, work] of Object.entries(machines)) {
                        if (mach.includes('چادر')) continue; 
                        let machAvg = (data.op_machine_averages && data.op_machine_averages[op_key] && data.op_machine_averages[op_key][mach]) ? data.op_machine_averages[op_key][mach] : 0;
                        let machSal = canSee ? Math.round(work * price) : 0;

                        html += `<div style="background:#e3f2fd; padding:12px; border-radius:8px; margin-top:15px; border:1px solid #90caf9;">
                            <h5 style="margin:0 0 10px 0; color:#1565c0; font-size:15px; text-align:center; border-bottom:1px solid #bbdefb; padding-bottom:5px;">⚙️ ${toPersianDigits(mach)}</h5>
                            <div style="display:flex; justify-content:space-between; margin-bottom:5px; font-size:13px; color:#0d47a1;"><span>کارکرد</span><span>${formatNum(work)} سوزن</span></div>
                            ${canSee ? `<div style="display:flex; justify-content:space-between; margin-bottom:5px; font-size:13px; color:#27ae60;"><span>حقوق</span><span>${formatNum(machSal)} تومان</span></div>` : ''}
                            <div style="display:flex; justify-content:space-between; margin-bottom:0; font-size:12px; color:#7f8c8d;"><span>میانگین روزانه</span><span>${formatNum(machAvg)}</span></div>
                        </div>`;
                    }

                    // Render Chador Box
                    const chadorMach = Object.keys(machines).find(m => m.includes('چادر'));
                    if (chadorMach) {
                        let clothesWork = machines[chadorMach] || 0;
                        let chadorCount = data.chador_counts[op_key] || 0;
                        totalClothesWork += clothesWork;
                        totalChadorCount += chadorCount;

                        let clothesSal = Math.round(clothesWork * price);
                        let chadorSal = data.chador_salaries[op_key] || 0;
                        let totalChadorSal = clothesSal + chadorSal;
                        let clothesAvg = Math.round(clothesWork / days);
                        let chadorAvg = Math.round(chadorCount / days);

                        html += `<div style="background:#f3e5f5; padding:12px; border-radius:8px; margin-top:15px; border:1px solid #ce93d8;">
                            <h5 style="margin:0 0 10px 0; color:#8e44ad; font-size:15px; text-align:center; border-bottom:1px solid #e1bee7; padding-bottom:5px;">🧵 ${toPersianDigits(chadorMach)}</h5>
                            <div style="display:flex; justify-content:space-between; margin-bottom:5px; font-size:13px;"><span>لباس</span><span>${formatNum(clothesWork)} سوزن</span></div>
                            ${canSee ? `<div style="display:flex; justify-content:space-between; margin-bottom:5px; font-size:13px; color:#27ae60;"><span>حقوق لباس</span><span>${formatNum(clothesSal)} تومان</span></div>` : ''}
                            <div style="display:flex; justify-content:space-between; margin-bottom:10px; font-size:12px; color:#7f8c8d;"><span>میانگین کارکرد روزانه</span><span>${formatNum(clothesAvg)}</span></div>
                            
                            <div style="display:flex; justify-content:space-between; margin-bottom:5px; font-size:13px;"><span>چادر</span><span>${toPersianDigits(chadorCount)} عدد</span></div>
                            ${canSee ? `<div style="display:flex; justify-content:space-between; margin-bottom:5px; font-size:13px; color:#8e44ad;"><span>حقوق چادر</span><span>${formatNum(chadorSal)} تومان</span></div>` : ''}
                            <div style="display:flex; justify-content:space-between; margin-bottom:10px; font-size:12px; color:#7f8c8d;"><span>میانگین دوخت چادر روزانه</span><span>${toPersianDigits(chadorAvg)} عدد</span></div>
                            
                            ${canSee ? `<div style="display:flex; justify-content:space-between; margin-top:10px; padding-top:10px; border-top:1px dashed #ce93d8; font-weight:bold; font-size:13px; color:#e67e22;"><span>مجموع حقوق چادری</span><span>${formatNum(totalChadorSal)} تومان</span></div>` : ''}
                        </div>`;
                    }

                    // Total Salary of Shift (Includes Chador)
                    if (canSee && data.op_salaries && data.op_salaries[op_key]) {
                        html += `<div style="background:#e8f8f5; padding:10px; border-radius:5px; text-align:center; font-weight:bold; color:#16a085; margin-top:15px; border:1px solid #a3e4d7;">💰 مجموع حقوق این شیفت: ${formatNum(data.op_salaries[op_key])} تومان</div>`;
                    }
                    html += `</div>`;
                }
                
                // Total Section (Admin Only)
                if (userRole === 'admin') {
                    html += `<div style="background:#fdf2f2; padding:15px; border-radius:8px; border:1px solid #f5c6cb; margin-top:25px;">`;
                    html += `<h4 style="margin-top:0; color:#c0392b; border-bottom:2px solid #f5c6cb; padding-bottom:5px;">📊 جمع کل سوزن دو شیفت</h4>`;
                    html += `<div style="display:flex; justify-content:space-between; margin-bottom:15px; font-weight:bold; font-size:16px;"><span>جمع کل کارکرد:</span><span>${formatNum(data.total_all)} سوزن</span></div>`;
                    
                    // Render Grand Total Boxes for Normal Machines
                    for (const [mach, dataObj] of Object.entries(data.machine_totals)) {
                        if (mach.includes('چادر')) continue;
                        let machSal = Math.round(dataObj.total * price);
                        html += `<div style="background:#e3f2fd; padding:12px; border-radius:8px; margin-bottom:15px; border:1px solid #90caf9;">
                            <h5 style="margin:0 0 10px 0; color:#1565c0; font-size:15px; text-align:center; border-bottom:1px solid #bbdefb; padding-bottom:5px;">⚙️ ${toPersianDigits(mach)}</h5>
                            <div style="display:flex; justify-content:space-between; margin-bottom:5px; font-size:13px; color:#0d47a1;"><span>کارکرد کل</span><span>${formatNum(dataObj.total)} سوزن</span></div>
                            <div style="display:flex; justify-content:space-between; margin-bottom:5px; font-size:13px; color:#27ae60;"><span>مجموع حقوق</span><span>${formatNum(machSal)} تومان</span></div>
                            <div style="display:flex; justify-content:space-between; margin-bottom:0; font-size:12px; color:#7f8c8d;"><span>میانگین روزانه</span><span>${formatNum(dataObj.avg)}</span></div>
                        </div>`;
                    }

                    // Render Grand Total Box for Chador
                    if (totalChadorCount > 0 || data.machine_totals['چادری'] || Object.keys(data.machine_totals).some(m=>m.includes('چادر'))) {
                        let chadorMachName = Object.keys(data.machine_totals).find(m=>m.includes('چادر')) || 'چادری';
                        let grandClothesWork = totalClothesWork;
                        let grandChadorCount = totalChadorCount;
                        let grandClothesSal = Math.round(grandClothesWork * price);
                        let grandChadorSal = Object.values(data.chador_salaries).reduce((a, b) => a + b, 0);
                        let grandTotalSal = grandClothesSal + grandChadorSal;
                        let grandClothesAvg = Math.round(grandClothesWork / days);
                        let grandChadorAvg = Math.round(grandChadorCount / days);

                        html += `<div style="background:#f3e5f5; padding:12px; border-radius:8px; margin-bottom:15px; border:1px solid #ce93d8;">
                            <h5 style="margin:0 0 10px 0; color:#8e44ad; font-size:15px; text-align:center; border-bottom:1px solid #e1bee7; padding-bottom:5px;">🧵 ${toPersianDigits(chadorMachName)} (کل دو شیفت)</h5>
                            <div style="display:flex; justify-content:space-between; margin-bottom:5px; font-size:13px;"><span>لباس کل</span><span>${formatNum(grandClothesWork)} سوزن</span></div>
                            <div style="display:flex; justify-content:space-between; margin-bottom:5px; font-size:13px; color:#27ae60;"><span>حقوق لباس</span><span>${formatNum(grandClothesSal)} تومان</span></div>
                            <div style="display:flex; justify-content:space-between; margin-bottom:10px; font-size:12px; color:#7f8c8d;"><span>میانگین کارکرد روزانه</span><span>${formatNum(grandClothesAvg)}</span></div>
                            
                            <div style="display:flex; justify-content:space-between; margin-bottom:5px; font-size:13px;"><span>چادر کل</span><span>${toPersianDigits(grandChadorCount)} عدد</span></div>
                            <div style="display:flex; justify-content:space-between; margin-bottom:5px; font-size:13px; color:#8e44ad;"><span>حقوق چادر</span><span>${formatNum(grandChadorSal)} تومان</span></div>
                            <div style="display:flex; justify-content:space-between; margin-bottom:10px; font-size:12px; color:#7f8c8d;"><span>میانگین دوخت چادر روزانه</span><span>${toPersianDigits(grandChadorAvg)} عدد</span></div>
                            
                            <div style="display:flex; justify-content:space-between; margin-top:10px; padding-top:10px; border-top:1px dashed #ce93d8; font-weight:bold; font-size:13px; color:#e67e22;">
                                <span>مجموع حقوق چادری</span><span>${formatNum(grandTotalSal)} تومان</span>
                            </div>
                        </div>`;
                    }
                    
                    if (data.total_salary && data.show_salary) {
                        html += `<div style="display:flex; justify-content:space-between; margin-bottom:10px; font-weight:bold; font-size:16px; color:#27ae60; border-top:2px solid #f5c6cb; padding-top:10px;"><span>💰 مجموع حقوق کل:</span><span>${formatNum(data.total_salary)} تومان</span></div>`;
                    }
                    
                    // Weekly Min Limits
                    html += `<div style="display:flex; justify-content:space-between; margin-bottom:5px; font-weight:bold; font-size:12px; color:#d35400; border-top:1px dashed #ccc; padding-top:10px;"><span>حداقل روزانه (دو شیفت):</span><span>${formatNum((data.min_daily || 300000) * 2)}</span></div>`;
                    html += `<div style="display:flex; justify-content:space-between; margin-bottom:10px; font-weight:bold; font-size:12px; color:#d35400;"><span>حداقل هفتگی (دو شیفت):</span><span>${formatNum((data.min_weekly || 1800000) * 2)}</span></div>`;
                    
                    html += `</div>`;
                }
                
                div.innerHTML = html;
            } catch(e) {
                div.innerHTML = `<p style="text-align:center; color:red;">خطا در دریافت گزارش: ${e.message || e}</p>`;
            }
        }

function backFromMonthly() {
            if (userRole === 'admin') showSection('adminScreen');
            else showSection('operatorDashboard');
        }

        function initMonthlyReport() {
            let today = new persianDate();
            let currentYear = today.year();
            let currentMonth = today.month();
            
            const yearSelect = document.getElementById('monthlyYear');
            let yearsHtml = '';
            for (let y = currentYear - 1; y <= currentYear + 1; y++) {
                yearsHtml += `<option value="${y}" ${y === currentYear ? 'selected' : ''}>${toPersianDigits(y)}</option>`;
            }
            yearSelect.innerHTML = yearsHtml;
            document.getElementById('monthlyMonth').value = currentMonth;
            
            loadMonthlyReport();
        }

        async function loadMonthlyReport() {
            const year = document.getElementById('monthlyYear').value;
            const month = document.getElementById('monthlyMonth').value;
            const div = document.getElementById('monthlyReportContent');
            div.innerHTML = '<p style="text-align:center;">در حال دریافت اطلاعات...</p>';
            
            try {
                const res = await fetch(`/api/reports/monthly?year=${year}&month=${month}&t=${Date.now()}`, { headers: { 'Authorization': `Bearer ${authToken}` } });
                if (!res.ok) throw new Error("HTTP " + res.status);
                const data = await res.json();
                
                if (data.status === 'empty') {
                    div.innerHTML = `<div style="text-align:center; padding:20px;"><h3>${data.month_title}</h3><p>هیچ کارکردی در این ماه ثبت نشده است.</p></div>`;
                    return;
                }
                
                let html = `<h3 style="text-align:center; color:#2980b9; margin-bottom:20px;">${data.month_title}</h3>`;
                
                const days = 26;
                const price = data.price || 0;
                const chadorPrice = data.chador_price || 0;
                
                let totalClothesWork = 0; let totalChadorCount = 0;

                const sortedOps = Object.entries(data.operator_shifts).sort((a, b) => {
                    if (a[0].includes('صبح') && !b[0].includes('صبح')) return -1;
                    if (!a[0].includes('صبح') && b[0].includes('صبح')) return 1;
                    return 0;
                });

                for (const [op_key, machines] of sortedOps) {
                    let opAvg = data.operator_averages && data.operator_averages[op_key] ? data.operator_averages[op_key] : 0;
                    const isOpposite = userShift && !op_key.includes(userShift);
                    const canSee = userRole === 'admin' || (data.show_salary && (!isOpposite || data.show_opposite_salary));
                    
                    html += `<div style="background:#f9f9f9; padding:15px; border-radius:8px; margin-bottom:15px; border:1px solid #ddd;">`;
                    html += `<h4 style="margin-top:0; color:#2c3e50; border-bottom:2px solid #bdc3c7; padding-bottom:5px;">👤 ${op_key} <span style="font-size:12px; color:#7f8c8d; font-weight:normal;">(میانگین روزانه: ${formatNum(opAvg)} سوزن)</span></h4>`;
                    
                    let isMorning = op_key.includes('صبح');
                    let currentMinDaily = isMorning ? data.min_daily_morning : data.min_daily_night;
                    let currentMinMonthly = isMorning ? data.min_monthly_morning : data.min_monthly_night;
                    let minDailyStr = currentMinDaily ? formatNum(currentMinDaily) : 'نامشخص';
                    let minMonthlyStr = currentMinMonthly ? formatNum(currentMinMonthly) : 'نامشخص';
                    html += `<div style="font-size:12px; color:#d35400; margin-bottom:10px; background:#fff3cd; padding:8px; border-radius:5px; display:flex; gap:15px; justify-content:center;">
                        <span>⚠️ حداقل روزانه: <strong>${minDailyStr}</strong></span>
                        <span>⚠️ حداقل ماهانه: <strong>${minMonthlyStr}</strong></span>
                    </div>`;

                    let shiftTotalSalary = 0; // برای محاسبه مجموع کل این شیفت

                    // Render Normal Machines as Boxes
                    for (const [mach, work] of Object.entries(machines)) {
                        if (mach.includes('چادر')) continue;
                        let machAvg = (data.op_machine_averages && data.op_machine_averages[op_key] && data.op_machine_averages[op_key][mach]) ? data.op_machine_averages[op_key][mach] : 0;
                        let machSal = canSee ? Math.round(work * price) : 0;
                        
                        // اضافه کردن پاداش/جریمه به حقوق چرخ
                        let machReward = 0, machPenalty = 0;
                        if (canSee && data.machine_financials && data.machine_financials[op_key] && data.machine_financials[op_key][mach]) {
                            machReward = data.machine_financials[op_key][mach].reward || 0;
                            machPenalty = data.machine_financials[op_key][mach].penalty || 0;
                        }
                        let finalMachSal = machSal + machReward - machPenalty;
                        shiftTotalSalary += finalMachSal;

                        html += `<div style="background:#e3f2fd; padding:12px; border-radius:8px; margin-top:15px; border:1px solid #90caf9;">
                            <h5 style="margin:0 0 10px 0; color:#1565c0; font-size:15px; text-align:center; border-bottom:1px solid #bbdefb; padding-bottom:5px;">⚙️ ${toPersianDigits(mach)}</h5>
                            <div style="display:flex; justify-content:space-between; margin-bottom:5px; font-size:13px; color:#0d47a1;"><span>کارکرد</span><span>${formatNum(work)} سوزن</span></div>
                            ${canSee ? `
                                <div style="display:flex; justify-content:space-between; margin-bottom:5px; font-size:13px; color:#27ae60;"><span>حقوق پایه</span><span>${formatNum(machSal)} تومان</span></div>
                                ${machReward > 0 ? `<div style="display:flex; justify-content:space-between; margin-bottom:5px; font-size:12px; color:#2ecc71;"><span>🎁 پاداش</span><span>${formatNum(machReward)} تومان</span></div>` : ''}
                                ${machPenalty > 0 ? `<div style="display:flex; justify-content:space-between; margin-bottom:5px; font-size:12px; color:#e74c3c;"><span>⚠️ جریمه</span><span>${formatNum(machPenalty)} تومان</span></div>` : ''}
                                <div style="display:flex; justify-content:space-between; margin-bottom:5px; font-size:14px; font-weight:bold; color:#27ae60; border-top:1px dashed #90caf9; padding-top:5px;"><span>حقوق نهایی</span><span>${formatNum(finalMachSal)} تومان</span></div>
                            ` : ''}
                            <div style="display:flex; justify-content:space-between; margin-bottom:0; font-size:12px; color:#7f8c8d;"><span>میانگین روزانه</span><span>${formatNum(machAvg)}</span></div>
                        </div>`;
                    }

                    // Render Chador Box
                    const chadorMach = Object.keys(machines).find(m => m.includes('چادر'));
                    if (chadorMach) {
                        let clothesWork = machines[chadorMach] || 0;
                        let chadorCount = data.chador_counts[op_key] || 0;
                        totalClothesWork += clothesWork;
                        totalChadorCount += chadorCount;

                        let clothesSal = Math.round(clothesWork * price);
                        let chadorSal = data.chador_salaries[op_key] || 0;
                        
                        // پاداش و جریمه چرخ چادری
                        let machReward = 0, machPenalty = 0;
                        if (canSee && data.machine_financials && data.machine_financials[op_key] && data.machine_financials[op_key][chadorMach]) {
                            machReward = data.machine_financials[op_key][chadorMach].reward || 0;
                            machPenalty = data.machine_financials[op_key][chadorMach].penalty || 0;
                        }

                        let totalChadorSal = clothesSal + chadorSal + machReward - machPenalty;
                        shiftTotalSalary += totalChadorSal;
                        
                        let clothesAvg = Math.round(clothesWork / days);
                        let chadorAvg = Math.round(chadorCount / days);

                        html += `<div style="background:#f3e5f5; padding:12px; border-radius:8px; margin-top:15px; border:1px solid #ce93d8;">
                            <h5 style="margin:0 0 10px 0; color:#8e44ad; font-size:15px; text-align:center; border-bottom:1px solid #e1bee7; padding-bottom:5px;">🧵 ${toPersianDigits(chadorMach)}</h5>
                            <div style="display:flex; justify-content:space-between; margin-bottom:5px; font-size:13px;"><span>لباس</span><span>${formatNum(clothesWork)} سوزن</span></div>
                            ${canSee ? `<div style="display:flex; justify-content:space-between; margin-bottom:5px; font-size:13px; color:#27ae60;"><span>حقوق لباس</span><span>${formatNum(clothesSal)} تومان</span></div>` : ''}
                            <div style="display:flex; justify-content:space-between; margin-bottom:10px; font-size:12px; color:#7f8c8d;"><span>میانگین کارکرد روزانه</span><span>${formatNum(clothesAvg)}</span></div>
                            
                            <div style="display:flex; justify-content:space-between; margin-bottom:5px; font-size:13px;"><span>چادر</span><span>${toPersianDigits(chadorCount)} عدد</span></div>
                            ${canSee ? `<div style="display:flex; justify-content:space-between; margin-bottom:5px; font-size:13px; color:#8e44ad;"><span>حقوق چادر</span><span>${formatNum(chadorSal)} تومان</span></div>` : ''}
                            <div style="display:flex; justify-content:space-between; margin-bottom:10px; font-size:12px; color:#7f8c8d;"><span>میانگین دوخت چادر روزانه</span><span>${toPersianDigits(chadorAvg)} عدد</span></div>
                            
                            ${canSee && machReward > 0 ? `<div style="display:flex; justify-content:space-between; margin-bottom:5px; font-size:12px; color:#2ecc71;"><span>🎁 پاداش چرخ</span><span>${formatNum(machReward)} تومان</span></div>` : ''}
                            ${canSee && machPenalty > 0 ? `<div style="display:flex; justify-content:space-between; margin-bottom:5px; font-size:12px; color:#e74c3c;"><span>⚠️ جریمه چرخ</span><span>${formatNum(machPenalty)} تومان</span></div>` : ''}
                            
                            ${canSee ? `<div style="display:flex; justify-content:space-between; margin-top:10px; padding-top:10px; border-top:1px dashed #ce93d8; font-weight:bold; font-size:13px; color:#e67e22;"><span>مجموع حقوق چادری</span><span>${formatNum(totalChadorSal)} تومان</span></div>` : ''}
                        </div>`;
                    }

                    // Total Salary of Shift (Includes all machines + bonuses/penalties)
                    if (canSee) {
                        // اضافه کردن پاداش/جریمه کل شیفت (نه چرخ)
                        let shiftReward = 0, shiftPenalty = 0;
                        if (data.shift_financials && data.shift_financials[op_key]) {
                            shiftReward = data.shift_financials[op_key].reward || 0;
                            shiftPenalty = data.shift_financials[op_key].penalty || 0;
                        }
                        shiftTotalSalary += shiftReward - shiftPenalty;

                        html += `<div style="background:#e8f8f5; padding:10px; border-radius:5px; text-align:center; font-weight:bold; color:#16a085; margin-top:15px; border:1px solid #a3e4d7;">💰 مجموع حقوق این شیفت: ${formatNum(shiftTotalSalary)} تومان</div>`;
                        
                        // نمایش پاداش و جریمه کل شیفت
                        if (shiftReward > 0 || shiftPenalty > 0) {
                            html += `<div style="font-size:11px; text-align:center; margin-top:5px; color:#555;">`;
                            if (shiftReward > 0) html += `🎁 پاداش کل شیفت: ${formatNum(shiftReward)} تومان | `;
                            if (shiftPenalty > 0) html += `⚠️ جریمه کل شیفت: ${formatNum(shiftPenalty)} تومان`;
                            html += `</div>`;
                        }
                    }
                    html += `</div>`;
                }
                
                // Total Section (Admin Only)
                if (userRole === 'admin') {
                    html += `<div style="background:#fdf2f2; padding:15px; border-radius:8px; border:1px solid #f5c6cb; margin-top:25px;">`;
                    html += `<h4 style="margin-top:0; color:#c0392b; border-bottom:2px solid #f5c6cb; padding-bottom:5px;">📊 جمع کل سوزن دو شیفت</h4>`;
                    html += `<div style="display:flex; justify-content:space-between; margin-bottom:15px; font-weight:bold; font-size:16px;"><span>جمع کل کارکرد:</span><span>${formatNum(data.total_all)} سوزن</span></div>`;
                    
                    // Render Grand Total Boxes for Normal Machines
                    for (const [mach, dataObj] of Object.entries(data.machine_totals)) {
                        if (mach.includes('چادر')) continue;
                        let machSal = Math.round(dataObj.total * price);
                        html += `<div style="background:#e3f2fd; padding:12px; border-radius:8px; margin-bottom:15px; border:1px solid #90caf9;">
                            <h5 style="margin:0 0 10px 0; color:#1565c0; font-size:15px; text-align:center; border-bottom:1px solid #bbdefb; padding-bottom:5px;">⚙️ ${toPersianDigits(mach)}</h5>
                            <div style="display:flex; justify-content:space-between; margin-bottom:5px; font-size:13px; color:#0d47a1;"><span>کارکرد کل</span><span>${formatNum(dataObj.total)} سوزن</span></div>
                            <div style="display:flex; justify-content:space-between; margin-bottom:5px; font-size:13px; color:#27ae60;"><span>مجموع حقوق</span><span>${formatNum(machSal)} تومان</span></div>
                            <div style="display:flex; justify-content:space-between; margin-bottom:0; font-size:12px; color:#7f8c8d;"><span>میانگین روزانه</span><span>${formatNum(dataObj.avg)}</span></div>
                        </div>`;
                    }

                    // Render Grand Total Box for Chador (Includes ALL Chador salaries)
                    if (totalChadorCount > 0 || Object.keys(data.machine_totals).some(m=>m.includes('چادر'))) {
                        let chadorMachName = Object.keys(data.machine_totals).find(m=>m.includes('چادر')) || 'چادری';
                        let grandClothesWork = totalClothesWork;
                        let grandChadorCount = totalChadorCount;
                        let grandClothesSal = Math.round(grandClothesWork * price);
                        
                        // محاسبه مجموع تمام حقوق چادر و لباس‌های چادری در کل ماه
                        let grandChadorSal = Object.values(data.chador_salaries).reduce((a, b) => a + b, 0);
                        // برای لباس‌های چادری، پاداش و جریمه‌ها هم باید در total_salary لحاظ شده باشند، اما اینجا فقط پایه را می‌زنیم
                        
                        let grandClothesAvg = Math.round(grandClothesWork / days);
                        let grandChadorAvg = Math.round(grandChadorCount / days);

                        // محاسبه مجموع حقوق نهایی چادری (شامل پاداش/جریمه‌های چرخ چادری)
                        let grandFinalChadorSal = grandClothesSal + grandChadorSal;
                        for (const op_key in data.machine_financials) {
                            for (const m in data.machine_financials[op_key]) {
                                if (m.includes('چادر')) {
                                    grandFinalChadorSal += (data.machine_financials[op_key][m].reward || 0) - (data.machine_financials[op_key][m].penalty || 0);
                                }
                            }
                        }

                        html += `<div style="background:#f3e5f5; padding:12px; border-radius:8px; margin-bottom:15px; border:1px solid #ce93d8;">
                            <h5 style="margin:0 0 10px 0; color:#8e44ad; font-size:15px; text-align:center; border-bottom:1px solid #e1bee7; padding-bottom:5px;">🧵 ${toPersianDigits(chadorMachName)} (کل دو شیفت)</h5>
                            <div style="display:flex; justify-content:space-between; margin-bottom:5px; font-size:13px;"><span>لباس کل</span><span>${formatNum(grandClothesWork)} سوزن</span></div>
                            <div style="display:flex; justify-content:space-between; margin-bottom:5px; font-size:13px; color:#27ae60;"><span>حقوق لباس</span><span>${formatNum(grandClothesSal)} تومان</span></div>
                            <div style="display:flex; justify-content:space-between; margin-bottom:10px; font-size:12px; color:#7f8c8d;"><span>میانگین کارکرد روزانه</span><span>${formatNum(grandClothesAvg)}</span></div>
                            
                            <div style="display:flex; justify-content:space-between; margin-bottom:5px; font-size:13px;"><span>چادر کل</span><span>${toPersianDigits(grandChadorCount)} عدد</span></div>
                            <div style="display:flex; justify-content:space-between; margin-bottom:5px; font-size:13px; color:#8e44ad;"><span>حقوق چادر</span><span>${formatNum(grandChadorSal)} تومان</span></div>
                            <div style="display:flex; justify-content:space-between; margin-bottom:10px; font-size:12px; color:#7f8c8d;"><span>میانگین دوخت چادر روزانه</span><span>${toPersianDigits(grandChadorAvg)} عدد</span></div>
                            
                            <div style="display:flex; justify-content:space-between; margin-top:10px; padding-top:10px; border-top:1px dashed #ce93d8; font-weight:bold; font-size:13px; color:#e67e22;">
                                <span>مجموع حقوق چادری</span><span>${formatNum(grandFinalChadorSal)} تومان</span>
                            </div>
                        </div>`;
                    }
                    
                    if (data.total_salary && data.show_salary) {
                        html += `<div style="display:flex; justify-content:space-between; margin-bottom:10px; font-weight:bold; font-size:16px; color:#27ae60; border-top:2px solid #f5c6cb; padding-top:10px;"><span>💰 مجموع حقوق کل:</span><span>${formatNum(data.total_salary)} تومان</span></div>`;
                    }
                    
                    // Monthly Min Limits
                    html += `<div style="display:flex; justify-content:space-between; margin-bottom:5px; font-weight:bold; font-size:12px; color:#d35400; border-top:1px dashed #ccc; padding-top:10px;"><span>حداقل روزانه (دو شیفت):</span><span>${formatNum((data.min_daily || 300000) * 2)}</span></div>`;
                    html += `<div style="display:flex; justify-content:space-between; margin-bottom:10px; font-weight:bold; font-size:12px; color:#d35400;"><span>حداقل ماهانه (دو شیفت):</span><span>${formatNum((data.min_monthly || 7800000) * 2)}</span></div>`;
                    
                    html += `</div>`;
                }
                
                div.innerHTML = html;
            } catch(e) {
                div.innerHTML = `<p style="text-align:center; color:red;">خطا در دریافت گزارش: ${e.message || e}</p>`;
            }
        }

function initSalarySettings() {
            let today = new persianDate();
            let currentYear = today.year();
            let currentMonth = today.month();
            
            const yearSelect = document.getElementById('salaryYear');
            let yearsHtml = '';
            for (let y = currentYear - 1; y <= currentYear + 1; y++) {
                yearsHtml += `<option value="${y}" ${y === currentYear ? 'selected' : ''}>${toPersianDigits(y)}</option>`;
            }
            yearSelect.innerHTML = yearsHtml;
            document.getElementById('salaryMonth').value = currentMonth;
            
            loadSalarySettings();
        }

        async function loadSalarySettings() {
            const year = document.getElementById('salaryYear').value;
            const month = document.getElementById('salaryMonth').value;
            try {
                const res = await fetch(`http://185.222.163.15:8000/api/admin/salary_settings?year=${year}&month=${month}`, { headers: { 'Authorization': `Bearer ${authToken}` } });
                const data = await res.json();
                if (data.price) {
                    let parts = data.price.toString().split('.');
                    let formatted = Number(parts[0]).toLocaleString('en-US');
                    if (parts.length > 1) formatted += '.' + parts[1];
                    document.getElementById('pricePerStitch').value = toPersianDigits(formatted);
                } else {
                    document.getElementById('pricePerStitch').value = '';
                }
                
                document.getElementById('pricePerChador').value = data.chador_price ? formatNum(data.chador_price) : '';
                document.getElementById('showSalaryToOp').checked = data.show_salary;
                document.getElementById('showOppositeSalaryToOp').checked = data.show_opposite_salary;
                if(document.getElementById('minDailyMorning')) document.getElementById('minDailyMorning').value = formatNum(data.min_daily_morning || 200000);
                if(document.getElementById('minDailyNight')) document.getElementById('minDailyNight').value = formatNum(data.min_daily_night || 400000);
                if(document.getElementById('minWeeklyMorning')) document.getElementById('minWeeklyMorning').value = formatNum(data.min_weekly_morning || 1200000);
                if(document.getElementById('minWeeklyNight')) document.getElementById('minWeeklyNight').value = formatNum(data.min_weekly_night || 2400000);
                if(document.getElementById('minMonthlyMorning')) document.getElementById('minMonthlyMorning').value = formatNum(data.min_monthly_morning || 5200000);
                if(document.getElementById('minMonthlyNight')) document.getElementById('minMonthlyNight').value = formatNum(data.min_monthly_night || 10400000);
                
                
            } catch(e) { console.error(e); }
        }

        async function saveSalarySettings() {
            const year = document.getElementById('salaryYear').value;
            const month = document.getElementById('salaryMonth').value;
            const priceRaw = toEnglishDigits(document.getElementById('pricePerStitch').value).replace(/,/g, '').replace(/٫/g, '.');
            const price = parseFloat(priceRaw) || 0;
            
            const chadorPriceRaw = toEnglishDigits(document.getElementById('pricePerChador').value).replace(/,/g, '').replace(/٫/g, '.');
            const chadorPrice = parseFloat(chadorPriceRaw) || 0;
            
            const show = document.getElementById('showSalaryToOp').checked;
            const showOpposite = document.getElementById('showOppositeSalaryToOp').checked;
            
            try {
                const res = await fetch(`http://185.222.163.15:8000/api/admin/salary_settings?year=${year}&month=${month}&price=${price}&chador_price=${chadorPrice}&show_salary=${show}&show_opposite_salary=${showOpposite}`, {
                    method: 'POST', headers: { 'Authorization': `Bearer ${authToken}` }
                });
                if (res.ok) showToast("✅ تنظیمات حقوق با موفقیت ذخیره شد.", 'success');
                else showToast("❌ خطا در ذخیره تنظیمات.", 'error');
            } catch(e) { showToast("خطای شبکه.", 'error'); }
        }

        function initMonthlyFinancials() {
            let today = new persianDate();
            let currentYear = today.year();
            let currentMonth = today.month();
            
            const yearSelect = document.getElementById('finYear');
            let yearsHtml = '';
            for (let y = currentYear - 1; y <= currentYear + 1; y++) {
                yearsHtml += `<option value="${y}" ${y === currentYear ? 'selected' : ''}>${toPersianDigits(y)}</option>`;
            }
            yearSelect.innerHTML = yearsHtml;
            document.getElementById('finMonth').value = currentMonth;
            
            loadMonthlyFinancials();
        }

        async function loadMonthlyFinancials() {
            const year = document.getElementById('finYear').value;
            const month = document.getElementById('finMonth').value;
            const div = document.getElementById('monthlyFinancialsList');
            div.innerHTML = '<p style="text-align:center;">در حال دریافت اطلاعات...</p>';
            
            try {
                const res = await fetch(`http://185.222.163.15:8000/api/admin/monthly_financials?year=${year}&month=${month}`, { headers: { 'Authorization': `Bearer ${authToken}` } });
                const data = await res.json();
                div.innerHTML = '';
                
                if (data.details.length === 0) {
                    div.innerHTML = '<p style="text-align:center;">هیچ اپراتوری یافت نشد.</p>';
                    return;
                }
                
                data.details.forEach((d, index) => {
                    let machinesHtml = "";
                    if (d.machines && d.machines.length > 0) {
                        d.machines.forEach((m, mIndex) => {
                            machinesHtml += `
                            <div style="background:#f1f2f6; padding:10px; border-radius:8px; margin-bottom:10px;">
                                <strong style="color:#2c3e50; display:block; margin-bottom:10px;">چرخ: ${toPersianDigits(m.machine)}</strong>
                                <div style="display:flex; gap:10px; margin-bottom:10px;">
                                    <div style="flex:1;">
                                        <label style="font-size:12px; color:#27ae60; font-weight:bold;">پاداش چرخ (تومان):</label>
                                        <input type="text" id="mReward_${index}_${mIndex}" value="${m.reward ? formatNum(m.reward) : ''}" oninput="formatCounterInput(this)" placeholder="۰" dir="ltr" style="text-align:right; padding:8px; margin-bottom:5px;">
                                        <input type="text" id="mRewardTitle_${index}_${mIndex}" value="${m.reward_title || ''}" placeholder="بابت چی؟" style="padding:8px;">
                                    </div>
                                    <div style="flex:1;">
                                        <label style="font-size:12px; color:#e74c3c; font-weight:bold;">جریمه چرخ (تومان):</label>
                                        <input type="text" id="mPenalty_${index}_${mIndex}" value="${m.penalty ? formatNum(m.penalty) : ''}" oninput="formatCounterInput(this)" placeholder="۰" dir="ltr" style="text-align:right; padding:8px; margin-bottom:5px;">
                                        <input type="text" id="mPenaltyTitle_${index}_${mIndex}" value="${m.penalty_title || ''}" placeholder="بابت چی؟" style="padding:8px;">
                                    </div>
                                </div>
                                <input type="hidden" id="mMachineName_${index}_${mIndex}" value="${m.machine}">
                            </div>`;
                        });
                    }

                    div.innerHTML += `
                    <div class="card" style="border: 2px solid #8e44ad;">
                        <div class="card-header" style="background:#f5eef8; padding:10px; border-radius:5px; margin-bottom:15px;">
                            <strong style="color:#8e44ad; font-size:16px;">👤 ${d.op_name}</strong>
                            <span style="background:#8e44ad; color:white; padding:2px 8px; border-radius:5px; font-size:12px;">شیفت ${d.shift_type}</span>
                        </div>
                        
                        <div style="background:#e8f8f5; padding:10px; border-radius:8px; margin-bottom:15px;">
                            <strong style="color:#16a085; display:block; margin-bottom:10px;">💵 مالی کل شیفت (مستقل از چرخ‌ها)</strong>
                            <div style="display:flex; gap:10px;">
                                <div style="flex:1;">
                                    <label style="font-size:12px; color:#27ae60; font-weight:bold;">پاداش شیفت (تومان):</label>
                                    <input type="text" id="sReward_${index}" value="${d.reward ? formatNum(d.reward) : ''}" oninput="formatCounterInput(this)" placeholder="۰" dir="ltr" style="text-align:right; padding:8px; margin-bottom:5px;">
                                    <input type="text" id="sRewardTitle_${index}" value="${d.reward_title || ''}" placeholder="بابت چی؟" style="padding:8px;">
                                </div>
                                <div style="flex:1;">
                                    <label style="font-size:12px; color:#e74c3c; font-weight:bold;">جریمه شیفت (تومان):</label>
                                    <input type="text" id="sPenalty_${index}" value="${d.penalty ? formatNum(d.penalty) : ''}" oninput="formatCounterInput(this)" placeholder="۰" dir="ltr" style="text-align:right; padding:8px; margin-bottom:5px;">
                                    <input type="text" id="sPenaltyTitle_${index}" value="${d.penalty_title || ''}" placeholder="بابت چی؟" style="padding:8px;">
                                </div>
                            </div>
                        </div>

                        <strong style="color:#2c3e50; display:block; margin-bottom:10px;">⚙️ مالی هر چرخ:</strong>
                        ${machinesHtml}
                        
                        <input type="hidden" id="sOpName_${index}" value="${d.op_name}">
                        <input type="hidden" id="sShift_${index}" value="${d.shift_type}">
                        <input type="hidden" id="mMachineCount_${index}" value="${d.machines ? d.machines.length : 0}">
                    </div>`;
                });
                
                div.innerHTML += `<button style="background:#8e44ad; margin-top:15px; padding:15px; font-size:18px;" onclick="saveMonthlyFinancials()">💾 ذخیره همه تغییرات</button>`;
            } catch(e) {
                div.innerHTML = '<p style="text-align:center; color:red;">خطا در دریافت اطلاعات.</p>';
            }
        }

        async function saveMonthlyFinancials() {
            const year = document.getElementById('finYear').value;
            const month = document.getElementById('finMonth').value;
            
            const shift_financials = [];
            const machine_financials = [];
            
            let index = 0;
            while (document.getElementById('sOpName_' + index)) {
                const op_name = document.getElementById('sOpName_' + index).value;
                const shift_type = document.getElementById('sShift_' + index).value;
                
                const sReward = parseInt(toEnglishDigits(document.getElementById('sReward_' + index).value).replace(/,/g, '')) || 0;
                const sRewardTitle = document.getElementById('sRewardTitle_' + index).value;
                const sPenalty = parseInt(toEnglishDigits(document.getElementById('sPenalty_' + index).value).replace(/,/g, '')) || 0;
                const sPenaltyTitle = document.getElementById('sPenaltyTitle_' + index).value;
                
                shift_financials.push({ op_name, shift_type, reward: sReward, reward_title: sRewardTitle, penalty: sPenalty, penalty_title: sPenaltyTitle });
                
                const mCount = parseInt(document.getElementById('mMachineCount_' + index).value) || 0;
                for (let mIndex = 0; mIndex < mCount; mIndex++) {
                    const machine = document.getElementById('mMachineName_' + index + '_' + mIndex).value;
                    const mReward = parseInt(toEnglishDigits(document.getElementById('mReward_' + index + '_' + mIndex).value).replace(/,/g, '')) || 0;
                    const mRewardTitle = document.getElementById('mRewardTitle_' + index + '_' + mIndex).value;
                    const mPenalty = parseInt(toEnglishDigits(document.getElementById('mPenalty_' + index + '_' + mIndex).value).replace(/,/g, '')) || 0;
                    const mPenaltyTitle = document.getElementById('mPenaltyTitle_' + index + '_' + mIndex).value;
                    
                    machine_financials.push({ op_name, shift_type, machine, reward: mReward, reward_title: mRewardTitle, penalty: mPenalty, penalty_title: mPenaltyTitle });
                }
                
                index++;
            }
            
            try {
                const res = await fetch(`http://185.222.163.15:8000/api/admin/monthly_financials?year=${year}&month=${month}`, {
                    method: 'POST', headers: { 'Content-Type': 'application/json', 'Authorization': `Bearer ${authToken}` },
                    body: JSON.stringify({ shift_financials, machine_financials })
                });
                if (res.ok) showToast("✅ تغییرات مالی ذخیره شد.", 'success');
                else showToast("❌ خطا در ذخیره.", 'error');
            } catch(e) { showToast("خطای شبکه.", 'error'); }
        }

        function initAdminAnalysis() {
            let today = new persianDate();
            let currentYear = today.year();
            let currentMonth = today.month();
            
            const yearSelect = document.getElementById('analysisYear');
            let yearsHtml = '';
            for (let y = currentYear - 1; y <= currentYear + 1; y++) {
                yearsHtml += `<option value="${y}" ${y === currentYear ? 'selected' : ''}>${toPersianDigits(y)}</option>`;
            }
            yearSelect.innerHTML = yearsHtml;
            document.getElementById('analysisMonth').value = currentMonth;
            
            loadAnalysis();
        }

        async function loadAnalysis() {
            const year = document.getElementById('analysisYear').value;
            const month = document.getElementById('analysisMonth').value;
            const div = document.getElementById('analysisData');
            div.innerHTML = '<p style="text-align:center;">در حال دریافت اطلاعات...</p>';
            
            try {
                const res = await fetch(`http://185.222.163.15:8000/api/admin/duration_analysis?year=${year}&month=${month}`, { headers: { 'Authorization': `Bearer ${authToken}` } });
                const data = await res.json();
                div.innerHTML = '';
                
                if (!data.data || Object.keys(data.data).length === 0) {
                    div.innerHTML = '<p style="text-align:center;">داده‌ای برای این ماه یافت نشد.</p>';
                    return;
                }
                
                for (const [mach, designs] of Object.entries(data.data)) {
                    let html = `<div style="background:#f9f9f9; padding:15px; border-radius:8px; margin-bottom:15px; border:1px solid #ddd;">`;
                    html += `<h3 style="color:#2c3e50; margin-top:0; border-bottom:2px solid #bdc3c7; padding-bottom:5px;">🧵 چرخ: ${toPersianDigits(mach)}</h3>`;
                    
                    let designKeys = Object.keys(designs);
                    if (designKeys.length === 0) {
                        html += `<p style="color:#7f8c8d;">هیچ ست دوخته‌شده‌ای یافت نشد.</p>`;
                    }
                    
                    for (const [design, stats] of Object.entries(designs)) {
                        let designText = design && design !== 'None' ? `طرح ${toPersianDigits(design)}` : 'طرح نامشخص';
                        html += `<div class="card" style="margin-bottom:10px;">
                            <div style="display:flex; justify-content:space-between; align-items:center; flex-wrap:wrap; gap:10px;">
                                <strong style="color:#2c3e50; font-size:15px;">${designText}</strong>
                                <span style="background:#3498db; color:white; padding:4px 10px; border-radius:15px; font-size:13px;">${toPersianDigits(stats.total_sets)} ست</span>
                            </div>
                            <div style="margin-top:10px; font-size:13px; color:#555;">
                                ⏱ میانگین زمان هر ست: <strong>${toPersianDigits(stats.avg_shifts)} شیفت</strong> (${toPersianDigits(stats.avg_days)} روز)
                                <br>
                                📊 مجموع شیفت‌های صرف شده: ${toPersianDigits(stats.total_shifts)} شیفت
                            </div>
                        </div>`;
                    }
                    html += `</div>`;
                    div.innerHTML += html;
                }
            } catch(e) {
                div.innerHTML = '<p style="text-align:center; color:red;">خطا در دریافت اطلاعات.</p>';
            }
        }

        function initAdminViewShifts() {
            let today = new persianDate();
            let currentYear = today.year();
            let currentMonth = today.month();
            let startStr = new persianDate([currentYear, currentMonth, 1]).format('YYYY-MM-DD');
            let endStr = new persianDate().format('YYYY-MM-DD');
            
            document.getElementById('admViewStartDate').value = startStr;
            document.getElementById('admViewEndDate').value = endStr;
            $('#admViewStartDate').persianDatepicker('setDate', startStr);
            $('#admViewEndDate').persianDatepicker('setDate', endStr);
            
            loadAdminViewMachines();
        }

        async function loadAdminViewMachines() {
            try {
                const res = await fetch('http://185.222.163.15:8000/api/machines', { headers: { 'Authorization': `Bearer ${authToken}` } });
                const data = await res.json();
                const filterSelect = document.getElementById('admViewMachineFilter');
                if (filterSelect) {
                    filterSelect.innerHTML = '<option value="all">همه چرخ‌ها</option>' + data.machines.map(m => `<option value="${m}">${toPersianDigits(m)}</option>`).join('');
                }
            } catch(e) { console.error(e); }
            loadAdminViewShifts();
        }

        async function loadAdminViewShifts() {
            let start = toEnglishDigits(document.getElementById('admViewStartDate').value);
            let end = toEnglishDigits(document.getElementById('admViewEndDate').value);
            let mach = document.getElementById('admViewMachineFilter').value;
            let shiftFilter = document.getElementById('admViewShiftFilter') ? document.getElementById('admViewShiftFilter').value : 'all';
            let sortOrder = document.getElementById('admViewSortOrder') ? document.getElementById('admViewSortOrder').value : 'desc';
            if (!start || !end) return;
            
            const div = document.getElementById('adminViewShiftsList');
            div.innerHTML = '<p style="text-align:center;">در حال دریافت اطلاعات...</p>';
            
            try {
                const res = await fetch(`http://185.222.163.15:8000/api/admin/all_shifts?start_date=${start}&end_date=${end}`, { headers: { 'Authorization': `Bearer ${authToken}` } });
                const data = await res.json();
                div.innerHTML = '';
                
                let filteredShifts = data.shifts.filter(d => 
                    (mach === 'all' || d.machine === mach) && 
                    (shiftFilter === 'all' || d.shift === shiftFilter)
                );
                if (sortOrder === 'asc') filteredShifts.reverse();
                if (filteredShifts.length === 0) {
                    div.innerHTML = '<p style="text-align:center; color:#7f8c8d;">هیچ کارکردی در این بازه یافت نشد.</p>'; return;
                }
                
                let currentMachine = null;
                filteredShifts.forEach(d => {
                    if (mach !== 'all' && currentMachine !== d.machine) {
                        div.innerHTML += `<h3 style="text-align:right; color:#2c3e50; margin-top:20px; padding-bottom:5px; border-bottom:2px solid #bdc3c7;">🧵 چرخ: ${toPersianDigits(d.machine)}</h3>`;
                        currentMachine = d.machine;
                    }
                    
                    let statusBadge = d.status === 'pending' ? '<span style="color:#e67e22;">(در انتظار تایید)</span>' : (d.status === 'rejected' ? '<span style="color:#e74c3c;">(رد شده)</span>' : '<span style="color:#2ecc71;">(تایید شده)</span>');
                    
                    if(d.zero_reason) {
                        div.innerHTML += `<div class="card">
                            <div class="card-header"><strong>${formatDate(d.date)} (${d.day_name}) | ${d.shift} | ${d.op_name}</strong> ${statusBadge}</div>
                            <div style="color:#e74c3c; font-size:14px; margin-bottom:10px;">⚠️ کارکرد صفر: ${d.zero_reason}</div>
                            <div class="card-actions">
                                <button style="background:#f39c12;" onclick="editAdminShift(${d.id})">✏️ ویرایش</button>
                                <button style="background:#e74c3c;" onclick="deleteAdminShift(${d.id})">🗑 حذف</button>
                            </div>
                        </div>`;
                    } else {
                        div.innerHTML += `
                        <div class="card">
                            <div class="card-header"><strong>${formatDate(d.date)} (${d.day_name}) | ${d.shift} | ${d.op_name}</strong> ${statusBadge}</div>
                            <img class="card-img" src="http://185.222.163.15:8000/${d.photo || 'static/placeholder.png'}" onclick="showImageZoom('http://185.222.163.15:8000/${d.photo || 'static/placeholder.png'}')">
                            <div style="font-size:13px; line-height:1.6; margin-top:10px; margin-bottom:5px;">
                                ${mach === 'all' ? `<strong>چرخ: ${toPersianDigits(d.machine)}</strong><br>` : ''}
                                شمارنده: ${formatNum(d.counter)}<br>طرح: ${toPersianDigits(d.design)} | ست: ${toPersianDigits(d.set_num)}<br>تکه‌ها: ${d.parts || 'ثبت نشده'}<br>
                                ${d.is_chador ? `<strong style="font-size:14px; color:#2980b9;">🧵 دوخت چادر: ${toPersianDigits(d.chador_count)} عدد</strong>` : 
                                (d.work !== null ? `<strong style="font-size:14px; color:#2ecc71;">کارکرد: ${formatNum(d.work)}</strong>` : '<strong style="font-size:14px; color:#e74c3c;">کارکرد: نامشخص</strong>')}
                            </div>
                            <div class="card-actions">
                                <button style="background:#f39c12;" onclick="editAdminShift(${d.id})">✏️ ویرایش</button>
                                <button style="background:#e74c3c;" onclick="deleteAdminShift(${d.id})">🗑 حذف</button>
                            </div>
                        </div>`;
                    }
                });
            } catch(e) {
                div.innerHTML = '<p style="text-align:center; color:red;">خطا در دریافت اطلاعات.</p>';
            }
        }

        async function editAdminShift(id) {
            editingAdminShiftId = id;
            window.currentEditingOpId = null;
            window.currentEditingOpName = null;
            showSection('adminManualSection');
            document.getElementById('manFormTitle').innerText = "✏️ ویرایش کارکرد";
            document.getElementById('manSubmitBtn').innerText = "ذخیره تغییرات";
            
            setTimeout(() => {
                fetch(`http://185.222.163.15:8000/api/admin/all_shifts?start_date=1300-01-01&end_date=1500-12-31`, { headers: { 'Authorization': `Bearer ${authToken}` } })
                .then(r => r.json()).then(data => {
                    const shift = data.shifts.find(s => s.id === id);
                    if (!shift) { showToast("خطا در بارگذاری اطلاعات.", 'error'); return; }
                    
                    window.currentEditingOpId = shift.op_id;
                    window.currentEditingOpName = shift.op_name;
                    
                    const infoDiv = document.getElementById('manEditingInfo');
                    if (infoDiv) {
                        infoDiv.innerHTML = `👤 این کارکرد متعلق به <strong>${shift.op_name}</strong> است<br><small style="font-weight:normal; font-size:12px;">توجه: صاحب کارکرد با تغییر شیفت عوض نمی‌شود.</small>`;
                        infoDiv.style.display = 'block';
                    }
                    
                    document.getElementById('manDate').value = toPersianDigits(shift.date);
                    $('#manDate').persianDatepicker('setDate', shift.date);
                    document.getElementById('manShift').value = shift.shift;
                    document.getElementById('manMachine').value = shift.machine;
                    document.getElementById('manCounter').value = formatNum(shift.counter);
                    
                    if (shift.is_chador) {
                        document.getElementById('manChadorCheckboxContainer').style.display = 'flex';
                        document.getElementById('manIsChadorWork').checked = true;
                        document.getElementById('manChadorCount').value = toPersianDigits(shift.chador_count || '');
                        let invs = (shift.chador_invoice || '').split(',');
                        for(let i=1; i<=6; i++) document.getElementById('manChadorInv'+i).value = invs[i-1] ? toPersianDigits(invs[i-1]) : '';
                        toggleManChadorMode();
                    } else {
                        document.getElementById('manChadorCheckboxContainer').style.display = shift.machine.includes('چادر') ? 'flex' : 'none';
                        document.getElementById('manIsChadorWork').checked = false;
                        toggleManChadorMode();
                        document.getElementById('manDesign').value = toPersianDigits(shift.design);
                        document.getElementById('manSetNum').value = toPersianDigits(shift.set_num);
                        document.querySelectorAll('#manPartsContainer input').forEach(cb => cb.checked = false);
                        if (shift.parts) {
                            let savedParts = shift.parts.split(',').map(s => s.trim());
                            document.querySelectorAll('#manPartsContainer input').forEach(cb => {
                                if (savedParts.includes(cb.value)) cb.checked = true;
                            });
                        }
                    }
                    
                    if (shift.zero_reason) {
                        document.getElementById('manIsZeroWork').checked = true;
                        document.getElementById('manZeroReason').value = shift.zero_reason;
                        document.getElementById('manZeroNote').value = shift.zero_note || '';
                        toggleManZeroMode();
                    } else {
                        document.getElementById('manIsZeroWork').checked = false;
                        toggleManZeroMode();
                    }
                    
                    setTimeout(() => triggerManFetch(), 100);
                });
            }, 300);
        }

        async function deleteAdminShift(id) {
            if (!confirm('آیا از حذف این کارکرد مطمئن هستید؟')) return;
            try {
                const res = await fetch(`http://185.222.163.15:8000/api/admin/delete_shift/${id}`, { method: 'DELETE', headers: { 'Authorization': `Bearer ${authToken}` } });
                if (res.ok) { showToast('✅ حذف شد.', 'success'); loadAdminViewShifts(); }
                else showToast('❌ خطا در حذف.', 'error');
            } catch(e) { showToast("خطای شبکه.", 'error'); }
        }

        function initAdminDelete() {
            loadDeleteMachines();
        }

        async function loadDeleteMachines() {
            try {
                const res = await fetch('http://185.222.163.15:8000/api/machines', { headers: { 'Authorization': `Bearer ${authToken}` } });
                const data = await res.json();
                const filterSelect = document.getElementById('delFilterMachine');
                if (filterSelect) {
                    filterSelect.innerHTML = '<option value="all">همه چرخ‌ها</option>' + data.machines.map(m => `<option value="${m}">${toPersianDigits(m)}</option>`).join('');
                }
            } catch(e) { console.error(e); }
            loadDeleteList();
        }

        async function loadDeleteList() {
            let mach = document.getElementById('delFilterMachine').value;
            let shift = document.getElementById('delFilterShift').value;
            
            try {
                const res = await fetch(`http://185.222.163.15:8000/api/admin/all_shifts?start_date=1300-01-01&end_date=1500-12-31`, { headers: { 'Authorization': `Bearer ${authToken}` } });
                const data = await res.json();
                const div = document.getElementById('deleteList'); div.innerHTML = '';
                
                let filtered = data.shifts.filter(d => (mach === 'all' || d.machine === mach) && (shift === 'all' || d.shift === shift));
                if (filtered.length === 0) {
                    div.innerHTML = '<p style="text-align:center;">لیست خالی است.</p>';
                    return;
                }
                
                let grouped = {};
                filtered.forEach(d => {
                    if (!grouped[d.machine]) grouped[d.machine] = [];
                    grouped[d.machine].push(d);
                });
                
                for (const [machineName, items] of Object.entries(grouped)) {
                    div.innerHTML += `<h3 style="text-align:right; color:#2c3e50; margin-top:20px; padding-bottom:5px; border-bottom:2px solid #bdc3c7;">🧵 چرخ: ${toPersianDigits(machineName)}</h3>`;
                    items.forEach(d => {
                        div.innerHTML += `<div class="machine-row"><div>${formatDate(d.date)} (${d.day_name}) | ${d.op_name} | ${d.shift}</div><button style="background:#e74c3c; width:60px;" onclick="deleteAdminShiftFromList(${d.id})">حذف</button></div>`;
                    });
                }
            } catch(e) {
                document.getElementById('deleteList').innerHTML = '<p style="text-align:center; color:#e74c3c; font-weight:bold;">خطا در دریافت اطلاعات!</p>';
            }
        }

        async function deleteAdminShiftFromList(id) {
            if (!confirm('حذف شود؟')) return;
            try {
                const res = await fetch(`http://185.222.163.15:8000/api/admin/delete_shift/${id}`, { method: 'DELETE', headers: { 'Authorization': `Bearer ${authToken}` } });
                if (res.ok) { showToast('حذف شد', 'info'); loadDeleteList(); }
            } catch(e) {}
        }

        async function initAdminSearch() {
            try {
                const res = await fetch('http://185.222.163.15:8000/api/machines', { headers: { 'Authorization': `Bearer ${authToken}` } });
                const data = await res.json();
                const sel = document.getElementById('srchMachine');
                if (sel) {
                    sel.innerHTML = '<option value="">همه</option>' + data.machines.map(m => `<option value="${m}">${toPersianDigits(m)}</option>`).join('');
                }
            } catch(e) { console.error(e); }
            document.getElementById('adminSearchResults').innerHTML = '<p style="text-align:center; color:#7f8c8d;">فیلترها را انتخاب کنید و دکمه جستجو را بزنید.</p>';
        }

        async function loadAdminSearch() {
            const design = toEnglishDigits(document.getElementById('srchDesign').value.trim());
            const setNum = toEnglishDigits(document.getElementById('srchSetNum').value.trim());
            const parts = document.getElementById('srchParts').value;
            const machine = document.getElementById('srchMachine').value;
            const shift = document.getElementById('srchShift').value;
            const sortOrder = document.getElementById('srchSortOrder').value;
            
            const div = document.getElementById('adminSearchResults');
            div.innerHTML = '<p style="text-align:center;">در حال جستجو...</p>';
            
            let url = `http://185.222.163.15:8000/api/admin/search_shifts?sort_order=${sortOrder}`;
            if (design) url += `&design_code=${encodeURIComponent(design)}`;
            if (setNum) url += `&set_number=${encodeURIComponent(setNum)}`;
            if (parts) url += `&parts=${encodeURIComponent(parts)}`;
            if (machine) url += `&machine=${encodeURIComponent(machine)}`;
            if (shift) url += `&shift=${encodeURIComponent(shift)}`;
            
            try {
                const res = await fetch(url, { headers: { 'Authorization': `Bearer ${authToken}` } });
                const data = await res.json();
                div.innerHTML = '';
                
                if (!data.shifts || data.shifts.length === 0) {
                    div.innerHTML = '<p style="text-align:center; color:#7f8c8d;">هیچ نتیجه‌ای یافت نشد.</p>';
                    return;
                }
                
                div.innerHTML += `<div style="background:#9b59b6; color:white; padding:10px; border-radius:8px; text-align:center; margin-bottom:15px; font-weight:bold;">🔍 ${toPersianDigits(data.total)} نتیجه یافت شد</div>`;
                
                data.shifts.forEach(d => {
                    let statusBadge = d.status === 'pending' ? '<span style="color:#e67e22;">(در انتظار تایید)</span>' : (d.status === 'rejected' ? '<span style="color:#e74c3c;">(رد شده)</span>' : '<span style="color:#2ecc71;">(تایید شده)</span>');
                    
                    if (d.zero_reason) {
                        div.innerHTML += `<div class="card">
                            <div class="card-header"><strong>${formatDate(d.date)} (${d.day_name}) | ${d.shift} | ${d.op_name}</strong> ${statusBadge}</div>
                            <div style="color:#e74c3c; font-size:14px; margin-bottom:10px;">⚠️ کارکرد صفر: ${d.zero_reason}</div>
                            <div style="font-size:13px;">چرخ: ${toPersianDigits(d.machine)}</div>
                        </div>`;
                    } else {
                        let workHtml = d.is_chador ? `<strong style="color:#2980b9;">🧵 چادر: ${toPersianDigits(d.chador_count)} عدد</strong>` :
                            (d.work !== null ? `<strong style="color:#2ecc71;">کارکرد: ${formatNum(d.work)}</strong>` : '<strong style="color:#e74c3c;">نامشخص</strong>');
                        div.innerHTML += `<div class="card">
                            <div class="card-header"><strong>${formatDate(d.date)} (${d.day_name}) | ${d.shift} | ${d.op_name}</strong> ${statusBadge}</div>
                            ${d.photo ? `<img class="card-img" src="http://185.222.163.15:8000/${d.photo}" onclick="showImageZoom('http://185.222.163.15:8000/${d.photo}')">` : ''}
                            <div style="font-size:13px; line-height:1.6;">
                                <strong>چرخ:</strong> ${toPersianDigits(d.machine)} | <strong>شمارنده:</strong> ${formatNum(d.counter)}<br>
                                <strong>طرح:</strong> ${toPersianDigits(d.design)} | <strong>ست:</strong> ${toPersianDigits(d.set_num)} | <strong>تکه‌ها:</strong> ${d.parts || 'ثبت نشده'}<br>
                                ${workHtml}
                            </div>
                        </div>`;
                    }
                });
            } catch(e) {
                div.innerHTML = '<p style="text-align:center; color:red;">خطا در جستجو.</p>';
            }
        }

        // ── v16.6: Machine Management (Force Injected) ──
        async function loadAdminMachines() {
            const div = document.getElementById('machineList');
            if (!div) return;
            div.innerHTML = '<p style="text-align:center;">در حال دریافت...</p>';
            try {
                const res = await fetch('http://185.222.163.15:8000/api/admin/machines', { headers: { 'Authorization': `Bearer ${authToken}` } });
                if (!res.ok) throw new Error("HTTP " + res.status);
                const data = await res.json();
                div.innerHTML = '';
                if (!data.machines || data.machines.length === 0) {
                    div.innerHTML = '<p style="text-align:center; color:#7f8c8d;">هیچ چرخی ثبت نشده است.</p>';
                    return;
                }
                data.machines.forEach(m => {
                    div.innerHTML += `<div class="machine-row">
                        <div>
                            <strong style="font-size:16px; color:#2c3e50;">${toPersianDigits(m.name)}</strong><br>
                            <small style="color:#7f8c8d;">ریست: ${formatNum(m.reset_period)} | شروع: ${formatNum(m.start_counter)}</small>
                        </div>
                        <button style="background:#f39c12; width:70px; margin:0;" onclick="editMachine('${m.name}', ${m.reset_period}, ${m.start_counter})">ویرایش</button>
                    </div>`;
                });
            } catch(e) {
                div.innerHTML = '<p style="text-align:center; color:#e74c3c;">خطا در دریافت اطلاعات چرخ‌ها.</p>';
                console.error(e);
            }
        }

        async function addMachine() {
            const input = document.getElementById('newMachineName');
            const name = input.value.trim();
            if (!name) { showToast('نام چرخ را وارد کنید', 'info'); return; }
            const res = await fetch('http://185.222.163.15:8000/api/admin/machines', {
                method: 'POST',
                headers: { 'Content-Type': 'application/json', 'Authorization': `Bearer ${authToken}` },
                body: JSON.stringify({ name: name, reset_period: 5000000, start_counter: 0 })
            });
            if (res.ok) { input.value = ''; loadAdminMachines(); }
            else { showToast('خطا (شاید نام تکراری است)', 'error'); }
        }

        async function editMachine(name, reset, start) {
            const newReset = prompt(`ریست پریود (فعلی ${reset}):`, reset);
            if (newReset === null) return;
            const newStart = prompt(`شمارنده شروع (فعلی ${start}):`, start);
            if (newStart === null) return;
            const res = await fetch(`http://185.222.163.15:8000/api/admin/machines/${encodeURIComponent(name)}`, {
                method: 'PUT',
                headers: { 'Content-Type': 'application/json', 'Authorization': `Bearer ${authToken}` },
                body: JSON.stringify({ reset_period: parseInt(newReset) || 5000000, start_counter: parseInt(newStart) || 0 })
            });
            if (res.ok) loadAdminMachines(); else showToast('خطا در ذخیره', 'error');
        }
    </script>

    <script>
        // در زمان لود شدن صفحه چک کن اگر کاربر لاگین است، صفحه شروع را مخفی کن
        document.addEventListener('DOMContentLoaded', function() {
            var token = localStorage.getItem('token');
            if (token && token !== 'undefined' && token !== 'null') {
                var splash = document.getElementById('appSplash');
                if (splash) {
                    splash.style.display = 'none';
                }
            }
        });
    </script>


<!-- Fix Splash Login: 1795025855 -->

<!-- Fix Images: 1795026719 -->

<!-- Fix Images: 1795026765 -->

<!-- Fix Submit: 1795108815 -->

<!-- Fix Lists and Date: 1795197392 -->

    


<!-- Remove Fake Offline & Fix Date: 1795200635 -->

    <script>
        let toastTimeout;
        function showToast(message, type = 'info') {
            const banner = document.getElementById('toastBanner');
            if (!banner) return;
            
            // پاک کردن تایمر قبلی
            clearTimeout(toastTimeout);
            
            // تنظیم متن و رنگ
            banner.innerHTML = message;
            if (type === 'success') {
                banner.style.background = 'linear-gradient(90deg, #2ecc71, #27ae60)';
            } else if (type === 'error') {
                banner.style.background = 'linear-gradient(90deg, #e74c3c, #c0392b)';
            } else {
                banner.style.background = 'linear-gradient(90deg, #3498db, #2980b9)';
            }
            
            // نمایش نوار (با انیمیشن)
            setTimeout(() => { banner.style.top = '0px'; }, 10);
            
            // مخفی کردن خودکار بعد از ۴ ثانیه
            toastTimeout = setTimeout(() => {
                banner.style.top = '-100px';
            }, 4000);
        }
    
        function backFromChangePass() {
            if (userRole === 'admin') showSection('adminScreen');
            else showSection('operatorDashboard');
        }

        async function submitChangePassword() {
            const oldPass = document.getElementById('oldPassword').value;
            const newPass = document.getElementById('newPassword').value;
            const confirmPass = document.getElementById('confirmPassword').value;
            const statusEl = document.getElementById('changePassStatus');
            
            statusEl.style.color = 'red';
            if (!oldPass || !newPass || !confirmPass) {
                statusEl.innerText = "لطفا تمام فیلدها را پر کنید.";
                return;
            }
            if (newPass !== confirmPass) {
                statusEl.innerText = "رمز جدید و تکرار آن یکسان نیستند.";
                return;
            }
            if (newPass.length < 4) {
                statusEl.innerText = "رمز جدید باید حداقل ۴ کاراکتر باشد.";
                return;
            }
            
            statusEl.style.color = 'blue';
            statusEl.innerText = "در حال ذخیره...";
            
            try {
                const res = await fetch('/api/change_password', {
                    method: 'POST',
                    headers: { 'Content-Type': 'application/json', 'Authorization': `Bearer ${authToken}` },
                    body: JSON.stringify({ old_password: oldPass, new_password: newPass })
                });
                const data = await res.json();
                
                if (res.ok) {
                    statusEl.style.color = 'green';
                    statusEl.innerText = "✅ رمز عبور با موفقیت تغییر یافت.";
                    document.getElementById('oldPassword').value = '';
                    document.getElementById('newPassword').value = '';
                    document.getElementById('confirmPassword').value = '';
                    setTimeout(() => { backFromChangePass(); statusEl.innerText = ""; }, 2000);
                } else {
                    statusEl.innerText = data.detail || "خطا در تغییر رمز";
                }
            } catch (e) {
                statusEl.innerText = "خطای شبکه.";
            }
        }

    </script>


    


<!-- Toast Notifications & Auto Date: 1795200714 -->

<!-- Prev Shift Display: 1795201320 -->

<!-- Fix Admin Date: 1795201853 -->

<!-- Fix Manual Date Logic: 1795202504 -->

<!-- Ultimate Date Fix: 1795203364 -->

<!-- UI Fixes: 1795286121 -->

<!-- Limits and Filters Fix: 1795287839 -->

    


    


    <div id="toastBanner" style="position: fixed; top: -100px; left: 0; width: 100%; padding: 15px; text-align: center; color: white; font-weight: bold; z-index: 9999999; transition: top 0.3s ease; box-shadow: 0 4px 10px rgba(0,0,0,0.2); display: flex; justify-content: center; align-items: center; font-family: 'Vazirmatn', sans-serif;"></div>
    <script>
        window.showToast = function(message, type = 'info') {
            const banner = document.getElementById('toastBanner');
            clearTimeout(window.toastTimeout);
            banner.innerHTML = message;
            if (type === 'success') banner.style.background = 'linear-gradient(90deg, #2ecc71, #27ae60)';
            else if (type === 'error') banner.style.background = 'linear-gradient(90deg, #e74c3c, #c0392b)';
            else banner.style.background = 'linear-gradient(90deg, #3498db, #2980b9)';
            setTimeout(() => { banner.style.top = '0px'; }, 10);
            window.toastTimeout = setTimeout(() => { banner.style.top = '-100px'; }, 4000);
        }
    </script>


    <script>
        // تابع فشرده‌سازی عکس با استفاده از Canvas
        async function compressImage(file, maxWidth = 1200, quality = 0.7) {
            return new Promise((resolve, reject) => {
                const reader = new FileReader();
                reader.readAsDataURL(file);
                reader.onload = event => {
                    const img = new Image();
                    img.src = event.target.result;
                    img.onload = () => {
                        const canvas = document.createElement('canvas');
                        let width = img.width;
                        let height = img.height;
                        
                        if (width > maxWidth) {
                            height = Math.round((height * maxWidth) / width);
                            width = maxWidth;
                        }
                        
                        canvas.width = width;
                        canvas.height = height;
                        const ctx = canvas.getContext('2d');
                        ctx.drawImage(img, 0, 0, width, height);
                        
                        canvas.toBlob((blob) => {
                            const newFile = new File([blob], file.name, { type: 'image/jpeg' });
                            resolve(newFile);
                        }, 'image/jpeg', quality);
                    };
                    img.onerror = error => reject(error);
                };
                reader.onerror = error => reject(error);
            });
        }
    </script>


    <script>
        function toggleRepairMode() {
            const isRepair = document.getElementById('isRepairWork').checked;
            const wrappers = ['designWrapper', 'setNumberWrapper', 'partsWrapper', 'bonusContainer'];
            
            if (isRepair) {
                wrappers.forEach(id => { const el = document.getElementById(id); if(el) el.style.display = 'none'; });
                document.getElementById('repairFields').style.display = 'block';
                const chk = document.getElementById('isChadorWork');
                if(chk && chk.checked) { chk.checked = false; toggleChadorMode(); }
                const bns = document.getElementById('requestBonus');
                if(bns) bns.checked = false;
            } else {
                wrappers.forEach(id => { const el = document.getElementById(id); if(el) el.style.display = 'block'; });
                if(document.getElementById('bonusContainer')) document.getElementById('bonusContainer').style.display = 'flex';
                document.getElementById('repairFields').style.display = 'none';
            }
        }

        function toggleManRepairMode() {
            const isRepair = document.getElementById('manIsRepairWork').checked;
            const wrappers = ['manDesignWrapper', 'manSetNumberWrapper', 'manPartsWrapper', 'manBonusContainer'];
            
            if (isRepair) {
                wrappers.forEach(id => { const el = document.getElementById(id); if(el) el.style.display = 'none'; });
                document.getElementById('manRepairFields').style.display = 'block';
                const chk = document.getElementById('manIsChadorWork');
                if(chk && chk.checked) { chk.checked = false; toggleManChadorMode(); }
                const bns = document.getElementById('manRequestBonus');
                if(bns) bns.checked = false;
            } else {
                wrappers.forEach(id => { const el = document.getElementById(id); if(el) el.style.display = 'block'; });
                if(document.getElementById('manBonusContainer')) document.getElementById('manBonusContainer').style.display = 'flex';
                document.getElementById('manRepairFields').style.display = 'none';
            }
        }
    </script>

</body>
</html>

<!-- Restore Full UI: 1795025426 -->

<!-- Recovery: 1795288801 -->

<!-- Chador UI Fix: 1795289446.5273857 -->

<!-- Chador Logic Fix: 1795290136 -->

<!-- Chador Logic Fix: 1795290230 -->

<!-- Fix 500 and Man Chador: 1795290743.1405842 -->

<!-- Ultimate Fix: 1795375376 -->

<!-- Final Polish: 1795376043 -->

<!-- Ultimate Fix Applied: 1795376887.5564184 -->

<!-- Definitive Fix: 1795378420 -->

<!-- Definitive Fix: 1795380775 -->

<!-- Absolute Final Fix: 1795381593 -->

<!-- Absolute Final Fix v2: 1795454524 -->

<!-- Absolute Final Fix v3: 1795455109 -->

<!-- Chador Report Fix: 1795457633 -->

<!-- Custom Chador UI: 1795458274 -->

<!-- Custom Machine Boxes UI: 1795459076 -->

<!-- Final Financial Fix: 1795460007 -->

<!-- Rebuilt Manual Form: 1795542052 -->

<!-- Change Password Feature: 1795543744 -->

<!-- Fixed Change Pass: 1795544047 -->

<!-- Shift Validation & Sorting Fix: 1795547487 -->

<!-- Allow Submit with None Work: 1795549040 -->

<!-- Toast & Logic Fix: 1795628640 -->

<!-- Final Logic & Toast: 1795629084 -->

<!-- Fix Undefined Error: 1795768848 -->

<!-- Image Compression Fix: 1795773206 -->

<!-- Defect Repair Feature: 1795970975 -->

<!-- Shift Mins & Repair Fix: 1795971924 -->

<!-- Operator Reports & Pass Move Fix: 1795975833 -->

<!-- Repair Inputs Direct Fix: 1796330067 -->
```
