```
import sys
import os
import pprint
import hashlib
import cloudpickle

class Tracer:
    callstack = []
    results = []

    def fn(self, frame, msg, arg):
        if frame.f_code.co_filename.startswith("<"):
            return self.fn
        if frame.f_code.co_filename.startswith("/usr"):
            return self.fn
        if frame.f_code.co_name.startswith("<"):
            return self.fn

        if msg == 'call':
            # Filter as appropriate
            #print("Called", frame.f_code.co_name)
            func_args = {}
            for i in range(frame.f_code.co_argcount):
                name = frame.f_code.co_varnames[i]
                func_args[name] = frame.f_locals[name]
            try:
                self.callstack.append({
                    "file_name": frame.f_code.co_filename,
                    "func_name": frame.f_code.co_name,
                    #"func_args": func_args
                    "func_args": hashlib.md5(cloudpickle.dumps(func_args)).hexdigest()
                })
            except Exception as e:
                self.callstack.append({
                    "file_name": frame.f_code.co_filename,
                    "func_name": frame.f_code.co_name,
                    "func_args": hashlib.md5(cloudpickle.dumps(e)).hexdigest()
                })

        elif msg == 'return':
            # Filter as appropriate
            func_info = self.callstack.pop()
            try:
                func_info["return"] = hashlib.md5(
                    cloudpickle.dumps(arg)).hexdigest()
                self.results.append(func_info)
            except Exception as e:
                func_info["return"] = hashlib.md5(
                    cloudpickle.dumps(e)).hexdigest()
                self.results.append(func_info)

        return self.fn

    def print(self):
        pprint.pprint(self.results)
```