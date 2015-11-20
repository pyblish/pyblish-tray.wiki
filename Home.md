Welcome to the pyblish-tray wiki!

**Dependencies**

- [Python 2.x][]
- [PyQt5][]
- [pyblish][]
- [pyblish-rpc][]
- [pyblish-qml][]

[Python 2.x]: https://python.org
[pyblish]: https://github.com/pyblish/pyblish
[pyblish-rpc]: https://github.com/pyblish/pyblish-rpc
[pyblish-qml]: https://github.com/pyblish/pyblish-qml
[pyblish-win]: https://github.com/pyblish/pyblish-win
[PyQt5]: https://www.riverbankcomputing.com/software/pyqt/intro

<br>
<br>
<br>

### Advanced usage

pyblish-tray is meant to run via the `pythonw` executable, such that it runs without a console window.

```python
pythonw -m pyblish_tray
```

To get a better overview of potential error(s), use the regular `python` executable.

```python
python -m pyblish-tray
```

![image](https://cloud.githubusercontent.com/assets/2152766/11294712/731f99be-8f5d-11e5-8b37-75259bbf8ded.png)

In a distribution such as [pyblish-win][], the dependencies and Python interpreter are included and should be used.

```bash
cd pyblish-win/bin
pythonw.bat -m pyblish_tray
```

In addition, the installer should put a "Pyblish" menu-item which does the same thing and should be used.

<br>
<br>
<br>

### Troubleshoot

For any problems, post on the [forums][]

[forums]: http://forums.pyblish.com.