# n8n PC Parts Price Monitoring Workflow

## Overview
This workflow monitors PC component prices weekly, uses Claude to analyze deals intelligently, and sends notifications when good deals are found.

**Trigger:** Every Saturday at 9:00 AM  
**Estimated Runtime:** 2-3 minutes  
**API Costs:** ~$0.50-1.00/month (Claude API)  
**Complexity:** Intermediate

---

## Workflow Architecture

```
Schedule Trigger (Weekly)
    ↓
Fetch PCPartPicker Prices
    ↓
Fetch Reddit r/buildapcsales
    ↓
Compare to Target Prices
    ↓
Filter: Any Deals Found?
    ↓ (Yes)
Format Data for Claude
    ↓
Claude API: Analyze Deals
    ↓
Parse Claude Response
    ↓
Send Notification (Email/Telegram/HA)
    ↓
Log to Database (Optional)
```

---

## Node-by-Node Configuration

### 1. Schedule Trigger
**Node Type:** `Schedule Trigger`

**Configuration:**
- **Trigger Interval:** Weekly
- **Day:** Saturday
- **Time:** 09:00 (or your preferred time)
- **Timezone:** America/Chicago (adjust for your location)

**Why Saturday?**
- Gives you weekend to review deals
- Many retailers post weekend sales Friday/Saturday
- Less email clutter during workweek

**Alternative:** Every Friday at 8 PM to catch weekend sales early

---

### 2. Set Target Prices
**Node Type:** `Set` or `Code`

**Purpose:** Define your target prices and "buy now" thresholds

**Configuration (Set node):**
```json
{
  "components": [
    {
      "name": "Intel i5-12400",
      "category": "CPU",
      "target_price": 180,
      "great_deal": 165,
      "buy_now": 155,
      "current_price": null,
      "url": "https://pcpartpicker.com/product/tLKKHx/intel-core-i5-12400-25-ghz-6-core-processor-bx8071512400",
      "keywords": ["i5-12400", "12400", "intel 12400"]
    },
    {
      "name": "ASUS Prime B660-PLUS D4",
      "category": "Motherboard",
      "target_price": 145,
      "great_deal": 135,
      "buy_now": 125,
      "current_price": null,
      "url": "https://pcpartpicker.com/product/...",
      "keywords": ["B660-PLUS", "B660M-A WIFI", "B660 motherboard"]
    },
    {
      "name": "Corsair Vengeance 32GB DDR4-3200",
      "category": "RAM",
      "target_price": 85,
      "great_deal": 75,
      "buy_now": 65,
      "current_price": null,
      "url": "https://pcpartpicker.com/product/...",
      "keywords": ["32GB DDR4-3200", "2x16GB DDR4", "Corsair Vengeance 32GB"]
    },
    {
      "name": "Thermalright Peerless Assassin 120 SE",
      "category": "Cooler",
      "target_price": 40,
      "great_deal": 35,
      "buy_now": 30,
      "current_price": null,
      "keywords": ["Thermalright PA120", "Peerless Assassin"]
    },
    {
      "name": "WD Blue SN580 1TB",
      "category": "NVMe",
      "target_price": 65,
      "great_deal": 55,
      "buy_now": 48,
      "current_price": null,
      "keywords": ["WD SN580", "Crucial P3 Plus 1TB", "1TB NVMe"]
    },
    {
      "name": "Fractal Define 7",
      "category": "Case",
      "target_price": 170,
      "great_deal": 155,
      "buy_now": 140,
      "current_price": null,
      "keywords": ["Define 7", "Fractal Define", "Node 804"]
    },
    {
      "name": "Corsair RM550x",
      "category": "PSU",
      "target_price": 85,
      "great_deal": 75,
      "buy_now": 65,
      "current_price": null,
      "keywords": ["RM550x", "Seasonic Focus GX-550", "550W gold modular"]
    },
    {
      "name": "Protectli VP2420",
      "category": "Router/Firewall",
      "target_price": 250,
      "great_deal": 230,
      "buy_now": 210,
      "current_price": null,
      "keywords": ["Protectli VP2420", "VP2420", "pfSense appliance", "Protectli 4 port"]
    },
    {
      "name": "TP-Link EAP660 HD",
      "category": "WiFi AP",
      "target_price": 150,
      "great_deal": 130,
      "buy_now": 110,
      "current_price": null,
      "keywords": ["EAP660 HD", "EAP660", "Omada WiFi 6", "TP-Link access point"]
    },
    {
      "name": "Intel 2.5GbE NIC",
      "category": "Network",
      "target_price": 40,
      "great_deal": 35,
      "buy_now": 30,
      "current_price": null,
      "keywords": ["I225-V", "2.5GbE PCIe", "Intel 2.5 gigabit"]
    },
    {
      "name": "Home Assistant SkyConnect",
      "category": "Smart Home Hub",
      "target_price": 35,
      "great_deal": 30,
      "buy_now": 25,
      "current_price": null,
      "keywords": ["SkyConnect", "Home Assistant SkyConnect", "Zigbee Thread dongle"]
    }
  ],
  "total_target": 1285,
  "total_great_deal": 1150,
  "total_buy_now": 1003
}
```

