import { useEffect, useMemo, useState } from "react";
import {
  ArrowLeft,
  Check,
  ClipboardList,
  Clock3,
  ExternalLink,
  KeyRound,
  LogOut,
  MapPin,
  PackageCheck,
  Phone,
  RefreshCw,
  Search,
  Truck,
  UserRound,
  X,
} from "lucide-react";
import { Link } from "wouter";
import { cn } from "@/lib/utils";

type Status = "booked" | "picked_up" | "in_care" | "ready" | "out_for_delivery" | "delivered" | "cancelled";
type ServiceLine = { id: string; name: string; quantity: number; unit: string; price: number };
type Booking = {
  id: number;
  reference: string;
  customerName: string;
  phone: string;
  whatsappOptIn: boolean;
  pickupDate: string;
  pickupTime: string;
  district: string;
  address: string;
  building: string | null;
  notes: string | null;
  services: ServiceLine[];
  total: number;
  status: Status;
  statusNote: string | null;
  courierName: string | null;
  courierPhone: string | null;
  trackingUrl: string | null;
  etaText: string | null;
  createdAt: string;
  updatedAt: string;
};

const STATUS_OPTIONS: Array<{ value: Status; label: string; tone: string }> = [
  { value: "booked", label: "Booked", tone: "bg-slate-100 text-slate-700" },
  { value: "picked_up", label: "Picked up", tone: "bg-blue-100 text-blue-800" },
  { value: "in_care", label: "In care", tone: "bg-amber-100 text-amber-800" },
  { value: "ready", label: "Ready", tone: "bg-violet-100 text-violet-800" },
  { value: "out_for_delivery", label: "Out for delivery", tone: "bg-orange-100 text-orange-800" },
  { value: "delivered", label: "Delivered", tone: "bg-emerald-100 text-emerald-800" },
  { value: "cancelled", label: "Cancelled", tone: "bg-red-100 text-red-800" },
];

function statusMeta(status: Status) {
  return STATUS_OPTIONS.find(option => option.value === status) ?? STATUS_OPTIONS[0];
}

function formatDate(value: string) {
  return new Intl.DateTimeFormat("en-SA", { day: "numeric", month: "short", year: "numeric" }).format(new Date(value));
}

function formatTime(value: string) {
  return new Intl.DateTimeFormat("en-SA", { hour: "numeric", minute: "2-digit" }).format(new Date(value));
}

function AdminLogin({ onLogin }: { onLogin: (key: string) => Promise<void> }) {
  const [key, setKey] = useState("");
  const [loading, setLoading] = useState(false);
  const [error, setError] = useState("");

  const submit = async (event: React.FormEvent) => {
    event.preventDefault();
    if (!key.trim()) return;
    setLoading(true);
    setError("");
    try {
      await onLogin(key.trim());
    } catch {
      setError("That admin key was not accepted. Please try again.");
    } finally {
      setLoading(false);
    }
  };

  return (
    <main className="min-h-screen bg-ink px-5 py-8 text-paper sm:px-8 lg:px-12">
      <div className="mx-auto flex min-h-[calc(100vh-4rem)] max-w-6xl items-center justify-center">
        <section className="w-full max-w-md rounded-[2rem] border border-white/10 bg-white/[0.07] p-7 shadow-2xl sm:p-10">
          <Link href="/" className="mb-12 inline-flex items-center gap-2 text-xs text-paper/60 transition hover:text-lime">
            <ArrowLeft size={15} /> Back to Rawq
          </Link>
          <div className="mb-8 flex h-14 w-14 items-center justify-center rounded-2xl bg-lime text-ink">
            <KeyRound size={25} />
          </div>
          <p className="mb-3 text-[0.68rem] font-semibold uppercase tracking-[0.2em] text-lime">Rawq operations</p>
          <h1 className="font-display text-3xl font-semibold tracking-tight sm:text-4xl">Admin dashboard</h1>
          <p className="mt-4 text-sm leading-6 text-paper/65">Manage pickups, care progress, courier details, and delivery notifications from one quiet workspace.</p>
          <form onSubmit={submit} className="mt-8 space-y-4">
            <label className="block text-xs font-semibold text-paper/75" htmlFor="admin-key">Admin API key</label>
            <input
              id="admin-key"
              autoFocus
              type="password"
              value={key}
              onChange={event => setKey(event.target.value)}
              placeholder="Enter your private key"
              className="h-13 w-full rounded-2xl border border-white/15 bg-black/15 px-4 text-sm text-paper outline-none transition placeholder:text-paper/35 focus:border-lime"
            />
            {error && <p className="text-xs text-red-300" role="alert">{error}</p>}
            <button disabled={loading || !key.trim()} className="flex h-13 w-full items-center justify-center gap-2 rounded-full bg-lime px-5 text-sm font-bold text-ink transition hover:bg-lime-deep disabled:cursor-not-allowed disabled:opacity-50">
              {loading ? <RefreshCw className="animate-spin" size={16} /> : <KeyRound size={16} />}
              {loading ? "Checking access…" : "Open dashboard"}
            </button>
          </form>
          <p className="mt-7 text-[0.68rem] leading-5 text-paper/40">Your key stays in this browser session and is sent only to Rawq's protected admin endpoints.</p>
        </section>
      </div>
    </main>
  );
}

