# PROJECT INSTRUCTIONS: Server Upgrade

## PROJECT IDENTITY
**Project Name:** Server Upgrade  
**Project Type:** Hardware Planning & Automation Design  
**Primary Technologies:** PC hardware, n8n (workflow automation), Claude API  
**Current Status:** Planning Phase - No Implementation Yet  
**Last Updated:** 2025-01-24

## PROJECT VISION
Plan and execute a home server upgrade to support various self-hosted services (Immich photo management, Plex media streaming, n8n automation, RAG database, Home Assistant, etc.). Additionally, design an n8n workflow to monitor PC component prices and use Claude AI to provide intelligent buying recommendations.

## PROJECT COMPONENTS

### 1. Server Hardware Planning (PRIMARY)
**Purpose:** Determine optimal hardware configuration for home server workload  
**Use Cases:** See `Home server uses.csv` for complete list (12+ applications)

**Key Services to Support:**
- **Continuous:** Immich (photos), Plex (media), n8n (automation), SMB file share, Home Assistant
- **Daily:** RAG database, voice notes database, network monitoring
- **Weekly:** Photo processing/editing, workflow automation tasks
- **One-time:** File system cleanup and organization

**AI Requirements:**
- Smart categorization and tagging (photos, notes)
- Context-aware decision making (workflow automation)
- Smart retrieval (RAG database)
- Troubleshooting assistance (network monitoring)
- Analysis for low-confidence results (photo processing)

**Self-Hosting Status:** Mix of fully self-hosted and hybrid cloud services

### 2. N8N Price Monitoring Workflow (SECONDARY)
**Purpose:** Automate PC component price tracking with AI-powered deal analysis  
**Status:** Detailed design complete, not yet implemented

**Target Components (11 items, $1,285 target budget):**
1. Intel i5-12400 CPU - Target: $180 / Great: $165 / Buy now: $155
2. ASUS Prime B660-PLUS D4 Motherboard - Target: $145 / Great: $135 / Buy now: $125
3. Corsair Vengeance 32GB DDR4-3200 RAM - Target: $85 / Great: $75 / Buy now: $65
4. Thermalright Peerless Assassin 120 SE Cooler - Target: $40 / Great: $35 / Buy now: $30
5. WD Blue SN580 1TB NVMe SSD - Target: $65 / Great: $55 / Buy now: $48
6. Fractal Define 7 Case - Target: $170 / Great: $155 / Buy now: $140
7. Corsair RM550x PSU - Target: $85 / Great: $75 / Buy now: $65
8. Protectli VP2420 (pfSense Router) - Target: $250 / Great: $230 / Buy now: $210
9. TP-Link EAP660 HD (WiFi 6 AP) - Target: $150 / Great: $130 / Buy now: $110
10. Intel 2.5GbE NIC - Target: $40 / Great: $35 / Buy now: $30
11. Home Assistant SkyConnect (Zigbee/Thread) - Target: $35 / Great: $30 / Buy now: $25

**Budget Thresholds:**
- Target total: $1,285
- Great deal total: $1,150 (11% savings)
- Buy now total: $1,003 (22% savings)

**Component Changes from Original Plan:**
- REMOVED: TP-Link Archer AX90 Router ($200 target)
- ADDED: Protectli VP2420 for pfSense ($250 target) - Professional network management
- ADDED: TP-Link EAP660 HD WiFi 6 AP ($150 target) - Dedicated access point
- ADDED: Home Assistant SkyConnect ($35 target) - Multi-protocol hub (Zigbee/Thread/Matter)
- Net increase: $235 for significantly enhanced capabilities

**Rationale for Network Component Changes:**
- **pfSense Router:** Provides deep traffic monitoring, ntopng integration, advanced firewall rules, VLANs for network segmentation, API access for n8n automation workflows
- **Dedicated WiFi AP:** Better performance than consumer router, centrally managed, can add more APs later for mesh coverage
- **SkyConnect Hub:** Enables Home Assistant to communicate with Zigbee (sensors, switches, bulbs), Thread/Matter (future-proof smart home protocol), eliminates need for multiple brand-specific hubs

## WORKFLOW DESIGN: N8N Price Monitor

