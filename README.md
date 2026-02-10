# Calculator-
This is a simple menu-based calculator application built using Python. It performs basic arithmetic operations such as addition, subtraction, multiplication, and division.
import tkinter as tk
import math

BG = "#000000"
BTN = "#0a0a0a"
NEON = "#00f7ff"
FONT = ("Consolas", 18, "bold")

class Calculator:
    def __init__(self):
        self.root = tk.Tk()
        self.root.title("Neon Advanced Calculator")
        self.root.configure(bg=BG)
        self.root.resizable(False, False)

        self.expression = ""

        self.display = tk.Entry(
            self.root,
            font=("Consolas", 24),
            bg=BG,
            fg=NEON,
            bd=0,
            justify="right"
        )
        self.display.grid(row=0, column=0, columnspan=5, pady=10, padx=10)

        self.create_buttons()
        self.root.bind("<Key>", self.key_input)

        self.root.mainloop()

    def create_buttons(self):
        buttons = [
            ("7",1,0),("8",1,1),("9",1,2),("/",1,3),("C",1,4),
            ("4",2,0),("5",2,1),("6",2,2),("*",2,3),("⌫",2,4),
            ("1",3,0),("2",3,1),("3",3,2),("-",3,3),("√",3,4),
            ("0",4,0),(".",4,1),("%",4,2),("+",4,3),("=",4,4),
            ("sin",5,0),("cos",5,1),("tan",5,2),("log",5,3),("^",5,4)
        ]

        for text,row,col in buttons:
            tk.Button(
                self.root,
                text=text,
                font=FONT,
                bg=BTN,
                fg=NEON,
                width=4,
                height=2,
                bd=0,
                command=lambda t=text: self.on_click(t)
            ).grid(row=row, column=col, padx=5, pady=5)

    def on_click(self, value):
        try:
            if value == "C":
                self.expression = ""
            elif value == "⌫":
                self.expression = self.expression[:-1]
            elif value == "=":
                self.expression = str(eval(self.expression))
            elif value == "√":
                self.expression = str(math.sqrt(eval(self.expression)))
            elif value == "sin":
                self.expression = str(math.sin(math.radians(eval(self.expression))))
            elif value == "cos":
                self.expression = str(math.cos(math.radians(eval(self.expression))))
            elif value == "tan":
                self.expression = str(math.tan(math.radians(eval(self.expression))))
            elif value == "log":
                self.expression = str(math.log10(eval(self.expression)))
            elif value == "^":
                self.expression += "**"
            else:
                self.expression += value

            self.display.delete(0, tk.END)
            self.display.insert(tk.END, self.expression)

        except:
            self.display.delete(0, tk.END)
            self.display.insert(tk.END, "Error")
            self.expression = ""

    def key_input(self, event):
        if event.char in "0123456789+-*/.%":
            self.expression += event.char
        elif event.keysym == "Return":
            try:
                self.expression = str(eval(self.expression))
            except:
                self.expression = "Error"
        elif event.keysym == "BackSpace":
            self.expression = self.expression[:-1]

        self.display.delete(0, tk.END)
        self.display.insert(tk.END, self.expression)

if __name__ == "__main__":
    Calculator()
