import tkinter as tk
from tkinter import ttk, messagebox
from PIL import Image, ImageTk
import json
import time
import os
import math

SAVE_FILE = "clicker_save.json"
AUTOSAVE_INTERVAL = 10
ANIM_FRAME_MS = 150

state = {
    "clicks": 0,
    "multiplier": 1,
    "autoclickers": 0
}

click_timestamps = []
last_autoclick_time = time.time()

def save_game():
    try:
        with open(SAVE_FILE, "w") as f:
            json.dump(state, f)
        status_label.config(text=f"Saved at {time.strftime('%H:%M:%S')}")
    except Exception as e:
        messagebox.showerror("Save error", str(e))

def load_game():
    if os.path.exists(SAVE_FILE):
        try:
            with open(SAVE_FILE, "r") as f:
                loaded = json.load(f)
            state.update(loaded)
            update_ui()
            status_label.config(text="Loaded saved game")
        except Exception as e:
            messagebox.showerror("Load error", str(e))

def multiplier_cost():
    return 50 * state["multiplier"]

def autoclicker_cost():
    return 100 * (2 ** state["autoclickers"])

def on_sprite_click(event=None):
    state["clicks"] += state["multiplier"]

    now = time.time()
    click_timestamps.append(now)

    cutoff = now - 10
    while click_timestamps and click_timestamps[0] < cutoff:
        click_timestamps.pop(0)

    animate_click_burst()
    update_ui()

def animate_click_burst():
    x = sprite_canvas.winfo_width() // 2
    y = sprite_canvas.winfo_height() // 2
    t = sprite_canvas.create_text(
        x, y - 60, text=f"+{state['multiplier']}", font=("Helvetica", 12, "bold")
    )

    def fade(step=0):
        if step > 8:
            sprite_canvas.delete(t)
            return
        sprite_canvas.move(t, 0, -4)
        sprite_canvas.after(30, lambda: fade(step + 1))

    fade()

def buy_multiplier():
    cost = multiplier_cost()
    if state["clicks"] >= cost:
        state["clicks"] -= cost
        state["multiplier"] += 1
        update_ui()
    else:
        insufficient_feedback()

def buy_autoclicker():
    cost = autoclicker_cost()
    if state["clicks"] >= cost:
        state["clicks"] -= cost
        state["autoclickers"] += 1
        update_ui()
    else:
        insufficient_feedback()

def insufficient_feedback():
    def flash(count=0):
        if count % 2 == 0:
            clicks_label.config(foreground="red")
        else:
            clicks_label.config(foreground="black")

        if count < 4:
            root.after(120, lambda: flash(count + 1))

    flash()

def auto_click_loop():
    global last_autoclick_time
    now = time.time()
    elapsed = now - last_autoclick_time

    if state["autoclickers"] > 0:
        gained = state["autoclickers"] * elapsed
        whole = int(gained)

        if whole > 0:
            state["clicks"] += whole
            for _ in range(whole):
                click_timestamps.append(now)

        update_ui()

    last_autoclick_time = now
    root.after(200, auto_click_loop)

def compute_cps():
    now = time.time()
    cutoff = now - 1

    while click_timestamps and click_timestamps[0] < cutoff:
        click_timestamps.pop(0)

    return len(click_timestamps)

def update_ui():
    clicks_label.config(text=f"{state['clicks']:,}  coins")
    multiplier_label.config(text=f"Multiplier: x{state['multiplier']} (cost: {multiplier_cost():,})")
    autoclicker_label.config(text=f"Autoclickers: {state['autoclickers']} (cost: {autoclicker_cost():,})")
    cps_label.config(text=f"CPS: {compute_cps()}")
    buy_mul_btn.config(state=("normal" if state["clicks"] >= multiplier_cost() else "disabled"))
    buy_auto_btn.config(state=("normal" if state["clicks"] >= autoclicker_cost() else "disabled"))

