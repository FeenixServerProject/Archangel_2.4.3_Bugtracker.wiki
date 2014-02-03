My character, Zohophil, on Archangel, I can type there in chat, but my arrows or my WASD wont make him move. After a while (about 10 sec), it crashes with the following fatal error :

==============================================================================
World of WarCraft (build 8606)

Exe:      C:\Users\Vincent\Desktop\World of Warcraft TBC\Wow.exe
Time:     Feb  3, 2014 12:52:49.661 PM
User:     Vincent
Computer: ADMIN-PC
------------------------------------------------------------------------------

This application has encountered a critical error:

ERROR #132 (0x85100084) Fatal Exception
Program:	C:\Users\Vincent\Desktop\World of Warcraft TBC\Wow.exe
Exception:	0xC0000005 (ACCESS_VIOLATION) at 0023:AE8F9E2F

The instruction at "0xAE8F9E2F" referenced memory at "0xAE8F9E2F".
The memory could not be "written".


WoWBuild: 8606
Realm: Archangel [14x] Blizzlike [95.162.33.2:8996]
Local Zone: Orgrimmar
Local Player: Unknown, 00000000000F42B5, (1634.09,-4440.93,15.407)
Add Ons: 
------------------------------------------------------------------------------

----------------------------------------
    x86 Registers
----------------------------------------

EAX=AE8F9E2F  EBX=0018FDD8  ECX=00FFE821  EDX=7CED74EC  ESI=0BD80008
EDI=00008401  EBP=0018FDC4  ESP=0018FDA4  EIP=AE8F9E2F  FLG=00010282
CS =0023      DS =002B      ES =002B      SS =002B      FS =0053      GS =002B


----------------------------------------
    Stack Trace (Manual)
----------------------------------------

Address  Frame    Logical addr  Module

Showing 37/37 threads...

--- Thread ID: 2768 [Current Thread] ---
AE8F9E2F 0018FDC4 0000:00000000 <unknown>
0055F9F5 0018FDF0 0001:0015E9F5 C:\Users\Vincent\Desktop\World of Warcraft TBC\Wow.exe
0055FF41 0018FE18 0001:0015EF41 C:\Users\Vincent\Desktop\World of Warcraft TBC\Wow.exe
0041C873 0018FE5C 0001:0001B873 C:\Users\Vincent\Desktop\World of Warcraft TBC\Wow.exe
0042883C 0018FED4 0001:0002783C C:\Users\Vincent\Desktop\World of Warcraft TBC\Wow.exe
00429D61 0018FEEC 0001:00028D61 C:\Users\Vincent\Desktop\World of Warcraft TBC\Wow.exe
00406898 0018FF88 0001:00005898 C:\Users\Vincent\Desktop\World of Warcraft TBC\Wow.exe
74ED336A 0018FF94 0001:0000336A C:\Windows\syswow64\kernel32.dll
77469F72 0018FFD4 0001:00029F72 C:\Windows\SysWOW64\ntdll.dll
77469F45 0018FFEC 0001:00029F45 C:\Windows\SysWOW64\ntdll.dll

--- Thread ID: 2480 ---
75294498 030CFF24 0001:00013498 C:\Windows\syswow64\KERNELBASE.dll
0065EF34 030CFF80 0001:0025DF34 C:\Users\Vincent\Desktop\World of Warcraft TBC\Wow.exe
0075FDD4 030CFF94 0001:0035EDD4 C:\Users\Vincent\Desktop\World of Warcraft TBC\Wow.exe
77469F72 030CFFD4 0001:00029F72 C:\Windows\SysWOW64\ntdll.dll
77469F45 030CFFEC 0001:00029F45 C:\Windows\SysWOW64\ntdll.dll

--- Thread ID: 5124 ---
74ED1194 042BFF08 0001:00001194 C:\Windows\syswow64\kernel32.dll
74ED1148 042BFF1C 0001:00001148 C:\Windows\syswow64\kernel32.dll

--- Thread ID: 6080 ---
74ED1194 05A8FF18 0001:00001194 C:\Windows\syswow64\kernel32.dll
74ED1148 05A8FF2C 0001:00001148 C:\Windows\syswow64\kernel32.dll
653A373A 05A8FF48 0001:0007273A C:\Windows\system32\atiumdag.dll
65725E05 05A8FF80 0001:003F4E05 C:\Windows\system32\atiumdag.dll
65725DE9 05A8FF88 0001:003F4DE9 C:\Windows\system32\atiumdag.dll
74ED336A 05A8FF94 0001:0000336A C:\Windows\syswow64\kernel32.dll
77469F72 05A8FFD4 0001:00029F72 C:\Windows\SysWOW64\ntdll.dll
77469F45 05A8FFEC 0001:00029F45 C:\Windows\SysWOW64\ntdll.dll

--- Thread ID: 2548 ---
74ED1194 07DAFF18 0001:00001194 C:\Windows\syswow64\kernel32.dll
74ED1148 07DAFF2C 0001:00001148 C:\Windows\syswow64\kernel32.dll
653A373A 07DAFF48 0001:0007273A C:\Windows\system32\atiumdag.dll
65725E05 07DAFF80 0001:003F4E05 C:\Windows\system32\atiumdag.dll
65725DE9 07DAFF88 0001:003F4DE9 C:\Windows\system32\atiumdag.dll
74ED336A 07DAFF94 0001:0000336A C:\Windows\syswow64\kernel32.dll
77469F72 07DAFFD4 0001:00029F72 C:\Windows\SysWOW64\ntdll.dll
77469F45 07DAFFEC 0001:00029F45 C:\Windows\SysWOW64\ntdll.dll

--- Thread ID: 5452 ---
74ED1194 07EAFF18 0001:00001194 C:\Windows\syswow64\kernel32.dll
74ED1148 07EAFF2C 0001:00001148 C:\Windows\syswow64\kernel32.dll
653A373A 07EAFF48 0001:0007273A C:\Windows\system32\atiumdag.dll
65725E05 07EAFF80 0001:003F4E05 C:\Windows\system32\atiumdag.dll
65725DE9 07EAFF88 0001:003F4DE9 C:\Windows\system32\atiumdag.dll
74ED336A 07EAFF94 0001:0000336A C:\Windows\syswow64\kernel32.dll
77469F72 07EAFFD4 0001:00029F72 C:\Windows\SysWOW64\ntdll.dll
77469F45 07EAFFEC 0001:00029F45 C:\Windows\SysWOW64\ntdll.dll

--- Thread ID: 5344 ---
74ED336A 0864FF94 0001:0000336A C:\Windows\syswow64\kernel32.dll
77469F72 0864FFD4 0001:00029F72 C:\Windows\SysWOW64\ntdll.dll
77469F45 0864FFEC 0001:00029F45 C:\Windows\SysWOW64\ntdll.dll

--- Thread ID: 1628 ---
74ED336A 0874FF94 0001:0000336A C:\Windows\syswow64\kernel32.dll
77469F72 0874FFD4 0001:00029F72 C:\Windows\SysWOW64\ntdll.dll
77469F45 0874FFEC 0001:00029F45 C:\Windows\SysWOW64\ntdll.dll

--- Thread ID: 5272 ---
75294498 08C7FB40 0001:00013498 C:\Windows\syswow64\KERNELBASE.dll
00749C3D 08C7FB4C 0001:00348C3D C:\Users\Vincent\Desktop\World of Warcraft TBC\Wow.exe
004584BD 08C7FF6C 0001:000574BD C:\Users\Vincent\Desktop\World of Warcraft TBC\Wow.exe
00645617 08C7FF88 0001:00244617 C:\Users\Vincent\Desktop\World of Warcraft TBC\Wow.exe
74ED336A 08C7FF94 0001:0000336A C:\Windows\syswow64\kernel32.dll
77469F72 08C7FFD4 0001:00029F72 C:\Windows\SysWOW64\ntdll.dll
77469F45 08C7FFEC 0001:00029F45 C:\Windows\SysWOW64\ntdll.dll

--- Thread ID: 3000 ---
74ED1194 08DBFF30 0001:00001194 C:\Windows\syswow64\kernel32.dll
74ED1148 08DBFF44 0001:00001148 C:\Windows\syswow64\kernel32.dll
00649400 08DBFF54 0001:00248400 C:\Users\Vincent\Desktop\World of Warcraft TBC\Wow.exe
00709102 08DBFF6C 0001:00308102 C:\Users\Vincent\Desktop\World of Warcraft TBC\Wow.exe
00645617 08DBFF88 0001:00244617 C:\Users\Vincent\Desktop\World of Warcraft TBC\Wow.exe
74ED336A 08DBFF94 0001:0000336A C:\Windows\syswow64\kernel32.dll
77469F72 08DBFFD4 0001:00029F72 C:\Windows\SysWOW64\ntdll.dll
77469F45 08DBFFEC 0001:00029F45 C:\Windows\SysWOW64\ntdll.dll

