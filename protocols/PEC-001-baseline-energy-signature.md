# PEC-001 — Baseline Energy Signature Capture

**Status:** Recovered  
**Version:** 1.0  
**Timeline Anchor:** Prime

## Purpose

Establish a calibrated energy baseline for the current timeline before any conservation action is taken.

## Entry Conditions

- Instrument suite has completed self-test
- Current timeline signature is available and stable for at least one measurement cycle
- No active leakage alerts above threshold Λ

## Procedure

1. Record the current timeline signature hash.
2. Capture aggregate energy readings across all monitored branches.
3. Compute Branch Drift Coefficient relative to the last verified prime-timeline zero-point.
4. Write the complete measurement set to the archive with full causal metadata.
5. Verify the written record against the instrument checksums.

## Exit Verification

- Archive entry exists and is immutable
- Measurement variance is within accepted calibration bounds
- No new leakage events were triggered during capture

## Notes

This protocol is mandatory. All subsequent conservation actions reference the baseline established here.