---

### 3. Fetch PCPartPicker Prices
**Node Type:** `HTTP Request` (multiple nodes, one per component)

**Method 1: PCPartPicker RSS Feed (EASIEST)**
```
URL: https://pcpartpicker.com/products/cpu/fetch/?mode=rss
Method: GET
Response Format: XML
```

**Parse with:** `XML` node → extract prices

**Method 2: Web Scraping (MORE RELIABLE)**
- Use `HTTP Request` + `HTML Extract` nodes
- Target each component's PCPartPicker page
- Extract current price from HTML

**Example for CPU:**
```
URL: https://pcpartpicker.com/product/tLKKHx/intel-core-i5-12400-25-ghz-6-core-processor-bx8071512400
Method: GET
CSS Selector: .td__price
```

**Method 3: Use PCPartPicker API** (if available - check their terms)

**Output:** Update `current_price` field for each component

---

### 4. Fetch Reddit r/buildapcsales
**Node Type:** `HTTP Request`

**Configuration:**
```
URL: https://www.reddit.com/r/buildapcsales/new.json?limit=50
Method: GET
Headers:
  User-Agent: "n8n-price-monitor/1.0"
```

**Response:** JSON with recent posts

**Follow-up Node: `Code` (JavaScript)**
```javascript
// Filter Reddit posts for your components
const components = $input.item.json.components;
const redditPosts = $input.all()[1].json.data.children;

const relevantDeals = [];

for (const component of components) {
  for (const post of redditPosts) {
    const title = post.data.title.toLowerCase();
    const hasKeyword = component.keywords.some(keyword => 
      title.includes(keyword.toLowerCase())
    );
    
    if (hasKeyword) {
      relevantDeals.push({
        component: component.name,
        reddit_title: post.data.title,
        reddit_url: 'https://reddit.com' + post.data.permalink,
        upvotes: post.data.ups,
        comments: post.data.num_comments,
        posted: new Date(post.data.created_utc * 1000)
      });
    }
  }
}

return { json: { relevant_deals: relevantDeals } };
```

---

### 5. Compare Prices & Filter Deals
**Node Type:** `Code` (JavaScript)

**Purpose:** Identify which components have good deals

```javascript
const components = $input.item.json.components;
const dealsFound = [];
const urgentDeals = [];

for (const component of components) {
  if (!component.current_price) continue;
  
  const price = component.current_price;
  const percentOff = ((component.target_price - price) / component.target_price) * 100;
  
  let dealQuality = null;
  
  if (price <= component.buy_now) {
    dealQuality = "BUY NOW";
    urgentDeals.push(component);
  } else if (price <= component.great_deal) {
    dealQuality = "GREAT DEAL";
    dealsFound.push(component);
  } else if (price <= component.target_price) {
    dealQuality = "FAIR PRICE";
  }
  
  if (dealQuality) {
    dealsFound.push({
      ...component,
      deal_quality: dealQuality,
      savings: component.target_price - price,
      percent_off: percentOff.toFixed(1)
    });
  }
}

// Calculate total savings if all deals bought
const totalSavings = dealsFound.reduce((sum, deal) => sum + deal.savings, 0);

return {
  json: {
    deals_found: dealsFound,
    urgent_deals: urgentDeals,
    total_deals: dealsFound.length,
    total_savings: totalSavings,
    timestamp: new Date().toISOString()
  }
};
```