--- Thread ID: 3160 ---
74ED336A 08EFFF94 0001:0000336A C:\Windows\syswow64\kernel32.dll
77469F72 08EFFFD4 0001:00029F72 C:\Windows\SysWOW64\ntdll.dll
77469F45 08EFFFEC 0001:00029F45 C:\Windows\SysWOW64\ntdll.dll

--- Thread ID: 5044 ---
74ED336A 0B44FF94 0001:0000336A C:\Windows\syswow64\kernel32.dll
77469F72 0B44FFD4 0001:00029F72 C:\Windows\SysWOW64\ntdll.dll
77469F45 0B44FFEC 0001:00029F45 C:\Windows\SysWOW64\ntdll.dll

--- Thread ID: 1584 ---
74ED336A 0B58FF94 0001:0000336A C:\Windows\syswow64\kernel32.dll
77469F72 0B58FFD4 0001:00029F72 C:\Windows\SysWOW64\ntdll.dll
77469F45 0B58FFEC 0001:00029F45 C:\Windows\SysWOW64\ntdll.dll

--- Thread ID: 5028 ---
75294498 0B6CFF6C 0001:00013498 C:\Windows\syswow64\KERNELBASE.dll
007FDB00 0B6CFF88 0001:003FCB00 C:\Users\Vincent\Desktop\World of Warcraft TBC\Wow.exe
74ED336A 0B6CFF94 0001:0000336A C:\Windows\syswow64\kernel32.dll
77469F72 0B6CFFD4 0001:00029F72 C:\Windows\SysWOW64\ntdll.dll
77469F45 0B6CFFEC 0001:00029F45 C:\Windows\SysWOW64\ntdll.dll

--- Thread ID: 3144 ---
75294498 0B81FF6C 0001:00013498 C:\Windows\syswow64\KERNELBASE.dll
007FDB00 0B81FF88 0001:003FCB00 C:\Users\Vincent\Desktop\World of Warcraft TBC\Wow.exe
74ED336A 0B81FF94 0001:0000336A C:\Windows\syswow64\kernel32.dll
77469F72 0B81FFD4 0001:00029F72 C:\Windows\SysWOW64\ntdll.dll
77469F45 0B81FFEC 0001:00029F45 C:\Windows\SysWOW64\ntdll.dll

--- Thread ID: 4196 ---
74ED1194 0CC5FF24 0001:00001194 C:\Windows\syswow64\kernel32.dll
74ED1148 0CC5FF38 0001:00001148 C:\Windows\syswow64\kernel32.dll
00649400 0CC5FF48 0001:00248400 C:\Users\Vincent\Desktop\World of Warcraft TBC\Wow.exe
00425215 0CC5FF60 0001:00024215 C:\Users\Vincent\Desktop\World of Warcraft TBC\Wow.exe
00425351 0CC5FF6C 0001:00024351 C:\Users\Vincent\Desktop\World of Warcraft TBC\Wow.exe
00645617 0CC5FF88 0001:00244617 C:\Users\Vincent\Desktop\World of Warcraft TBC\Wow.exe
74ED336A 0CC5FF94 0001:0000336A C:\Windows\syswow64\kernel32.dll
77469F72 0CC5FFD4 0001:00029F72 C:\Windows\SysWOW64\ntdll.dll
77469F45 0CC5FFEC 0001:00029F45 C:\Windows\SysWOW64\ntdll.dll

--- Thread ID: 4768 ---
74ED19FC 0CD9FCE8 0001:000019FC C:\Windows\syswow64\kernel32.dll
74ED41D8 0CD9FD04 0001:000041D8 C:\Windows\syswow64\kernel32.dll
00425ACB 0CD9FF5C 0001:00024ACB C:\Users\Vincent\Desktop\World of Warcraft TBC\Wow.exe
00425328 0CD9FF6C 0001:00024328 C:\Users\Vincent\Desktop\World of Warcraft TBC\Wow.exe
00645617 0CD9FF88 0001:00244617 C:\Users\Vincent\Desktop\World of Warcraft TBC\Wow.exe
74ED336A 0CD9FF94 0001:0000336A C:\Windows\syswow64\kernel32.dll
77469F72 0CD9FFD4 0001:00029F72 C:\Windows\SysWOW64\ntdll.dll
77469F45 0CD9FFEC 0001:00029F45 C:\Windows\SysWOW64\ntdll.dll

--- Thread ID: 5056 ---
74ED19FC 0DEDFE9C 0001:000019FC C:\Windows\syswow64\kernel32.dll
7551086A 0DEDFEF0 0001:0001086A C:\Windows\syswow64\USER32.dll
75510B69 0DEDFF0C 0001:00010B69 C:\Windows\syswow64\USER32.dll
006771C8 0DEDFF80 0001:002761C8 C:\Users\Vincent\Desktop\World of Warcraft TBC\Wow.exe
0075FDD4 0DEDFF94 0001:0035EDD4 C:\Users\Vincent\Desktop\World of Warcraft TBC\Wow.exe
77469F72 0DEDFFD4 0001:00029F72 C:\Windows\SysWOW64\ntdll.dll
77469F45 0DEDFFEC 0001:00029F45 C:\Windows\SysWOW64\ntdll.dll

--- Thread ID: 5064 ---
74ED1194 0F03FF08 0001:00001194 C:\Windows\syswow64\kernel32.dll
74ED1148 0F03FF1C 0001:00001148 C:\Windows\syswow64\kernel32.dll

--- Thread ID: 2964 ---
74ED336A 0F37FF94 0001:0000336A C:\Windows\syswow64\kernel32.dll
77469F72 0F37FFD4 0001:00029F72 C:\Windows\SysWOW64\ntdll.dll
77469F45 0F37FFEC 0001:00029F45 C:\Windows\SysWOW64\ntdll.dll

--- Thread ID: 5988 ---
74ED336A 0F51FF94 0001:0000336A C:\Windows\syswow64\kernel32.dll
77469F72 0F51FFD4 0001:00029F72 C:\Windows\SysWOW64\ntdll.dll
77469F45 0F51FFEC 0001:00029F45 C:\Windows\SysWOW64\ntdll.dll

--- Thread ID: 4860 ---
74ED336A 0F8FFF94 0001:0000336A C:\Windows\syswow64\kernel32.dll
77469F72 0F8FFFD4 0001:00029F72 C:\Windows\SysWOW64\ntdll.dll
77469F45 0F8FFFEC 0001:00029F45 C:\Windows\SysWOW64\ntdll.dll

--- Thread ID: 4864 ---
74ED336A 0F9FFF94 0001:0000336A C:\Windows\syswow64\kernel32.dll
77469F72 0F9FFFD4 0001:00029F72 C:\Windows\SysWOW64\ntdll.dll
77469F45 0F9FFFEC 0001:00029F45 C:\Windows\SysWOW64\ntdll.dll

--- Thread ID: 4596 ---
74ED336A 1116FF94 0001:0000336A C:\Windows\syswow64\kernel32.dll
77469F72 1116FFD4 0001:00029F72 C:\Windows\SysWOW64\ntdll.dll
77469F45 1116FFEC 0001:00029F45 C:\Windows\SysWOW64\ntdll.dll

--- Thread ID: 2024 ---
74ED336A 1143FF94 0001:0000336A C:\Windows\syswow64\kernel32.dll
77469F72 1143FFD4 0001:00029F72 C:\Windows\SysWOW64\ntdll.dll
77469F45 1143FFEC 0001:00029F45 C:\Windows\SysWOW64\ntdll.dll

--- Thread ID: 5940 ---
74ED336A 1153FF94 0001:0000336A C:\Windows\syswow64\kernel32.dll
77469F72 1153FFD4 0001:00029F72 C:\Windows\SysWOW64\ntdll.dll
77469F45 1153FFEC 0001:00029F45 C:\Windows\SysWOW64\ntdll.dll

--- Thread ID: 5468 ---
74ED336A 1163FF94 0001:0000336A C:\Windows\syswow64\kernel32.dll
77469F72 1163FFD4 0001:00029F72 C:\Windows\SysWOW64\ntdll.dll
77469F45 1163FFEC 0001:00029F45 C:\Windows\SysWOW64\ntdll.dll

--- Thread ID: 4788 ---
74ED336A 0FB3FF94 0001:0000336A C:\Windows\syswow64\kernel32.dll
77469F72 0FB3FFD4 0001:00029F72 C:\Windows\SysWOW64\ntdll.dll
77469F45 0FB3FFEC 0001:00029F45 C:\Windows\SysWOW64\ntdll.dll

