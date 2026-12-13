/* ============================================================
   MB PARFUMS — Logique de l'application
   ------------------------------------------------------------
   Sommaire :
   01. Configuration (numéro, code propriétaire, coupons)
   02. Données par défaut
   03. État + stockage local
   04. Traductions (ar / fr)
   05. Utilitaires
   06. Thème (clair / sombre)
   07. Langue + direction (RTL / LTR)
   08. Produits
   09. Panier + animation "fly to cart"
   10. Commande WhatsApp
   11. Espace propriétaire
   12. Assistant (chatbot)
   13. Cookies
   14. Interface (modales, accordéon, reveal…)
   15. Initialisation
   ============================================================ */

"use strict";

/* ============================================================
   01. CONFIGURATION — modifiez ces valeurs pour votre boutique
   ============================================================ */
const CONFIG = {
  /* Numéro WhatsApp au format international, sans "+" ni espaces */
  whatsappNumber: "212656894428",

  /* Code d'accès à l'espace propriétaire (à changer !) */
  ownerCode: "MB2026",

  /* Devise affichée selon la langue */
  currency: { ar: "د.م.", fr: "MAD" },

  /* Codes promo : type "percent" (%) ou "fixed" (montant en MAD) */
  coupons: {
    MB10:   { type: "percent", value: 10 },
    MB20:   { type: "percent", value: 20 },
    MB2026: { type: "percent", value: 15 }
  },

  /* Clés de stockage local */
  storage: {
    products: "mb_products_v1",
    cart:     "mb_cart_v1",
    lang:     "mb_lang",
    theme:    "mb_theme",
    consent:  "mb_consent_v1",
    owner:    "mb_owner_session"
  },

  /* Image utilisée quand un produit n'en a pas */
  fallbackImage: "assets/img/placeholder.svg"
};

/* ============================================================
   02. PRODUITS PAR DÉFAUT
   ============================================================ */
const DEFAULT_PRODUCTS = [
  {
    id: "pack-parfum",
    name: {
      ar: "باك عطر MB",
      fr: "Pack Parfum MB"
    },
    notes: {
      ar: "عود • ورد • مسك",
      fr: "Oud • Rose • Musc"
    },
    desc: {
      ar: "ثلاثة عطور بحجم 30 مل: عود دافئ، ورد دمشقي، ومسك ناعم. ثبات من 6 إلى 8 ساعات وتغليف أنيق جاهز للإهداء.",
      fr: "Trois parfums de 30 ml : oud chaleureux, rose de Damas et musc velouté. Tenue de 6 à 8 heures, écrin prêt à offrir."
    },
    price: 50,
    oldPrice: 80,
    image: "assets/img/hero-pack.svg",
    tag: { ar: "الأكثر مبيعاً", fr: "Best-seller" },
    custom: false
  }
];

/* ============================================================
   03. ÉTAT + STOCKAGE
   ============================================================ */
const state = {
  lang: "ar",
  theme: "light",
  products: [],
  cart: [],
  coupon: null,
  owner: false
};

/** Lecture JSON sécurisée */
function readJSON(key, fallback) {
  try {
    const raw = localStorage.getItem(key);
    return raw ? JSON.parse(raw) : fallback;
  } catch (err) {
    return fallback;
  }
}

/** Écriture JSON sécurisée (retourne false si quota dépassé) */
function writeJSON(key, value) {
  try {
    localStorage.setItem(key, JSON.stringify(value));
    return true;
  } catch (err) {
    return false;
  }
}

function loadState() {
  state.lang  = localStorage.getItem(CONFIG.storage.lang) || "ar";
  state.theme = localStorage.getItem(CONFIG.storage.theme)
    || (window.matchMedia("(prefers-color-scheme: dark)").matches ? "dark" : "light");

  const savedProducts = readJSON(CONFIG.storage.products, null);
  state.products = Array.isArray(savedProducts) ? savedProducts : DEFAULT_PRODUCTS.map(p => ({ ...p }));

  const savedCart = readJSON(CONFIG.storage.cart, []);
  state.cart = Array.isArray(savedCart) ? savedCart : [];

  state.owner = sessionStorage.getItem(CONFIG.storage.owner) === "1";

  /* Nettoyage : on retire du panier les produits supprimés */
  state.cart = state.cart.filter(item =>
    item && item.qty > 0 && state.products.some(p => p.id === item.id)
  );
}

/* ============================================================
   04. TRADUCTIONS
   ============================================================ */
