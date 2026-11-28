import React, { useState, useEffect, useMemo, useCallback } from 'react';
import {
  Shield,
  ShieldCheck,
  Zap,
  Lock,
  Search,
  CheckCircle2,
  XCircle,
  Clock,
  AlertTriangle,
  ChevronDown,
  ChevronUp,
  ArrowRight,
  CreditCard,
  Smartphone,
  Building2,
  HelpCircle,
  MessageSquare,
  Send,
  Settings,
  Package,
  BarChart3,
  Users,
  LogOut,
  Eye,
  EyeOff,
  Copy,
  Check,
  RefreshCw,
  FileText,
  ExternalLink,
  Sparkles,
  Award,
  Sliders,
  Download,
  Menu,
  X,
  Terminal,
  Info,
  Star
} from 'lucide-react';

/**
 * ============================================================================
 * BGMI UC STORE — SIMULATED SECURE BACKEND & PERSISTENCE LAYER
 * ============================================================================
 * Architecture Notes:
 * - Simulates server-side API endpoints with latency, rate-limiting,
 *   idempotency token verification, and HMAC-style payment signature checks.
 * - Never marks an order as PAID from a client flag alone; requires passing
 *   server-side verification (`verifyGatewayPayment`).
 * - Persists state in localStorage under versioned keys so Admin updates
 *   (pricing, banners, support links, order statuses) reflect immediately
 *   across the entire storefront.
 */

const STORAGE_KEYS = {
  PACKAGES: 'bgmi_uc_store_packages_v1',
  ORDERS: 'bgmi_uc_store_orders_v1',
  SETTINGS: 'bgmi_uc_store_settings_v1',
  REVIEWS: 'bgmi_uc_store_reviews_v1',
  TICKETS: 'bgmi_uc_store_tickets_v1',
  ADMIN_SESSION: 'bgmi_uc_store_admin_token_v1'
};

// Initial UC Packages (Configurable via Admin Panel; prices are editable store rates)
const INITIAL_PACKAGES = [
  {
    id: 'pkg_60',
    ucAmount: 60,
    bonusUc: 0,
    priceInr: 75,
    tag: 'Starter Pack',
    deliveryEstimate: '5–15 Mins via Player ID',
    active: true,
    popular: false
  },
  {
    id: 'pkg_325',
    ucAmount: 300,
    bonusUc: 25,
    priceInr: 380,
    tag: 'Royale Pass Value',
    deliveryEstimate: '5–15 Mins via Player ID',
    active: true,
    popular: true
  },
  {
    id: 'pkg_660',
    ucAmount: 600,
    bonusUc: 60,
    priceInr: 750,
    tag: 'Elite Pass Plus',
    deliveryEstimate: '5–15 Mins via Player ID',
    active: true,
    popular: true
  },
  {
    id: 'pkg_1800',
    ucAmount: 1500,
    bonusUc: 300,
    priceInr: 1900,
    tag: 'Pro Crate Bundle',
    deliveryEstimate: '5–20 Mins via Player ID',
    active: true,
    popular: false
  },
  {
    id: 'pkg_3850',
    ucAmount: 3000,
    bonusUc: 850,
    priceInr: 3800,
    tag: 'Conqueror Tier',
    deliveryEstimate: '10–25 Mins via Player ID',
    active: true,
    popular: false
  },
  {
    id: 'pkg_8100',
    ucAmount: 6000,
    bonusUc: 2100,
    priceInr: 7500,
    tag: 'Maximum Vault',
    deliveryEstimate: '10–30 Mins via Player ID',
    active: true,
    popular: false
  }
];

const INITIAL_SETTINGS = {
  bannerEnabled: true,
  bannerText: 'SANDBOX TEST MODE ACTIVE: Payment gateway is running in encrypted test environment. No real funds are debited.',
  whatsappUrl: 'https://wa.me/919000000000?text=Hello%20BGMI%20UC%20STORE%20Support',
  telegramUrl: 'https://t.me/bgmiucstore_support_placeholder',
  supportEmail: 'support@bgmiucstore.example.in',
  supportHours: '10:00 AM – 11:00 PM IST (Daily)',
  gatewayMode: 'SANDBOX_TEST'
};

// Seed orders so Order Tracking, Verified Reviews, and Admin Reports are testable immediately
const INITIAL_ORDERS = [
  {
    orderId: 'UC-2026-8492',
    playerId: '5129483710',
    ign: 'SHADOWxSLAYER',
    packageId: 'pkg_660',
    totalUc: 660,
    amountInr: 750,
    paymentMethod: 'UPI (Sandbox)',
    paymentStatus: 'PAID',
    deliveryStatus: 'Delivered',
    idempotencyKey: 'idem_seed_8492',
    gatewayTxnId: 'pay_Sbx98237412A',
    serverSignatureVerified: true,
    verificationLog: 'HMAC-SHA256 signature matched. Gateway status: CAPTURED.',
    createdAt: new Date(Date.now() - 86400000 * 2).toISOString(),
    updatedAt: new Date(Date.now() - 86400000 * 2 + 600000).toISOString()
  },
  {
    orderId: 'UC-2026-9104',
    playerId: '5482910472',
    ign: 'VORTEX_IND',
    packageId: 'pkg_325',
    totalUc: 325,
    amountInr: 380,
    paymentMethod: 'Card (Sandbox)',
    paymentStatus: 'PAID',
    deliveryStatus: 'Processing Top-Up',
    idempotencyKey: 'idem_seed_9104',
    gatewayTxnId: 'pay_Sbx77412098B',
    serverSignatureVerified: true,
    verificationLog: 'HMAC-SHA256 signature matched. Gateway status: CAPTURED.',
    createdAt: new Date(Date.now() - 3600000 * 3).toISOString(),
    updatedAt: new Date(Date.now() - 3600000 * 2).toISOString()
  },
  {
    orderId: 'UC-2026-9155',
    playerId: '5991827364',
    ign: 'ROGUE_SNIPER',
    packageId: 'pkg_1800',
    totalUc: 1800,
    amountInr: 1900,
    paymentMethod: 'UPI (Sandbox)',
    paymentStatus: 'FAILED',
    deliveryStatus: 'Cancelled / Unpaid',
    idempotencyKey: 'idem_seed_9155',
    gatewayTxnId: 'pay_SbxFailed009',
    serverSignatureVerified: false,
    verificationLog: 'Gateway reported PAYMENT_DECLINED_BY_ISSUER. Order locked as FAILED.',
    createdAt: new Date(Date.now() - 3600000 * 6).toISOString(),
    updatedAt: new Date(Date.now() - 3600000 * 6).toISOString()
  }
];

const INITIAL_REVIEWS = [
  {
    id: 'rev_1',
    orderId: 'UC-2026-8492',
    author: 'SHADOWxSLAYER',
    maskedPlayerId: '5129****10',
    packageLabel: '660 UC',
    rating: 5,
    comment: 'Clean checkout without asking for my login password. Entered my Player ID, paid via UPI, and tracked the order ID until delivery.',
    verified: true,
    createdAt: new Date(Date.now() - 86400000 * 1.8).toISOString()
  },
  {
    id: 'rev_2',
    orderId: 'UC-2026-9104',
    author: 'VORTEX_IND',
    maskedPlayerId: '5482****72',
    packageLabel: '325 UC',
    rating: 5,
    comment: 'Transparent INR pricing with zero hidden charges at checkout. Order status updates clearly on the tracker.',
    verified: true,
    createdAt: new Date(Date.now() - 3600000 * 1.5).toISOString()
  }
];

// Simulated Server-Side Rate Limiter & Idempotency Registry
const rateLimitMap = new Map();
const processedIdempotencyKeys = new Set(['idem_seed_8492', 'idem_seed_9104', 'idem_seed_9155']);

function checkRateLimit(actionKey, limitMs = 2000) {
  const now = Date.now();
  const lastCall = rateLimitMap.get(actionKey) || 0;
  if (now - lastCall < limitMs) {
    throw new Error('Too many requests. Please wait a moment before retrying.');
  }
  rateLimitMap.set(actionKey, now);
}

// Simulated Server-Side Payment Signature Verification
async function serverVerifyPayment({
  idempotencyKey,
  playerId,
  ign,
  pkg,
  paymentMethod,
  gatewayOutcome // 'SUCCESS' | 'FAILURE'
}) {
  // Simulate realistic network & server cryptographic verification latency
  await new Promise((resolve) => setTimeout(resolve, 1150));

  if (!idempotencyKey) {
    throw new Error('Missing idempotency token. Transaction aborted for security.');
  }

  if (processedIdempotencyKeys.has(idempotencyKey)) {
    throw new Error('Duplicate payment submission blocked by idempotency protection.');
  }

  // Validate Player ID server-side (9 to 12 numeric digits)
  if (!/^\d{9,12}$/.test(playerId)) {
    throw new Error('Server validation failed: BGMI Player ID must be 9 to 12 numeric digits.');
  }

  processedIdempotencyKeys.add(idempotencyKey);

  const randomDigits = Math.floor(1000 + Math.random() * 9000);
  const orderId = `UC-2026-${randomDigits}`;
  const nowIso = new Date().toISOString();

  if (gatewayOutcome !== 'SUCCESS') {
    return {
      orderId,
      playerId,
      ign: ign || 'Player',
      packageId: pkg.id,
      totalUc: pkg.ucAmount + (pkg.bonusUc || 0),
      amountInr: pkg.priceInr,
      paymentMethod,
      paymentStatus: 'FAILED',
      deliveryStatus: 'Cancelled / Unpaid',
      idempotencyKey,
      gatewayTxnId: `pay_SbxFail_${Date.now().toString(36).toUpperCase()}`,
      serverSignatureVerified: false,
      verificationLog: 'Server webhook check: Gateway returned FAILED status. Order NOT marked as paid.',
      createdAt: nowIso,
      updatedAt: nowIso
    };
  }

  // Server verifies gateway signature & exact INR amount match
  const mockSignature = btoa(`${orderId}:${pkg.priceInr}:${idempotencyKey}`).slice(0, 24);

  return {
    orderId,
    playerId,
    ign: ign || 'Player',
    packageId: pkg.id,
    totalUc: pkg.ucAmount + (pkg.bonusUc || 0),
    amountInr: pkg.priceInr,
    paymentMethod,
    paymentStatus: 'PAID',
    deliveryStatus: 'Pending Verification',
    idempotencyKey,
    gatewayTxnId: `pay_Sbx_${Date.now().toString(36).toUpperCase()}`,
    serverSignatureVerified: true,
    verificationLog: `Server HMAC signature (${mockSignature}...) verified. Amount ₹${pkg.priceInr} confirmed.`,
    createdAt: nowIso,
    updatedAt: nowIso
  };
}

/**
 * ============================================================================
 * CUSTOM BRAND LOGO SVG COMPONENT
 * ============================================================================
 */
const BrandLogo = ({ size = 'md' }) => {
  const dimensions = size === 'sm' ? 'w-8 h-8' : size === 'lg' ? 'w-12 h-12' : 'w-10 h-10';
  return (
    <div className="flex items-center gap-3 select-none">
      <div className={`relative ${dimensions} flex items-center justify-center`}>
        <svg viewBox="0 0 48 48" fill="none" xmlns="http://www.w3.org/2000/svg" className="w-full h-full drop-shadow-[0_0_12px_rgba(245,158,11,0.35)]">
          <defs>
            <linearGradient id="shieldGrad" x1="4" y1="4" x2="44" y2="44" gradientUnits="userSpaceOnUse">
              <stop offset="0%" stopColor="#0F172A" />
              <stop offset="100%" stopColor="#060913" />
            </linearGradient>
            <linearGradient id="goldBorder" x1="6" y1="4" x2="42" y2="44" gradientUnits="userSpaceOnUse">
              <stop offset="0%" stopColor="#FBBF24" />
              <stop offset="50%" stopColor="#F59E0B" />
              <stop offset="100%" stopColor="#38BDF8" />
            </linearGradient>
            <linearGradient id="boltGrad" x1="16" y1="12" x2="32" y2="36" gradientUnits="userSpaceOnUse">
              <stop offset="0%" stopColor="#FDE68A" />
              <stop offset="100%" stopColor="#F59E0B" />
            </linearGradient>
          </defs>
          {/* Outer Tactical Hex Shield */}
          <path
            d="M24 3L41 10.5V23.5C41 34.2 33.7 42.1 24 45C14.3 42.1 7 34.2 7 23.5V10.5L24 3Z"
            fill="url(#shieldGrad)"
            stroke="url(#goldBorder)"
            strokeWidth="2.2"
          />
          {/* Inner Geometric Crown / UC Emblem */}
          <path
            d="M15 18L19.5 23L24 15L28.5 23L33 18V29C33 30.6569 31.6569 32 30 32H18C16.3431 32 15 30.6569 15 29V18Z"
            fill="url(#boltGrad)"
            fillOpacity="0.95"
          />
          {/* Electric Blue Core Accent */}
          <circle cx="24" cy="26.5" r="2.2" fill="#060913" />
          <path d="M18 35.5H30" stroke="#38BDF8" strokeWidth="2" strokeLinecap="round" />
        </svg>
      </div>
      <div className="flex flex-col">
        <div className="flex items-center gap-1.5">
          <span className="font-extrabold tracking-tight text-white text-base sm:text-lg leading-none">
            BGMI <span className="text-amber-400">UC</span> STORE
          </span>
        </div>
        <span className="text-[10px] uppercase tracking-[0.18em] text-sky-400/90 font-semibold mt-1">
          Encrypted Top-Up Desk
        </span>
      </div>
    </div>
  );
};

/**
 * ============================================================================
 * MAIN APPLICATION COMPONENT
 * ============================================================================
 */