--- Thread ID: 6052 ---
75294498 1233FF50 0001:00013498 C:\Windows\syswow64\KERNELBASE.dll
768AD98D 1233FF78 0001:0002C98D C:\Windows\syswow64\ole32.dll
768AD87A 1233FF88 0001:0002C87A C:\Windows\syswow64\ole32.dll
74ED336A 1233FF94 0001:0000336A C:\Windows\syswow64\kernel32.dll
77469F72 1233FFD4 0001:00029F72 C:\Windows\SysWOW64\ntdll.dll
77469F45 1233FFEC 0001:00029F45 C:\Windows\SysWOW64\ntdll.dll

--- Thread ID: 5896 ---
74ED1194 12CEFF44 0001:00001194 C:\Windows\syswow64\kernel32.dll
74ED1148 12CEFF58 0001:00001148 C:\Windows\syswow64\kernel32.dll
0083544E 12CEFF88 0001:0043444E C:\Users\Vincent\Desktop\World of Warcraft TBC\Wow.exe
74ED336A 12CEFF94 0001:0000336A C:\Windows\syswow64\kernel32.dll
77469F72 12CEFFD4 0001:00029F72 C:\Windows\SysWOW64\ntdll.dll
77469F45 12CEFFEC 0001:00029F45 C:\Windows\SysWOW64\ntdll.dll

--- Thread ID: 3656 ---
74ED19FC 12DEFE9C 0001:000019FC C:\Windows\syswow64\kernel32.dll
7551086A 12DEFEF0 0001:0001086A C:\Windows\syswow64\USER32.dll
75510B69 12DEFF0C 0001:00010B69 C:\Windows\syswow64\USER32.dll
006771C8 12DEFF80 0001:002761C8 C:\Users\Vincent\Desktop\World of Warcraft TBC\Wow.exe
0075FDD4 12DEFF94 0001:0035EDD4 C:\Users\Vincent\Desktop\World of Warcraft TBC\Wow.exe
77469F72 12DEFFD4 0001:00029F72 C:\Windows\SysWOW64\ntdll.dll
77469F45 12DEFFEC 0001:00029F45 C:\Windows\SysWOW64\ntdll.dll

--- Thread ID: 5440 ---
74ED1194 12EEFF44 0001:00001194 C:\Windows\syswow64\kernel32.dll
74ED1148 12EEFF58 0001:00001148 C:\Windows\syswow64\kernel32.dll
0083544E 12EEFF88 0001:0043444E C:\Users\Vincent\Desktop\World of Warcraft TBC\Wow.exe
74ED336A 12EEFF94 0001:0000336A C:\Windows\syswow64\kernel32.dll
77469F72 12EEFFD4 0001:00029F72 C:\Windows\SysWOW64\ntdll.dll
77469F45 12EEFFEC 0001:00029F45 C:\Windows\SysWOW64\ntdll.dll

--- Thread ID: 4940 ---
74ED19FC 12FEFE9C 0001:000019FC C:\Windows\syswow64\kernel32.dll
7551086A 12FEFEF0 0001:0001086A C:\Windows\syswow64\USER32.dll
75510B69 12FEFF0C 0001:00010B69 C:\Windows\syswow64\USER32.dll
006771C8 12FEFF80 0001:002761C8 C:\Users\Vincent\Desktop\World of Warcraft TBC\Wow.exe
0075FDD4 12FEFF94 0001:0035EDD4 C:\Users\Vincent\Desktop\World of Warcraft TBC\Wow.exe
77469F72 12FEFFD4 0001:00029F72 C:\Windows\SysWOW64\ntdll.dll
77469F45 12FEFFEC 0001:00029F45 C:\Windows\SysWOW64\ntdll.dll

--- Thread ID: 2764 ---
74ED1194 139EFF38 0001:00001194 C:\Windows\syswow64\kernel32.dll
74ED1148 139EFF4C 0001:00001148 C:\Windows\syswow64\kernel32.dll
00649400 139EFF5C 0001:00248400 C:\Users\Vincent\Desktop\World of Warcraft TBC\Wow.exe
00424E66 139EFF6C 0001:00023E66 C:\Users\Vincent\Desktop\World of Warcraft TBC\Wow.exe
00645617 139EFF88 0001:00244617 C:\Users\Vincent\Desktop\World of Warcraft TBC\Wow.exe
74ED336A 139EFF94 0001:0000336A C:\Windows\syswow64\kernel32.dll
77469F72 139EFFD4 0001:00029F72 C:\Windows\SysWOW64\ntdll.dll
77469F45 139EFFEC 0001:00029F45 C:\Windows\SysWOW64\ntdll.dll

--- Thread ID: 2788 ---
74ED336A 13B2FF94 0001:0000336A C:\Windows\syswow64\kernel32.dll
77469F72 13B2FFD4 0001:00029F72 C:\Windows\SysWOW64\ntdll.dll
77469F45 13B2FFEC 0001:00029F45 C:\Windows\SysWOW64\ntdll.dll

--- Thread ID: 2280 ---
75294498 1521FF6C 0001:00013498 C:\Windows\syswow64\KERNELBASE.dll
007FDB00 1521FF88 0001:003FCB00 C:\Users\Vincent\Desktop\World of Warcraft TBC\Wow.exe
74ED336A 1521FF94 0001:0000336A C:\Windows\syswow64\kernel32.dll
77469F72 1521FFD4 0001:00029F72 C:\Windows\SysWOW64\ntdll.dll
77469F45 1521FFEC 0001:00029F45 C:\Windows\SysWOW64\ntdll.dll

--- Thread ID: 1576 ---
74ED19FC 2128FE9C 0001:000019FC C:\Windows\syswow64\kernel32.dll
7551086A 2128FEF0 0001:0001086A C:\Windows\syswow64\USER32.dll
75510B69 2128FF0C 0001:00010B69 C:\Windows\syswow64\USER32.dll
006771C8 2128FF80 0001:002761C8 C:\Users\Vincent\Desktop\World of Warcraft TBC\Wow.exe
0075FDD4 2128FF94 0001:0035EDD4 C:\Users\Vincent\Desktop\World of Warcraft TBC\Wow.exe
77469F72 2128FFD4 0001:00029F72 C:\Windows\SysWOW64\ntdll.dll
77469F45 2128FFEC 0001:00029F45 C:\Windows\SysWOW64\ntdll.dll

----------------------------------------
    Stack Trace (Using DBGHELP.DLL)
----------------------------------------

Showing 37/37 threads...

--- Thread ID: 2768 [Current Thread] ---
AE8F9E2F <unknown module> <unknown symbol>+0 (0x7CED74EC,0x00008401,0x00FFE821,0x0018FDD8)
0055F483 Wow.exe      <unknown symbol>+0 (0x00000000,0x00000000,0x00000000,0x00000000)

--- Thread ID: 2480 ---
75294498 KERNELBASE.dll Sleep+15 (0x00000064,0x00000000,0x031B12C8,0x031B1290)
0065EF34 Wow.exe      <unknown symbol>+0 (0x00000000,0x74ED336A,0x031B12C8,0x030CFFD4)
0075FDD4 Wow.exe      <unknown symbol>+0 (0x031B12C8,0x74A12E7A,0x00000000,0x00000000)
77469F72 ntdll.dll    RtlInitializeExceptionChain+99 (0x0075FD55,0x031B12C8,0x00000000,0x00000000)
77469F45 ntdll.dll    RtlInitializeExceptionChain+54 (0x00650068,0x0065006D,0x005C0073,0x00650041)
0074005C Wow.exe      <unknown symbol>+0 (0x00000000,0x00000000,0x00000000,0x00000000)

--- Thread ID: 5124 ---
74ED1194 kernel32.dll WaitForSingleObjectEx+67 (0x000021BC,0xFFFFFFFF,0x00000000,0x00000000)
74ED1148 kernel32.dll WaitForSingleObject+18 (0x000021BC,0xFFFFFFFF,0x031B4950,0x00000000)
0065D313 Wow.exe      <unknown symbol>+0 (0x00000000,0x00000000,0x00000000,0x00000000)

--- Thread ID: 6080 ---
74ED1194 kernel32.dll WaitForSingleObjectEx+67 (0x00002214,0xFFFFFFFF,0x00000000,0x05A8FF48)
74ED1148 kernel32.dll WaitForSingleObject+18 (0x00002214,0xFFFFFFFF,0x00000000,0x00000000)
653A373A atiumdag.dll XdxInitXopServices+153546 (0x056E4758,0xFAFF9298,0x00000000,0x00000000)
65725E05 atiumdag.dll XdxInitXopServices+3833493 (0x05A8FF94,0x74ED336A,0x055909F0,0x05A8FFD4)
65725DE9 atiumdag.dll XdxInitXopServices+3833465 (0x055909F0,0x05A8FFD4,0x77469F72,0x055909F0)
74ED336A kernel32.dll BaseThreadInitThunk+18 (0x055909F0,0x72052E7A,0x00000000,0x00000000)
77469F72 ntdll.dll    RtlInitializeExceptionChain+99 (0x65725D71,0x055909F0,0x00000000,0x00000000)
77469F45 ntdll.dll    RtlInitializeExceptionChain+54 (0x65725D71,0x055909F0,0x00000000,0x00000000)

