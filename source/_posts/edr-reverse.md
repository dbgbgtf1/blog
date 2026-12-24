---
title: 某edr逆向和学习
date: 2026-12-23
categories: edr
tag: [ windows, edr, peb, seh, inline-hook ]
---

最近拿到了国外某个edr的环境，分析了下他们对于事件捕获，上报，各种奇技淫巧的思路，由于量太大，时间比较紧凑（而且我也比较菜QAQ），没有分析完，但仍然有不少有趣的思路值得分享。

本来是向将学到的内容整合进 `https://github.com/dbgbgtf1/WinApiLogger` 这个玩具项目的，但后来想了想这样整合不就是在写一个edr demo嘛，那反正也不可能做的有商业edr成熟，好像意义不大。于是就想先记录这些内容，WinApiLogger等有空想明白要做成什么样再说。

# Microsoft-Windows-Threat-Intelligence

这是windows一个etw provider。可以从内核捕获ALLOC_VM, PROTECT_VM, MAPVIEW, QUEUEAPC, SETTHREADCONTEXT, WRITE_VM, SUSPEND/RESUME THREAD, DRIVER_DEVICE(驱动加载/卸载，设备访问), PROCESS_IMPERSONATION(进程模拟令牌提升), PROCESS_SYSCALL_USAGE(信息类api调用，如NtQuerySystemInformation，https://windows-internals.com/an-end-to-kaslr-bypasses/ )等事件。

etw现在逐渐收紧到内核，并且windows内核利用也逐渐收的比较死，算是一个比较可靠的事件来源点，而且还可以配置开启栈采集，用来配合判断调用者所在的段，如果是私有shellcode段就比较可疑。
但etw作为一个轻量化异步不可hook的事件提供器，对于edr下的一些场景来说，信息可能不够，不够灵活，也不能同步的从策略引擎执行阻断。

# 注入DLL

这个dll会由内核进程创建回调在进程创建时被注入新进程，其中的行为非常多和复杂，也有不少明显看出是历史遗留(例如对Internet Explorer的保护)。还是只挑些看明白了的，仍然有参考价值，思路比较有趣的进行分析。

## LdrRegisterDllNotification

这个api用来在用户态注册进程的DLL加载回调，该厂商主要用来在合法进程内做特殊保护逻辑的触发点。但看到edr厂商还在使用这个api，我还挺疑惑的，按理讲内核中明明有更加可靠的PsSetLoadImageNotifyRoutine。可能是历史遗留/稳定性考虑

不过最有趣的是他们对于防篡改做的手段。DLL加载回调函数本身在ntdll中的LdrpDllNotificationList链表上，而注入DLL做的是将这个链表引导到单独分配的0x4000 PAGE_GUARD段，如果攻击者试图手动或通过LdrUnRegisterDllNotification删掉注册的DLL加载回调，首先会因为访问到PAGE_GUARD而触发VEH。他们的VEH下面再说

## 常规hook

为了拿原生api调用信息，在进程中用detour大量函数进行inline hook。用户态注入的好处是可以拿到相对原始的信息，相对内核注入比较稳定(由于patchguard，HVCI等校验，导致商用edr基本不搞内核hook了)。但缺点也很明显，无法抓到直接syscall的恶意行为(其实也有间接妥协办法，在InstrumentationCallback章介绍)

下面就是inline-hook的全部函数了。常规情况下会拿函数的调用参数，调用栈，返回值等信息。
```
内存与映射类（注入、shellcode、进程镂空）
NtAllocateVirtualMemoryEx、ZwFreeVirtualMemory、NtMapViewOfSection、NtUnmapViewOfSection、NtWriteVirtualMemory、NtProtectVirtualMemory、NtReadVirtualMemory、NtMapUserPhysicalPages、NtCreateSymbolicLinkObject

进程/线程生命周期与远程操作
NtOpenProcess、NtCreateUserProcess、NtTerminateProcess、NtCreateThreadEx、NtTerminateThread、NtResumeThread、NtSuspendThread、NtSetContextThread、NtSetInformationProcess、NtSetInformationThread、NtClose、NtReadFile

APC 注入/shellcode 检测
NtQueueApcThread、NtQueueApcThreadEx、NtQueueApcThreadEx2、KiUserApcDispatcher

模块加载与枚举
LdrLoadDll、LoadLibraryA、LdrRegisterDllNotification、LdrUnregisterDllNotification、LdrGetDllFullName、LdrQueryProcessModuleInformation、LdrEnumerateLoadedModules、CreateToolhelp32Snapshot

驱动与设备 IO
NtLoadDriver、NtDeviceIoControlFile、NtFsControlFile

令牌、模拟与提权
NtDuplicateToken、NtDuplicateObject、NtImpersonateThread、NtFilterToken、NtFilterTokenEx、NtImpersonateAnonymousToken、ImpersonateNamedPipeClient、AdjustTokenPrivileges

进程/系统/卷信息查询
NtQueryInformationToken、NtQuerySystemInformation、NtQuerySystemInformationEx、NtQueryVolumeInformationFile、NtQueryDefaultUILanguage、NtQueryInstallUILanguage、NtQueryDefaultLocale、RtlGetNtProductType、GetLogicalDrives、GetDriveTypeW、FindFirstVolumeW、GetVolumePathNamesForVolumeNameW、GetCurrentProcess、GetCurrentProcessId

堆、压缩、异常与环境
RtlAllocateHeap、RtlReAllocateHeap、RtlCompactHeap、RtlFreeHeap、RtlCompressBuffer、RtlAddVectoredExceptionHandler、RtlQueryEnvironmentVariable、RtlGetCurrentDirectory_U、NtUpdateWnfStateData、Wow64SetThreadContext

进程创建
CreateProcessInternalW

文件复制
CopyFileExW、PrivCopyFileExW、CopyFile2

文件/控制台/环境
FindFirstFileExW、ReadConsoleW、ReadConsoleInputW、WriteFile、SearchPathW、GetEnvironmentStringsW、GetEnvironmentStringsA、UnhandledExceptionFilter

主机/用户/语言/时区
GetComputerNameExW、GetUserNameExW、GetLocaleInfoW、GetLocaleInfoA、GetLocaleInfoEx、GetUserDefaultUILanguage、GetSystemDefaultUILanguage、GetUserDefaultLocaleName、GetUserDefaultLCID、GetTimeZoneInformation、GetTimeZoneInformationForYear、GetDynamicTimeZoneInformation、GetDynamicTimeZoneInformationEffectiveYears

窗口、键盘输入与屏幕采集
NtUserGetForegroundWindow、NtUserFindWindowEx、EnumWindows、NtUserSetProp、SetPropW、SetPropA、GetAsyncKeyState、GetKeyState、GetKeyboardState、NtUserGetKeyboardState、NtUserGetKeyboardLayout、NtUserGetKeyboardLayoutList、NtUserGetKeyboardLayoutName、NtGdiGetTextCharsetInfo、NtUserGetKeyboardType、GetKeyboardType、SetWindowLongW、SetWindowLongA、SetWindowLongPtrW、SetWindowLongPtrA、SetWindowsHookExW、SetWindowsHookExA、SetWinEventHook、RegisterRawInputDevices、NtUserRegisterRawInputDevices、AttachThreadInput、NtUserAttachThreadInput、CreateWindowExW、CreateWindowExA、ShowWindow、NtUserShowWindow、GetMessageW、GetMessageA、PeekMessageW、PeekMessageA、GetCursorPos、SystemParametersInfoW、SystemParametersInfoA、HMValidateHandle_x64_OS、HMValidateHandle_x86_OS、GetClipboardData、BitBlt

设备通知与关机
RegisterDeviceNotificationW、RegisterDeviceNotificationA、ExitWindowsEx

COM 组件
CoRegisterClassObject、CoGetClassObject、CoCreateInstance、CoGetInstanceFromIStorage、CoGetObject、DllGetClassObject、StgOpenStorage

认证与 SSPI
LsaCallAuthenticationPackage、InitializeSecurityContextW、AcceptSecurityContext、AddSecurityPackageA、AddSecurityPackageW

凭证与加密
CryptUnprotectData、CryptEncryptMessage
```

值得一提的是，这其中不少hook会对设定的场景进行特殊检查。随便举几个例子。
- NtQueueApcThread、NtQueueApcThreadEx、NtQueueApcThreadEx2、KiUserApcDispatcher：会检查多个可能承载代码的地址，判断目标代码地址是否属于合法模块，获取目标代码内存的 Type 和 Protect，如果不是MEM_IMAGE发出targetNotInModuleApc事件
- NtSetInformationProcess、NtSetInformationThread：NtSetInformationProcess对ProcessInstrumentationCallback，ProcessEnableReadWriteVmLogging，ProcessEnableLogging的设置有监控和策略阻断。NtSetInformationThread额外监控ThreadHideFromDebugger，ThreadImpersonationToken
- NtDuplicateObject：跨进程，目标句柄非空，目标句柄类型名为TpWorkerFactory，根据策略进行CloseHandle阻断。阻断成功失败都会发送事件。其实就是对pool party的专项检查。按理说应该也要检查类型名为IoCompletion的对象，不清楚为什么他们没有检查。
- RtlAddVectoredExceptionHandler：抢占第一优先级VEH注册，新注册的handler是否处于RWX内存/注入模块/无法归因段，注册的handler为常见的直接返回(xor eax, eax; ret)也有单独检测和事件。

## powershell保护模块

当注入DLL入口处判断当前进程为powershell宿主，会触发powershell保护模块。这里的hook方式是对进程本体exe的IAT导入表。
我猜测在这种场景下用IAT hook而不是inline hook的原因是，攻击者能够操作恶意powershell代码，但powershell的合法代码调用还是老老实实走IAT导入表，不存在解析PE头直接跳转到函数地址的行为，而且只在主exe进行hook也能降低其他模块调用导致的噪音。
IAT hook的函数只有GetProcAddress，SafeArrayPutElement。SafeArrayPutElement的hook可以拿到powershell启动时`-NoProfile`这样的启动参数，而GetProcAddress的hook则是对CreateFileW, GetFullPathNameW, GetFileAttributesW, GetFileAttributesExW这几个函数进行重定向。

CreateFileW, GetFullPathNameW, GetFileAttributesW, GetFileAttributesExW这几个函数进行重定向。这些函数会在powershell打开profile(类似于.zshrc，.bashrc的东西)的时候进行劫持，先执行该edr自己的powershell脚本。这个powershell脚本做的事是在一些常用到的函数改写为发送事件+执行原函数的逻辑，其实也就是做了一个powershell层面的hook，用来从比较高的层面观测powershell脚本行为，随后在执行原本的profile。

## WMI 监控

这里的逻辑最终是为了针对IWbemUnboundObjectSink::IndicateToConsumer，可以抓到WMI最终执行前的位置，对应https://attack.mitre.org/techniques/T1546/003/。

- CoRegisterClassObject抓rclsid为ActiveScriptEventConsumer
- CoGetClassObject和DllGetClassObject抓rclsid为CommandLineEventConsumer
- 最终都能抓到IClassFactory对象，再对vtable的CreateInstance进行hook。

WmiPrvSE.exe和scrcons.exe负责消费WMI的永久事件(命令行/脚本代码)，会有IClassFactory::CreateInstance->IUnknown::QueryInterface->IWbemEventConsumerProvider::FindConsumer->IWbemUnboundObjectSink::IndicateToConsumer这一串行为。

hook就这样一路跟下去直到IWbemUnboundObjectSink::IndicateToConsumer。由于COM的特殊性，这个最终函数是一步步申请出来的，没办法一开始就hook，只能通过这样连续hook的方式抓到最终的位置。

## InstrumentationCallback

https://medium.com/@firef0x00/edr-dont-mess-with-my-config-af0543d8100f
这是一个未文档化的内核回调。每次syscall/内核回调返回到用户态时，如果_KPROCESS的InstrumentationCallback非0，则会先调用其上的用户地址。这被叫做Nirvana Hooks
- 如果用户态api hook没有捕捉到，而InstruementationCallback被调用，就能说明用户态调用syscall绕过用户态hook。
- 也可以通过检测InstruementationCallback的返回地址，如果这个返回地址不在ntdll等已知合法syscall区域，则说明返回地址落在区间外，存在攻击者直接调用syscall的迹象。不过不能排除攻击者patch ntdll.dll中的合法地址为自己的syscall去调用的情况。

这个回调有个很明显的缺点在于他并不能获取syscall调用前的系统调用号和参数等信息，有可能这个回调只能告诉我们存在直接syscall调用，但是具体什么调用就没办法从这获取了。

> 如果InstrumentationCallback返回地址为KiUserCallbackDispatcher或KiUserExceptionDispatcher，会有特殊返回路径，因为这两个不属于普通syscall，返回地址不在ntdll等syscall调用附近很正常。

## PEBtrap

在列表中定位ntdll, kernel32.dll, mscoree.dll，分配一个伪造模块，并且将这个伪造模块插入到PEB的loader链表中。这些伪造模块的RX地址有PAGE_GUARD，访问的时候一样会抛出异常被VEH接住。在攻击者手动解析PEB时，由于伪造模块在链表上先于真实模块，可能会被直接匹配，从而区分开正常程序直接调用真实模块的函数，和攻击者手动解析PEB load调用伪造模块的函数。
但这里的伪造逻辑没有启用一模一样的的dll名字，就算用一样的dll名字也可能会用其他方式绕过，所以感觉意义不大。
![PEBtrap](./edr-reverse/pebtrap.png)

## PICtrap

在加载InClientProcess时将kernel32.dll内存中的导出表新增出一些指向手动分配的陷阱函数，包括LoadLibraryA/W/ExA，GetProcAddress，VirtualAlloc，VirtualProtect，VirtualFree，HeapAlloc，LocalAlloc，CreateMutexA，OutputDebugStringA，GetModuleHandleA，GetComputerNameExA，VirtualLock，这些都是反射加载/壳代码经常查找的函数

重点在于如何将正常软件和恶意代码区分，他并不是直接hook IAT表中的api，而是新增一些会哈希碰撞的名字，指向原有api。例如FNV-1哈希会有这种碰撞，PICtrap就会新增一个名字为"#1Uj"的函数，其中逻辑为上报行为并且走回原有正常函数
FNV-1:
  "LoadLibraryA"  -> 0x9322F2DB
  "#1Uj'"         -> 0x9322F2DB

## VEH及防篡改

InstrumentationCallback处如果返回地址为KiUserExceptionDispatcher会触发自检逻辑。在注入DLL初始化注册VEH之后储存期望的VEh handler，而后续自检则是取VEH链表与期望值对比，如果不一样根据策略可能通过AddVectoredExceptionHandler重新注册VEH函数到链表头。

EncodedHandler在不同版本上不一样，自检handler的时候通过注册临时veh handler，用handler在节点上进行比对找到0x20这个偏移量。
struct VectoredHandlerEntry {
    LIST_ENTRY Links;          // +0x00
    PVOID      RefBlock;       // +0x10
    ULONG      State;          // +0x18
    PVOID      EncodedHandler; // +0x20，当前 Windows 上
};

上面说到RtlAddVectoredExceptionHandler处的hook会监控对抢占第一优先级VEH的异常注册，记录新注册的handler是否处于RWX内存/注入模块/无法归属区域，是否为抢占第一优先级的VEH

被注册的VEH函数本身的行为：遍历trap回调树。回调树中有StealthTrap，BreakpointProtection，PEBtrap，StackPivot，LdrCallbackTrap五个子模块。前面说的PAGE_GUARD触发异常就是在这时候进行处理。

StealthTrap：
- STATUS_ILLEGAL_INSTRUCTION：检查*(uint16_t *)ExceptionAddress == 0x3F0F，如果命中就发送StealthTrap事件0F3F在特殊CPU上用作后门可以解锁ring3->ring0，https://www.dazzlecatduo.com/post/unlocked-the-god-mode-hardware-backdoor-in-x86-cpus-a-deep-dive-into-project-rosenbridge
- STATUS_PRIVILEGED_INSTRUCTION：检测ExceptionAddress是否为0xED，即IN EAX，DX，当Context->Rax == 0x564D5868 && (Context->Rdx & 0xFFFF) == 0x5658成立时上报VMbackdoor检测。https://www.reverseengineering.app/en/techniques/vmware-backdoor-io

BreakpointProtection：
- STATUS_BREAKPOINT，STATUS_SINGLE_STEP：检测ETW防重入标记是否设置，如果设置，说明这次断点来源于SentinelOne的ETW路径，即有ETW bypass的尝试。如果检测到api hook的防重入标记被设置，说明这次断点来自于hook。同时用NtQueryInformationProcess(ProcessDebugObjectHandle=30)的IsDebuggerAttached区分合法调试和致盲攻击。(用断点的致盲攻击在这里有记录。https://www.crowdstrike.com/en-us/blog/crowdstrike-investigates-threat-of-patchless-amsi-bypass-attacks/)

PEBtrap：
- STATUS_BREAKPOINT：当开启配置时，伪造PEB模块中的函数首字节会被写为0XCC，从而命中这里的PEBtrap
- STATUS_GUARD_PAGE_VIOLATION：处理PEBtrap，PICtrap等模块用到的保护页，进行事件上报。

LdrCallbackTrap：
- STATUS_GUARD_PAGE_VIOLATION：处理LdrRegisterDllNotification等模块用到的保护页，进行事件上报。

StackPivot：
- STATUS_STACK_OVERFLOW：记录栈溢出发生时的RSP，在策略配置下有更深层归因。