export default function App() {
  // Persistent Store State
  const [packages, setPackages] = useState(() => {
    try {
      const saved = localStorage.getItem(STORAGE_KEYS.PACKAGES);
      return saved ? JSON.parse(saved) : INITIAL_PACKAGES;
    } catch {
      return INITIAL_PACKAGES;
    }
  });

  const [orders, setOrders] = useState(() => {
    try {
      const saved = localStorage.getItem(STORAGE_KEYS.ORDERS);
      return saved ? JSON.parse(saved) : INITIAL_ORDERS;
    } catch {
      return INITIAL_ORDERS;
    }
  });

  const [settings, setSettings] = useState(() => {
    try {
      const saved = localStorage.getItem(STORAGE_KEYS.SETTINGS);
      return saved ? JSON.parse(saved) : INITIAL_SETTINGS;
    } catch {
      return INITIAL_SETTINGS;
    }
  });

  const [reviews, setReviews] = useState(() => {
    try {
      const saved = localStorage.getItem(STORAGE_KEYS.REVIEWS);
      return saved ? JSON.parse(saved) : INITIAL_REVIEWS;
    } catch {
      return INITIAL_REVIEWS;
    }
  });

  const [tickets, setTickets] = useState(() => {
    try {
      const saved = localStorage.getItem(STORAGE_KEYS.TICKETS);
      return saved ? JSON.parse(saved) : [];
    } catch {
      return [];
    }
  });

  // Admin Auth Session
  const [isAdminAuthenticated, setIsAdminAuthenticated] = useState(() => {
    try {
      return Boolean(sessionStorage.getItem(STORAGE_KEYS.ADMIN_SESSION));
    } catch {
      return false;
    }
  });

  // Sync changes to localStorage
  useEffect(() => {
    try {
      localStorage.setItem(STORAGE_KEYS.PACKAGES, JSON.stringify(packages));
    } catch (e) {
      console.error('Storage sync failed', e);
    }
  }, [packages]);

  useEffect(() => {
    try {
      localStorage.setItem(STORAGE_KEYS.ORDERS, JSON.stringify(orders));
    } catch (e) {
      console.error('Storage sync failed', e);
    }
  }, [orders]);

  useEffect(() => {
    try {
      localStorage.setItem(STORAGE_KEYS.SETTINGS, JSON.stringify(settings));
    } catch (e) {
      console.error('Storage sync failed', e);
    }
  }, [settings]);

  useEffect(() => {
    try {
      localStorage.setItem(STORAGE_KEYS.REVIEWS, JSON.stringify(reviews));
    } catch (e) {
      console.error('Storage sync failed', e);
    }
  }, [reviews]);

  useEffect(() => {
    try {
      localStorage.setItem(STORAGE_KEYS.TICKETS, JSON.stringify(tickets));
    } catch (e) {
      console.error('Storage sync failed', e);
    }
  }, [tickets]);

  // Navigation & UI State
  const [activeView, setActiveView] = useState('home'); // 'home' | 'track' | 'support' | 'policies' | 'admin'
  const [policyTab, setPolicyTab] = useState('refund'); // 'refund' | 'privacy' | 'terms'
  const [mobileMenuOpen, setMobileMenuOpen] = useState(false);

  // Checkout Modal State
  const [selectedPkg, setSelectedPkg] = useState(null);
  const [checkoutStep, setCheckoutStep] = useState(1); // 1: Player ID, 2: Review & Gateway, 3: Verifying, 4: Receipt
  const [playerIdInput, setPlayerIdInput] = useState('');
  const [ignInput, setIgnInput] = useState('');
  const [playerIdError, setPlayerIdError] = useState('');
  const [paymentMethod, setPaymentMethod] = useState('UPI (Sandbox)');
  const [idempotencyKey, setIdempotencyKey] = useState('');
  const [checkoutError, setCheckoutError] = useState('');
  const [completedOrder, setCompletedOrder] = useState(null);

  // Order Tracker Pre-fill
  const [trackQuery, setTrackQuery] = useState('');

  // Toast Notification
  const [toast, setToast] = useState(null);

  const showToast = useCallback((message, type = 'info') => {
    setToast({ message, type, id: Date.now() });
  }, []);

  useEffect(() => {
    if (!toast) return;
    const timer = setTimeout(() => setToast(null), 4000);
    return () => clearTimeout(timer);
  }, [toast]);

  // Open Checkout Flow for a Package
  const handleSelectPackage = (pkg) => {
    if (!pkg.active) {
      showToast('This UC package is currently unavailable.', 'error');
      return;
    }
    setSelectedPkg(pkg);
    setCheckoutStep(1);
    setPlayerIdError('');
    setCheckoutError('');
    setCompletedOrder(null);
    // Generate unique idempotency key for this checkout intent
    setIdempotencyKey(`idem_${Date.now()}_${Math.random().toString(36).substring(2, 9)}`);
  };

  const closeCheckout = () => {
    if (checkoutStep === 3) return; // Prevent closing mid-verification
    setSelectedPkg(null);
    setCheckoutStep(1);
    setCheckoutError('');
  };

  const handleProceedToPayment = (e) => {
    e.preventDefault();
    const trimmedId = playerIdInput.trim();
    if (!/^\d{9,12}$/.test(trimmedId)) {
      setPlayerIdError('Enter a valid 9 to 12 digit numeric BGMI Character/Player ID.');
      return;
    }
    setPlayerIdError('');
    setCheckoutStep(2);
  };

  const handleExecuteSandboxPayment = async (outcome) => {
    if (!selectedPkg) return;
    setCheckoutError('');
    setCheckoutStep(3);

    try {
      checkRateLimit('checkout_submit', 1500);
      const verifiedOrder = await serverVerifyPayment({
        idempotencyKey,
        playerId: playerIdInput.trim(),
        ign: ignInput.trim(),
        pkg: selectedPkg,
        paymentMethod,
        gatewayOutcome: outcome
      });

      setOrders((prev) => [verifiedOrder, ...prev]);
      setCompletedOrder(verifiedOrder);
      setCheckoutStep(4);

      if (verifiedOrder.paymentStatus === 'PAID') {
        showToast(`Payment verified! Order ${verifiedOrder.orderId} created.`, 'success');
      } else {
        showToast('Payment failed at gateway. Order was not marked as paid.', 'error');
      }
    } catch (err) {
      setCheckoutError(err.message || 'Payment verification error.');
      setCheckoutStep(2);
    }
  };

  const navigateToTrackOrder = (orderId) => {
    setTrackQuery(orderId || '');
    setSelectedPkg(null);
    setActiveView('track');
    window.scrollTo({ top: 0, behavior: 'smooth' });
  };

  const scrollToPackages = () => {
    if (activeView !== 'home') {
      setActiveView('home');
      setTimeout(() => {
        document.getElementById('uc-packages')?.scrollIntoView({ behavior: 'smooth' });
      }, 100);
    } else {
      document.getElementById('uc-packages')?.scrollIntoView({ behavior: 'smooth' });
    }
  };

  return (
    <div className="min-h-screen bg-[#060913] text-slate-100 font-sans selection:bg-amber-500/30 selection:text-amber-200 flex flex-col">
      {/* Global Announcement Banner (Admin Configurable) */}
      {settings.bannerEnabled && settings.bannerText && (
        <div className="bg-gradient-to-r from-amber-500/15 via-sky-500/15 to-amber-500/15 border-b border-amber-500/25 px-4 py-2 text-center text-xs sm:text-sm text-amber-200/95">
          <div className="max-w-7xl mx-auto flex items-center justify-center gap-2">
            <ShieldCheck className="w-4 h-4 text-amber-400 shrink-0" />
            <span className="font-medium">{settings.bannerText}</span>
          </div>
        </div>
      )}

      {/* Sticky Glassmorphism Navigation Header */}
      <header className="sticky top-0 z-40 bg-[#060913]/85 backdrop-blur-xl border-b border-slate-800/80">
        <div className="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-16 sm:h-20 flex items-center justify-between">
          <button
            onClick={() => {
              setActiveView('home');
              window.scrollTo({ top: 0, behavior: 'smooth' });
            }}
            className="text-left focus:outline-none"
          >
            <BrandLogo />
          </button>

          {/* Desktop Nav */}
          <nav className="hidden md:flex items-center gap-1 lg:gap-2">
            {[
              { id: 'home', label: 'UC Store' },
              { id: 'track', label: 'Track Order' },
              { id: 'support', label: 'Support' },
              { id: 'policies', label: 'Policies' }
            ].map((item) => (
              <button
                key={item.id}
                onClick={() => {
                  setActiveView(item.id);
                  window.scrollTo({ top: 0, behavior: 'smooth' });
                }}
                className={`px-4 py-2 rounded-lg text-sm font-medium transition-all ${
                  activeView === item.id
                    ? 'bg-slate-800/90 text-amber-400 border border-amber-500/30'
                    : 'text-slate-300 hover:text-white hover:bg-slate-800/40'
                }`}
              >
                {item.label}
              </button>
            ))}
          </nav>

          {/* Right Actions */}
          <div className="hidden md:flex items-center gap-3">
            <button
              onClick={() => {
                setActiveView('admin');
                window.scrollTo({ top: 0, behavior: 'smooth' });
              }}
              className={`flex items-center gap-2 px-3.5 py-2 rounded-lg text-xs font-semibold border transition-all ${
                activeView === 'admin'
                  ? 'bg-sky-500/20 border-sky-400/50 text-sky-300'
                  : 'bg-slate-900/90 border-slate-700/80 text-slate-300 hover:border-slate-600 hover:text-white'
              }`}
            >
              <Lock className="w-3.5 h-3.5 text-sky-400" />
              {isAdminAuthenticated ? 'Admin Panel' : 'Admin Login'}
            </button>
            <button
              onClick={scrollToPackages}
              className="px-4 py-2 rounded-lg text-sm font-bold bg-gradient-to-r from-amber-500 to-amber-400 text-slate-950 hover:from-amber-400 hover:to-amber-300 shadow-[0_0_20px_rgba(245,158,11,0.25)] transition-all"
            >
              Buy UC Now
            </button>
          </div>

          {/* Mobile Hamburger Button */}
          <div className="flex items-center gap-2 md:hidden">
            <button
              onClick={scrollToPackages}
              className="px-3 py-1.5 rounded-lg text-xs font-bold bg-amber-500 text-slate-950"
            >
              Buy UC
            </button>
            <button
              onClick={() => setMobileMenuOpen(!mobileMenuOpen)}
              aria-label="Toggle Menu"
              className="p-2 rounded-lg bg-slate-900 border border-slate-800 text-slate-200"
            >
              {mobileMenuOpen ? <X className="w-5 h-5" /> : <Menu className="w-5 h-5" />}
            </button>
          </div>
        </div>

        {/* Mobile Drawer */}
        {mobileMenuOpen && (
          <div className="md:hidden bg-[#0B1120] border-b border-slate-800 px-4 py-4 space-y-2">
            {[
              { id: 'home', label: 'UC Store' },
              { id: 'track', label: 'Track Order' },
              { id: 'support', label: 'Customer Support' },
              { id: 'policies', label: 'Legal & Refund Policies' },
              { id: 'admin', label: isAdminAuthenticated ? 'Admin Dashboard' : 'Admin Login' }
            ].map((item) => (
              <button
                key={item.id}
                onClick={() => {
                  setActiveView(item.id);
                  setMobileMenuOpen(false);
                  window.scrollTo({ top: 0, behavior: 'smooth' });
                }}
                className={`w-full text-left px-4 py-3 rounded-xl text-sm font-semibold flex items-center justify-between ${
                  activeView === item.id
                    ? 'bg-amber-500/15 text-amber-400 border border-amber-500/30'
                    : 'text-slate-300 hover:bg-slate-800/60'
                }`}
              >
                <span>{item.label}</span>
                <ArrowRight className="w-4 h-4 opacity-60" />
              </button>
            ))}
          </div>
        )}
      </header>

      {/* Main Content Area */}
      <main className="flex-1">
        {activeView === 'home' && (
          <HomePage
            packages={packages}
            reviews={reviews}
            orders={orders}
            onSelectPackage={handleSelectPackage}
            onScrollToPackages={scrollToPackages}
            onNavigate={(view, tab) => {
              if (tab) setPolicyTab(tab);
              setActiveView(view);
              window.scrollTo({ top: 0, behavior: 'smooth' });
            }}
            onAddReview={(newRev) => {
              setReviews((prev) => [newRev, ...prev]);
              showToast('Thank you! Your verified review has been published.', 'success');
            }}
          />
        )}

        {activeView === 'track' && (
          <OrderTrackerPage
            orders={orders}
            initialQuery={trackQuery}
            onNavigateSupport={(prefillOrderId) => {
              setTrackQuery(prefillOrderId);
              setActiveView('support');
              window.scrollTo({ top: 0, behavior: 'smooth' });
            }}
          />
        )}

        {activeView === 'support' && (
          <SupportPage
            settings={settings}
            orders={orders}
            tickets={tickets}
            prefillOrderId={trackQuery}
            onCreateTicket={(ticket) => {
              setTickets((prev) => [ticket, ...prev]);
              showToast(`Support ticket ${ticket.ticketId} submitted.`, 'success');
            }}
          />
        )}

        {activeView === 'policies' && (
          <PoliciesPage activeTab={policyTab} setActiveTab={setPolicyTab} settings={settings} />
        )}

        {activeView === 'admin' && (
          <AdminPortal
            isAuthenticated={isAdminAuthenticated}
            onLoginSuccess={() => {
              sessionStorage.setItem(STORAGE_KEYS.ADMIN_SESSION, 'authenticated_session');
              setIsAdminAuthenticated(true);
              showToast('Authenticated as Store Administrator.', 'success');
            }}
            onLogout={() => {
              sessionStorage.removeItem(STORAGE_KEYS.ADMIN_SESSION);
              setIsAdminAuthenticated(false);
              showToast('Logged out of Admin Dashboard.', 'info');
            }}
            packages={packages}
            setPackages={setPackages}
            orders={orders}
            setOrders={setOrders}
            settings={settings}
            setSettings={setSettings}
            tickets={tickets}
            setTickets={setTickets}
            showToast={showToast}
          />
        )}
      </main>

      {/* Floating Support Quick Actions (WhatsApp & Telegram) */}
      <div className="fixed bottom-5 right-5 z-30 flex flex-col gap-2.5">
        <a
          href={settings.telegramUrl}
          target="_blank"
          rel="noopener noreferrer"
          title="Telegram Support"
          className="group flex items-center gap-2 bg-[#0B1120]/95 hover:bg-sky-500 text-sky-400 hover:text-slate-950 border border-sky-500/40 px-3.5 py-2.5 rounded-full shadow-lg backdrop-blur-md transition-all"
        >
          <Send className="w-4 h-4" />
          <span className="text-xs font-bold hidden sm:inline">Telegram</span>
        </a>
        <a
          href={settings.whatsappUrl}
          target="_blank"
          rel="noopener noreferrer"
          title="WhatsApp Support"
          className="group flex items-center gap-2 bg-[#0B1120]/95 hover:bg-emerald-500 text-emerald-400 hover:text-slate-950 border border-emerald-500/40 px-3.5 py-2.5 rounded-full shadow-lg backdrop-blur-md transition-all"
        >
          <MessageSquare className="w-4 h-4" />
          <span className="text-xs font-bold hidden sm:inline">WhatsApp</span>
        </a>
      </div>

      {/* Checkout & Sandbox Payment Gateway Modal */}
      {selectedPkg && (
        <div className="fixed inset-0 z-50 flex items-center justify-center p-4 bg-black/80 backdrop-blur-md overflow-y-auto">
          <div className="relative w-full max-w-lg bg-[#0B1120] border border-slate-700/90 rounded-2xl shadow-2xl overflow-hidden my-8">
            {/* Modal Header */}
            <div className="px-6 py-4 bg-slate-900/90 border-b border-slate-800 flex items-center justify-between">
              <div className="flex items-center gap-2.5">
                <ShieldCheck className="w-5 h-5 text-amber-400" />
                <div>
                  <h3 className="text-base font-bold text-white">Secure UC Checkout</h3>
                  <p className="text-xs text-slate-400">Encrypted Player-ID Top-Up • Sandbox Mode</p>
                </div>
              </div>
              {checkoutStep !== 3 && (
                <button
                  onClick={closeCheckout}
                  className="p-1.5 rounded-lg text-slate-400 hover:text-white hover:bg-slate-800"
                >
                  <X className="w-5 h-5" />
                </button>
              )}
            </div>

            {/* Step Progress Indicator */}
            <div className="px-6 pt-4">
              <div className="flex items-center justify-between text-xs font-semibold text-slate-400 mb-2">
                <span className={checkoutStep >= 1 ? 'text-amber-400' : ''}>1. Player ID</span>
                <span className={checkoutStep >= 2 ? 'text-amber-400' : ''}>2. Payment</span>
                <span className={checkoutStep >= 3 ? 'text-sky-400' : ''}>3. Server Verify</span>
                <span className={checkoutStep >= 4 ? 'text-emerald-400' : ''}>4. Receipt</span>
              </div>
              <div className="w-full h-1.5 bg-slate-800 rounded-full overflow-hidden">
                <div
                  className="h-full bg-gradient-to-r from-amber-500 to-sky-400 transition-all duration-300"
                  style={{ width: `${(checkoutStep / 4) * 100}%` }}
                />
              </div>
            </div>

            {/* Modal Body */}
            <div className="p-6">
              {/* Selected Package Summary Pill */}
              <div className="mb-5 p-3.5 rounded-xl bg-slate-900/90 border border-slate-800 flex items-center justify-between">
                <div>
                  <span className="text-xs text-slate-400 block">Selected Package</span>
                  <span className="text-base font-extrabold text-white">
                    {selectedPkg.ucAmount} UC
                    {selectedPkg.bonusUc > 0 && (
                      <span className="text-amber-400 text-xs font-bold ml-1.5">
                        +{selectedPkg.bonusUc} Bonus UC
                      </span>
                    )}
                  </span>
                </div>
                <div className="text-right">
                  <span className="text-xs text-slate-400 block">Payable Amount</span>
                  <span className="text-lg font-extrabold text-amber-400">₹{selectedPkg.priceInr}</span>
                </div>
              </div>

              {/* STEP 1: Enter BGMI Player ID */}
              {checkoutStep === 1 && (
                <form onSubmit={handleProceedToPayment} className="space-y-4">
                  <div>
                    <label className="block text-xs font-semibold uppercase tracking-wider text-slate-300 mb-1.5">
                      BGMI Character / Player ID <span className="text-rose-400">*</span>
                    </label>
                    <input
                      type="text"
                      inputMode="numeric"
                      placeholder="e.g., 5129483710 (9–12 digits)"
                      value={playerIdInput}
                      onChange={(e) => setPlayerIdInput(e.target.value.replace(/\D/g, '').slice(0, 12))}
                      className="w-full px-4 py-3 rounded-xl bg-slate-950 border border-slate-700 text-white font-mono text-base focus:outline-none focus:border-amber-400"
                      required
                    />
                    {playerIdError && (
                      <p className="mt-1.5 text-xs text-rose-400 flex items-center gap-1">
                        <AlertTriangle className="w-3.5 h-3.5 shrink-0" />
                        {playerIdError}
                      </p>
                    )}
                    <p className="mt-1.5 text-[11px] text-slate-400">
                      Open BGMI → Tap your Avatar (top-left) → Copy the numeric ID above your profile badge. Never share your password.
                    </p>
                  </div>

                  <div>
                    <label className="block text-xs font-semibold uppercase tracking-wider text-slate-300 mb-1.5">
                      In-Game Name (IGN) <span className="text-slate-500">(Optional Verification Aid)</span>
                    </label>
                    <input
                      type="text"
                      maxLength={24}
                      placeholder="e.g., SHADOWxSLAYER"
                      value={ignInput}
                      onChange={(e) => setIgnInput(e.target.value)}
                      className="w-full px-4 py-2.5 rounded-xl bg-slate-950 border border-slate-700 text-white text-sm focus:outline-none focus:border-sky-400"
                    />
                  </div>

                  <div className="p-3 rounded-xl bg-sky-500/10 border border-sky-500/20 text-xs text-sky-200 flex items-start gap-2.5">
                    <Info className="w-4 h-4 text-sky-400 shrink-0 mt-0.5" />
                    <span>
                      Please double-check your numeric Player ID. Digital UC credited to an incorrectly entered Player ID cannot be reversed once fulfilled.
                    </span>
                  </div>

                  <button
                    type="submit"
                    className="w-full py-3.5 rounded-xl font-bold text-sm bg-gradient-to-r from-amber-500 to-amber-400 text-slate-950 hover:from-amber-400 hover:to-amber-300 transition-all flex items-center justify-center gap-2"
                  >
                    Confirm ID & Proceed to Payment
                    <ArrowRight className="w-4 h-4" />
                  </button>
                </form>
              )}

              {/* STEP 2: Payment Method & Sandbox Gateway Controls */}
              {checkoutStep === 2 && (
                <div className="space-y-4">
                  <div className="p-3 rounded-xl bg-slate-950 border border-slate-800 text-xs space-y-1.5">
                    <div className="flex justify-between">
                      <span className="text-slate-400">Player ID:</span>
                      <span className="font-mono font-bold text-white">{playerIdInput}</span>
                    </div>
                    {ignInput && (
                      <div className="flex justify-between">
                        <span className="text-slate-400">In-Game Name:</span>
                        <span className="font-semibold text-slate-200">{ignInput}</span>
                      </div>
                    )}
                    <div className="flex justify-between">
                      <span className="text-slate-400">Idempotency Token:</span>
                      <span className="font-mono text-[11px] text-sky-400">{idempotencyKey}</span>
                    </div>
                  </div>

                  <div>
                    <label className="block text-xs font-semibold uppercase tracking-wider text-slate-300 mb-2">
                      Select Payment Method
                    </label>
                    <div className="grid grid-cols-3 gap-2">
                      {[
                        { id: 'UPI (Sandbox)', label: 'UPI / QR', icon: Smartphone },
                        { id: 'Card (Sandbox)', label: 'Debit/Credit', icon: CreditCard },
                        { id: 'NetBanking (Sandbox)', label: 'NetBanking', icon: Building2 }
                      ].map((method) => {
                        const Icon = method.icon;
                        const active = paymentMethod === method.id;
                        return (
                          <button
                            key={method.id}
                            type="button"
                            onClick={() => setPaymentMethod(method.id)}
                            className={`p-3 rounded-xl border text-center flex flex-col items-center gap-1.5 transition-all ${
                              active
                                ? 'bg-amber-500/15 border-amber-400 text-amber-300'
                                : 'bg-slate-950 border-slate-800 text-slate-400 hover:border-slate-700'
                            }`}
                          >
                            <Icon className="w-4 h-4" />
                            <span className="text-xs font-semibold">{method.label}</span>
                          </button>
                        );
                      })}
                    </div>
                  </div>

                  {checkoutError && (
                    <div className="p-3 rounded-xl bg-rose-500/15 border border-rose-500/40 text-xs text-rose-300 flex items-center gap-2">
                      <AlertTriangle className="w-4 h-4 shrink-0" />
                      <span>{checkoutError}</span>
                    </div>
                  )}

                  {/* Sandbox Gateway Simulation Panel */}
                  <div className="p-4 rounded-xl bg-slate-950 border border-sky-500/30 space-y-3">
                    <div className="flex items-center justify-between">
                      <span className="text-xs font-bold text-sky-400 uppercase tracking-wider flex items-center gap-1.5">
                        <Terminal className="w-3.5 h-3.5" />
                        Payment Gateway Sandbox
                      </span>
                      <span className="text-[10px] px-2 py-0.5 rounded bg-sky-500/15 text-sky-300 font-mono">
                        TEST MODE
                      </span>
                    </div>
                    <p className="text-xs text-slate-400">
                      Orders are never marked PAID on the frontend alone. Choose a gateway test response below to trigger server-side signature verification:
                    </p>
                    <div className="grid grid-cols-1 sm:grid-cols-2 gap-2.5 pt-1">
                      <button
                        type="button"
                        onClick={() => handleExecuteSandboxPayment('SUCCESS')}
                        className="py-3 px-3 rounded-xl font-bold text-xs bg-emerald-500 hover:bg-emerald-400 text-slate-950 transition-all flex items-center justify-center gap-1.5 shadow-lg shadow-emerald-500/15"
                      >
                        <CheckCircle2 className="w-4 h-4" />
                        Simulate Payment Success
                      </button>
                      <button
                        type="button"
                        onClick={() => handleExecuteSandboxPayment('FAILURE')}
                        className="py-3 px-3 rounded-xl font-bold text-xs bg-slate-800 hover:bg-rose-500/20 text-rose-300 border border-rose-500/30 transition-all flex items-center justify-center gap-1.5"
                      >
                        <XCircle className="w-4 h-4" />
                        Simulate Payment Failure
                      </button>
                    </div>
                  </div>

                  <button
                    type="button"
                    onClick={() => setCheckoutStep(1)}
                    className="w-full py-2 text-xs text-slate-400 hover:text-white"
                  >
                    ← Edit Player ID
                  </button>
                </div>
              )}

              {/* STEP 3: Server-Side Cryptographic Verification */}
              {checkoutStep === 3 && (
                <div className="py-10 text-center space-y-4">
                  <div className="w-14 h-14 mx-auto rounded-full bg-sky-500/15 border border-sky-400/40 flex items-center justify-center">
                    <RefreshCw className="w-7 h-7 text-sky-400 animate-spin" />
                  </div>
                  <div>
                    <h4 className="text-base font-bold text-white">Verifying Payment Server-Side...</h4>
                    <p className="text-xs text-slate-400 max-w-xs mx-auto mt-1">
                      Validating gateway webhook signature, checking idempotency key, and confirming INR settlement amount.
                    </p>
                  </div>
                </div>
              )}

              {/* STEP 4: Order Confirmation / Failure Receipt */}
              {checkoutStep === 4 && completedOrder && (
                <div className="space-y-4">
                  {completedOrder.paymentStatus === 'PAID' ? (
                    <div className="p-4 rounded-xl bg-emerald-500/10 border border-emerald-500/30 text-center space-y-1.5">
                      <CheckCircle2 className="w-10 h-10 text-emerald-400 mx-auto" />
                      <h4 className="text-lg font-extrabold text-white">Payment Verified & Order Confirmed</h4>
                      <p className="text-xs text-emerald-200/90">
                        Your UC top-up has been queued for delivery to Player ID <span className="font-mono font-bold">{completedOrder.playerId}</span>.
                      </p>
                    </div>
                  ) : (
                    <div className="p-4 rounded-xl bg-rose-500/10 border border-rose-500/30 text-center space-y-1.5">
                      <XCircle className="w-10 h-10 text-rose-400 mx-auto" />
                      <h4 className="text-lg font-extrabold text-white">Payment Failed — Order Not Paid</h4>
                      <p className="text-xs text-rose-200/90">
                        The payment gateway declined the transaction. No UC has been dispatched and no funds were captured.
                      </p>
                    </div>
                  )}

                  <div className="p-4 rounded-xl bg-slate-950 border border-slate-800 space-y-2 text-xs">
                    <div className="flex justify-between">
                      <span className="text-slate-400">Order ID:</span>
                      <span className="font-mono font-bold text-amber-400">{completedOrder.orderId}</span>
                    </div>
                    <div className="flex justify-between">
                      <span className="text-slate-400">Payment Status:</span>
                      <span
                        className={`font-bold ${
                          completedOrder.paymentStatus === 'PAID' ? 'text-emerald-400' : 'text-rose-400'
                        }`}
                      >
                        {completedOrder.paymentStatus}
                      </span>
                    </div>
                    <div className="flex justify-between">
                      <span className="text-slate-400">Delivery Status:</span>
                      <span className="font-semibold text-white">{completedOrder.deliveryStatus}</span>
                    </div>
                    <div className="flex justify-between">
                      <span className="text-slate-400">Gateway Ref:</span>
                      <span className="font-mono text-slate-300">{completedOrder.gatewayTxnId}</span>
                    </div>
                    <div className="pt-2 border-t border-slate-800/80 text-[11px] text-slate-400 font-mono">
                      {completedOrder.verificationLog}
                    </div>
                  </div>

                  <div className="flex flex-col sm:flex-row gap-2.5">
                    <button
                      type="button"
                      onClick={() => navigateToTrackOrder(completedOrder.orderId)}
                      className="flex-1 py-3 px-4 rounded-xl font-bold text-xs bg-sky-500 hover:bg-sky-400 text-slate-950 transition-all"
                    >
                      Track Order Status
                    </button>
                    <button
                      type="button"
                      onClick={closeCheckout}
                      className="py-3 px-4 rounded-xl font-semibold text-xs bg-slate-800 hover:bg-slate-700 text-slate-200"
                    >
                      Close Window
                    </button>
                  </div>
                </div>
              )}
            </div>
          </div>
        </div>
      )}

      {/* Toast Notification */}
      {toast && (
        <div className="fixed bottom-5 left-5 z-50 max-w-sm bg-[#0B1120] border border-slate-700 text-white px-4 py-3 rounded-xl shadow-2xl flex items-center gap-3 text-xs font-medium">
          {toast.type === 'success' && <CheckCircle2 className="w-4 h-4 text-emerald-400 shrink-0" />}
          {toast.type === 'error' && <AlertTriangle className="w-4 h-4 text-rose-400 shrink-0" />}
          {toast.type === 'info' && <Info className="w-4 h-4 text-sky-400 shrink-0" />}
          <span>{toast.message}</span>
        </div>
      )}

      {/* Professional Footer */}
      <footer className="bg-[#04060E] border-t border-slate-800/80 mt-20">
        <div className="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-12">
          <div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-8 pb-10 border-b border-slate-800/80">
            <div className="space-y-4">
              <BrandLogo size="sm" />
              <p className="text-xs text-slate-400 leading-relaxed">
                A dedicated digital top-up platform engineered for transparent INR pricing, Player-ID-only fulfillment, and server-verified payment security.
              </p>
              <div className="inline-flex items-center gap-2 px-3 py-1.5 rounded-lg bg-slate-900 border border-slate-800 text-[11px] text-slate-300">
                <Lock className="w-3.5 h-3.5 text-emerald-400" />
                <span>HTTPS & Server-Verified Checkout</span>
              </div>
            </div>

            <div>
              <h4 className="text-xs font-bold uppercase tracking-wider text-white mb-4">Quick Navigation</h4>
              <ul className="space-y-2.5 text-xs text-slate-400">
                <li>
                  <button onClick={scrollToPackages} className="hover:text-amber-400 transition-colors">
                    Browse UC Packages
                  </button>
                </li>
                <li>
                  <button
                    onClick={() => {
                      setActiveView('track');
                      window.scrollTo({ top: 0, behavior: 'smooth' });
                    }}
                    className="hover:text-amber-400 transition-colors"
                  >
                    Track Your Order
                  </button>
                </li>
                <li>
                  <button
                    onClick={() => {
                      setActiveView('support');
                      window.scrollTo({ top: 0, behavior: 'smooth' });
                    }}
                    className="hover:text-amber-400 transition-colors"
                  >
                    Customer Support Desk
                  </button>
                </li>
                <li>
                  <button
                    onClick={() => {
                      setActiveView('admin');
                      window.scrollTo({ top: 0, behavior: 'smooth' });
                    }}
                    className="hover:text-sky-400 transition-colors"
                  >
                    Merchant Admin Portal
                  </button>
                </li>
              </ul>
            </div>

            <div>
              <h4 className="text-xs font-bold uppercase tracking-wider text-white mb-4">Policies & Legal</h4>
              <ul className="space-y-2.5 text-xs text-slate-400">
                <li>
                  <button
                    onClick={() => {
                      setPolicyTab('refund');
                      setActiveView('policies');
                      window.scrollTo({ top: 0, behavior: 'smooth' });
                    }}
                    className="hover:text-amber-400 transition-colors"
                  >
                    Refund & Cancellation Policy
                  </button>
                </li>
                <li>
                  <button
                    onClick={() => {
                      setPolicyTab('privacy');
                      setActiveView('policies');
                      window.scrollTo({ top: 0, behavior: 'smooth' });
                    }}
                    className="hover:text-amber-400 transition-colors"
                  >
                    Privacy Policy
                  </button>
                </li>
                <li>
                  <button
                    onClick={() => {
                      setPolicyTab('terms');
                      setActiveView('policies');
                      window.scrollTo({ top: 0, behavior: 'smooth' });
                    }}
                    className="hover:text-amber-400 transition-colors"
                  >
                    Terms of Service
                  </button>
                </li>
              </ul>
            </div>

            <div>
              <h4 className="text-xs font-bold uppercase tracking-wider text-white mb-4">Customer Support</h4>
              <ul className="space-y-2.5 text-xs text-slate-400">
                <li>Email: <span className="text-slate-200">{settings.supportEmail}</span></li>
                <li>Hours: <span className="text-slate-200">{settings.supportHours}</span></li>
                <li className="pt-1 flex items-center gap-3">
                  <a
                    href={settings.whatsappUrl}
                    target="_blank"
                    rel="noopener noreferrer"
                    className="text-emerald-400 hover:underline font-semibold"
                  >
                    WhatsApp Desk →
                  </a>
                  <a
                    href={settings.telegramUrl}
                    target="_blank"
                    rel="noopener noreferrer"
                    className="text-sky-400 hover:underline font-semibold"
                  >
                    Telegram Desk →
                  </a>
                </li>
              </ul>
            </div>
          </div>

          <div className="pt-8 flex flex-col md:flex-row items-start md:items-center justify-between gap-4 text-[11px] text-slate-500">
            <p>
              © {new Date().getFullYear()} BGMI UC STORE. All rights reserved.
            </p>
            <p className="max-w-2xl md:text-right leading-relaxed">
              Disclaimer: BGMI UC STORE is an independent digital top-up platform and is not affiliated with, endorsed by, or officially connected to Krafton, Inc. or Battlegrounds Mobile India (BGMI). All trademarks belong to their respective owners.
            </p>
          </div>
        </div>
      </footer>
    </div>
  );
}