--- Thread ID: 2548 ---
74ED1194 kernel32.dll WaitForSingleObjectEx+67 (0x00002224,0xFFFFFFFF,0x00000000,0x07DAFF48)
74ED1148 kernel32.dll WaitForSingleObject+18 (0x00002224,0xFFFFFFFF,0x00000000,0x00000000)
653A373A atiumdag.dll XdxInitXopServices+153546 (0x056E477C,0xF88D9298,0x00000000,0x00000000)
65725E05 atiumdag.dll XdxInitXopServices+3833493 (0x07DAFF94,0x74ED336A,0x05590C10,0x07DAFFD4)
65725DE9 atiumdag.dll XdxInitXopServices+3833465 (0x05590C10,0x07DAFFD4,0x77469F72,0x05590C10)
74ED336A kernel32.dll BaseThreadInitThunk+18 (0x05590C10,0x70772E7A,0x00000000,0x00000000)
77469F72 ntdll.dll    RtlInitializeExceptionChain+99 (0x65725D71,0x05590C10,0x00000000,0x00000000)
77469F45 ntdll.dll    RtlInitializeExceptionChain+54 (0x65725D71,0x05590C10,0x00000000,0x00000000)

--- Thread ID: 5452 ---
74ED1194 kernel32.dll WaitForSingleObjectEx+67 (0x00002234,0xFFFFFFFF,0x00000000,0x07EAFF48)
74ED1148 kernel32.dll WaitForSingleObject+18 (0x00002234,0xFFFFFFFF,0x00000000,0x00000000)
653A373A atiumdag.dll XdxInitXopServices+153546 (0x056E47A0,0xF8BD9298,0x00000000,0x00000000)
65725E05 atiumdag.dll XdxInitXopServices+3833493 (0x07EAFF94,0x74ED336A,0x05592500,0x07EAFFD4)
65725DE9 atiumdag.dll XdxInitXopServices+3833465 (0x05592500,0x07EAFFD4,0x77469F72,0x05592500)
74ED336A kernel32.dll BaseThreadInitThunk+18 (0x05592500,0x70472E7A,0x00000000,0x00000000)
77469F72 ntdll.dll    RtlInitializeExceptionChain+99 (0x65725D71,0x05592500,0x00000000,0x00000000)
77469F45 ntdll.dll    RtlInitializeExceptionChain+54 (0x65725D71,0x05592500,0x00000000,0x27BC7CB6)

--- Thread ID: 5344 ---
74ED336A kernel32.dll BaseThreadInitThunk+18 (0x01063628,0x7FC92E7A,0x00000000,0x00000000)
77469F72 ntdll.dll    RtlInitializeExceptionChain+99 (0x77483E85,0x01063628,0x00000000,0x00000000)
77469F45 ntdll.dll    RtlInitializeExceptionChain+54 (0x77483E85,0x01063628,0x00000000,0x00000000)

--- Thread ID: 1628 ---
74ED336A kernel32.dll BaseThreadInitThunk+18 (0x0106CB90,0x7FD92E7A,0x00000000,0x00000000)
77469F72 ntdll.dll    RtlInitializeExceptionChain+99 (0x77482E65,0x0106CB90,0x00000000,0x00000000)
77469F45 ntdll.dll    RtlInitializeExceptionChain+54 (0x77482E65,0x0106CB90,0x00000000,0xFF1A130B)

--- Thread ID: 5272 ---
75294498 KERNELBASE.dll Sleep+15 (0x00000001,0x08C7FF6C,0x004584BD,0x00000001)
00749C3D Wow.exe      <unknown symbol>+0 (0x00000001,0x00000000,0x004582E0,0x00001498)
004584BD Wow.exe      <unknown symbol>+0 (0x00000000,0x00000000,0x00000000,0x044C8768)
00645617 Wow.exe      <unknown symbol>+0 (0x00002280,0x08C7FFD4,0x77469F72,0x044C8768)
74ED336A kernel32.dll BaseThreadInitThunk+18 (0x044C8768,0x7F6A2E7A,0x00000000,0x00000000)
77469F72 ntdll.dll    RtlInitializeExceptionChain+99 (0x006455E0,0x044C8768,0x00000000,0x00000000)
77469F45 ntdll.dll    RtlInitializeExceptionChain+54 (0x006455E0,0x044C8768,0x00000000,0x00000000)

--- Thread ID: 3000 ---
74ED1194 kernel32.dll WaitForSingleObjectEx+67 (0x0000215C,0xFFFFFFFF,0x00000000,0x08DBFF54)
74ED1148 kernel32.dll WaitForSingleObject+18 (0x0000215C,0xFFFFFFFF,0x08DBFF6C,0x00709102)
00649400 Wow.exe      <unknown symbol>+0 (0xFFFFFFFF,0x00000BB8,0x00E1E060,0x007090A0)
00709102 Wow.exe      <unknown symbol>+0 (0x00E1E060,0x00000000,0x00000000,0x044C9EE8)
00645617 Wow.exe      <unknown symbol>+0 (0x00002284,0x08DBFFD4,0x77469F72,0x044C9EE8)
74ED336A kernel32.dll BaseThreadInitThunk+18 (0x044C9EE8,0x7F762E7A,0x00000000,0x00000000)
77469F72 ntdll.dll    RtlInitializeExceptionChain+99 (0x006455E0,0x044C9EE8,0x00000000,0x00000000)
77469F45 ntdll.dll    RtlInitializeExceptionChain+54 (0x006455E0,0x044C9EE8,0x00000000,0x00000000)

--- Thread ID: 3160 ---
74ED336A kernel32.dll BaseThreadInitThunk+18 (0x010642B8,0x7F422E7A,0x00000000,0x00000000)
77469F72 ntdll.dll    RtlInitializeExceptionChain+99 (0x77483E85,0x010642B8,0x00000000,0x00000000)
77469F45 ntdll.dll    RtlInitializeExceptionChain+54 (0x77483E85,0x010642B8,0x00000000,0x28E5A305)

--- Thread ID: 5044 ---
74ED336A kernel32.dll BaseThreadInitThunk+18 (0x00000000,0x7CE92E7A,0x00000000,0x00000000)
77469F72 ntdll.dll    RtlInitializeExceptionChain+99 (0x77487151,0x00000000,0x00000000,0x00000000)
77469F45 ntdll.dll    RtlInitializeExceptionChain+54 (0x77487151,0x00000000,0x00000000,0x00000000)

--- Thread ID: 1584 ---
74ED336A kernel32.dll BaseThreadInitThunk+18 (0x00000000,0x7CF52E7A,0x00000000,0x00000000)
77469F72 ntdll.dll    RtlInitializeExceptionChain+99 (0x7247A3E0,0x00000000,0x00000000,0x00000000)
77469F45 ntdll.dll    RtlInitializeExceptionChain+54 (0x7247A3E0,0x00000000,0x00000000,0x00000000)

--- Thread ID: 5028 ---
75294498 KERNELBASE.dll Sleep+15 (0x0000000A,0x008020C5,0x0000000A,0x00000000)
007FDB00 Wow.exe      <unknown symbol>+0 (0x0AA37FA8,0x0B6CFFD4,0x77469F72,0x0AA37FA8)
74ED336A kernel32.dll BaseThreadInitThunk+18 (0x0AA37FA8,0x7CC12E7A,0x00000000,0x00000000)
77469F72 ntdll.dll    RtlInitializeExceptionChain+99 (0x00802057,0x0AA37FA8,0x00000000,0x00000000)
77469F45 ntdll.dll    RtlInitializeExceptionChain+54 (0x00802057,0x0AA37FA8,0x00000000,0x00000000)

--- Thread ID: 3144 ---
75294498 KERNELBASE.dll Sleep+15 (0x0000000A,0x008020C5,0x0000000A,0x00000000)
007FDB00 Wow.exe      <unknown symbol>+0 (0x0AA27FA8,0x0B81FFD4,0x77469F72,0x0AA27FA8)
74ED336A kernel32.dll BaseThreadInitThunk+18 (0x0AA27FA8,0x7C2C2E7A,0x00000000,0x00000000)
77469F72 ntdll.dll    RtlInitializeExceptionChain+99 (0x00802057,0x0AA27FA8,0x00000000,0x00000000)
77469F45 ntdll.dll    RtlInitializeExceptionChain+54 (0x00802057,0x0AA27FA8,0x00000000,0x6B7787A9)

