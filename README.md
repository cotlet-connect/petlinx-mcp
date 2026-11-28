# PetLinx API integration and MCP server: connect PetLinx to ChatGPT, Claude and any AI agent

**PetLinx API integration and MCP server by Cotlet.dev: yes, Claude, ChatGPT and other AI agents can work in your PetLinx account.** PetLinx has no official MCP server and no ChatGPT or Claude app, and no public API documentation (checked 27 Nov 2026). Cotlet.dev connects your own signed-in PetLinx account to any AI agent, so you ask in plain words and the AI helps you list cancelled bookings, build client lists for a mailout, find lapsed recurring grooming, check deposits and prepaid credit and list vaccinations that expire.

## What you can ask

> List all cancelled bookings in the last 30 days with the client, pet, dates, deposit and cancellation reason, and total the lost revenue.

> Export clients with email, pets and last visit, filtered to those not seen in 8 weeks, into a sheet for my email tool.

> Find clients whose recurring grooming appointment ended or was not rebooked, with pet, last visit and usual style. Draft a rebooking text for each and send nothing.

> List boardings starting in the next 30 days with no deposit or a part payment, with the client phone. Take no payment.

> For tomorrow's daycare and boarding arrivals, show each client's prepaid credit balance and flag the ones running low so I can ask them to top up.

## What owners of grooming salons, boarding kennels, catteries and dog daycares on the PetLinx cloud version ask their AI to do in PetLinx

From owners of grooming salons, boarding kennels, catteries and dog daycares on the PetLinx cloud version' posts on Reddit, forums, review sites and the PetLinx help center (checked 27 Nov 2026).

| Job | Ask your AI | Make it repeat |
|---|---|---|
| List of cancelled bookings | "List all cancelled bookings in the last 30 days with the client, pet, dates, deposit and cancellation reason, and total the lost revenue." | Your own endpoint, called from a sheet or n8n |
| Clients list for a mailout | "Export clients with email, pets and last visit, filtered to those not seen in 8 weeks, into a sheet for my email tool." | Your own endpoint, called from a sheet or n8n |
| Grooming clients whose recurring visit lapsed | "Find clients whose recurring grooming appointment ended or was not rebooked, with pet, last visit and usual style. Draft a rebooking text for each and send nothing." | Weekly |
| Deposits on upcoming boardings | "List boardings starting in the next 30 days with no deposit or a part payment, with the client phone. Take no payment." | Weekly |
| Arrivals with prepaid credit left | "For tomorrow's daycare and boarding arrivals, show each client's prepaid credit balance and flag the ones running low so I can ask them to top up." | Daily |
| Vaccination dates that expire this month | "List pets with a vaccination expiring this month or already expired, with the owner's contact and upcoming bookings. Draft a reminder for each and send nothing." | Weekly |
| Weekly revenue and occupancy for the bookkeeper | "Put last week's invoices, payments and boarding occupancy into one table for my bookkeeper, since QuickBooks sync is not available yet." | Your own endpoint, called from a sheet or n8n |

Your AI asks you before it sends, books, replies or changes anything. Payments stay in your hands.

## PetLinx API

PetLinx has no public API documentation, and its integrations page lists only payments, SMS, email and QuickBooks (coming soon) (checked 27 Nov 2026). With Cotlet.dev you build your own PetLinx API: show your AI agent a job once in your signed-in PetLinx account, save it as an endpoint and call it from n8n, Make, Zapier or your own code. How it works: https://cotlet.dev/integrations/api/petlinx

Endpoints you can build in a few minutes (none of them exists until you build it):

- `lapsed-recurring-grooms`: Clients whose recurring grooming ended without a new booking
- `weekly-bookkeeping-table`: Invoices, payments and occupancy for a week

Call one with your Cotlet API key: `POST https://cotlet.dev/api/v1/custom/lapsed-recurring-grooms`. One call runs up to 90 seconds, writes wait for your OK, payments are blocked.

## Connect in 2 minutes

Get your API key at https://cotlet.dev/app and export it as `COTLET_API_KEY`.

### Claude Code

```bash
claude mcp add --transport http cotlet https://cotlet.dev/mcp/v1 --header "Authorization: Bearer $COTLET_API_KEY"
```

