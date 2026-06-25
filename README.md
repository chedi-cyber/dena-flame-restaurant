<!DOCTYPE html>
<html lang="en" class="scroll-smooth">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Dena Flame Restaurant | Premium Grill & Steakhouse Frechen</title>
    <meta name="description" content="Experience premium open-flame grill specialties, fine cuts, and exceptional dining in Frechen. Book your table online.">
    
    <!-- Tailwind CSS CDN -->
    <script src="https://cdn.jsdelivr.net/npm/@tailwindcss/browser@4"></script>
    
    <!-- Google Fonts -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600&family=Playfair+Display:ital,wght@0,600;0,700;1,400&display=swap" rel="stylesheet">

    <!-- Custom Style Layer for Fine-Tuning Core Visuals -->
    <style>
        body {
            font-family: 'Inter', sans-serif;
            background-color: #0B0B0C;
        }
        .font-serif {
            font-family: 'Playfair Display', serif;
        }
        .glass-panel {
            background: rgba(20, 20, 22, 0.65);
            backdrop-filter: blur(14px);
            -webkit-backdrop-filter: blur(14px);
            border: 1px solid rgba(255, 255, 255, 0.04);
        }
        .glass-nav {
            background: rgba(11, 11, 12, 0.85);
            backdrop-filter: blur(20px);
            -webkit-backdrop-filter: blur(20px);
            border-bottom: 1px solid rgba(255, 255, 255, 0.03);
        }
        /* Custom subtle custom scrollbar styling */
        ::-webkit-scrollbar {
            width: 8px;
            height: 8px;
        }
        ::-webkit-scrollbar-track {
            background: #0B0B0C;
        }
        ::-webkit-scrollbar-thumb {
            background: #1F1F23;
            border-radius: 4px;
        }
        ::-webkit-scrollbar-thumb:hover {
            background: #FF5A1F;
        }
    </style>

    <!-- Local SEO Structured JSON-LD Data Schema -->
    <script type="application/ld+json">
    {
      "@context": "https://schema.org",
      "@type": "Restaurant",
      "name": "Dena Flame Restaurant",
      "image": "https://images.unsplash.com/photo-1544025162-d76694265947?auto=format&fit=crop&w=1200&q=80",
      "address": {
        "@type": "PostalAddress",
        "streetAddress": "Kölner Str. 119",
        "addressLocality": "Frechen",
        "postalCode": "50226",
        "addressCountry": "DE"
      },
      "geo": {
        "@type": "GeoCoordinates",
        "latitude": 50.9139604,
        "longitude": 6.821574
      },
      "url": "https://denaflame-restaurant.de",
      "telephone": "+492234123456",
      "priceRange": "$$$",
      "servesCuisine": "Grill, Steakhouse, International",
      "openingHoursSpecification": [
        {
          "@type": "OpeningHoursSpecification",
          "dayOfWeek": ["Monday", "Tuesday", "Wednesday", "Thursday", "Friday", "Saturday", "Sunday"],
          "opens": "12:00",
          "closes": "23:00"
        }
      ]
    }
    </script>