--- Thread ID: 4196 ---
74ED1194 kernel32.dll WaitForSingleObjectEx+67 (0x00002334,0x000003E8,0x00000000,0x0CC5FF48)
74ED1148 kernel32.dll WaitForSingleObject+18 (0x00002334,0x000003E8,0x0CC5FF60,0x00425215)
00649400 Wow.exe      <unknown symbol>+0 (0x000003E8,0x0BD7C818,0x00425340,0x00001064)
00425215 Wow.exe      <unknown symbol>+0 (0x00000000,0x0CC5FF88,0x00645617,0x0BD7C818)
00425351 Wow.exe      <unknown symbol>+0 (0x0BD7C818,0x00000000,0x00000000,0x0BD6F688)
00645617 Wow.exe      <unknown symbol>+0 (0x000023D4,0x0CC5FFD4,0x77469F72,0x0BD6F688)
74ED336A kernel32.dll BaseThreadInitThunk+18 (0x0BD6F688,0x7B682E7A,0x00000000,0x00000000)
77469F72 ntdll.dll    RtlInitializeExceptionChain+99 (0x006455E0,0x0BD6F688,0x00000000,0x00000000)
77469F45 ntdll.dll    RtlInitializeExceptionChain+54 (0x006455E0,0x0BD6F688,0x00000000,0x00000000)

--- Thread ID: 4768 ---
74ED19FC kernel32.dll WaitForMultipleObjectsEx+142 (0x00000002,0x7EFDE000,0x00000000,0x000001F4)
74ED41D8 kernel32.dll WaitForMultipleObjects+24 (0x00000002,0x0CD9FE28,0x00000000,0x000001F4)
00425ACB Wow.exe      <unknown symbol>+0 (0x00425360,0x0042536B,0x0CD9FF88,0x00645617)
00425328 Wow.exe      <unknown symbol>+0 (0x0BD7C808,0x00000000,0x00000000,0x0BD6F6A8)
00645617 Wow.exe      <unknown symbol>+0 (0x000023D8,0x0CD9FFD4,0x77469F72,0x0BD6F6A8)
74ED336A kernel32.dll BaseThreadInitThunk+18 (0x0BD6F6A8,0x7B742E7A,0x00000000,0x00000000)
77469F72 ntdll.dll    RtlInitializeExceptionChain+99 (0x006455E0,0x0BD6F6A8,0x00000000,0x00000000)
77469F45 ntdll.dll    RtlInitializeExceptionChain+54 (0x006455E0,0x0BD6F6A8,0x00000000,0x9190000B)

--- Thread ID: 5056 ---
74ED19FC kernel32.dll WaitForMultipleObjectsEx+142 (0x00000003,0x7EFDE000,0x00000000,0xFFFFFFFF)
7551086A USER32.dll   PeekMessageW+688 (0x000023EC,0x0DEDFF34,0xFFFFFFFF,0x00000000)
75510B69 USER32.dll   MsgWaitForMultipleObjects+31 (0x00000002,0x0DEDFF34,0x00000000,0xFFFFFFFF)
006771C8 Wow.exe      <unknown symbol>+0 (0x00000000,0x74ED336A,0x0B92C848,0x0DEDFFD4)
0075FDD4 Wow.exe      <unknown symbol>+0 (0x0B92C848,0x7A402E7A,0x00000000,0x00000000)
77469F72 ntdll.dll    RtlInitializeExceptionChain+99 (0x0075FD55,0x0B92C848,0x00000000,0x00000000)
77469F45 ntdll.dll    RtlInitializeExceptionChain+54 (0x0075FD55,0x0B92C848,0x00000000,0x00000000)

--- Thread ID: 5064 ---
74ED1194 kernel32.dll WaitForSingleObjectEx+67 (0x000023F0,0xFFFFFFFF,0x00000000,0x00000000)
74ED1148 kernel32.dll WaitForSingleObject+18 (0x000023F0,0xFFFFFFFF,0x0B92E138,0x00000000)
0065D313 Wow.exe      <unknown symbol>+0 (0x00000000,0x00000000,0x00000000,0x00000000)

--- Thread ID: 2964 ---
74ED336A kernel32.dll BaseThreadInitThunk+18 (0x010642B8,0x789A2E7A,0x00000000,0x00000000)
77469F72 ntdll.dll    RtlInitializeExceptionChain+99 (0x77483E85,0x010642B8,0x00000000,0x00000000)
77469F45 ntdll.dll    RtlInitializeExceptionChain+54 (0x77483E85,0x010642B8,0x00000000,0x0000D802)

--- Thread ID: 5988 ---
74ED336A kernel32.dll BaseThreadInitThunk+18 (0x010EC280,0x78FC2E7A,0x00000000,0x00000000)
77469F72 ntdll.dll    RtlInitializeExceptionChain+99 (0x77483E85,0x010EC280,0x00000000,0x00000000)
77469F45 ntdll.dll    RtlInitializeExceptionChain+54 (0x77483E85,0x010EC280,0x00000000,0x00000000)

--- Thread ID: 4860 ---
74ED336A kernel32.dll BaseThreadInitThunk+18 (0x010EC280,0x78222E7A,0x00000000,0x00000000)
77469F72 ntdll.dll    RtlInitializeExceptionChain+99 (0x77483E85,0x010EC280,0x00000000,0x00000000)
77469F45 ntdll.dll    RtlInitializeExceptionChain+54 (0x77483E85,0x010EC280,0x00000000,0x00000000)

--- Thread ID: 4864 ---
74ED336A kernel32.dll BaseThreadInitThunk+18 (0x010642B8,0x78322E7A,0x00000000,0x00000000)
77469F72 ntdll.dll    RtlInitializeExceptionChain+99 (0x77483E85,0x010642B8,0x00000000,0x00000000)
77469F45 ntdll.dll    RtlInitializeExceptionChain+54 (0x77483E85,0x010642B8,0x00000000,0x00000000)

--- Thread ID: 4596 ---
74ED336A kernel32.dll BaseThreadInitThunk+18 (0x010642B8,0x66BB2E7A,0x00000000,0x00000000)
77469F72 ntdll.dll    RtlInitializeExceptionChain+99 (0x77483E85,0x010642B8,0x00000000,0x00000000)
77469F45 ntdll.dll    RtlInitializeExceptionChain+54 (0x77483E85,0x010642B8,0x00000000,0x00000000)

--- Thread ID: 2024 ---
74ED336A kernel32.dll BaseThreadInitThunk+18 (0x010642B8,0x66EE2E7A,0x00000000,0x00000000)
77469F72 ntdll.dll    RtlInitializeExceptionChain+99 (0x77483E85,0x010642B8,0x00000000,0x00000000)
77469F45 ntdll.dll    RtlInitializeExceptionChain+54 (0x77483E85,0x010642B8,0x00000000,0x00000000)

--- Thread ID: 5940 ---
74ED336A kernel32.dll BaseThreadInitThunk+18 (0x010642B8,0x66FE2E7A,0x00000000,0x00000000)
77469F72 ntdll.dll    RtlInitializeExceptionChain+99 (0x77483E85,0x010642B8,0x00000000,0x00000000)
77469F45 ntdll.dll    RtlInitializeExceptionChain+54 (0x77483E85,0x010642B8,0x00000000,0x00000000)

--- Thread ID: 5468 ---
74ED336A kernel32.dll BaseThreadInitThunk+18 (0x010642B8,0x66CE2E7A,0x00000000,0x00000000)
77469F72 ntdll.dll    RtlInitializeExceptionChain+99 (0x77483E85,0x010642B8,0x00000000,0x00000000)
77469F45 ntdll.dll    RtlInitializeExceptionChain+54 (0x77483E85,0x010642B8,0x00000000,0x12F0EAF7)

--- Thread ID: 4788 ---
74ED336A kernel32.dll BaseThreadInitThunk+18 (0x010EC280,0x781E2E7A,0x00000000,0x00000000)
77469F72 ntdll.dll    RtlInitializeExceptionChain+99 (0x77483E85,0x010EC280,0x00000000,0x00000000)
77469F45 ntdll.dll    RtlInitializeExceptionChain+54 (0x77483E85,0x010EC280,0x00000000,0x00000000)

