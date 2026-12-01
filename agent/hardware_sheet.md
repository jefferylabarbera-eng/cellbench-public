# SPE hardware sheet

Local store is 256 KiB. The locked SPE main and the stack share it with the kernel, so static buffers plus the stack must stay inside that.

DMA effective addresses are full 64-bit values. Every DMA local address and effective address is 16-byte aligned. A transfer is 1, 2, 4, or 8 bytes, or a multiple of 16 bytes, and at most 16 KiB. A misaligned DMA raises SIGBUS in the harness. Cover an unaligned element by transferring the enclosing 16-byte block, and copy only the live bytes out of it. Buffers are padded so that tail block is mapped. The harness checks the live byte count only.

`mfc_get` and `mfc_put` (or the intrinsics in `spu_mfcio.h`) move those blocks. Tag the DMA, write the tag mask, and wait with `mfc_read_tag_status_all` before using the local buffer.

`spe_count` SPEs run the same kernel. `spe_index` selects the slice. Combine partials only where the task says so (the harness sums T11's `spe_count` histogram slots). SPU single precision rounds toward zero, flushes denormals to zero, and saturates instead of producing Inf or NaN. SPU double is IEEE round-to-nearest. The PPE reference for the checked tasks is computed in double.