const I18N = {

  /* ------------------------- ARABE ------------------------- */
  ar: {
    "meta.title": "MB Parfums — باك عطر فاخر بـ 50 درهماً | عطور مغربية",
    "meta.desc": "باك عطر MB Parfums: ثلاثة عطور فاخرة (عود، ورد، مسك) بـ 50 درهماً فقط. توصيل مجاني، الدفع عند الاستلام، وطلب سهل عبر واتساب.",
    "currency": "د.م.",

    "announce.1": "توصيل مجاني لجميع الطلبات",
    "announce.2": "الدفع عند الاستلام",
    "announce.3": "منتجات أصلية 100%",

    "nav.home": "الرئيسية",
    "nav.collection": "المجموعة",
    "nav.maison": "الدار",
    "nav.support": "الدعم",

    "hero.eyebrow": "مجموعة 2026 — إصدار محدود",
    "hero.title1": "فنّ العطر،",
    "hero.title2": "في متناول يدك.",
    "hero.lead": "ثلاثة توقيعات عطرية في باك واحد: عود دافئ، ورد دمشقي، ومسك ناعم. ثبات يدوم طوال اليوم، وتغليف أنيق يليق بالهدايا — بسعر 50 درهماً فقط.",
    "hero.save": "وفّر 30 د.م.",
    "hero.cta": "أضف إلى السلة",
    "hero.cta2": "اكتشف المجموعة",
    "hero.trust1": "توصيل خلال 24–48 ساعة",
    "hero.trust2": "الدفع عند الاستلام",
    "hero.trust3": "منتجات أصلية 100%",
    "hero.volume": "3 عطور × 30 مل",
    "hero.rating": "+1 200 عميل سعيد",

    "marquee.1": "عود • ورد • مسك",
    "marquee.2": "ثبات 8 ساعات",
    "marquee.3": "تغليف هدايا",
    "marquee.4": "توصيل مجاني",
    "marquee.5": "صنع في المغرب",

    "collection.eyebrow": "المجموعة",
    "collection.title": "توقيعات عطرية",
    "collection.lead": "كل عطر يحكي قصة. اختر قصتك.",
    "collection.note": "جميع الأسعار بالدرهم المغربي، والتوصيل مجاني داخل المغرب.",
    "collection.add": "أضف",
    "collection.empty": "لا توجد عطور حالياً",
    "collection.emptyD": "عُد قريباً — نضيف إصدارات جديدة باستمرار.",

    "maison.eyebrow": "الدار",
    "maison.title": "حرفة العطر، بلمسة مغربية",
    "maison.lead": "نصنع عطورنا ببطء: مواد أولية عالية التركيز، تركيبات تُراجع يدوياً، وتغليف يُعتنى به كما لو كان هدية. لأن العطر الجيد لا يُشترى بالمناسبة فقط، بل يُلبَس كل يوم.",
    "maison.f1t": "مكوّنات مختارة",
    "maison.f1d": "عود وورد ومسك من مصادر موثوقة، بتركيز عالٍ يمنح العطر عمقاً وحضوراً.",
    "maison.f2t": "ثبات يدوم",
    "maison.f2d": "تركيبات Eau de Parfum تدوم من 6 إلى 8 ساعات على البشرة، وأكثر على الملابس.",
    "maison.f3t": "تغليف هدايا",
    "maison.f3d": "علبة أنيقة مع بطاقة إهداء مجانية عند الطلب — جاهزة للإهداء كما هي.",
    "maison.stat1": "عطور في الباك",
    "maison.stat2": "درهماً فقط",
    "maison.stat3": "توصيل سريع",

    "reviews.eyebrow": "آراء العملاء",
    "reviews.title": "قالوا عن MB",
    "reviews.r1": "«الباك فاجأني — الورد في البداية والعود في النهاية. ثبات ممتاز مقابل السعر.»",
    "reviews.r1n": "سلمى ب.",
    "reviews.r1c": "الدار البيضاء",
    "reviews.r2": "«طلبت يوم الأربعاء ووصلني يوم الخميس. التغليف أنيق جداً، أهديته لأمي.»",
    "reviews.r2n": "ياسين أ.",
    "reviews.r2c": "الرباط",
    "reviews.r3": "«أول مرة أطلب عطراً أونلاين وأرتاح للنتيجة. الثلاثة مختلفون، وهذا أجمل ما في الباك.»",
    "reviews.r3n": "لينا م.",
    "reviews.r3c": "مراكش",

    "support.eyebrow": "الدعم",
    "support.title": "نحن هنا لمساعدتك",
    "support.lead": "سؤال عن عطر، أو عن طلبك؟ تواصل معنا مباشرة — نرد بسرعة.",
    "support.wa.t": "واتساب",
    "support.wa.d": "أسرع طريقة للتواصل — رد خلال دقائق.",
    "support.wa.cta": "ابدأ محادثة",
    "support.mail.t": "البريد الإلكتروني",
    "support.mail.cta": "راسلنا",
    "support.hours.t": "أوقات العمل",
    "support.hours.d": "من الاثنين إلى السبت، 9:00–19:00",

    "faq.title": "أسئلة شائعة",
    "faq.q1": "كيف أطلب الباك؟",
    "faq.a1": "أضف الباك إلى السلة، اضغط «متابعة الشراء»، املأ اسمك وهاتفك وعنوانك، ثم اضغط «إتمام الشراء عبر واتساب». ستُفتح محادثة برسالة جاهزة، أرسلها وسنؤكد طلبك في الحال.",
    "faq.q2": "كم تستغرق مدة التوصيل؟",
    "faq.a2": "من 24 إلى 48 ساعة داخل المدن الكبرى، وقد تصل إلى 72 ساعة في المناطق البعيدة. التوصيل مجاني في كل الحالات.",
    "faq.q3": "هل الدفع عند الاستلام؟",
    "faq.a3": "نعم، الدفع نقداً عند استلام الطلب. لا حاجة لبطاقة بنكية ولا لدفع مسبق.",
    "faq.q4": "كيف أستعمل كود الخصم؟",
    "faq.a4": "أدخل الكود في خانة «كود الخصم» داخل نموذج الطلب واضغط «تطبيق». يُحسب الخصم تلقائياً. جرّب الكود MB10 للحصول على خصم 10%.",
    "faq.q5": "ماذا لو وصلني منتج تالف؟",
    "faq.a5": "راسلنا على واتساب خلال 48 ساعة من الاستلام مع صورة للمنتج، وسنستبدله أو نعيد لك المبلغ.",

    "footer.about": "دار عطور مغربية تصنع توقيعات عطرية بتركيز عالٍ وتغليف أنيق، بسعر في متناول الجميع.",
    "footer.shop": "المتجر",
    "footer.reviews": "آراء العملاء",
    "footer.help": "المساعدة",
    "footer.faq": "الأسئلة الشائعة",
    "footer.shipping": "التوصيل والإرجاع",
    "footer.track": "تتبع طلبك",
    "footer.contactUs": "اتصل بنا",
    "footer.news.t": "انضم إلى القائمة",
    "footer.news.d": "عروض حصرية وإصدارات جديدة، بدون إزعاج.",
    "footer.news.ph": "بريدك الإلكتروني",
    "footer.news.btn": "اشترك",
    "footer.news.ok": "شكراً! تم تسجيل بريدك.",
    "footer.rights": "جميع الحقوق محفوظة.",
    "footer.updated": "تم تحديث الموقع سنة 2026",
    "footer.privacy": "الخصوصية",
    "footer.terms": "الشروط",
    "footer.owner": "فضاء المالك",

    "cart.title": "سلة التسوق",
    "cart.items": "منتجات",
    "cart.subtotal": "المجموع الفرعي",
    "cart.shipping": "التوصيل",
    "cart.free": "مجاني",
    "cart.note": "الدفع عند الاستلام • توصيل مجاني",
    "cart.checkout": "متابعة الشراء",
    "cart.continue": "متابعة التسوق",
    "cart.empty": "سلتك فارغة",
    "cart.emptyD": "أضف الباك العطري وابدأ رحلتك.",
    "cart.emptyCta": "تسوق الآن",
    "cart.remove": "حذف",

    "checkout.eyebrow": "الخطوة الأخيرة",
    "checkout.title": "إتمام الطلب",
    "checkout.sub": "أدخل بياناتك وسنؤكد طلبك عبر واتساب.",
    "checkout.name": "الاسم الكامل",
    "checkout.namePh": "مثال: سلمى بناني",
    "checkout.phone": "رقم الهاتف",
    "checkout.address": "العنوان",
    "checkout.addressPh": "المدينة، الحي، الشارع، رقم المنزل",
    "checkout.coupon": "كود الخصم (اختياري)",
    "checkout.apply": "تطبيق",
    "checkout.discount": "الخصم",
    "checkout.total": "المجموع",
    "checkout.send": "إتمام الشراء عبر واتساب",
    "checkout.secure": "بياناتك تُستعمل فقط لتأكيد الطلب.",
    "checkout.errName": "المرجو إدخال الاسم الكامل.",
    "checkout.errPhone": "رقم هاتف غير صحيح (مثال: 0612345678).",
    "checkout.errAddress": "المرجو إدخال عنوان واضح.",
    "checkout.couponOk": "تم تطبيق الكود: خصم {v}%",
    "checkout.couponBad": "كود غير صالح.",

    "success.title": "تم إنشاء طلبك",
    "success.text": "أرسل الرسالة الجاهزة في واتساب لتأكيد الطلب. سنتواصل معك لتحديد موعد التوصيل.",
    "success.ref": "رقم الطلب",
    "success.open": "افتح واتساب مرة أخرى",
    "success.close": "متابعة التسوق",

    "owner.lockTitle": "منطقة محمية",
    "owner.lockDesc": "أدخل رمز المالك للتحكم في المنتجات.",
    "owner.enter": "دخول",
    "owner.wrong": "رمز غير صحيح.",
    "owner.hint": "الرمز الافتراضي: MB2026 (يمكن تغييره من ملف الإعدادات).",
    "owner.eyebrow": "إدارة المتجر",
    "owner.title": "لوحة المالك",
    "owner.logout": "خروج",
    "owner.addTitle": "إضافة عطر جديد",
    "owner.nameFr": "الاسم (بالفرنسية)",
    "owner.nameAr": "الاسم (بالعربية)",
    "owner.price": "السعر (د.م.)",
    "owner.image": "رابط الصورة",
    "owner.descFr": "الوصف (بالفرنسية)",
    "owner.descAr": "الوصف (بالعربية)",
    "owner.upload": "أو ارفع صورة من جهازك",
    "owner.imgNote": "اتركه فارغاً لاستعمال الصورة الافتراضية.",
    "owner.imgReady": "الصورة جاهزة للحفظ.",
    "owner.submit": "إضافة المنتج",
    "owner.list": "المنتجات الحالية",
    "owner.reset": "استعادة المنتجات الافتراضية",
    "owner.added": "تمت إضافة المنتج.",
    "owner.deleted": "تم حذف المنتج.",
    "owner.confirmReset": "سيتم حذف كل التعديلات. هل تريد المتابعة؟",
    "owner.confirmDel": "حذف هذا المنتج؟",
    "owner.required": "الاسم والسعر مطلوبان.",
    "owner.delete": "حذف",

    "chat.title": "مساعد MB",
    "chat.status": "متصل الآن",
    "chat.ph": "اكتب رسالتك...",
    "chat.greet": "مرحباً بك في MB Parfums. كيف يمكنني مساعدتك؟",
    "chat.q1": "سعر الباقة",
    "chat.q2": "طريقة الطلب",
    "chat.q3": "كود خصم",
    "chat.q4": "التوصيل",
    "chat.a.price": "باك عطر MB يحتوي على 3 عطور (30 مل لكل واحد) بسعر 50 درهماً فقط، بدلاً من 80 درهماً. التوصيل مجاني والدفع عند الاستلام.",
    "chat.a.order": "الطلب سهل: أضف الباك إلى السلة، اضغط «متابعة الشراء»، املأ الاسم والهاتف والعنوان، ثم «إتمام الشراء عبر واتساب». سنؤكد طلبك في الحال.",
    "chat.a.coupon": "استعمل الكود MB10 للحصول على خصم 10%، أو MB2026 لخصم 15%. أدخله في خانة كود الخصم عند إتمام الطلب.",
    "chat.a.ship": "نوصّل إلى جميع المدن المغربية خلال 24 إلى 48 ساعة. التوصيل مجاني والدفع عند الاستلام.",
    "chat.a.pay": "الدفع عند الاستلام فقط — تدفع بعد أن تستلم طلبك وتتأكد منه.",
    "chat.a.rec": "أنصحك بباك MB: ثلاثة توقيعات مختلفة (عود، ورد، مسك) لتجرب أكثر من مزاج. إن كنت تحب العطور الدافئة، ابدأ بالعود.",
    "chat.a.wa": "يمكنك مراسلتنا مباشرة على واتساب: +212 656 894 428",
    "chat.a.thanks": "بكل سرور. هل تحتاج شيئاً آخر؟",
    "chat.a.fallback": "لم أفهم سؤالك تماماً. يمكنك سؤالي عن السعر، طريقة الطلب، التوصيل، أو كود الخصم — أو راسلنا على واتساب.",
    "chat.waBtn": "مراسلة على واتساب",
    "chat.typing": "يكتب...",

    "cookie.title": "نحن نحترم خصوصيتك",
    "cookie.text": "نستخدم ملفات تعريف الارتباط لتحسين تجربتك وتحليل زيارات الموقع. يمكنك القبول أو تخصيص اختياراتك.",
    "cookie.necessary": "ضرورية",
    "cookie.necessaryD": "لازم لعمل الموقع (السلة، اللغة، الوضع الليلي).",
    "cookie.analytics": "تحليلات",
    "cookie.analyticsD": "لفهم كيفية استعمال الموقع.",
    "cookie.marketing": "تسويق",
    "cookie.marketingD": "لعرض عروض مناسبة لك.",
    "cookie.accept": "قبول الكل",
    "cookie.custom": "تخصيص",
    "cookie.reject": "رفض",
    "cookie.save": "حفظ الاختيارات",
    "cookie.saved": "تم حفظ اختياراتك.",

    "toast.added": "تمت الإضافة إلى السلة",
    "toast.removed": "تم الحذف من السلة",
    "toast.needItems": "أضف منتجاً أولاً.",
    "toast.ownerMode": "تم تفعيل وضع المالك",
    "toast.lang": "تم تغيير اللغة",
    "toast.storage": "الذاكرة ممتلئة: استعمل صورة أصغر.",
    "toast.popup": "إذا لم يفتح واتساب، اضغط على الزر أدناه.",
    "toast.newsOk": "شكراً! تم تسجيل بريدك.",
    "toast.newsBad": "المرجو إدخال بريد إلكتروني صحيح."
  },

  /* ------------------------- FRANÇAIS ------------------------- */
  fr: {
    "meta.title": "MB Parfums — Pack parfum de luxe à 50 MAD | Parfums marocains",
    "meta.desc": "Pack Parfum MB : trois parfums de luxe (oud, rose, musc) pour 50 MAD. Livraison offerte, paiement à la livraison et commande simple via WhatsApp.",
    "currency": "MAD",

    "announce.1": "Livraison offerte sur toutes les commandes",
    "announce.2": "Paiement à la livraison",
    "announce.3": "Produits 100% authentiques",

    "nav.home": "Accueil",
    "nav.collection": "Collection",
    "nav.maison": "La Maison",
    "nav.support": "Support",

    "hero.eyebrow": "Collection 2026 — Édition limitée",
    "hero.title1": "L'art du parfum,",
    "hero.title2": "à portée de main.",
    "hero.lead": "Trois signatures olfactives dans un seul coffret : oud chaleureux, rose de Damas et musc velouté. Une tenue qui dure toute la journée, un écrin digne d'un cadeau — pour 50 MAD seulement.",
    "hero.save": "Économisez 30 MAD",
    "hero.cta": "Ajouter au panier",
    "hero.cta2": "Découvrir la collection",
    "hero.trust1": "Livraison en 24–48 h",
    "hero.trust2": "Paiement à la livraison",
    "hero.trust3": "Produits 100% authentiques",
    "hero.volume": "3 parfums × 30 ml",
    "hero.rating": "+1 200 clients satisfaits",

    "marquee.1": "Oud • Rose • Musc",
    "marquee.2": "Tenue 8 heures",
    "marquee.3": "Écrin cadeau",
    "marquee.4": "Livraison offerte",
    "marquee.5": "Fabriqué au Maroc",

    "collection.eyebrow": "La Collection",
    "collection.title": "Signatures olfactives",
    "collection.lead": "Chaque parfum raconte une histoire. Choisissez la vôtre.",
    "collection.note": "Tous les prix sont en dirhams marocains, livraison offerte au Maroc.",
    "collection.add": "Ajouter",
    "collection.empty": "Aucun parfum pour le moment",
    "collection.emptyD": "Revenez bientôt — nous ajoutons régulièrement de nouvelles créations.",

    "maison.eyebrow": "La Maison",
    "maison.title": "Le savoir-faire du parfum, signature marocaine",
    "maison.lead": "Nous composons nos parfums lentement : des matières premières très concentrées, des formules relues à la main, un écrin soigné comme un cadeau. Parce qu'un bon parfum ne se porte pas qu'aux grandes occasions.",
    "maison.f1t": "Ingrédients sélectionnés",
    "maison.f1d": "Oud, rose et musc issus de sources de confiance, à forte concentration pour donner de la profondeur.",
    "maison.f2t": "Tenue longue durée",
    "maison.f2d": "Des formules Eau de Parfum qui tiennent 6 à 8 heures sur la peau, davantage sur les vêtements.",
    "maison.f3t": "Écrin cadeau",
    "maison.f3d": "Un coffret élégant avec carte de message offerte — prêt à offrir tel quel.",
    "maison.stat1": "parfums dans le pack",
    "maison.stat2": "MAD seulement",
    "maison.stat3": "de livraison",

    "reviews.eyebrow": "Avis clients",
    "reviews.title": "Ils parlent de MB",
    "reviews.r1": "« Le pack m'a surprise — la rose en ouverture, l'oud en fond. Excellente tenue pour le prix. »",
    "reviews.r1n": "Salma B.",
    "reviews.r1c": "Casablanca",
    "reviews.r2": "« Commandé mercredi, reçu jeudi. L'emballage est superbe, je l'ai offert à ma mère. »",
    "reviews.r2n": "Yassine A.",
    "reviews.r2c": "Rabat",
    "reviews.r3": "« Première commande de parfum en ligne et aucune déception. Les trois sont différents, c'est le meilleur du pack. »",
    "reviews.r3n": "Lina M.",
    "reviews.r3c": "Marrakech",

    "support.eyebrow": "Support",
    "support.title": "Nous sommes là pour vous",
    "support.lead": "Une question sur un parfum ou sur votre commande ? Écrivez-nous, nous répondons vite.",
    "support.wa.t": "WhatsApp",
    "support.wa.d": "Le plus rapide — réponse en quelques minutes.",
    "support.wa.cta": "Démarrer la conversation",
    "support.mail.t": "E-mail",
    "support.mail.cta": "Nous écrire",
    "support.hours.t": "Horaires",
    "support.hours.d": "Du lundi au samedi, 9h00–19h00",

    "faq.title": "Questions fréquentes",
    "faq.q1": "Comment commander le pack ?",
    "faq.a1": "Ajoutez le pack au panier, cliquez sur « Passer commande », remplissez votre nom, téléphone et adresse, puis « Commander via WhatsApp ». Une conversation s'ouvre avec un message prêt : envoyez-le et nous confirmons votre commande.",
    "faq.q2": "Quel est le délai de livraison ?",
    "faq.a2": "24 à 48 heures dans les grandes villes, jusqu'à 72 heures dans les zones éloignées. La livraison est offerte dans tous les cas.",
    "faq.q3": "Le paiement à la livraison est-il possible ?",
    "faq.a3": "Oui, vous payez en espèces à la réception. Aucune carte bancaire, aucun paiement à l'avance.",
    "faq.q4": "Comment utiliser un code promo ?",
    "faq.a4": "Saisissez le code dans le champ « Code promo » du formulaire et cliquez sur « Appliquer ». La remise se calcule automatiquement. Essayez MB10 pour -10 %.",
    "faq.q5": "Et si le produit arrive endommagé ?",
    "faq.a5": "Écrivez-nous sur WhatsApp dans les 48 heures suivant la réception avec une photo : nous échangeons le produit ou vous remboursons.",

    "footer.about": "Maison de parfum marocaine : des signatures concentrées, un écrin soigné, un prix accessible.",
    "footer.shop": "Boutique",
    "footer.reviews": "Avis clients",
    "footer.help": "Aide",
    "footer.faq": "Questions fréquentes",
    "footer.shipping": "Livraison & retours",
    "footer.track": "Suivre ma commande",
    "footer.contactUs": "Nous contacter",
    "footer.news.t": "Rejoignez la liste",
    "footer.news.d": "Offres exclusives et nouveautés, sans spam.",
    "footer.news.ph": "Votre e-mail",
    "footer.news.btn": "S'inscrire",
    "footer.news.ok": "Merci ! Votre e-mail est bien enregistré.",
    "footer.rights": "Tous droits réservés.",
    "footer.updated": "Site mis à jour en 2026",
    "footer.privacy": "Confidentialité",
    "footer.terms": "Conditions",
    "footer.owner": "Espace propriétaire",

    "cart.title": "Votre panier",
    "cart.items": "articles",
    "cart.subtotal": "Sous-total",
    "cart.shipping": "Livraison",
    "cart.free": "Offerte",
    "cart.note": "Paiement à la livraison • Livraison offerte",
    "cart.checkout": "Passer commande",
    "cart.continue": "Continuer mes achats",
    "cart.empty": "Votre panier est vide",
    "cart.emptyD": "Ajoutez le pack parfum et commencez le voyage.",
    "cart.emptyCta": "Découvrir la collection",
    "cart.remove": "Retirer",

    "checkout.eyebrow": "Dernière étape",
    "checkout.title": "Finaliser la commande",
    "checkout.sub": "Renseignez vos informations, nous confirmons via WhatsApp.",
    "checkout.name": "Nom complet",
    "checkout.namePh": "Ex. : Salma Bennani",
    "checkout.phone": "Téléphone",
    "checkout.address": "Adresse",
    "checkout.addressPh": "Ville, quartier, rue, numéro",
    "checkout.coupon": "Code promo (facultatif)",
    "checkout.apply": "Appliquer",
    "checkout.discount": "Remise",
    "checkout.total": "Total",
    "checkout.send": "Commander via WhatsApp",
    "checkout.secure": "Vos données servent uniquement à confirmer la commande.",
    "checkout.errName": "Veuillez saisir votre nom complet.",
    "checkout.errPhone": "Numéro de téléphone invalide (ex. 0612345678).",
    "checkout.errAddress": "Veuillez saisir une adresse complète.",
    "checkout.couponOk": "Code appliqué : -{v}%",
    "checkout.couponBad": "Code invalide.",

    "success.title": "Votre commande est créée",
    "success.text": "Envoyez le message prérempli dans WhatsApp pour confirmer. Nous vous contactons pour fixer la livraison.",
    "success.ref": "N° de commande",
    "success.open": "Rouvrir WhatsApp",
    "success.close": "Continuer mes achats",

    "owner.lockTitle": "Zone protégée",
    "owner.lockDesc": "Entrez le code propriétaire pour gérer les produits.",
    "owner.enter": "Entrer",
    "owner.wrong": "Code incorrect.",
    "owner.hint": "Code par défaut : MB2026 (modifiable dans le fichier de configuration).",
    "owner.eyebrow": "Gestion de la boutique",
    "owner.title": "Espace propriétaire",
    "owner.logout": "Déconnexion",
    "owner.addTitle": "Ajouter un parfum",
    "owner.nameFr": "Nom (français)",
    "owner.nameAr": "Nom (arabe)",
    "owner.price": "Prix (MAD)",
    "owner.image": "URL de l'image",
    "owner.descFr": "Description (français)",
    "owner.descAr": "Description (arabe)",
    "owner.upload": "Ou téléverser une image",
    "owner.imgNote": "Laissez vide pour utiliser l'image par défaut.",
    "owner.imgReady": "Image prête à être enregistrée.",
    "owner.submit": "Ajouter le produit",
    "owner.list": "Produits actuels",
    "owner.reset": "Restaurer les produits par défaut",
    "owner.added": "Produit ajouté.",
    "owner.deleted": "Produit supprimé.",
    "owner.confirmReset": "Toutes les modifications seront perdues. Continuer ?",
    "owner.confirmDel": "Supprimer ce produit ?",
    "owner.required": "Le nom et un prix valide sont requis.",
    "owner.delete": "Supprimer",

    "chat.title": "Assistant MB",
    "chat.status": "En ligne",
    "chat.ph": "Écrivez votre message...",
    "chat.greet": "Bienvenue chez MB Parfums. Comment puis-je vous aider ?",
    "chat.q1": "Prix du pack",
    "chat.q2": "Comment commander",
    "chat.q3": "Code promo",
    "chat.q4": "Livraison",
    "chat.a.price": "Le Pack Parfum MB contient 3 parfums de 30 ml pour 50 MAD seulement, au lieu de 80 MAD. Livraison offerte et paiement à la livraison.",
    "chat.a.order": "C'est simple : ajoutez le pack au panier, cliquez sur « Passer commande », remplissez nom, téléphone et adresse, puis « Commander via WhatsApp ». Nous confirmons aussitôt.",
    "chat.a.coupon": "Utilisez MB10 pour -10 %, ou MB2026 pour -15 %. Saisissez-le dans le champ code promo au moment de la commande.",
    "chat.a.ship": "Nous livrons dans toutes les villes du Maroc en 24 à 48 h. Livraison offerte, paiement à la livraison.",
    "chat.a.pay": "Paiement à la livraison uniquement — vous payez à réception.",
    "chat.a.rec": "Je vous conseille le Pack MB : trois signatures (oud, rose, musc) pour varier selon l'humeur. Si vous aimez les parfums chauds, commencez par l'oud.",
    "chat.a.wa": "Écrivez-nous directement sur WhatsApp : +212 656 894 428",
    "chat.a.thanks": "Avec plaisir. Autre chose ?",
    "chat.a.fallback": "Je n'ai pas bien saisi. Demandez-moi le prix, la commande, la livraison ou un code promo — ou écrivez-nous sur WhatsApp.",
    "chat.waBtn": "Écrire sur WhatsApp",
    "chat.typing": "écrit…",

    "cookie.title": "Nous respectons votre vie privée",
    "cookie.text": "Nous utilisons des cookies pour améliorer votre expérience et analyser les visites. Acceptez ou personnalisez vos choix.",
    "cookie.necessary": "Nécessaires",
    "cookie.necessaryD": "Indispensables au fonctionnement (panier, langue, thème).",
    "cookie.analytics": "Analytiques",
    "cookie.analyticsD": "Pour comprendre l'usage du site.",
    "cookie.marketing": "Marketing",
    "cookie.marketingD": "Pour afficher des offres adaptées.",
    "cookie.accept": "Tout accepter",
    "cookie.custom": "Personnaliser",
    "cookie.reject": "Refuser",
    "cookie.save": "Enregistrer mes choix",
    "cookie.saved": "Vos choix sont enregistrés.",

    "toast.added": "Ajouté au panier",
    "toast.removed": "Retiré du panier",
    "toast.needItems": "Ajoutez d'abord un produit.",
    "toast.ownerMode": "Mode propriétaire activé",
    "toast.lang": "Langue modifiée",
    "toast.storage": "Stockage plein : utilisez une image plus légère.",
    "toast.popup": "Si WhatsApp ne s'ouvre pas, cliquez sur le bouton ci-dessous.",
    "toast.newsOk": "Merci ! Votre e-mail est bien enregistré.",
    "toast.newsBad": "Veuillez saisir un e-mail valide."
  }
};