--- Thread ID: 6052 ---
75294498 KERNELBASE.dll Sleep+15 (0x0000EA60,0x0110B688,0x768ACD48,0x00000000)
768AD98D ole32.dll    CoGetTreatAsClass+12894 (0x00000000,0x00000000,0x1233FF94,0x74ED336A)
768AD87A ole32.dll    CoGetTreatAsClass+12619 (0x0110B688,0x1233FFD4,0x77469F72,0x0110B688)
74ED336A kernel32.dll BaseThreadInitThunk+18 (0x0110B688,0x659E2E7A,0x00000000,0x00000000)
77469F72 ntdll.dll    RtlInitializeExceptionChain+99 (0x768AD864,0x0110B688,0x00000000,0x00000000)
77469F45 ntdll.dll    RtlInitializeExceptionChain+54 (0x768AD864,0x0110B688,0x00000000,0x00000000)

--- Thread ID: 5896 ---
74ED1194 kernel32.dll WaitForSingleObjectEx+67 (0x00002608,0xFFFFFFFF,0x00000000,0x12CEFF88)
74ED1148 kernel32.dll WaitForSingleObject+18 (0x00002608,0xFFFFFFFF,0x0E8A6A24,0x007FDC2B)
0083544E Wow.exe      <unknown symbol>+0 (0x0E8A6A24,0x12CEFFD4,0x77469F72,0x0E8A6A24)
74ED336A kernel32.dll BaseThreadInitThunk+18 (0x0E8A6A24,0x65632E7A,0x00000000,0x00000000)
77469F72 ntdll.dll    RtlInitializeExceptionChain+99 (0x00802057,0x0E8A6A24,0x00000000,0x00000000)
77469F45 ntdll.dll    RtlInitializeExceptionChain+54 (0x00802057,0x0E8A6A24,0x00000000,0x00000000)

--- Thread ID: 3656 ---
74ED19FC kernel32.dll WaitForMultipleObjectsEx+142 (0x00000003,0x7EFDE000,0x00000000,0xFFFFFFFF)
7551086A USER32.dll   PeekMessageW+688 (0x00002620,0x12DEFF34,0xFFFFFFFF,0x00000000)
75510B69 USER32.dll   MsgWaitForMultipleObjects+31 (0x00000002,0x12DEFF34,0x00000000,0xFFFFFFFF)
006771C8 Wow.exe      <unknown symbol>+0 (0x00000000,0x74ED336A,0x0B92DD28,0x12DEFFD4)
0075FDD4 Wow.exe      <unknown symbol>+0 (0x0B92DD28,0x65732E7A,0x00000000,0x00000000)
77469F72 ntdll.dll    RtlInitializeExceptionChain+99 (0x0075FD55,0x0B92DD28,0x00000000,0x00000000)
77469F45 ntdll.dll    RtlInitializeExceptionChain+54 (0x0075FD55,0x0B92DD28,0x00000000,0x00000000)

--- Thread ID: 5440 ---
74ED1194 kernel32.dll WaitForSingleObjectEx+67 (0x0000262C,0xFFFFFFFF,0x00000000,0x12EEFF88)
74ED1148 kernel32.dll WaitForSingleObject+18 (0x0000262C,0xFFFFFFFF,0x0E894424,0x007FDC2B)
0083544E Wow.exe      <unknown symbol>+0 (0x0E894424,0x12EEFFD4,0x77469F72,0x0E894424)
74ED336A kernel32.dll BaseThreadInitThunk+18 (0x0E894424,0x65432E7A,0x00000000,0x00000000)
77469F72 ntdll.dll    RtlInitializeExceptionChain+99 (0x00802057,0x0E894424,0x00000000,0x00000000)
77469F45 ntdll.dll    RtlInitializeExceptionChain+54 (0x00802057,0x0E894424,0x00000000,0x00000000)

--- Thread ID: 4940 ---
74ED19FC kernel32.dll WaitForMultipleObjectsEx+142 (0x00000003,0x7EFDE000,0x00000000,0xFFFFFFFF)
7551086A USER32.dll   PeekMessageW+688 (0x0000264C,0x12FEFF34,0xFFFFFFFF,0x00000000)
75510B69 USER32.dll   MsgWaitForMultipleObjects+31 (0x00000002,0x12FEFF34,0x00000000,0xFFFFFFFF)
006771C8 Wow.exe      <unknown symbol>+0 (0x00000000,0x74ED336A,0x0B92CEA8,0x12FEFFD4)
0075FDD4 Wow.exe      <unknown symbol>+0 (0x0B92CEA8,0x65532E7A,0x00000000,0x00000000)
77469F72 ntdll.dll    RtlInitializeExceptionChain+99 (0x0075FD55,0x0B92CEA8,0x00000000,0x00000000)
77469F45 ntdll.dll    RtlInitializeExceptionChain+54 (0x0075FD55,0x0B92CEA8,0x00000000,0x00905A4D)

--- Thread ID: 2764 ---
74ED1194 kernel32.dll WaitForSingleObjectEx+67 (0x00002504,0x00000064,0x00000000,0x139EFF5C)
74ED1148 kernel32.dll WaitForSingleObject+18 (0x00002504,0x00000064,0x139EFF6C,0x00424E66)
00649400 Wow.exe      <unknown symbol>+0 (0x00000064,0x00424E50,0x139EFF88,0x00645617)
00424E66 Wow.exe      <unknown symbol>+0 (0x0EAA4450,0x00000000,0x00000000,0x0EA9FB48)
00645617 Wow.exe      <unknown symbol>+0 (0x00002604,0x139EFFD4,0x77469F72,0x0EA9FB48)
74ED336A kernel32.dll BaseThreadInitThunk+18 (0x0EA9FB48,0x64332E7A,0x00000000,0x00000000)
77469F72 ntdll.dll    RtlInitializeExceptionChain+99 (0x006455E0,0x0EA9FB48,0x00000000,0x00000000)
77469F45 ntdll.dll    RtlInitializeExceptionChain+54 (0x006455E0,0x0EA9FB48,0x00000000,0x00000000)

--- Thread ID: 2788 ---
74ED336A kernel32.dll BaseThreadInitThunk+18 (0x11252098,0x641F2E7A,0x00000000,0x00000000)
77469F72 ntdll.dll    RtlInitializeExceptionChain+99 (0x721762EE,0x11252098,0x00000000,0x00000000)
77469F45 ntdll.dll    RtlInitializeExceptionChain+54 (0x721762EE,0x11252098,0x00000000,0x00006000)

--- Thread ID: 2280 ---
75294498 KERNELBASE.dll Sleep+15 (0x0000000A,0x008020C5,0x0000000A,0x00000000)
007FDB00 Wow.exe      <unknown symbol>+0 (0x0C847FA8,0x1521FFD4,0x77469F72,0x0C847FA8)
74ED336A kernel32.dll BaseThreadInitThunk+18 (0x0C847FA8,0x628C2E7A,0x00000000,0x00000000)
77469F72 ntdll.dll    RtlInitializeExceptionChain+99 (0x00802057,0x0C847FA8,0x00000000,0x00000000)
77469F45 ntdll.dll    RtlInitializeExceptionChain+54 (0x00802057,0x0C847FA8,0x00000000,0x00100411)

--- Thread ID: 1576 ---
74ED19FC kernel32.dll WaitForMultipleObjectsEx+142 (0x00000003,0x7EFDE000,0x00000000,0xFFFFFFFF)
7551086A USER32.dll   PeekMessageW+688 (0x00002754,0x2128FF34,0xFFFFFFFF,0x00000000)
75510B69 USER32.dll   MsgWaitForMultipleObjects+31 (0x00000002,0x2128FF34,0x00000000,0xFFFFFFFF)
006771C8 Wow.exe      <unknown symbol>+0 (0x00000000,0x74ED336A,0x13DBE858,0x2128FFD4)
0075FDD4 Wow.exe      <unknown symbol>+0 (0x13DBE858,0x56852E7A,0x00000000,0x00000000)
77469F72 ntdll.dll    RtlInitializeExceptionChain+99 (0x0075FD55,0x13DBE858,0x00000000,0x00000000)
77469F45 ntdll.dll    RtlInitializeExceptionChain+54 (0x0075FD55,0x13DBE858,0x00000000,0x735BDCE8)


----------------------------------------
    Loaded Modules
----------------------------------------

