# What Does the Zw Prefix Mean?

Summarize this article for me

The Windows native system services routines have names that begin with the prefixes **Nt** and **Zw**. The **Nt** prefix is an abbreviation of Windows NT, but the **Zw** prefix has no meaning. **Zw** was selected partly to avoid potential naming conflicts with other APIs, and partly to avoid using any potentially useful two-letter prefixes that might be needed in the future.

Many of the Windows driver support routines have names that begin with two- or three-letter prefixes. These prefixes indicate which kernel-mode system components implement the routines. The following table contains some examples.

| Prefix            | Kernel component           | Example routine                                              |
| ----------------- | -------------------------- | ------------------------------------------------------------ |
| **Cm**            | Configuration manager      | [**CmRegisterCallbackEx**](https://learn.microsoft.com/en-us/windows-hardware/drivers/ddi/wdm/nf-wdm-cmregistercallbackex) |
| **Ex**            | Executive                  | [**ExAllocatePool**](https://learn.microsoft.com/en-us/windows-hardware/drivers/ddi/wdm/nf-wdm-exallocatepool) |
| **Hal**           | Hardware abstraction layer | [**HalGetAdapter**](https://learn.microsoft.com/en-us/previous-versions/windows/hardware/drivers/ff546644(v=vs.85)) |
| **Io**            | I/O manager                | [**IoAllocateIrp**](https://learn.microsoft.com/en-us/windows-hardware/drivers/ddi/wdm/nf-wdm-ioallocateirp) |
| **Ke**            | Kernel core                | [**KeSetEvent**](https://learn.microsoft.com/en-us/windows-hardware/drivers/ddi/wdm/nf-wdm-kesetevent) |
| **Mm**            | Memory manager             | [**MmUnlockPages**](https://learn.microsoft.com/en-us/windows-hardware/drivers/ddi/wdm/nf-wdm-mmunlockpages) |
| **Ob**            | Object manager             | [**ObReferenceObject**](https://learn.microsoft.com/en-us/windows-hardware/drivers/ddi/wdm/nf-wdm-obfreferenceobject) |
| **Po**            | Power manager              | [**PoSetPowerState**](https://learn.microsoft.com/en-us/windows-hardware/drivers/ddi/ntifs/nf-ntifs-posetpowerstate) |
| **Tm**            | Transaction manager        | [**TmCommitTransaction**](https://learn.microsoft.com/en-us/windows-hardware/drivers/ddi/wdm/nf-wdm-tmcommittransaction) |
| **Nt** and **Zw** | Native system services     | [**NtCreateFile**](https://learn.microsoft.com/en-us/windows/win32/api/winternl/nf-winternl-ntcreatefile) and [**ZwCreateFile**](https://learn.microsoft.com/en-us/windows-hardware/drivers/ddi/wdm/nf-wdm-zwcreatefile) |

------

