import tkinter as tk
import time
import threading

class FastClickerApp:
    def __init__(self, master):
        self.master = master
        self.master.title("FastClicker")
        self.master.geometry("300x150")

        self.clicks_label = tk.Label(self.master, text="Clicks: 0", font=("Helvetica", 16))
        self.clicks_label.pack(pady=10)

        self.start_button = tk.Button(self.master, text="Start", command=self.start_clicking)
        self.start_button.pack(pady=10)

        self.stop_button = tk.Button(self.master, text="Stop", command=self.stop_clicking, state=tk.DISABLED)
        self.stop_button.pack(pady=10)

        self.clicking = False
        self.click_count = 0

    def start_clicking(self):
        self.clicking = True
        self.start_button.config(state=tk.DISABLED)
        self.stop_button.config(state=tk.NORMAL)
        self.click_count = 0
        self.update_click_count()
        threading.Thread(target=self.click_thread).start()

    def stop_clicking(self):
        self.clicking = False
        self.start_button.config(state=tk.NORMAL)
        self.stop_button.config(state=tk.DISABLED)

    def click_thread(self):
        while self.clicking:
            self.click_count += 1
            self.update_click_count()
            time.sleep(0.01)  # Adjust the sleep time to control click rate

    def update_click_count(self):
        self.clicks_label.config(text=f"Clicks: {self.click_count}")

if __name__ == "__main__":
    root = tk.Tk()
    app = FastClickerApp(root)
    root.mainloop()