function Metric({ icon: Icon, label, value, accent }: { icon: typeof ClipboardList; label: string; value: number; accent?: string }) {
  return (
    <div className="rounded-[1.4rem] border border-ink/10 bg-white/65 p-5">
      <div className={cn("mb-5 flex h-9 w-9 items-center justify-center rounded-xl", accent ?? "bg-mist text-ink")}><Icon size={17} /></div>
      <p className="text-3xl font-semibold tracking-tight">{value}</p>
      <p className="mt-1 text-xs text-ink-mute">{label}</p>
    </div>
  );
}

function BookingRow({ booking, selected, onSelect }: { booking: Booking; selected: boolean; onSelect: () => void }) {
  const meta = statusMeta(booking.status);
  return (
    <button onClick={onSelect} className={cn("group w-full border-b border-ink/8 p-4 text-left transition last:border-b-0 hover:bg-mist/55", selected && "bg-mist/80") }>
      <div className="flex items-start justify-between gap-3">
        <div className="min-w-0">
          <div className="flex items-center gap-2"><span className="font-mono text-xs font-bold text-ink">{booking.reference}</span><span className={cn("rounded-full px-2 py-1 text-[0.62rem] font-semibold", meta.tone)}>{meta.label}</span></div>
          <p className="mt-2 truncate text-sm font-semibold">{booking.customerName}</p>
          <p className="mt-1 text-xs text-ink-mute">{booking.district} · {booking.pickupDate} · {booking.pickupTime}</p>
        </div>
        <span className="shrink-0 text-sm font-semibold">{booking.total} <span className="text-[0.65rem] font-normal text-ink-mute">SAR</span></span>
      </div>
    </button>
  );
}