### Architecture
```
Weekly Schedule (Saturday 9 AM)
  → Set Target Prices (11 components with thresholds)
  → Fetch PCPartPicker Prices (web scraping or RSS)
  → Fetch Reddit r/buildapcsales (API)
  → Compare Prices & Filter Deals (calculate savings)
  → IF deals found:
      → Format Data for Claude
      → Claude API Analysis (Sonnet or Haiku)
      → Parse Claude Response
      → Send Notification (Email/Telegram/Home Assistant)
      → Log to Database (optional price history)
```

### Key Features
- **Smart deal detection:** 3-tier system (Fair/Great/Buy Now)
- **AI analysis:** Claude evaluates deal quality, compatibility, timing
- **Multi-source data:** PCPartPicker prices + Reddit community deals
- **Black Friday mode:** Special analysis during holiday shopping season
- **Cost-effective:** $1.50-6/year API costs with potential savings of $100-200

### Claude Analysis Questions
1. Which deals require immediate action?
2. Which deals are worth considering but not urgent?
3. Any compatibility or quality concerns at these prices?
4. Seasonal timing advice (wait for Black Friday/Cyber Monday?)
5. Estimated total cost if buying best deals today?

### Notification Options
- **Email:** HTML-formatted report with deal details
- **Telegram:** Mobile push notifications
- **Home Assistant:** Persistent notification with dashboard card
- **All options can be used simultaneously**

### Cost Optimization
- Claude Sonnet: ~$0.10-0.15/week = $6/year
- Claude Haiku: ~$0.02-0.03/week = $1.50/year (cheaper, still good)
- HTTP requests: Free
- Notifications: Free
- **ROI:** Finding ONE $50 deal pays for 8+ years of monitoring

### Error Handling
- PCPartPicker fetch failures → Continue with Reddit data only
- Claude API errors → Send fallback notification with raw deals
- Workflow errors → Admin notification + error logging

## CURRENT PROJECT STATE

### Completed Planning
- ✅ Server use cases documented (12+ applications in CSV)
- ✅ N8N price monitoring workflow fully designed
- ✅ Component list with target/deal/buy-now prices (9 items)
- ✅ Claude integration strategy with prompt templates
- ✅ Cost analysis ($1.50-6/year for automation)
- ✅ Multi-notification strategy (Email/Telegram/HA)
- ✅ Black Friday special mode designed
- ✅ Error handling procedures defined

### Not Yet Started
- ❌ Server hardware specifications (CPU, RAM, storage, etc.)
- ❌ OS selection (Unraid? TrueNAS? Proxmox? Ubuntu?)
- ❌ Budget determination for server build
- ❌ N8N workflow implementation (design exists, not built)
- ❌ Price monitoring database schema
- ❌ PCPartPicker web scraping implementation
- ❌ Reddit API integration
- ❌ Claude API credential setup
- ❌ Notification service configuration
- ❌ Testing and validation

### Next Steps (Priority Order)

#### 1. Server Hardware Planning (Est: 4-6 hours)
- Analyze workload requirements from `Home server uses.csv`
- Determine CPU needs (continuous Docker containers + occasional heavy processing)
- Calculate RAM requirements (Plex + Immich + n8n + databases + VMs?)
- Plan storage (photos, media, backups - high capacity needed)
- Select OS (Unraid popular for mixed workloads, Docker, SMB)
- Price out components
- Validate compatibility

#### 2. Budget & Purchase Strategy (Est: 1-2 hours)
- Set total budget for server upgrade
- Prioritize components (what to buy now vs. later)
- Determine if price monitoring workflow is needed before buying
- Research Black Friday/Cyber Monday timing (if applicable)

#### 3. Build N8N Price Monitoring (Est: 6-8 hours)
- Set up n8n instance (Docker on current system or new server)
- Obtain Claude API key from anthropic.com
- Create workflow nodes per design document
- Configure PCPartPicker scraping/RSS
- Set up Reddit API access
- Test Claude prompt and analysis quality
- Configure email/Telegram/HA notifications
- Validate error handling
- Test with manual trigger before enabling weekly schedule