/* ============================================================
   05. UTILITAIRES
   ============================================================ */
const $  = (sel, root = document) => root.querySelector(sel);
const $$ = (sel, root = document) => Array.from(root.querySelectorAll(sel));

/** Traduction */
function t(key) {
  const dict = I18N[state.lang] || I18N.ar;
  return dict[key] !== undefined ? dict[key] : (I18N.ar[key] !== undefined ? I18N.ar[key] : key);
}

/** Prix formaté : "50 د.م." / "50 MAD" */
function fmt(amount) {
  return `${amount} ${CONFIG.currency[state.lang] || "MAD"}`;
}

/** Échappement HTML (sécurité) */
function escapeHTML(value) {
  return String(value).replace(/[&<>"']/g, ch => ({
    "&": "&amp;", "<": "&lt;", ">": "&gt;", '"': "&quot;", "'": "&#39;"
  }[ch]));
}

/** N'autorise que des sources d'image sûres */
function safeImage(url) {
  const value = String(url || "").trim();
  if (!value) return CONFIG.fallbackImage;
  if (/^(https?:\/\/|data:image\/|assets\/|\.\/)/i.test(value)) return value;
  return CONFIG.fallbackImage;
}

/** Notification discrète */
function toast(message) {
  const wrap = $("#toastWrap");
  if (!wrap) return;
  const el = document.createElement("div");
  el.className = "toast";
  el.innerHTML = `<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" aria-hidden="true"><path d="M4 12.5l5 5L20 6.5"/></svg><span></span>`;
  el.querySelector("span").textContent = message;
  wrap.appendChild(el);
  setTimeout(() => {
    el.classList.add("out");
    setTimeout(() => el.remove(), 320);
  }, 2600);
}