0x00400000 - 0x00EC8000  C:\Users\Vincent\Desktop\World of Warcraft TBC\Wow.exe
0x10000000 - 0x10069000  C:\Users\Vincent\Desktop\World of Warcraft TBC\DivxDecoder.dll
0x61230000 - 0x61317000  C:\Windows\system32\DDRAW.dll
0x62B70000 - 0x62C85000  C:\Users\Vincent\Desktop\World of Warcraft TBC\dbghelp.dll
0x64E90000 - 0x65322000  C:\Windows\system32\atiumdva.dll
0x65330000 - 0x6592E000  C:\Windows\system32\atiumdag.dll
0x65930000 - 0x65A16000  C:\Windows\system32\aticfx32.dll
0x66140000 - 0x6614B000  C:\Windows\system32\atiu9pag.dll
0x66170000 - 0x663B0000  C:\Windows\system32\msi.dll
0x663B0000 - 0x66429000  C:\Windows\system32\mscms.dll
0x664B0000 - 0x66673000  C:\Windows\system32\d3d9.dll
0x666D0000 - 0x6674B000  C:\Windows\AppPatch\AcSpecfc.DLL
0x68460000 - 0x68466000  C:\Windows\system32\d3d8thk.dll
0x68490000 - 0x68496000  C:\Windows\system32\DCIMAN32.dll
0x684A0000 - 0x684C2000  C:\Windows\system32\GLU32.dll
0x684D0000 - 0x68598000  C:\Windows\system32\OPENGL32.dll
0x6CD30000 - 0x6CD38000  C:\Windows\System32\winrnr.dll
0x6CD40000 - 0x6CD52000  C:\Windows\system32\pnrpnsp.dll
0x6CD60000 - 0x6CD70000  C:\Windows\system32\napinsp.dll
0x6CD70000 - 0x6CD80000  C:\Windows\System32\nlaapi.dll
0x6EC30000 - 0x6EC68000  C:\Windows\System32\fwpuclnt.dll
0x6ECE0000 - 0x6ECED000  C:\Windows\system32\dhcpcsvc6.DLL
0x6ECF0000 - 0x6ED02000  C:\Windows\system32\dhcpcsvc.DLL
0x6ED10000 - 0x6ED16000  C:\Windows\system32\rasadhlp.dll
0x6EDA0000 - 0x6EDC1000  C:\Windows\system32\ntmarta.dll
0x6EDD0000 - 0x6EE14000  C:\Windows\system32\DNSAPI.dll
0x70170000 - 0x701A6000  C:\Windows\system32\AUDIOSES.DLL
0x701B0000 - 0x701E9000  C:\Windows\System32\MMDevApi.dll
0x71350000 - 0x71445000  C:\Windows\System32\PROPSYS.dll
0x71AD0000 - 0x71AD4000  C:\Windows\system32\api-ms-win-downlevel-shlwapi-l2-1-0.dll
0x71D60000 - 0x71D73000  C:\Windows\system32\dwmapi.dll
0x71D80000 - 0x71D94000  C:\Windows\system32\MSACM32.dll
0x71DA0000 - 0x71E20000  C:\Windows\system32\UxTheme.dll
0x71E20000 - 0x72038000  C:\Windows\AppPatch\AcGenral.DLL
0x72040000 - 0x7208C000  C:\Windows\system32\apphelp.dll
0x720B0000 - 0x72134000  C:\Windows\WinSxS\x86_microsoft.windows.common-controls_6595b64144ccf1df_5.82.7601.18201_none_ec80f00e8593ece5\COMCTL32.dll
0x72140000 - 0x7214E000  C:\Windows\system32\RpcRtRemote.dll
0x72150000 - 0x72155000  C:\Windows\System32\wshtcpip.dll
0x72160000 - 0x72166000  C:\Windows\System32\wship6.dll
0x72170000 - 0x721AC000  C:\Windows\system32\mswsock.dll
0x721C0000 - 0x721C4000  C:\Windows\system32\api-ms-win-downlevel-advapi32-l2-1-0.dll
0x72250000 - 0x72267000  C:\Windows\system32\USERENV.dll
0x72410000 - 0x7244B000  C:\Windows\system32\rsaenh.dll
0x72450000 - 0x72466000  C:\Windows\system32\CRYPTSP.dll
0x72470000 - 0x724A2000  C:\Windows\system32\WINMM.dll
0x72530000 - 0x72542000  C:\Windows\system32\MPR.dll
0x728C0000 - 0x728CB000  C:\Windows\system32\profapi.dll
0x728D0000 - 0x728D8000  C:\Windows\system32\Secur32.dll
0x72A10000 - 0x72A1D000  C:\Windows\system32\sfc_os.DLL
0x72A20000 - 0x72A23000  C:\Windows\system32\sfc.dll
0x72A40000 - 0x72A4F000  C:\Windows\system32\samcli.dll
0x72B20000 - 0x72B27000  C:\Windows\system32\WINNSI.DLL
0x72B30000 - 0x72B4C000  C:\Windows\system32\IPHLPAPI.DLL
0x72BB0000 - 0x72D4E000  C:\Windows\WinSxS\x86_microsoft.windows.common-controls_6595b64144ccf1df_6.0.7601.17514_none_41e6975e2bd6f2b2\Comctl32.dll
0x733F0000 - 0x733F9000  C:\Windows\system32\VERSION.dll
0x73F90000 - 0x73F97000  C:\Windows\system32\midimap.dll
0x73FA0000 - 0x73FA8000  C:\Windows\system32\msacm32.drv
0x73FB0000 - 0x73FB7000  C:\Windows\system32\AVRT.dll
0x73FC0000 - 0x73FC4000  C:\Windows\system32\ksuser.dll
0x73FD0000 - 0x74000000  C:\Windows\system32\wdmaud.drv
0x74980000 - 0x74988000  C:\Windows\System32\npmproxy.dll
0x749D0000 - 0x74A2A000  C:\Windows\System32\netprofm.dll
0x74E40000 - 0x74E4C000  C:\Windows\syswow64\CRYPTBASE.dll
0x74E50000 - 0x74EB0000  C:\Windows\syswow64\SspiCli.dll
0x74EC0000 - 0x74FD0000  C:\Windows\syswow64\kernel32.dll
0x74FD0000 - 0x7509C000  C:\Windows\syswow64\MSCTF.dll
0x750A0000 - 0x750A4000  C:\Windows\syswow64\api-ms-win-downlevel-shlwapi-l1-1-0.dll
0x750B0000 - 0x75274000  C:\Windows\syswow64\WININET.dll
0x75280000 - 0x752C7000  C:\Windows\syswow64\KERNELBASE.dll
0x752D0000 - 0x754E5000  C:\Windows\syswow64\iertutil.dll
0x754F0000 - 0x755F0000  C:\Windows\syswow64\USER32.dll
0x755F0000 - 0x7567F000  C:\Windows\syswow64\OLEAUT32.dll
0x75680000 - 0x756B5000  C:\Windows\syswow64\WS2_32.dll
0x756C0000 - 0x756C6000  C:\Windows\syswow64\NSI.dll
0x75730000 - 0x757CD000  C:\Windows\syswow64\USP10.dll
0x757D0000 - 0x7584B000  C:\Windows\syswow64\COMDLG32.dll
0x75860000 - 0x75887000  C:\Windows\syswow64\CFGMGR32.dll
0x75890000 - 0x758A2000  C:\Windows\syswow64\DEVOBJ.dll
0x758B0000 - 0x764FA000  C:\Windows\syswow64\SHELL32.dll
0x76500000 - 0x76590000  C:\Windows\syswow64\GDI32.dll
0x76590000 - 0x765D5000  C:\Windows\syswow64\WLDAP32.dll
0x765E0000 - 0x76640000  C:\Windows\syswow64\IMM32.dll
0x76640000 - 0x767DD000  C:\Windows\syswow64\SETUPAPI.dll
0x767E0000 - 0x76880000  C:\Windows\syswow64\ADVAPI32.dll
0x76880000 - 0x769DC000  C:\Windows\syswow64\ole32.dll
0x76A70000 - 0x76A73000  C:\Windows\syswow64\normaliz.DLL
0x76A80000 - 0x76A84000  C:\Windows\syswow64\api-ms-win-downlevel-version-l1-1-0.dll
0x76A90000 - 0x76B3C000  C:\Windows\syswow64\msvcrt.dll
0x76C60000 - 0x76C65000  C:\Windows\syswow64\api-ms-win-downlevel-advapi32-l1-1-0.dll
0x76C70000 - 0x76D95000  C:\Windows\syswow64\urlmon.dll
0x76DA0000 - 0x76DAA000  C:\Windows\syswow64\LPK.dll
0x76DB0000 - 0x76DB4000  C:\Windows\syswow64\api-ms-win-downlevel-user32-l1-1-0.dll
0x76DC0000 - 0x76DD9000  C:\Windows\SysWOW64\sechost.dll
0x76E10000 - 0x76E14000  C:\Windows\syswow64\api-ms-win-downlevel-ole32-l1-1-0.dll
0x76E20000 - 0x76F10000  C:\Windows\syswow64\RPCRT4.dll
0x76F10000 - 0x76F93000  C:\Windows\syswow64\CLBCatQ.DLL
0x76FA0000 - 0x76FF7000  C:\Windows\syswow64\shlwapi.DLL
0x77400000 - 0x77403000  C:\Windows\syswow64\api-ms-win-downlevel-normaliz-l1-1-0.dll
0x77430000 - 0x775B0000  C:\Windows\SysWOW64\ntdll.dll


