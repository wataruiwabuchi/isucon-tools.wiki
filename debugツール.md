```
import sys
import os
import pprint
import hashlib
import pickle
from test2 import temp

callstack = []
results = []

def fn(frame, msg, arg):
    if msg == 'call': 
        # Filter as appropriate
        if frame.f_code.co_filename.startswith("/usr"): return fn
        if frame.f_code.co_filename.startswith("<"): return fn
        if frame.f_code.co_filename.startswith("/mnt/c/Users/WATARU/Documents/vscode/python/testenv"): return fn
        print("message:", msg)
        print("Called", frame.f_code.co_name)
        print(frame.f_code.co_filename)
        func_args = {}
        for i in range(frame.f_code.co_argcount):
            name = frame.f_code.co_varnames[i]
            func_args[name] = frame.f_locals[name]
            print("    Argument", name, "is", frame.f_locals[name])
        callstack.append({
            "file_name": frame.f_code.co_filename,
            "func_name": frame.f_code.co_name,
            #"func_args": func_args
            "func_args": hashlib.md5(pickle.dumps(func_args)).hexdigest()
            })

    elif msg == 'return':
        # Filter as appropriate
        if frame.f_code.co_filename.startswith("/usr"): return fn
        if frame.f_code.co_filename.startswith("<"): return fn
        if frame.f_code.co_filename.startswith("/mnt/c/Users/WATARU/Documents/vscode/python/testenv"): return fn
        print("message:", msg)
        print("{} return {}", frame.f_code.co_name, arg)
        func_info = callstack.pop()
        #func_info["return"] = arg
        func_info["return"] = hashlib.md5(pickle.dumps(arg)).hexdigest()
        results.append(func_info)

    return fn


sys.settrace(fn)


def hai(a, b, c):
    print(a, b, c)
    d = hai2()


def hai2():
    e = temp(3)
    return e * 2


# global trace function is invoked here and 
# local trace function is set for fun() 
def fun(): 
    return "GFG"
  
  
# global trace function is invoked here and 
# local trace function is set for check() 
def check(): 
    return fun() 

def temp3():
    assert False

def temp2():
    try:
        temp3()
    except:
        a = 2
    return 3

class TEST:
    def method(self):
        return 2
 
fun()
hai("Hallo", "Welt", "!")
temp2()

a = TEST()
a.method()

pprint.pprint(results)
pprint.pprint(os.getcwd())
```