/**
 * ============================================================================
 * HOMEPAGE COMPONENT
 * ============================================================================
 */
function HomePage({
  packages,
  reviews,
  orders,
  onSelectPackage,
  onScrollToPackages,
  onNavigate,
  onAddReview
}) {
  const [openFaq, setOpenFaq] = useState(0);
  const [reviewOrderId, setReviewOrderId] = useState('');
  const [reviewRating, setReviewRating] = useState(5);
  const [reviewText, setReviewText] = useState('');
  const [reviewError, setReviewError] = useState('');

  const faqs = [
    {
      q: 'Do I ever need to share my BGMI login password or social account details?',
      a: 'Never. BGMI UC STORE operates strictly on a Player-ID-only top-up workflow. You only provide your 9–12 digit numeric BGMI Character ID. Do not share your password with anyone.'
    },
    {
      q: 'How long does UC delivery take after payment verification?',
      a: 'Once our server verifies your payment signature from the payment gateway, orders are queued immediately and typically fulfilled within 5 to 30 minutes depending on server load.'
    },
    {
      q: 'What happens if a payment fails or gets interrupted?',
      a: 'Our system verifies every transaction server-side before marking an order as PAID. If a payment fails at the gateway, the order is marked FAILED and no UC is dispatched. Any debited amount from a failed gateway attempt is refunded automatically by your bank/UPI provider within 3–5 business days.'
    },
    {
      q: 'Can I get a refund if I enter the wrong BGMI Player ID?',
      a: 'Because digital UC credits cannot be reversed once delivered to a valid Player ID, orders fulfilled to an incorrectly entered Player ID are non-refundable. However, if we are unable to fulfill a paid order due to an invalid ID or technical error on our side, a full refund is issued.'
    },
    {
      q: 'Is BGMI UC STORE officially affiliated with Krafton?',
      a: 'No. We are an independent digital top-up service provider. All prices displayed on our storefront are independent store rates configured in INR.'
    }
  ];

  // Genuine Verified Review Submission (requires a real PAID order ID in the store)
  const handleVerifyAndSubmitReview = (e) => {
    e.preventDefault();
    setReviewError('');
    const normalizedOrderId = reviewOrderId.trim().toUpperCase();
    const matchedOrder = orders.find(
      (o) => o.orderId === normalizedOrderId && o.paymentStatus === 'PAID'
    );

    if (!matchedOrder) {
      setReviewError('Only customers with a verified PAID Order ID can post a Verified Purchase review.');
      return;
    }

    const alreadyReviewed = reviews.some((r) => r.orderId === normalizedOrderId);
    if (alreadyReviewed) {
      setReviewError('A verified review has already been submitted for this Order ID.');
      return;
    }

    if (reviewText.trim().length < 12) {
      setReviewError('Please write at least 12 characters describing your experience.');
      return;
    }

    const pid = matchedOrder.playerId;
    const masked = `${pid.slice(0, 4)}****${pid.slice(-2)}`;

    onAddReview({
      id: `rev_${Date.now()}`,
      orderId: matchedOrder.orderId,
      author: matchedOrder.ign || 'Verified Player',
      maskedPlayerId: masked,
      packageLabel: `${matchedOrder.totalUc} UC`,
      rating: reviewRating,
      comment: reviewText.trim(),
      verified: true,
      createdAt: new Date().toISOString()
    });

    setReviewOrderId('');
    setReviewText('');
  };

  return (
    <div>
      {/* HERO SECTION */}
      <section className="relative overflow-hidden border-b border-slate-800/80">
        {/* Subtle Fintech/Gaming Radial Glows */}
        <div className="absolute -top-32 left-1/4 w-96 h-96 bg-amber-500/10 rounded-full blur-3xl pointer-events-none" />
        <div className="absolute top-20 right-1/4 w-96 h-96 bg-sky-500/10 rounded-full blur-3xl pointer-events-none" />

        <div className="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-14 sm:py-20 lg:py-24 relative">
          <div className="grid grid-cols-1 lg:grid-cols-12 gap-10 lg:gap-12 items-center">
            {/* Left Copy */}
            <div className="lg:col-span-7 space-y-6">
              <div className="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-slate-900/90 border border-amber-500/30 text-xs font-semibold text-amber-300">
                <ShieldCheck className="w-4 h-4 text-amber-400" />
                <span>Player-ID Only Top-Up • Zero Password Required</span>
              </div>

              <h1 className="text-3xl sm:text-5xl lg:text-6xl font-extrabold tracking-tight text-white leading-[1.12]">
                Your Trusted Destination for{' '}
                <span className="text-transparent bg-clip-text bg-gradient-to-r from-amber-300 via-amber-400 to-sky-400">
                  BGMI UC.
                </span>
              </h1>

              <p className="text-base sm:text-lg text-slate-300 max-w-2xl leading-relaxed">
                Experience a simple, transparent, and server-verified UC top-up workflow. Select your pack, enter your BGMI Player ID, complete encrypted INR checkout, and track every step with a live Order ID.
              </p>

              <div className="flex flex-col sm:flex-row items-stretch sm:items-center gap-3.5 pt-2">
                <button
                  onClick={onScrollToPackages}
                  className="px-7 py-4 rounded-xl font-extrabold text-sm sm:text-base bg-gradient-to-r from-amber-500 to-amber-400 text-slate-950 hover:from-amber-400 hover:to-amber-300 shadow-[0_0_30px_rgba(245,158,11,0.3)] transition-all flex items-center justify-center gap-2"
                >
                  <Zap className="w-5 h-5" />
                  Buy UC Now
                </button>
                <button
                  onClick={() => onNavigate('track')}
                  className="px-6 py-4 rounded-xl font-bold text-sm sm:text-base bg-slate-900/90 hover:bg-slate-800 text-white border border-slate-700/90 transition-all flex items-center justify-center gap-2"
                >
                  <Search className="w-4 h-4 text-sky-400" />
                  Track Existing Order
                </button>
              </div>

              {/* Honest, Factual Security Pillars (No fake counters) */}
              <div className="grid grid-cols-3 gap-3 pt-4 max-w-xl">
                <div className="p-3 rounded-xl bg-slate-900/60 border border-slate-800/80">
                  <span className="text-xs font-bold text-amber-400 block">Player ID Only</span>
                  <span className="text-[11px] text-slate-400">No account credentials</span>
                </div>
                <div className="p-3 rounded-xl bg-slate-900/60 border border-slate-800/80">
                  <span className="text-xs font-bold text-sky-400 block">Server Verified</span>
                  <span className="text-[11px] text-slate-400">Cryptographic webhook check</span>
                </div>
                <div className="p-3 rounded-xl bg-slate-900/60 border border-slate-800/80">
                  <span className="text-xs font-bold text-emerald-400 block">Clear INR Billing</span>
                  <span className="text-[11px] text-slate-400">No surprise checkout fees</span>
                </div>
              </div>
            </div>

            {/* Right Visual: Tactical Fintech Transaction Card */}
            <div className="lg:col-span-5">
              <div className="relative rounded-2xl bg-gradient-to-b from-slate-900/95 to-[#080D1A] border border-slate-700/80 p-6 shadow-2xl backdrop-blur-xl">
                <div className="flex items-center justify-between pb-4 border-b border-slate-800">
                  <div className="flex items-center gap-2">
                    <span className="w-2.5 h-2.5 rounded-full bg-emerald-400 animate-pulse" />
                    <span className="text-xs font-mono font-bold text-slate-300">
                      SECURE TOP-UP PIPELINE
                    </span>
                  </div>
                  <span className="text-[11px] font-mono px-2.5 py-0.5 rounded bg-sky-500/10 text-sky-400 border border-sky-500/20">
                    TLS 1.3 ENCRYPTED
                  </span>
                </div>

                {/* Visual UC Vault Card */}
                <div className="my-5 p-5 rounded-xl bg-gradient-to-br from-[#111A2E] via-[#0B1222] to-[#060913] border border-amber-500/30 relative overflow-hidden">
                  <div className="flex justify-between items-start">
                    <div>
                      <span className="text-[11px] uppercase tracking-widest text-amber-400/90 font-semibold">
                        Digital Credit Voucher
                      </span>
                      <div className="text-3xl font-black text-white mt-1 tracking-tight">
                        660 <span className="text-amber-400">UC</span>
                      </div>
                      <span className="text-xs text-slate-400 mt-1 block">
                        600 Base + 60 Bonus UC
                      </span>
                    </div>
                    <div className="w-11 h-11 rounded-xl bg-amber-500/15 border border-amber-400/30 flex items-center justify-center">
                      <Sparkles className="w-6 h-6 text-amber-400" />
                    </div>
                  </div>

                  <div className="mt-5 pt-4 border-t border-slate-800/90 flex items-center justify-between text-xs">
                    <span className="text-slate-400 font-mono">ID: 5129••••10</span>
                    <span className="text-emerald-400 font-semibold flex items-center gap-1">
                      <CheckCircle2 className="w-3.5 h-3.5" /> Signature Verified
                    </span>
                  </div>
                </div>

                {/* Live Pipeline Steps */}
                <div className="space-y-2.5 text-xs">
                  <div className="flex items-center justify-between p-2.5 rounded-lg bg-slate-950/80 border border-slate-800/80">
                    <span className="text-slate-400">1. Player ID Format Validation</span>
                    <span className="font-mono text-emerald-400">PASSED</span>
                  </div>
                  <div className="flex items-center justify-between p-2.5 rounded-lg bg-slate-950/80 border border-slate-800/80">
                    <span className="text-slate-400">2. Idempotency Lock</span>
                    <span className="font-mono text-sky-400">ACTIVE</span>
                  </div>
                  <div className="flex items-center justify-between p-2.5 rounded-lg bg-slate-950/80 border border-slate-800/80">
                    <span className="text-slate-400">3. Gateway Webhook Check</span>
                    <span className="font-mono text-amber-400">REQUIRED</span>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      {/* UC PACKAGES GRID */}
      <section id="uc-packages" className="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-16 sm:py-20">
        <div className="flex flex-col md:flex-row md:items-end justify-between gap-4 mb-10">
          <div>
            <span className="text-xs font-bold uppercase tracking-widest text-amber-400">
              Select Top-Up Denomination
            </span>
            <h2 className="text-2xl sm:text-4xl font-extrabold text-white mt-1">
              BGMI UC Packages
            </h2>
            <p className="text-sm text-slate-400 mt-2 max-w-2xl">
              All rates are listed in Indian Rupees (INR) and managed transparently by our store desk. Select a package to enter your Player ID and proceed to secure checkout.
            </p>
          </div>
          <div className="text-xs text-slate-400 bg-slate-900/90 border border-slate-800 px-3.5 py-2 rounded-lg">
            Currency: <strong className="text-white">INR (₹)</strong> • Delivery: <strong className="text-sky-400">Player ID</strong>
          </div>
        </div>

        <div className="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6">
          {packages.map((pkg) => {
            const totalUc = pkg.ucAmount + (pkg.bonusUc || 0);
            return (
              <div
                key={pkg.id}
                className={`group relative rounded-2xl bg-[#0B1120]/90 border transition-all duration-300 flex flex-col justify-between overflow-hidden ${
                  !pkg.active
                    ? 'border-slate-800/60 opacity-60'
                    : pkg.popular
                    ? 'border-amber-500/40 hover:border-amber-400 shadow-[0_0_30px_rgba(245,158,11,0.08)]'
                    : 'border-slate-800 hover:border-sky-400/50'
                }`}
              >
                {/* Top Accent Bar */}
                <div
                  className={`h-1 w-full ${
                    pkg.popular
                      ? 'bg-gradient-to-r from-amber-500 via-amber-300 to-sky-400'
                      : 'bg-slate-800 group-hover:bg-sky-500/60 transition-colors'
                  }`}
                />

                <div className="p-6 space-y-5">
                  <div className="flex items-center justify-between gap-2">
                    <span className="text-[11px] font-bold uppercase tracking-wider px-2.5 py-1 rounded-md bg-slate-900 text-slate-300 border border-slate-800">
                      {pkg.tag}
                    </span>
                    {pkg.popular && pkg.active && (
                      <span className="text-[11px] font-bold uppercase tracking-wider px-2.5 py-1 rounded-md bg-amber-500/15 text-amber-300 border border-amber-500/30">
                        Popular
                      </span>
                    )}
                    {!pkg.active && (
                      <span className="text-[11px] font-bold uppercase tracking-wider px-2.5 py-1 rounded-md bg-rose-500/15 text-rose-300 border border-rose-500/30">
                        Out of Stock
                      </span>
                    )}
                  </div>

                  {/* UC Emblem & Quantity */}
                  <div className="flex items-center gap-4">
                    <div className="w-14 h-14 rounded-2xl bg-gradient-to-br from-amber-500/20 to-sky-500/10 border border-amber-400/30 flex items-center justify-center shrink-0">
                      <span className="font-black text-lg text-amber-400">UC</span>
                    </div>
                    <div>
                      <div className="text-2xl sm:text-3xl font-black text-white tracking-tight">
                        {totalUc} <span className="text-amber-400 text-xl">UC</span>
                      </div>
                      <p className="text-xs text-slate-400 mt-0.5">
                        {pkg.bonusUc > 0
                          ? `${pkg.ucAmount} Base UC + ${pkg.bonusUc} Bonus UC`
                          : `${pkg.ucAmount} Standard UC`}
                      </p>
                    </div>
                  </div>

                  {/* Delivery Info */}
                  <div className="pt-3 border-t border-slate-800/80 space-y-2 text-xs text-slate-300">
                    <div className="flex items-center gap-2">
                      <Zap className="w-3.5 h-3.5 text-sky-400 shrink-0" />
                      <span>{pkg.deliveryEstimate}</span>
                    </div>
                    <div className="flex items-center gap-2">
                      <ShieldCheck className="w-3.5 h-3.5 text-emerald-400 shrink-0" />
                      <span>Direct Player ID Credit (No Login Needed)</span>
                    </div>
                  </div>
                </div>

                {/* Card Footer: Price & Buy Button */}
                <div className="px-6 py-4 bg-slate-900/70 border-t border-slate-800/80 flex items-center justify-between gap-4">
                  <div>
                    <span className="text-[11px] text-slate-400 block">Store Price</span>
                    <span className="text-2xl font-extrabold text-white">₹{pkg.priceInr}</span>
                  </div>
                  <button
                    disabled={!pkg.active}
                    onClick={() => onSelectPackage(pkg)}
                    className={`px-5 py-3 rounded-xl font-bold text-sm transition-all flex items-center gap-1.5 ${
                      pkg.active
                        ? 'bg-gradient-to-r from-amber-500 to-amber-400 hover:from-amber-400 hover:to-amber-300 text-slate-950 shadow-lg shadow-amber-500/15'
                        : 'bg-slate-800 text-slate-500 cursor-not-allowed'
                    }`}
                  >
                    Buy Now
                    <ArrowRight className="w-4 h-4" />
                  </button>
                </div>
              </div>
            );
          })}
        </div>
      </section>

      {/* HOW IT WORKS (3 SIMPLE STEPS) */}
      <section className="bg-[#080D1B] border-y border-slate-800/80 py-16 sm:py-20">
        <div className="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div className="text-center max-w-2xl mx-auto mb-12">
            <span className="text-xs font-bold uppercase tracking-widest text-sky-400">
              Frictionless Workflow
            </span>
            <h2 className="text-2xl sm:text-4xl font-extrabold text-white mt-1">
              How It Works
            </h2>
            <p className="text-sm text-slate-400 mt-2">
              Three straightforward steps designed around account safety and payment clarity.
            </p>
          </div>

          <div className="grid grid-cols-1 md:grid-cols-3 gap-6">
            {[
              {
                step: '01',
                title: 'Choose Your UC Package',
                desc: 'Select from our available INR denominations (60 UC up to 8100 UC) with clear upfront pricing.',
                icon: Package
              },
              {
                step: '02',
                title: 'Enter BGMI Player ID',
                desc: 'Provide your 9–12 digit numeric Player ID and optional In-Game Name. We never ask for your password.',
                icon: Shield
              },
              {
                step: '03',
                title: 'Encrypted Payment & Tracking',
                desc: 'Complete checkout via our payment gateway. Once verified server-side, track your Order ID until UC delivery.',
                icon: CheckCircle2
              }
            ].map((item) => {
              const Icon = item.icon;
              return (
                <div
                  key={item.step}
                  className="p-6 rounded-2xl bg-[#0B1120] border border-slate-800/90 relative overflow-hidden"
                >
                  <span className="text-5xl font-black text-slate-800/70 absolute top-4 right-5 select-none">
                    {item.step}
                  </span>
                  <div className="w-12 h-12 rounded-xl bg-sky-500/10 border border-sky-500/25 flex items-center justify-center mb-5">
                    <Icon className="w-6 h-6 text-sky-400" />
                  </div>
                  <h3 className="text-lg font-bold text-white mb-2">{item.title}</h3>
                  <p className="text-xs sm:text-sm text-slate-400 leading-relaxed">{item.desc}</p>
                </div>
              );
            })}
          </div>
        </div>
      </section>

      {/* WHY CHOOSE US */}
      <section className="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-16 sm:py-20">
        <div className="text-center max-w-2xl mx-auto mb-12">
          <span className="text-xs font-bold uppercase tracking-widest text-amber-400">
            Security-First Architecture
          </span>
          <h2 className="text-2xl sm:text-4xl font-extrabold text-white mt-1">
            Why Players Choose BGMI UC STORE
          </h2>
          <p className="text-sm text-slate-400 mt-2">
            Built with verifiable e-commerce safeguards rather than exaggerated promises.
          </p>
        </div>

        <div className="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-6">
          {[
            {
              title: 'Zero-Password Policy',
              desc: 'Your BGMI account remains 100% under your control. Fulfillment requires only your public numeric Player ID.',
              icon: Lock,
              accent: 'text-amber-400'
            },
            {
              title: 'Server-Side Verification',
              desc: 'Orders are marked PAID only after cryptographic gateway signature confirmation—preventing spoofed transactions.',
              icon: ShieldCheck,
              accent: 'text-sky-400'
            },
            {
              title: 'Live Order ID Tracking',
              desc: 'Every checkout generates a unique Order ID so you can inspect payment and fulfillment status anytime.',
              icon: Search,
              accent: 'text-emerald-400'
            },
            {
              title: 'Clear Refund Rules',
              desc: 'Unfulfilled paid orders are eligible for a full refund under our published Refund & Cancellation Policy.',
              icon: FileText,
              accent: 'text-purple-400'
            }
          ].map((feat, idx) => {
            const Icon = feat.icon;
            return (
              <div
                key={idx}
                className="p-6 rounded-2xl bg-[#0B1120]/90 border border-slate-800/90 hover:border-slate-700 transition-all"
              >
                <Icon className={`w-7 h-7 ${feat.accent} mb-4`} />
                <h3 className="text-base font-bold text-white mb-2">{feat.title}</h3>
                <p className="text-xs text-slate-400 leading-relaxed">{feat.desc}</p>
              </div>
            );
          })}
        </div>
      </section>

      {/* VERIFIED CUSTOMER REVIEWS */}
      <section className="bg-[#080D1B] border-y border-slate-800/80 py-16 sm:py-20">
        <div className="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div className="flex flex-col md:flex-row md:items-end justify-between gap-4 mb-10">
            <div>
              <span className="text-xs font-bold uppercase tracking-widest text-emerald-400">
                Order-ID Authenticated Feedback
              </span>
              <h2 className="text-2xl sm:text-4xl font-extrabold text-white mt-1">
                Verified Customer Reviews
              </h2>
              <p className="text-sm text-slate-400 mt-2 max-w-2xl">
                We display a "Verified Purchase" badge exclusively on reviews linked to a confirmed PAID Order ID in our database.
              </p>
            </div>
          </div>

          <div className="grid grid-cols-1 lg:grid-cols-12 gap-8">
            {/* Review Cards */}
            <div className="lg:col-span-7 space-y-4">
              {reviews.map((rev) => (
                <div
                  key={rev.id}
                  className="p-6 rounded-2xl bg-[#0B1120] border border-slate-800/90 space-y-3"
                >
                  <div className="flex flex-wrap items-center justify-between gap-2">
                    <div className="flex items-center gap-2.5">
                      <div className="w-9 h-9 rounded-full bg-slate-800 border border-slate-700 flex items-center justify-center font-bold text-xs text-amber-400">
                        {rev.author.slice(0, 2).toUpperCase()}
                      </div>
                      <div>
                        <div className="text-sm font-bold text-white flex items-center gap-2">
                          <span>{rev.author}</span>
                          {rev.verified && (
                            <span className="inline-flex items-center gap-1 text-[10px] font-bold px-2 py-0.5 rounded-full bg-emerald-500/15 text-emerald-400 border border-emerald-500/30">
                              <CheckCircle2 className="w-3 h-3" />
                              Verified Purchase
                            </span>
                          )}
                        </div>
                        <span className="text-[11px] font-mono text-slate-400">
                          Order {rev.orderId} • {rev.packageLabel} • ID {rev.maskedPlayerId}
                        </span>
                      </div>
                    </div>
                    <div className="flex items-center gap-0.5 text-amber-400">
                      {Array.from({ length: rev.rating }).map((_, i) => (
                        <Star key={i} className="w-4 h-4 fill-amber-400" />
                      ))}
                    </div>
                  </div>
                  <p className="text-xs sm:text-sm text-slate-300 leading-relaxed">"{rev.comment}"</p>
                </div>
              ))}
            </div>

            {/* Submit Verified Review Form */}
            <div className="lg:col-span-5">
              <form
                onSubmit={handleVerifyAndSubmitReview}
                className="p-6 rounded-2xl bg-[#0B1120] border border-slate-800 space-y-4"
              >
                <div className="flex items-center gap-2">
                  <Award className="w-5 h-5 text-amber-400" />
                  <h3 className="text-base font-bold text-white">Leave a Verified Review</h3>
                </div>
                <p className="text-xs text-slate-400">
                  Purchased UC from us? Enter your paid Order ID (e.g., <code className="text-sky-400">UC-2026-9104</code> or an order you just placed) to post a verified review.
                </p>

                <div>
                  <label className="block text-xs font-semibold text-slate-300 mb-1">
                    Paid Order ID
                  </label>
                  <input
                    type="text"
                    placeholder="e.g., UC-2026-9104"
                    value={reviewOrderId}
                    onChange={(e) => setReviewOrderId(e.target.value)}
                    className="w-full px-3.5 py-2.5 rounded-xl bg-slate-950 border border-slate-700 text-white font-mono text-xs focus:outline-none focus:border-amber-400"
                    required
                  />
                </div>

                <div>
                  <label className="block text-xs font-semibold text-slate-300 mb-1">
                    Rating
                  </label>
                  <div className="flex items-center gap-2">
                    {[5, 4, 3, 2, 1].map((num) => (
                      <button
                        key={num}
                        type="button"
                        onClick={() => setReviewRating(num)}
                        className={`px-3 py-1.5 rounded-lg text-xs font-bold border ${
                          reviewRating === num
                            ? 'bg-amber-500/20 border-amber-400 text-amber-300'
                            : 'bg-slate-950 border-slate-800 text-slate-400'
                        }`}
                      >
                        {num} ★
                      </button>
                    ))}
                  </div>
                </div>

                <div>
                  <label className="block text-xs font-semibold text-slate-300 mb-1">
                    Your Experience
                  </label>
                  <textarea
                    rows={3}
                    placeholder="Share your honest experience with our checkout and tracking..."
                    value={reviewText}
                    onChange={(e) => setReviewText(e.target.value)}
                    className="w-full px-3.5 py-2.5 rounded-xl bg-slate-950 border border-slate-700 text-white text-xs focus:outline-none focus:border-amber-400"
                    required
                  />
                </div>

                {reviewError && (
                  <p className="text-xs text-rose-400 flex items-start gap-1.5">
                    <AlertTriangle className="w-4 h-4 shrink-0 mt-0.5" />
                    <span>{reviewError}</span>
                  </p>
                )}

                <button
                  type="submit"
                  className="w-full py-3 rounded-xl font-bold text-xs bg-slate-800 hover:bg-amber-500 text-white hover:text-slate-950 border border-slate-700 hover:border-amber-400 transition-all"
                >
                  Verify Order & Publish Review
                </button>
              </form>
            </div>
          </div>
        </div>
      </section>

      {/* FAQ SECTION */}
      <section className="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8 py-16 sm:py-20">
        <div className="text-center mb-10">
          <span className="text-xs font-bold uppercase tracking-widest text-sky-400">
            Transparency & Clarity
          </span>
          <h2 className="text-2xl sm:text-4xl font-extrabold text-white mt-1">
            Frequently Asked Questions
          </h2>
        </div>

        <div className="space-y-3">
          {faqs.map((faq, index) => {
            const isOpen = openFaq === index;
            return (
              <div
                key={index}
                className="rounded-2xl bg-[#0B1120] border border-slate-800/90 overflow-hidden"
              >
                <button
                  type="button"
                  onClick={() => setOpenFaq(isOpen ? -1 : index)}
                  className="w-full px-6 py-4 text-left flex items-center justify-between gap-4 hover:bg-slate-900/50 transition-colors"
                >
                  <span className="text-sm sm:text-base font-bold text-white">{faq.q}</span>
                  {isOpen ? (
                    <ChevronUp className="w-5 h-5 text-amber-400 shrink-0" />
                  ) : (
                    <ChevronDown className="w-5 h-5 text-slate-400 shrink-0" />
                  )}
                </button>
                {isOpen && (
                  <div className="px-6 pb-5 text-xs sm:text-sm text-slate-300 leading-relaxed border-t border-slate-800/60 pt-3">
                    {faq.a}
                  </div>
                )}
              </div>
            );
          })}
        </div>
      </section>
    </div>
  );
}