#### 4. Price History Database (Optional, Est: 2-3 hours)
- Design SQLite or PostgreSQL schema
- Create price_history table
- Integrate logging into n8n workflow
- Set up Home Assistant sensor to display price trends
- Create dashboard cards for visualization

#### 5. Monitor & Buy (Ongoing)
- Let workflow run weekly
- Review Claude recommendations
- Track deals vs. targets
- Purchase when buy-now thresholds hit
- Update workflow with new components if build plan changes

## FILE ORGANIZATION
```
Server Upgrade/
├── PROJECT_INSTRUCTIONS.md (this file)
├── Home server uses.csv (use case analysis)
├── n8n-price-monitor.md (complete workflow design)
│
├── PLANNED (not yet created):
│   ├── hardware_specs.md (server component selection)
│   ├── budget_analysis.md (cost breakdown)
│   ├── n8n_workflow_export.json (actual workflow)
│   ├── price_history_schema.sql (database design)
│   ├── setup_instructions.md (implementation guide)
│   └── purchase_tracking.md (what's been bought)
```

## DESIGN DECISIONS & RATIONALE

### Why N8N for Price Monitoring?
- **Visual workflow builder** - Easier than scripting
- **Built-in integrations** - HTTP, email, databases
- **Self-hosted** - Runs on your server (free)
- **Extensible** - Easy to add more components or change logic

### Why Claude for Analysis?
- **Context awareness** - Understands seasonal sales, compatibility issues
- **Better than simple price alerts** - Explains WHY to buy or wait
- **Affordable** - $1.50-6/year is negligible
- **Haiku option** - Even cheaper if Sonnet is overkill
- **Prompt caching** - Can optimize costs further if analyzing large component lists

### Why Weekly Schedule?
- **Avoids spam** - Not bombarding you daily
- **Saturday timing** - Weekend to review deals
- **Catches weekend sales** - Many retailers post Friday/Saturday
- **Manual trigger available** - Can check anytime if needed

### Why These Components?
List optimized for:
- **Mid-range performance** - i5-12400 is excellent value
- **Photo/media work** - 32GB RAM, good storage
- **Low noise** - Fractal Define 7 case, quality cooler
- **Advanced networking** - pfSense for monitoring/management, dedicated WiFi 6 AP
- **Smart home ready** - SkyConnect hub for multi-protocol device support
- **Budget-conscious** - Total ~$1,285, but willing to wait for $1,003 deals

### Why Protectli VP2420 (pfSense)?
- **Deep traffic monitoring** - ntopng integration for real-time protocol/device analysis
- **Network automation** - API access for n8n workflows (automated alerts, decisions)
- **Advanced firewall** - Custom rules, VLANs for network segmentation
- **Security** - Intrusion detection (Suricata/Snort), pfBlockerNG for DNS filtering
- **Self-hosted** - Complete control, no cloud dependencies
- **Low power** - Fanless, silent, runs 24/7 efficiently
- **Expandable** - Add VPN, multiple subnets, IoT isolation as needed

### Why TP-Link EAP660 HD (WiFi AP)?
- **Better performance** - Dedicated AP outperforms consumer router in AP mode
- **Centrally managed** - Omada controller (can run on server)
- **Professional features** - Multiple SSIDs, VLAN support, guest networks
- **Scalable** - Add more APs for mesh coverage without replacing router
- **Separates concerns** - pfSense handles routing, EAP handles wireless only

### Why Home Assistant SkyConnect?
- **Multi-protocol hub** - Zigbee + Thread/Matter in single USB dongle
- **No vendor lock-in** - Works with all Zigbee/Thread devices regardless of brand
- **Future-proof** - Matter is the new unified smart home standard
- **Local control** - All device communication stays on local network
- **Eliminates multiple hubs** - Replaces Hue Bridge, SmartThings, etc.
- **Direct HA integration** - Native support, no cloud required

**Supported Protocols:**
- **Zigbee:** Sensors, switches, bulbs, locks (Aqara, IKEA, Philips Hue, Sengled)
- **Thread/Matter:** Next-gen devices (Eve, Nanoleaf, future smart home products)
- **Z-Wave (optional):** Requires separate USB stick if needed

## INTERACTION GUIDELINES

