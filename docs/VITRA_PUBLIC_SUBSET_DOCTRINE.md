# VITRA Public Subset — Definition & Boundaries

## What Is a "Public Subset"

VITRA is a complete system for managing personal photo memories locally. The "public subset" is a **demonstration and documentation** of the architecture, not:
- The complete system
- Real data
- Operational artifacts
- Internal processes

## Classification: What Can Be Published

### CATEGORY 1: PUBLIABLE EN CONCEPT

Safe to publish with minimal transformation:

✅ **Architecture Patterns**
- Layer 0/1/2/3 model
- COPY_ONLY doctrine
- Non-destructive approach
- Privacy-first design

✅ **Design Principles**
- Human-in-the-loop gates
- Validation checkpoints
- Data ownership model

✅ **Educational Content**
- How sorting works (generic)
- How batching works (generic)
- How validation gates work (generic)

### CATEGORY 2: PUBLIABLE APRÈS EXTRACTION / RÉÉCRITURE PUBLIC-SAFE

Content requiring transformation:

✅ **Documentation (Anonymized)**
- Protocol descriptions → remove identifiers
- Process descriptions → generalize
- Examples → use fictional data only
- Config → use <PLACEHOLDERS>

✅ **Schemas & Templates**
- JSON structures — safe only after public-safe review and with fictional data
- Validation schemas (structure only)
- Report templates (no real data)

✅ **Illustrations**
- Example outputs → fictional data
- Walkthrough → fictional demo
- Simplified views → no real memory

### CATEGORY 3: NON PUBLIABLE

Content that must NEVER be published:

❌ **Real Data**
- Actual photos (even anonymized)
- Real manifest data
- Real autobiographic responses
- Real analysis results

❌ **Internal Artifacts**
- Internal audit reports
- Execution logs
- Hash manifests
- System validation reports

❌ **Personal Infrastructure**
- Windows paths
- Tool configurations (real values)
- User identifiers
- Local setup details

❌ **Operational Details**
- Complete scripts
- Build configurations
- Runtime details
- Deployment info