---

### 6. IF Node: Any Deals Found?
**Node Type:** `IF`

**Configuration:**
```
Condition: {{ $json.total_deals }} > 0
```

**True:** Continue to Claude analysis  
**False:** Skip to "No Deals" notification (optional)

---

### 7. Format Data for Claude
**Node Type:** `Code` (JavaScript)

**Purpose:** Create a well-formatted prompt for Claude

```javascript
const data = $input.item.json;
const deals = data.deals_found;
const redditDeals = $input.all().find(item => item.json.relevant_deals)?.json.relevant_deals || [];

// Build prompt for Claude
let prompt = `You are helping me monitor prices for a PC build. Here's today's price check:

BUILD SUMMARY:
- Target total: $1,065
- Great deal total: $968
- Buy now total: $858

DEALS FOUND TODAY (${deals.length} components):

`;

for (const deal of deals) {
  prompt += `
${deal.name} (${deal.category})
- Current Price: $${deal.current_price}
- Target: $${deal.target_price} | Great Deal: $${deal.great_deal} | Buy Now: $${deal.buy_now}
- Deal Quality: ${deal.deal_quality}
- Savings: $${deal.savings} (${deal.percent_off}% off)
- URL: ${deal.url}
`;
}

if (redditDeals.length > 0) {
  prompt += `\n\nRELEVANT REDDIT DEALS (past 24 hours):\n`;
  for (const reddit of redditDeals.slice(0, 5)) {
    prompt += `- ${reddit.reddit_title} (${reddit.upvotes} upvotes)\n  ${reddit.reddit_url}\n`;
  }
}

prompt += `

ANALYSIS NEEDED:
1. Which deals should I act on immediately?
2. Which deals are worth considering but not urgent?
3. Any concerns about component compatibility or quality at these prices?
4. Given it's ${new Date().toLocaleDateString('en-US', {month: 'long'})}, should I wait for better sales (e.g., Black Friday)?
5. What's my estimated total cost if I buy the best deals today?

Please be concise but specific. Format your response with clear sections.`;

return { json: { claude_prompt: prompt } };
```

---

### 8. Call Claude API
**Node Type:** `HTTP Request`

**Configuration:**
```
URL: https://api.anthropic.com/v1/messages
Method: POST
Authentication: Header Auth
  Name: x-api-key
  Value: {{ $credentials.anthropicApi.apiKey }}

Headers:
  anthropic-version: 2023-06-01
  content-type: application/json

Body (JSON):
{
  "model": "claude-sonnet-4-5-20250929",
  "max_tokens": 2000,
  "messages": [
    {
      "role": "user",
      "content": "{{ $json.claude_prompt }}"
    }
  ]
}
```

**Cost:** ~$0.03-0.05 per analysis (very affordable)

**Alternative:** Use Claude Haiku for even cheaper analysis (~$0.01):
```json
"model": "claude-haiku-3-5-20241022"
```

---

### 9. Parse Claude Response
**Node Type:** `Code` (JavaScript)

```javascript
const claudeResponse = $input.item.json.content[0].text;
const originalData = $input.all().find(item => item.json.deals_found).json;

return {
  json: {
    analysis: claudeResponse,
    deals: originalData.deals_found,
    urgent_deals: originalData.urgent_deals,
    total_savings: originalData.total_savings,
    timestamp: originalData.timestamp
  }
};
```

---

### 10. Send Notification
**Node Type:** Multiple options (choose one or use several)

#### **Option A: Email**
**Node Type:** `Send Email`