/* ============================================================
   06. THÈME
   ============================================================ */
function applyTheme(theme, persist = true) {
  state.theme = theme === "dark" ? "dark" : "light";
  document.documentElement.setAttribute("data-theme", state.theme);
  const meta = $("#metaTheme");
  if (meta) meta.setAttribute("content", state.theme === "dark" ? "#0F0C0A" : "#FFFFFF");
  if (persist) {
    try { localStorage.setItem(CONFIG.storage.theme, state.theme); } catch (e) {}
  }
}

/* ============================================================
   07. LANGUE + DIRECTION
   ============================================================ */
function applyLanguage(lang, options = {}) {
  state.lang = lang === "fr" ? "fr" : "ar";

  try { localStorage.setItem(CONFIG.storage.lang, state.lang); } catch (e) {}

  const html = document.documentElement;
  html.setAttribute("lang", state.lang);
  html.setAttribute("dir", state.lang === "ar" ? "rtl" : "ltr");

  document.title = t("meta.title");
  const desc = document.querySelector('meta[name="description"]');
  if (desc) desc.setAttribute("content", t("meta.desc"));

  /* Textes */
  $$("[data-i18n]").forEach(el => {
    const key = el.getAttribute("data-i18n");
    const value = t(key);
    if (value) el.textContent = value;
  });

  /* Placeholders */
  $$("[data-i18n-ph]").forEach(el => {
    el.setAttribute("placeholder", t(el.getAttribute("data-i18n-ph")));
  });

  /* Bouton de langue : affiche la langue vers laquelle on bascule */
  const label = $("#langLabel");
  if (label) label.textContent = state.lang === "ar" ? "FR" : "ع";

  /* Re-render dynamique */
  renderProducts();
  renderCart();
  renderOwnerList();
  renderChatQuick();

  if (!options.silent) toast(t("toast.lang"));
}

/* ============================================================
   08. PRODUITS
   ============================================================ */
function productName(product) {
  const n = product.name || {};
  return n[state.lang] || n.fr || n.ar || "—";
}
function productDesc(product) {
  const d = product.desc || {};
  return d[state.lang] || d.fr || d.ar || "";
}
function productNotes(product) {
  if (!product.notes) return "";
  const n = product.notes;
  return (typeof n === "string") ? n : (n[state.lang] || n.fr || n.ar || "");
}

/** Garde le bouton du hero fonctionnel même si le pack est supprimé */
function syncHeroButton() {
  const btn = $("#heroAdd");
  if (!btn) return;
  const target = state.products.find(p => p.id === "pack-parfum") || state.products[0];
  if (target) {
    btn.setAttribute("data-add", target.id);
    btn.disabled = false;
  } else {
    btn.removeAttribute("data-add");
    btn.disabled = true;
  }
}

