# facebook-login-from-python-program
from tkinter import *
from tkinter import ttk
from tkinter import messagebox

window = Tk()
window.title("Facebook login")
window.geometry("500x600+350+0")
#---------------------------------------------

fac = LabelFrame(window,bg="blue")
fac.pack(pady=50)
facebook = Label(fac,text="Facebook",font=("Britannic Bold",25,"bold"),bg="blue",fg="white")
facebook.pack(pady=40,padx=40)
#--------------------------------------------


def login_click():
    salfa = []
    for i in range(65,91):
        salfa.append(i)
        
    gmail_id =email_info.get()
    code = password_info.get()
    if gmail_id == "":
        messagebox.showerror("Error","Please Enter Email Id")
    elif gmail_id == "Email":
        messagebox.showerror("Error","Please Enter Email Id")
    elif gmail_id[-10:]!="@gmail.com":
        messagebox.showerror("Invalid email","Please Enter currect email")
    elif code == "":
        messagebox.showerror("Error",'Enter Password')
    elif code == "Password":
        messagebox.showerror("Error","Enter Password")
    
    else:
        Label(window,text="Successfull",font=('',15),fg='green').pack()
        
#--------------------------------------------------------------

def on_enter(e):
    email.delete(0,'end')
def on_enter_p(p):
    password.delete(0,'end')
def on_leave(e):
    if email.get()=="":
        email.insert(0,"Email")
def on_leave1(p):
    if password.get()=="":
        password.insert(0,'Password')
#-------------------------------------------------

email_info = StringVar()
password_info = StringVar()
#-------------------------------------------------

email = Entry(fac,width=30,font=("",12),textvariable=email_info)
email.pack(padx=30,pady=20)
email.insert(0,'Email')
email.bind("<FocusIn>",on_enter)
email.bind("<FocusOut>", on_leave)
#--------------------------------------------------

password = Entry(fac,width=30,font=("",12),textvariable=password_info)
password.pack(padx=30)
password.insert(0,'Password')
password.bind("<FocusIn>",on_enter_p)
password.bind("<FocusOut>", on_leave1)
#------------------------------------------------

login_btn = Button(fac,text="Login",width=30,font=("",11,"bold"),command=login_click)
login_btn.pack(pady=30,padx=20)
#-------------------------------------------------

forget = Label(fac,text="Forget Password?",bg="blue",fg="white",font=("",10,"bold"))
forget.pack(pady=40)
#------------------------------------------------

nott = LabelFrame(window)
nott.pack()
Not_r = Label(nott,text='Not Registered?',font=('',9))
Not_r.grid(row=0,column=0)
creat = Label(nott,text='Create an Account',font=('',9),fg="blue")
creat.grid(row=0,column=1)





window.mainloop()
