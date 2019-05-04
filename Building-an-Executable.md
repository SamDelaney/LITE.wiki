Build is done with [Nuitka](http://nuitka.net)


Setup
Install the C compiler

        Download and install mingw64 from [https://sourceforge.net/projects/mingw-w64/](https://sourceforge.net/projects/mingw-w64/)
        Select destination folder to c:\MinGW64
        verify using command `gcc.exe --version`
        Set a environment variable pointing to gcc.exe CC=c:\mingw64bin\gcc.exe

Install Python 3.7 (64 Bits)

        Download and install from [https://www.python.org/downloads/windows](https://www.python.org/downloads/windows)
        Select Windows x86-64 web-based installer or
        Select Windows x86-64 executable installer
        verify using command `python --version`

Install Nuitka

        `pip install nuitka`
        verify using command `nuitka --version`