function BookingDetail({ booking, adminKey, onSaved }: { booking: Booking; adminKey: string; onSaved: (updated: Booking) => void }) {
  const [status, setStatus] = useState<Status>(booking.status);
  const [note, setNote] = useState(booking.statusNote ?? "");
  const [courierName, setCourierName] = useState(booking.courierName ?? "");
  const [courierPhone, setCourierPhone] = useState(booking.courierPhone ?? "");
  const [etaText, setEtaText] = useState(booking.etaText ?? "");
  const [trackingUrl, setTrackingUrl] = useState(booking.trackingUrl ?? "");
  const [saving, setSaving] = useState(false);
  const [message, setMessage] = useState("");
  const [error, setError] = useState("");

  useEffect(() => {
    setStatus(booking.status); setNote(booking.statusNote ?? ""); setCourierName(booking.courierName ?? ""); setCourierPhone(booking.courierPhone ?? ""); setEtaText(booking.etaText ?? ""); setTrackingUrl(booking.trackingUrl ?? ""); setMessage(""); setError("");
  }, [booking]);

  const save = async (event: React.FormEvent) => {
    event.preventDefault();
    setSaving(true); setMessage(""); setError("");
    try {
      const response = await fetch(`/api/internal/bookings/${booking.reference}/status`, { method: "PATCH", headers: { "Content-Type": "application/json", "x-rawq-admin-key": adminKey }, body: JSON.stringify({ status, note, courierName, courierPhone, etaText, trackingUrl }) });
      if (!response.ok) throw new Error();
      const refreshed = await fetch(`/api/internal/bookings`, { headers: { "x-rawq-admin-key": adminKey } });
      const rows = (await refreshed.json()) as Booking[];
      const updated = rows.find(row => row.reference === booking.reference);
      if (!updated) throw new Error();
      onSaved(updated); setMessage("Saved. Customer notification queued when WhatsApp rules allow it.");
    } catch { setError("Could not save this update. Check the connection and try again."); }
    finally { setSaving(false); }
  };

  return (
    <form onSubmit={save} className="space-y-6">
      <div className="flex items-start justify-between gap-4 border-b border-ink/10 pb-5">
        <div><p className="font-mono text-sm font-bold">{booking.reference}</p><h2 className="mt-2 text-2xl font-semibold tracking-tight">{booking.customerName}</h2><p className="mt-1 text-xs text-ink-mute">Created {formatDate(booking.createdAt)} at {formatTime(booking.createdAt)}</p></div>
        <a href={`https://wa.me/${booking.phone}`} target="_blank" rel="noreferrer" className="flex h-10 w-10 shrink-0 items-center justify-center rounded-full bg-lime text-ink transition hover:bg-lime-deep" aria-label="Open WhatsApp"><Phone size={16} /></a>
      </div>
      <div className="grid gap-3 sm:grid-cols-2">
        <div className="rounded-2xl bg-paper-deep/55 p-4"><div className="mb-2 flex items-center gap-2 text-[0.68rem] font-semibold uppercase tracking-wide text-ink-mute"><MapPin size={14} /> Pickup</div><p className="text-sm font-semibold">{booking.pickupDate} · {booking.pickupTime}</p><p className="mt-1 text-xs leading-5 text-ink-mute">{booking.address}{booking.building ? `, ${booking.building}` : ""}, {booking.district}</p></div>
        <div className="rounded-2xl bg-paper-deep/55 p-4"><div className="mb-2 flex items-center gap-2 text-[0.68rem] font-semibold uppercase tracking-wide text-ink-mute"><PackageCheck size={14} /> Order</div><p className="text-sm font-semibold">{booking.total} SAR · {booking.whatsappOptIn ? "WhatsApp opted in" : "No WhatsApp opt-in"}</p><p className="mt-1 text-xs leading-5 text-ink-mute">{booking.services.map(service => `${service.quantity} ${service.unit} ${service.name}`).join(" · ")}</p></div>
      </div>
      {(booking.notes || booking.phone) && <div className="rounded-2xl border border-ink/10 bg-white/60 p-4 text-xs leading-5 text-ink-mute"><strong className="text-ink">Customer notes:</strong> {booking.notes || "No notes"}<br /><strong className="text-ink">Phone:</strong> {booking.phone}</div>}
      <div className="grid gap-4 sm:grid-cols-2">
        <label className="text-xs font-semibold">Status<select value={status} onChange={event => setStatus(event.target.value as Status)} className="mt-2 h-12 w-full rounded-xl border border-ink/12 bg-white px-3 text-sm font-normal outline-none focus:border-ink">{STATUS_OPTIONS.map(option => <option key={option.value} value={option.value}>{option.label}</option>)}</select></label>
        <label className="text-xs font-semibold">ETA / delivery window<input value={etaText} onChange={event => setEtaText(event.target.value)} placeholder="e.g. Today, 6–8 PM" className="mt-2 h-12 w-full rounded-xl border border-ink/12 bg-white px-3 text-sm font-normal outline-none focus:border-ink" /></label>
        <label className="text-xs font-semibold">Courier name<input value={courierName} onChange={event => setCourierName(event.target.value)} placeholder="Assigned courier" className="mt-2 h-12 w-full rounded-xl border border-ink/12 bg-white px-3 text-sm font-normal outline-none focus:border-ink" /></label>
        <label className="text-xs font-semibold">Courier phone<input value={courierPhone} onChange={event => setCourierPhone(event.target.value)} placeholder="+966…" className="mt-2 h-12 w-full rounded-xl border border-ink/12 bg-white px-3 text-sm font-normal outline-none focus:border-ink" /></label>
      </div>
      <label className="block text-xs font-semibold">Tracking link<input type="url" value={trackingUrl} onChange={event => setTrackingUrl(event.target.value)} placeholder="https://…" className="mt-2 h-12 w-full rounded-xl border border-ink/12 bg-white px-3 text-sm font-normal outline-none focus:border-ink" /></label>
      <label className="block text-xs font-semibold">Customer-facing status note<textarea value={note} onChange={event => setNote(event.target.value)} rows={3} placeholder="Optional note included in the WhatsApp update" className="mt-2 w-full resize-none rounded-xl border border-ink/12 bg-white px-3 py-3 text-sm font-normal outline-none focus:border-ink" /></label>
      {message && <p className="flex items-center gap-2 text-xs font-semibold text-emerald-700"><Check size={15} /> {message}</p>}
      {error && <p className="flex items-center gap-2 text-xs font-semibold text-red-700"><X size={15} /> {error}</p>}
      <button disabled={saving} className="flex h-12 w-full items-center justify-center gap-2 rounded-full bg-ink px-5 text-sm font-bold text-paper transition hover:bg-ink-soft disabled:opacity-50">{saving ? <RefreshCw className="animate-spin" size={16} /> : <Check size={16} />}{saving ? "Saving update…" : "Save status & notify customer"}</button>
    </form>
  );
}