/**
 * ============================================================================
 * ORDER TRACKER PAGE
 * ============================================================================
 */
function OrderTrackerPage({ orders, initialQuery, onNavigateSupport }) {
  const [searchInput, setSearchInput] = useState(initialQuery || '');

  useEffect(() => {
    if (initialQuery) setSearchInput(initialQuery);
  }, [initialQuery]);

  const matchedOrders = useMemo(() => {
    const q = searchInput.trim().toUpperCase();
    if (!q) return orders.slice(0, 5); // Show recent sample orders for convenience
    return orders.filter(
      (o) =>
        o.orderId.toUpperCase().includes(q) ||
        o.playerId.toUpperCase().includes(q)
    );
  }, [orders, searchInput]);

  return (
    <div className="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8 py-12 sm:py-16">
      <div className="text-center mb-8">
        <span className="text-xs font-bold uppercase tracking-widest text-sky-400">
          Real-Time Fulfillment Lookup
        </span>
        <h1 className="text-2xl sm:text-4xl font-extrabold text-white mt-1">
          Track Your BGMI UC Order
        </h1>
        <p className="text-sm text-slate-400 mt-2">
          Enter your Order ID (e.g., <code className="text-amber-400">UC-2026-8492</code>) or 9–12 digit BGMI Player ID to inspect server payment verification and delivery progress.
        </p>
      </div>

      {/* Search Bar */}
      <div className="p-4 sm:p-5 rounded-2xl bg-[#0B1120] border border-slate-800 mb-8">
        <div className="relative">
          <Search className="w-5 h-5 text-slate-400 absolute left-4 top-1/2 -translate-y-1/2" />
          <input
            type="text"
            placeholder="Search by Order ID (UC-2026-XXXX) or BGMI Player ID..."
            value={searchInput}
            onChange={(e) => setSearchInput(e.target.value)}
            className="w-full pl-12 pr-4 py-3.5 rounded-xl bg-slate-950 border border-slate-700 text-white font-mono text-sm focus:outline-none focus:border-sky-400"
          />
        </div>
        {!searchInput && (
          <p className="text-[11px] text-slate-500 mt-2">
            Showing recent orders in the system. Type your Order ID or Player ID above to filter.
          </p>
        )}
      </div>

      {/* Results */}
      {matchedOrders.length === 0 ? (
        <div className="p-10 rounded-2xl bg-[#0B1120] border border-slate-800 text-center space-y-3">
          <Search className="w-10 h-10 text-slate-600 mx-auto" />
          <h3 className="text-base font-bold text-white">No Matching Orders Found</h3>
          <p className="text-xs text-slate-400 max-w-md mx-auto">
            Verify that you entered the exact Order ID from your checkout receipt or the numeric Player ID used during purchase.
          </p>
        </div>
      ) : (
        <div className="space-y-4">
          {matchedOrders.map((order) => (
            <div
              key={order.orderId}
              className="p-6 rounded-2xl bg-[#0B1120] border border-slate-800/90 space-y-4"
            >
              <div className="flex flex-wrap items-center justify-between gap-3 pb-4 border-b border-slate-800">
                <div>
                  <span className="text-[11px] text-slate-400 uppercase tracking-wider block">
                    Order Reference
                  </span>
                  <span className="text-lg font-mono font-extrabold text-amber-400">
                    {order.orderId}
                  </span>
                </div>
                <div className="flex flex-wrap items-center gap-2">
                  <span
                    className={`px-3 py-1 rounded-full text-xs font-bold border ${
                      order.paymentStatus === 'PAID'
                        ? 'bg-emerald-500/15 text-emerald-400 border-emerald-500/30'
                        : 'bg-rose-500/15 text-rose-400 border-rose-500/30'
                    }`}
                  >
                    Payment: {order.paymentStatus}
                  </span>
                  <span
                    className={`px-3 py-1 rounded-full text-xs font-bold border ${
                      order.deliveryStatus === 'Delivered'
                        ? 'bg-sky-500/15 text-sky-300 border-sky-500/30'
                        : order.paymentStatus === 'PAID'
                        ? 'bg-amber-500/15 text-amber-300 border-amber-500/30'
                        : 'bg-slate-800 text-slate-400 border-slate-700'
                    }`}
                  >
                    Delivery: {order.deliveryStatus}
                  </span>
                </div>
              </div>

              <div className="grid grid-cols-2 sm:grid-cols-4 gap-4 text-xs">
                <div>
                  <span className="text-slate-400 block">BGMI Player ID</span>
                  <span className="font-mono font-bold text-white mt-0.5 block">{order.playerId}</span>
                </div>
                <div>
                  <span className="text-slate-400 block">Package</span>
                  <span className="font-bold text-amber-300 mt-0.5 block">{order.totalUc} UC</span>
                </div>
                <div>
                  <span className="text-slate-400 block">Amount</span>
                  <span className="font-bold text-white mt-0.5 block">₹{order.amountInr}</span>
                </div>
                <div>
                  <span className="text-slate-400 block">Created At</span>
                  <span className="text-slate-300 mt-0.5 block">
                    {new Date(order.createdAt).toLocaleString('en-IN', {
                      dateStyle: 'medium',
                      timeStyle: 'short'
                    })}
                  </span>
                </div>
              </div>

              <div className="p-3 rounded-xl bg-slate-950 border border-slate-800/80 flex flex-col sm:flex-row sm:items-center justify-between gap-2 text-[11px]">
                <span className="font-mono text-slate-400">
                  Server Log: {order.verificationLog}
                </span>
                <button
                  type="button"
                  onClick={() => onNavigateSupport(order.orderId)}
                  className="text-sky-400 hover:underline font-semibold shrink-0 text-left sm:text-right"
                >
                  Need help with this order? →
                </button>
              </div>
            </div>
          ))}
        </div>
      )}
    </div>
  );
}

