- com.oracle.max.vm.native/launch/maxvm.c compile to `maxvm` which implements a simple launcher
- com.oracle.max.vm.native/substrate (include share/platform) compile to `libjvm.dylib`

### com.oracle.max.vm.native/launch/maxvm.c

since maxvm is an executable, `maxvm.c` has a C `main(int argc, char *argv[])` function.

load the dynamic library `libjvm.dylib`, then find function "maxine" in this lib and finally execute it.

This function is located at `com.oracle.max.vm.native/substrate/maxvm.c`

### com.oracle.max.vm.native/substrate/maxvm.c

entry point is function `int maxine(int argc, char *argv[], char *executablePath)`

- load image maxin.vm

```
ImageHeader @ 0x1088eb3c0 {
                            isBigEndian: 0 (0x0000)
                         identification: -889303635 (0xcafe4dad)
                 bootImageFormatVersion: 2 (0x0002)
                               randomID: 454074120 (0x1b109f08)
                               wordSize: 8 (0x0008)
                         cacheAlignment: 64 (0x0040)
                               pageSize: 4096 (0x1000)
                        yellowZonePages: 3 (0x0003)
                           redZonePages: 1 (0x0001)
                      vmRunMethodOffset: 65085984 (0x3e12220)
                vmThreadAddMethodOffset: 65643608 (0x3e9a458)
                vmThreadRunMethodOffset: 65089264 (0x3e12ef0)
             vmThreadAttachMethodOffset: 65103600 (0x3e166f0)
             vmThreadDetachMethodOffset: 65087456 (0x3e127e0)
                    classRegistryOffset: 28215448 (0x1ae8898)
                         stringDataSize: 377 (0x0179)
                     relocationDataSize: 1143552 (0x117300)
                               heapSize: 64843776 (0x3dd7000)
                               codeSize: 8343552 (0x7f5000)
          dynamicHeapRegionsArrayOffset: 6739152 (0x66d4d0)
               reservedVirtualSpaceSize: 1073741824 (0x40000000)
        reservedVirtualSpaceFieldOffset: 8101696 (0x7b9f40)
            bootRegionMappingConstraint: 1 (0x0001)
                      tlaListHeadOffset: 40683392 (0x26cc780)
                         exitCodeOffset: 59511164 (0x38c117c)
                                tlaSize: 352 (0x0160)
                        SAFEPOINT_LATCH: 0 (0x0000)
                                   ETLA: 1 (0x0001)
                                   DTLA: 2 (0x0002)
                                   TTLA: 3 (0x0003)
                   NATIVE_THREAD_LOCALS: 4 (0x0004)
                           FORWARD_LINK: 5 (0x0005)
                          BACKWARD_LINK: 6 (0x0006)
                                     ID: 8 (0x0008)
                                JNI_ENV: 10 (0x000a)
                 LAST_JAVA_FRAME_ANCHOR: 11 (0x000b)
                            TRAP_NUMBER: 14 (0x000e)
               TRAP_INSTRUCTION_POINTER: 15 (0x000f)
                     TRAP_FAULT_ADDRESS: 16 (0x0010)
                    TRAP_LATCH_REGISTER: 17 (0x0011)
                    STACK_REFERENCE_MAP: 21 (0x0015)
               STACK_REFERENCE_MAP_SIZE: 22 (0x0016)
}
```
- initialize TLA and create TLB
- invoke `Maxine.run(..)` which is annotated with `@VM_ENTRY_POINT`
In this early phrase, there is no heap at first place.