### ChatGPT

Settings → Apps → add connector URL `https://cotlet.dev/mcp/v1`, then sign in with Cotlet.dev. No API key needed.

### Cursor

Copy `.cursor/mcp.json` from this repo into your project:

```json
{
  "mcpServers": {
    "cotlet": {
      "url": "https://cotlet.dev/mcp/v1",
      "headers": {
        "Authorization": "Bearer ${COTLET_API_KEY}"
      }
    }
  }
}
```

## Run it locally (stdio)

This repo is a real MCP server. It speaks MCP over stdio, lists its PetLinx tools without any key, and forwards every tool call to the hosted Cotlet.dev server. The hosted URL above stays the recommended way. Use this when your client only starts local servers.

```json
{"mcpServers":{"petlinx":{"command":"uvx","args":["petlinx-mcp"],"env":{"COTLET_API_KEY":"your-key"}}}}
```

Or with Docker:

```bash
docker build -t petlinx-mcp .
docker run -i --rm -e COTLET_API_KEY petlinx-mcp
```

Tools: `petlinx_guide`, `petlinx_status`, `petlinx_open`, `petlinx_read`, `petlinx_click`, `petlinx_type`, `petlinx_close`. Without `COTLET_API_KEY` a tool call answers: "Set COTLET_API_KEY. Get a key at https://cotlet.dev/app".

## Command line

Python 3.10+, nothing else to install. From PyPI:

```bash
pip install petlinx-mcp        # or run it once: uvx petlinx-mcp connect
petlinx-mcp connect
```

Or straight from this repo:

```bash
export COTLET_API_KEY="your-key"
python3 petlinx_agent.py connect   # ready config for Claude Code, Cursor, ChatGPT
python3 petlinx_agent.py status    # is PetLinx ready in your Cotlet.dev account
python3 petlinx_agent.py guide     # PetLinx screens and sign-in link
python3 petlinx_agent.py read      # open PetLinx, read the page, close the browser
python3 petlinx_agent.py tools     # list Cotlet.dev tools
python3 petlinx_agent.py serve     # start the stdio MCP server (same as no argument)
```

## What you can ask your AI to do in PetLinx

These are real jobs PetLinx users asked about. Cotlet lets ChatGPT, Claude or any MCP client do them in your own signed-in PetLinx account.

### Cancellations and deposits

#### Can ChatGPT or Claude list all my cancelled bookings in PetLinx and total the lost revenue?

Yes. With Cotlet, your agent opens the reports in your signed-in PetLinx cloud account and lists the last 30 days of cancelled bookings with client, pet, dates, deposit and cancellation reason. It adds up the lost revenue. It only reads, so nothing changes in PetLinx.

Ask your agent: "List all cancelled PetLinx bookings in the last 30 days with client, pet, dates, deposit and cancellation reason, and total the lost revenue."

As an API endpoint: Yes. Do the report once with your agent in Cotlet and save it as an endpoint, then call it every Monday from n8n, Make or Zapier to post last week's cancellations to Slack.

#### Can ChatGPT or Claude find upcoming boardings in PetLinx with no deposit or only a part payment?

Yes. PetLinx lets you add a deposit to a booking. With Cotlet, your agent reads the boardings starting in the next 30 days in your signed-in account and lists those with no deposit or a part payment, with the client's phone. It takes no payment and changes nothing.

Ask your agent: "List PetLinx boardings starting in the next 30 days with no deposit or a part payment, with the client phone. Take no payment."

As an API endpoint: Yes. Save the deposit check as an endpoint in Cotlet and call it every week from n8n, Make or Zapier to get the boardings that need a call.

#### Can ChatGPT or Claude show the prepaid credit left for tomorrow's PetLinx arrivals and flag low balances?

Partly. PetLinx shows a client's prepaid credit status when they arrive. With Cotlet, your agent checks tomorrow's daycare and boarding arrivals ahead of time, shows each client's credit balance and flags those running low, so you can ask them to top up. It only reads.

Ask your agent: "For tomorrow's PetLinx daycare and boarding arrivals, show each client's prepaid credit balance and flag the ones running low so I can ask them to top up."