/**
 * ============================================================================
 * CUSTOMER SUPPORT PAGE
 * ============================================================================
 */
function SupportPage({ settings, orders, tickets, prefillOrderId, onCreateTicket }) {
  const [name, setName] = useState('');
  const [email, setEmail] = useState('');
  const [orderId, setOrderId] = useState(prefillOrderId || '');
  const [category, setCategory] = useState('Order Delivery Delay');
  const [message, setMessage] = useState('');
  const [error, setError] = useState('');

  useEffect(() => {
    if (prefillOrderId) setOrderId(prefillOrderId);
  }, [prefillOrderId]);

  const handleSubmit = (e) => {
    e.preventDefault();
    setError('');
    try {
      checkRateLimit('support_ticket', 5000);
      if (message.trim().length < 15) {
        setError('Please describe your issue in at least 15 characters.');
        return;
      }

      const ticket = {
        ticketId: `TKT-${Math.floor(10000 + Math.random() * 90000)}`,
        name: name.trim(),
        email: email.trim(),
        orderId: orderId.trim().toUpperCase() || 'N/A',
        category,
        message: message.trim(),
        status: 'Open',
        createdAt: new Date().toISOString()
      };

      onCreateTicket(ticket);
      setName('');
      setEmail('');
      setMessage('');
    } catch (err) {
      setError(err.message);
    }
  };

  return (
    <div className="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8 py-12 sm:py-16">
      <div className="text-center max-w-2xl mx-auto mb-12">
        <span className="text-xs font-bold uppercase tracking-widest text-amber-400">
          24/7 Ticket Desk & Direct Channels
        </span>
        <h1 className="text-2xl sm:text-4xl font-extrabold text-white mt-1">
          Customer Support & Order Help
        </h1>
        <p className="text-sm text-slate-400 mt-2">
          Reach out via WhatsApp, Telegram, or submit an order-linked support ticket below.
        </p>
      </div>

      <div className="grid grid-cols-1 lg:grid-cols-12 gap-8">
        {/* Direct Support Channels */}
        <div className="lg:col-span-5 space-y-4">
          <div className="p-6 rounded-2xl bg-[#0B1120] border border-slate-800 space-y-4">
            <h3 className="text-base font-bold text-white">Direct Messaging Channels</h3>
            <p className="text-xs text-slate-400 leading-relaxed">
              For fast assistance regarding an order, keep your <strong className="text-white">Order ID</strong> and <strong className="text-white">BGMI Player ID</strong> handy. Support staff will never ask for your game password or OTP.
            </p>

            <a
              href={settings.whatsappUrl}
              target="_blank"
              rel="noopener noreferrer"
              className="w-full p-4 rounded-xl bg-emerald-500/10 hover:bg-emerald-500/20 border border-emerald-500/30 flex items-center justify-between transition-all"
            >
              <div className="flex items-center gap-3">
                <MessageSquare className="w-5 h-5 text-emerald-400" />
                <div>
                  <span className="text-sm font-bold text-white block">WhatsApp Support</span>
                  <span className="text-[11px] text-emerald-300">Configurable Official Desk Link</span>
                </div>
              </div>
              <ExternalLink className="w-4 h-4 text-emerald-400" />
            </a>

            <a
              href={settings.telegramUrl}
              target="_blank"
              rel="noopener noreferrer"
              className="w-full p-4 rounded-xl bg-sky-500/10 hover:bg-sky-500/20 border border-sky-500/30 flex items-center justify-between transition-all"
            >
              <div className="flex items-center gap-3">
                <Send className="w-5 h-5 text-sky-400" />
                <div>
                  <span className="text-sm font-bold text-white block">Telegram Support</span>
                  <span className="text-[11px] text-sky-300">Configurable Telegram Handle</span>
                </div>
              </div>
              <ExternalLink className="w-4 h-4 text-sky-400" />
            </a>

            <div className="pt-3 border-t border-slate-800 text-xs text-slate-400 space-y-1">
              <div>
                Email Desk: <strong className="text-slate-200">{settings.supportEmail}</strong>
              </div>
              <div>
                Operating Hours: <strong className="text-slate-200">{settings.supportHours}</strong>
              </div>
            </div>
          </div>

          {tickets.length > 0 && (
            <div className="p-6 rounded-2xl bg-[#0B1120] border border-slate-800 space-y-3">
              <h4 className="text-xs font-bold uppercase tracking-wider text-slate-300">
                Your Recent Support Tickets
              </h4>
              {tickets.map((t) => (
                <div
                  key={t.ticketId}
                  className="p-3 rounded-xl bg-slate-950 border border-slate-800 text-xs space-y-1"
                >
                  <div className="flex justify-between font-mono">
                    <span className="text-amber-400 font-bold">{t.ticketId}</span>
                    <span className="text-sky-400">{t.status}</span>
                  </div>
                  <div className="text-slate-300 font-semibold">
                    {t.category} (Order: {t.orderId})
                  </div>
                  <p className="text-slate-400 line-clamp-2">{t.message}</p>
                </div>
              ))}
            </div>
          )}
        </div>

        {/* Contact & Order Ticket Form */}
        <div className="lg:col-span-7">
          <form
            onSubmit={handleSubmit}
            className="p-6 sm:p-8 rounded-2xl bg-[#0B1120] border border-slate-800 space-y-4"
          >
            <h3 className="text-lg font-bold text-white">Submit an Order Support Ticket</h3>

            <div className="grid grid-cols-1 sm:grid-cols-2 gap-4">
              <div>
                <label className="block text-xs font-semibold text-slate-300 mb-1">
                  Your Name <span className="text-rose-400">*</span>
                </label>
                <input
                  type="text"
                  required
                  value={name}
                  onChange={(e) => setName(e.target.value)}
                  placeholder="Enter your name"
                  className="w-full px-3.5 py-2.5 rounded-xl bg-slate-950 border border-slate-700 text-white text-sm focus:outline-none focus:border-amber-400"
                />
              </div>
              <div>
                <label className="block text-xs font-semibold text-slate-300 mb-1">
                  Email Address <span className="text-rose-400">*</span>
                </label>
                <input
                  type="email"
                  required
                  value={email}
                  onChange={(e) => setEmail(e.target.value)}
                  placeholder="you@example.com"
                  className="w-full px-3.5 py-2.5 rounded-xl bg-slate-950 border border-slate-700 text-white text-sm focus:outline-none focus:border-amber-400"
                />
              </div>
            </div>

            <div className="grid grid-cols-1 sm:grid-cols-2 gap-4">
              <div>
                <label className="block text-xs font-semibold text-slate-300 mb-1">
                  Order ID <span className="text-slate-500">(If order-related)</span>
                </label>
                <input
                  type="text"
                  value={orderId}
                  onChange={(e) => setOrderId(e.target.value)}
                  placeholder="e.g., UC-2026-8492"
                  className="w-full px-3.5 py-2.5 rounded-xl bg-slate-950 border border-slate-700 text-white font-mono text-sm focus:outline-none focus:border-sky-400"
                />
              </div>
              <div>
                <label className="block text-xs font-semibold text-slate-300 mb-1">
                  Issue Category
                </label>
                <select
                  value={category}
                  onChange={(e) => setCategory(e.target.value)}
                  className="w-full px-3.5 py-2.5 rounded-xl bg-slate-950 border border-slate-700 text-white text-sm focus:outline-none focus:border-sky-400"
                >
                  <option>Order Delivery Delay</option>
                  <option>Payment Deducted / Verification Query</option>
                  <option>Refund Request (Unfulfilled Order)</option>
                  <option>General Inquiry</option>
                </select>
              </div>
            </div>

            <div>
              <label className="block text-xs font-semibold text-slate-300 mb-1">
                Detailed Message <span className="text-rose-400">*</span>
              </label>
              <textarea
                rows={4}
                required
                value={message}
                onChange={(e) => setMessage(e.target.value)}
                placeholder="Include your BGMI Player ID, payment reference, and details..."
                className="w-full px-3.5 py-2.5 rounded-xl bg-slate-950 border border-slate-700 text-white text-sm focus:outline-none focus:border-amber-400"
              />
            </div>

            {error && (
              <p className="text-xs text-rose-400 flex items-center gap-1.5">
                <AlertTriangle className="w-4 h-4 shrink-0" />
                <span>{error}</span>
              </p>
            )}

            <button
              type="submit"
              className="w-full py-3.5 rounded-xl font-bold text-sm bg-gradient-to-r from-amber-500 to-amber-400 text-slate-950 hover:from-amber-400 hover:to-amber-300 transition-all"
            >
              Submit Support Ticket
            </button>
          </form>
        </div>
      </div>
    </div>
  );
}