function renderProducts() {
  const grid = $("#productGrid");
  if (!grid) return;

  syncHeroButton();

  grid.classList.toggle("is-single", state.products.length === 1);
  grid.classList.toggle("is-pair", state.products.length === 2);

  if (!state.products.length) {
    grid.innerHTML = `
      <div class="cart-empty" style="grid-column:1/-1">
        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.2" aria-hidden="true"><path d="M9 3h6v5l4 9a2 2 0 0 1-1.8 3H6.8A2 2 0 0 1 5 17l4-9V3z"/><path d="M8.5 13h7"/></svg>
        <h3>${escapeHTML(t("collection.empty"))}</h3>
        <p>${escapeHTML(t("collection.emptyD"))}</p>
      </div>`;
    return;
  }

  grid.innerHTML = state.products.map(product => {
    const name = productName(product);
    const desc = productDesc(product);
    const notes = productNotes(product);
    const tag = product.tag ? (product.tag[state.lang] || product.tag.fr || product.tag.ar || "") : "";
    const old = product.oldPrice && product.oldPrice > product.price ? product.oldPrice : 0;

    return `
      <article class="product-card" data-id="${escapeHTML(product.id)}">
        <div class="product-media">
          <img src="${escapeHTML(safeImage(product.image))}" alt="${escapeHTML(name)}" loading="lazy">
          ${tag ? `<span class="product-tag">${escapeHTML(tag)}</span>` : ""}
          <button class="product-del" type="button" data-del="${escapeHTML(product.id)}" aria-label="${escapeHTML(t("owner.delete"))}">
            <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.6" aria-hidden="true"><path d="M4 7h16M9 7V5h6v2M6 7l1 13h10l1-13"/><path d="M10 11v6M14 11v6"/></svg>
          </button>
        </div>
        <div class="product-body">
          ${notes ? `<p class="product-notes">${escapeHTML(notes)}</p>` : ""}
          <h3 class="product-name">${escapeHTML(name)}</h3>
          ${desc ? `<p class="product-desc">${escapeHTML(desc)}</p>` : ""}
          <div class="product-foot">
            <span class="product-price">${product.price} <small>${escapeHTML(CONFIG.currency[state.lang])}</small>${old ? `<s>${old}</s>` : ""}</span>
            <button class="btn-add" type="button" data-add="${escapeHTML(product.id)}" aria-label="${escapeHTML(t("hero.cta") + " — " + name)}">
              <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.7" aria-hidden="true"><path d="M12 5v14M5 12h14"/></svg>
              <span>${escapeHTML(t("collection.add"))}</span>
            </button>
          </div>
        </div>
      </article>`;
  }).join("");
}

function saveProducts() {
  if (!writeJSON(CONFIG.storage.products, state.products)) {
    toast(t("toast.storage"));
  }
}

function deleteProduct(id) {
  const product = state.products.find(p => p.id === id);
  if (!product) return;
  if (!window.confirm(t("owner.confirmDel"))) return;

  state.products = state.products.filter(p => p.id !== id);
  state.cart = state.cart.filter(item => item.id !== id);
  saveProducts();
  saveCart();
  renderProducts();
  renderOwnerList();
  renderCart();
  toast(t("owner.deleted"));
}

/* ============================================================
   09. PANIER
   ============================================================ */
function saveCart() {
  writeJSON(CONFIG.storage.cart, state.cart);
}

/** Panier enrichi (produit + quantité + total ligne) */
function detailedCart() {
  return state.cart.reduce((acc, item) => {
    const product = state.products.find(p => p.id === item.id);
    if (product && item.qty > 0) {
      acc.push({ ...product, qty: item.qty, line: product.price * item.qty });
    }
    return acc;
  }, []);
}

/** Libellé du nombre d'articles (pluriel arabe / français) */
function itemsLabel(n) {
  if (state.lang === "fr") return n === 1 ? "1 article" : `${n} articles`;
  if (n === 0) return "0 منتج";
  if (n === 1) return "منتج واحد";
  if (n === 2) return "منتجان";
  if (n <= 10) return `${n} منتجات`;
  return `${n} منتجاً`;
}

function cartCount() {
  return detailedCart().reduce((sum, item) => sum + item.qty, 0);
}

function subtotal() {
  return detailedCart().reduce((sum, item) => sum + item.line, 0);
}

function discountFor(amount) {
  if (!state.coupon) return 0;
  const coupon = CONFIG.coupons[state.coupon];
  if (!coupon) return 0;
  if (coupon.type === "percent") {
    return Math.round(amount * coupon.value / 100);
  }
  return Math.min(coupon.value, amount);
}

function addToCart(id, sourceEl) {
  const product = state.products.find(p => p.id === id);
  if (!product) return;

  const existing = state.cart.find(item => item.id === id);
  if (existing) {
    existing.qty += 1;
  } else {
    state.cart.push({ id, qty: 1 });
  }

  saveCart();
  renderCart();
  flyToCart(sourceEl);
  toast(t("toast.added"));
}

function changeQty(id, delta) {
  const item = state.cart.find(i => i.id === id);
  if (!item) return;

  item.qty += delta;
  if (item.qty <= 0) {
    state.cart = state.cart.filter(i => i.id !== id);
    toast(t("toast.removed"));
  }

  saveCart();
  renderCart();
}

function removeFromCart(id) {
  state.cart = state.cart.filter(i => i.id !== id);
  saveCart();
  renderCart();
  toast(t("toast.removed"));
}

function clearCart() {
  state.cart = [];
  saveCart();
  renderCart();
}

function renderCart() {
  const items = detailedCart();
  const count = items.reduce((sum, item) => sum + item.qty, 0);
  const total = items.reduce((sum, item) => sum + item.line, 0);

  const badge = $("#cartCount");
  if (badge) badge.textContent = count;

  const subtitle = $("#cartSubtitle");
  if (subtitle) subtitle.textContent = itemsLabel(count);

  const subtotalEl = $("#cartSubtotal");
  if (subtotalEl) subtotalEl.textContent = fmt(total);

  const list = $("#cartItems");
  if (list) {
    if (!items.length) {
      list.innerHTML = `
        <div class="cart-empty">
          <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.2" aria-hidden="true">
            <path d="M6 8h12l1 12H5L6 8z"/><path d="M9 8V6.5a3 3 0 0 1 6 0V8"/>
          </svg>
          <h3>${escapeHTML(t("cart.empty"))}</h3>
          <p>${escapeHTML(t("cart.emptyD"))}</p>
          <button class="btn btn-gold btn-sm" type="button" data-close-cart>${escapeHTML(t("cart.emptyCta"))}</button>
        </div>`;
    } else {
      list.innerHTML = items.map(item => `
        <div class="cart-item">
          <div class="cart-thumb">
            <img src="${escapeHTML(safeImage(item.image))}" alt="${escapeHTML(productName(item))}">
          </div>
          <div class="cart-info">
            <h4>${escapeHTML(productName(item))}</h4>
            <span class="cart-notes">${escapeHTML(productNotes(item))}</span>
            <span class="cart-price">${fmt(item.line)}</span>
          </div>
          <div class="cart-controls">
            <div class="qty">
              <button type="button" data-qty="${escapeHTML(item.id)}" data-delta="-1" aria-label="−">−</button>
              <span>${item.qty}</span>
              <button type="button" data-qty="${escapeHTML(item.id)}" data-delta="1" aria-label="+">+</button>
            </div>
            <button class="cart-remove" type="button" data-remove="${escapeHTML(item.id)}">${escapeHTML(t("cart.remove"))}</button>
          </div>
        </div>`).join("");
    }
  }

  const checkoutBtn = $("#checkoutBtn");
  if (checkoutBtn) checkoutBtn.disabled = items.length === 0;

  updateOrderMini();
  updateCheckoutTotals();
}

/* ---------- Animation : le produit s'envole vers le panier ---------- */
function flyToCart(sourceEl) {
  if (!sourceEl) return;
  if (window.matchMedia("(prefers-reduced-motion: reduce)").matches) return;

  const cartBtn = $("#cartBtn");
  if (!cartBtn) return;

  const card = sourceEl.closest(".product-card");
  const image = card
    ? card.querySelector(".product-media img")
    : $(".hero-frame img");

  const sourceRect = (image || sourceEl).getBoundingClientRect();
  const targetRect = cartBtn.getBoundingClientRect();

  const size = Math.min(sourceRect.width, sourceRect.height, 160);
  if (size < 20) return;

  const ghost = document.createElement("div");
  ghost.className = "fly-ghost";
  const src = image ? (image.currentSrc || image.src) : "";
  ghost.style.cssText = [
    `left:${sourceRect.left + sourceRect.width / 2 - size / 2}px`,
    `top:${sourceRect.top + sourceRect.height / 2 - size / 2}px`,
    `width:${size}px`,
    `height:${size}px`,
    `background-image:url("${src}")`
  ].join(";");
  document.body.appendChild(ghost);

  const dx = targetRect.left + targetRect.width / 2 - (sourceRect.left + sourceRect.width / 2);
  const dy = targetRect.top + targetRect.height / 2 - (sourceRect.top + sourceRect.height / 2);

  const animation = ghost.animate([
    { transform: "translate(0,0) scale(1) rotate(0deg)", opacity: 1, offset: 0 },
    { transform: `translate(${dx * 0.45}px, ${dy * 0.45 - 70}px) scale(.55) rotate(-8deg)`, opacity: .95, offset: .55 },
    { transform: `translate(${dx}px, ${dy}px) scale(.08) rotate(6deg)`, opacity: 0, offset: 1 }
  ], {
    duration: 900,
    easing: "cubic-bezier(.5,0,.3,1)"
  });

  animation.onfinish = () => ghost.remove();

  cartBtn.classList.add("bump");
  setTimeout(() => cartBtn.classList.remove("bump"), 650);
}

/* ============================================================
   10. COMMANDE WHATSAPP
   ============================================================ */
function normalizePhone(raw) {
  return String(raw || "").replace(/[\s().\-]/g, "");
}