As an API endpoint: Yes. Save the arrivals check as an endpoint in Cotlet and call it every afternoon from n8n, Make or Zapier to get the low-credit list.

### Clients and rebooking

#### How do I get a list of clients not seen in 8 weeks out of PetLinx for my email tool?

Yes. PetLinx has a way to extract and filter data for mailouts, done by hand in the app. With Cotlet, your agent collects clients with email, pets and last visit from your signed-in cloud account, keeps those not seen in 8 weeks and fills a sheet you keep. Nothing changes in PetLinx.

Ask your agent: "Export PetLinx clients with email, pets and last visit, filtered to those not seen in 8 weeks, into a sheet for my email tool."

As an API endpoint: Yes. Save the client list as an endpoint in Cotlet and call it each month from n8n, Make or a script to send the clients to your email tool.

#### Can ChatGPT or Claude find PetLinx grooming clients whose recurring visit lapsed and draft a rebooking text?

Yes. PetLinx can create recurring grooming appointments on its own. With Cotlet, your agent finds clients in your signed-in account whose recurring visit ended or was not rebooked, with pet, last visit and usual style, and drafts a rebooking text for each. Nothing is sent until you say yes.

Ask your agent: "Find PetLinx clients whose recurring grooming ended or was not rebooked, with pet, last visit and usual style. Draft a rebooking text for each and send nothing."

As an API endpoint: Yes. Save the lapsed-client list as an endpoint in Cotlet and call it every week from n8n, Make or Zapier to get who to message.

#### Can ChatGPT or Claude find the PetLinx pets whose vaccinations expire this month and remind the owners?

Yes. With Cotlet, your agent reads the Vaccinations expiry dates on each pet record in your signed-in PetLinx account and lists pets expired or ending this month, with the owner's contact and upcoming bookings. It drafts a reminder for each. Nothing is sent until you say yes.

Ask your agent: "List PetLinx pets with a vaccination expiring this month or already expired, with the owner's contact and upcoming bookings. Draft a reminder for each and send nothing."

As an API endpoint: Yes. Save the vaccination check as an endpoint in Cotlet and call it weekly from n8n, Make or Zapier to get the pets to chase.

### Bookkeeping

#### How do I send my bookkeeper last week's PetLinx revenue and occupancy when QuickBooks sync is not available?

Yes. PetLinx lists QuickBooks sync as coming soon. With Cotlet, your agent reads last week's invoices, payments and boarding occupancy in your signed-in cloud account and puts them in one table for your bookkeeper. It only reads, so nothing changes in PetLinx.

Ask your agent: "Put last week's PetLinx invoices, payments and boarding occupancy into one table for my bookkeeper."

As an API endpoint: Yes. Save the weekly table as an endpoint in Cotlet that returns JSON, and call it every Monday from n8n, Make or Zapier to fill a Google Sheet for your bookkeeper.

## Questions from PetLinx users

**Does PetLinx have an API?**

PetLinx has no public API documentation, and its integrations page lists only payments, SMS, email and QuickBooks (coming soon) (checked 27 Nov 2026). With Cotlet.dev you build your own PetLinx API on your signed-in account and call it from n8n, Make or your own code: https://cotlet.dev/integrations/api/petlinx

**How do I connect PetLinx to ChatGPT?**

Add Cotlet.dev as an app in ChatGPT (Settings → Apps, connector URL `https://cotlet.dev/mcp/v1`), sign in to PetLinx once in your Cotlet.dev Cloud Browser, and ask ChatGPT in plain words. No code and no PetLinx API key.

**Is there a way to use Claude with PetLinx?**

Yes. In Claude Code run the one-line `claude mcp add` command above; in the Claude app add `https://cotlet.dev/mcp/v1` as a custom connector. Claude then works in your own PetLinx account.

**Is there a PetLinx MCP server?**

PetLinx has no official MCP server for your account. Cotlet.dev is a hosted MCP server that works in your own PetLinx account for you, with Claude, ChatGPT, Cursor, Codex, n8n, Make and Zapier.

**Does PetLinx have an API or MCP server I can use for my business?**

