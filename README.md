# Cloud Self-healing Agent

An autonomous multi-agent system that monitors Railway deployments, diagnoses failures using long-chain reasoning, and auto-heals services via Supabase edge logs and NVIDIA NIM.

## Architecture
- Perception Agent: Poll Railway metrics & Supabase health
- Diagnostic Agent: Long-chain root cause analysis with historical case base
- Execution Agent: PR generation & safe rollback

## Proof of Work
See terminal logs in `/logs` folder and Railway dashboard screenshot in `/proofs`.
