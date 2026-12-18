# RT-Modul: Trace (`chtrace`)

## Quellen
- `os/rt/src/chtrace.c`

## Zweck
Ringpufferbasiertes Kernel-Event-Tracing (Ready/Switch/ISR/Halt/User).

## Kern-APIs
- interne Hooks: `__trace_object_init`, `__trace_ready`, `__trace_switch`, `__trace_isr_enter`, `__trace_isr_leave`, `__trace_halt`
- User-APIs: `chTraceWrite[I]`, `chTraceSuspend[I]`, `chTraceResume[I]`

## Verhalten
- Ereignisse werden mit Systemzeit und optional Realtime-Stamp geschrieben.
- Aktivierung über `CH_DBG_TRACE_MASK`; einzelne Eventklassen können suspendiert werden.