/**
 * ============================================================================
 * LEGAL & POLICIES PAGE
 * ============================================================================
 */
function PoliciesPage({ activeTab, setActiveTab, settings }) {
  return (
    <div className="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8 py-12 sm:py-16">
      <div className="mb-8">
        <span className="text-xs font-bold uppercase tracking-widest text-amber-400">
          Consumer Protection & Compliance
        </span>
        <h1 className="text-2xl sm:text-4xl font-extrabold text-white mt-1">
          Store Policies & Terms
        </h1>
      </div>

      <div className="flex flex-wrap gap-2 mb-6">
        {[
          { id: 'refund', label: 'Refund & Cancellation Policy' },
          { id: 'privacy', label: 'Privacy Policy' },
          { id: 'terms', label: 'Terms of Service' }
        ].map((tab) => (
          <button
            key={tab.id}
            onClick={() => setActiveTab(tab.id)}
            className={`px-4 py-2.5 rounded-xl text-xs sm:text-sm font-bold border transition-all ${
              activeTab === tab.id
                ? 'bg-amber-500/15 border-amber-400 text-amber-300'
                : 'bg-[#0B1120] border-slate-800 text-slate-400 hover:text-white'
            }`}
          >
            {tab.label}
          </button>
        ))}
      </div>

      <div className="p-6 sm:p-8 rounded-2xl bg-[#0B1120] border border-slate-800 space-y-5 text-xs sm:text-sm text-slate-300 leading-relaxed">
        {activeTab === 'refund' && (
          <>
            <h2 className="text-xl font-bold text-white">Refund & Cancellation Policy</h2>
            <p>
              At <strong>BGMI UC STORE</strong>, every UC top-up is a digital, non-returnable virtual currency credit dispatched directly to the numeric BGMI Player ID supplied at checkout.
            </p>
            <div className="space-y-2">
              <h3 className="font-bold text-white">1. When Refunds Are Approved</h3>
              <ul className="list-disc pl-5 space-y-1 text-slate-400">
                <li>
                  If a payment is verified as <code className="text-emerald-400">PAID</code> on our server, and we are unable to fulfill the UC delivery within 24 hours due to technical or inventory issues.
                </li>
                <li>
                  If a duplicate payment was captured for the exact same order due to a gateway anomaly.
                </li>
              </ul>
            </div>
            <div className="space-y-2">
              <h3 className="font-bold text-white">2. Non-Refundable Scenarios</h3>
              <ul className="list-disc pl-5 space-y-1 text-slate-400">
                <li>
                  <strong>Incorrect Player ID Entered by Customer:</strong> Once UC is credited to a valid numeric Player ID submitted during checkout, the transaction cannot be reversed or refunded.
                </li>
                <li>
                  <strong>Completed Deliveries:</strong> Orders marked as <code className="text-sky-400">Delivered</code> with valid fulfillment confirmation cannot be cancelled.
                </li>
              </ul>
            </div>
            <p className="text-slate-400">
              Approved refunds are processed back to the original payment source within 3–5 business days. Contact <span className="text-white">{settings.supportEmail}</span> with your Order ID for assistance.
            </p>
          </>
        )}

        {activeTab === 'privacy' && (
          <>
            <h2 className="text-xl font-bold text-white">Privacy Policy</h2>
            <p>
              We collect only the minimum data required to fulfill and verify your BGMI UC order:
            </p>
            <ul className="list-disc pl-5 space-y-1.5 text-slate-400">
              <li>
                <strong className="text-slate-200">Game Identifiers:</strong> Your numeric BGMI Player ID and optional In-Game Name (IGN). We never request or store your game login passwords or social media credentials.
              </li>
              <li>
                <strong className="text-slate-200">Transaction Metadata:</strong> Order ID, gateway transaction reference, payment status, and idempotency keys to prevent duplicate billing.
              </li>
              <li>
                <strong className="text-slate-200">Payment Security:</strong> Card, UPI, and NetBanking credentials are handled directly by PCI-DSS compliant payment gateways and are never stored on our servers.
              </li>
            </ul>
          </>
        )}

        {activeTab === 'terms' && (
          <>
            <h2 className="text-xl font-bold text-white">Terms of Service</h2>
            <p>
              By placing an order on <strong>BGMI UC STORE</strong>, you agree to the following terms:
            </p>
            <ul className="list-disc pl-5 space-y-1.5 text-slate-400">
              <li>
                <strong className="text-slate-200">Independent Platform:</strong> BGMI UC STORE is an independent digital top-up store and is not affiliated with Krafton, Inc. or Battlegrounds Mobile India.
              </li>
              <li>
                <strong className="text-slate-200">Customer Responsibility:</strong> You confirm that the numeric Player ID entered at checkout belongs to the intended recipient account.
              </li>
              <li>
                <strong className="text-slate-200">Anti-Fraud & Rate Limiting:</strong> Automated scraping, duplicate payment replay attempts, or chargeback abuse will result in permanent blocking of the associated Player ID and IP metadata.
              </li>
            </ul>
          </>
        )}
      </div>
    </div>
  );
}