PetLinx has no public API, no Zapier app and no official MCP server that we could find (checked 27 Nov 2026). Cotlet.dev works in your PetLinx cloud account in a browser, in ChatGPT and Claude, without an API key.

**Can I connect the desktop version of PetLinx to ChatGPT or Claude?**

Not the desktop version. Cotlet.dev works in a web browser, so it needs the cloud version at app.petlinx.com.

## Find it on

- [PetLinx on Cotlet.dev](https://cotlet.dev/integrations/mcp/petlinx?utm_source=github&utm_medium=readme&utm_campaign=petlinx&utm_content=find)
- [PyPI package petlinx-mcp](https://pypi.org/project/petlinx-mcp/)
- [Odel](https://odel.app/modules/cotlet/petlinx)
- [mcpbeat](https://mcpbeat.com/mcp-servers/cotlet/petlinx/)

## Also works with

- [Mangomint MCP](https://github.com/cotlet-connect/mangomint-mcp)
- [Wanderlog MCP](https://github.com/cotlet-connect/wanderlog-mcp)
- [SmugMug MCP](https://github.com/cotlet-connect/smugmug-mcp)
- [Garmin Connect MCP](https://github.com/cotlet-connect/garmin-mcp)
- [Housecall Pro MCP](https://github.com/cotlet-connect/housecall-pro-mcp)
- [Medium MCP](https://github.com/cotlet-connect/medium-mcp)
- [Crexi MCP](https://github.com/cotlet-connect/crexi-mcp)
- [DistroKid MCP](https://github.com/cotlet-connect/distrokid-mcp)
- [LinkedIn MCP](https://github.com/cotlet-connect/linkedin-mcp)
- [EstimateOne MCP](https://github.com/cotlet-connect/estimateone-mcp)
- [Google Search Console MCP](https://github.com/cotlet-connect/google-search-console-mcp)
- [Lichess MCP](https://github.com/cotlet-connect/lichess-mcp)
- [Strava MCP](https://github.com/cotlet-connect/strava-mcp)
- [StreamElements MCP](https://github.com/cotlet-connect/streamelements-mcp)
- [Meetup MCP](https://github.com/cotlet-connect/meetup-mcp)
- [AccuRanker MCP](https://github.com/cotlet-connect/accuranker-mcp)
- [GetYourGuide MCP](https://github.com/cotlet-connect/getyourguide-mcp)
- [Idealista MCP](https://github.com/cotlet-connect/idealista-mcp)
- [Riverside MCP](https://github.com/cotlet-connect/riverside-mcp)
- [Udemy MCP](https://github.com/cotlet-connect/udemy-mcp)
- [Faire MCP](https://github.com/cotlet-connect/faire-mcp)
- [Teachable MCP](https://github.com/cotlet-connect/teachable-mcp)
- [Vagaro MCP](https://github.com/cotlet-connect/vagaro-mcp)
- [Buildertrend MCP](https://github.com/cotlet-connect/buildertrend-mcp)
- [Zoopla MCP](https://github.com/cotlet-connect/zoopla-mcp)
- [Dribbble MCP](https://github.com/cotlet-connect/dribbble-mcp)
- [Hostelworld MCP](https://github.com/cotlet-connect/hostelworld-mcp)
- [Mashvisor MCP](https://github.com/cotlet-connect/mashvisor-mcp)
- [Rent Manager MCP](https://github.com/cotlet-connect/rent-manager-mcp)
- [ThriveCart MCP](https://github.com/cotlet-connect/thrivecart-mcp)
- [Fresha MCP](https://github.com/cotlet-connect/fresha-mcp)
- [Booksy MCP](https://github.com/cotlet-connect/booksy-mcp)
- [BookingKoala MCP](https://github.com/cotlet-connect/bookingkoala-mcp)
- [Milanote MCP](https://github.com/cotlet-connect/milanote-mcp)
- [Partiful MCP](https://github.com/cotlet-connect/partiful-mcp)
- [Contractor Foreman MCP](https://github.com/cotlet-connect/contractor-foreman-mcp)
- [Pixieset MCP](https://github.com/cotlet-connect/pixieset-mcp)
- [GlossGenius MCP](https://github.com/cotlet-connect/glossgenius-mcp)
- [ZenMaid MCP](https://github.com/cotlet-connect/zenmaid-mcp)
- [AroFlo MCP](https://github.com/cotlet-connect/aroflo-mcp)
- [Simpro MCP](https://github.com/cotlet-connect/simpro-mcp)
- [Workiz MCP](https://github.com/cotlet-connect/workiz-mcp)
- [Kickserv MCP](https://github.com/cotlet-connect/kickserv-mcp)
- [Service Autopilot MCP](https://github.com/cotlet-connect/service-autopilot-mcp)
- [Mindbody MCP](https://github.com/cotlet-connect/mindbody-mcp)
- [DaySmart MCP](https://github.com/cotlet-connect/daysmart-mcp)
- [Acuity Scheduling MCP](https://github.com/cotlet-connect/acuity-scheduling-mcp)
- [Jane App MCP](https://github.com/cotlet-connect/jane-app-mcp)
- [FieldEdge MCP](https://github.com/cotlet-connect/fieldedge-mcp)
- [Phorest MCP](https://github.com/cotlet-connect/phorest-mcp)
- [DINGG MCP](https://github.com/cotlet-connect/dingg-mcp)
- [Invoice Simple MCP](https://github.com/cotlet-connect/invoice-simple-mcp)
- [PhotoShelter MCP](https://github.com/cotlet-connect/photoshelter-mcp)
- [RazorSync MCP](https://github.com/cotlet-connect/razorsync-mcp)
- [ShootProof MCP](https://github.com/cotlet-connect/shootproof-mcp)
- [Invoice2go MCP](https://github.com/cotlet-connect/invoice2go-mcp)
- [Appointy MCP](https://github.com/cotlet-connect/appointy-mcp)
- [Contractor+ MCP](https://github.com/cotlet-connect/contractor-plus-mcp)
- [Petpooja MCP](https://github.com/cotlet-connect/petpooja-mcp)
- [Teachers Pay Teachers MCP](https://github.com/cotlet-connect/teachers-pay-teachers-mcp)
- [Bloom MCP](https://github.com/cotlet-connect/bloom-mcp)
- [hipages MCP](https://github.com/cotlet-connect/hipages-mcp)
- [ServiceSeeking MCP](https://github.com/cotlet-connect/serviceseeking-mcp)
- [MyJobQuote MCP](https://github.com/cotlet-connect/myjobquote-mcp)
- [MyBuilder MCP](https://github.com/cotlet-connect/mybuilder-mcp)
- [Yelp for Business MCP](https://github.com/cotlet-connect/yelp-for-business-mcp)
- [Rosie MCP](https://github.com/cotlet-connect/rosie-mcp)
- [Roofr MCP](https://github.com/cotlet-connect/roofr-mcp)
- [FieldPulse MCP](https://github.com/cotlet-connect/fieldpulse-mcp)
- [YourTradebase MCP](https://github.com/cotlet-connect/yourtradebase-mcp)
- [JobNimbus MCP](https://github.com/cotlet-connect/jobnimbus-mcp)
- [Ascora MCP](https://github.com/cotlet-connect/ascora-mcp)
- [eLocal MCP](https://github.com/cotlet-connect/elocal-mcp)
- [Alto MCP](https://github.com/cotlet-connect/alto-mcp)
- [Rightmove Plus MCP](https://github.com/cotlet-connect/rightmove-plus-mcp)
- [TurboTenant MCP](https://github.com/cotlet-connect/turbotenant-mcp)
- [Innago MCP](https://github.com/cotlet-connect/innago-mcp)
- [Property Finder MCP](https://github.com/cotlet-connect/property-finder-mcp)
- [LoopNet MCP](https://github.com/cotlet-connect/loopnet-mcp)
- [Dotloop MCP](https://github.com/cotlet-connect/dotloop-mcp)
- [SkySlope MCP](https://github.com/cotlet-connect/skyslope-mcp)
- [ShowingTime MCP](https://github.com/cotlet-connect/showingtime-mcp)
- [connectMLS MCP](https://github.com/cotlet-connect/connectmls-mcp)
- [WebPT MCP](https://github.com/cotlet-connect/webpt-mcp)
- [Tebra MCP](https://github.com/cotlet-connect/tebra-mcp)
- [ChiroTouch MCP](https://github.com/cotlet-connect/chirotouch-mcp)
- [ChiroFusion MCP](https://github.com/cotlet-connect/chirofusion-mcp)
- [Semble MCP](https://github.com/cotlet-connect/semble-mcp)
- [Nookal MCP](https://github.com/cotlet-connect/nookal-mcp)
- [Cliniko MCP](https://github.com/cotlet-connect/cliniko-mcp)
- [Gentu MCP](https://github.com/cotlet-connect/gentu-mcp)
- [splose MCP](https://github.com/cotlet-connect/splose-mcp)
- [Physitrack MCP](https://github.com/cotlet-connect/physitrack-mcp)
- [ALLDATA MCP](https://github.com/cotlet-connect/alldata-mcp)
- [Mitchell 1 ProDemand MCP](https://github.com/cotlet-connect/mitchell1-mcp)
- [Identifix MCP](https://github.com/cotlet-connect/identifix-mcp)
- [Worldpac speedDIAL MCP](https://github.com/cotlet-connect/worldpac-mcp)
- [RepairLink MCP](https://github.com/cotlet-connect/repairlink-mcp)
- [PartsTech MCP](https://github.com/cotlet-connect/partstech-mcp)
- [Fullbay MCP](https://github.com/cotlet-connect/fullbay-mcp)
- [Shopmonkey MCP](https://github.com/cotlet-connect/shopmonkey-mcp)
- [HotSchedules MCP](https://github.com/cotlet-connect/hotschedules-mcp)
- [Homebase MCP](https://github.com/cotlet-connect/homebase-mcp)
- [Sling MCP](https://github.com/cotlet-connect/sling-mcp)
- [Tanda MCP](https://github.com/cotlet-connect/tanda-mcp)
- [Rotaready MCP](https://github.com/cotlet-connect/rotaready-mcp)
- [Clover MCP](https://github.com/cotlet-connect/clover-mcp)
- [Epos Now MCP](https://github.com/cotlet-connect/eposnow-mcp)
- [SpotOn MCP](https://github.com/cotlet-connect/spoton-mcp)
- [Olo MCP](https://github.com/cotlet-connect/olo-mcp)
- [SevenRooms MCP](https://github.com/cotlet-connect/sevenrooms-mcp)
- [MaidCentral MCP](https://github.com/cotlet-connect/maidcentral-mcp)
- [Launch27 MCP](https://github.com/cotlet-connect/launch27-mcp)
- [WinTeam MCP](https://github.com/cotlet-connect/winteam-mcp)
- [CleanTelligent MCP](https://github.com/cotlet-connect/cleantelligent-mcp)
- [Clean Smarts MCP](https://github.com/cotlet-connect/cleansmarts-mcp)
- [CleanerPlanner MCP](https://github.com/cotlet-connect/cleanerplanner-mcp)
- [Squeegee MCP](https://github.com/cotlet-connect/squeegee-mcp)
- [MoeGo MCP](https://github.com/cotlet-connect/moego-mcp)
- [Gingr MCP](https://github.com/cotlet-connect/gingr-mcp)
- [PawFinity MCP](https://github.com/cotlet-connect/pawfinity-mcp)
- [Groomer.io MCP](https://github.com/cotlet-connect/groomerio-mcp)
- [PetExec MCP](https://github.com/cotlet-connect/petexec-mcp)
- [Revelation Pets MCP](https://github.com/cotlet-connect/revelationpets-mcp)
- [Kennel Connection MCP](https://github.com/cotlet-connect/kennelconnection-mcp)
- [ProPet MCP](https://github.com/cotlet-connect/propet-mcp)
- [All apps connected through Cotlet.dev](https://github.com/cotlet-connect)

---

More: https://cotlet.dev/integrations/mcp/petlinx?utm_source=github&utm_medium=readme&utm_campaign=petlinx

Start free: https://cotlet.dev/signup?app=petlinx&utm_source=github&utm_medium=readme&utm_campaign=petlinx