function validPhone(raw) {
  const phone = normalizePhone(raw);
  return /^(?:\+212|00212|0)[5-7]\d{8}$/.test(phone);
}

function setFieldError(name, message) {
  const input = $(`[name="${name}"]`, $("#checkoutForm"));
  const slot = $(`[data-err="${name}"]`, $("#checkoutForm"));
  if (slot) slot.textContent = message || "";
  if (input) {
    const field = input.closest(".field");
    if (field) field.classList.toggle("has-error", Boolean(message));
  }
}

function clearFieldErrors() {
  ["name", "phone", "address"].forEach(name => setFieldError(name, ""));
}

function validateCheckout() {
  clearFieldErrors();

  const form = $("#checkoutForm");
  const name = form.name.value.trim();
  const phone = form.phone.value.trim();
  const address = form.address.value.trim();
  let ok = true;

  if (name.length < 3) {
    setFieldError("name", t("checkout.errName"));
    ok = false;
  }
  if (!validPhone(phone)) {
    setFieldError("phone", t("checkout.errPhone"));
    ok = false;
  }
  if (address.length < 10) {
    setFieldError("address", t("checkout.errAddress"));
    ok = false;
  }

  if (!ok) {
    const firstError = $(".field.has-error input, .field.has-error textarea", form);
    if (firstError) firstError.focus();
    return null;
  }

  return { name, phone, address };
}

function applyCoupon() {
  const input = $("#couponInput");
  const message = $("#couponMsg");
  if (!input || !message) return;

  const code = input.value.trim().toUpperCase();

  if (!code) {
    state.coupon = null;
    message.textContent = "";
    message.className = "coupon-msg";
    updateCheckoutTotals();
    return;
  }

  const coupon = CONFIG.coupons[code];
  if (!coupon) {
    state.coupon = null;
    message.textContent = t("checkout.couponBad");
    message.className = "coupon-msg bad";
    updateCheckoutTotals();
    return;
  }

  state.coupon = code;
  message.textContent = t("checkout.couponOk").replace("{v}", coupon.value);
  message.className = "coupon-msg ok";
  updateCheckoutTotals();
}

function updateCheckoutTotals() {
  const sub = subtotal();
  const discount = discountFor(sub);

  const subEl = $("#coSubtotal");
  const discEl = $("#coDiscount");
  const row = $("#discountRow");
  const totalEl = $("#coTotal");

  if (subEl) subEl.textContent = fmt(sub);
  if (discEl) discEl.textContent = "-" + fmt(discount);
  if (row) row.hidden = discount <= 0;
  if (totalEl) totalEl.textContent = fmt(Math.max(0, sub - discount));
}

function updateOrderMini() {
  const wrap = $("#orderMini");
  if (!wrap) return;

  const items = detailedCart();
  if (!items.length) {
    wrap.innerHTML = "";
    return;
  }

  wrap.innerHTML = items.map(item => `
    <div class="mini-row">
      <span>${item.qty} × ${escapeHTML(productName(item))}</span>
      <strong>${fmt(item.line)}</strong>
    </div>`).join("");
}

function buildOrderMessage(data, ref) {
  const items = detailedCart();
  const sub = subtotal();
  const discount = discountFor(sub);
  const total = Math.max(0, sub - discount);
  const isAr = state.lang === "ar";
  const lines = [];

  if (isAr) {
    lines.push("*طلب جديد — MB Parfums*");
    lines.push(`رقم الطلب: ${ref}`);
    lines.push("");
    lines.push(`*الاسم:* ${data.name}`);
    lines.push(`*الهاتف:* ${data.phone}`);
    lines.push(`*العنوان:* ${data.address}`);
    lines.push("");
    lines.push("*تفاصيل الطلب:*");
    items.forEach(item => lines.push(`• ${item.qty} × ${productName(item)} — ${fmt(item.line)}`));
    lines.push("");
    lines.push(`المجموع الفرعي: ${fmt(sub)}`);
    if (state.coupon && discount > 0) {
      lines.push(`كود الخصم: ${state.coupon} (-${fmt(discount)})`);
    }
    lines.push(`*المجموع الإجمالي: ${fmt(total)}*`);
    lines.push("");
    lines.push("الدفع عند الاستلام • التوصيل مجاني");
  } else {
    lines.push("*NOUVELLE COMMANDE — MB Parfums*");
    lines.push(`Réf. : ${ref}`);
    lines.push("");
    lines.push(`*Client :* ${data.name}`);
    lines.push(`*Téléphone :* ${data.phone}`);
    lines.push(`*Adresse :* ${data.address}`);
    lines.push("");
    lines.push("*Détail de la commande :*");
    items.forEach(item => lines.push(`• ${item.qty} × ${productName(item)} — ${fmt(item.line)}`));
    lines.push("");
    lines.push(`Sous-total : ${fmt(sub)}`);
    if (state.coupon && discount > 0) {
      lines.push(`Code promo : ${state.coupon} (-${fmt(discount)})`);
    }
    lines.push(`*Total à payer : ${fmt(total)}*`);
    lines.push("");
    lines.push("Paiement à la livraison • Livraison offerte");
  }

  return `https://wa.me/${CONFIG.whatsappNumber}?text=${encodeURIComponent(lines.join("\n"))}`;
}

function handleCheckoutSubmit(event) {
  event.preventDefault();

  if (!state.cart.length) {
    toast(t("toast.needItems"));
    return;
  }

  const data = validateCheckout();
  if (!data) return;

  const ref = "MB-" + Date.now().toString(36).toUpperCase().slice(-6);
  const url = buildOrderMessage(data, ref);
  const win = window.open(url, "_blank");

  $("#checkoutForm").hidden = true;
  $("#orderSuccess").hidden = false;
  $(".modal-checkout")?.classList.add("is-success");
  $("#orderRef").textContent = ref;
  const reopen = $("#reopenWa");
  if (reopen) reopen.href = url;

  clearCart();

  if (!win) toast(t("toast.popup"));
}

/* ============================================================
   11. ESPACE PROPRIÉTAIRE
   ============================================================ */
let uploadedImage = null;

function setOwnerMode(enabled) {
  state.owner = enabled;
  document.body.classList.toggle("owner-mode", enabled);

  try {
    if (enabled) sessionStorage.setItem(CONFIG.storage.owner, "1");
    else sessionStorage.removeItem(CONFIG.storage.owner);
  } catch (e) {}
}

function openOwnerPanel() {
  openModal("#ownerModal");
  if (state.owner) {
    showOwnerPanel();
  } else {
    $("#ownerLock").hidden = false;
    $("#ownerPanel").hidden = true;
    $("#ownerLockErr").textContent = "";
    setTimeout(() => $("#ownerCodeInput")?.focus(), 200);
  }
}

function showOwnerPanel() {
  $("#ownerLock").hidden = true;
  $("#ownerPanel").hidden = false;
  renderOwnerList();
}

function handleOwnerLogin(event) {
  event.preventDefault();
  const input = $("#ownerCodeInput");
  const code = input.value.trim();

  if (code === CONFIG.ownerCode) {
    setOwnerMode(true);
    showOwnerPanel();
    input.value = "";
    $("#ownerLockErr").textContent = "";
    toast(t("toast.ownerMode"));
  } else {
    $("#ownerLockErr").textContent = t("owner.wrong");
    input.animate([
      { transform: "translateX(0)" },
      { transform: "translateX(-6px)" },
      { transform: "translateX(6px)" },
      { transform: "translateX(-4px)" },
      { transform: "translateX(0)" }
    ], { duration: 320, easing: "ease-in-out" });
  }
}

function renderOwnerList() {
  const list = $("#ownerList");
  if (!list) return;

  if (!state.products.length) {
    list.innerHTML = `<p style="font-size:13px;color:var(--muted)">—</p>`;
    return;
  }

  list.innerHTML = state.products.map(product => `
    <div class="owner-item">
      <img src="${escapeHTML(safeImage(product.image))}" alt="">
      <div class="owner-item-info">
        <strong>${escapeHTML(productName(product))}</strong>
        <span class="owner-item-price">${fmt(product.price)}</span>
      </div>
      <button type="button" data-del="${escapeHTML(product.id)}" aria-label="${escapeHTML(t("owner.delete"))}">
        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.6" aria-hidden="true"><path d="M4 7h16M9 7V5h6v2M6 7l1 13h10l1-13"/><path d="M10 11v6M14 11v6"/></svg>
      </button>
    </div>`).join("");
}

function handleOwnerAdd(event) {
  event.preventDefault();
  const form = event.target;

  const nameFr = form.nameFr.value.trim();
  const nameAr = form.nameAr.value.trim();
  const price = parseFloat(form.price.value);
  const descFr = form.descFr.value.trim();
  const descAr = form.descAr.value.trim();
  const imageUrl = form.image.value.trim();

  if ((!nameFr && !nameAr) || !(price > 0)) {
    toast(t("owner.required"));
    return;
  }

  const product = {
    id: "p-" + Date.now().toString(36),
    name: { fr: nameFr || nameAr, ar: nameAr || nameFr },
    desc: { fr: descFr, ar: descAr || descFr },
    notes: { fr: "", ar: "" },
    price: Math.round(price),
    oldPrice: 0,
    image: safeImage(uploadedImage || imageUrl),
    tag: null,
    custom: true
  };

  state.products.push(product);
  saveProducts();
  renderProducts();
  renderOwnerList();

  form.reset();
  uploadedImage = null;
  toast(t("owner.added"));
}