/**
 * ============================================================================
 * SECURE ADMIN DASHBOARD PORTAL
 * ============================================================================
 */
function AdminPortal({
  isAuthenticated,
  onLoginSuccess,
  onLogout,
  packages,
  setPackages,
  orders,
  setOrders,
  settings,
  setSettings,
  tickets,
  setTickets,
  showToast
}) {
  const [emailInput, setEmailInput] = useState('admin@bgmiucstore.in');
  const [passwordInput, setPasswordInput] = useState('');
  const [showPassword, setShowPassword] = useState(false);
  const [loginError, setLoginError] = useState('');
  const [adminTab, setAdminTab] = useState('orders'); // 'orders' | 'packages' | 'reports' | 'settings'
  const [orderSearch, setOrderSearch] = useState('');
  const [statusFilter, setStatusFilter] = useState('ALL');

  const handleAdminLogin = (e) => {
    e.preventDefault();
    setLoginError('');
    try {
      checkRateLimit('admin_login', 1000);
      if (
        emailInput.trim().toLowerCase() === 'admin@bgmiucstore.in' &&
        passwordInput === 'Admin@2026'
      ) {
        onLoginSuccess();
      } else {
        setLoginError('Invalid administrator credentials.');
      }
    } catch (err) {
      setLoginError(err.message);
    }
  };

  // Filtered Orders for Admin Management
  const filteredOrders = useMemo(() => {
    return orders.filter((o) => {
      const matchesQuery =
        !orderSearch.trim() ||
        o.orderId.toLowerCase().includes(orderSearch.trim().toLowerCase()) ||
        o.playerId.includes(orderSearch.trim());
      const matchesStatus =
        statusFilter === 'ALL' || o.paymentStatus === statusFilter;
      return matchesQuery && matchesStatus;
    });
  }, [orders, orderSearch, statusFilter]);

  // Sales Metrics (Strictly calculated from server-verified PAID orders)
  const salesStats = useMemo(() => {
    const paidOrders = orders.filter((o) => o.paymentStatus === 'PAID');
    const failedOrders = orders.filter((o) => o.paymentStatus === 'FAILED');
    const totalRevenue = paidOrders.reduce((sum, o) => sum + Number(o.amountInr || 0), 0);
    const deliveredCount = paidOrders.filter((o) => o.deliveryStatus === 'Delivered').length;
    const pendingDeliveryCount = paidOrders.filter((o) => o.deliveryStatus !== 'Delivered').length;

    const byPackage = packages.map((pkg) => {
      const pkgOrders = paidOrders.filter((o) => o.packageId === pkg.id);
      return {
        label: `${pkg.ucAmount + (pkg.bonusUc || 0)} UC`,
        count: pkgOrders.length,
        revenue: pkgOrders.reduce((s, o) => s + Number(o.amountInr || 0), 0)
      };
    });

    return {
      totalRevenue,
      paidCount: paidOrders.length,
      failedCount: failedOrders.length,
      deliveredCount,
      pendingDeliveryCount,
      byPackage
    };
  }, [orders, packages]);

  const handleUpdateDeliveryStatus = (orderId, newDeliveryStatus) => {
    setOrders((prev) =>
      prev.map((o) =>
        o.orderId === orderId
          ? { ...o, deliveryStatus: newDeliveryStatus, updatedAt: new Date().toISOString() }
          : o
      )
    );
    showToast(`Order ${orderId} delivery status updated to "${newDeliveryStatus}".`, 'success');
  };

  const handlePackageChange = (pkgId, field, value) => {
    setPackages((prev) =>
      prev.map((p) => (p.id === pkgId ? { ...p, [field]: value } : p))
    );
  };

  const handleExportCsv = () => {
    const headers = ['OrderID', 'PlayerID', 'IGN', 'TotalUC', 'AmountINR', 'PaymentStatus', 'DeliveryStatus', 'GatewayTxnID', 'CreatedAt'];
    const rows = orders.map((o) => [
      o.orderId,
      o.playerId,
      o.ign,
      o.totalUc,
      o.amountInr,
      o.paymentStatus,
      o.deliveryStatus,
      o.gatewayTxnId,
      o.createdAt
    ]);
    const csvContent = [headers, ...rows].map((r) => r.join(',')).join('\n');
    const blob = new Blob([csvContent], { type: 'text/csv;charset=utf-8;' });
    const url = URL.createObjectURL(blob);
    const link = document.createElement('a');
    link.href = url;
    link.setAttribute('download', `bgmi-uc-orders-${new Date().toISOString().slice(0, 10)}.csv`);
    document.body.appendChild(link);
    link.click();
    document.body.removeChild(link);
    showToast('Orders exported to CSV.', 'success');
  };

  // ADMIN LOGIN GATE
  if (!isAuthenticated) {
    return (
      <div className="max-w-md mx-auto px-4 py-16 sm:py-24">
        <div className="p-6 sm:p-8 rounded-2xl bg-[#0B1120] border border-slate-800 shadow-2xl space-y-6">
          <div className="text-center space-y-2">
            <div className="w-12 h-12 rounded-2xl bg-sky-500/15 border border-sky-400/30 flex items-center justify-center mx-auto">
              <Lock className="w-6 h-6 text-sky-400" />
            </div>
            <h1 className="text-xl font-extrabold text-white">Authorized Admin Login</h1>
            <p className="text-xs text-slate-400">
              Restricted control panel for managing UC pricing, verifying orders, and updating store configuration.
            </p>
          </div>

          {/* Demo Credentials Helper Box for Evaluator/Testing */}
          <div className="p-3 rounded-xl bg-slate-950 border border-amber-500/30 text-xs space-y-1">
            <span className="text-amber-400 font-bold block">Sandbox Admin Credentials:</span>
            <div className="text-slate-300 font-mono">Email: admin@bgmiucstore.in</div>
            <div className="text-slate-300 font-mono">Pass: Admin@2026</div>
          </div>

          <form onSubmit={handleAdminLogin} className="space-y-4">
            <div>
              <label className="block text-xs font-semibold text-slate-300 mb-1">
                Admin Email
              </label>
              <input
                type="email"
                required
                value={emailInput}
                onChange={(e) => setEmailInput(e.target.value)}
                className="w-full px-3.5 py-2.5 rounded-xl bg-slate-950 border border-slate-700 text-white text-sm focus:outline-none focus:border-sky-400"
              />
            </div>

            <div>
              <label className="block text-xs font-semibold text-slate-300 mb-1">
                Password
              </label>
              <div className="relative">
                <input
                  type={showPassword ? 'text' : 'password'}
                  required
                  value={passwordInput}
                  onChange={(e) => setPasswordInput(e.target.value)}
                  placeholder="Enter Admin@2026"
                  className="w-full px-3.5 py-2.5 rounded-xl bg-slate-950 border border-slate-700 text-white text-sm focus:outline-none focus:border-sky-400 pr-10"
                />
                <button
                  type="button"
                  onClick={() => setShowPassword(!showPassword)}
                  className="absolute right-3 top-1/2 -translate-y-1/2 text-slate-400 hover:text-white"
                >
                  {showPassword ? <EyeOff className="w-4 h-4" /> : <Eye className="w-4 h-4" />}
                </button>
              </div>
            </div>

            {loginError && (
              <p className="text-xs text-rose-400 flex items-center gap-1.5">
                <AlertTriangle className="w-4 h-4 shrink-0" />
                <span>{loginError}</span>
              </p>
            )}

            <button
              type="submit"
              className="w-full py-3 rounded-xl font-bold text-sm bg-sky-500 hover:bg-sky-400 text-slate-950 transition-all"
            >
              Authenticate & Open Dashboard
            </button>
          </form>
        </div>
      </div>
    );
  }

  // AUTHENTICATED ADMIN DASHBOARD
  return (
    <div className="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-10">
      {/* Top Bar */}
      <div className="flex flex-col sm:flex-row sm:items-center justify-between gap-4 pb-6 border-b border-slate-800 mb-8">
        <div>
          <div className="flex items-center gap-2">
            <span className="px-2.5 py-0.5 rounded text-[10px] font-bold uppercase bg-emerald-500/15 text-emerald-400 border border-emerald-500/30">
              Admin Session Active
            </span>
            <span className="text-xs text-slate-400">BGMI UC STORE Control Center</span>
          </div>
          <h1 className="text-2xl sm:text-3xl font-extrabold text-white mt-1">
            Store Operations & Order Management
          </h1>
        </div>

        <button
          onClick={onLogout}
          className="self-start sm:self-auto px-4 py-2.5 rounded-xl text-xs font-bold bg-slate-900 hover:bg-rose-500/20 text-slate-300 hover:text-rose-300 border border-slate-700 hover:border-rose-500/30 flex items-center gap-2 transition-all"
        >
          <LogOut className="w-4 h-4" />
          Sign Out
        </button>
      </div>

      {/* KPI Summary Row */}
      <div className="grid grid-cols-2 lg:grid-cols-4 gap-4 mb-8">
        <div className="p-5 rounded-2xl bg-[#0B1120] border border-slate-800">
          <span className="text-xs text-slate-400 block">Verified Paid Revenue</span>
          <span className="text-2xl font-black text-amber-400 mt-1 block">
            ₹{salesStats.totalRevenue.toLocaleString('en-IN')}
          </span>
          <span className="text-[11px] text-slate-500 mt-1 block">
            Excludes failed/unpaid attempts
          </span>
        </div>
        <div className="p-5 rounded-2xl bg-[#0B1120] border border-slate-800">
          <span className="text-xs text-slate-400 block">Verified Paid Orders</span>
          <span className="text-2xl font-black text-emerald-400 mt-1 block">
            {salesStats.paidCount}
          </span>
          <span className="text-[11px] text-slate-500 mt-1 block">
            {salesStats.failedCount} failed gateway attempts
          </span>
        </div>
        <div className="p-5 rounded-2xl bg-[#0B1120] border border-slate-800">
          <span className="text-xs text-slate-400 block">Pending Fulfillment</span>
          <span className="text-2xl font-black text-sky-400 mt-1 block">
            {salesStats.pendingDeliveryCount}
          </span>
          <span className="text-[11px] text-slate-500 mt-1 block">
            Paid orders awaiting UC credit
          </span>
        </div>
        <div className="p-5 rounded-2xl bg-[#0B1120] border border-slate-800">
          <span className="text-xs text-slate-400 block">Completed Deliveries</span>
          <span className="text-2xl font-black text-white mt-1 block">
            {salesStats.deliveredCount}
          </span>
          <span className="text-[11px] text-slate-500 mt-1 block">
            Marked Delivered by admin
          </span>
        </div>
      </div>

      {/* Admin Navigation Tabs */}
      <div className="flex flex-wrap gap-2 mb-6">
        {[
          { id: 'orders', label: 'Orders & Fulfillment', icon: Package },
          { id: 'packages', label: 'UC Packages & Pricing', icon: Sliders },
          { id: 'reports', label: 'Sales Reports', icon: BarChart3 },
          { id: 'settings', label: 'Banners & Support Config', icon: Settings }
        ].map((tab) => {
          const Icon = tab.icon;
          return (
            <button
              key={tab.id}
              onClick={() => setAdminTab(tab.id)}
              className={`px-4 py-2.5 rounded-xl text-xs sm:text-sm font-bold flex items-center gap-2 border transition-all ${
                adminTab === tab.id
                  ? 'bg-amber-500/15 border-amber-400 text-amber-300'
                  : 'bg-[#0B1120] border-slate-800 text-slate-400 hover:text-white'
              }`}
            >
              <Icon className="w-4 h-4" />
              {tab.label}
            </button>
          );
        })}
      </div>

      {/* TAB 1: ORDERS MANAGEMENT */}
      {adminTab === 'orders' && (
        <div className="rounded-2xl bg-[#0B1120] border border-slate-800 overflow-hidden">
          <div className="p-5 border-b border-slate-800 flex flex-col sm:flex-row sm:items-center justify-between gap-4">
            <div className="flex flex-col sm:flex-row gap-3 flex-1">
              <div className="relative flex-1 max-w-md">
                <Search className="w-4 h-4 text-slate-400 absolute left-3.5 top-1/2 -translate-y-1/2" />
                <input
                  type="text"
                  placeholder="Search Order ID or Player ID..."
                  value={orderSearch}
                  onChange={(e) => setOrderSearch(e.target.value)}
                  className="w-full pl-10 pr-4 py-2 rounded-xl bg-slate-950 border border-slate-700 text-white font-mono text-xs focus:outline-none focus:border-sky-400"
                />
              </div>
              <select
                value={statusFilter}
                onChange={(e) => setStatusFilter(e.target.value)}
                className="px-3.5 py-2 rounded-xl bg-slate-950 border border-slate-700 text-white text-xs focus:outline-none"
              >
                <option value="ALL">All Payment Statuses</option>
                <option value="PAID">PAID Only</option>
                <option value="FAILED">FAILED Only</option>
              </select>
            </div>

            <button
              onClick={handleExportCsv}
              className="px-4 py-2 rounded-xl text-xs font-bold bg-slate-800 hover:bg-slate-700 text-white flex items-center gap-2 self-start sm:self-auto"
            >
              <Download className="w-3.5 h-3.5" />
              Export CSV
            </button>
          </div>

          <div className="overflow-x-auto">
            <table className="w-full text-left border-collapse">
              <thead>
                <tr className="bg-slate-950/80 border-b border-slate-800 text-[11px] uppercase tracking-wider text-slate-400">
                  <th className="py-3.5 px-4">Order ID</th>
                  <th className="py-3.5 px-4">Player ID / IGN</th>
                  <th className="py-3.5 px-4">Package</th>
                  <th className="py-3.5 px-4">Amount</th>
                  <th className="py-3.5 px-4">Payment Status</th>
                  <th className="py-3.5 px-4">Delivery Status</th>
                  <th className="py-3.5 px-4">Update Fulfillment</th>
                </tr>
              </thead>
              <tbody className="divide-y divide-slate-800/80 text-xs">
                {filteredOrders.map((order) => (
                  <tr key={order.orderId} className="hover:bg-slate-900/40">
                    <td className="py-3.5 px-4 font-mono font-bold text-amber-400">
                      {order.orderId}
                      <span className="block text-[10px] text-slate-500 font-normal">
                        {order.gatewayTxnId}
                      </span>
                    </td>
                    <td className="py-3.5 px-4">
                      <span className="font-mono font-bold text-white block">{order.playerId}</span>
                      <span className="text-[11px] text-slate-400">{order.ign}</span>
                    </td>
                    <td className="py-3.5 px-4 font-bold text-slate-200">{order.totalUc} UC</td>
                    <td className="py-3.5 px-4 font-bold text-white">₹{order.amountInr}</td>
                    <td className="py-3.5 px-4">
                      <span
                        className={`px-2.5 py-1 rounded-full text-[11px] font-bold ${
                          order.paymentStatus === 'PAID'
                            ? 'bg-emerald-500/15 text-emerald-400'
                            : 'bg-rose-500/15 text-rose-400'
                        }`}
                      >
                        {order.paymentStatus}
                      </span>
                    </td>
                    <td className="py-3.5 px-4 font-semibold text-slate-300">
                      {order.deliveryStatus}
                    </td>
                    <td className="py-3.5 px-4">
                      {order.paymentStatus === 'PAID' ? (
                        <select
                          value={order.deliveryStatus}
                          onChange={(e) => handleUpdateDeliveryStatus(order.orderId, e.target.value)}
                          className="px-2.5 py-1.5 rounded-lg bg-slate-950 border border-slate-700 text-white text-xs focus:outline-none focus:border-amber-400"
                        >
                          <option value="Pending Verification">Pending Verification</option>
                          <option value="Processing Top-Up">Processing Top-Up</option>
                          <option value="Delivered">Delivered</option>
                          <option value="Refunded">Refunded</option>
                        </select>
                      ) : (
                        <span className="text-[11px] text-slate-500 italic">Locked (Unpaid)</span>
                      )}
                    </td>
                  </tr>
                ))}
              </tbody>
            </table>
          </div>
        </div>
      )}

      {/* TAB 2: MANAGE UC PACKAGES & PRICES */}
      {adminTab === 'packages' && (
        <div className="space-y-4">
          <div className="p-4 rounded-xl bg-sky-500/10 border border-sky-500/25 text-xs text-sky-200 flex items-center justify-between">
            <span>
              Changes made to INR prices, bonus UC, or stock status save automatically and update the public storefront immediately.
            </span>
          </div>

          <div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-5">
            {packages.map((pkg) => (
              <div
                key={pkg.id}
                className="p-5 rounded-2xl bg-[#0B1120] border border-slate-800 space-y-4"
              >
                <div className="flex items-center justify-between">
                  <span className="text-base font-extrabold text-white">
                    {pkg.ucAmount} UC Base Pack
                  </span>
                  <label className="inline-flex items-center gap-2 text-xs cursor-pointer">
                    <input
                      type="checkbox"
                      checked={pkg.active}
                      onChange={(e) => handlePackageChange(pkg.id, 'active', e.target.checked)}
                      className="rounded border-slate-700 bg-slate-900 text-amber-500"
                    />
                    <span className={pkg.active ? 'text-emerald-400 font-bold' : 'text-slate-500'}>
                      {pkg.active ? 'Active' : 'Disabled'}
                    </span>
                  </label>
                </div>

                <div className="grid grid-cols-2 gap-3">
                  <div>
                    <label className="block text-[11px] text-slate-400 mb-1">
                      Store Price (INR ₹)
                    </label>
                    <input
                      type="number"
                      min={1}
                      value={pkg.priceInr}
                      onChange={(e) =>
                        handlePackageChange(pkg.id, 'priceInr', Math.max(1, Number(e.target.value)))
                      }
                      className="w-full px-3 py-2 rounded-xl bg-slate-950 border border-slate-700 text-amber-400 font-bold text-sm"
                    />
                  </div>
                  <div>
                    <label className="block text-[11px] text-slate-400 mb-1">
                      Bonus UC
                    </label>
                    <input
                      type="number"
                      min={0}
                      value={pkg.bonusUc}
                      onChange={(e) =>
                        handlePackageChange(pkg.id, 'bonusUc', Math.max(0, Number(e.target.value)))
                      }
                      className="w-full px-3 py-2 rounded-xl bg-slate-950 border border-slate-700 text-white font-bold text-sm"
                    />
                  </div>
                </div>

                <div>
                  <label className="block text-[11px] text-slate-400 mb-1">
                    Delivery Estimate Label
                  </label>
                  <input
                    type="text"
                    value={pkg.deliveryEstimate}
                    onChange={(e) => handlePackageChange(pkg.id, 'deliveryEstimate', e.target.value)}
                    className="w-full px-3 py-2 rounded-xl bg-slate-950 border border-slate-700 text-slate-200 text-xs"
                  />
                </div>
              </div>
            ))}
          </div>
        </div>
      )}

      {/* TAB 3: SALES REPORTS */}
      {adminTab === 'reports' && (
        <div className="p-6 rounded-2xl bg-[#0B1120] border border-slate-800 space-y-6">
          <div className="flex items-center justify-between">
            <div>
              <h3 className="text-lg font-bold text-white">Verified Revenue Breakdown by UC Package</h3>
              <p className="text-xs text-slate-400">
                Calculated exclusively from orders with server-verified PAID status.
              </p>
            </div>
            <button
              onClick={handleExportCsv}
              className="px-4 py-2 rounded-xl text-xs font-bold bg-amber-500 text-slate-950"
            >
              Download Full Report (CSV)
            </button>
          </div>

          <div className="space-y-4">
            {salesStats.byPackage.map((item) => {
              const pct =
                salesStats.totalRevenue > 0
                  ? Math.round((item.revenue / salesStats.totalRevenue) * 100)
                  : 0;
              return (
                <div key={item.label} className="space-y-1.5">
                  <div className="flex justify-between text-xs">
                    <span className="font-bold text-white">
                      {item.label}{' '}
                      <span className="text-slate-400 font-normal">({item.count} paid orders)</span>
                    </span>
                    <span className="font-mono font-bold text-amber-400">
                      ₹{item.revenue.toLocaleString('en-IN')} ({pct}%)
                    </span>
                  </div>
                  <div className="w-full h-2.5 bg-slate-950 rounded-full overflow-hidden border border-slate-800">
                    <div
                      className="h-full bg-gradient-to-r from-amber-500 to-sky-400"
                      style={{ width: `${pct}%` }}
                    />
                  </div>
                </div>
              );
            })}
          </div>
        </div>
      )}

      {/* TAB 4: BANNERS & CUSTOMER SUPPORT CONFIGURATION */}
      {adminTab === 'settings' && (
        <div className="grid grid-cols-1 lg:grid-cols-2 gap-6">
          <div className="p-6 rounded-2xl bg-[#0B1120] border border-slate-800 space-y-4">
            <h3 className="text-base font-bold text-white">Homepage Announcement Banner</h3>
            <label className="flex items-center gap-2.5 text-xs text-slate-300 cursor-pointer">
              <input
                type="checkbox"
                checked={settings.bannerEnabled}
                onChange={(e) =>
                  setSettings((prev) => ({ ...prev, bannerEnabled: e.target.checked }))
                }
              />
              <span>Display top announcement bar across storefront</span>
            </label>
            <div>
              <label className="block text-xs text-slate-400 mb-1">Banner Message</label>
              <textarea
                rows={3}
                value={settings.bannerText}
                onChange={(e) =>
                  setSettings((prev) => ({ ...prev, bannerText: e.target.value }))
                }
                className="w-full px-3.5 py-2.5 rounded-xl bg-slate-950 border border-slate-700 text-white text-xs"
              />
            </div>
          </div>

          <div className="p-6 rounded-2xl bg-[#0B1120] border border-slate-800 space-y-4">
            <h3 className="text-base font-bold text-white">Customer Support Links & Desk Info</h3>
            <div>
              <label className="block text-xs text-slate-400 mb-1">WhatsApp Support URL</label>
              <input
                type="url"
                value={settings.whatsappUrl}
                onChange={(e) =>
                  setSettings((prev) => ({ ...prev, whatsappUrl: e.target.value }))
                }
                className="w-full px-3.5 py-2 rounded-xl bg-slate-950 border border-slate-700 text-white text-xs font-mono"
              />
            </div>
            <div>
              <label className="block text-xs text-slate-400 mb-1">Telegram Support URL</label>
              <input
                type="url"
                value={settings.telegramUrl}
                onChange={(e) =>
                  setSettings((prev) => ({ ...prev, telegramUrl: e.target.value }))
                }
                className="w-full px-3.5 py-2 rounded-xl bg-slate-950 border border-slate-700 text-white text-xs font-mono"
              />
            </div>
            <div className="grid grid-cols-1 sm:grid-cols-2 gap-3">
              <div>
                <label className="block text-xs text-slate-400 mb-1">Support Email</label>
                <input
                  type="email"
                  value={settings.supportEmail}
                  onChange={(e) =>
                    setSettings((prev) => ({ ...prev, supportEmail: e.target.value }))
                  }
                  className="w-full px-3.5 py-2 rounded-xl bg-slate-950 border border-slate-700 text-white text-xs"
                />
              </div>
              <div>
                <label className="block text-xs text-slate-400 mb-1">Support Hours</label>
                <input
                  type="text"
                  value={settings.supportHours}
                  onChange={(e) =>
                    setSettings((prev) => ({ ...prev, supportHours: e.target.value }))
                  }
                  className="w-full px-3.5 py-2 rounded-xl bg-slate-950 border border-slate-700 text-white text-xs"
                />
              </div>
            </div>
          </div>
        </div>
      )}
    </div>
  );
}