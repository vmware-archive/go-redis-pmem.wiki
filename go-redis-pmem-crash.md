# cset shield --exec -- /mnt/tmpfs/app
cset: --> last message, executed args into cpuset "/user", new pid is: 25787
Not a first time intialization
2019/11/02 12:04:03 Reconstruction took 12.250926361s
runtime: pointer 0xc000158000 to unallocated span span.base()=0xc000158000 span.limit=0x0 span.state=3
fatal error: found bad pointer in Go heap (incorrect use of unsafe or cgo?)

runtime stack:
runtime.throw(0x5da75a, 0x3e)
	/home/jerrin/go-pmem/src/runtime/panic.go:608 +0x72 fp=0x7ffdc5c3f6d0 sp=0x7ffdc5c3f6a0 pc=0x430c82
runtime.findObject(0xc000158000, 0x0, 0x0, 0xc000156000, 0x7f655fdd01b8, 0x0)
	/home/jerrin/go-pmem/src/runtime/mbitmap.go:397 +0x3b4 fp=0x7ffdc5c3f720 sp=0x7ffdc5c3f6d0 pc=0x4190d4
runtime.wbBufFlush1(0xc000024500)
	/home/jerrin/go-pmem/src/runtime/mwbbuf.go:257 +0xb4 fp=0x7ffdc5c3f778 sp=0x7ffdc5c3f720 pc=0x42cea4
runtime.wbBufFlush.func1()
	/home/jerrin/go-pmem/src/runtime/mwbbuf.go:200 +0x3a fp=0x7ffdc5c3f790 sp=0x7ffdc5c3f778 pc=0x45dd5a
runtime.systemstack(0x45f5c9)
	/home/jerrin/go-pmem/src/runtime/asm_amd64.s:351 +0x66 fp=0x7ffdc5c3f798 sp=0x7ffdc5c3f790 pc=0x45f736
runtime.mstart()
	/home/jerrin/go-pmem/src/runtime/proc.go:1153 fp=0x7ffdc5c3f7a0 sp=0x7ffdc5c3f798 pc=0x439bd0

goroutine 1 [running]:
runtime.systemstack_switch()
	/home/jerrin/go-pmem/src/runtime/asm_amd64.s:311 fp=0xc00012b948 sp=0xc00012b940 pc=0x45f6c0
runtime.wbBufFlush(0xc0000246e8, 0x0)
	/home/jerrin/go-pmem/src/runtime/mwbbuf.go:199 +0x47 fp=0xc00012b968 sp=0xc00012b948 pc=0x42cd77
runtime.gcWriteBarrier(0x7f657fb177e0, 0xc000000180, 0xc000000180, 0xc00007e040, 0xc000024570, 0xc000024500, 0x0, 0x5f8cfd, 0xfb, 0xc00012ba80, ...)
	/home/jerrin/go-pmem/src/runtime/asm_amd64.s:1427 +0xb4 fp=0xc00012b9f0 sp=0xc00012b968 pc=0x461864
runtime.newdefer(0xc000000008, 0x0)
	/home/jerrin/go-pmem/src/runtime/panic.go:234 +0x18f fp=0xc00012ba60 sp=0xc00012b9f0 pc=0x42ff2f
runtime.deferproc(0xc000000008, 0x5db458)
	/home/jerrin/go-pmem/src/runtime/panic.go:107 +0x3e fp=0xc00012ba90 sp=0xc00012ba60 pc=0x42f9de
github.com/vmware/go-pmem-transaction/transaction.(*redoTx).reset(0x20d00495100, 0x0)
	/home/jerrin/gocode/src/github.com/vmware/go-pmem-transaction/transaction/redoTx.go:585 +0x43 fp=0xc00012bab8 sp=0xc00012ba90 pc=0x4d3883
github.com/vmware/go-pmem-transaction/transaction.(*redoTx).abort(0x20d00495100, 0x0, 0x0)
	/home/jerrin/gocode/src/github.com/vmware/go-pmem-transaction/transaction/redoTx.go:579 +0x34 fp=0xc00012bad8 sp=0xc00012bab8 pc=0x4d3824
github.com/vmware/go-pmem-transaction/transaction.initRedoTx(0x20d001fd300, 0x20d001fc000)
	/home/jerrin/gocode/src/github.com/vmware/go-pmem-transaction/transaction/redoTx.go:120 +0x1ba fp=0xc00012bb40 sp=0xc00012bad8 pc=0x4cf3da