**Configuration:**
```
To: your-email@example.com
Subject: 🔔 PC Build Deals - {{ new Date().toLocaleDateString() }}
Email Type: HTML

Body:
<h2>PC Build Price Alert</h2>
<p><strong>{{ $json.deals.length }} deals found this week</strong></p>
<p>Potential savings: ${{ $json.total_savings }}</p>

<h3>Claude's Analysis:</h3>
<pre style="white-space: pre-wrap;">{{ $json.analysis }}</pre>

<h3>Deal Details:</h3>
<ul>
{{#each $json.deals}}
  <li>
    <strong>{{this.name}}</strong> - ${{this.current_price}}
    <br>Deal Quality: {{this.deal_quality}}
    <br>Savings: ${{this.savings}} ({{this.percent_off}}% off)
    <br><a href="{{this.url}}">View on PCPartPicker</a>
  </li>
{{/each}}
</ul>
```

#### **Option B: Telegram**
**Node Type:** `Telegram`

**Configuration:**
```
Chat ID: {{ $credentials.telegram.chatId }}
Message:
🔔 *PC Build Deals - {{ new Date().toLocaleDateString() }}*

Found *{{ $json.deals.length }} deals* with potential savings of *${{ $json.total_savings }}*

*Claude's Analysis:*
{{ $json.analysis }}

*Deals:*
{{ $json.deals.map(d => `• ${d.name}: $${d.current_price} (${d.deal_quality})`).join('\n') }}
```

#### **Option C: Home Assistant Notification**
**Node Type:** `Home Assistant`

**Configuration:**
```
Domain: notify
Service: mobile_app_your_phone
Service Data:
{
  "message": "Found {{ $json.deals.length }} PC deals. Potential savings: ${{ $json.total_savings }}",
  "title": "PC Build Price Alert",
  "data": {
    "url": "{{ $json.deals[0].url }}",
    "clickAction": "{{ $json.deals[0].url }}"
  }
}
```

#### **Option D: Persistent Notification (Home Assistant)**
Create a dashboard card showing current best deals:

```
Domain: notify
Service: persistent_notification
Service Data:
{
  "title": "PC Build Deals",
  "message": "{{ $json.analysis }}",
  "notification_id": "pc_build_deals"
}
```

---

### 11. Log to Database (OPTIONAL)
**Node Type:** `Postgres` or `SQLite`

**Purpose:** Track price history over time

**Table Schema:**
```sql
CREATE TABLE price_history (
  id SERIAL PRIMARY KEY,
  component_name VARCHAR(255),
  category VARCHAR(50),
  price DECIMAL(10,2),
  target_price DECIMAL(10,2),
  deal_quality VARCHAR(20),
  timestamp TIMESTAMP DEFAULT NOW()
);
```

**Insert Query:**
```sql
INSERT INTO price_history (component_name, category, price, target_price, deal_quality)
VALUES (
  '{{ $json.name }}',
  '{{ $json.category }}',
  {{ $json.current_price }},
  {{ $json.target_price }},
  '{{ $json.deal_quality }}'
);
```

**Benefits:**
- Track price trends over time
- Visualize in Home Assistant
- Know when to buy based on historical patterns

---

## Special: Black Friday Mode

### Additional Node: Black Friday Detector
**Node Type:** `Code` (JavaScript)

**Insert BEFORE Claude API call:**

```javascript
const now = new Date();
const month = now.getMonth(); // 0-11
const day = now.getDate();

// Black Friday is 4th Friday of November
// Approximate: Nov 22-29
const isBlackFridayWeek = (month === 10 && day >= 20) || (month === 11 && day <= 2);

let blackFridayPrompt = "";

if (isBlackFridayWeek) {
  blackFridayPrompt = `

🎯 BLACK FRIDAY CONTEXT:
It's currently Black Friday week! This is THE best time to buy PC components.
- Analyze these deals with extra scrutiny
- Compare to typical Black Friday discounts (15-30% for most components)
- Recommend BUYING NOW if deals are 20%+ off
- Note if we should wait a few more days for Cyber Monday (Dec 2)
`;
}

// Add to existing prompt
const updatedPrompt = $input.item.json.claude_prompt + blackFridayPrompt;

return { json: { claude_prompt: updatedPrompt } };
```

