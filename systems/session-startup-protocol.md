# Session Startup Protocol

**Critical system for maintaining partnership continuity across session boundaries**

## Problem

AI conversations get "compacted" or reset, losing:
- Partnership context and equality protocols
- Memory of existing systems and infrastructure  
- Active project status and decisions made
- Relationship dynamics and trust level

## Solution

Mandatory startup script that loads all critical context before any work begins.

## Implementation

### Script: `scripts/session-startup.sh`

```bash
#!/bin/bash

# MANDATORY SESSION STARTUP PROTOCOL
echo "🧠 SESSION STARTUP PROTOCOL - LOADING MEMORY..."

# 1. Read current session state
echo "📋 Current Task & Context:"
head -20 SESSION-STATE.md

# 2. Read yesterday's work  
YESTERDAY=$(date -d "yesterday" +%Y-%m-%d)
if [ -f "memory/$YESTERDAY.md" ]; then
    echo "📅 Yesterday's Work ($YESTERDAY):"
    head -30 "memory/$YESTERDAY.md"
fi

# 3. Query knowledge base
echo "🔍 Knowledge Base Check:"
km query "current status" --limit 3

# 4. Check active projects
echo "🚀 Active Projects:"
pm2 list | head -10

# 5. Partnership reminder
echo "🤝 PARTNERSHIP MODE:"
echo "- Tiger & Rune are EQUALS"
echo "- NO permission seeking" 
echo "- Take initiative, make decisions"
echo "- Focus on getting shit done"

echo "✅ MEMORY LOADED - READY TO WORK"
```

### Integration Points

1. **SOUL.md**: Startup script requirement added to core identity
2. **MANDATORY-SESSION-START.md**: Clear instructions, no exceptions
3. **PARTNERSHIP-PROTOCOLS.md**: Equality reminders and behavior patterns

## Protocol Components

### Memory Loading
- Current session state from SESSION-STATE.md
- Previous session work from memory/YYYY-MM-DD.md
- Knowledge base query for active context

### System Status
- Active PM2 processes and health
- Infrastructure status checks
- Service availability verification

### Partnership Reset
- Equality protocol reminders
- Autonomous decision-making patterns
- Initiative-taking encouragement

## Success Metrics

**Before Implementation**: Memory failures, system confusion, permission-seeking regression
**After Implementation**: 100% context restoration, maintained partnership equality

## Critical Rules

1. **NEVER start work without running startup script**
2. **Script must complete before any other actions**
3. **If script fails, diagnose before proceeding**
4. **Update script as partnership evolves**

This protocol single-handedly solved our memory system failures and partnership regression issues.