export default function AdminPage() {
  const [adminKey, setAdminKey] = useState(() => sessionStorage.getItem("rawq-admin-key") ?? "");
  const [bookings, setBookings] = useState<Booking[]>([]);
  const [selectedReference, setSelectedReference] = useState("");
  const [query, setQuery] = useState("");
  const [filter, setFilter] = useState<Status | "all">("all");
  const [loading, setLoading] = useState(Boolean(adminKey));
  const [error, setError] = useState("");

  const load = async (key = adminKey) => {
    setLoading(true); setError("");
    const response = await fetch("/api/internal/bookings", { headers: { "x-rawq-admin-key": key } });
    if (!response.ok) { sessionStorage.removeItem("rawq-admin-key"); setAdminKey(""); setLoading(false); throw new Error("Unauthorized"); }
    const rows = (await response.json()) as Booking[];
    setBookings(rows); setSelectedReference(current => current || rows[0]?.reference || ""); setLoading(false);
  };

  useEffect(() => { if (adminKey) load().catch(() => setError("Your admin session has expired. Please sign in again.")); }, []);

  const signIn = async (key: string) => { await load(key); sessionStorage.setItem("rawq-admin-key", key); setAdminKey(key); };
  const signOut = () => { sessionStorage.removeItem("rawq-admin-key"); setAdminKey(""); setBookings([]); setSelectedReference(""); };
  const filtered = useMemo(() => bookings.filter(booking => (filter === "all" || booking.status === filter) && `${booking.reference} ${booking.customerName} ${booking.phone} ${booking.district}`.toLowerCase().includes(query.toLowerCase())), [bookings, filter, query]);
  const selected = bookings.find(booking => booking.reference === selectedReference) ?? null;
  const activeCount = bookings.filter(booking => !["delivered", "cancelled"].includes(booking.status)).length;
  const deliveryCount = bookings.filter(booking => booking.status === "out_for_delivery").length;
  const todayCount = bookings.filter(booking => booking.pickupDate === new Date().toISOString().slice(0, 10)).length;

  if (!adminKey) return <AdminLogin onLogin={signIn} />;
  return (
    <main dir="ltr" className="min-h-screen bg-paper text-ink">
      <header className="border-b border-ink/10 bg-paper/90 px-5 py-5 backdrop-blur sm:px-8 lg:px-12"><div className="mx-auto flex max-w-[1500px] items-center justify-between gap-4"><div className="flex items-center gap-3"><div className="flex h-10 w-10 items-center justify-center rounded-xl bg-ink text-lime"><ClipboardList size={19} /></div><div><p className="font-display text-lg font-semibold tracking-tight">Rawq operations</p><p className="text-[0.65rem] uppercase tracking-[0.16em] text-ink-mute">Pickup & delivery control</p></div></div><div className="flex items-center gap-2"><button onClick={() => load().catch(() => setError("Could not refresh bookings."))} className="flex h-10 items-center gap-2 rounded-full border border-ink/12 bg-white px-4 text-xs font-semibold transition hover:bg-mist"><RefreshCw size={14} /> <span className="hidden sm:inline">Refresh</span></button><button onClick={signOut} className="flex h-10 items-center gap-2 rounded-full border border-ink/12 px-4 text-xs font-semibold text-ink-mute transition hover:border-ink hover:text-ink"><LogOut size={14} /> <span className="hidden sm:inline">Sign out</span></button></div></div></header>
      <div className="mx-auto max-w-[1500px] px-5 py-8 sm:px-8 lg:px-12 lg:py-10"><div className="mb-8 flex flex-col justify-between gap-4 sm:flex-row sm:items-end"><div><p className="eyebrow">Today at Rawq</p><h1 className="mt-3 font-display text-4xl font-semibold tracking-tight sm:text-5xl">Good morning, team.</h1><p className="mt-3 max-w-xl text-sm leading-6 text-ink-mute">Keep every order moving from the front door to the final fold.</p></div><Link href="/" className="flex items-center gap-2 text-xs font-semibold text-ink-mute transition hover:text-ink"><ArrowLeft size={14} /> View customer site</Link></div>
        <div className="mb-8 grid gap-3 sm:grid-cols-2 lg:grid-cols-4"><Metric icon={ClipboardList} label="Total bookings" value={bookings.length} /><Metric icon={Clock3} label="Active orders" value={activeCount} accent="bg-lime text-ink" /><Metric icon={Truck} label="Out for delivery" value={deliveryCount} accent="bg-orange-100 text-orange-800" /><Metric icon={PackageCheck} label="Pickups today" value={todayCount} accent="bg-violet-100 text-violet-800" /></div>
        {error && <div className="mb-5 flex items-center justify-between rounded-2xl border border-red-200 bg-red-50 px-4 py-3 text-xs font-semibold text-red-800"><span>{error}</span><button onClick={signOut} className="underline">Sign in again</button></div>}
        <div className="grid gap-5 xl:grid-cols-[minmax(350px,0.8fr)_minmax(500px,1.2fr)]"><section className="overflow-hidden rounded-[1.6rem] border border-ink/10 bg-white/65"><div className="border-b border-ink/10 p-4"><div className="relative"><Search className="absolute left-3 top-1/2 -translate-y-1/2 text-ink-mute" size={15} /><input value={query} onChange={event => setQuery(event.target.value)} placeholder="Search reference, customer, phone…" className="h-11 w-full rounded-xl border border-ink/10 bg-paper pl-9 pr-3 text-xs outline-none focus:border-ink" /></div><div className="mt-3 flex gap-2 overflow-x-auto pb-1">{(["all", ...STATUS_OPTIONS.map(option => option.value)] as const).map(value => <button key={value} onClick={() => setFilter(value)} className={cn("whitespace-nowrap rounded-full px-3 py-2 text-[0.65rem] font-semibold", filter === value ? "bg-ink text-paper" : "bg-mist text-ink-mute hover:text-ink")}>{value === "all" ? "All" : statusMeta(value).label}</button>)}</div></div><div className="max-h-[680px] overflow-y-auto">{loading ? <div className="flex items-center justify-center gap-2 p-12 text-xs text-ink-mute"><RefreshCw className="animate-spin" size={16} /> Loading bookings…</div> : filtered.length ? filtered.map(booking => <BookingRow key={booking.reference} booking={booking} selected={booking.reference === selectedReference} onSelect={() => setSelectedReference(booking.reference)} />) : <div className="p-12 text-center text-sm text-ink-mute">No bookings match this view.</div>}</div></section><section className="rounded-[1.6rem] border border-ink/10 bg-white/65 p-5 sm:p-7">{selected ? <BookingDetail key={selected.reference} booking={selected} adminKey={adminKey} onSaved={updated => setBookings(rows => rows.map(row => row.reference === updated.reference ? updated : row))} /> : <div className="flex min-h-[500px] flex-col items-center justify-center text-center text-ink-mute"><UserRound size={28} /><p className="mt-4 text-sm font-semibold text-ink">Select a booking</p><p className="mt-1 max-w-xs text-xs leading-5">Choose an order from the queue to view its pickup details and update its journey.</p></div>}</section></div></div>
    </main>
  );
}