root = tk.Tk()
root.title("Clicker Game — Bomb Sprite Edition")
root.geometry("720x480")
root.minsize(600, 420)

style = ttk.Style(root)
style.theme_use("clam")

top_frame = ttk.Frame(root, padding=8)
top_frame.pack(side="top", fill="x")

clicks_label = ttk.Label(top_frame, text="0 coins", font=("Helvetica", 18, "bold"))
clicks_label.pack(side="left")

cps_label = ttk.Label(top_frame, text="CPS: 0", font=("Helvetica", 12))
cps_label.pack(side="left", padx=12)

status_label = ttk.Label(top_frame, text="", font=("Helvetica", 10))
status_label.pack(side="right")

main_frame = ttk.Frame(root, padding=8)
main_frame.pack(fill="both", expand=True)

left = ttk.Frame(main_frame)
left.pack(side="left", fill="both", expand=True)

sprite_canvas = tk.Canvas(left, width=300, height=300, highlightthickness=0)
sprite_canvas.pack(expand=True)

bomb_path = "nuclear-bomb-WEK7w4C-600.png"
bomb_img_raw = Image.open(bomb_path)
bomb_img_raw = bomb_img_raw.resize((260, 260), Image.LANCZOS)
bomb_img = ImageTk.PhotoImage(bomb_img_raw)

sprite_img_id = sprite_canvas.create_image(150, 150, image=bomb_img)
sprite_canvas.bind("<Button-1>", on_sprite_click)

right = ttk.Frame(main_frame, width=260)
right.pack(side="right", fill="y", padx=(0, 10))

multiplier_label = ttk.Label(right, text="Multiplier: x1 (cost: 50)", font=("Helvetica", 12))
multiplier_label.pack(pady=6)

buy_mul_btn = ttk.Button(right, text="Buy Multiplier", command=buy_multiplier)
buy_mul_btn.pack(fill="x", padx=6, pady=4)

autoclicker_label = ttk.Label(right, text="Autoclickers: 0 (cost: 100)", font=("Helvetica", 12))
autoclicker_label.pack(pady=6)

buy_auto_btn = ttk.Button(right, text="Buy Autoclicker", command=buy_autoclicker)
buy_auto_btn.pack(fill="x", padx=6, pady=4)

controls_frame = ttk.LabelFrame(right, text="Save / Controls", padding=8)
controls_frame.pack(fill="x", padx=6, pady=(18, 6))

save_btn = ttk.Button(controls_frame, text="Save Now", command=save_game)
save_btn.pack(fill="x", pady=4)

load_btn = ttk.Button(controls_frame, text="Load Save", command=load_game)
load_btn.pack(fill="x", pady=4)

def reset_game():
    if messagebox.askyesno("Reset", "Reset your progress?"):
        state["clicks"] = 0
        state["multiplier"] = 1
        state["autoclickers"] = 0
        update_ui()

reset_btn = ttk.Button(controls_frame, text="Reset", command=reset_game)
reset_btn.pack(fill="x", pady=4)

lower = ttk.Frame(root, padding=6)
lower.pack(side="bottom", fill="x")

instructions = ttk.Label(lower, text="Click the bomb to earn coins. Buy upgrades to increase CPS.")
instructions.pack(side="left")

status_label.pack(side="right")

def periodic_update():
    cps_label.config(text=f"CPS: {compute_cps()}")
    clicks_label.config(text=f"{state['clicks']:,} coins")
    buy_mul_btn.config(state=("normal" if state["clicks"] >= multiplier_cost() else "disabled"))
    buy_auto_btn.config(state=("normal" if state["clicks"] >= autoclicker_cost() else "disabled"))
    root.after(250, periodic_update)

def autosave_loop():
    save_game()
    root.after(AUTOSAVE_INTERVAL * 1000, autosave_loop)

load_game()
auto_click_loop()
periodic_update()
root.after(AUTOSAVE_INTERVAL * 1000, autosave_loop)
root.bind("<space>", lambda e: on_sprite_click())

root.mainloop()
