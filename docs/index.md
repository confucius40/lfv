# Abandon all hope 'ye who shall enter it

## LFV: Linux From the Void

Hey. I'm confucius40. This is LFV: a proof of concept that you can bootstrap a Linux system from UEFI firmware alone, with nothing but x86-64 assembly and the EFI runtime.

**It is not practical.**

But it's a flex you can have.

---

## what you're getting into

- You will spend **months** doing this. Not exaggerating.
- You will debug at the metal. Firmware quirks, CPU state, memory management hell.
- You will write assembly code. A *lot* of it. And it will be hard.
- You will question your life choices.
- At the end: you have a Linux system that is *entirely* auditable, with zero supply-chain bootstrap risk.

## who this is for

**You should read this if:**
- You daily-drive LFS, Stali, or similar
- You're comfortable with x86-64 assembly
- You understand suckless philosophy (minimal, auditable, verifiable)
- You don't trust bootstrap binaries and have time to burn
- You want to see how deep the rabbit hole goes
- You're paranoid about supply-chain attacks and willing to pay the cost

**You should NOT read this if:**
- You want a practical, usable Linux distribution
- You need handholding or gentle explanations
- You value your time more than the flex
- You're looking for "beginner's guide to osdev" (go read OSDev.org instead)

---

## what this guide actually is

This is **not** a step-by-step tutorial you can blindly follow. This is:

- Architecture documentation (here's the problem, here's how we solve it)
- Reference assembly code with inline commentary
- Decisions explained (why we do it this way, not that way)
- **Exercises for you to write**

You get the scaffolding. You write the actual logic. Because if you don't understand what you're building, you've already lost.

---

## the reality check

Your UEFI firmware is proprietary and unauditable. Your CPU microcode is a black box. So LFV doesn't give you *total* assurance, it eliminates *one vector*: the bootstrap binary supply chain.

Everything else? Still trusting your hardware, firmware, and your own ability to not write bugs.

---

## what you get at the end

- A bootloader that loads multiple EFI binaries
- A cooperative multitasking kernel in pure assembly
- A minimal text editor (running as an EFI binary)
- A minimal filesystem accessor (FAT32 read/write)
- The ability to load and run a stage1 C compile.
---

## good hacking

If you're still reading this and not running away, you're the audience.

Let's go.