### When Working on Server Planning
1. **Review use case CSV** - Understand all workload requirements
2. **Ask about priorities** - Which services are most important?
3. **Consider growth** - Will photo library expand significantly?
4. **Check current hardware** - What's being upgraded from?
5. **Validate AI requirements** - Some services need GPU? (Immich ML, etc.)

### When Working on Price Monitoring
1. **Test incrementally** - Build workflow node by node
2. **Validate prompts** - Does Claude give useful advice?
3. **Check rate limits** - PCPartPicker and Reddit have limits
4. **Start with manual trigger** - Don't enable weekly schedule until tested
5. **Monitor costs** - Track actual Claude API usage

### Useful Commands
```bash
# Run n8n (Docker)
docker run -it --rm --name n8n -p 5678:5678 -v ~/.n8n:/home/node/.n8n n8nio/n8n

# Test PCPartPicker scraping
curl -s https://pcpartpicker.com/product/tLKKHx/ | grep -oP 'price">[^<]+'

# Test Reddit API
curl -H "User-Agent: n8n-monitor/1.0" https://www.reddit.com/r/buildapcsales/new.json?limit=10

# Monitor n8n logs
docker logs -f n8n

# Query price history (if using SQLite)
sqlite3 price_history.db "SELECT * FROM price_history WHERE component_name LIKE '%i5-12400%' ORDER BY timestamp DESC LIMIT 10;"

# pfSense API test (replace with your pfSense IP/credentials)
curl -k -u admin:pfsense https://192.168.1.1/api/v1/system/status

# Monitor network traffic with ntopng (via pfSense)
# Access at https://pfsense-ip:3000

# Home Assistant SkyConnect device info
ls -l /dev/serial/by-id/usb-Nabu_Casa_SkyConnect*

# Check Zigbee network status in Home Assistant
# Navigate to Settings > Devices & Services > Zigbee Home Automation
```

### Key Files
- `Home server uses.csv` - Complete use case inventory
- `n8n-price-monitor.md` - Full workflow design document with node configurations
- `PROJECT_INSTRUCTIONS.md` - This file (overview and guidance)

## FUTURE ENHANCEMENTS (Ideas)

### Server Build
- **GPU consideration** - For Immich machine learning, Plex transcoding
- **RAID configuration** - Redundancy for photo/media storage
- **UPS integration** - Automatic shutdown on power loss
- **Remote access** - Tailscale for secure external access
- **Backup strategy** - Off-site backups for critical data

### Price Monitoring
- **Multi-build support** - Track different PC builds simultaneously
- **Dynamic target prices** - Adjust based on season (higher in summer, lower Black Friday)
- **Component priority weighting** - Focus Claude analysis on most important parts
- **Price history charts** - Home Assistant graphs showing trends
- **Auto-buy integration** - (Advanced) Trigger purchase via Selenium if deal hits threshold

## CONTEXT FOR AI ASSISTANTS

### Project Maturity: Early Planning
- **Server hardware:** Use cases defined, specs NOT determined
- **Price monitoring:** Complete design document, NOT implemented

### Common User Requests
- "Help me choose server specs" → Analyze CSV, recommend hardware
- "Build the price monitoring workflow" → Implement n8n design
- "Is this a good deal?" → Can simulate Claude's analysis
- "Optimize the workflow" → Review prompts, reduce costs
- "Track price history" → Implement database logging

### Key Context to Maintain
- **Budget sensitivity** - Looking for deals, willing to wait
- **Self-hosting preference** - Privacy and control important
- **Mixed workload** - Server needs to handle continuous + bursty loads
- **AI integration** - Multiple services need AI for smart features
- **Long-term value** - Patient buyer, willing to monitor for months

### Project Personality
This is a **thoughtful, patient builder** who:
- Plans thoroughly before purchasing
- Values automation and smart tools
- Appreciates AI assistance for decision-making
- Wants quality components at good prices
- Self-hosts for privacy and learning

---

**For Future Sessions:** This project has two distinct phases - server hardware planning (not started) and price monitoring implementation (design complete). Clarify which the user wants to work on before proceeding. The CSV file contains valuable use case data that should inform hardware selection.
