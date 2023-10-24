In pwntools, sendline will send all the data and a new "\r\n" (i.e., a return key)

```python
    def sendline(self, line=b''):
        r"""sendline(data)

        Shorthand for ``t.send(data + t.newline)``.
        """

        line = packing._need_bytes(line)

        self.send(line + self.newline)
```

[1] https://github.com/Gallopsled/pwntools/blob/dev/pwnlib/tubes/tube.py#L798