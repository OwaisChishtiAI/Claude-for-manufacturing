# Claude-for-manufacturing

```markdown
# CNC Machine Shop Quoting Demo — Claude for Manufacturing

A complete, ready-to-run sample dataset and prompt workflow for testing Anthropic's **Claude for Manufacturing** plugin (`customer-inquiry-intake` and `quote-build` skills). 

This repository simulates a realistic Request for Quote (RFQ) for a **4-Port Hydraulic Manifold Block (6061-T6 Aluminum)** across two quantity tiers (**25 pcs** vs. **100 pcs**), allowing CNC machine shops and manufacturing consultants to validate automated CAD spec parsing, ERP inventory checks, machine/utility costing, and two-tier quotation generation without exposing live production data.

---

## Repository Structure

```text
cnc-quoting-demo/
├── 01_rfq_email.txt                  # Customer inquiry, target delivery, finish & packaging specs
├── 02_cad_drawing_spec.txt           # STEP bounding box, GD&T tolerances, BOM, & missing callout test
├── 03_inventory_and_materials.csv    # Raw stock, hardware availability, reserved qty & lead times
├── 04_shop_rates_and_utilities.csv   # 3-axis/5-axis machine rates, kW power draw & burdened labor
├── 05_historical_similar_jobs.csv    # Closed job actuals (setup hrs, cycle times, scrap %) for benchmarking
└── README.md                         # Setup and execution guide

```

### Embedded Shop-Floor Validation Scenarios

To verify that Claude enforces real manufacturing guardrails rather than blindly multiplying numbers, the dataset includes three intentional edge cases:

1. **Net vs. Physical Inventory Trap:** `03_inventory_and_materials.csv` shows `40` aluminum bars on hand, but `10` are reserved (`30` net available)—covering the **25-pc** tier immediately while triggering a **5-day mill restock** for the **100-pc** tier.
2. **BOM Multiplier Shortfall:** Each assembly requires `4` SAE-8 plugs (`400` total for 100 units), while net available stock is `380` (`500` on hand − `120` reserved), flagging a 20-plug restock.
3. **Missing Engineering Callout:** `02_cad_drawing_spec.txt` specifies Clear Type II Anodize (`MIL-A-8625`) alongside a tight valve bore (`45.00 mm +0.02/-0.00 mm`) without specifying bore masking—testing whether Claude pauses to ask for clarification before finalizing the quote.

---

## Step 1: How to Add the "Claude for Manufacturing" Plugin

You can enable **Claude for Manufacturing** in **Claude Desktop**, **Claude Web (claude.ai)**, or **Claude Code** via Anthropic's plugin marketplace:

### Option A: Claude Desktop / Web (claude.ai)

1. Open **Claude** (`claude.ai` or the Claude Desktop app) and ensure you are signed in to a Pro, Team, or Enterprise account.
2. Click your **Profile / Settings** icon in the bottom-left corner and navigate to **Plugins** (or **Customize → Plugins**).
3. Select **Browse Plugins** / **Marketplace** and search for **`Claude for Manufacturing`** (or **`manufacturing`**).
4. Click **Install / Enable** on the official Anthropic **Manufacturing** plugin.
5. *(Optional)* Under the plugin's **Connectors** settings, you can link live tools such as **Autodesk Fusion MCP**, **NetSuite**, **Infor**, or **Microsoft 365**—or leave them unconfigured to run directly against local CSV/TXT files as shown in this demo.

### Option B: Claude Code (CLI)

If you prefer running the workflow directly inside your terminal in this cloned repository:

1. Launch Claude Code inside the project directory:
```bash
claude

```


2. Install the manufacturing plugin from the Anthropic marketplace:
```text
/plugin marketplace add anthropics/knowledge-work-plugins
/plugin install manufacturing@knowledge-work-plugins

```


3. Verify the skills are loaded by typing `/skills` (you should see `customer-inquiry-intake`, `quote-build`, `po-to-quote-verification`, etc.).

---

## Step 2: How to Run This Demo Project

### 1. Create a Claude Project & Upload the Dataset

1. Open Claude and go to **Projects** in the left sidebar, then click **+ New Project** (e.g., `CNC Quoting Demo`).
2. In the **Project Knowledge / Files** panel on the right, upload all 5 dataset files from this repository:
* `01_rfq_email.txt`
* `02_cad_drawing_spec.txt`
* `03_inventory_and_materials.csv`
* `04_shop_rates_and_utilities.csv`
* `05_historical_similar_jobs.csv`



### 2. Run Prompt 1: RFQ Intake & Inventory/Engineering Gap Check

Start a new chat inside your project and run the `customer-inquiry-intake` workflow:

```text
Review 01_rfq_email.txt and 02_cad_drawing_spec.txt. Run an RFQ intake check: summarize the scope, verify our raw material and hardware availability in 03_inventory_and_materials.csv for both the 25-pc and 100-pc tiers, and list any missing engineering questions we must ask the buyer before releasing the quote.

```

**Expected Output:**

* Scope summary (Part `AF-HM-402 Rev C`, 6061-T6 Aluminum with MTRs, Clear Type II Anodize, 4× SAE plug assembly).
* Inventory table confirming immediate stock for **25 pcs**, and flagging a **70-bar aluminum shortfall** (+5 days lead time) and **20-plug shortfall** (+2 days lead time) for **100 pcs**.
* Engineering clarification flagging the missing **Pocket 1 bore masking** specification prior to anodizing.

### 3. Run Prompt 2: Cost Build & Two-Tier Quotation

In the same chat thread (once assumptions are confirmed), run the `quote-build` workflow:

```text
Build a complete quotation for 25 pcs and 100 pcs using 04_shop_rates_and_utilities.csv and benchmark against 05_historical_similar_jobs.csv. Apply a 28% target gross margin. Generate both our Internal Cost Breakdown (showing setup, machine, labor, utility, tooling, material, and outside processing costs) and the Customer-Facing Quote.

```

**Expected Output:**

* **Internal Cost Sheet:** Detailed breakdown of setup amortization, DMG MORI 5-axis spindle hours, kW utility overhead, carbide tooling amortization, scrap allowance, and outside anodizing—benchmarked against `JOB-2025-1104` and `JOB-2026-0219`.
* **Customer-Facing Quote:** Clean commercial quote showing unit prices, extended totals, and staggered delivery lead times (3 weeks ARO for 25 pcs vs. 4 weeks ARO for 100 pcs) with internal margins and hourly shop rates stripped out.

---

## Customizing for Your Own Machine Shop

To adapt this template for live client demos or production quoting:

* **Update Machine Rates:** Edit `04_shop_rates_and_utilities.csv` with your shop's actual hourly machine rates, average kilowatt draw, operator-to-machine ratios, and setup rates.
* **Connect Live CAD:** Enable the **Autodesk Fusion MCP Server** (*Preferences → General → API* in Fusion) to let Claude read bounding boxes, hole counts, and material mass directly from `.f3d` or `.step` files instead of `02_cad_drawing_spec.txt`.
* **Sync Live ERP / Telemetry:** Export inventory snapshots from your ERP into `03_inventory_and_materials.csv` and feed actual spindle run hours from MTConnect/OPC UA/MQTT historians into `05_historical_similar_jobs.csv` to keep cycle-time estimates calibrated.

```

```
