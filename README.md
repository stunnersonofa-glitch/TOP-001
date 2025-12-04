nextjs-mpesa-gustavotech/
│
├── src/
│   ├── components/
│   ├── pages/
│   │   ├── api/
│   │   │   └── mpesa.js
│   │   └── index.js
│   ├── styles/
│   └── utils/
│
├── public/
│   └── assets/
│
├── README.md
├── LICENSE.md
├── .env.example
├── package.json
└── mpesa-setup-guide.pdfsalon-booking-lite-gustavotech/
│
├── src/
│   ├── components/
│   ├── pages/
│   │   ├── index.js
│   │   ├── services.js
│   │   ├── book.js
│   │   └── admin.js
│   ├── data/
│   └── styles/
│
├── public/
│   └── assets/
│
├── README.md
├── LICENSE.md
└── setup.pdfbarber-website-gustavotech/
│
├── src/
│   ├── components/
│   ├── pages/
│   │   ├── index.js
│   │   ├── gallery.js
│   │   └── book.js
│   ├── data/
│   └── styles/
│
├── public/
│   ├── barber.jpg
│   └── logo.png
│
├── README.md
├── LICENSE.md
└── customisation-guide.pdfimport React from "react";

// GlobalHubDashboard.jsx
// Single-file React component preview for Global Hub 2.0 UI
// Tailwind CSS assumed. Uses shadcn/ui imports style placeholders and recharts for charts.

import { motion } from "framer-motion";
import {
  Card,
  CardContent,
  CardHeader,
  CardTitle,
} from "@/components/ui/card";
import { Button } from "@/components/ui/button";
import { DropdownMenu, DropdownMenuTrigger, DropdownMenuContent } from "@/components/ui/dropdown";
import { LineChart, Line, ResponsiveContainer, Tooltip, CartesianGrid, XAxis, YAxis, BarChart, Bar } from "recharts";

const mockRevenue = [
  { day: "Mon", euros: 420 },
  { day: "Tue", euros: 680 },
  { day: "Wed", euros: 510 },
  { day: "Thu", euros: 870 },
  { day: "Fri", euros: 1020 },
  { day: "Sat", euros: 760 },
  { day: "Sun", euros: 940 },
];

const regionStats = [
  { region: "EU", revenue: 12450, growth: "+12%" },
  { region: "Africa", revenue: 5230, growth: "+18%" },
  { region: "Middle East", revenue: 3120, growth: "+9%" },
  { region: "Asia", revenue: 8900, growth: "+22%" },
];

const influencers = [
  { name: "A. K.", reach: 12000, active: true },
  { name: "B. L.", reach: 8400, active: false },
  { name: "C. M.", reach: 54000, active: true },
  { name: "D. R.", reach: 3200, active: true },
];

