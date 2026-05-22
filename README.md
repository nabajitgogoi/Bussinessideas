```html
<!DOCTYPE html>
<html lang="en" class="scroll-smooth">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>UdyogNiti | Discover & Publish Profitable Business Ideas</title>
  
  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>
  
  <!-- Google Fonts -->
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Hind:wght@400;500;600;700&family=Outfit:wght@300;400;500;600;700;800&display=swap" rel="stylesheet">
  
  <!-- FontAwesome Icons -->
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
  
  <!-- React & Babel -->
  <script src="https://unpkg.com/react@18/umd/react.production.min.js" crossorigin></script>
  <script src="https://unpkg.com/react-dom@18/umd/react-dom.production.min.js" crossorigin></script>
  <script src="https://unpkg.com/@babel/standalone/babel.min.js"></script>

  <script>
    tailwind.config = {
      darkMode: 'class',
      theme: {
        extend: {
          fontFamily: {
            sans: ['Outfit', 'Hind', 'sans-serif'],
          },
          colors: {
            brand: {
              50: '#f5f3ff',
              100: '#ede9fe',
              500: '#6366f1',
              600: '#4f46e5',
              700: '#4338ca',
              900: '#312e81',
              accent: '#f59e0b',
            }
          }
        }
      }
    }
  </script>
  <style>
    /* Premium custom scrollbar */
    ::-webkit-scrollbar {
      width: 8px;
    }
    ::-webkit-scrollbar-track {
      background: #0f172a;
    }
    ::-webkit-scrollbar-thumb {
      background: #4f46e5;
      border-radius: 4px;
    }
    ::-webkit-scrollbar-thumb:hover {
      background: #6366f1;
    }
    .mesh-gradient {
      background-image: radial-gradient(at 0% 0%, rgba(99, 102, 241, 0.15) 0px, transparent 50%),
                        radial-gradient(at 50% 0%, rgba(139, 92, 246, 0.1) 0px, transparent 50%),
                        radial-gradient(at 100% 0%, rgba(245, 158, 11, 0.08) 0px, transparent 50%);
    }
  </style>
</head>
<body class="bg-slate-50 dark:bg-slate-950 text-slate-800 dark:text-slate-100 min-h-screen transition-colors duration-300 font-sans">
  <div id="root"></div>

  <script type="text/babel">
    const { useState, useEffect, useMemo, useRef } = React;

    // Detailed localization dictionary for English and Hindi
    const translations = {
      en: {
        navHome: "Home",
        navIdeas: "Business Ideas",
        navCategories: "Categories",
        navWebinars: "Webinars",
        navAbout: "About Us",
        navContact: "Contact",
        navAdmin: "Admin Console",
        heroTitle: "Ignite Your Entrepreneurial Journey",
        heroSubtitle: "Explore premium high-profit, low-investment startup strategies curated daily. Easily transition from conceptualization to stable profit margins.",
        heroBadge: "🔥 India's Ultimate Bilingual Business Hub",
        searchPlaceholder: "Search high-profit ideas (e.g. AI, Organic, Village, Solar)...",
        viewAll: "View All Ideas",
        investment: "Investment Required",
        profitMargin: "Profit Margin",
        difficulty: "Setup Complexity",
        readMore: "View Complete Strategy Blueprint",
        successStories: "Founder Success Stories",
        successSubtitle: "See how passionate individuals launched multi-million enterprises using our blueprints.",
        webinarTitle: "Live & Recorded Masterclasses",
        webinarSubtitle: "Learn scaling, branding, and government business loan structures directly from veterans.",
        joinWebinar: "Book Virtual Seat",
        countdownText: "Webinar starts in:",
        contactTitle: "Connect With Our Strategy Advisors",
        contactSubtitle: "Do you have questions about custom business permits, licensing, or loans? Message us.",
        fullName: "Full Name",
        email: "Email Address",
        phone: "WhatsApp Contact Number",
        message: "Describe your entrepreneurial vision...",
        sendMessage: "Submit Consultation Request",
        faqTitle: "Frequently Asked Business Licensing & Launch Questions",
        faqSubtitle: "We explain legalities, GST, startup setups, and micro-loan requirements clearly.",
        newsletterTitle: "Get High-Margin Ideas Instantly",
        newsletterSubtitle: "Join 18,500+ daily readers. No spam. Only hyper-detailed step-by-step business guides.",
        newsletterBtn: "Subscribe Blueprint Alert",
        adminTitle: "Secure Publisher Hub",
        adminSubtitle: "Deploy, modify, or archive business strategies across Hindi and English in real-time.",
        addIdeaBtn: "Create New Idea Card",
        edit: "Edit Strategy",
        delete: "Delete Card",
        cancel: "Discard",
        save: "Publish & Go Live",
        whatsappMsg: "Hi UdyogNiti, I am looking to start a new business and need consulting. Can you guide me?",
        footerCredit: "© 2026 UdyogNiti Inc. Empanelled under Startup-India support channels.",
        phoneNum: "8822116718",
        categoriesLabel: "Strategic Verticals",
        featuredLabel: "Premium Featured Blueprints",
        trendingLabel: "Currently Trending Across India",
        allCategories: "All Verticals",
        low: "Low",
        medium: "Medium",
        high: "High",
        easy: "Easy",
        moderate: "Moderate",
        hard: "Expert",
        setupGuide: "Complete Step-By-Step Startup Guide",
        marketingStrategy: "Target Market & Customer Acquisition Strategy",
        financialProjections: "Setup Cost, Raw Materials & ROI Model",
        adminLoginLabel: "Admin Access Login"
      },
      hi: {
        navHome: "मुख्य पृष्ठ",
        navIdeas: "व्यवसाय विचार",
        navCategories: "श्रेणियाँ",
        navWebinars: "वेबिनार",
        navAbout: "हमारे बारे में",
        navContact: "संपर्क करें",
        navAdmin: "एडमिन कंसोल",
        heroTitle: "अपनी उद्यमशीलता की यात्रा को नई उड़ान दें",
        heroSubtitle: "प्रतिदिन तैयार किए गए प्रीमियम उच्च-लाभ, कम-निवेश वाले स्टार्टअप विचारों का अन्वेषण करें। विचार से मुनाफे तक का सफर आसान बनाएं।",
        heroBadge: "🔥 भारत का सर्वश्रेष्ठ द्विभाषी व्यापार हब",
        searchPlaceholder: "उच्च मुनाफे वाले विचार खोजें (जैसे- एआई, जैविक, गांव, सोलर)...",
        viewAll: "सभी व्यवसाय विचार देखें",
        investment: "आवश्यक निवेश",
        profitMargin: "अनुमानित मुनाफा",
        difficulty: "शुरुआती जटिलता",
        readMore: "पूर्ण रणनीति ब्लूप्रिंट देखें",
        successStories: "सफल उद्यमियों की कहानियाँ",
        successSubtitle: "देखें कैसे आम लोगों ने हमारे ब्लूप्रिंट्स का उपयोग करके बहु-करोड़ी व्यवसायों की स्थापना की।",
        webinarTitle: "लाइव और रिकॉर्डेड मास्टरक्लास",
        webinarSubtitle: "दिग्गजों से सीधे बिजनेस स्केलिंग, ब्रांडिंग और सरकारी ऋण संरचनाओं के बारे में सीखें।",
        joinWebinar: "वर्चुअल सीट बुक करें",
        countdownText: "वेबिनार शुरू होने का समय:",
        contactTitle: "हमारे व्यापार सलाहकारों से जुड़ें",
        contactSubtitle: "क्या आपके पास कस्टम लाइसेंसिंग, जीएसटी या सरकारी ऋणों को लेकर कोई प्रश्न हैं? हमें संदेश भेजें।",
        fullName: "पूरा नाम",
        email: "ईमेल एड्रेस",
        phone: "व्हाट्सएप कांटेक्ट नंबर",
        message: "अपनी व्यापारिक योजना का विवरण दें...",
        sendMessage: "परामर्श अनुरोध सबमिट करें",
        faqTitle: "व्यवसाय लाइसेंसिंग और लॉन्चिंग से जुड़े महत्वपूर्ण प्रश्न",
        faqSubtitle: "हम कानूनी पहलुओं, जीएसटी, स्टार्टअप सेटअप और सूक्ष्म-ऋण आवश्यकताओं को विस्तार से समझाते हैं।",
        newsletterTitle: "हाई-मार्जिन विचार सीधे ईमेल पर पाएं",
        newsletterSubtitle: "18,500+ पाठकों में शामिल हों। कोई स्पैम नहीं। केवल विस्तृत स्टेप-बाय-स्टेप बिजनेस गाइड्स।",
        newsletterBtn: "ब्लूप्रिंट अलर्ट सब्सक्राइब करें",
        adminTitle: "सुरक्षित प्रकाशक हब",
        adminSubtitle: "वास्तविक समय में हिंदी और अंग्रेजी दोनों भाषाओं में व्यापारिक रणनीतियों को जोड़ें या बदलें।",
        addIdeaBtn: "नया बिजनेस आइडिया जोड़ें",
        edit: "रणनीति संपादित करें",
        delete: "हटाएं",
        cancel: "रद्द करें",
        save: "प्रकाशित करें",
        whatsappMsg: "नमस्ते उद्योगनीति, मैं एक नया व्यवसाय शुरू करना चाहता हूँ और सलाह की आवश्यकता है। कृपया मार्गदर्शन करें।",
        footerCredit: "© 2026 उद्योगनीति इंक. स्टार्टअप-इंडिया सहायता चैनलों के तहत सूचीबद्ध।",
        phoneNum: "8822116718",
        categoriesLabel: "रणनीतिक श्रेणियां",
        featuredLabel: "प्रीमियम विशिष्ट ब्लूप्रिंट",
        trendingLabel: "पूरे भारत में वर्तमान में ट्रेंडिंग",
        allCategories: "सभी श्रेणियां",
        low: "कम",
        medium: "मध्यम",
        high: "उच्च",
        easy: "सरल",
        moderate: "सामान्य",
        hard: "कठिन (विशेषज्ञ)",
        setupGuide: "चरण-दर-चरण संपूर्ण स्टार्टअप गाइड",
        marketingStrategy: "लक्षित बाजार और ग्राहक प्राप्ति रणनीति",
        financialProjections: "लागत, कच्चा माल और आरओआई मॉडल",
        adminLoginLabel: "एडमिन लॉगिन"
      }
    };

    // Beautiful default initial datasets spanning all requested segments
    const initialBusinessIdeas = [
      {
        id: "idea-1",
        titleEn: "Micro-SaaS & AI Workflow Agency",
        titleHi: "माइक्रो-सास और एआई वर्कफ़्लो एजेंसी",
        category: "ai",
        isTrending: true,
        isFeatured: true,
        investmentEn: "₹45,000 - ₹1.2 Lakh",
        investmentHi: "₹45,000 - ₹1.2 लाख",
        investmentLevel: "low",
        profitEn: "60% - 80% Margin",
        profitHi: "60% - 80% शुद्ध मुनाफा",
        difficulty: "moderate",
        descEn: "Build automated tools and content pipelines for medium enterprises using AI APIs. Requires high logic-skills, minimal physical infrastructure.",
        descHi: "एआई एपीआई का उपयोग करके मध्यम उद्यमों के लिए स्वचालित उपकरण और सामग्री पाइपलाइन बनाएं। उच्च तार्किक कौशल और न्यूनतम भौतिक बुनियादी ढांचे की आवश्यकता होती है।",
        tagsEn: ["AI Automation", "Software", "Zero-Office"],
        tagsHi: ["एआई स्वचालन", "सॉफ्टवेयर", "रिमोट बिजनेस"],
        setupEn: "1. Learn low-code tools like Make.com, n8n, and OpenAI API integrations.\n2. Design standard workflow templates (e.g. Auto-posting, customer support agent).\n3. Pitch to local e-commerce stores, real estate agents and consultants.\n4. Build recurring subscription support retainer models.",
        setupHi: "1. Make.com, n8n और OpenAI API इंटीग्रेशन जैसे नो-कोड टूल्स सीखें।\n2. मानक वर्कफ़्लो टेम्प्लेट (जैसे ऑटो-पोस्टिंग, ग्राहक सहायता एजेंट) डिज़ाइन करें।\n3. स्थानीय ई-कॉमर्स स्टोर्स, रियल एस्टेट एजेंटों और सलाहकारों से संपर्क करें।\n4. आवर्ती सदस्यता सहायता रिटेनर मॉडल विकसित करें।",
        marketingEn: "Utilize LinkedIn personal branding. Post short video case studies showcasing manual tasks automated to save businesses 20 hours a week.",
        marketingHi: "लिंक्डइन पर्सनल ब्रांडिंग का उपयोग करें। व्यवसायों के प्रति सप्ताह 20 घंटे बचाने वाले स्वचालन का लघु वीडियो केस स्टडी पोस्ट करें।",
        financialEn: "Initial costs involve subscription tools (~₹8,000/mo), computer, fast internet, and marketing campaigns. Profit realization occurs from Month 2.",
        financialHi: "शुरुआती लागतों में सब्सक्रिप्शन टूल्स (~₹8,000/माह), कंप्यूटर, तेज़ इंटरनेट और मार्केटिंग अभियान शामिल हैं। महीना 2 से शुद्ध लाभ शुरू।",
        views: 3421
      },
      {
        id: "idea-2",
        titleEn: "Cold Pressed Oil Extraction Unit",
        titleHi: "कोल्ड प्रेस्ड ऑयल (लकड़ी घाणी) यूनिट",
        category: "village",
        isTrending: true,
        isFeatured: true,
        investmentEn: "₹1.5 Lakh - ₹3.5 Lakh",
        investmentHi: "₹1.5 लाख - ₹3.5 लाख",
        investmentLevel: "medium",
        profitEn: "35% - 45% Margin",
        profitHi: "35% - 45% शुद्ध मुनाफा",
        difficulty: "easy",
        descEn: "Establish a traditional cold press (lakdi ghani) oil mill extraction unit in sub-urban/rural centers focusing on highly pure mustard, groundnut, and sesame oils.",
        descHi: "शुद्ध सरसों, मूंगफली और तिल के तेलों पर ध्यान केंद्रित करते हुए अर्ध-शहरी/ग्रामीण केंद्रों में पारंपरिक कोल्ड प्रेस (लकड़ी घाणी) तेल मिल निष्कर्षण इकाई स्थापित करें।",
        tagsEn: ["Organic Food", "Agriculture", "Eco-friendly"],
        tagsHi: ["ऑर्गेनिक फूड", "कृषि", "पर्यावरण अनुकूल"],
        setupEn: "1. Lease a clean 200 sq ft room with proper ventilation.\n2. Acquire semi-automated wood ghani extraction machinery (approx ₹1.2 Lakhs).\n3. Source premium raw seeds directly from farmer yields to reduce costs.\n4. Secure FSSAI registration and appropriate local panchayat permits.",
        setupHi: "1. उचित वेंटिलेशन के साथ 200 वर्ग फुट का स्वच्छ कमरा पट्टे पर लें।\n2. अर्ध-स्वचालित लकड़ी घाणी निष्कर्षण मशीनरी खरीदें (लगभग ₹1.2 लाख)।\n3. लागत कम करने के लिए सीधे किसान की उपज से प्रीमियम बीज प्राप्त करें।\n4. FSSAI पंजीकरण और उपयुक्त स्थानीय पंचायत परमिट सुरक्षित करें।",
        marketingEn: "Target local residential communities via WhatsApp groups and free direct doorstep delivery. Highlight natural health benefits over refined oils.",
        marketingHi: "व्हाट्सएप ग्रुपों और मुफ्त डायरेक्ट डोरस्टेप डिलीवरी के माध्यम से स्थानीय आवासीय सोसायटियों को लक्षित करें। रिफाइंड तेलों की तुलना में प्राकृतिक स्वास्थ्य लाभों को उजागर करें।",
        financialEn: "Raw materials (seeds) and electricity account for 60% of ongoing operational costs. Machine payoff happens normally inside 8 months of full operations.",
        financialHi: "कच्चा माल (बीज) और बिजली परिचालन लागत का 60% हिस्सा हैं। मशीन का निवेश आम तौर पर पूर्ण संचालन के 8 महीनों के भीतर वसूल हो जाता है।",
        views: 1890
      },
      {
        id: "idea-3",
        titleEn: "Hyperlocal Student Campus Logistics",
        titleHi: "हाइपरलोकल कैंपस लॉजिस्टिक्स (छात्रों के लिए)",
        category: "student",
        isTrending: false,
        isFeatured: true,
        investmentEn: "₹10,000 - ₹30,000",
        investmentHi: "₹10,000 - ₹30,000",
        investmentLevel: "low",
        profitEn: "50% - 70% Margin",
        profitHi: "50% - 70% शुद्ध मुनाफा",
        difficulty: "easy",
        descEn: "Launch an on-campus rapid delivery app or chat channel catering to hostel laundry, late-night food deliveries, photocopies, and stationaries.",
        descHi: "हॉस्टल लॉन्ड्री, लेट-नाइट फूड डिलीवरी, फोटोकॉपी और स्टेशनरी की जरूरतों को पूरा करने के लिए कैंपस में रैपिड डिलीवरी ऐप या चैट चैनल लॉन्च करें।",
        tagsEn: ["Campus Startup", "Zero Inventory", "High Speed"],
        tagsHi: ["कैंपस स्टार्टअप", "जीरो इन्वेंटरी", "तेज़ सर्विस"],
        setupEn: "1. Partner with off-campus print shops, restaurants and laundries for discounts.\n2. Set up a simple unified WhatsApp Business API or custom Telegram bot.\n3. Recruit student delivery peers operating on shifts.\n4. Launch during university peak session exam months.",
        setupHi: "1. छूट के लिए कैंपस से बाहर की प्रिंट दुकानों, रेस्तरां और लॉन्ड्री के साथ साझेदारी करें।\n2. एक सरल एकीकृत व्हाट्सएप बिजनेस एपीआई या टेलीग्राम बॉट सेट करें।\n3. शिफ्ट में काम करने वाले छात्र सहयोगियों को काम पर रखें।\n4. विश्वविद्यालय के परीक्षा वाले महीनों के दौरान लॉन्च करें।",
        marketingEn: "Run engaging memes on campus community Instagram accounts, and distribute unique referral discounts inside campus student unions.",
        marketingHi: "कैंपस कम्युनिटी इंस्टाग्राम अकाउंट्स पर मजेदार मीम्स चलाएं और छात्र संघों के बीच विशेष रेफरल डिस्काउंट कूपन वितरित करें।",
        financialEn: "No massive overheads. Main investments are dedicated smartphone setups and robust thermal carrying bags. High margins with scale.",
        financialHi: "कोई बड़ा खर्च नहीं है। मुख्य निवेश केवल स्मार्टफोन और मजबूत थर्मल बैग का है। वॉल्यूम बढ़ने पर शानदार मार्जिन।",
        views: 5210
      },
      {
        id: "idea-4",
        titleEn: "Homegrown Handmade Premium Soaps",
        titleHi: "हैंडमेड प्रीमियम आर्गेनिक साबुन निर्माण",
        category: "women",
        isTrending: true,
        isFeatured: false,
        investmentEn: "₹20,000 - ₹50,000",
        investmentHi: "₹20,000 - ₹50,000",
        investmentLevel: "low",
        profitEn: "45% - 55% Margin",
        profitHi: "45% - 55% शुद्ध मुनाफा",
        difficulty: "easy",
        descEn: "Create luxury organic, chemical-free, charcoal, and essential oil-infused bath soaps at home. High visual appeal yields immense premium gift sales.",
        descHi: "घर पर ही लक्जरी जैविक, रसायन मुक्त, चारकोल और एसेंशियल ऑयल से युक्त हर्बल साबुन बनाएं। इनका आकर्षक स्वरूप उपहार देने के लिए बहुत लोकप्रिय है।",
        tagsEn: ["Boutique Craft", "Home Studio", "Women Led"],
        tagsHi: ["हैंडमेड आर्ट", "होम स्टूडियो", "महिला सशक्तिकरण"],
        setupEn: "1. Take a basic organic saponification course online or via specialized training guides.\n2. Secure skin-safe ingredients like goat milk, shea butter, essential fragrances.\n3. Purchase creative silicone soap molds and eco-friendly packaging materials.\n4. Obtain cosmetics clinical validation and list on marketplaces.",
        setupHi: "1. ऑनलाइन या विशेष प्रशिक्षण गाइडों के माध्यम से एक बुनियादी जैविक साबुनीकरण कोर्स करें।\n2. बकरी का दूध, शिया बटर, आवश्यक सुगंध जैसी त्वचा-सुरक्षित सामग्री प्राप्त करें।\n3. सुंदर सिलिकॉन साबुन मोल्ड और पर्यावरण के अनुकूल पैकेजिंग सामग्री खरीदें।\n4. सौंदर्य प्रसाधन नैदानिक सत्यापन प्राप्त करें और विभिन्न ऑनलाइन बाजारों पर सूचीबद्ध करें।",
        marketingEn: "Focus heavily on Instagram Reels. Create satisfying cutting videos of soap loaves and aesthetic packaging tutorials to amass high organic virality.",
        marketingHi: "इंस्टाग्राम रील्स पर विशेष ध्यान दें। साबुन को काटने और कलात्मक पैकेजिंग के शानदार वीडियो बनाएं जिससे बहुत तेजी से ऑर्गेनिक रीच मिलेगी।",
        financialEn: "Raw materials cost is low per unit. Margins can exceed 150% if marketed as premium eco-friendly gift hampers for corporate networks.",
        financialHi: "कच्चे माल की लागत प्रति इकाई बहुत कम है। यदि कॉर्पोरेट नेटवर्कों के लिए प्रीमियम इको-फ्रेंडली उपहार सेट के रूप में बेचा जाए तो मार्जिन 150% से अधिक हो सकता है।",
        views: 2980
      },
      {
        id: "idea-5",
        titleEn: "Smart EV Two-Wheeler Charging Hubs",
        titleHi: "स्मार्ट ईवी टू-व्हीलर चार्जिंग हब",
        category: "franchise",
        isTrending: true,
        isFeatured: true,
        investmentEn: "₹3 Lakh - ₹6 Lakh",
        investmentHi: "₹3 लाख - ₹6 लाख",
        investmentLevel: "high",
        profitEn: "25% - 35% Margin",
        profitHi: "25% - 35% शुद्ध मुनाफा",
        difficulty: "hard",
        descEn: "Partner with energy companies to lease public spaces near metro stations, parks, and malls to deploy app-enabled smart fast-chargers.",
        descHi: "मेट्रो स्टेशनों, पार्कों और मॉल के पास खाली जगहों को लीज पर लेकर ऐप-सक्षम स्मार्ट फास्ट-चार्जर तैनात करने के लिए ऊर्जा कंपनियों के साथ साझेदारी करें।",
        tagsEn: ["Green tech", "Franchise", "Real Estate-Backed"],
        tagsHi: ["ग्रीन टेक", "फ्रेंचाइजी", "रियल एस्टेट आधारित"],
        setupEn: "1. Audit localized spots with high density EV registrations and gig worker riders.\n2. Secure landlord commercial electricity sub-station access agreements.\n3. Install branded chargers (such as Tata Power, Ather or Bolt partner units).\n4. Monetize parking fees along with electric utility margins.",
        setupHi: "1. उच्च घनत्व वाले ईवी पंजीकरण और डिलीवरी राइडर्स वाले क्षेत्रों का ऑडिट करें।\n2. मकान मालिक से व्यावसायिक बिजली सब-स्टेशन पहुंच समझौता प्राप्त करें।\n3. ब्रांडेड चार्जर (जैसे टाटा पावर, एथर या बोल्ट पार्टनर यूनिट) स्थापित करें।\n4. बिजली के मार्जिन के साथ-साथ पार्किंग शुल्क से कमाई करें।",
        marketingEn: "Onboard logistics aggregators (Zomato/Swiggy delivery hubs) for exclusive discounted fleet charging memberships.",
        marketingHi: "विशेष छूट वाली फ्लीट चार्जिंग मेंबरशिप के लिए लॉजिस्टिक्स एग्रीगेटर्स (ज़ोमैटो/स्विगी डिलीवरी हब) को ऑनबोर्ड करें।",
        financialEn: "High upfront capital required for hardware and electrical installations. Stable recurrent income stream secured with multi-year leases.",
        financialHi: "हार्डवेयर और इलेक्ट्रिकल इंस्टॉलेशन के लिए उच्च अग्रिम पूंजी की आवश्यकता होती है। बहु-वर्षीय लीज के साथ स्थिर आवर्ती आय स्ट्रीम सुरक्षित।",
        views: 4531
      },
      {
        id: "idea-6",
        titleEn: "Solar Irrigation System Distribution",
        titleHi: "सोलर सिंचाई प्रणाली वितरण व स्थापना",
        category: "online",
        isTrending: false,
        isFeatured: false,
        investmentEn: "₹1 Lakh - ₹3 Lakh",
        investmentHi: "₹1 लाख - ₹3 लाख",
        investmentLevel: "medium",
        profitEn: "20% - 30% Margin",
        profitHi: "20% - 30% शुद्ध मुनाफा",
        difficulty: "moderate",
        descEn: "Help rural farming communities transition to solar-powered borewells. Act as an official sales agent and setup team with low structural holding cost.",
        descHi: "ग्रामीण कृषि समुदायों को सौर-संचालित बोरवेल में बदलने में मदद करें। कम लागत में आधिकारिक बिक्री एजेंट और इंस्टॉलेशन टीम के रूप में कार्य करें।",
        tagsEn: ["Clean Tech", "Rural Distribution", "Agri-Tech"],
        tagsHi: ["क्लीन टेक", "ग्रामीण वितरण", "एग्री-टेक"],
        setupEn: "1. Build tie-ups with leading solar pump manufacturers and subsidy schemes.\n2. Create an online/WhatsApp query portal detailing cost benefits.\n3. Onboard rural micro-influencers and village heads to generate high trust.\n4. Provide post-install servicing maintenance agreements.",
        setupHi: "1. प्रमुख सोलर पंप निर्माताओं और सब्सिडी योजनाओं के साथ गठजोड़ करें।\n2. लागत लाभों का विवरण देने वाला एक ऑनलाइन/व्हाट्सएप पूछताछ पोर्टल बनाएं।\n3. उच्च विश्वास उत्पन्न करने के लिए ग्रामीण सूक्ष्म-प्रभावकों और ग्राम प्रधानों को ऑनबोर्ड करें।\n4. स्थापना के बाद रख-रखाव सेवा समझौते प्रदान करें।",
        marketingEn: "Conduct live product demonstrations in local markets during weekly mandis. Distribute local pamphlets in regional language.",
        marketingHi: "साप्ताहिक मंडियों के दौरान स्थानीय बाजारों में लाइव उत्पाद प्रदर्शन आयोजित करें। क्षेत्रीय भाषा में स्थानीय पंपलेट वितरित करें।",
        financialEn: "Low initial inventory required. Order machines directly from manufacturing plants only after securing partial downpayments from farmers.",
        financialHi: "कम शुरुआती इन्वेंट्री की आवश्यकता। किसानों से आंशिक अग्रिम भुगतान प्राप्त करने के बाद ही सीधे विनिर्माण संयंत्रों से मशीनें ऑर्डर करें।",
        views: 2190
      }
    ];

    const initialWebinars = [
      {
        id: "webinar-1",
        titleEn: "Micro-SaaS & AI Agency Blueprint: ₹0 to ₹3 Lakhs/Mo",
        titleHi: "माइक्रो-सास और एआई एजेंसी ब्लूप्रिंट: ₹0 से ₹3 लाख/माह",
        speaker: "Rajeev Singhania (AI Architect & SaaS Founder)",
        date: "May 30, 2026",
        time: "6:00 PM IST",
        type: "Live",
        registered: 412,
        duration: "90 Mins",
        link: "#",
        timerSeconds: 691200 // Mock time remaining in seconds (~8 days)
      },
      {
        id: "webinar-2",
        titleEn: "Government Subsidies, Mudra Loans & MSME Licenses Decoded",
        titleHi: "सरकारी सब्सिडी, मुद्रा ऋण और एमएसएमई लाइसेंस की पूरी जानकारी",
        speaker: "Kiran Dev, Ex-Banker & MSME Consultant",
        date: "June 05, 2026",
        time: "4:00 PM IST",
        type: "Live",
        registered: 780,
        duration: "120 Mins",
        link: "#",
        timerSeconds: 1209600 // (~14 days)
      },
      {
        id: "webinar-3",
        titleEn: "Organic Wood-Ghani Food Brands Launch Case Study",
        titleHi: "जैविक लकड़ी-घाणी खाद्य ब्रांड शुरू करने की केस स्टडी",
        speaker: "Priya Sharma, Founder of PureOils India",
        date: "Recorded Masterclass",
        time: "Instant Access",
        type: "Recorded",
        registered: 1890,
        duration: "75 Mins",
        link: "#",
        timerSeconds: 0
      }
    ];

    const initialSuccessStories = [
      {
        nameEn: "Harish & Suresh Meena",
        nameHi: "हरीश और सुरेश मीणा",
        businessEn: "Meena Cold-Pressed Mills (Village Oils)",
        businessHi: "मीणा कोल्ड-प्रेस्ड मिल्स (विलेज ऑयल्स)",
        locationEn: "Dausa, Rajasthan",
        locationHi: "दौसा, राजस्थान",
        storyEn: "Started with a single lakdi-ghani machine in their village after studying our Blueprint. Today they supply to 400+ homes across Jaipur, booking ₹3.2 Lakhs in monthly recurring profits.",
        storyHi: "हमारे ब्लूप्रिंट का अध्ययन करने के बाद अपने गांव में एक ही लकड़ी-घाणी मशीन के साथ शुरुआत की। आज वे जयपुर के 400+ घरों में आपूर्ति करते हैं, और ₹3.2 लाख मासिक आवर्ती मुनाफा कमा रहे हैं।",
        image: "https://images.unsplash.com/photo-1507003211169-0a1dd7228f2d?auto=format&fit=crop&q=80&w=200"
      },
      {
        nameEn: "Ananya Kapoor",
        nameHi: "अनन्या कपूर",
        businessEn: "Scented Heaven Organic Cosmetics",
        businessHi: "सेंटेड हेवन ऑर्गेनिक कॉस्मेटिक्स",
        locationEn: "Indore, MP",
        locationHi: "इंदौर, मध्य प्रदेश",
        storyEn: "Turned a tiny hobby kitchen into a nationwide gifting supplier. Registered 12,000+ orders during Diwali corporate procurement season entirely via Instagram organic campaigns.",
        storyHi: "एक छोटी सी घरेलू रसोई को देशव्यापी उपहार प्रदाता कंपनी में बदल दिया। पूरी तरह से इंस्टाग्राम ऑर्गेनिक अभियानों के माध्यम से दिवाली सीजन के दौरान 12,000+ ऑर्डर प्राप्त किए।",
        image: "https://images.unsplash.com/photo-1544005313-94ddf0286df2?auto=format&fit=crop&q=80&w=200"
      }
    ];

    const initialFaqs = [
      {
        qEn: "How much investment do I need to start a village-based manufacturing unit?",
        qHi: "गांव आधारित विनिर्माण इकाई शुरू करने के लिए मुझे कितने निवेश की आवश्यकता है?",
        aEn: "Most micro-manufacturing setups like organic oils, spice blending, or packaging units can be initiated with a basic equipment outlay ranging from ₹1.5 Lakhs to ₹3.5 Lakhs. Many are highly eligible for central Mudra Loan allocations.",
        aHi: "जैविक तेल, मसाला मिश्रण या पैकेजिंग इकाइयों जैसे अधिकांश सूक्ष्म-विनिर्माण सेटअप ₹1.5 लाख से ₹3.5 लाख तक के बुनियादी उपकरणों के साथ शुरू किए जा सकते हैं। ये सभी सरकारी मुद्रा ऋण योजनाओं के लिए पात्र हैं।"
      },
      {
        qEn: "What are the core legal permits required for micro businesses in India?",
        qHi: "भारत में सूक्ष्म व्यवसायों के लिए आवश्यक बुनियादी कानूनी परमिट क्या हैं?",
        aEn: "You fundamentally need an MSME Udyam Registration (free of cost), a GST Number if inter-state or crossing threshold limits, and an FSSAI License if handling food consumables. Local municipal trade licenses apply depending on region.",
        aHi: "आपको मुख्य रूप से एक एमएसएमई उद्यम पंजीकरण (नि:शुल्क), अंतर-राज्यीय बिक्री या सीमा पार करने के लिए जीएसटी नंबर, और खाद्य पदार्थों के लिए एफएसएसएआई लाइसेंस की आवश्यकता होती है। स्थानीय नगर पालिका ट्रेड लाइसेंस भी लागू होते हैं।"
      },
      {
        qEn: "Can I manage UdyogNiti publish lists on mobile without technical coding knowledge?",
        qHi: "क्या मैं कोडिंग ज्ञान के बिना मोबाइल पर उद्योगनीति की प्रकाशन सूची प्रबंधित कर सकता हूँ?",
        aEn: "Absolutely! The Admin Console built directly into this system is 100% responsive. You can add, edit, or eliminate strategy cards using straightforward form screens on any phone instantly.",
        aHi: "बिल्कुल! इस प्रणाली में निर्मित एडमिन कंसोल 100% रिस्पॉन्सिव है। आप किसी भी फोन पर सीधे फॉर्म स्क्रीन का उपयोग करके तुरंत स्ट्रेटेजी कार्ड जोड़ सकते हैं, संपादित कर सकते हैं या हटा सकते हैं।"
      }
    ];

    function App() {
      // Core State
      const [ideas, setIdeas] = useState(() => {
        const stored = localStorage.getItem("udyogniti_ideas");
        return stored ? JSON.parse(stored) : initialBusinessIdeas;
      });
      const [webinars, setWebinars] = useState(initialWebinars);
      const [lang, setLang] = useState('en');
      const [theme, setTheme] = useState('dark');
      const [currentTab, setCurrentTab] = useState('home'); // home | ideas | webinars | contact | admin
      const [searchQuery, setSearchQuery] = useState('');
      const [selectedCategory, setSelectedCategory] = useState('all');
      const [selectedInvestment, setSelectedInvestment] = useState('all');
      
      // Modal State
      const [selectedIdeaDetail, setSelectedIdeaDetail] = useState(null);
      const [adminPassword, setAdminPassword] = useState('');
      const [isAdminAuthenticated, setIsAdminAuthenticated] = useState(false);
      const [isAddingOrEditing, setIsAddingOrEditing] = useState(false);
      const [editIdeaModel, setEditIdeaModel] = useState(null); // stores the idea being edited/added
      
      // Form Input states (Admin and User queries)
      const [newsletterEmail, setNewsletterEmail] = useState('');
      const [contactForm, setContactForm] = useState({ name: '', email: '', phone: '', msg: '' });
      const [webinarReg, setWebinarReg] = useState({ show: false, webinarTitle: '', name: '', email: '', phone: '' });
      
      // Dynamic Toast Alert
      const [toast, setToast] = useState({ show: false, message: '', type: 'success' });

      // Save ideas to local state simulated backup
      useEffect(() => {
        localStorage.setItem("udyogniti_ideas", JSON.stringify(ideas));
      }, [ideas]);

      // Apply light/dark classes dynamically to root DOM elements
      useEffect(() => {
        const root = window.document.documentElement;
        if (theme === 'dark') {
          root.classList.add('dark');
        } else {
          root.classList.remove('dark');
        }
      }, [theme]);

      // Handle custom toasts without alert()
      const triggerToast = (msg, type = 'success') => {
        setToast({ show: true, message: msg, type });
        setTimeout(() => {
          setToast({ show: false, message: '', type: 'success' });
        }, 4000);
      };

      // Search and Filter Logic
      const filteredIdeas = useMemo(() => {
        return ideas.filter(idea => {
          const matchQuery = (
            idea.titleEn.toLowerCase().includes(searchQuery.toLowerCase()) ||
            idea.titleHi.includes(searchQuery) ||
            idea.descEn.toLowerCase().includes(searchQuery.toLowerCase()) ||
            idea.descHi.includes(searchQuery) ||
            idea.category.toLowerCase().includes(searchQuery.toLowerCase())
          );
          const matchCategory = selectedCategory === 'all' || idea.category === selectedCategory;
          const matchInvestment = selectedInvestment === 'all' || idea.investmentLevel === selectedInvestment;
          return matchQuery && matchCategory && matchInvestment;
        });
      }, [ideas, searchQuery, selectedCategory, selectedInvestment]);

      const t = (key) => translations[lang][key] || key;

      // Handle Authentication (Password default: admin123)
      const handleAdminLogin = (e) => {
        e.preventDefault();
        if (adminPassword === 'admin123') {
          setIsAdminAuthenticated(true);
          triggerToast(lang === 'en' ? "Access Approved. Publisher console unlocked!" : "पहुंच स्वीकृत। प्रकाशक कंसोल अनलॉक हो गया!", "success");
        } else {
          triggerToast(lang === 'en' ? "Invalid Security PIN. Try 'admin123'" : "अवैध सुरक्षा पिन। 'admin123' प्रयास करें", "error");
        }
      };

      // Admin logic - Open Create
      const openAddModal = () => {
        setEditIdeaModel({
          id: '',
          titleEn: '',
          titleHi: '',
          category: 'ai',
          isTrending: false,
          isFeatured: false,
          investmentEn: '',
          investmentHi: '',
          investmentLevel: 'low',
          profitEn: '',
          profitHi: '',
          difficulty: 'easy',
          descEn: '',
          descHi: '',
          tagsEn: [],
          tagsHi: [],
          setupEn: '',
          setupHi: '',
          marketingEn: '',
          marketingHi: '',
          financialEn: '',
          financialHi: '',
          views: 12
        });
        setIsAddingOrEditing(true);
      };

      // Admin logic - Open Edit
      const openEditModal = (idea) => {
        setEditIdeaModel({ ...idea });
        setIsAddingOrEditing(true);
      };

      // Save/Publish New or Edited Idea
      const handleSaveIdea = (e) => {
        e.preventDefault();
        if (!editIdeaModel.titleEn || !editIdeaModel.titleHi) {
          triggerToast(lang === 'en' ? "Please fulfill both English & Hindi titles." : "कृपया अंग्रेजी और हिंदी दोनों शीर्षक भरें।", "error");
          return;
        }

        if (editIdeaModel.id) {
          // Edit
          setIdeas(prev => prev.map(item => item.id === editIdeaModel.id ? editIdeaModel : item));
          triggerToast(lang === 'en' ? "Business Blueprint updated successfully!" : "व्यवसाय ब्लूप्रिंट सफलतापूर्वक अपडेट किया गया!");
        } else {
          // Create
          const newIdea = {
            ...editIdeaModel,
            id: 'idea-' + Date.now(),
            views: Math.floor(Math.random() * 50) + 10
          };
          setIdeas(prev => [newIdea, ...prev]);
          triggerToast(lang === 'en' ? "New Business Blueprint added live!" : "नया व्यवसाय ब्लूप्रिंट लाइव जोड़ा गया!");
        }
        setIsAddingOrEditing(false);
        setEditIdeaModel(null);
      };

      // Delete Idea logic
      const handleDeleteIdea = (id) => {
        setIdeas(prev => prev.filter(item => item.id !== id));
        triggerToast(lang === 'en' ? "Strategy removed successfully." : "रणनीति सफलतापूर्वक हटा दी गई।", "error");
      };

      // Contact Form submit mock
      const handleContactSubmit = (e) => {
        e.preventDefault();
        if (!contactForm.name || !contactForm.phone) {
          triggerToast(lang === 'en' ? "Please provide a name and active contact." : "कृपया नाम और सक्रिय संपर्क प्रदान करें।", "error");
          return;
        }
        triggerToast(lang === 'en' ? `Thank you ${contactForm.name}! Our business expert will contact you at ${contactForm.phone}.` : `धन्यवाद ${contactForm.name}! हमारे व्यवसाय विशेषज्ञ आपसे ${contactForm.phone} पर संपर्क करेंगे।`);
        setContactForm({ name: '', email: '', phone: '', msg: '' });
      };

      // Newsletter form submit mock
      const handleNewsletterSubmit = (e) => {
        e.preventDefault();
        if (!newsletterEmail) return;
        triggerToast(lang === 'en' ? "Success! Daily Premium Strategy alerts dispatched next morning." : "सफलता! दैनिक प्रीमियम रणनीति अलर्ट कल सुबह से भेजे जाएंगे।");
        setNewsletterEmail('');
      };

      // Webinar booking
      const handleWebinarBookingSubmit = (e) => {
        e.preventDefault();
        if (!webinarReg.name || !webinarReg.phone) {
          triggerToast(lang === 'en' ? "Please fill basic fields." : "कृपया बुनियादी विवरण भरें।", "error");
          return;
        }
        triggerToast(lang === 'en' ? `Virtual Pass secured for ${webinarReg.webinarTitle}. Check your WhatsApp for calendar invite!` : `${webinarReg.webinarTitle} के लिए वर्चुअल पास सुरक्षित हो गया। कैलेंडर आमंत्रण व्हाट्सएप पर देखें!`);
        setWebinarReg({ show: false, webinarTitle: '', name: '', email: '', phone: '' });
      };

      return (
        <div className="flex flex-col min-h-screen">
          
          {/* TOAST SYSTEM */}
          {toast.show && (
            <div className={`fixed top-6 right-6 z-50 p-4 rounded-xl shadow-2xl flex items-center space-x-3 border animate-bounce ${toast.type === 'success' ? 'bg-emerald-500 border-emerald-400 text-white' : 'bg-red-500 border-red-400 text-white'}`}>
              <i className={`fa-solid ${toast.type === 'success' ? 'fa-circle-check' : 'fa-circle-exclamation'} text-xl`}></i>
              <span className="font-semibold text-sm md:text-base">{toast.message}</span>
            </div>
          )}

          {/* DUAL MODE & CONTACT HEADER */}
          <div className="bg-slate-900 text-slate-300 text-xs py-2 px-4 flex justify-between items-center border-b border-slate-800">
            <div className="flex items-center space-x-4">
              <span className="flex items-center">
                <i className="fa-solid fa-phone text-amber-500 mr-2"></i>
                <span className="font-semibold text-slate-100 select-all">+{lang === 'en' ? '91' : '९१'} 8822116718</span>
              </span>
              <span className="hidden sm:inline-block">| Support hours: 9:00 AM - 8:00 PM</span>
            </div>
            <div className="flex items-center space-x-3">
              <button 
                onClick={() => setLang(lang === 'en' ? 'hi' : 'en')}
                className="bg-brand-600 hover:bg-brand-700 text-white px-2 py-1 rounded font-bold text-[10px] uppercase flex items-center space-x-1"
                aria-label="Toggle Language"
              >
                <i className="fa-solid fa-globe"></i>
                <span>{lang === 'en' ? 'हिंदी' : 'English'}</span>
              </button>
              <button 
                onClick={() => setTheme(theme === 'dark' ? 'light' : 'dark')}
                className="p-1 text-slate-300 hover:text-white"
                aria-label="Toggle Theme"
              >
                <i className={`fa-solid ${theme === 'dark' ? 'fa-sun' : 'fa-moon'} text-base`}></i>
              </button>
            </div>
          </div>

          {/* MAIN HEADER & NAVIGATION */}
          <header className="sticky top-0 z-40 bg-white/95 dark:bg-slate-950/95 backdrop-blur-md shadow-sm border-b border-slate-200 dark:border-slate-800 transition-colors">
            <div className="max-w-7xl mx-auto px-4 py-4 flex justify-between items-center">
              
              {/* Brand Logo */}
              <div className="flex items-center space-x-2 cursor-pointer" onClick={() => setCurrentTab('home')}>
                <div className="bg-gradient-to-tr from-brand-600 to-amber-500 p-2.5 rounded-xl text-white shadow-md">
                  <i className="fa-solid fa-rocket text-xl"></i>
                </div>
                <div>
                  <h1 className="text-xl md:text-2xl font-black tracking-tight text-slate-900 dark:text-white">
                    {t('brandName')}
                  </h1>
                  <p className="text-[10px] text-amber-500 font-bold uppercase tracking-wider">{t('tagline')}</p>
                </div>
              </div>

              {/* Navigation Menu */}
              <nav className="hidden lg:flex items-center space-x-8">
                <button onClick={() => setCurrentTab('home')} className={`font-semibold hover:text-brand-500 ${currentTab === 'home' ? 'text-brand-600 border-b-2 border-brand-600' : 'text-slate-600 dark:text-slate-300'}`}>
                  {t('navHome')}
                </button>
                <button onClick={() => { setCurrentTab('ideas'); setSelectedCategory('all'); }} className={`font-semibold hover:text-brand-500 ${currentTab === 'ideas' ? 'text-brand-600 border-b-2 border-brand-600' : 'text-slate-600 dark:text-slate-300'}`}>
                  {t('navIdeas')}
                </button>
                <button onClick={() => setCurrentTab('webinars')} className={`font-semibold hover:text-brand-500 ${currentTab === 'webinars' ? 'text-brand-600 border-b-2 border-brand-600' : 'text-slate-600 dark:text-slate-300'}`}>
                  {t('navWebinars')}
                </button>
                <button onClick={() => setCurrentTab('contact')} className={`font-semibold hover:text-brand-500 ${currentTab === 'contact' ? 'text-brand-600 border-b-2 border-brand-600' : 'text-slate-600 dark:text-slate-300'}`}>
                  {t('navContact')}
                </button>
              </nav>

              <div className="flex items-center space-x-2">
                <button 
                  onClick={() => setCurrentTab('admin')} 
                  className={`px-4 py-2 rounded-xl text-xs font-bold flex items-center space-x-1.5 transition-all ${currentTab === 'admin' ? 'bg-amber-500 text-slate-950' : 'bg-slate-100 dark:bg-slate-900 hover:bg-slate-200 dark:hover:bg-slate-800'}`}
                >
                  <i className="fa-solid fa-user-shield"></i>
                  <span>{isAdminAuthenticated ? 'Admin Console' : t('adminLoginLabel')}</span>
                </button>
                
                {/* Mobile Menu Icon */}
                <button 
                  onClick={() => {
                    const mobileMenu = document.getElementById('mobile-menu');
                    mobileMenu.classList.toggle('hidden');
                  }}
                  className="lg:hidden p-2 text-slate-700 dark:text-slate-200"
                >
                  <i className="fa-solid fa-bars text-xl"></i>
                </button>
              </div>
            </div>

            {/* Mobile Nav Drawer */}
            <div id="mobile-menu" className="hidden lg:hidden border-t border-slate-200 dark:border-slate-800 bg-white dark:bg-slate-950 px-4 py-3 space-y-3">
              <button onClick={() => { setCurrentTab('home'); document.getElementById('mobile-menu').classList.add('hidden'); }} className="block w-full text-left py-2 font-semibold text-slate-700 dark:text-slate-200 hover:text-brand-600">{t('navHome')}</button>
              <button onClick={() => { setCurrentTab('ideas'); setSelectedCategory('all'); document.getElementById('mobile-menu').classList.add('hidden'); }} className="block w-full text-left py-2 font-semibold text-slate-700 dark:text-slate-200 hover:text-brand-600">{t('navIdeas')}</button>
              <button onClick={() => { setCurrentTab('webinars'); document.getElementById('mobile-menu').classList.add('hidden'); }} className="block w-full text-left py-2 font-semibold text-slate-700 dark:text-slate-200 hover:text-brand-600">{t('navWebinars')}</button>
              <button onClick={() => { setCurrentTab('contact'); document.getElementById('mobile-menu').classList.add('hidden'); }} className="block w-full text-left py-2 font-semibold text-slate-700 dark:text-slate-200 hover:text-brand-600">{t('navContact')}</button>
            </div>
          </header>

          {/* MAIN CONTAINER */}
          <main className="flex-grow mesh-gradient pb-16">
            
            {/* VIEW 1: HOME PAGE */}
            {currentTab === 'home' && (
              <div>
                {/* HERO SECTION */}
                <section className="relative overflow-hidden pt-12 pb-20 md:py-28 px-4 text-center max-w-7xl mx-auto">
                  <div className="absolute top-0 left-1/2 -translate-x-1/2 w-[500px] h-[500px] bg-brand-500/10 rounded-full blur-[120px] pointer-events-none"></div>
                  
                  <span className="inline-flex items-center space-x-2 bg-brand-500/10 dark:bg-brand-500/20 text-brand-600 dark:text-brand-400 px-4 py-2 rounded-full text-xs font-bold mb-6 tracking-wide uppercase border border-brand-500/20">
                    {t('heroBadge')}
                  </span>
                  
                  <h1 className="text-4xl md:text-6xl font-extrabold tracking-tight max-w-4xl mx-auto leading-tight bg-gradient-to-r from-slate-900 via-brand-600 to-amber-500 dark:from-white dark:via-brand-400 dark:to-amber-400 bg-clip-text text-transparent">
                    {t('heroTitle')}
                  </h1>
                  
                  <p className="text-base md:text-lg text-slate-600 dark:text-slate-300 max-w-2xl mx-auto mt-6 leading-relaxed">
                    {t('heroSubtitle')}
                  </p>

                  {/* QUICK STATS IN HERO */}
                  <div className="grid grid-cols-2 md:grid-cols-4 gap-4 max-w-4xl mx-auto mt-12 bg-white/70 dark:bg-slate-900/60 backdrop-blur-md p-6 rounded-2xl border border-slate-200 dark:border-slate-800">
                    <div className="text-center p-2">
                      <div className="text-2xl md:text-3xl font-black text-brand-600 dark:text-brand-400">{ideas.length}+</div>
                      <div className="text-[10px] md:text-xs text-slate-500 uppercase tracking-widest mt-1">Active Blueprints</div>
                    </div>
                    <div className="text-center p-2">
                      <div className="text-2xl md:text-3xl font-black text-brand-600 dark:text-brand-400">18,500+</div>
                      <div className="text-[10px] md:text-xs text-slate-500 uppercase tracking-widest mt-1">Subscribers</div>
                    </div>
                    <div className="text-center p-2">
                      <div className="text-2xl md:text-3xl font-black text-brand-600 dark:text-brand-400">₹10K-₹5L</div>
                      <div className="text-[10px] md:text-xs text-slate-500 uppercase tracking-widest mt-1">Flexible Capital</div>
                    </div>
                    <div className="text-center p-2">
                      <div className="text-2xl md:text-3xl font-black text-brand-600 dark:text-brand-400">98%</div>
                      <div className="text-[10px] md:text-xs text-slate-500 uppercase tracking-widest mt-1">Success Rating</div>
                    </div>
                  </div>

                  {/* DYNAMIC SEARCH BAR */}
                  <div className="max-w-2xl mx-auto mt-10 relative">
                    <div className="absolute inset-y-0 left-4 flex items-center pointer-events-none text-slate-400 text-lg">
                      <i className="fa-solid fa-magnifying-glass"></i>
                    </div>
                    <input 
                      type="text"
                      value={searchQuery}
                      onChange={(e) => setSearchQuery(e.target.value)}
                      placeholder={t('searchPlaceholder')}
                      className="w-full pl-12 pr-28 py-4 rounded-2xl bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 text-slate-900 dark:text-white shadow-lg focus:outline-none focus:ring-2 focus:ring-brand-500"
                    />
                    <button 
                      onClick={() => { setCurrentTab('ideas'); }}
                      className="absolute right-2 top-2 bg-brand-600 hover:bg-brand-700 text-white font-bold text-xs px-6 py-3 rounded-xl transition-all"
                    >
                      {lang === 'en' ? 'Search' : 'खोजें'}
                    </button>
                  </div>
                </section>

                {/* CATEGORIES / STATS VERTICAL BAR */}
                <section className="px-4 max-w-7xl mx-auto mb-16">
                  <h2 className="text-2xl font-bold mb-8 text-center text-slate-800 dark:text-white">
                    <span className="text-brand-500 mr-2">✦</span>{t('categoriesLabel')}
                  </h2>
                  <div className="grid grid-cols-2 md:grid-cols-4 lg:grid-cols-7 gap-3">
                    {[
                      { key: 'ai', icon: 'fa-robot', en: 'AI Ideas', hi: 'एआई आइडिया' },
                      { key: 'village', icon: 'fa-wheat-awn', en: 'Village Business', hi: 'गांव उद्योग' },
                      { key: 'online', icon: 'fa-display', en: 'Online Earning', hi: 'ऑनलाइन कमाई' },
                      { key: 'student', icon: 'fa-graduation-cap', en: 'For Students', hi: 'छात्र विशेष' },
                      { key: 'women', icon: 'fa-female', en: 'For Women', hi: 'महिला उद्योग' },
                      { key: 'franchise', icon: 'fa-store', en: 'Franchise Hub', hi: 'फ्रेंचाइजी' },
                      { key: 'low-investment', icon: 'fa-piggy-bank', en: 'Low Investment', hi: 'कम निवेश' }
                    ].map((item) => (
                      <button
                        key={item.key}
                        onClick={() => {
                          setSelectedCategory(item.key);
                          setCurrentTab('ideas');
                        }}
                        className="bg-white dark:bg-slate-900 p-4 rounded-xl border border-slate-200 dark:border-slate-800 hover:border-brand-500 transition-all text-center flex flex-col items-center group"
                      >
                        <span className="text-2xl text-brand-500 group-hover:scale-125 transition-transform duration-300 mb-2">
                          <i className={`fa-solid ${item.icon}`}></i>
                        </span>
                        <span className="font-bold text-xs block text-slate-800 dark:text-slate-200">
                          {lang === 'en' ? item.en : item.hi}
                        </span>
                      </button>
                    ))}
                  </div>
                </section>

                {/* FEATURED / TRENDING BUSINESS BLUEPRINTS */}
                <section className="px-4 max-w-7xl mx-auto mb-20">
                  <div className="flex flex-col md:flex-row justify-between items-center mb-10">
                    <div>
                      <span className="text-amber-500 font-bold uppercase text-xs tracking-wider">🌟 Handpicked Opportunities</span>
                      <h2 className="text-2xl md:text-3xl font-extrabold text-slate-800 dark:text-white">
                        {t('featuredLabel')}
                      </h2>
                    </div>
                    <button 
                      onClick={() => { setSelectedCategory('all'); setCurrentTab('ideas'); }}
                      className="mt-4 md:mt-0 text-brand-600 dark:text-brand-400 font-bold hover:underline flex items-center space-x-2"
                    >
                      <span>{t('viewAll')}</span>
                      <i className="fa-solid fa-arrow-right"></i>
                    </button>
                  </div>

                  <div className="grid grid-cols-1 md:grid-cols-3 gap-6">
                    {ideas.filter(i => i.isFeatured).slice(0, 3).map((idea) => (
                      <div 
                        key={idea.id} 
                        className="bg-white dark:bg-slate-900 rounded-2xl border border-slate-200 dark:border-slate-800 hover:border-brand-500 dark:hover:border-brand-500/50 transition-all duration-300 flex flex-col shadow-sm hover:shadow-xl group"
                      >
                        <div className="p-6 flex-grow">
                          <div className="flex justify-between items-start mb-4">
                            <span className="bg-brand-500/10 text-brand-600 dark:text-brand-400 text-[10px] font-bold uppercase tracking-wider px-2.5 py-1 rounded-md">
                              {idea.category.toUpperCase()}
                            </span>
                            {idea.isTrending && (
                              <span className="bg-amber-500 text-slate-950 text-[9px] font-black uppercase tracking-wider px-2 py-0.5 rounded flex items-center space-x-1">
                                <i className="fa-solid fa-fire text-[10px]"></i>
                                <span>HOT</span>
                              </span>
                            )}
                          </div>

                          <h3 className="text-lg md:text-xl font-bold group-hover:text-brand-500 transition-colors line-clamp-2">
                            {lang === 'en' ? idea.titleEn : idea.titleHi}
                          </h3>
                          
                          <p className="text-slate-600 dark:text-slate-400 text-xs mt-3 line-clamp-3 leading-relaxed">
                            {lang === 'en' ? idea.descEn : idea.descHi}
                          </p>

                          {/* Quick indicators */}
                          <div className="grid grid-cols-2 gap-3 mt-6 pt-6 border-t border-slate-100 dark:border-slate-800/80">
                            <div>
                              <span className="text-[10px] text-slate-500 uppercase tracking-widest block">{t('investment')}</span>
                              <span className="font-extrabold text-sm text-emerald-600 dark:text-emerald-400">
                                {lang === 'en' ? idea.investmentEn : idea.investmentHi}
                              </span>
                            </div>
                            <div>
                              <span className="text-[10px] text-slate-500 uppercase tracking-widest block">{t('profitMargin')}</span>
                              <span className="font-extrabold text-sm text-brand-500">
                                {lang === 'en' ? idea.profitEn : idea.profitHi}
                              </span>
                            </div>
                          </div>
                        </div>

                        <div className="p-4 bg-slate-50 dark:bg-slate-900/60 rounded-b-2xl border-t border-slate-100 dark:border-slate-800 flex justify-between items-center">
                          <span className="text-[10px] text-slate-400">
                            <i className="fa-solid fa-eye mr-1"></i> {idea.views} Reads
                          </span>
                          <button 
                            onClick={() => setSelectedIdeaDetail(idea)}
                            className="bg-brand-600 hover:bg-brand-700 text-white font-bold text-xs px-4 py-2 rounded-xl transition-all"
                          >
                            {t('readMore')}
                          </button>
                        </div>
                      </div>
                    ))}
                  </div>
                </section>

                {/* CURRENTLY TRENDING IN INDIA SECTION */}
                <section className="bg-slate-900 text-white py-16 px-4 mb-20 relative overflow-hidden">
                  <div className="absolute inset-0 bg-[radial-gradient(ellipse_at_center,rgba(99,102,241,0.15),transparent_60%)] pointer-events-none"></div>
                  <div className="max-w-7xl mx-auto">
                    <div className="text-center mb-12">
                      <span className="text-amber-400 font-extrabold text-xs uppercase tracking-widest">🇮🇳 Massive Nationwide Adoption</span>
                      <h2 className="text-2xl md:text-4xl font-extrabold mt-2 text-white">
                        {t('trendingLabel')}
                      </h2>
                    </div>

                    <div className="grid grid-cols-1 md:grid-cols-3 gap-6">
                      {ideas.filter(i => i.isTrending).map((idea) => (
                        <div key={idea.id} className="bg-slate-800/80 border border-slate-700 rounded-xl p-6 hover:border-amber-400 transition-all flex flex-col justify-between">
                          <div>
                            <div className="flex justify-between items-center mb-4">
                              <span className="text-xs text-amber-400 font-bold tracking-widest uppercase">{idea.category}</span>
                              <span className="bg-red-500 text-white text-[9px] font-bold px-2 py-0.5 rounded">TRENDING</span>
                            </div>
                            <h3 className="text-lg font-bold text-white mb-2">{lang === 'en' ? idea.titleEn : idea.titleHi}</h3>
                            <p className="text-slate-300 text-xs line-clamp-3">{lang === 'en' ? idea.descEn : idea.descHi}</p>
                          </div>
                          <div className="mt-6 pt-4 border-t border-slate-700 flex justify-between items-center">
                            <div className="text-xs text-slate-400">
                              Setup: <span className="text-white font-bold">{t(idea.difficulty)}</span>
                            </div>
                            <button 
                              onClick={() => setSelectedIdeaDetail(idea)}
                              className="text-amber-400 hover:text-white font-bold text-xs"
                            >
                              Explore Strategy <i className="fa-solid fa-arrow-right ml-1"></i>
                            </button>
                          </div>
                        </div>
                      ))}
                    </div>
                  </div>
                </section>

                {/* WEBINAR EVENT HIGHLIGHT TIMER SECTION */}
                <section className="px-4 max-w-7xl mx-auto mb-20">
                  <div className="bg-gradient-to-r from-brand-900 to-indigo-950 text-white rounded-3xl p-8 md:p-12 border border-brand-500/30 shadow-2xl relative overflow-hidden flex flex-col lg:flex-row justify-between items-center">
                    <div className="absolute top-0 right-0 w-[400px] h-[400px] bg-brand-500/10 rounded-full blur-[100px] pointer-events-none"></div>
                    <div className="mb-8 lg:mb-0 lg:max-w-xl text-center lg:text-left">
                      <span className="bg-amber-400 text-slate-950 font-black text-xs px-3 py-1 rounded-full uppercase tracking-wider inline-block mb-4">
                        FEATURED ONLINE MASTERCLASS
                      </span>
                      <h2 className="text-2xl md:text-4xl font-extrabold text-white leading-tight">
                        {lang === 'en' ? 'Learn MSME Startup Fundraising & Licensing live' : 'एमएसएमई स्टार्टअप फंडरेजिंग और लाइसेंसिंग लाइव सीखें'}
                      </h2>
                      <p className="text-slate-300 text-sm mt-4">
                        Our panel of business consultants explain mudra loan filing, FSSAI compliance, and digital scaling methods in plain language. Secure your free online entry.
                      </p>
                      
                      <div className="flex flex-wrap gap-4 mt-6 justify-center lg:justify-start">
                        <span className="flex items-center text-xs text-slate-200">
                          <i className="fa-solid fa-user-tie text-amber-400 mr-2"></i> Rajeev Singhania (AI Architect)
                        </span>
                        <span className="flex items-center text-xs text-slate-200">
                          <i className="fa-solid fa-calendar-check text-amber-400 mr-2"></i> May 30, 2026 - 6:00 PM
                        </span>
                      </div>
                    </div>

                    <div className="bg-slate-950/80 p-6 md:p-8 rounded-2xl border border-slate-800 text-center w-full lg:max-w-sm">
                      <p className="text-xs text-slate-400 uppercase tracking-widest mb-3">{t('countdownText')}</p>
                      <div className="grid grid-cols-4 gap-2 mb-6">
                        <div className="bg-slate-900 p-2 rounded-lg">
                          <span className="block text-xl font-bold text-amber-400">08</span>
                          <span className="text-[10px] text-slate-500 uppercase">Days</span>
                        </div>
                        <div className="bg-slate-900 p-2 rounded-lg">
                          <span className="block text-xl font-bold text-amber-400">04</span>
                          <span className="text-[10px] text-slate-500 uppercase">Hours</span>
                        </div>
                        <div className="bg-slate-900 p-2 rounded-lg">
                          <span className="block text-xl font-bold text-amber-400">12</span>
                          <span className="text-[10px] text-slate-500 uppercase">Mins</span>
                        </div>
                        <div className="bg-slate-900 p-2 rounded-lg">
                          <span className="block text-xl font-bold text-amber-400">45</span>
                          <span className="text-[10px] text-slate-500 uppercase">Secs</span>
                        </div>
                      </div>
                      <button 
                        onClick={() => setWebinarReg({ show: true, webinarTitle: 'Live AI Workflow Agency Blueprint Masterclass', name: '', email: '', phone: '' })}
                        className="w-full bg-brand-600 hover:bg-brand-700 text-white font-bold py-3 px-4 rounded-xl text-xs transition-all uppercase"
                      >
                        {t('joinWebinar')}
                      </button>
                    </div>
                  </div>
                </section>

                {/* SUCCESS STORIES SECTION */}
                <section className="px-4 max-w-7xl mx-auto mb-20">
                  <div className="text-center mb-12">
                    <span className="text-amber-500 font-bold uppercase text-xs tracking-wider">🌱 Inspiring Journeys</span>
                    <h2 className="text-2xl md:text-3xl font-extrabold text-slate-800 dark:text-white mt-1">
                      {t('successStories')}
                    </h2>
                    <p className="text-slate-600 dark:text-slate-400 text-sm mt-2 max-w-2xl mx-auto">
                      {t('successSubtitle')}
                    </p>
                  </div>

                  <div className="grid grid-cols-1 md:grid-cols-2 gap-8">
                    {initialSuccessStories.map((story, index) => (
                      <div key={index} className="bg-white dark:bg-slate-900 p-6 rounded-2xl border border-slate-200 dark:border-slate-800 flex flex-col md:flex-row gap-6 shadow-sm">
                        <img 
                          src={story.image} 
                          alt={story.nameEn} 
                          className="w-20 h-20 md:w-28 md:h-28 rounded-2xl object-cover border-2 border-brand-500"
                        />
                        <div>
                          <div className="flex items-center space-x-2">
                            <span className="text-xs bg-amber-500/10 text-amber-600 font-bold px-2.5 py-0.5 rounded-full">Case Study #0{index+1}</span>
                          </div>
                          <h3 className="text-lg font-bold text-slate-800 dark:text-white mt-2">
                            {lang === 'en' ? story.nameEn : story.nameHi}
                          </h3>
                          <p className="text-xs text-brand-500 font-medium">{lang === 'en' ? story.businessEn : story.businessHi}</p>
                          <p className="text-[10px] text-slate-400">{lang === 'en' ? story.locationEn : story.locationHi}</p>
                          <p className="text-slate-600 dark:text-slate-400 text-xs mt-3 leading-relaxed">
                            "{lang === 'en' ? story.storyEn : story.storyHi}"
                          </p>
                        </div>
                      </div>
                    ))}
                  </div>
                </section>

                {/* FAQ SECTION */}
                <section className="px-4 max-w-4xl mx-auto mb-20">
                  <div className="text-center mb-12">
                    <h2 className="text-2xl md:text-3xl font-extrabold text-slate-800 dark:text-white">
                      {t('faqTitle')}
                    </h2>
                    <p className="text-slate-600 dark:text-slate-400 text-sm mt-2">
                      {t('faqSubtitle')}
                    </p>
                  </div>

                  <div className="space-y-4">
                    {initialFaqs.map((faq, index) => (
                      <details key={index} className="bg-white dark:bg-slate-900 rounded-xl border border-slate-200 dark:border-slate-800 p-5 group cursor-pointer">
                        <summary className="font-bold text-sm md:text-base text-slate-800 dark:text-white flex justify-between items-center">
                          <span>{lang === 'en' ? faq.qEn : faq.qHi}</span>
                          <span className="text-brand-500 group-open:rotate-180 transition-transform duration-200">
                            <i className="fa-solid fa-chevron-down"></i>
                          </span>
                        </summary>
                        <p className="text-slate-600 dark:text-slate-400 text-xs md:text-sm mt-3 pt-3 border-t border-slate-100 dark:border-slate-800 leading-relaxed">
                          {lang === 'en' ? faq.aEn : faq.aHi}
                        </p>
                      </details>
                    ))}
                  </div>
                </section>
              </div>
            )}

            {/* VIEW 2: ALL BUSINESS IDEAS */}
            {currentTab === 'ideas' && (
              <div className="max-w-7xl mx-auto px-4 pt-12">
                <div className="text-center mb-12">
                  <span className="text-xs bg-brand-500/10 text-brand-600 dark:text-brand-400 px-3 py-1 rounded-full font-bold uppercase">Dynamic Library</span>
                  <h2 className="text-3xl md:text-4xl font-extrabold text-slate-900 dark:text-white mt-2">
                    {lang === 'en' ? 'Strategy Blueprints Catalogue' : 'व्यापार रणनीति ब्लूप्रिंट सूची'}
                  </h2>
                  <p className="text-slate-600 dark:text-slate-400 text-sm max-w-xl mx-auto mt-2">
                    Use our live interactive filters below to sort ideas by capital requirements, industry complexity or setup type.
                  </p>
                </div>

                {/* EXTENSIVE FILTERS AND SEARCH PANEL */}
                <div className="bg-white dark:bg-slate-900 rounded-2xl p-6 border border-slate-200 dark:border-slate-800 shadow-md mb-8 flex flex-col md:flex-row gap-4 items-center justify-between">
                  <div className="w-full md:w-1/3 relative">
                    <i className="fa-solid fa-magnifying-glass absolute left-4 top-3.5 text-slate-400"></i>
                    <input 
                      type="text"
                      placeholder="Search this view..."
                      value={searchQuery}
                      onChange={(e) => setSearchQuery(e.target.value)}
                      className="w-full pl-11 pr-4 py-2.5 rounded-xl bg-slate-50 dark:bg-slate-950 border border-slate-200 dark:border-slate-800 text-slate-900 dark:text-white text-xs focus:ring-1 focus:ring-brand-500 outline-none"
                    />
                  </div>

                  <div className="w-full md:w-2/3 flex flex-wrap gap-3 justify-end">
                    
                    {/* Category Selection */}
                    <select 
                      value={selectedCategory} 
                      onChange={(e) => setSelectedCategory(e.target.value)}
                      className="bg-slate-50 dark:bg-slate-950 text-slate-800 dark:text-slate-200 border border-slate-200 dark:border-slate-800 rounded-xl px-3 py-2 text-xs font-semibold focus:outline-none focus:ring-1 focus:ring-brand-500"
                    >
                      <option value="all">📁 {t('allCategories')}</option>
                      <option value="ai">🤖 AI Business Ideas</option>
                      <option value="village">🌾 Village Business Ideas</option>
                      <option value="online">💻 Online Earning</option>
                      <option value="student">🎓 Student Startups</option>
                      <option value="women">👩 Women Led</option>
                      <option value="franchise">🏢 Franchises</option>
                    </select>

                    {/* Investment level Selection */}
                    <select 
                      value={selectedInvestment} 
                      onChange={(e) => setSelectedInvestment(e.target.value)}
                      className="bg-slate-50 dark:bg-slate-950 text-slate-800 dark:text-slate-200 border border-slate-200 dark:border-slate-800 rounded-xl px-3 py-2 text-xs font-semibold focus:outline-none focus:ring-1 focus:ring-brand-500"
                    >
                      <option value="all">💰 Investment Level (All)</option>
                      <option value="low">₹ Low Investment</option>
                      <option value="medium">₹₹ Medium Capital</option>
                      <option value="high">₹₹₹ High Capital</option>
                    </select>

                    {/* Reset Button */}
                    <button 
                      onClick={() => { setSelectedCategory('all'); setSelectedInvestment('all'); setSearchQuery(''); }}
                      className="text-xs bg-slate-100 hover:bg-slate-200 dark:bg-slate-800 dark:hover:bg-slate-700 text-slate-700 dark:text-slate-200 px-4 py-2 rounded-xl transition-all font-semibold"
                    >
                      Reset Filters
                    </button>
                  </div>
                </div>

                {/* RESULTS GRID */}
                {filteredIdeas.length === 0 ? (
                  <div className="text-center py-20 bg-white dark:bg-slate-900 rounded-2xl border border-slate-200 dark:border-slate-800">
                    <i className="fa-solid fa-folder-open text-slate-300 text-5xl mb-4"></i>
                    <p className="text-slate-500 text-sm">No business strategies match the current selected parameters.</p>
                  </div>
                ) : (
                  <div className="grid grid-cols-1 md:grid-cols-3 gap-6">
                    {filteredIdeas.map((idea) => (
                      <div 
                        key={idea.id} 
                        className="bg-white dark:bg-slate-900 rounded-2xl border border-slate-200 dark:border-slate-800 hover:border-brand-500 dark:hover:border-brand-500/50 transition-all duration-300 flex flex-col justify-between shadow-sm hover:shadow-xl group"
                      >
                        <div className="p-6">
                          <div className="flex justify-between items-start mb-4">
                            <span className="bg-brand-500/10 text-brand-600 dark:text-brand-400 text-[10px] font-bold uppercase tracking-wider px-2.5 py-1 rounded-md">
                              {idea.category.toUpperCase()}
                            </span>
                            {idea.isTrending && (
                              <span className="bg-amber-500 text-slate-950 text-[9px] font-black uppercase tracking-wider px-2 py-0.5 rounded flex items-center space-x-1 animate-pulse">
                                <i className="fa-solid fa-fire"></i>
                                <span>HOT</span>
                              </span>
                            )}
                          </div>

                          <h3 className="text-lg font-extrabold group-hover:text-brand-500 transition-colors line-clamp-2">
                            {lang === 'en' ? idea.titleEn : idea.titleHi}
                          </h3>
                          
                          <p className="text-slate-600 dark:text-slate-400 text-xs mt-3 line-clamp-3 leading-relaxed">
                            {lang === 'en' ? idea.descEn : idea.descHi}
                          </p>

                          {/* Detail specs */}
                          <div className="space-y-2 mt-5 pt-4 border-t border-slate-100 dark:border-slate-800/80">
                            <div className="flex justify-between text-xs">
                              <span className="text-slate-400 font-medium">{t('investment')}:</span>
                              <span className="font-bold text-emerald-600 dark:text-emerald-400">{lang === 'en' ? idea.investmentEn : idea.investmentHi}</span>
                            </div>
                            <div className="flex justify-between text-xs">
                              <span className="text-slate-400 font-medium">{t('profitMargin')}:</span>
                              <span className="font-bold text-brand-500">{lang === 'en' ? idea.profitEn : idea.profitHi}</span>
                            </div>
                            <div className="flex justify-between text-xs">
                              <span className="text-slate-400 font-medium">{t('difficulty')}:</span>
                              <span className="font-bold text-slate-700 dark:text-slate-300 capitalize">{t(idea.difficulty)}</span>
                            </div>
                          </div>
                        </div>

                        <div className="p-4 bg-slate-50 dark:bg-slate-900/60 rounded-b-2xl border-t border-slate-100 dark:border-slate-800 flex justify-between items-center">
                          <span className="text-[10px] text-slate-400">
                            <i className="fa-solid fa-eye mr-1"></i> {idea.views} Views
                          </span>
                          <button 
                            onClick={() => setSelectedIdeaDetail(idea)}
                            className="bg-brand-600 hover:bg-brand-700 text-white font-bold text-xs px-4 py-2 rounded-xl transition-all"
                          >
                            {t('readMore')}
                          </button>
                        </div>
                      </div>
                    ))}
                  </div>
                )}
              </div>
            )}

            {/* VIEW 3: WEBINARS DIRECTORY */}
            {currentTab === 'webinars' && (
              <div className="max-w-7xl mx-auto px-4 pt-12">
                <div className="text-center mb-12">
                  <span className="bg-brand-500/10 text-brand-600 dark:text-brand-400 px-3 py-1 rounded-full text-xs font-bold uppercase tracking-wider">Live Audio-Video Training</span>
                  <h2 className="text-3xl md:text-4xl font-extrabold text-slate-900 dark:text-white mt-2">
                    {t('webinarTitle')}
                  </h2>
                  <p className="text-slate-600 dark:text-slate-400 text-sm max-w-xl mx-auto mt-2">
                    {t('webinarSubtitle')}
                  </p>
                </div>

                <div className="grid grid-cols-1 md:grid-cols-3 gap-8">
                  {webinars.map((webinar) => (
                    <div key={webinar.id} className="bg-white dark:bg-slate-900 rounded-3xl border border-slate-200 dark:border-slate-800 p-6 flex flex-col justify-between shadow-sm hover:shadow-xl transition-all relative overflow-hidden">
                      <div className="absolute top-0 right-0 p-3">
                        {webinar.type === 'Live' ? (
                          <span className="bg-red-500 text-white text-[10px] font-black tracking-wider px-2.5 py-0.5 rounded flex items-center space-x-1 animate-pulse">
                            <span className="w-1.5 h-1.5 bg-white rounded-full"></span>
                            <span>LIVE</span>
                          </span>
                        ) : (
                          <span className="bg-slate-500 text-white text-[10px] font-semibold px-2.5 py-0.5 rounded">RECORDED</span>
                        )}
                      </div>

                      <div>
                        <div className="text-xs text-brand-500 font-bold tracking-widest uppercase mb-2">Duration: {webinar.duration}</div>
                        <h3 className="text-lg font-bold text-slate-900 dark:text-white leading-snug mb-4">
                          {lang === 'en' ? webinar.titleEn : webinar.titleHi}
                        </h3>
                        
                        <div className="space-y-2 py-4 border-y border-slate-100 dark:border-slate-800">
                          <div className="flex items-center text-xs text-slate-600 dark:text-slate-400">
                            <i className="fa-solid fa-chalkboard-user w-5 text-brand-500"></i>
                            <span className="font-medium text-slate-800 dark:text-slate-200">{webinar.speaker}</span>
                          </div>
                          <div className="flex items-center text-xs text-slate-600 dark:text-slate-400">
                            <i className="fa-solid fa-calendar w-5 text-amber-500"></i>
                            <span>{webinar.date} at {webinar.time}</span>
                          </div>
                          <div className="flex items-center text-xs text-slate-600 dark:text-slate-400">
                            <i className="fa-solid fa-users w-5 text-emerald-500"></i>
                            <span className="font-semibold text-emerald-600">{webinar.registered} registered users</span>
                          </div>
                        </div>

                        {webinar.timerSeconds > 0 && (
                          <div className="mt-4 bg-slate-50 dark:bg-slate-950 p-3 rounded-xl border border-slate-100 dark:border-slate-800/80">
                            <p className="text-[10px] text-slate-400 uppercase text-center mb-1">Time Remaining till launch</p>
                            <div className="grid grid-cols-4 gap-1 text-center">
                              <div><span className="font-bold text-xs text-brand-600 dark:text-brand-400">08</span><p className="text-[8px] text-slate-500 uppercase">Days</p></div>
                              <div><span className="font-bold text-xs text-brand-600 dark:text-brand-400">04</span><p className="text-[8px] text-slate-500 uppercase">Hrs</p></div>
                              <div><span className="font-bold text-xs text-brand-600 dark:text-brand-400">12</span><p className="text-[8px] text-slate-500 uppercase">Mins</p></div>
                              <div><span className="font-bold text-xs text-brand-600 dark:text-brand-400">45</span><p className="text-[8px] text-slate-500 uppercase">Secs</p></div>
                            </div>
                          </div>
                        )}
                      </div>

                      <div className="mt-6">
                        <button 
                          onClick={() => setWebinarReg({ 
                            show: true, 
                            webinarTitle: lang === 'en' ? webinar.titleEn : webinar.titleHi, 
                            name: '', 
                            email: '', 
                            phone: '' 
                          })}
                          className="w-full bg-slate-900 hover:bg-slate-950 dark:bg-slate-800 dark:hover:bg-slate-700 text-white font-bold py-3 px-4 rounded-xl text-xs transition-all flex items-center justify-center space-x-2"
                        >
                          <i className="fa-solid fa-ticket"></i>
                          <span>{t('joinWebinar')}</span>
                        </button>
                      </div>
                    </div>
                  ))}
                </div>
              </div>
            )}

            {/* VIEW 4: CONTACT & SUPPORT */}
            {currentTab === 'contact' && (
              <div className="max-w-4xl mx-auto px-4 pt-12">
                <div className="text-center mb-12">
                  <span className="text-xs bg-amber-500/10 text-amber-600 px-3 py-1 rounded-full font-bold uppercase">Direct Support</span>
                  <h2 className="text-3xl md:text-4xl font-extrabold text-slate-900 dark:text-white mt-2">
                    {t('contactTitle')}
                  </h2>
                  <p className="text-slate-600 dark:text-slate-400 text-sm mt-2">
                    {t('contactSubtitle')}
                  </p>
                </div>

                <div className="grid grid-cols-1 md:grid-cols-2 gap-8 items-start">
                  
                  {/* Info Column */}
                  <div className="bg-slate-900 text-white p-8 rounded-2xl border border-slate-800">
                    <h3 className="text-xl font-bold mb-6">UdyogNiti Secretariat</h3>
                    
                    <div className="space-y-6">
                      <div className="flex items-start space-x-3">
                        <i className="fa-solid fa-phone text-amber-400 text-xl mt-1"></i>
                        <div>
                          <p className="text-[10px] text-slate-400 uppercase">Advisors Direct Call</p>
                          <p className="font-extrabold text-lg select-all">+{lang === 'en' ? '91' : '९१'} 8822116718</p>
                          <p className="text-xs text-slate-400">Directly speak with regulatory approval experts.</p>
                        </div>
                      </div>

                      <div className="flex items-start space-x-3">
                        <i className="fa-solid fa-envelope text-brand-400 text-xl mt-1"></i>
                        <div>
                          <p className="text-[10px] text-slate-400 uppercase">Corporate Email</p>
                          <p className="font-semibold text-slate-200">contact@udyogniti.in</p>
                        </div>
                      </div>

                      <div className="flex items-start space-x-3">
                        <i className="fa-solid fa-map-location text-emerald-400 text-xl mt-1"></i>
                        <div>
                          <p className="text-[10px] text-slate-400 uppercase">Headquarters</p>
                          <p className="text-xs text-slate-300">Phase 3, Industrial Area, Noida, UP - 201301</p>
                        </div>
                      </div>
                    </div>

                    <div className="mt-8 pt-8 border-t border-slate-800">
                      <h4 className="text-sm font-bold text-amber-400 uppercase mb-3">WhatsApp Live Consultation</h4>
                      <a 
                        href={`https://wa.me/918822116718?text=${encodeURIComponent(t('whatsappMsg'))}`}
                        target="_blank" 
                        rel="noopener noreferrer"
                        className="inline-flex items-center space-x-2 bg-emerald-600 hover:bg-emerald-700 text-white font-bold py-2.5 px-5 rounded-xl text-xs transition-all w-full justify-center"
                      >
                        <i className="fa-brands fa-whatsapp text-lg"></i>
                        <span>Start WhatsApp Chat</span>
                      </a>
                    </div>
                  </div>

                  {/* Form Column */}
                  <div className="bg-white dark:bg-slate-900 p-8 rounded-2xl border border-slate-200 dark:border-slate-800 shadow-lg">
                    <form onSubmit={handleContactSubmit} className="space-y-4">
                      <div>
                        <label className="block text-xs font-bold uppercase text-slate-500 mb-1">{t('fullName')}</label>
                        <input 
                          type="text" 
                          required
                          value={contactForm.name}
                          onChange={(e) => setContactForm({ ...contactForm, name: e.target.value })}
                          placeholder="e.g. Ramesh Kumar"
                          className="w-full bg-slate-50 dark:bg-slate-950 border border-slate-200 dark:border-slate-800 rounded-xl px-4 py-2.5 text-xs text-slate-900 dark:text-white"
                        />
                      </div>
                      <div>
                        <label className="block text-xs font-bold uppercase text-slate-500 mb-1">{t('email')}</label>
                        <input 
                          type="email" 
                          required
                          value={contactForm.email}
                          onChange={(e) => setContactForm({ ...contactForm, email: e.target.value })}
                          placeholder="e.g. ramesh@gmail.com"
                          className="w-full bg-slate-50 dark:bg-slate-950 border border-slate-200 dark:border-slate-800 rounded-xl px-4 py-2.5 text-xs text-slate-900 dark:text-white"
                        />
                      </div>
                      <div>
                        <label className="block text-xs font-bold uppercase text-slate-500 mb-1">{t('phone')}</label>
                        <input 
                          type="text" 
                          required
                          value={contactForm.phone}
                          onChange={(e) => setContactForm({ ...contactForm, phone: e.target.value })}
                          placeholder="e.g. 9876543210"
                          className="w-full bg-slate-50 dark:bg-slate-950 border border-slate-200 dark:border-slate-800 rounded-xl px-4 py-2.5 text-xs text-slate-900 dark:text-white"
                        />
                      </div>
                      <div>
                        <label className="block text-xs font-bold uppercase text-slate-500 mb-1">{t('message')}</label>
                        <textarea 
                          rows="4"
                          value={contactForm.msg}
                          onChange={(e) => setContactForm({ ...contactForm, msg: e.target.value })}
                          placeholder="Tell us details regarding your area of interest..."
                          className="w-full bg-slate-50 dark:bg-slate-950 border border-slate-200 dark:border-slate-800 rounded-xl px-4 py-2.5 text-xs text-slate-900 dark:text-white"
                        ></textarea>
                      </div>
                      <button 
                        type="submit" 
                        className="w-full bg-brand-600 hover:bg-brand-700 text-white font-bold py-3 rounded-xl text-xs uppercase"
                      >
                        {t('sendMessage')}
                      </button>
                    </form>
                  </div>
                </div>
              </div>
            )}

            {/* VIEW 5: ADMIN AUTHENTICATION & MANAGEMENT HUB */}
            {currentTab === 'admin' && (
              <div className="max-w-6xl mx-auto px-4 pt-12">
                {!isAdminAuthenticated ? (
                  <div className="max-w-md mx-auto bg-white dark:bg-slate-900 p-8 rounded-3xl border border-slate-200 dark:border-slate-800 shadow-xl text-center">
                    <div className="bg-gradient-to-tr from-brand-600 to-amber-500 w-16 h-16 rounded-full flex items-center justify-center text-white mx-auto text-2xl mb-4">
                      <i className="fa-solid fa-lock"></i>
                    </div>
                    <h2 className="text-2xl font-extrabold text-slate-900 dark:text-white">Admin Secure Access</h2>
                    <p className="text-xs text-slate-500 mt-2">Enter publisher PIN to publish/edit/remove business strategy cards.</p>
                    
                    <form onSubmit={handleAdminLogin} className="mt-6 space-y-4">
                      <input 
                        type="password"
                        placeholder="Security Password (Type: admin123)"
                        value={adminPassword}
                        onChange={(e) => setAdminPassword(e.target.value)}
                        className="w-full bg-slate-50 dark:bg-slate-950 border border-slate-200 dark:border-slate-800 rounded-xl px-4 py-3 text-center text-sm font-semibold tracking-widest text-slate-900 dark:text-white"
                      />
                      <button 
                        type="submit"
                        className="w-full bg-brand-600 hover:bg-brand-700 text-white font-bold py-3 rounded-xl text-xs tracking-wider uppercase"
                      >
                        Authenticate Pin
                      </button>
                    </form>
                    <p className="text-[10px] text-amber-500 mt-4 font-bold uppercase tracking-wider">🔒 Default Security PIN is: admin123</p>
                  </div>
                ) : (
                  <div>
                    {/* Logged-in Admin Console */}
                    <div className="flex flex-col md:flex-row justify-between items-center mb-8">
                      <div>
                        <h2 className="text-3xl font-extrabold text-slate-900 dark:text-white flex items-center space-x-2">
                          <span>{t('adminTitle')}</span>
                          <span className="text-xs bg-emerald-500 text-slate-950 font-bold px-2.5 py-0.5 rounded">AUTHENTICATED</span>
                        </h2>
                        <p className="text-slate-500 text-sm mt-1">{t('adminSubtitle')}</p>
                      </div>

                      <div className="flex space-x-2 mt-4 md:mt-0">
                        <button 
                          onClick={openAddModal}
                          className="bg-brand-600 hover:bg-brand-700 text-white font-bold text-xs px-5 py-3 rounded-xl flex items-center space-x-2 shadow-lg"
                        >
                          <i className="fa-solid fa-plus"></i>
                          <span>{t('addIdeaBtn')}</span>
                        </button>
                        <button 
                          onClick={() => { setIsAdminAuthenticated(false); setAdminPassword(''); }}
                          className="bg-slate-200 dark:bg-slate-800 text-slate-700 dark:text-slate-200 text-xs font-bold px-4 py-3 rounded-xl"
                        >
                          Log Out
                        </button>
                      </div>
                    </div>

                    {/* Admin List Table */}
                    <div className="bg-white dark:bg-slate-900 rounded-2xl border border-slate-200 dark:border-slate-800 overflow-hidden shadow-md">
                      <div className="p-4 bg-slate-50 dark:bg-slate-800/50 border-b border-slate-200 dark:border-slate-800 text-xs font-bold uppercase tracking-wider text-slate-500 flex justify-between">
                        <span>Strategy List ({ideas.length})</span>
                        <span>Click to modify instantly</span>
                      </div>

                      <div className="divide-y divide-slate-200 dark:divide-slate-800">
                        {ideas.map((idea) => (
                          <div key={idea.id} className="p-4 md:p-6 flex flex-col md:flex-row justify-between items-start md:items-center gap-4 hover:bg-slate-50 dark:hover:bg-slate-800/40 transition-colors">
                            <div className="flex-grow">
                              <div className="flex items-center space-x-2 mb-1.5">
                                <span className="bg-brand-500/10 text-brand-600 dark:text-brand-400 text-[10px] font-extrabold px-2 py-0.5 rounded uppercase">
                                  {idea.category}
                                </span>
                                {idea.isFeatured && <span className="bg-amber-500 text-slate-950 text-[9px] font-bold px-1.5 py-0.5 rounded">FEATURED</span>}
                                {idea.isTrending && <span className="bg-red-500 text-white text-[9px] font-bold px-1.5 py-0.5 rounded">TRENDING</span>}
                              </div>
                              <h3 className="font-extrabold text-slate-900 dark:text-white text-base md:text-lg">
                                EN: {idea.titleEn} | <span className="text-brand-500">HI: {idea.titleHi}</span>
                              </h3>
                              <p className="text-slate-500 text-xs line-clamp-1 mt-1">
                                {idea.descEn}
                              </p>
                              <div className="flex space-x-4 mt-2 text-[10px] text-slate-400">
                                <span>Investment: {idea.investmentEn}</span>
                                <span>•</span>
                                <span>Profit: {idea.profitEn}</span>
                              </div>
                            </div>

                            <div className="flex space-x-2 shrink-0">
                              <button 
                                onClick={() => openEditModal(idea)}
                                className="bg-brand-500/10 hover:bg-brand-500 text-brand-600 dark:text-brand-400 hover:text-white font-bold text-xs px-3 py-1.5 rounded-lg transition-all"
                              >
                                <i className="fa-solid fa-pen-to-square mr-1"></i> Edit
                              </button>
                              <button 
                                onClick={() => handleDeleteIdea(idea.id)}
                                className="bg-red-500/10 hover:bg-red-600 text-red-600 hover:text-white font-bold text-xs px-3 py-1.5 rounded-lg transition-all"
                              >
                                <i className="fa-solid fa-trash-can mr-1"></i> {t('delete')}
                              </button>
                            </div>
                          </div>
                        ))}
                      </div>
                    </div>
                  </div>
                )}
              </div>
            )}

          </main>

          {/* GLOBAL FOOTER */}
          <footer className="bg-slate-950 text-slate-400 pt-16 pb-8 border-t border-slate-900">
            <div className="max-w-7xl mx-auto px-4 grid grid-cols-1 md:grid-cols-4 gap-8 mb-12">
              <div>
                <div className="flex items-center space-x-2 mb-4">
                  <div className="bg-brand-600 p-2 rounded-lg text-white">
                    <i className="fa-solid fa-rocket"></i>
                  </div>
                  <span className="font-bold text-lg text-white">{t('brandName')}</span>
                </div>
                <p className="text-xs text-slate-400 leading-relaxed mb-4">
                  Empowering rural, sub-urban and online entrepreneurs across India with high-yield business blueprints. Bilingual guides for local launch structures.
                </p>
                <div className="text-xs text-slate-200 font-bold">
                  Direct Line: <span className="text-amber-400 select-all">8822116718</span>
                </div>
              </div>

              <div>
                <h4 className="text-white font-bold text-sm mb-4">Quick Links</h4>
                <ul className="space-y-2 text-xs">
                  <li><button onClick={() => setCurrentTab('home')} className="hover:text-white">Home Page</button></li>
                  <li><button onClick={() => { setCurrentTab('ideas'); setSelectedCategory('all'); }} className="hover:text-white">Catalogues</button></li>
                  <li><button onClick={() => setCurrentTab('webinars')} className="hover:text-white">Masterclasses</button></li>
                  <li><button onClick={() => setCurrentTab('contact')} className="hover:text-white">Contact & Support</button></li>
                  <li><button onClick={() => setCurrentTab('admin')} className="hover:text-white">Admin Management</button></li>
                </ul>
              </div>

              <div>
                <h4 className="text-white font-bold text-sm mb-4">Categories</h4>
                <ul className="space-y-2 text-xs">
                  <li><button onClick={() => { setSelectedCategory('ai'); setCurrentTab('ideas'); }} className="hover:text-white">Artificial Intelligence</button></li>
                  <li><button onClick={() => { setSelectedCategory('village'); setCurrentTab('ideas'); }} className="hover:text-white">Rural Manufacturing</button></li>
                  <li><button onClick={() => { setSelectedCategory('online'); setCurrentTab('ideas'); }} className="hover:text-white">Online Freelance</button></li>
                  <li><button onClick={() => { setSelectedCategory('student'); setCurrentTab('ideas'); }} className="hover:text-white">Student Startups</button></li>
                  <li><button onClick={() => { setSelectedCategory('women'); setCurrentTab('ideas'); }} className="hover:text-white">Women Entrepreneurship</button></li>
                </ul>
              </div>

              <div>
                <h4 className="text-white font-bold text-sm mb-4">{t('newsletterTitle')}</h4>
                <p className="text-[11px] text-slate-500 mb-4">{t('newsletterSubtitle')}</p>
                <form onSubmit={handleNewsletterSubmit} className="flex gap-2">
                  <input 
                    type="email" 
                    required
                    value={newsletterEmail}
                    onChange={(e) => setNewsletterEmail(e.target.value)}
                    placeholder="Enter email address"
                    className="bg-slate-900 border border-slate-800 rounded-lg px-3 py-2 text-xs text-white focus:outline-none flex-grow"
                  />
                  <button 
                    type="submit" 
                    className="bg-brand-600 hover:bg-brand-700 text-white font-bold text-xs px-3 rounded-lg"
                  >
                    Send
                  </button>
                </form>
              </div>
            </div>

            <div className="max-w-7xl mx-auto px-4 pt-8 border-t border-slate-900 flex flex-col md:flex-row justify-between items-center text-xs text-slate-500">
              <p>{t('footerCredit')}</p>
              <div className="flex space-x-4 mt-4 md:mt-0">
                <a href="#" className="hover:text-white"><i className="fa-brands fa-facebook"></i></a>
                <a href="#" className="hover:text-white"><i className="fa-brands fa-twitter"></i></a>
                <a href="#" className="hover:text-white"><i className="fa-brands fa-instagram"></i></a>
                <a href="#" className="hover:text-white"><i className="fa-brands fa-linkedin"></i></a>
              </div>
            </div>
          </footer>

          {/* STICKY WHATSAPP CONSULTATION FLOAT */}
          <div className="fixed bottom-6 right-6 z-40 flex flex-col space-y-2">
            <a 
              href={`https://wa.me/918822116718?text=${encodeURIComponent(t('whatsappMsg'))}`}
              target="_blank" 
              rel="noopener noreferrer"
              className="bg-emerald-500 hover:bg-emerald-600 text-white rounded-full p-4 shadow-2xl flex items-center justify-center transition-all duration-300 hover:scale-110 group relative"
              title="Chat on WhatsApp"
            >
              <i className="fa-brands fa-whatsapp text-2xl"></i>
              <span className="absolute right-full mr-3 bg-slate-950 text-white font-semibold text-[10px] px-2.5 py-1 rounded-md opacity-0 group-hover:opacity-100 transition-opacity duration-200 whitespace-nowrap">
                Live Chat Support: 8822116718
              </span>
            </a>
          </div>

          {/* MODAL 1: VIEW COMPREHENSIVE STRATEGY DETAILS */}
          {selectedIdeaDetail && (
            <div className="fixed inset-0 z-50 bg-black/60 backdrop-blur-sm flex items-center justify-center p-4">
              <div className="bg-white dark:bg-slate-900 rounded-3xl border border-slate-200 dark:border-slate-800 shadow-2xl w-full max-w-3xl max-h-[85vh] overflow-y-auto">
                <div className="p-6 md:p-8">
                  
                  {/* Modal Header */}
                  <div className="flex justify-between items-start mb-6">
                    <div>
                      <span className="bg-brand-500/10 text-brand-600 dark:text-brand-400 text-xs font-bold px-3 py-1 rounded-full uppercase">
                        {selectedIdeaDetail.category} Segment
                      </span>
                      <h3 className="text-2xl md:text-3xl font-extrabold text-slate-900 dark:text-white mt-2">
                        {lang === 'en' ? selectedIdeaDetail.titleEn : selectedIdeaDetail.titleHi}
                      </h3>
                    </div>
                    <button 
                      onClick={() => setSelectedIdeaDetail(null)}
                      className="bg-slate-100 dark:bg-slate-800 text-slate-500 dark:text-slate-400 hover:text-slate-900 w-8 h-8 rounded-full flex items-center justify-center"
                    >
                      <i className="fa-solid fa-xmark"></i>
                    </button>
                  </div>

                  {/* Highlight Parameters Grid */}
                  <div className="grid grid-cols-3 gap-4 bg-slate-50 dark:bg-slate-950 p-4 rounded-2xl mb-6">
                    <div className="text-center border-r border-slate-200 dark:border-slate-800">
                      <span className="text-[10px] text-slate-400 uppercase tracking-widest block">{t('investment')}</span>
                      <span className="text-sm font-bold text-emerald-600 dark:text-emerald-400">
                        {lang === 'en' ? selectedIdeaDetail.investmentEn : selectedIdeaDetail.investmentHi}
                      </span>
                    </div>
                    <div className="text-center border-r border-slate-200 dark:border-slate-800">
                      <span className="text-[10px] text-slate-400 uppercase tracking-widest block">{t('profitMargin')}</span>
                      <span className="text-sm font-bold text-brand-500">
                        {lang === 'en' ? selectedIdeaDetail.profitEn : selectedIdeaDetail.profitHi}
                      </span>
                    </div>
                    <div className="text-center">
                      <span className="text-[10px] text-slate-400 uppercase tracking-widest block">{t('difficulty')}</span>
                      <span className="text-sm font-bold text-slate-700 dark:text-slate-200 capitalize">
                        {t(selectedIdeaDetail.difficulty)}
                      </span>
                    </div>
                  </div>

                  {/* Main strategy tabs layout */}
                  <div className="space-y-6 text-xs md:text-sm">
                    <div>
                      <h4 className="font-extrabold text-slate-900 dark:text-white border-b border-slate-200 dark:border-slate-800 pb-2 flex items-center text-xs uppercase text-amber-500 tracking-wide">
                        <i className="fa-solid fa-list-check mr-2"></i> {t('setupGuide')}
                      </h4>
                      <div className="mt-3 text-slate-600 dark:text-slate-300 leading-relaxed whitespace-pre-line">
                        {lang === 'en' ? selectedIdeaDetail.setupEn : selectedIdeaDetail.setupHi}
                      </div>
                    </div>

                    <div>
                      <h4 className="font-extrabold text-slate-900 dark:text-white border-b border-slate-200 dark:border-slate-800 pb-2 flex items-center text-xs uppercase text-brand-500 tracking-wide">
                        <i className="fa-solid fa-bullhorn mr-2"></i> {t('marketingStrategy')}
                      </h4>
                      <p className="mt-3 text-slate-600 dark:text-slate-300 leading-relaxed">
                        {lang === 'en' ? selectedIdeaDetail.marketingEn : selectedIdeaDetail.marketingHi}
                      </p>
                    </div>

                    <div>
                      <h4 className="font-extrabold text-slate-900 dark:text-white border-b border-slate-200 dark:border-slate-800 pb-2 flex items-center text-xs uppercase text-emerald-500 tracking-wide">
                        <i className="fa-solid fa-wallet mr-2"></i> {t('financialProjections')}
                      </h4>
                      <p className="mt-3 text-slate-600 dark:text-slate-300 leading-relaxed">
                        {lang === 'en' ? selectedIdeaDetail.financialEn : selectedIdeaDetail.financialHi}
                      </p>
                    </div>
                  </div>

                  <div className="mt-8 pt-6 border-t border-slate-100 dark:border-slate-800 flex justify-between items-center">
                    <span className="text-xs text-slate-400">Questions? Contact 8822116718</span>
                    <button 
                      onClick={() => setSelectedIdeaDetail(null)}
                      className="bg-brand-600 hover:bg-brand-700 text-white font-bold px-6 py-2.5 rounded-xl text-xs"
                    >
                      Close Strategy Board
                    </button>
                  </div>

                </div>
              </div>
            </div>
          )}

          {/* MODAL 2: WEBINAR REGISTRATION FORM */}
          {webinarReg.show && (
            <div className="fixed inset-0 z-50 bg-black/70 backdrop-blur-sm flex items-center justify-center p-4">
              <div className="bg-white dark:bg-slate-900 rounded-3xl border border-slate-200 dark:border-slate-800 shadow-2xl w-full max-w-md p-6 relative">
                <button 
                  onClick={() => setWebinarReg({ ...webinarReg, show: false })}
                  className="absolute top-4 right-4 text-slate-400 hover:text-slate-200"
                >
                  <i className="fa-solid fa-xmark text-lg"></i>
                </button>

                <h3 className="text-xl font-bold text-slate-900 dark:text-white">Reserve Free Seat</h3>
                <p className="text-xs text-slate-500 mt-1">{webinarReg.webinarTitle}</p>

                <form onSubmit={handleWebinarBookingSubmit} className="mt-6 space-y-4">
                  <div>
                    <label className="block text-[10px] font-bold uppercase text-slate-400 mb-1">Your Name</label>
                    <input 
                      type="text" 
                      required
                      value={webinarReg.name}
                      onChange={(e) => setWebinarReg({ ...webinarReg, name: e.target.value })}
                      placeholder="Enter Full Name"
                      className="w-full bg-slate-50 dark:bg-slate-950 border border-slate-200 dark:border-slate-800 rounded-xl px-4 py-2 text-xs text-slate-900 dark:text-white focus:outline-none focus:ring-1 focus:ring-brand-500"
                    />
                  </div>
                  <div>
                    <label className="block text-[10px] font-bold uppercase text-slate-400 mb-1">Email</label>
                    <input 
                      type="email" 
                      required
                      value={webinarReg.email}
                      onChange={(e) => setWebinarReg({ ...webinarReg, email: e.target.value })}
                      placeholder="name@gmail.com"
                      className="w-full bg-slate-50 dark:bg-slate-950 border border-slate-200 dark:border-slate-800 rounded-xl px-4 py-2 text-xs text-slate-900 dark:text-white focus:outline-none focus:ring-1 focus:ring-brand-500"
                    />
                  </div>
                  <div>
                    <label className="block text-[10px] font-bold uppercase text-slate-400 mb-1">WhatsApp Number</label>
                    <input 
                      type="text" 
                      required
                      value={webinarReg.phone}
                      onChange={(e) => setWebinarReg({ ...webinarReg, phone: e.target.value })}
                      placeholder="For virtual link alerts"
                      className="w-full bg-slate-50 dark:bg-slate-950 border border-slate-200 dark:border-slate-800 rounded-xl px-4 py-2 text-xs text-slate-900 dark:text-white focus:outline-none focus:ring-1 focus:ring-brand-500"
                    />
                  </div>
                  
                  <button 
                    type="submit"
                    className="w-full bg-brand-600 hover:bg-brand-700 text-white font-bold py-3 rounded-xl text-xs uppercase mt-2"
                  >
                    Confirm Secure Registration
                  </button>
                </form>
              </div>
            </div>
          )}

          {/* MODAL 3: ADMIN PUBLISH ADD & EDIT FORM */}
          {isAddingOrEditing && editIdeaModel && (
            <div className="fixed inset-0 z-50 bg-black/70 backdrop-blur-sm flex items-center justify-center p-4">
              <div className="bg-white dark:bg-slate-900 rounded-3xl border border-slate-200 dark:border-slate-800 shadow-2xl w-full max-w-4xl max-h-[90vh] overflow-y-auto p-6 md:p-8">
                
                <div className="flex justify-between items-center mb-6">
                  <h3 className="text-xl md:text-2xl font-black text-slate-900 dark:text-white">
                    {editIdeaModel.id ? 'Edit Strategy Card Blueprint' : 'Publish New Strategy Card Blueprint'}
                  </h3>
                  <button 
                    onClick={() => { setIsAddingOrEditing(false); setEditIdeaModel(null); }}
                    className="text-slate-400 hover:text-white text-xl"
                  >
                    <i className="fa-solid fa-xmark"></i>
                  </button>
                </div>

                <form onSubmit={handleSaveIdea} className="space-y-6 text-xs md:text-sm">
                  
                  {/* Two Column Layout (English on Left, Hindi on Right) */}
                  <div className="grid grid-cols-1 md:grid-cols-2 gap-6">
                    
                    {/* ENGLISH FIELDS */}
                    <div className="space-y-4 bg-slate-50 dark:bg-slate-950 p-4 rounded-2xl border border-slate-200 dark:border-slate-800/60">
                      <h4 className="font-bold text-slate-900 dark:text-white border-b border-slate-200 dark:border-slate-800 pb-2 uppercase text-xs tracking-wider text-brand-500">
                        🇬🇧 English Language Specifications
                      </h4>
                      
                      <div>
                        <label className="block font-bold text-slate-600 dark:text-slate-300 mb-1">Title (English)*</label>
                        <input 
                          type="text"
                          required
                          value={editIdeaModel.titleEn}
                          onChange={(e) => setEditIdeaModel({ ...editIdeaModel, titleEn: e.target.value })}
                          placeholder="e.g. Organic Honey Distribution"
                          className="w-full bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 rounded-xl px-3 py-2 text-xs"
                        />
                      </div>

                      <div>
                        <label className="block font-bold text-slate-600 dark:text-slate-300 mb-1">Investment Format (English)</label>
                        <input 
                          type="text"
                          value={editIdeaModel.investmentEn}
                          onChange={(e) => setEditIdeaModel({ ...editIdeaModel, investmentEn: e.target.value })}
                          placeholder="e.g. ₹50,000 - ₹1.5 Lakh"
                          className="w-full bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 rounded-xl px-3 py-2 text-xs"
                        />
                      </div>

                      <div>
                        <label className="block font-bold text-slate-600 dark:text-slate-300 mb-1">Profit Format (English)</label>
                        <input 
                          type="text"
                          value={editIdeaModel.profitEn}
                          onChange={(e) => setEditIdeaModel({ ...editIdeaModel, profitEn: e.target.value })}
                          placeholder="e.g. 40% Margin"
                          className="w-full bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 rounded-xl px-3 py-2 text-xs"
                        />
                      </div>

                      <div>
                        <label className="block font-bold text-slate-600 dark:text-slate-300 mb-1">Summary (English)</label>
                        <textarea 
                          rows="3"
                          value={editIdeaModel.descEn}
                          onChange={(e) => setEditIdeaModel({ ...editIdeaModel, descEn: e.target.value })}
                          placeholder="Short introductory summary for the homepage list view..."
                          className="w-full bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 rounded-xl px-3 py-2 text-xs"
                        ></textarea>
                      </div>

                      <div>
                        <label className="block font-bold text-slate-600 dark:text-slate-300 mb-1">Setup Guide steps (English)</label>
                        <textarea 
                          rows="4"
                          value={editIdeaModel.setupEn}
                          onChange={(e) => setEditIdeaModel({ ...editIdeaModel, setupEn: e.target.value })}
                          placeholder="1. Step-1 detail&#10;2. Step-2 detail"
                          className="w-full bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 rounded-xl px-3 py-2 text-xs"
                        ></textarea>
                      </div>

                      <div>
                        <label className="block font-bold text-slate-600 dark:text-slate-300 mb-1">Marketing Strategy (English)</label>
                        <textarea 
                          rows="2"
                          value={editIdeaModel.marketingEn}
                          onChange={(e) => setEditIdeaModel({ ...editIdeaModel, marketingEn: e.target.value })}
                          placeholder="Target customers & acquisition methods..."
                          className="w-full bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 rounded-xl px-3 py-2 text-xs"
                        ></textarea>
                      </div>

                      <div>
                        <label className="block font-bold text-slate-600 dark:text-slate-300 mb-1">Financial Analysis (English)</label>
                        <textarea 
                          rows="2"
                          value={editIdeaModel.financialEn}
                          onChange={(e) => setEditIdeaModel({ ...editIdeaModel, financialEn: e.target.value })}
                          placeholder="Equipment pricing and raw materials model..."
                          className="w-full bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 rounded-xl px-3 py-2 text-xs"
                        ></textarea>
                      </div>
                    </div>

                    {/* HINDI FIELDS */}
                    <div className="space-y-4 bg-slate-50 dark:bg-slate-950 p-4 rounded-2xl border border-slate-200 dark:border-slate-800/60">
                      <h4 className="font-bold text-slate-900 dark:text-white border-b border-slate-200 dark:border-slate-800 pb-2 uppercase text-xs tracking-wider text-amber-500">
                        🇮🇳 हिंदी भाषा विशिष्ट विवरण
                      </h4>
                      
                      <div>
                        <label className="block font-bold text-slate-600 dark:text-slate-300 mb-1">शीर्षक (Hindi)*</label>
                        <input 
                          type="text"
                          required
                          value={editIdeaModel.titleHi}
                          onChange={(e) => setEditIdeaModel({ ...editIdeaModel, titleHi: e.target.value })}
                          placeholder="जैसे- जैविक शहद वितरण"
                          className="w-full bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 rounded-xl px-3 py-2 text-xs"
                        />
                      </div>

                      <div>
                        <label className="block font-bold text-slate-600 dark:text-slate-300 mb-1">निवेश का स्वरूप (Hindi)</label>
                        <input 
                          type="text"
                          value={editIdeaModel.investmentHi}
                          onChange={(e) => setEditIdeaModel({ ...editIdeaModel, investmentHi: e.target.value })}
                          placeholder="जैसे- ₹50,000 - ₹1.5 लाख"
                          className="w-full bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 rounded-xl px-3 py-2 text-xs"
                        />
                      </div>

                      <div>
                        <label className="block font-bold text-slate-600 dark:text-slate-300 mb-1">मुनाफा का स्वरूप (Hindi)</label>
                        <input 
                          type="text"
                          value={editIdeaModel.profitHi}
                          onChange={(e) => setEditIdeaModel({ ...editIdeaModel, profitHi: e.target.value })}
                          placeholder="जैसे- 40% शुद्ध मुनाफा"
                          className="w-full bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 rounded-xl px-3 py-2 text-xs"
                        />
                      </div>

                      <div>
                        <label className="block font-bold text-slate-600 dark:text-slate-300 mb-1">संक्षिप्त विवरण (Hindi)</label>
                        <textarea 
                          rows="3"
                          value={editIdeaModel.descHi}
                          onChange={(e) => setEditIdeaModel({ ...editIdeaModel, descHi: e.target.value })}
                          placeholder="होमपेज लिस्ट व्यू के लिए संक्षिप्त विवरण..."
                          className="w-full bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 rounded-xl px-3 py-2 text-xs"
                        ></textarea>
                      </div>

                      <div>
                        <label className="block font-bold text-slate-600 dark:text-slate-300 mb-1">सेटअप गाइड चरण (Hindi)</label>
                        <textarea 
                          rows="4"
                          value={editIdeaModel.setupHi}
                          onChange={(e) => setEditIdeaModel({ ...editIdeaModel, setupHi: e.target.value })}
                          placeholder="1. चरण-1 विवरण&#10;2. चरण-2 विवरण"
                          className="w-full bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 rounded-xl px-3 py-2 text-xs"
                        ></textarea>
                      </div>

                      <div>
                        <label className="block font-bold text-slate-600 dark:text-slate-300 mb-1">मार्केटिंग रणनीति (Hindi)</label>
                        <textarea 
                          rows="2"
                          value={editIdeaModel.marketingHi}
                          onChange={(e) => setEditIdeaModel({ ...editIdeaModel, marketingHi: e.target.value })}
                          placeholder="लक्षित ग्राहक और उन तक पहुंचने की रणनीति..."
                          className="w-full bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 rounded-xl px-3 py-2 text-xs"
                        ></textarea>
                      </div>

                      <div>
                        <label className="block font-bold text-slate-600 dark:text-slate-300 mb-1">वित्तीय विश्लेषण (Hindi)</label>
                        <textarea 
                          rows="2"
                          value={editIdeaModel.financialHi}
                          onChange={(e) => setEditIdeaModel({ ...editIdeaModel, financialHi: e.target.value })}
                          placeholder="उपकरण की लागत और कच्चे माल की जानकारी..."
                          className="w-full bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 rounded-xl px-3 py-2 text-xs"
                        ></textarea>
                      </div>
                    </div>

                  </div>

                  {/* GLOBAL STRATEGY SPECS */}
                  <div className="bg-slate-100 dark:bg-slate-950 p-4 rounded-2xl border border-slate-200 dark:border-slate-800 space-y-4">
                    <h4 className="font-bold text-slate-800 dark:text-white uppercase text-xs">🛠️ Metadata Classification</h4>
                    
                    <div className="grid grid-cols-1 md:grid-cols-4 gap-4">
                      <div>
                        <label className="block text-xs font-semibold mb-1">Strategic Category Vertical</label>
                        <select 
                          value={editIdeaModel.category}
                          onChange={(e) => setEditIdeaModel({ ...editIdeaModel, category: e.target.value })}
                          className="w-full bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 rounded-xl px-3 py-2 text-xs focus:ring-1 focus:ring-brand-500"
                        >
                          <option value="ai">AI Ideas</option>
                          <option value="village">Village Business</option>
                          <option value="online">Online Business</option>
                          <option value="student">Student Business</option>
                          <option value="women">Women Business</option>
                          <option value="franchise">Franchise Business</option>
                          <option value="low-investment">Low Investment</option>
                        </select>
                      </div>

                      <div>
                        <label className="block text-xs font-semibold mb-1">Investment Bracket</label>
                        <select 
                          value={editIdeaModel.investmentLevel}
                          onChange={(e) => setEditIdeaModel({ ...editIdeaModel, investmentLevel: e.target.value })}
                          className="w-full bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 rounded-xl px-3 py-2 text-xs focus:ring-1 focus:ring-brand-500"
                        >
                          <option value="low">Low Investment</option>
                          <option value="medium">Medium Capital</option>
                          <option value="high">High Capital</option>
                        </select>
                      </div>

                      <div>
                        <label className="block text-xs font-semibold mb-1">Setup Complexity Level</label>
                        <select 
                          value={editIdeaModel.difficulty}
                          onChange={(e) => setEditIdeaModel({ ...editIdeaModel, difficulty: e.target.value })}
                          className="w-full bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 rounded-xl px-3 py-2 text-xs focus:ring-1 focus:ring-brand-500"
                        >
                          <option value="easy">Easy Setup</option>
                          <option value="moderate">Moderate Complexity</option>
                          <option value="hard">Hard Setup</option>
                        </select>
                      </div>

                      <div className="flex items-center space-x-6 pt-5">
                        <label className="flex items-center space-x-2 cursor-pointer">
                          <input 
                            type="checkbox"
                            checked={editIdeaModel.isFeatured}
                            onChange={(e) => setEditIdeaModel({ ...editIdeaModel, isFeatured: e.target.checked })}
                            className="rounded text-brand-600 focus:ring-brand-500"
                          />
                          <span className="text-xs font-bold uppercase">Mark Featured</span>
                        </label>

                        <label className="flex items-center space-x-2 cursor-pointer">
                          <input 
                            type="checkbox"
                            checked={editIdeaModel.isTrending}
                            onChange={(e) => setEditIdeaModel({ ...editIdeaModel, isTrending: e.target.checked })}
                            className="rounded text-brand-600 focus:ring-brand-500"
                          />
                          <span className="text-xs font-bold uppercase text-red-500">Mark Trending</span>
                        </label>
                      </div>
                    </div>
                  </div>

                  {/* Submission and Dismissal Bar */}
                  <div className="flex justify-end space-x-3 pt-4 border-t border-slate-200 dark:border-slate-800">
                    <button 
                      type="button"
                      onClick={() => { setIsAddingOrEditing(false); setEditIdeaModel(null); }}
                      className="bg-slate-100 hover:bg-slate-200 dark:bg-slate-800 dark:hover:bg-slate-700 text-slate-700 dark:text-slate-200 font-bold px-6 py-2.5 rounded-xl text-xs"
                    >
                      {t('cancel')}
                    </button>
                    <button 
                      type="submit"
                      className="bg-brand-600 hover:bg-brand-700 text-white font-bold px-8 py-2.5 rounded-xl text-xs"
                    >
                      {t('save')}
                    </button>
                  </div>

                </form>

              </div>
            </div>
          )}

        </div>
      );
    }

    const container = document.getElementById('root');
    const root = ReactDOM.createRoot(container);
    root.render(<App />);
  </script>
</body>
</html>

```