</head>
<body class="text-neutral-100 antialiased overflow-x-hidden selection:bg-[#FF5A1F] selection:text-white">

    <!-- 1. NAVIGATION BAR -->
    <nav class="glass-nav fixed top-0 left-0 right-0 z-50 transition-all duration-300">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="flex items-center justify-between h-20">
                <!-- Branding Header -->
                <div class="flex-shrink-0">
                    <a href="#" class="font-serif text-2xl tracking-wide font-bold bg-gradient-to-r from-white via-neutral-200 to-[#FF5A1F] bg-clip-text text-transparent">
                        DENA FLAME
                    </a>
                </div>
                <!-- Interactive Desktop Direct Menu Nodes -->
                <div class="hidden md:flex items-center space-x-10 text-sm font-medium tracking-wide">
                    <a href="#about" class="text-neutral-400 hover:text-white transition-colors">OUR STORY</a>
                    <a href="#menu" class="text-neutral-400 hover:text-white transition-colors">THE MENU</a>
                    <a href="#reservation" class="text-neutral-400 hover:text-white transition-colors">RESERVATIONS</a>
                    <a href="#location" class="text-neutral-400 hover:text-white transition-colors">LOCATION & HOURS</a>
                </div>
                <!-- Immediate Conversion Target Action Button -->
                <div class="hidden md:block">
                    <a href="#reservation" class="inline-flex items-center justify-center px-5 py-2.5 rounded-sm bg-[#FF5A1F] hover:bg-[#D93800] text-white text-xs font-semibold tracking-widest uppercase transition-all duration-300 transform hover:-translate-y-0.5">
                        BOOK A TABLE
                    </a>
                </div>
                <!-- Dynamic Mobile Menu Trigger Toggle -->
                <div class="md:hidden">
                    <button id="mobile-menu-btn" class="text-neutral-400 hover:text-white focus:outline-none p-2" aria-label="Toggle menu">
                        <svg class="h-6 w-6" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                            <path id="menu-icon" stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16M4 18h16" />
                        </svg>
                    </button>
                </div>
            </div>
        </div>
        <!-- Collapsible Mobile Dropdown Sub-Tree Element -->
        <div id="mobile-menu" class="hidden md:hidden border-t border-neutral-900 bg-[#0B0B0C]/95 backdrop-blur-xl px-4 pt-4 pb-6 space-y-3">
            <a href="#about" class="block px-3 py-2 rounded text-base font-medium text-neutral-300 hover:bg-neutral-900 hover:text-white transition-all">OUR STORY</a>
            <a href="#menu" class="block px-3 py-2 rounded text-base font-medium text-neutral-300 hover:bg-neutral-900 hover:text-white transition-all">THE MENU</a>
            <a href="#reservation" class="block px-3 py-2 rounded text-base font-medium text-neutral-300 hover:bg-neutral-900 hover:text-white transition-all">RESERVATIONS</a>
            <a href="#location" class="block px-3 py-2 rounded text-base font-medium text-neutral-300 hover:bg-neutral-900 hover:text-white transition-all">LOCATION & HOURS</a>
            <a href="#reservation" class="block text-center mx-3 mt-4 px-4 py-3 rounded-sm bg-[#FF5A1F] text-white text-sm font-semibold tracking-wider uppercase">BOOK A TABLE</a>
        </div>
    </nav>

    <!-- 2. IMMERSIVE HERO SECTION -->
    <header class="relative h-screen flex items-center justify-center overflow-hidden">
        <!-- Visual Backdrop Buffer Layer: Ambient Dark Cinematic Theme Asset fallback -->
        <div class="absolute inset-0 z-0">
            <img src="https://images.unsplash.com/photo-1544025162-d76694265947?auto=format&fit=crop&w=1920&q=80" class="w-full h-full object-cover scale-105 animate-[subtlePulse_20s_infinite_ease-in-out]" alt="Flames over high-end grill specialties close up view">
            <!-- Smooth Gradient Overlay Mask Layer -->
            <div class="absolute inset-0 bg-gradient-to-t from-[#0B0B0C] via-[#0B0B0C]/60 to-transparent"></div>
            <div class="absolute inset-0 bg-gradient-to-r from-[#0B0B0C]/40 via-transparent to-[#0B0B0C]/40"></div>
        </div>
        
        <!-- Text Hero Content Area Node Block Container Grid -->
        <div class="relative z-10 max-w-5xl mx-auto px-4 sm:px-6 lg:px-8 text-center mt-12">
            <span class="inline-flex items-center gap-2 px-3 py-1 rounded-full border border-neutral-700 bg-neutral-900/60 text-[#FF5A1F] text-xs font-medium tracking-widest uppercase mb-6 animate-fade-in">
                <span class="w-1.5 h-1.5 rounded-full bg-[#FF5A1F] animate-ping"></span> Fine Dining Grill Experience
            </span>
            <h1 class="font-serif text-5xl sm:text-7xl lg:text-8xl font-bold tracking-tight text-white mb-6 leading-tight">
                Where Fire Meets <br><span class="text-transparent bg-clip-text bg-gradient-to-r from-[#FF5A1F] to-[#F39C12]">Culinary Artistry</span>
            </h1>
            <p class="max-w-2xl mx-auto text-base sm:text-lg text-neutral-400 mb-10 leading-relaxed font-light">
                Indulge in carefully sourced cuts, cooked to smoky perfection over open beechwood fires. Experience a masterclass in texture, spice, and temperature in Frechen.
            </p>
            <div class="flex flex-col sm:flex-row items-center justify-center gap-4">
                <a href="#menu" class="w-full sm:w-auto text-center px-8 py-4 bg-[#FF5A1F] hover:bg-[#D93800] text-white text-xs font-semibold tracking-widest uppercase rounded-sm transition-all duration-300">
                    EXPLORE THE MENU
                </a>
                <a href="#reservation" class="w-full sm:w-auto text-center px-8 py-4 bg-transparent hover:bg-white/5 text-white border border-neutral-700 hover:border-white text-xs font-semibold tracking-widest uppercase rounded-sm transition-all duration-300">
                    SECURE A TABLE
                </a>
            </div>
        </div>

        <!-- Scroll Indicator Element -->
        <div class="absolute bottom-8 left-1/2 transform -translate-x-1/2 z-10 hidden sm:block">
            <a href="#about" class="text-neutral-500 hover:text-white transition-colors duration-300 flex flex-col items-center gap-2 text-xs tracking-widest">
                SCROLL DOWN
                <svg class="h-4 w-4 animate-bounce text-[#FF5A1F]" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 14l-7 7m0 0l-7-7m7 7V3" />
                </svg>
            </a>
        </div>
    </header>

    <!-- 3. BRAND IDENTITY & ATMOSPHERE STORY SECTION -->
    <section id="about" class="py-24 sm:py-32 relative bg-[#0B0B0C]">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="grid grid-cols-1 lg:grid-cols-2 gap-16 lg:gap-24 items-center">
                
                <!-- Left Column text layout container module -->
                <div>
                    <span class="text-[#FF5A1F] text-xs font-semibold tracking-widest uppercase block mb-3">THE ANCESTRAL CRAFT</span>
                    <h2 class="font-serif text-3xl sm:text-4xl lg:text-5xl font-bold tracking-tight text-white mb-6 leading-tight">
                        Honoring the Pure Element of Charcoal Open-Flame Cooking
                    </h2>
                    <p class="text-neutral-400 text-base leading-relaxed mb-6 font-light">
                        At Dena Flame, we believe the best flavor profiles are locked inside simplicity. Our specialized artisanal custom grill architecture exposes premium dry-aged steaks, skewers, and seasonal vegetables to carefully targeted wood embers.
                    </p>
                    <p class="text-neutral-400 text-base leading-relaxed mb-8 font-light">
                        This historic execution ensures crisp carmelized outer crust seals while retaining moisture and tender internal textures. Each plate pays deep homage to centuries-old culinary fires right here in the Cologne basin.
                    </p>
                    
                    <!-- Core Performance Metrics Table Block UI element -->
                    <div class="grid grid-cols-3 gap-6 border-t border-neutral-900 pt-8">
                        <div>
                            <span class="block font-serif text-3xl font-bold text-white mb-1">100%</span>
                            <span class="block text-xs text-neutral-500 tracking-wider uppercase">Premium Cuts</span>
                        </div>
                        <div>
                            <span class="block font-serif text-3xl font-bold text-white mb-1">800°C</span>
                            <span class="block text-xs text-neutral-500 tracking-wider uppercase">Searing Heat</span>
                        </div>
                        <div>
                            <span class="block font-serif text-3xl font-bold text-white mb-1">28 Days</span>
                            <span class="block text-xs text-neutral-500 tracking-wider uppercase">Dry Aging Process</span>
                        </div>
                    </div>
                </div>

                <!-- Right Column Visual Card Feature Module Layout -->
                <div class="relative">
                    <div class="aspect-[4/5] rounded-sm overflow-hidden border border-neutral-900 relative z-10">
                        <img src="https://images.unsplash.com/photo-1555396273-367ea4eb4db5?auto=format&fit=crop&w=1000&q=80" class="w-full h-full object-cover" alt="Interior mood lighting elegant dining room table sets at Dena Flame">
                    </div>
                    <!-- Decorative Underlying Glass Frame Grid Backing Accent element -->
                    <div class="absolute -bottom-6 -left-6 w-48 h-48 rounded-sm bg-gradient-to-tr from-[#FF5A1F]/20 to-transparent -z-0 blur-xl"></div>
                </div>

            </div>
        </div>
    </section>

    <!-- 4. DYNAMIC MENU HIGHLIGHT ENGINE CONTAINER (TAB DRIVEN SLIDER UX) -->
    <section id="menu" class="py-24 bg-[#141416] border-y border-neutral-900 relative">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            
            <div class="text-center max-w-3xl mx-auto mb-16">
                <span class="text-[#FF5A1F] text-xs font-semibold tracking-widest uppercase block mb-3">CURATED SELECTIONS</span>
                <h2 class="font-serif text-4xl sm:text-5xl font-bold text-white tracking-tight">The Culinary Lineup</h2>
                <div class="w-12 h-1 bg-[#FF5A1F] mx-auto mt-4 rounded-full"></div>
            </div>

            <!-- Sticky-Inspired Smooth Swiping Horizontal Category Selector Ribbon Control Node -->
            <div class="flex justify-start md:justify-center items-center overflow-x-auto pb-4 mb-12 space-x-2 no-scrollbar scroll-smooth mask-linear-edge">
                <button onclick="switchMenuTab('signatures')" id="tab-signatures" class="menu-tab-btn whitespace-nowrap px-6 py-3 rounded-full text-xs font-semibold uppercase tracking-widest transition-all duration-300 bg-[#FF5A1F] text-white">
                    🔥 Signatures
                </button>
                <button onclick="switchMenuTab('steaks')" id="tab-steaks" class="menu-tab-btn whitespace-nowrap px-6 py-3 rounded-full text-xs font-semibold uppercase tracking-widest transition-all duration-300 bg-neutral-900 text-neutral-400 hover:text-white border border-neutral-800">
                    🥩 Steaks & Mains
                </button>
                <button onclick="switchMenuTab('starters')" id="tab-starters" class="menu-tab-btn whitespace-nowrap px-6 py-3 rounded-full text-xs font-semibold uppercase tracking-widest transition-all duration-300 bg-neutral-900 text-neutral-400 hover:text-white border border-neutral-800">
                    🥗 Starters
                </button>
                <button onclick="switchMenuTab('drinks')" id="tab-drinks" class="menu-tab-btn whitespace-nowrap px-6 py-3 rounded-full text-xs font-semibold uppercase tracking-widest transition-all duration-300 bg-neutral-900 text-neutral-400 hover:text-white border border-neutral-800">
                    🍹 Cocktails & Wine
                </button>
            </div>

            <!-- Category Grid Displays Container Interface Structure -->
            <!-- Sub Category Node Grid 1: SIGNATURES -->
            <div id="content-signatures" class="menu-content-grid grid grid-cols-1 md:grid-cols-2 gap-8 active">
                <!-- Item Block -->
                <div class="glass-panel p-6 rounded-sm group hover:border-[#FF5A1F]/30 transition-all duration-300 flex items-start gap-4">
                    <div class="w-24 h-24 rounded-sm overflow-hidden bg-neutral-900 flex-shrink-0">
                        <img src="https://images.unsplash.com/photo-1544025162-d76694265947?auto=format&fit=crop&w=150&q=80" alt="Dena Smokehouse Burger platter" class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-500">
                    </div>
                    <div class="flex-grow">
                        <div class="flex justify-between items-baseline mb-1">
                            <h3 class="text-base font-medium text-white group-hover:text-[#FF5A1F] transition-colors">Dena Smokehouse Burger</h3>
                            <span class="text-sm font-serif font-semibold text-[#FF5A1F]">€18.50</span>
                        </div>
                        <p class="text-xs text-neutral-400 font-light leading-relaxed">250g premium beef patty, charred over beechwood embers, melted sharp cheddar, signature smoked onion jam, toasted brioche bun.</p>
                    </div>
                </div>
                <!-- Item Block -->
                <div class="glass-panel p-6 rounded-sm group hover:border-[#FF5A1F]/30 transition-all duration-300 flex items-start gap-4">
                    <div class="w-24 h-24 rounded-sm overflow-hidden bg-neutral-900 flex-shrink-0">
                        <img src="https://images.unsplash.com/photo-1603048588665-791ca8aea617?auto=format&fit=crop&w=150&q=80" alt="Flame Grilled Lamb Chops plate" class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-500">
                    </div>
                    <div class="flex-grow">
                        <div class="flex justify-between items-baseline mb-1">
                            <h3 class="text-base font-medium text-white group-hover:text-[#FF5A1F] transition-colors">Charcoal Lamb Chops</h3>
                            <span class="text-sm font-serif font-semibold text-[#FF5A1F]">€26.00</span>
                        </div>
                        <p class="text-xs text-neutral-400 font-light leading-relaxed">Marinated in wild mediterranean garlic-rosemary emulsion, flame-seared medium-rare, served with roasted seasonal hearth root vectors.</p>
                    </div>
                </div>
            </div>

            <!-- Sub Category Node Grid 2: STEAKS (Hidden by Default) -->
            <div id="content-steaks" class="menu-content-grid grid grid-cols-1 md:grid-cols-2 gap-8 hidden">
                <!-- Item Block -->
                <div class="glass-panel p-6 rounded-sm group hover:border-[#FF5A1F]/30 transition-all duration-300 flex items-start gap-4">
                    <div class="w-24 h-24 rounded-sm overflow-hidden bg-neutral-900 flex-shrink-0">
                        <img src="https://images.unsplash.com/photo-1546964124-0cce460f38ef?auto=format&fit=crop&w=150&q=80" alt="Dry aged Ribeye steak" class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-500">
                    </div>
                    <div class="flex-grow">
                        <div class="flex justify-between items-baseline mb-1">
                            <h3 class="text-base font-medium text-white group-hover:text-[#FF5A1F] transition-colors">Dry-Aged Ribeye (350g)</h3>
                            <span class="text-sm font-serif font-semibold text-[#FF5A1F]">€38.00</span>
                        </div>
                        <p class="text-xs text-neutral-400 font-light leading-relaxed">28-day salt-brick dry-aged steak cut. Superior marbling score, cooked directly onto open flame grids. Topped with pure clarified bone marrow butter.</p>
                    </div>
                </div>
                <!-- Item Block -->
                <div class="glass-panel p-6 rounded-sm group hover:border-[#FF5A1F]/30 transition-all duration-300 flex items-start gap-4">
                    <div class="w-24 h-24 rounded-sm overflow-hidden bg-neutral-900 flex-shrink-0">
                        <img src="https://images.unsplash.com/photo-1544025162-d76694265947?auto=format&fit=crop&w=150&q=80" alt="Beef Tenderloin filet mignon" class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-500">
                    </div>
                    <div class="flex-grow">
                        <div class="flex justify-between items-baseline mb-1">
                            <h3 class="text-base font-medium text-white group-hover:text-[#FF5A1F] transition-colors">Prime Filet Mignon (250g)</h3>
                            <span class="text-sm font-serif font-semibold text-[#FF5A1F]">€34.50</span>
                        </div>
                        <p class="text-xs text-neutral-400 font-light leading-relaxed">The ultimate tender cut, center-focused lean profile. Gently kissed by oak smoke, finished with dynamic house-blended sea salt flakes.</p>
                    </div>
                </div>
            </div>

            <!-- Sub Category Node Grid 3: STARTERS (Hidden by Default) -->
            <div id="content-starters" class="menu-content-grid grid grid-cols-1 md:grid-cols-2 gap-8 hidden">
                <!-- Item Block -->
                <div class="glass-panel p-6 rounded-sm group hover:border-[#FF5A1F]/30 transition-all duration-300 flex items-start gap-4">
                    <div class="w-24 h-24 rounded-sm overflow-hidden bg-neutral-900 flex-shrink-0">
                        <img src="https://images.unsplash.com/photo-1540420773420-3366772f4999?auto=format&fit=crop&w=150&q=80" alt="Flame Charred Burrata salad" class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-500">
                    </div>
                    <div class="flex-grow">
                        <div class="flex justify-between items-baseline mb-1">
                            <h3 class="text-base font-medium text-white group-hover:text-[#FF5A1F] transition-colors">Charred Heirloom & Burrata</h3>
                            <span class="text-sm font-serif font-semibold text-[#FF5A1F]">€12.50</span>
                        </div>
                        <p class="text-xs text-neutral-400 font-light leading-relaxed">Flash-grilled heirloom cherry tomatoes, creamy authentic burrata heart core, aged dark balsamic Reduction glaze, hot micro-basil pesto oil.</p>
                    </div>
                </div>
                <!-- Item Block -->
                <div class="glass-panel p-6 rounded-sm group hover:border-[#FF5A1F]/30 transition-all duration-300 flex items-start gap-4">
                    <div class="w-24 h-24 rounded-sm overflow-hidden bg-neutral-900 flex-shrink-0">
                        <img src="https://images.unsplash.com/photo-1547592180-85f173990554?auto=format&fit=crop&w=150&q=80" alt="Smoked Octopus carpaccio plate" class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-500">
                    </div>
                    <div class="flex-grow">
                        <div class="flex justify-between items-baseline mb-1">
                            <h3 class="text-base font-medium text-white group-hover:text-[#FF5A1F] transition-colors">Wood-Smoked Octopus</h3>
                            <span class="text-sm font-serif font-semibold text-[#FF5A1F]">€16.00</span>
                        </div>
                        <p class="text-xs text-neutral-400 font-light leading-relaxed">Crisp wood-fired tentacle medallion discs, lemon-infused saffron aioli backdrop canvas, wild pickled caper stems, fingerling chip crunch overlays.</p>
                    </div>
                </div>
            </div>

            <!-- Sub Category Node Grid 4: DRINKS (Hidden by Default) -->
            <div id="content-drinks" class="menu-content-grid grid grid-cols-1 md:grid-cols-2 gap-8 hidden">
                <!-- Item Block -->
                <div class="glass-panel p-6 rounded-sm group hover:border-[#FF5A1F]/30 transition-all duration-300 flex items-start gap-4">
                    <div class="w-24 h-24 rounded-sm overflow-hidden bg-neutral-900 flex-shrink-0">
                        <img src="https://images.unsplash.com/photo-1514362545857-3bc16c4c7d1b?auto=format&fit=crop&w=150&q=80" alt="Smoked Orange Old Fashioned cocktail glass" class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-500">
                    </div>
                    <div class="flex-grow">
                        <div class="flex justify-between items-baseline mb-1">
                            <h3 class="text-base font-medium text-white group-hover:text-[#FF5A1F] transition-colors">Smoked Orange Old Fashioned</h3>
                            <span class="text-sm font-serif font-semibold text-[#FF5A1F]">€14.00</span>
                        </div>
                        <p class="text-xs text-neutral-400 font-light leading-relaxed">Premium barrel-matured bourbon whiskey, aromatic orange bitters, hand-charred cherrywood smoke cloud injection container envelope.</p>
                    </div>
                </div>
                <!-- Item Block -->
                <div class="glass-panel p-6 rounded-sm group hover:border-[#FF5A1F]/30 transition-all duration-300 flex items-start gap-4">
                    <div class="w-24 h-24 rounded-sm overflow-hidden bg-neutral-900 flex-shrink-0">
                        <img src="https://images.unsplash.com/photo-1510812431401-41d2bd2722f3?auto=format&fit=crop&w=150&q=80" alt="Deep rich red wine glass pour selection" class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-500">
                    </div>
                    <div class="flex-grow">
                        <div class="flex justify-between items-baseline mb-1">
                            <h3 class="text-base font-medium text-white group-hover:text-[#FF5A1F] transition-colors">Reserve Syrah / Malbec Blends</h3>
                            <span class="text-sm font-serif font-semibold text-[#FF5A1F]">€9.50 / Glass</span>
                        </div>
                        <p class="text-xs text-neutral-400 font-light leading-relaxed">Deep volcanic mineral heavy profiles, dark blackberry profiles. Hand-picked specifically to pair with our dry-aged beef items.</p>
                    </div>
                </div>
            </div>

        </div>
    </section>

    <!-- 5. FRICTIONLESS INLINE RESERVATION WIZARD PLATFORM MODULE -->
    <section id="reservation" class="py-24 sm:py-32 relative bg-[#0B0B0C]">
        <!-- Full-Frame Ambient Backing Elements -->
        <div class="absolute right-0 bottom-0 top-0 w-1/3 opacity-15 hidden lg:block pointer-events-none">
            <img src="https://images.unsplash.com/photo-1544025162-d76694265947?auto=format&fit=crop&w=800&q=80" class="w-full h-full object-cover grayscale" alt="Structural side aesthetic render">
            <div class="absolute inset-0 bg-gradient-to-r from-[#0B0B0C] to-transparent"></div>
        </div>

        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
            <div class="text-center max-w-2xl mx-auto mb-12">
                <span class="text-[#FF5A1F] text-xs font-semibold tracking-widest uppercase block mb-3">SECURE SEATING</span>
                <h2 class="font-serif text-4xl font-bold text-white tracking-tight">Reserve Your Table</h2>
                <p class="text-neutral-400 text-xs font-light mt-2">Immediate digital verification confirmation generated upon receipt.</p>
            </div>

            <!-- Multistep Interactive Processing Wizard Interface Frame Component -->
            <div class="glass-panel rounded-sm p-6 sm:p-10 border border-neutral-900 shadow-2xl relative overflow-hidden">
                
                <!-- Steps Status Indicators Progress Nodes Segment -->
                <div class="flex items-center justify-between mb-10 max-w-md mx-auto relative z-10">
                    <div class="flex flex-col items-center gap-2">
                        <div id="step-indicator-1" class="w-8 h-8 rounded-full flex items-center justify-center text-xs font-bold bg-[#FF5A1F] text-white transition-all duration-300">1</div>
                        <span class="text-[10px] uppercase font-semibold tracking-wider text-white">Party Size</span>
                    </div>
                    <div class="flex-grow h-[1px] bg-neutral-800 mx-4 mb-4">
                        <div id="step-line-1" class="h-full bg-[#FF5A1F] w-0 transition-all duration-500"></div>
                    </div>
                    <div class="flex flex-col items-center gap-2">
                        <div id="step-indicator-2" class="w-8 h-8 rounded-full flex items-center justify-center text-xs font-bold bg-neutral-900 text-neutral-500 border border-neutral-800 transition-all duration-300">2</div>
                        <span class="text-[10px] uppercase font-semibold tracking-wider text-neutral-500" id="step-label-2">Schedule</span>
                    </div>
                    <div class="flex-grow h-[1px] bg-neutral-800 mx-4 mb-4">
                        <div id="step-line-2" class="h-full bg-[#FF5A1F] w-0 transition-all duration-500"></div>
                    </div>
                    <div class="flex flex-col items-center gap-2">
                        <div id="step-indicator-3" class="w-8 h-8 rounded-full flex items-center justify-center text-xs font-bold bg-neutral-900 text-neutral-500 border border-neutral-800 transition-all duration-300">3</div>
                        <span class="text-[10px] uppercase font-semibold tracking-wider text-neutral-500" id="step-label-3">Contact</span>
                    </div>
                </div>

                <!-- FORM WIZARD FRAME CORE -->
                <form id="reservation-wizard" onsubmit="handleFormSubmission(event)" class="relative z-10">
                    
                    <!-- STEP 1 VIEW NODE: PARTY SIZE PILLS SELECTOR -->
                    <div id="wizard-step-view-1" class="wizard-step-view block space-y-6 animate-fade-in">
                        <label class="block text-center text-sm font-medium text-neutral-300 mb-4">How many guests are joining us?</label>
                        <div class="grid grid-cols-2 sm:grid-cols-4 gap-4 max-w-xl mx-auto">
                            <button type="button" onclick="selectPartySize(2)" class="party-size-pill py-4 rounded-sm border border-neutral-800 bg-neutral-900 text-sm font-medium text-white hover:border-[#FF5A1F] transition-all">2 Guests</button>
                            <button type="button" onclick="selectPartySize(4)" class="party-size-pill py-4 rounded-sm border border-neutral-800 bg-neutral-900 text-sm font-medium text-white hover:border-[#FF5A1F] transition-all">4 Guests</button>
                            <button type="button" onclick="selectPartySize(6)" class="party-size-pill py-4 rounded-sm border border-neutral-800 bg-neutral-900 text-sm font-medium text-white hover:border-[#FF5A1F] transition-all">6 Guests</button>
                            <button type="button" onclick="selectPartySize('6+')" class="party-size-pill py-4 rounded-sm border border-neutral-800 bg-neutral-900 text-sm font-medium text-white hover:border-[#FF5A1F] transition-all">Event (6+)</button>
                        </div>
                        <input type="hidden" id="input-party-size" required>
                        <div class="pt-6 flex justify-center">
                            <button type="button" onclick="advanceToStep(2)" class="px-8 py-3 bg-[#FF5A1F] hover:bg-[#D93800] text-white text-xs font-semibold tracking-widest uppercase rounded-sm transition-all duration-300 opacity-50 cursor-not-allowed" id="next-btn-1" disabled>
                                CONTINUE
                            </button>
                        </div>
                    </div>

                    <!-- STEP 2 VIEW NODE: CALENDAR + AVAILABLE TIMES GRID -->
                    <div id="wizard-step-view-2" class="wizard-step-view hidden space-y-6">
                        <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
                            <div>
                                <label class="block text-xs font-semibold uppercase tracking-wider text-neutral-400 mb-2">Select Date</label>
                                <input type="date" id="input-date" onchange="validateStepTwoInputs()" class="w-full bg-neutral-900 border border-neutral-800 rounded-sm px-4 py-3 text-sm text-white focus:outline-none focus:border-[#FF5A1F]" required>
                            </div>
                            <div>
                                <label class="block text-xs font-semibold uppercase tracking-wider text-neutral-400 mb-2">Select Time Slot</label>
                                <div class="grid grid-cols-3 gap-2">
                                    <button type="button" onclick="selectTimeSlot('17:00')" class="time-slot-pill py-2.5 rounded-sm bg-neutral-900 border border-neutral-800 text-xs font-medium text-white hover:border-[#FF5A1F] transition-all">17:00</button>
                                    <button type="button" onclick="selectTimeSlot('18:30')" class="time-slot-pill py-2.5 rounded-sm bg-neutral-900 border border-neutral-800 text-xs font-medium text-white hover:border-[#FF5A1F] transition-all">18:30</button>
                                    <button type="button" onclick="selectTimeSlot('19:00')" class="time-slot-pill py-2.5 rounded-sm bg-neutral-900 border border-neutral-800 text-xs font-medium text-white hover:border-[#FF5A1F] transition-all">19:00</button>
                                    <button type="button" onclick="selectTimeSlot('20:30')" class="time-slot-pill py-2.5 rounded-sm bg-neutral-900 border border-neutral-800 text-xs font-medium text-white hover:border-[#FF5A1F] transition-all">20:30</button>
                                    <button type="button" onclick="selectTimeSlot('21:00')" class="time-slot-pill py-2.5 rounded-sm bg-neutral-900 border border-neutral-800 text-xs font-medium text-white hover:border-[#FF5A1F] transition-all">21:00</button>
                                    <button type="button" onclick="selectTimeSlot('22:00')" class="time-slot-pill py-2.5 rounded-sm bg-neutral-900 border border-neutral-800 text-xs font-medium text-white hover:border-[#FF5A1F] transition-all">22:00</button>
                                </div>
                                <input type="hidden" id="input-time" required>
                            </div>
                        </div>
                        <div class="pt-6 flex justify-between items-center border-t border-neutral-900">
                            <button type="button" onclick="advanceToStep(1)" class="text-xs text-neutral-400 hover:text-white uppercase font-semibold tracking-wider transition-colors">BACK</button>
                            <button type="button" onclick="advanceToStep(3)" class="px-8 py-3 bg-[#FF5A1F] hover:bg-[#D93800] text-white text-xs font-semibold tracking-widest uppercase rounded-sm transition-all duration-300 opacity-50 cursor-not-allowed" id="next-btn-2" disabled>
                                CONTINUE
                            </button>
                        </div>
                    </div>

                    <!-- STEP 3 VIEW NODE: CORE PERSONAL IDENTIFIER CONTACT DETAILED PATH -->
                    <div id="wizard-step-view-3" class="wizard-step-view hidden space-y-6">
                        <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                            <div>
                                <label class="block text-xs font-semibold uppercase tracking-wider text-neutral-400 mb-2">Full Name</label>
                                <input type="text" id="input-name" placeholder="John Doe" class="w-full bg-neutral-900 border border-neutral-800 rounded-sm px-4 py-3 text-sm text-white focus:outline-none focus:border-[#FF5A1F]" required>
                            </div>
                            <div>
                                <label class="block text-xs font-semibold uppercase tracking-wider text-neutral-400 mb-2">Phone Number</label>
                                <input type="tel" id="input-phone" placeholder="+49 151 1234567" class="w-full bg-neutral-900 border border-neutral-800 rounded-sm px-4 py-3 text-sm text-white focus:outline-none focus:border-[#FF5A1F]" required>
                            </div>
                        </div>
                        <div>
                            <label class="block text-xs font-semibold uppercase tracking-wider text-neutral-400 mb-2">Special Requests (Optional)</label>
                            <textarea id="input-notes" rows="3" placeholder="Allergies, high chair required, window table preference..." class="w-full bg-neutral-900 border border-neutral-800 rounded-sm px-4 py-3 text-sm text-white focus:outline-none focus:border-[#FF5A1F] resize-none"></textarea>
                        </div>
                        <div class="pt-6 flex justify-between items-center border-t border-neutral-900">
                            <button type="button" onclick="advanceToStep(2)" class="text-xs text-neutral-400 hover:text-white uppercase font-semibold tracking-wider transition-colors">BACK</button>
                            <button type="submit" class="px-8 py-3 bg-gradient-to-r from-[#FF5A1F] to-[#F39C12] hover:from-[#D93800] hover:to-[#D93800] text-white text-xs font-semibold tracking-widest uppercase rounded-sm transition-all duration-300 shadow-lg shadow-[#FF5A1F]/10">
                                CONFIRM RESERVATION
                            </button>
                        </div>
                    </div>

                </form>

                <!-- SUCCESS MESSAGE BANNER STATE OVERLAY CONTAINER (HIDDEN BY DEFAULT) -->
                <div id="wizard-success-state" class="hidden text-center py-10 space-y-4 animate-fade-in relative z-10">
                    <div class="w-16 h-16 rounded-full bg-emerald-500/10 border border-emerald-500/20 text-emerald-400 flex items-center justify-center mx-auto mb-4 shadow-xl">
                        <svg class="h-8 w-8" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 13l4 4L19 7" />
                        </svg>
                    </div>
                    <h3 class="font-serif text-2xl font-bold text-white">Table Requested Successfully</h3>
                    <p class="text-sm text-neutral-400 max-w-md mx-auto font-light leading-relaxed">
                        Thank you, <span id="summary-name" class="font-semibold text-white">Guest</span>. We have blocked space for <span id="summary-party" class="font-semibold text-white">X</span> guests on <span id="summary-date" class="font-semibold text-white">YYYY-MM-DD</span> at <span id="summary-time" class="font-semibold text-white">HH:MM</span>. A confirmation text loop code is processing to your terminal device.
                    </p>
                </div>

            </div>
        </div>
    </section>

    <!-- 6. MAP LOCALIZATION + STRUCTURAL MATRIX LOGISTICS FOOTPRINT -->
    <section id="location" class="py-24 bg-[#141416] border-t border-neutral-900 relative">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-stretch">
                
                <!-- Left Hand Logistical Matrix Block Element nodes -->
                <div class="lg:col-span-5 flex flex-col justify-between space-y-10">
                    <div>
                        <span class="text-[#FF5A1F] text-xs font-semibold tracking-widest uppercase block mb-3">DIRECTIONS & TIMES</span>
                        <h2 class="font-serif text-4xl font-bold text-white tracking-tight mb-4">Find Us In Frechen</h2>
                        <p class="text-sm text-neutral-400 font-light leading-relaxed">
                            Conveniently located with dedicated regional transit links and adjacent urban structural public parking slots.
                        </p>
                    </div>

                    <!-- Location Grid details list module element block layout -->
                    <div class="space-y-6">
                        <div class="flex items-start gap-4">
                            <div class="p-3 rounded-sm bg-neutral-900 text-[#FF5A1F] border border-neutral-800 flex-shrink-0">
                                <svg class="h-5 w-5" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17.657 16.657L13.414 20.9a1.998 1.998 0 01-2.827 0l-4.244-4.243a8 8 0 1111.314 0z" />
                                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 11a3 3 0 11-6 0 3 3 0 016 0z" />
                                </svg>
                            </div>
                            <div>
                                <h4 class="text-xs font-semibold uppercase tracking-wider text-neutral-400 mb-1">Our Address</h4>
                                <p class="text-sm text-white font-medium">Kölner Str. 119, 50226 Frechen</p>
                                <p class="text-xs text-neutral-500 font-light mt-0.5">Cologne Region, Germany</p>
                            </div>
                        </div>

                        <div class="flex items-start gap-4">
                            <div class="p-3 rounded-sm bg-neutral-900 text-[#FF5A1F] border border-neutral-800 flex-shrink-0">
                                <svg class="h-5 w-5" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 8v4l3 3m6-3a9 9 0 11-18 0 9 9 0 0118 0z" />
                                </svg>
                            </div>
                            <div>
                                <h4 class="text-xs font-semibold uppercase tracking-wider text-neutral-400 mb-1">Hours of Operation</h4>
                                <div class="text-sm text-white font-medium grid grid-cols-2 gap-x-4">
                                    <span>Mon - Sun:</span>
                                    <span class="text-right">12:00 - 23:00</span>
                                </div>
                                <p class="text-xs text-neutral-500 font-light mt-1">Kitchen processing lines close 45 mins prior to structural lockout.</p>
                            </div>
                        </div>
                    </div>

                    <!-- Direct Google Maps Application Link out button -->
                    <div>
                        <a href="https://google.com/maps/place/Dena+Flame+Restaurant/data=!4m7!3m6!1s0x47bf3b00416ff085:0xfdb51d6b525b421d!8m2!3d50.9139604!4d6.821574!16s%2Fg%2F11yrbvlhbb!19sChIJhfBvQQA7v0cRHUJbUmsdtf0" target="_blank" rel="noopener noreferrer" class="inline-flex items-center gap-2 text-xs font-semibold uppercase tracking-widest text-white hover:text-[#FF5A1F] transition-colors group">
                            OPEN IN GOOGLE MAPS
                            <svg class="h-4 w-4 transform group-hover:translate-x-1 transition-transform" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M14 5l7 7m0 0l-7 7m7-7H3" />
                            </svg>
                        </a>
                    </div>
                </div>

                <!-- Right Hand Customized Seamlessly Embedded Google Maps Framework Integration Canvas Element Frame -->
                <div class="lg:col-span-7 rounded-sm overflow-hidden border border-neutral-900 bg-neutral-950 min-h-[350px] relative">
                    <iframe 
                        src="https://www.google.com/maps/embed?pb=!1m18!1m12!1m13!1m11!1m3!1m2!1s0x47bf3b00416ff085%3A0xfdb51d6b525b421d!2sDena%20Flame%20Restaurant!2m2!1d6.821574!2d50.9139604!3m2!1i1024!2i768!4f13.1!5e0!3m2!1sen!2sde!4v1710000000000!5m2!1sen!2sde" 
                        class="absolute inset-0 w-full h-full border-0 grayscale opacity-80 invert filter contrast-125 pointer-events-auto" 
                        allowfullscreen="" 
                        loading="lazy" 
                        referrerpolicy="no-referrer-when-downgrade">
                    </iframe>
                </div>

            </div>
        </div>
    </section>

    <!-- 7. STRUCTURAL ARCHITECTURAL FOOTER FOOTPRINT -->
    <footer class="bg-[#0B0B0C] border-t border-neutral-950 py-12 text-center text-xs text-neutral-500">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-4">
            <p class="font-serif text-sm tracking-widest text-white font-medium">DENA FLAME RESTAURANT</p>
            <p class="font-light">© 2026 Dena Flame Frechen. All Rights Reserved. Crafted with high-performance modern web protocols.</p>
            <div class="flex justify-center items-center space-x-6 pt-2 text-neutral-400">
                <a href="#" class="hover:text-[#FF5A1F] transition-colors">Impressum</a>
                <span class="text-neutral-800">•</span>
                <a href="#" class="hover:text-[#FF5A1F] transition-colors">Datenschutz</a>
            </div>
        </div>
    </footer>

    <!-- INTERACTIVE JAVASCRIPT LOGIC CORE LAYER ENGINE -->
    <script>
        // DOM Nodes Repository References
        const mobileMenuBtn = document.getElementById('mobile-menu-btn');
        const mobileMenu = document.getElementById('mobile-menu');
        const menuIcon = document.getElementById('menu-icon');

        // Navigation Transform Scroll Listener Pipeline logic tracking UI presentation layer state modifications
        window.addEventListener('scroll', () => {
            const nav = document.querySelector('nav');
            if (window.scrollY > 50) {
                nav.classList.add('py-1', 'shadow-2xl', 'bg-[#0B0B0C]/95');
                nav.classList.remove('bg-transparent');
            } else {
                nav.classList.remove('py-1', 'shadow-2xl', 'bg-[#0B0B0C]/95');
            }
        });

        // Toggle Responsive Mobile View Dropdown Element Block Display Tree states
        mobileMenuBtn.addEventListener('click', () => {
            mobileMenu.classList.toggle('hidden');
            if (mobileMenu.classList.contains('hidden')) {
                menuIcon.setAttribute('d', 'M4 6h16M4 12h16M4 18h16');
            } else {
                menuIcon.setAttribute('d', 'M6 18L18 6M6 6l12 12');
            }
        });

        // Close Mobile Dropdown upon Selection item activation loop triggers
        document.querySelectorAll('#mobile-menu a').forEach(link => {
            link.addEventListener('click', () => {
                mobileMenu.classList.add('hidden');
                menuIcon.setAttribute('d', 'M4 6h16M4 12h16M4 18h16');
            });
        });

        // Interactive Digital Tab Layout Selector Engine System
        function switchMenuTab(targetTabId) {
            // Cull visibility parameters on active item sets
            document.querySelectorAll('.menu-content-grid').forEach(grid => {
                grid.classList.add('hidden');
                grid.classList.remove('active', 'grid');
            });
            document.querySelectorAll('.menu-tab-btn').forEach(btn => {
                btn.classList.remove('bg-[#FF5A1F]', 'text-white');
                btn.classList.add('bg-neutral-900', 'text-neutral-400', 'border-neutral-800');
            });

            // Elevate targeted display architecture profile state mappings
            const activeGrid = document.getElementById(`content-${targetTabId}`);
            activeGrid.classList.remove('hidden');
            activeGrid.classList.add('grid', 'active', 'animate-fade-in');

            const activeBtn = document.getElementById(`tab-${targetTabId}`);
            activeBtn.classList.add('bg-[#FF5A1F]', 'text-white');
            activeBtn.classList.remove('bg-neutral-900', 'text-neutral-400', 'border-neutral-800');
        }

        // Stepped Wizard Processing Logic Engine Layer Implementation Repository Mapping data structures
        let reservationState = {
            partySize: null,
            date: null,
            timeSlot: null,
            name: null,
            phone: null,
            notes: null
        };

        function selectPartySize(size) {
            reservationState.partySize = size;
            document.getElementById('input-party-size').value = size;
            
            // Re-render UI Pills elements backgrounds highlighting loops
            document.querySelectorAll('.party-size-pill').forEach(pill => {
                pill.classList.remove('border-[#FF5A1F]', 'bg-[#FF5A1F]/10', 'text-[#FF5A1F]');
                if(pill.innerText.includes(size) || (size === '6+' && pill.innerText.includes('Event'))) {
                    pill.classList.add('border-[#FF5A1F]', 'bg-[#FF5A1F]/10', 'text-[#FF5A1F]');
                }
            });

            // Unlock execution capability targets
            const nextBtn = document.getElementById('next-btn-1');
            nextBtn.removeAttribute('disabled');
            nextBtn.classList.remove('opacity-50', 'cursor-not-allowed');
        }

        function selectTimeSlot(time) {
            reservationState.timeSlot = time;
            document.getElementById('input-time').value = time;

            // Re-render target UI elements tracking states matrix patterns
            document.querySelectorAll('.time-slot-pill').forEach(pill => {
                pill.classList.remove('border-[#FF5A1F]', 'bg-[#FF5A1F]/10', 'text-[#FF5A1F]');
                if(pill.innerText.trim() === time) {
                    pill.classList.add('border-[#FF5A1F]', 'bg-[#FF5A1F]/10', 'text-[#FF5A1F]');
                }
            });

            validateStepTwoInputs();
        }

        function validateStepTwoInputs() {
            const dateVal = document.getElementById('input-date').value;
            reservationState.date = dateVal;

            const nextBtn = document.getElementById('next-btn-2');
            if(reservationState.date && reservationState.timeSlot) {
                nextBtn.removeAttribute('disabled');
                nextBtn.classList.remove('opacity-50', 'cursor-not-allowed');
            } else {
                nextBtn.setAttribute('disabled', 'true');
                nextBtn.classList.add('opacity-50', 'cursor-not-allowed');
            }
        }

        function advanceToStep(stepNumber) {
            // Enforce state machine display rendering transitions layout targets
            document.querySelectorAll('.wizard-step-view').forEach(view => view.classList.add('hidden'));
            document.getElementById(`wizard-step-view-${stepNumber}`).classList.remove('hidden');
            document.getElementById(`wizard-step-view-${stepNumber}`).classList.add('animate-fade-in');

            // Synchronize execution metadata state progression UI lines markers
            if (stepNumber >= 2) {
                document.getElementById('step-indicator-2').classList.add('bg-[#FF5A1F]', 'text-white');
                document.getElementById('step-indicator-2').classList.remove('bg-neutral-900', 'text-neutral-500', 'border-neutral-800');
                document.getElementById('step-label-2').classList.add('text-white');
                document.getElementById('step-line-1').classList.remove('w-0');
                document.getElementById('step-line-1').classList.add('w-full');
            } else {
                document.getElementById('step-indicator-2').classList.remove('bg-[#FF5A1F]', 'text-white');
                document.getElementById('step-indicator-2').classList.add('bg-neutral-900', 'text-neutral-500', 'border-neutral-800');
                document.getElementById('step-label-2').classList.remove('text-white');
                document.getElementById('step-line-1').classList.add('w-0');
                document.getElementById('step-line-1').classList.remove('w-full');
            }

            if (stepNumber === 3) {
                document.getElementById('step-indicator-3').classList.add('bg-[#FF5A1F]', 'text-white');
                document.getElementById('step-indicator-3').classList.remove('bg-neutral-900', 'text-neutral-500', 'border-neutral-800');
                document.getElementById('step-label-3').classList.add('text-white');
                document.getElementById('step-line-2').classList.remove('w-0');
                document.getElementById('step-line-2').classList.add('w-full');
            } else {
                document.getElementById('step-indicator-3').classList.remove('bg-[#FF5A1F]', 'text-white');
                document.getElementById('step-indicator-3').classList.add('bg-neutral-900', 'text-neutral-500', 'border-neutral-800');
                document.getElementById('step-label-3').classList.remove('text-white');
                document.getElementById('step-line-2').classList.add('w-0');
                document.getElementById('step-line-2').classList.remove('w-full');
            }
        }

        function handleFormSubmission(event) {
            event.preventDefault();

            // Intercept data streams values metrics from final forms nodes layer inputs fields elements
            reservationState.name = document.getElementById('input-name').value;
            reservationState.phone = document.getElementById('input-phone').value;
            reservationState.notes = document.getElementById('input-notes').value;

            // Mapping operational target confirmation summaries onto successful transition states frameworks
            document.getElementById('summary-name').innerText = reservationState.name;
            document.getElementById('summary-party').innerText = reservationState.partySize;
            document.getElementById('summary-date').innerText = reservationState.date;
            document.getElementById('summary-time').innerText = reservationState.timeSlot;

            // Smoothly collapse operational active frame views while shifting visibility fields models towards functional completion overlay outputs
            document.getElementById('reservation-wizard').classList.add('hidden');
            document.getElementById('wizard-success-state').classList.remove('hidden');
        }
    </script>
</body>
</html>