function handleOwnerImage(file) {
  if (!file || !file.type.startsWith("image/")) return;

  const reader = new FileReader();
  reader.onload = () => {
    const img = new Image();
    img.onload = () => {
      /* Redimensionnement pour rester sous le quota du localStorage */
      const maxSize = 900;
      const scale = Math.min(1, maxSize / Math.max(img.width, img.height));
      const canvas = document.createElement("canvas");
      canvas.width = Math.max(1, Math.round(img.width * scale));
      canvas.height = Math.max(1, Math.round(img.height * scale));
      const ctx = canvas.getContext("2d");
      ctx.drawImage(img, 0, 0, canvas.width, canvas.height);
      uploadedImage = canvas.toDataURL("image/jpeg", 0.82);
      toast(t("owner.imgReady"));
    };
    img.src = reader.result;
  };
  reader.readAsDataURL(file);
}

/* ============================================================
   12. ASSISTANT (CHATBOT)
   ============================================================ */
const CHAT_KB = [
  {
    keys: ["prix", "tarif", "combien", "coute", "cout", "سعر", "ثمن", "بشحال", "كم", "السعر", "التكلفة"],
    reply: "chat.a.price"
  },
  {
    keys: ["commande", "commander", "acheter", "achat", "طلب", "نطلب", "كيفاش", "شراء", "اشتري", "اطلب"],
    reply: "chat.a.order"
  },
  {
    keys: ["coupon", "code", "promo", "remise", "reduction", "كود", "خصم", "تخفيض", "برومو"],
    reply: "chat.a.coupon"
  },
  {
    keys: ["livraison", "livrer", "delai", "expedition", "توصيل", "الشحن", "التوصيل", "مدة", "وقت"],
    reply: "chat.a.ship"
  },
  {
    keys: ["paiement", "payer", "cash", "especes", "الدفع", "الاستلام", "نقدا", "كاش"],
    reply: "chat.a.pay"
  },
  {
    keys: ["conseil", "conseille", "recommande", "choisir", "quel", "نصيحة", "انصحني", "اختار", "أفضل", "احسن"],
    reply: "chat.a.rec"
  },
  {
    keys: ["whatsapp", "واتساب", "رقم", "numéro", "telephone", "هاتف"],
    reply: "chat.a.wa"
  },
  {
    keys: ["bonjour", "salut", "bonsoir", "hello", "مرحبا", "سلام", "اهلا", "صباح"],
    reply: "chat.greet"
  },
  {
    keys: ["merci", "شكرا", "thanks", "chokran"],
    reply: "chat.a.thanks"
  }
];

/** Normalise le texte arabe/latin pour la recherche de mots-clés */
function normalizeText(text) {
  return String(text)
    .toLowerCase()
    .replace(/[\u064B-\u0652\u0670]/g, "")
    .replace(/[أإآ]/g, "ا")
    .replace(/ى/g, "ي")
    .replace(/ة/g, "ه")
    .replace(/[^\w\u0600-\u06FF\s]/g, " ")
    .replace(/\s+/g, " ")
    .trim();
}

function botReply(text) {
  const query = normalizeText(text);
  let best = null;
  let bestScore = 0;

  CHAT_KB.forEach(entry => {
    let score = 0;
    entry.keys.forEach(key => {
      const k = normalizeText(key);
      if (k && query.includes(k)) score += k.length > 3 ? 2 : 1;
    });
    if (score > bestScore) {
      bestScore = score;
      best = entry;
    }
  });

  if (best && bestScore > 0) return t(best.reply);

  /* Recherche par nom de produit */
  const product = state.products.find(p => {
    const name = normalizeText(productName(p));
    return name && query.includes(name);
  });
  if (product) {
    return `${productName(product)} — ${fmt(product.price)}\n${productDesc(product)}`;
  }

  return t("chat.a.fallback");
}

function addChatMessage(text, who) {
  const log = $("#chatLog");
  if (!log) return;
  const el = document.createElement("div");
  el.className = "msg " + who;
  el.textContent = text;
  log.appendChild(el);
  log.scrollTop = log.scrollHeight;
  return el;
}

function botSay(text) {
  const log = $("#chatLog");
  if (!log) return;

  const typing = document.createElement("div");
  typing.className = "msg bot typing";
  typing.innerHTML = "<i></i><i></i><i></i>";
  log.appendChild(typing);
  log.scrollTop = log.scrollHeight;

  const delay = 600 + Math.random() * 400;
  setTimeout(() => {
    typing.remove();
    addChatMessage(text, "bot");
  }, delay);
}

function sendChatMessage(text) {
  const value = String(text || "").trim();
  if (!value) return;

  addChatMessage(value, "user");
  botSay(botReply(value));
}

function renderChatGreeting() {
  const log = $("#chatLog");
  if (!log) return;
  if (log.dataset.initialized === "1") return;

  log.dataset.initialized = "1";
  addChatMessage(t("chat.greet"), "bot");
}

function renderChatQuick() {
  const wrap = $("#chatQuick");
  if (!wrap) return;

  const chips = [
    { label: t("chat.q1"), send: t("chat.q1") },
    { label: t("chat.q2"), send: t("chat.q2") },
    { label: t("chat.q3"), send: t("chat.q3") },
    { label: t("chat.q4"), send: t("chat.q4") }
  ];

  wrap.innerHTML = chips.map(chip =>
    `<button type="button" data-chat-quick="${escapeHTML(chip.send)}">${escapeHTML(chip.label)}</button>`
  ).join("");
}

/* ============================================================
   13. COOKIES
   ============================================================ */
function initCookies() {
  const saved = readJSON(CONFIG.storage.consent, null);
  if (!saved) {
    setTimeout(() => $("#cookie")?.classList.add("show"), 1400);
  }
}

function saveConsent(analytics, marketing) {
  const consent = {
    necessary: true,
    analytics: Boolean(analytics),
    marketing: Boolean(marketing),
    date: new Date().toISOString()
  };
  writeJSON(CONFIG.storage.consent, consent);
  $("#cookie")?.classList.remove("show");
  toast(t("cookie.saved"));
}

/* ============================================================
   14. INTERFACE
   ============================================================ */
let lastFocused = null;

function openModal(selector) {
  const modal = typeof selector === "string" ? $(selector) : selector;
  if (!modal) return;

  lastFocused = document.activeElement;
  modal.classList.add("open");
  modal.setAttribute("aria-hidden", "false");
  document.body.classList.add("no-scroll");

  setTimeout(() => {
    /* On focus la carte (pas un champ) pour éviter le clavier sur mobile */
    const card = modal.querySelector(".modal-card");
    if (card) {
      card.setAttribute("tabindex", "-1");
      card.focus({ preventScroll: true });
    }
  }, 160);
}

function closeModal(selector) {
  const modal = typeof selector === "string" ? $(selector) : selector;
  if (!modal) return;

  modal.classList.remove("open");
  modal.setAttribute("aria-hidden", "true");

  if (!$(".modal.open")) document.body.classList.remove("no-scroll");

  if (lastFocused && typeof lastFocused.focus === "function") {
    lastFocused.focus({ preventScroll: true });
  }
}

function openDrawer() {
  const drawer = $("#cartDrawer");
  const overlay = $("#overlay");
  if (!drawer || !overlay) return;

  overlay.hidden = false;
  requestAnimationFrame(() => overlay.classList.add("show"));
  drawer.classList.add("open");
  drawer.setAttribute("aria-hidden", "false");
  $("#cartBtn")?.setAttribute("aria-expanded", "true");
  document.body.classList.add("no-scroll");

  setTimeout(() => $("#cartClose")?.focus({ preventScroll: true }), 220);
}

function closeDrawer() {
  const drawer = $("#cartDrawer");
  const overlay = $("#overlay");
  if (!drawer || !overlay) return;

  drawer.classList.remove("open");
  drawer.setAttribute("aria-hidden", "true");
  $("#cartBtn")?.setAttribute("aria-expanded", "false");

  overlay.classList.remove("show");
  setTimeout(() => { overlay.hidden = true; }, 420);

  if (!$(".modal.open")) document.body.classList.remove("no-scroll");
}

function openCheckout() {
  if (!detailedCart().length) {
    toast(t("toast.needItems"));
    return;
  }

  closeDrawer();

  $(".modal-checkout")?.classList.remove("is-success");

  const form = $("#checkoutForm");
  const success = $("#orderSuccess");
  if (form) {
    form.hidden = false;
    form.reset();
  }
  if (success) success.hidden = true;

  state.coupon = null;
  const msg = $("#couponMsg");
  if (msg) { msg.textContent = ""; msg.className = "coupon-msg"; }

  clearFieldErrors();
  updateOrderMini();
  updateCheckoutTotals();
  openModal("#checkoutModal");
}

function initFaq() {
  const items = $$(".faq-item");

  items.forEach(item => {
    const button = item.querySelector(".faq-q");
    const panel = item.querySelector(".faq-a");
    if (!button || !panel) return;

    button.addEventListener("click", () => {
      const isOpen = item.classList.contains("open");

      items.forEach(other => {
        if (other !== item && other.classList.contains("open")) {
          other.classList.remove("open");
          other.querySelector(".faq-q")?.setAttribute("aria-expanded", "false");
          const otherPanel = other.querySelector(".faq-a");
          if (otherPanel) otherPanel.style.maxHeight = "0px";
        }
      });

      item.classList.toggle("open", !isOpen);
      button.setAttribute("aria-expanded", String(!isOpen));
      panel.style.maxHeight = !isOpen ? panel.scrollHeight + "px" : "0px";
    });
  });

  window.addEventListener("resize", () => {
    $$(".faq-item.open .faq-a").forEach(panel => {
      panel.style.maxHeight = panel.scrollHeight + "px";
    });
  });
}