github.com/vmware/go-pmem-transaction/transaction.Init(0x20d001fd300, 0x5cfe1f, 0x4, 0x20d001fc000)
	/home/jerrin/gocode/src/github.com/vmware/go-pmem-transaction/transaction/transaction.go:53 +0xd2 fp=0xc00012bb78 sp=0xc00012bb40 pc=0x4d3ac2
github.com/vmware/go-pmem-transaction/pmem.populateTxHeaderInRoot()
	/home/jerrin/gocode/src/github.com/vmware/go-pmem-transaction/pmem/pmem.go:47 +0x8c fp=0xc00012bba8 sp=0xc00012bb78 pc=0x544f0c
github.com/vmware/go-pmem-transaction/pmem.Init(0x5d42ce, 0x18, 0x4113f7)
	/home/jerrin/gocode/src/github.com/vmware/go-pmem-transaction/pmem/pmem.go:70 +0x12e fp=0xc00012bc18 sp=0xc00012bba8 pc=0x54507e
github.com/vmware-samples/go-redis-pmem/redis.(*server).init(0xc00009c5a0, 0x5d42ce, 0x18)
	/home/jerrin/gocode/src/github.com/vmware-samples/go-redis-pmem/redis/server.go:246 +0x50 fp=0xc00012bec8 sp=0xc00012bc18 pc=0x54ffd0
github.com/vmware-samples/go-redis-pmem/redis.(*server).Start(0xc00009c5a0, 0x5d42ce, 0x18)
	/home/jerrin/gocode/src/github.com/vmware-samples/go-redis-pmem/redis/server.go:199 +0x54 fp=0xc00012bf50 sp=0xc00012bec8 pc=0x54fb34
github.com/vmware-samples/go-redis-pmem/redis.RunServer(0x5d42ce, 0x18)
	/home/jerrin/gocode/src/github.com/vmware-samples/go-redis-pmem/redis/server.go:193 +0x4f fp=0xc00012bf78 sp=0xc00012bf50 pc=0x54facf
main.main()
	/home/jerrin/gocode/src/github.com/vmware-samples/go-redis-pmem/example/app.go:19 +0x36 fp=0xc00012bf98 sp=0xc00012bf78 pc=0x56e286
runtime.main()
	/home/jerrin/go-pmem/src/runtime/proc.go:200 +0x1ec fp=0xc00012bfe0 sp=0xc00012bf98 pc=0x43707c
runtime.goexit()
	/home/jerrin/go-pmem/src/runtime/asm_amd64.s:1340 +0x1 fp=0xc00012bfe8 sp=0xc00012bfe0 pc=0x4617a1

goroutine 2 [force gc (idle)]:
runtime.gopark(0x5db940, 0x741970, 0x5d1410, 0x1)
	/home/jerrin/go-pmem/src/runtime/proc.go:301 +0xe6 fp=0xc000034788 sp=0xc000034768 pc=0x437466
runtime.goparkunlock(0x741970, 0x1410, 0x1)
	/home/jerrin/go-pmem/src/runtime/proc.go:307 +0x53 fp=0xc0000347b8 sp=0xc000034788 pc=0x437513
runtime.forcegchelper()
	/home/jerrin/go-pmem/src/runtime/proc.go:250 +0xaa fp=0xc0000347e0 sp=0xc0000347b8 pc=0x4372da
runtime.goexit()
	/home/jerrin/go-pmem/src/runtime/asm_amd64.s:1340 +0x1 fp=0xc0000347e8 sp=0xc0000347e0 pc=0x4617a1
created by runtime.init.6
	/home/jerrin/go-pmem/src/runtime/proc.go:239 +0x35

goroutine 18 [GC sweep wait]:
runtime.gopark(0x5db940, 0x741ae0, 0x42140c, 0x1)
	/home/jerrin/go-pmem/src/runtime/proc.go:301 +0xe6 fp=0xc000030780 sp=0xc000030760 pc=0x437466
runtime.goparkunlock(0x741ae0, 0x5f140c, 0x1)
	/home/jerrin/go-pmem/src/runtime/proc.go:307 +0x53 fp=0xc0000307b0 sp=0xc000030780 pc=0x437513
runtime.bgsweep(0xc000088000)
	/home/jerrin/go-pmem/src/runtime/mgcsweep.go:52 +0x8f fp=0xc0000307d8 sp=0xc0000307b0 pc=0x425d4f