----------------------------------------
    Memory Dump
----------------------------------------

Code: 16 bytes starting at (EIP = AE8F9E2F)

AE8F9E2F: <can't read from this address>


Stack: 1024 bytes starting at (ESP = 0018FDA4)

* = addr               **                                         *           
0018FDA0: 00 00 00 00  83 F4 55 00  EC 74 ED 7C  01 84 00 00  ......U..t.|....
0018FDB0: 21 E8 FF 00  D8 FD 18 00  88 F6 D6 0B  08 00 D8 0B  !...............
0018FDC0: 88 A4 96 0E  F0 FD 18 00  F5 F9 55 00  21 E8 FF 00  ..........U.!...
0018FDD0: 01 84 18 00  19 0A 91 00  8C BA 88 00  08 00 20 0E  .............. .
0018FDE0: 00 00 00 00  FF FF FF FF  F6 B8 03 00  02 00 00 00  ................
0018FDF0: 18 FE 18 00  41 FF 55 00  21 E8 FF 00  08 00 20 0E  ....A.U.!..... .
0018FE00: F6 B8 03 00  AC 38 1C 03  19 0A 91 00  08 26 89 0E  .....8.......&..
0018FE10: 8C F6 D6 0B  5C FE 18 00  5C FE 18 00  73 C8 41 00  ....\...\...s.A.
0018FE20: 08 38 1C 03  A9 1B 40 00  00 00 00 00  00 00 00 00  .8....@.........
0018FE30: 2B B4 42 00  00 00 00 00  00 00 00 00  08 38 1C 03  +.B..........8..
0018FE40: 00 00 00 00  08 26 89 0E  68 A1 9F 09  08 38 1C 03  .....&..h....8..
0018FE50: 00 00 00 00  18 38 1C 03  01 00 00 00  D4 FE 18 00  .....8..........
0018FE60: 3C 88 42 00  08 38 1C 03  06 00 00 00  00 00 00 00  <.B..8..........
0018FE70: 6A 9C 42 00  B1 1D 00 00  02 00 00 00  01 00 00 00  j.B.............
0018FE80: 00 00 00 00  2B E8 FF 00  00 00 00 00  00 00 00 00  ....+...........
0018FE90: 45 6E 67 69  6E 65 20 61  64 30 00 00  B4 FE 18 00  Engine ad0......
0018FEA0: 62 17 29 75  B8 FE 18 00  B1 1D 00 00  02 00 00 00  b.)u............
0018FEB0: 02 00 00 00  B1 1D 00 00  B1 1D 00 00  01 00 00 00  ................
0018FEC0: D9 F9 44 77  D4 0D 29 75  44 21 00 00  00 00 00 00  ..Dw..)uD!......
0018FED0: 61 86 D3 FF  EC FE 18 00  61 9D 42 00  01 00 00 00  a.......a.B.....
0018FEE0: 58 68 40 00  01 00 00 00  01 00 00 00  88 FF 18 00  Xh@.............
0018FEF0: 98 68 40 00  E9 A4 40 00  00 00 40 00  00 00 00 00  .h@...@...@.....
0018FF00: 61 2D 01 01  01 00 00 00  3D 87 D3 FF  00 00 00 00  a-......=.......
0018FF10: 00 00 00 00  00 E0 FD 7E  44 00 00 00  08 59 04 01  .......~D....Y..
0018FF20: D0 66 04 01  D8 75 04 01  00 00 00 00  00 00 00 00  .f...u..........
0018FF30: 00 00 00 00  00 00 00 00  00 00 00 00  00 00 00 00  ................
0018FF40: 00 00 00 00  01 0C 00 00  01 00 00 00  00 00 00 00  ................
0018FF50: 00 00 00 00  01 00 01 00  00 00 00 00  05 00 00 C0  ................
0018FF60: 01 00 00 00  06 00 00 00  00 00 00 00  00 00 00 00  ................
0018FF70: 08 FF 18 00  7C F9 18 00  C4 FF 18 00  20 A7 40 00  ....|....... .@.
0018FF80: 95 F0 5B FF  01 00 00 00  94 FF 18 00  6A 33 ED 74  ..[.........j3.t
0018FF90: 00 E0 FD 7E  D4 FF 18 00  72 9F 46 77  00 E0 FD 7E  ...~....r.Fw...~
0018FFA0: 7A 2E B5 77  00 00 00 00  00 00 00 00  00 E0 FD 7E  z..w...........~
0018FFB0: 05 00 00 C0  C7 76 EF 74  C7 76 EF 74  A0 FF 18 00  .....v.t.v.t....
0018FFC0: 6C F9 18 00  FF FF FF FF  F5 71 4A 77  FE 14 E8 00  l........qJw....
0018FFD0: 00 00 00 00  EC FF 18 00  45 9F 46 77  00 10 40 00  ........E.Fw..@.
0018FFE0: 00 E0 FD 7E  00 00 00 00  00 00 00 00  00 00 00 00  ...~............
0018FFF0: 00 00 00 00  00 10 40 00  00 E0 FD 7E  00 00 00 00  ......@....~....
00190000: 41 63 74 78  20 00 00 00  01 00 00 00  0C 33 00 00  Actx ........3..
00190010: DC 00 00 00  00 00 00 00  20 00 00 00  00 00 00 00  ........ .......
00190020: 14 00 00 00  01 00 00 00  07 00 00 00  34 00 00 00  ............4...
00190030: 7C 01 00 00  01 00 00 00  00 00 00 00  00 00 00 00  |...............
00190040: 00 00 00 00  00 00 00 00  00 00 00 00  02 00 00 00  ................
00190050: 4E EF 26 1A  98 02 00 00  44 00 00 00  E0 02 00 00  N.&.....D.......
00190060: 60 02 00 00  00 00 00 00  BA 71 32 F3  40 05 00 00  `........q2.@...
00190070: 4A 00 00 00  8C 05 00 00  1E 03 00 00  00 00 00 00  J...............
00190080: 5B 49 59 2D  AC 08 00 00  32 00 00 00  E0 08 00 00  [IY-....2.......
00190090: 00 03 00 00  00 00 00 00  CD EA CE 32  E0 0B 00 00  ...........2....
001900A0: 42 00 00 00  24 0C 00 00  36 03 00 00  00 00 00 00  B...$...6.......
001900B0: C8 5F 50 38  5C 0F 00 00  5E 00 00 00  BC 0F 00 00  ._P8\...^.......
001900C0: 68 03 00 00  00 00 00 00  44 05 28 B1  24 13 00 00  h.......D.(.$...
001900D0: 56 00 00 00  7C 13 00 00  98 03 00 00  10 00 00 00  V...|...........
001900E0: 09 00 00 00  EC 00 00 00  02 00 00 00  01 00 00 00  ................
001900F0: 7C 01 00 00  D0 15 00 00  01 00 00 00  02 00 00 00  |...............
00190100: 4C 17 00 00  A0 07 00 00  01 00 00 00  03 00 00 00  L...............
00190110: EC 1E 00 00  8C 0E 00 00  01 00 00 00  04 00 00 00  ................
00190120: 78 2D 00 00  14 03 00 00  02 00 00 00  05 00 00 00  x-..............
00190130: 8C 30 00 00  98 00 00 00  02 00 00 00  06 00 00 00  .0..............
00190140: 24 31 00 00  CC 00 00 00  02 00 00 00  07 00 00 00  $1..............
00190150: F0 31 00 00  F0 00 00 00  01 00 00 00  09 00 00 00  .1..............
00190160: E0 32 00 00  28 00 00 00  02 00 00 00  0B 00 00 00  .2..(...........
00190170: 08 33 00 00  04 00 00 00  01 00 00 00  53 73 48 64  .3..........SsHd
00190180: 2C 00 00 00  01 00 00 00  01 00 00 00  01 00 00 00  ,...............
00190190: 06 00 00 00  8C 00 00 00  01 00 00 00  98 15 00 00  ................
001901A0: 2C 00 00 00  5E 00 00 00  5E 00 00 00  00 00 00 00  ,...^...^.......


------------------------------------------------------------------------------

======================================================================
Hardware/Driver Information:
Processor:              0x0
Page Size:              4096
Min App Address:        0x10000
Max App Address:        0x7ffeffff
Processor Mask:         0x3
Number of Processors:   2
Processor Type:         586
Allocation Granularity: 65536
Processor Level:        6
Processor Revision:     3851

Percent memory used:    38
Total physical memory:  4294012928
Free Memory:            2658349056
Page file:              8586117120
Total virtual memory:   2147352576