export default function GlobalHubDashboard() {
  return (
    <div className="min-h-screen bg-slate-50 p-6">
      <header className="flex items-center justify-between mb-6">
        <div>
          <h1 className="text-3xl font-extrabold">Global Hub 2.0 — Command Desk</h1>
          <p className="text-sm text-muted-foreground mt-1">Worldwide control panel · Real-time overview · EUR-optimized</p>
        </div>

        <div className="flex items-center gap-4">
          <div className="text-right">
            <div className="text-xs text-gray-500">Total Revenue (7d)</div>
            <div className="text-lg font-semibold">€6,620</div>
          </div>

          <Button>Execute Command</Button>
        </div>
      </header>

      <main className="grid grid-cols-12 gap-6">
        {/* Left column - Controls */}
        <section className="col-span-3 space-y-6">
          <Card>
            <CardHeader>
              <CardTitle>Global Controls</CardTitle>
            </CardHeader>
            <CardContent>
              <div className="space-y-3">
                <div className="flex items-center justify-between">
                  <div>
                    <div className="text-sm font-medium">Auto-Publish</div>
                    <div className="text-xs text-gray-500">Content Engine 3.0</div>
                  </div>
                  <Button size="sm">Toggle</Button>
                </div>

                <div className="flex items-center justify-between">
                  <div>
                    <div className="text-sm font-medium">WhatsApp Machine</div>
                    <div className="text-xs text-gray-500">24/7 Sales Sequences</div>
                  </div>
                  <Button size="sm">Toggle</Button>
                </div>

                <div className="flex items-center justify-between">
                  <div>
                    <div className="text-sm font-medium">Influencer Auto-assign</div>
                    <div className="text-xs text-gray-500">Region-based tasks</div>
                  </div>
                  <Button size="sm">Toggle</Button>
                </div>

                <div className="pt-3 border-t pt-4">
                  <Button className="w-full">Run Euro Growth Sweep</Button>
                </div>
              </div>
            </CardContent>
          </Card>

          <Card>
            <CardHeader>
              <CardTitle>Quick Tasks</CardTitle>
            </CardHeader>
            <CardContent>
              <div className="space-y-2">
                <button className="w-full p-3 rounded-lg bg-white shadow-sm text-left">
                  <div className="flex justify-between"><span>Open 10 €20 Fast Fix Slots</span><strong>OPEN</strong></div>
                  <div className="text-xs text-gray-500 mt-1">Auto-broadcast to warm list</div>
                </button>

                <button className="w-full p-3 rounded-lg bg-white shadow-sm text-left">
                  <div className="flex justify-between"><span>Trigger Weekend Promo (EU)</span><strong>SET</strong></div>
                  <div className="text-xs text-gray-500 mt-1">Translated assets + pricing</div>
                </button>

                <button className="w-full p-3 rounded-lg bg-white shadow-sm text-left">
                  <div className="flex justify-between"><span>Run Influencer Blitz</span><strong>GO</strong></div>
                  <div className="text-xs text-gray-500 mt-1">Auto-assign creatives</div>
                </button>
              </div>
            </CardContent>
          </Card>

          <Card>
            <CardHeader>
              <CardTitle>Live Alerts</CardTitle>
            </CardHeader>
            <CardContent>
              <ul className="space-y-2 text-sm">
                <li className="text-amber-600">⚠️ EU payment gateway latency detected</li>
                <li className="text-emerald-600">✅ 3 new €20 Fast Fix orders</li>
                <li className="text-rose-600">❗Influencer C.M. missed a post</li>
              </ul>
            </CardContent>
          </Card>
        </section>

        {/* Middle column - Data Visuals */}
        <section className="col-span-6 space-y-6">
          <Card>
            <CardHeader>
              <CardTitle>Revenue — Last 7 days</CardTitle>
            </CardHeader>
            <CardContent>
              <div style={{ height: 240 }}>
                <ResponsiveContainer width="100%" height="100%">
                  <LineChart data={mockRevenue}>
                    <CartesianGrid strokeDasharray="3 3" />
                    <XAxis dataKey="day" />
                    <YAxis />
                    <Tooltip />
                    <Line type="monotone" dataKey="euros" stroke="#4f46e5" strokeWidth={3} dot={{ r: 4 }} />
                  </LineChart>
                </ResponsiveContainer>
              </div>
            </CardContent>
          </Card>

          <div className="grid grid-cols-2 gap-6">
            <Card>
              <CardHeader>
                <CardTitle>Content Engine Output</CardTitle>
              </CardHeader>
              <CardContent>
                <div className="space-y-2">
                  <div className="text-sm">Scheduled posts this week</div>
                  <div className="text-2xl font-semibold">18</div>
                  <div className="mt-2 text-xs text-gray-500">Auto-translate: EN, FR, DE</div>

                  <div className="mt-4">
                    <Button size="sm">Open Queue</Button>
                  </div>
                </div>
              </CardContent>
            </Card>

            <Card>
              <CardHeader>
                <CardTitle>WhatsApp Machine Status</CardTitle>
              </CardHeader>
              <CardContent>
                <div className="space-y-2">
                  <div className="text-sm">Active sequences</div>
                  <div className="text-2xl font-semibold">7</div>
                  <div className="text-xs text-gray-500 mt-1">Open slots: 10 (Fast Fix)</div>

                  <div className="mt-4">
                    <Button size="sm">Broadcast Now</Button>
                  </div>
                </div>
              </CardContent>
            </Card>
          </div>

          <Card>
            <CardHeader>
              <CardTitle>Top Converting Offers</CardTitle>
            </CardHeader>
            <CardContent>
              <div className="grid grid-cols-3 gap-4">
                <div className="p-3 bg-white rounded shadow-sm text-center">
                  <div className="text-sm text-gray-500">€20 Fast Fix</div>
                  <div className="text-xl font-bold">Conversion 6.2%</div>
                </div>
                <div className="p-3 bg-white rounded shadow-sm text-center">
                  <div className="text-sm text-gray-500">Template Pack</div>
                  <div className="text-xl font-bold">Conversion 4.1%</div>
                </div>
                <div className="p-3 bg-white rounded shadow-sm text-center">
                  <div className="text-sm text-gray-500">Automation Toolkit</div>
                  <div className="text-xl font-bold">Conversion 2.8%</div>
                </div>
              </div>
            </CardContent>
          </Card>
        </section>

        {/* Right column - Regions & Influencers */}
        <section className="col-span-3 space-y-6">
          <Card>
            <CardHeader>
              <CardTitle>Regions Performance</CardTitle>
            </CardHeader>
            <CardContent>
              <div className="space-y-3">
                {regionStats.map((r) => (
                  <div key={r.region} className="flex items-center justify-between">
                    <div>
                      <div className="text-sm font-medium">{r.region}</div>
                      <div className="text-xs text-gray-500">Revenue</div>
                    </div>
                    <div className="text-right">
                      <div className="font-semibold">€{r.revenue.toLocaleString()}</div>
                      <div className="text-xs text-green-600">{r.growth}</div>
                    </div>
                  </div>
                ))}
              </div>
            </CardContent>
          </Card>

          <Card>
            <CardHeader>
              <CardTitle>Influencer Radar</CardTitle>
            </CardHeader>
            <CardContent>
              <div className="space-y-3">
                {influencers.map((i) => (
                  <div key={i.name} className="flex items-center justify-between">
                    <div className="flex items-center gap-3">
                      <div className={`w-10 h-10 rounded-full bg-gray-200 flex items-center justify-center`}>{i.name.split(" ")[0]}</div>
                      <div>
                        <div className="text-sm font-medium">{i.name}</div>
                        <div className="text-xs text-gray-500">Reach: {i.reach.toLocaleString()}</div>
                      </div>
                    </div>

                    <div className="text-right">
                      <div className={`text-sm ${i.active ? "text-emerald-600" : "text-gray-400"}`}>{i.active ? "Active" : "Idle"}</div>
                    </div>
                  </div>
                ))}

                <div className="mt-3">
                  <Button size="sm">Open Influencer Panel</Button>
                </div>
              </div>
            </CardContent>
          </Card>

          <Card>
            <CardHeader>
              <CardTitle>Automation Queue</CardTitle>
            </CardHeader>
            <CardContent>
              <div className="space-y-2 text-sm">
                <div className="flex items-center justify-between">
                  <div>Auto-post</div>
                  <div>Next in 2h</div>
                </div>
                <div className="flex items-center justify-between">
                  <div>Broadcast #12</div>
                  <div>Queued</div>
                </div>
                <div className="flex items-center justify-between">
                  <div>Influencer Blitz</div>
                  <div>Deploying</div>
                </div>
              </div>
            </CardContent>
          </Card>
        </section>
      </main>

      <footer className="mt-8 text-center text-xs text-gray-500">Global Hub 2.0 — Preview UI • Tailwind + shadcn/ui • Mock data</footer>
    </div>
  );
}
# TOP-001
DESIGNED FOR THE BEST