function initReveal() {
  const elements = $$(".reveal");
  if (!("IntersectionObserver" in window)) {
    elements.forEach(el => el.classList.add("in"));
    return;
  }

  const observer = new IntersectionObserver(entries => {
    entries.forEach(entry => {
      if (entry.isIntersecting) {
        entry.target.classList.add("in");
        observer.unobserve(entry.target);
      }
    });
  }, { threshold: 0.12, rootMargin: "0px 0px -60px 0px" });

  elements.forEach(el => observer.observe(el));
}

function initScrollSpy() {
  const sections = ["home", "collection", "maison", "support"]
    .map(id => document.getElementById(id))
    .filter(Boolean);
  const links = $$(".nav-link");

  const onScroll = () => {
    const header = $("#siteHeader");
    if (header) header.classList.toggle("scrolled", window.scrollY > 8);

    const offset = window.scrollY + (header ? header.offsetHeight : 76) + 120;
    let current = sections[0];

    sections.forEach(section => {
      if (section.offsetTop <= offset) current = section;
    });

    links.forEach(link => {
      const href = link.getAttribute("href");
      link.classList.toggle("is-active", href === "#" + current.id);
    });
  };

  window.addEventListener("scroll", onScroll, { passive: true });
  onScroll();
}

/* ============================================================
   15. INITIALISATION
   ============================================================ */
function init() {
  loadState();

  applyTheme(state.theme, false);
  applyLanguage(state.lang, { silent: true });
  setOwnerMode(state.owner);

  /* ---------- Thème ---------- */
  $("#themeBtn")?.addEventListener("click", () => {
    applyTheme(state.theme === "dark" ? "light" : "dark");
  });

  /* ---------- Langue ---------- */
  $("#langBtn")?.addEventListener("click", () => {
    applyLanguage(state.lang === "ar" ? "fr" : "ar");
  });

  /* ---------- Menu mobile ---------- */
  const menuBtn = $("#menuBtn");
  const mainNav = $("#mainNav");
  menuBtn?.addEventListener("click", () => {
    const open = mainNav.classList.toggle("open");
    menuBtn.setAttribute("aria-expanded", String(open));
  });
  $$(".nav-link").forEach(link => link.addEventListener("click", () => {
    mainNav?.classList.remove("open");
    menuBtn?.setAttribute("aria-expanded", "false");
  }));

  /* ---------- Panier : ouverture / fermeture ---------- */
  $("#cartBtn")?.addEventListener("click", openDrawer);
  $("#cartClose")?.addEventListener("click", closeDrawer);
  $("#continueBtn")?.addEventListener("click", closeDrawer);
  $("#overlay")?.addEventListener("click", closeDrawer);
  $("#checkoutBtn")?.addEventListener("click", openCheckout);

  /* ---------- Délégation de clics (produits, panier, chat) ---------- */
  document.addEventListener("click", event => {
    const addBtn = event.target.closest("[data-add]");
    if (addBtn) {
      event.preventDefault();
      addToCart(addBtn.getAttribute("data-add"), addBtn);
      return;
    }

    const delBtn = event.target.closest("[data-del]");
    if (delBtn) {
      event.preventDefault();
      deleteProduct(delBtn.getAttribute("data-del"));
      return;
    }

    const qtyBtn = event.target.closest("[data-qty]");
    if (qtyBtn) {
      event.preventDefault();
      changeQty(qtyBtn.getAttribute("data-qty"), Number(qtyBtn.getAttribute("data-delta")));
      return;
    }

    const removeBtn = event.target.closest("[data-remove]");
    if (removeBtn) {
      event.preventDefault();
      removeFromCart(removeBtn.getAttribute("data-remove"));
      return;
    }

    if (event.target.closest("[data-close-cart]")) {
      closeDrawer();
      return;
    }

    const closeBtn = event.target.closest("[data-close]");
    if (closeBtn) {
      event.preventDefault();
      closeModal("#" + closeBtn.getAttribute("data-close"));
      return;
    }

    const quickBtn = event.target.closest("[data-chat-quick]");
    if (quickBtn) {
      event.preventDefault();
      sendChatMessage(quickBtn.getAttribute("data-chat-quick"));
    }
  });

  /* ---------- Checkout ---------- */
  $("#checkoutForm")?.addEventListener("submit", handleCheckoutSubmit);
  $("#applyCoupon")?.addEventListener("click", applyCoupon);
  $("#couponInput")?.addEventListener("keydown", event => {
    if (event.key === "Enter") {
      event.preventDefault();
      applyCoupon();
    }
  });

  /* ---------- Espace propriétaire ---------- */
  $("#ownerOpen")?.addEventListener("click", openOwnerPanel);
  $("#ownerLoginForm")?.addEventListener("submit", handleOwnerLogin);
  $("#ownerForm")?.addEventListener("submit", handleOwnerAdd);
  $("#ownerImgInput")?.addEventListener("change", event => handleOwnerImage(event.target.files[0]));

  $("#ownerLogout")?.addEventListener("click", () => {
    setOwnerMode(false);
    closeModal("#ownerModal");
  });

  $("#ownerReset")?.addEventListener("click", () => {
    if (!window.confirm(t("owner.confirmReset"))) return;
    state.products = DEFAULT_PRODUCTS.map(p => ({ ...p }));
    state.cart = [];
    saveProducts();
    saveCart();
    renderProducts();
    renderOwnerList();
    renderCart();
  });

  /* ---------- Chat ---------- */
  const chatPanel = $("#chatPanel");
  const chatLauncher = $("#chatLauncher");

  const toggleChat = force => {
    const willOpen = typeof force === "boolean" ? force : !chatPanel.classList.contains("open");
    chatPanel.classList.toggle("open", willOpen);
    chatPanel.setAttribute("aria-hidden", String(!willOpen));
    chatLauncher.classList.toggle("is-open", willOpen);
    chatLauncher.setAttribute("aria-expanded", String(willOpen));
    if (willOpen) {
      renderChatGreeting();
      setTimeout(() => $("#chatInput")?.focus({ preventScroll: true }), 250);
    }
  };

  chatLauncher?.addEventListener("click", () => toggleChat());
  $("#chatClose")?.addEventListener("click", () => toggleChat(false));
  $("#chatForm")?.addEventListener("submit", event => {
    event.preventDefault();
    const input = $("#chatInput");
    if (!input) return;
    sendChatMessage(input.value);
    input.value = "";
  });

  /* ---------- Cookies ---------- */
  initCookies();
  $("#cookieAccept")?.addEventListener("click", () => saveConsent(true, true));
  $("#cookieReject")?.addEventListener("click", () => saveConsent(false, false));
  $("#cookieCustom")?.addEventListener("click", () => {
    const prefs = $("#cookiePrefs");
    const save = $("#cookieSave");
    if (!prefs || !save) return;
    prefs.hidden = false;
    save.hidden = false;
  });
  $("#cookieSave")?.addEventListener("click", () => {
    saveConsent($("#ckAnalytics")?.checked, $("#ckMarketing")?.checked);
  });

  /* ---------- Newsletter ---------- */
  $("#newsletterForm")?.addEventListener("submit", event => {
    event.preventDefault();
    const input = event.target.querySelector("input[type=email]");
    const valid = input && /^[^\s@]+@[^\s@]+\.[^\s@]{2,}$/.test(input.value.trim());
    if (!valid) {
      toast(t("toast.newsBad"));
      input?.focus();
      return;
    }
    toast(t("toast.newsOk"));
    event.target.reset();
  });

  /* ---------- Accordéon FAQ ---------- */
  initFaq();

  /* ---------- Reveal + scroll ---------- */
  initReveal();
  initScrollSpy();

  /* ---------- Clavier ---------- */
  document.addEventListener("keydown", event => {
    if (event.key === "Escape") {
      const modal = $(".modal.open");
      if (modal) {
        closeModal(modal);
        return;
      }
      if ($("#cartDrawer")?.classList.contains("open")) {
        closeDrawer();
        return;
      }
      if (chatPanel?.classList.contains("open")) toggleChat(false);
    }

    /* Piège de focus dans les modales */
    if (event.key === "Tab") {
      const modal = $(".modal.open");
      if (!modal) return;
      const focusables = $$('a[href], button:not([disabled]), input:not([disabled]), textarea, select, [tabindex]:not([tabindex="-1"])', modal)
        .filter(el => el.offsetParent !== null);
      if (!focusables.length) return;
      const first = focusables[0];
      const last = focusables[focusables.length - 1];
      if (event.shiftKey && document.activeElement === first) {
        event.preventDefault();
        last.focus();
      } else if (!event.shiftKey && document.activeElement === last) {
        event.preventDefault();
        first.focus();
      }
    }
  });

  /* ---------- Raccourci propriétaire : Ctrl + Shift + O ---------- */
  document.addEventListener("keydown", event => {
    if (event.ctrlKey && event.shiftKey && event.key.toLowerCase() === "o") {
      event.preventDefault();
      openOwnerPanel();
    }
  });
}

/* Le script est chargé en fin de <body> : le DOM est prêt. */
init();