runtime.goexit()
	/home/jerrin/go-pmem/src/runtime/asm_amd64.s:1340 +0x1 fp=0xc0000307e0 sp=0xc0000307d8 pc=0x4617a1
created by runtime.gcenable
	/home/jerrin/go-pmem/src/runtime/mgc.go:208 +0x58

goroutine 19 [finalizer wait]:
runtime.gopark(0x5db940, 0x778510, 0x140f, 0x1)
	/home/jerrin/go-pmem/src/runtime/proc.go:301 +0xe6 fp=0xc000030f28 sp=0xc000030f08 pc=0x437466
runtime.goparkunlock(0x778510, 0x140f, 0x1)
	/home/jerrin/go-pmem/src/runtime/proc.go:307 +0x53 fp=0xc000030f58 sp=0xc000030f28 pc=0x437513
runtime.runfinq()
	/home/jerrin/go-pmem/src/runtime/mfinal.go:175 +0x99 fp=0xc000030fe0 sp=0xc000030f58 pc=0x41d279
runtime.goexit()
	/home/jerrin/go-pmem/src/runtime/asm_amd64.s:1340 +0x1 fp=0xc000030fe8 sp=0xc000030fe0 pc=0x4617a1
created by runtime.createfing
	/home/jerrin/go-pmem/src/runtime/mfinal.go:156 +0x61

goroutine 73 [GC worker (idle)]:
runtime.gopark(0x5db7d8, 0xc0000a8260, 0x7f656ed91417, 0x0)
	/home/jerrin/go-pmem/src/runtime/proc.go:301 +0xe6 fp=0xc000032f60 sp=0xc000032f40 pc=0x437466
runtime.gcBgMarkWorker(0xc000024500)
	/home/jerrin/go-pmem/src/runtime/mgc.go:1733 +0xfc fp=0xc000032fd8 sp=0xc000032f60 pc=0x420a8c
runtime.goexit()
	/home/jerrin/go-pmem/src/runtime/asm_amd64.s:1340 +0x1 fp=0xc000032fe0 sp=0xc000032fd8 pc=0x4617a1
created by runtime.gcBgMarkStartWorkers
	/home/jerrin/go-pmem/src/runtime/mgc.go:1681 +0x77

goroutine 72 [GC worker (idle)]:
runtime.gopark(0x5db7d8, 0xc0000a8250, 0x7f656e291417, 0x0)
	/home/jerrin/go-pmem/src/runtime/proc.go:301 +0xe6 fp=0xc0000ec760 sp=0xc0000ec740 pc=0x437466
runtime.gcBgMarkWorker(0xc000022000)
	/home/jerrin/go-pmem/src/runtime/mgc.go:1733 +0xfc fp=0xc0000ec7d8 sp=0xc0000ec760 pc=0x420a8c
runtime.goexit()
	/home/jerrin/go-pmem/src/runtime/asm_amd64.s:1340 +0x1 fp=0xc0000ec7e0 sp=0xc0000ec7d8 pc=0x4617a1
created by runtime.gcBgMarkStartWorkers
	/home/jerrin/go-pmem/src/runtime/mgc.go:1681 +0x77

goroutine 3 [wait for GC cycle]:
runtime.gopark(0x5db940, 0x7422a0, 0x7f6565691416, 0x1)
	/home/jerrin/go-pmem/src/runtime/proc.go:301 +0xe6 fp=0xc0000f8750 sp=0xc0000f8730 pc=0x437466
runtime.goparkunlock(0x7422a0, 0x451416, 0x1)
	/home/jerrin/go-pmem/src/runtime/proc.go:307 +0x53 fp=0xc0000f8780 sp=0xc0000f8750 pc=0x437513
runtime.gcWaitOnMark(0x1)
	/home/jerrin/go-pmem/src/runtime/mgc.go:1119 +0x61 fp=0xc0000f87a8 sp=0xc0000f8780 pc=0x41f5d1
runtime.GC()
	/home/jerrin/go-pmem/src/runtime/mgc.go:1062 +0x71 fp=0xc0000f87e0 sp=0xc0000f87a8 pc=0x41f481
runtime.goexit()
	/home/jerrin/go-pmem/src/runtime/asm_amd64.s:1340 +0x1 fp=0xc0000f87e8 sp=0xc0000f87e0 pc=0x4617a1
created by runtime.enableGC
	/home/jerrin/go-pmem/src/runtime/pmemHeap.go:571 +0x42