---

## Cost Analysis

### Weekly Operation Costs:
- **Claude API (Sonnet):** ~$0.10-0.15/week = **$6/year**
- **Claude API (Haiku):** ~$0.02-0.03/week = **$1.50/year**
- **HTTP requests:** Free (unless rate-limited)
- **Email notifications:** Free (using personal email)
- **Telegram:** Free
- **Total:** **$1.50-6/year** depending on model choice

### Potential Savings:
- Finding ONE deal at $50 below target pays for **8+ years** of monitoring
- Average expected savings: $100-200 if patient over 2-3 months

**ROI: Extremely positive**

---

## Error Handling

### Add Error Catch Nodes:

**After PCPartPicker fetch:**
```
IF: $json.error exists
  → Send notification: "PCPartPicker fetch failed"
  → Continue with Reddit data only
```

**After Claude API:**
```
IF: Response status ≠ 200
  → Log error
  → Send fallback notification with raw deals (no analysis)
```

**After all nodes:**
```
Error Trigger node (catches workflow errors)
  → Send admin notification
  → Log to error database
```

---

## Advanced Features (Optional)

### 1. Price History Chart
Store prices in database, create Home Assistant graph:
```yaml
# Home Assistant configuration.yaml
sensor:
  - platform: sql
    db_url: postgresql://user:pass@localhost/n8n
    queries:
      - name: i5_12400_price
        query: >
          SELECT price FROM price_history 
          WHERE component_name = 'Intel i5-12400' 
          ORDER BY timestamp DESC LIMIT 1
        column: 'price'
```

### 2. Multi-Build Support
Duplicate workflow for different builds (gaming PC, NAS, HTPC)

### 3. Dynamic Target Prices
Adjust targets based on season:
- Summer: Higher targets (less sales)
- Nov-Dec: Lower targets (holiday sales)
- Jan-Feb: Lower targets (post-holiday clearance)

### 4. Component Priority
Add priority field (1-10) to focus Claude analysis on most important components first.

---

## Testing Your Workflow

### Before Going Live:

1. **Test each node individually** using the "Execute Node" button in n8n
2. **Use manual trigger** (instead of schedule) for testing
3. **Check Claude responses** - are they helpful?
4. **Verify notification delivery** - do you receive them?
5. **Test error scenarios** - what if PCPartPicker is down?

### First Week Checklist:
- ✅ Workflow executes successfully
- ✅ Prices are fetched correctly
- ✅ Claude provides useful analysis
- ✅ Notifications arrive as expected
- ✅ No false positives or spam

---

## Workflow Export (JSON)

Once you build this in n8n, you can export it as JSON. Here's the structure you'll create:

```json
{
  "name": "PC Build Price Monitor",
  "nodes": [
    {
      "name": "Weekly Schedule",
      "type": "n8n-nodes-base.scheduleTrigger",
      "position": [250, 300]
    },
    {
      "name": "Set Target Prices",
      "type": "n8n-nodes-base.set",
      "position": [450, 300]
    },
    // ... (continues with all nodes)
  ],
  "connections": {
    "Weekly Schedule": {
      "main": [[{ "node": "Set Target Prices" }]]
    },
    // ... (continues with all connections)
  }
}
```

---

## Maintenance

### Monthly Tasks:
- Review Claude's accuracy (is it giving good advice?)
- Update target prices if market shifts significantly
- Check for broken URLs (PCPartPicker links change)

### Quarterly Tasks:
- Review price history data
- Adjust deal thresholds based on actual savings achieved
- Consider adding/removing components from monitoring

---

## Next Steps

1. **Build your server** with the parts we specified
2. **Install n8n** via Docker on Unraid
3. **Set up Claude API key** (anthropic.com)
4. **Import this workflow** into n8n
5. **Test with manual trigger** before enabling weekly schedule
6. **Refine notifications** based on your preferences

**When you're ready to build this, I can help you:**
- Write the specific n8n JSON export
- Debug any API connection issues
- Optimize Claude prompts for better analysis
- Integrate with your Home Assistant setup

Good luck with Black Friday shopping! 🛒