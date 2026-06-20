```html
<!DOCTYPE html>
<html lang="en" class="scroll-smooth">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Grace Car Market - Modern Digital Showroom</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    colors: {
                        obsidian: '#070708',
                        charcoal: '#111113',
                        amberGold: '#E2B13C',
                        amberDark: '#9E761D',
                    },
                    fontFamily: {
                        sans: ['Inter', 'sans-serif'],
                        display: ['Oswald', 'sans-serif'],
                    }
                }
            }
        }
    </script>
    <!-- Google Fonts -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700&family=Oswald:wght@400;500;600;700&display=swap" rel="stylesheet">
    <!-- Lucide Icons -->
    <script src="https://unpkg.com/lucide@latest"></script>
    <!-- Three.js -->
    <script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
    <!-- OrbitControls -->
    <script src="https://cdn.jsdelivr.net/npm/three@0.128.0/examples/js/controls/OrbitControls.js"></script>
    <style>
        /* Custom premium scrollbar */
        ::-webkit-scrollbar {
            width: 8px;
        }
        ::-webkit-scrollbar-track {
            background: #070708;
        }
        ::-webkit-scrollbar-thumb {
            background: #222;
            border-radius: 4px;
        }
        ::-webkit-scrollbar-thumb:hover {
            background: #E2B13C;
        }
        /* Glow animations */
        @keyframes pulseGlow {
            0%, 100% { opacity: 0.3; }
            50% { opacity: 0.6; }
        }
        .glow-effect {
            animation: pulseGlow 4s infinite ease-in-out;
        }
    </style>
</head>
<body class="bg-obsidian text-gray-100 font-sans antialiased overflow-x-hidden">

    <!-- Top Glow Spots -->
    <div class="absolute top-0 left-1/4 w-96 h-96 bg-amberGold/10 rounded-full blur-[120px] pointer-events-none glow-effect"></div>
    <div class="absolute top-[80vh] right-10 w-96 h-96 bg-amberDark/5 rounded-full blur-[150px] pointer-events-none glow-effect"></div>

    <!-- HEADER / NAVIGATION -->
    <header class="fixed top-0 left-0 w-full z-50 bg-obsidian/85 backdrop-blur-md border-b border-white/5 transition-all duration-300">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
            <!-- Brand Logo -->
            <a href="#" class="flex items-center space-x-2 group">
                <div class="w-10 h-10 rounded-lg bg-gradient-to-br from-amberGold to-amberDark flex items-center justify-center shadow-lg shadow-amberGold/20">
                    <span class="text-obsidian font-display font-extrabold text-xl tracking-wider">G</span>
                </div>
                <div>
                    <span class="text-white font-display font-bold text-lg tracking-widest block leading-none uppercase">Grace</span>
                    <span class="text-[10px] text-amberGold font-semibold tracking-[0.25em] block uppercase leading-none mt-1">Car Market</span>
                </div>
            </a>

            <!-- Desktop Nav Links -->
            <nav class="hidden md:flex items-center space-x-8 text-sm font-medium text-gray-400">
                <a href="#" class="text-amberGold hover:text-white transition-colors duration-200">Home</a>
                <a href="#showroom" class="hover:text-amberGold transition-colors duration-200">3D Showroom</a>
                <a href="#inventory" class="hover:text-amberGold transition-colors duration-200">Our Inventory</a>
                <a href="#physical-lot" class="hover:text-amberGold transition-colors duration-200">Showroom Lot</a>
                <a href="#why-choose-us" class="hover:text-amberGold transition-colors duration-200">Why Grace</a>
                <a href="#contact" class="hover:text-amberGold transition-colors duration-200">Contact</a>
            </nav>

            <!-- Direct Quick Call Header Button -->
            <div class="flex items-center space-x-4">
                <a href="tel:0911215448" class="hidden sm:flex items-center space-x-2 text-xs text-amberGold hover:text-white border border-amberGold/30 hover:border-amberGold px-4 py-2 rounded-full transition-all duration-300 bg-amberGold/5">
                    <i data-lucide="phone-call" class="w-3.5 h-3.5"></i>
                    <span class="font-semibold">0911 215448</span>
                </a>
                <a href="#inventory" class="bg-gradient-to-r from-amberGold to-amberDark text-obsidian px-5 py-2 rounded-full text-xs font-bold tracking-wider hover:opacity-90 hover:scale-105 transition-all duration-300 uppercase shadow-lg shadow-amberGold/15">
                    Browse Catalog
                </a>
            </div>
        </div>
    </header>

    <!-- MAIN APP WRAPPER -->
    <main class="pt-20">

        <!-- SECTION 1: HERO HEADER WITH 3D INTERACTIVE SHOWROOM -->
        <section class="relative min-h-[90vh] lg:min-h-[95vh] flex flex-col justify-center items-center px-4 sm:px-6 lg:px-8 py-12">
            <div class="max-w-7xl mx-auto w-full grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
                
                <!-- Left Content Area -->
                <div class="lg:col-span-5 flex flex-col justify-center space-y-6 text-center lg:text-left z-10">
                    <div class="inline-flex items-center space-x-2 bg-white/5 border border-white/10 rounded-full px-3 py-1.5 self-center lg:self-start">
                        <span class="flex h-2 w-2 relative">
                            <span class="animate-ping absolute inline-flex h-full w-full rounded-full bg-amberGold opacity-75"></span>
                            <span class="relative inline-flex rounded-full h-2 w-2 bg-amberGold"></span>
                        </span>
                        <span class="text-xs font-semibold tracking-wider text-gray-300 uppercase">Premium Digital Showroom & Active Lot</span>
                    </div>

                    <h1 class="text-4xl sm:text-5xl lg:text-6xl font-display font-extrabold tracking-tight text-white uppercase leading-tight">
                        Find Your <br class="hidden lg:inline"> Next Drive <br> With <span class="text-transparent bg-clip-text bg-gradient-to-r from-amberGold to-amberDark">Grace</span>
                    </h1>
                    
                    <p class="text-gray-400 text-sm sm:text-base max-w-lg mx-auto lg:mx-0 leading-relaxed font-light">
                        Step into a new era of automotive elegance in Addis Ababa. Inspect premium hand-picked models, explore our interactive virtual 3D showroom, and contact us directly to arrange instant viewings.
                    </p>

                    <!-- CTAs -->
                    <div class="flex flex-col sm:flex-row items-center justify-center lg:justify-start gap-4 pt-4">
                        <a href="#inventory" class="w-full sm:w-auto text-center bg-gradient-to-r from-amberGold to-amberDark text-obsidian px-8 py-4 rounded-xl font-bold tracking-wider hover:opacity-95 hover:shadow-xl hover:shadow-amberGold/10 transition-all duration-300 uppercase flex items-center justify-center space-x-2">
                            <span>Explore Real Inventory</span>
                            <i data-lucide="arrow-right" class="w-5 h-5"></i>
                        </a>
                        <a href="tel:0911215448" class="w-full sm:w-auto text-center border border-white/10 hover:border-amberGold bg-charcoal hover:bg-amberGold/5 text-white hover:text-amberGold px-8 py-4 rounded-xl font-bold tracking-wider transition-all duration-300 uppercase flex items-center justify-center space-x-2">
                            <i data-lucide="phone" class="w-5 h-5"></i>
                            <span>Call 0911 215448</span>
                        </a>
                    </div>

                    <!-- Phone List from Physical Signage -->
                    <div class="pt-6 border-t border-white/5">
                        <span class="text-[10px] text-gray-500 uppercase tracking-widest block mb-2">Our Helpline Lines</span>
                        <div class="flex flex-wrap gap-x-4 gap-y-1 text-xs font-semibold text-gray-300 justify-center lg:justify-start">
                            <a href="tel:0911215448" class="hover:text-amberGold transition-colors">0911215448</a>
                            <span class="text-white/10">•</span>
                            <a href="tel:0911745677" class="hover:text-amberGold transition-colors">0911745677</a>
                            <span class="text-white/10">•</span>
                            <a href="tel:0911220390" class="hover:text-amberGold transition-colors">0911220390</a>
                            <span class="text-white/10">•</span>
                            <a href="tel:0911409477" class="hover:text-amberGold transition-colors">0911409477</a>
                        </div>
                    </div>
                </div>

                <!-- Right 3D Visualizer Area -->
                <div id="showroom" class="lg:col-span-7 relative w-full h-[350px] sm:h-[450px] lg:h-[550px] rounded-3xl overflow-hidden bg-charcoal border border-white/5 shadow-2xl flex flex-col justify-end p-4 sm:p-6 group">
                    <!-- Absolute Info Card -->
                    <div class="absolute top-4 left-4 z-10 bg-obsidian/90 backdrop-blur-md border border-white/10 p-3 sm:p-4 rounded-2xl max-w-xs pointer-events-none">
                        <span class="text-[9px] font-semibold text-amberGold tracking-widest uppercase block mb-1">Interactive 3D Showroom</span>
                        <h4 class="text-xs sm:text-sm font-bold text-white uppercase">Sleek Concept Blueprint</h4>
                        <p class="text-[10px] text-gray-400 mt-1">Drag to rotate the model. Scroll to zoom. Tap the palette icon to test custom underglow colors.</p>
                    </div>

                    <div class="absolute top-4 right-4 z-10 flex space-x-2">
                        <button id="toggleWireframe" class="bg-obsidian/90 backdrop-blur-md border border-white/10 hover:border-amberGold w-9 h-9 rounded-xl flex items-center justify-center text-gray-300 hover:text-amberGold transition-all duration-300" title="Toggle Wireframe View">
                            <i data-lucide="grid" class="w-4 h-4"></i>
                        </button>
                        <button id="toggleLight" class="bg-obsidian/90 backdrop-blur-md border border-white/10 hover:border-amberGold w-9 h-9 rounded-xl flex items-center justify-center text-gray-300 hover:text-amberGold transition-all duration-300" title="Change Color Accent">
                            <i data-lucide="palette" class="w-4 h-4"></i>
                        </button>
                    </div>

                    <!-- WebGL Canvas Anchor -->
                    <div id="threejs-container" class="absolute inset-0 w-full h-full cursor-grab active:cursor-grabbing"></div>

                    <!-- Interactive Bottom Overlay bar -->
                    <div class="z-10 bg-obsidian/90 backdrop-blur-md border border-white/10 p-4 rounded-2xl flex flex-row justify-between items-center w-full gap-2">
                        <div>
                            <span class="text-[10px] tracking-wider uppercase text-gray-400 block">Current Virtual Spotlight</span>
                            <p class="text-xs sm:text-sm font-bold text-white uppercase tracking-wide">Grace Hyperion-X Spec Concept</p>
                        </div>
                        <button onclick="document.getElementById('inventory').scrollIntoView()" class="bg-amberGold hover:bg-amberDark text-obsidian px-4 py-2 rounded-xl text-xs font-bold tracking-wider transition-all duration-300 uppercase whitespace-nowrap">
                            See Inventory
                        </button>
                    </div>
                </div>

            </div>
        </section>


        <!-- SECTION 2: PHYSICAL LOT VERIFICATION BANNER -->
        <section id="physical-lot" class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-8 mb-12">
            <div class="bg-charcoal border border-white/10 rounded-3xl p-6 sm:p-8 flex flex-col lg:flex-row items-center gap-8 shadow-2xl">
                <div class="w-full lg:w-1/2 rounded-2xl overflow-hidden h-64 sm:h-80 relative group border border-white/5">
                    <img src="1000001933.webp" alt="Grace Car Market Physical Lot" class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-500">
                    <div class="absolute inset-0 bg-gradient-to-t from-black/80 via-black/20 to-transparent"></div>
                    <span class="absolute bottom-4 left-4 bg-amberGold text-obsidian text-xs font-bold px-3 py-1.5 rounded-lg uppercase tracking-wider shadow-lg">
                        Physical Showroom Lot
                    </span>
                </div>
                <div class="w-full lg:w-1/2 space-y-4">
                    <span class="text-xs font-bold text-amberGold tracking-widest uppercase block">Verified Local Showroom</span>
                    <h3 class="text-2xl sm:text-3xl font-display font-bold text-white uppercase">Visit Grace Car Market</h3>
                    <p class="text-gray-400 text-sm leading-relaxed font-light">
                        Located conveniently in Addis Ababa, our physical yard hosts verified local-used and premium imported vehicles. Come see us in person or give us a direct phone call to check availability on specific vehicle models instantly.
                    </p>
                    <div class="grid grid-cols-2 gap-4 pt-2">
                        <div class="bg-obsidian/60 p-4 rounded-xl border border-white/5">
                            <span class="text-[10px] text-gray-500 uppercase block tracking-wider">Showroom Helpline</span>
                            <a href="tel:0911215448" class="text-sm font-bold text-amberGold">0911 215448</a>
                        </div>
                        <div class="bg-obsidian/60 p-4 rounded-xl border border-white/5">
                            <span class="text-[10px] text-gray-500 uppercase block tracking-wider">Alternate Office Line</span>
                            <a href="tel:0911745677" class="text-sm font-bold text-amberGold">0911 745677</a>
                        </div>
                    </div>
                </div>
            </div>
        </section>


        <!-- SECTION 3: FEATURED INVENTORY SHOWCASING REAL VEHICLE IMAGES -->
        <section id="inventory" class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-12 scroll-mt-24">
            <div class="flex flex-col md:flex-row md:items-end justify-between mb-12">
                <div>
                    <span class="text-xs font-bold tracking-widest text-amberGold uppercase">Exclusive Curated Showcase</span>
                    <h2 class="text-3xl sm:text-4xl font-display font-extrabold text-white uppercase mt-2">Our Real-Image Catalog</h2>
                </div>
                <p class="text-gray-400 text-sm max-w-md mt-4 md:mt-0 font-light">
                    Browse authentic photos taken straight from our physical lot. Reach out to coordinate immediate test drives or custom financial processing steps.
                </p>
            </div>

            <!-- Vehicle Grid (Showcases physical vehicles from uploaded images) -->
            <div id="carGrid" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
                <!-- Vehicle Card 1: Honda Grace (From uploaded image 1000001934.jpg) -->
                <div class="bg-charcoal border border-white/5 rounded-2xl overflow-hidden hover:border-amberGold/30 transition-all duration-300 flex flex-col justify-between group">
                    <div class="relative h-48 sm:h-56 bg-obsidian overflow-hidden">
                        <img src="1000001934.jpg" alt="Honda Grace Hybrid Sedan" class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-300" onerror="this.src='https://images.unsplash.com/photo-1583121274602-3e2820c69888?auto=format&fit=crop&q=80&w=800'">
                        <span class="absolute top-4 left-4 bg-obsidian/90 backdrop-blur-md border border-white/10 text-amberGold text-[10px] font-bold px-2.5 py-1 rounded-md uppercase tracking-wider">
                            Direct from Lot
                        </span>
                        <span class="absolute bottom-4 right-4 bg-emerald-500/20 border border-emerald-500/30 text-emerald-400 text-[9px] font-bold px-2 py-0.5 rounded uppercase tracking-wider">
                            Hybrid Eco
                        </span>
                    </div>
                    <div class="p-6 flex-grow flex flex-col justify-between">
                        <div>
                            <div class="flex items-center justify-between mb-2">
                                <span class="text-xs text-amberGold uppercase tracking-widest font-semibold">Honda</span>
                                <span class="text-[10px] text-gray-500 uppercase tracking-widest font-medium">2017 Model</span>
                            </div>
                            <h4 class="text-base sm:text-lg font-display font-bold text-white uppercase tracking-wide group-hover:text-amberGold transition-colors mb-4 line-clamp-1">
                                Honda Grace Hybrid Sedan
                            </h4>
                            <div class="grid grid-cols-3 gap-2 border-t border-b border-white/5 py-3 mb-4 text-[11px] text-gray-400">
                                <div class="flex items-center space-x-1">
                                    <i data-lucide="gauge" class="w-3.5 h-3.5 text-amberGold shrink-0"></i>
                                    <span class="truncate">Low Mileage</span>
                                </div>
                                <div class="flex items-center space-x-1">
                                    <i data-lucide="cog" class="w-3.5 h-3.5 text-amberGold shrink-0"></i>
                                    <span class="truncate">Automatic</span>
                                </div>
                                <div class="flex items-center space-x-1">
                                    <i data-lucide="fuel" class="w-3.5 h-3.5 text-amberGold shrink-0"></i>
                                    <span class="truncate">Hybrid</span>
                                </div>
                            </div>
                        </div>
                        <div class="flex items-center justify-between pt-2">
                            <div>
                                <span class="text-[9px] text-gray-500 uppercase tracking-widest block">Price Target</span>
                                <span class="text-sm sm:text-base font-bold text-white">Call for Price</span>
                            </div>
                            <button onclick="openCarModal('honda-grace')" class="bg-white/5 hover:bg-amberGold text-white hover:text-obsidian px-4 py-2 rounded-xl text-xs font-bold tracking-wider uppercase transition-all duration-300 flex items-center space-x-1 border border-white/10 hover:border-amberGold">
                                <span>Details</span>
                                <i data-lucide="eye" class="w-3.5 h-3.5"></i>
                            </button>
                        </div>
                    </div>
                </div>

                <!-- Vehicle Card 2: Toyota Hilux Pickup (From uploaded image 1000001932.webp) -->
                <div class="bg-charcoal border border-white/5 rounded-2xl overflow-hidden hover:border-amberGold/30 transition-all duration-300 flex flex-col justify-between group">
                    <div class="relative h-48 sm:h-56 bg-obsidian overflow-hidden">
                        <img src="1000001932.webp" alt="Toyota Hilux Double Cabin" class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-300" onerror="this.src='https://images.unsplash.com/photo-1533473359331-0135ef1b58bf?auto=format&fit=crop&q=80&w=800'">
                        <span class="absolute top-4 left-4 bg-obsidian/90 backdrop-blur-md border border-white/10 text-amberGold text-[10px] font-bold px-2.5 py-1 rounded-md uppercase tracking-wider">
                            Heavy Duty
                        </span>
                        <span class="absolute bottom-4 right-4 bg-amberGold/20 border border-amberGold/30 text-amberGold text-[9px] font-bold px-2 py-0.5 rounded uppercase tracking-wider">
                            4x4 Diesel
                        </span>
                    </div>
                    <div class="p-6 flex-grow flex flex-col justify-between">
                        <div>
                            <div class="flex items-center justify-between mb-2">
                                <span class="text-xs text-amberGold uppercase tracking-widest font-semibold">Toyota</span>
                                <span class="text-[10px] text-gray-500 uppercase tracking-widest font-medium">Revo Spec</span>
                            </div>
                            <h4 class="text-base sm:text-lg font-display font-bold text-white uppercase tracking-wide group-hover:text-amberGold transition-colors mb-4 line-clamp-1">
                                Toyota Hilux Double Cabin 4x4
                            </h4>
                            <div class="grid grid-cols-3 gap-2 border-t border-b border-white/5 py-3 mb-4 text-[11px] text-gray-400">
                                <div class="flex items-center space-x-1">
                                    <i data-lucide="gauge" class="w-3.5 h-3.5 text-amberGold shrink-0"></i>
                                    <span class="truncate">Verified Lot</span>
                                </div>
                                <div class="flex items-center space-x-1">
                                    <i data-lucide="cog" class="w-3.5 h-3.5 text-amberGold shrink-0"></i>
                                    <span class="truncate">Manual/Auto</span>
                                </div>
                                <div class="flex items-center space-x-1">
                                    <i data-lucide="fuel" class="w-3.5 h-3.5 text-amberGold shrink-0"></i>
                                    <span class="truncate">Diesel</span>
                                </div>
                            </div>
                        </div>
                        <div class="flex items-center justify-between pt-2">
                            <div>
                                <span class="text-[9px] text-gray-500 uppercase tracking-widest block">Price Target</span>
                                <span class="text-sm sm:text-base font-bold text-white">Call for Specs</span>
                            </div>
                            <button onclick="openCarModal('toyota-hilux')" class="bg-white/5 hover:bg-amberGold text-white hover:text-obsidian px-4 py-2 rounded-xl text-xs font-bold tracking-wider uppercase transition-all duration-300 flex items-center space-x-1 border border-white/10 hover:border-amberGold">
                                <span>Details</span>
                                <i data-lucide="eye" class="w-3.5 h-3.5"></i>
                            </button>
                        </div>
                    </div>
                </div>

                <!-- Vehicle Card 3: Toyota Vitz Compact (From background of uploaded image 1000001933.webp) -->
                <div class="bg-charcoal border border-white/5 rounded-2xl overflow-hidden hover:border-amberGold/30 transition-all duration-300 flex flex-col justify-between group">
                    <div class="relative h-48 sm:h-56 bg-obsidian overflow-hidden">
                        <img src="1000001933.webp" alt="Toyota Vitz Hatchback Lot" class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-300" onerror="this.src='https://images.unsplash.com/photo-1563720223185-11003d516935?auto=format&fit=crop&q=80&w=800'">
                        <span class="absolute top-4 left-4 bg-obsidian/90 backdrop-blur-md border border-white/10 text-amberGold text-[10px] font-bold px-2.5 py-1 rounded-md uppercase tracking-wider">
                            Best Value Hatch
                        </span>
                        <span class="absolute bottom-4 right-4 bg-sky-500/20 border border-sky-500/30 text-sky-400 text-[9px] font-bold px-2 py-0.5 rounded uppercase tracking-wider">
                            Daily Driver
                        </span>
                    </div>
                    <div class="p-6 flex-grow flex flex-col justify-between">
                        <div>
                            <div class="flex items-center justify-between mb-2">
                                <span class="text-xs text-amberGold uppercase tracking-widest font-semibold">Toyota</span>
                                <span class="text-[10px] text-gray-500 uppercase tracking-widest font-medium">Urban Compact</span>
                            </div>
                            <h4 class="text-base sm:text-lg font-display font-bold text-white uppercase tracking-wide group-hover:text-amberGold transition-colors mb-4 line-clamp-1">
                                Toyota Vitz / Yaris Series
                            </h4>
                            <div class="grid grid-cols-3 gap-2 border-t border-b border-white/5 py-3 mb-4 text-[11px] text-gray-400">
                                <div class="flex items-center space-x-1">
                                    <i data-lucide="gauge" class="w-3.5 h-3.5 text-amberGold shrink-0"></i>
                                    <span class="truncate">Low Fuel</span>
                                </div>
                                <div class="flex items-center space-x-1">
                                    <i data-lucide="cog" class="w-3.5 h-3.5 text-amberGold shrink-0"></i>
                                    <span class="truncate">Automatic</span>
                                </div>
                                <div class="flex items-center space-x-1">
                                    <i data-lucide="fuel" class="w-3.5 h-3.5 text-amberGold shrink-0"></i>
                                    <span class="truncate">Petrol</span>
                                </div>
                            </div>
                        </div>
                        <div class="flex items-center justify-between pt-2">
                            <div>
                                <span class="text-[9px] text-gray-500 uppercase tracking-widest block">Price Target</span>
                                <span class="text-sm sm:text-base font-bold text-white">Inquire Direct</span>
                            </div>
                            <button onclick="openCarModal('toyota-vitz')" class="bg-white/5 hover:bg-amberGold text-white hover:text-obsidian px-4 py-2 rounded-xl text-xs font-bold tracking-wider uppercase transition-all duration-300 flex items-center space-x-1 border border-white/10 hover:border-amberGold">
                                <span>Details</span>
                                <i data-lucide="eye" class="w-3.5 h-3.5"></i>
                            </button>
                        </div>
                    </div>
                </div>
            </div>

            <!-- "Can't find what you need?" Banner -->
            <div class="mt-16 bg-gradient-to-br from-charcoal to-obsidian border border-white/5 rounded-3xl p-8 sm:p-12 relative overflow-hidden flex flex-col lg:flex-row items-center justify-between gap-8">
                <div class="absolute -right-16 -bottom-16 w-64 h-64 bg-amberGold/5 rounded-full blur-[100px] pointer-events-none"></div>
                
                <div class="relative z-10 max-w-xl text-center lg:text-left">
                    <span class="text-xs font-bold text-amberGold tracking-wider uppercase block mb-2">Can't Find Your Perfect Spec?</span>
                    <h3 class="text-2xl sm:text-3xl font-display font-bold text-white uppercase mb-4">We Can Source Any Car For You</h3>
                    <p class="text-gray-400 text-sm font-light">
                        Through our active dealership networks and direct import channels, we can locate specific brands, configurations, or luxury trims exactly to your specifications. Leave the hard work with us.
                    </p>
                </div>

                <div class="relative z-10 flex flex-col sm:flex-row w-full lg:w-auto items-stretch gap-3">
                    <input id="sourceVehicleInput" type="text" placeholder="e.g. Toyota RAV4 Hybrid 2024" class="bg-obsidian/90 border border-white/10 rounded-xl px-5 py-4 text-sm text-gray-200 focus:outline-none focus:border-amberGold w-full sm:w-80">
                    <button onclick="triggerSourcingInquiry()" class="bg-gradient-to-r from-amberGold to-amberDark text-obsidian font-bold px-8 py-4 rounded-xl text-xs tracking-wider transition-all duration-300 uppercase whitespace-nowrap flex items-center justify-center space-x-2">
                        <span>Send Request</span>
                        <i data-lucide="send" class="w-4 h-4"></i>
                    </button>
                </div>
            </div>
        </section>


        <!-- SECTION 4: WHY CHOOSE GRACE CAR MARKET -->
        <section id="why-choose-us" class="bg-charcoal/50 border-y border-white/5 py-24 my-16 relative overflow-hidden">
            <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
                <div class="text-center max-w-3xl mx-auto mb-16">
                    <span class="text-xs font-bold text-amberGold tracking-widest uppercase">The Grace Standard</span>
                    <h2 class="text-3xl sm:text-4xl font-display font-bold text-white uppercase mt-2">Why Our Showroom Stands Out</h2>
                    <p class="text-gray-400 text-sm mt-4 font-light">
                        We don't just showcase vehicles; we deliver transparency. Grace Car Market establishes an elite space of security and premium assurance for vehicle transactions in Ethiopia.
                    </p>
                </div>

                <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
                    <!-- Card 1 -->
                    <div class="bg-obsidian/75 border border-white/5 hover:border-amberGold/20 rounded-2xl p-8 hover:-translate-y-2 transition-all duration-300 group">
                        <div class="w-14 h-14 rounded-2xl bg-amberGold/5 border border-amberGold/10 flex items-center justify-center mb-6 group-hover:bg-amberGold group-hover:text-obsidian transition-colors duration-300">
                            <i data-lucide="shield-check" class="w-7 h-7 text-amberGold group-hover:text-obsidian"></i>
                        </div>
                        <h4 class="text-xl font-display font-bold text-white uppercase mb-3">Verified Quality Vehicles</h4>
                        <p class="text-gray-400 text-sm font-light leading-relaxed">
                            Every single car undergoes mechanical, electrical, and legal background checks on our Bole physical lot.
                        </p>
                    </div>

                    <!-- Card 2 -->
                    <div class="bg-obsidian/75 border border-white/5 hover:border-amberGold/20 rounded-2xl p-8 hover:-translate-y-2 transition-all duration-300 group">
                        <div class="w-14 h-14 rounded-2xl bg-amberGold/5 border border-amberGold/10 flex items-center justify-center mb-6 group-hover:bg-amberGold group-hover:text-obsidian transition-colors duration-300">
                            <i data-lucide="badge-percent" class="w-7 h-7 text-amberGold group-hover:text-obsidian"></i>
                        </div>
                        <h4 class="text-xl font-display font-bold text-white uppercase mb-3">No Surprise Markups</h4>
                        <p class="text-gray-400 text-sm font-light leading-relaxed">
                            Clear and straightforward local pricing structure paired with highly personalized guidance through standard bank procedures.
                        </p>
                    </div>

                    <!-- Card 3 -->
                    <div class="bg-obsidian/75 border border-white/5 hover:border-amberGold/20 rounded-2xl p-8 hover:-translate-y-2 transition-all duration-300 group">
                        <div class="w-14 h-14 rounded-2xl bg-amberGold/5 border border-amberGold/10 flex items-center justify-center mb-6 group-hover:bg-amberGold group-hover:text-obsidian transition-colors duration-300">
                            <i data-lucide="file-check-2" class="w-7 h-7 text-amberGold group-hover:text-obsidian"></i>
                        </div>
                        <h4 class="text-xl font-display font-bold text-white uppercase mb-3">Seamless Paperwork</h4>
                        <p class="text-gray-400 text-sm font-light leading-relaxed">
                            We assist directly with title transfers, custom clearances, and physical verification procedures to get you driving sooner.
                        </p>
                    </div>
                </div>
            </div>
        </section>


        <!-- SECTION 5: DIRECT CONTACT BANNER -->
        <section id="contact" class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-12 mb-20">
            <div class="bg-gradient-to-r from-amberGold via-amberDark to-amberGold p-[1px] rounded-3xl">
                <div class="bg-obsidian/95 rounded-[23px] p-8 sm:p-12 lg:p-16 flex flex-col lg:flex-row items-center justify-between gap-12 relative overflow-hidden">
                    
                    <!-- Background aesthetic flare -->
                    <div class="absolute -left-1/3 -top-1/3 w-96 h-96 bg-amberGold/10 rounded-full blur-[100px] pointer-events-none"></div>

                    <!-- Left Text content -->
                    <div class="relative z-10 max-w-xl text-center lg:text-left">
                        <span class="text-xs font-bold text-amberGold tracking-widest uppercase block mb-3">Direct Showroom Access</span>
                        <h2 class="text-3xl sm:text-4xl lg:text-5xl font-display font-extrabold text-white uppercase leading-tight">
                            Ready To Own <br> Your New Ride?
                        </h2>
                        <p class="text-gray-400 text-sm sm:text-base mt-4 font-light leading-relaxed">
                            Connect with us directly regarding final prices, dynamic import processing rates, or setting up a personal yard appointment. Our core coordinator is available via:
                        </p>

                        <!-- Highlight Contact Points -->
                        <div class="grid grid-cols-1 sm:grid-cols-2 gap-4 mt-8 text-left max-w-md mx-auto lg:mx-0">
                            <div class="flex items-center space-x-3 bg-white/5 border border-white/10 rounded-2xl p-4">
                                <i data-lucide="phone" class="w-5 h-5 text-amberGold"></i>
                                <div>
                                    <span class="text-[10px] text-gray-400 block uppercase">Primary Helpline</span>
                                    <a href="tel:0911215448" class="text-sm font-bold text-white hover:text-amberGold transition-colors">0911215448</a>
                                </div>
                            </div>
                            <div class="flex items-center space-x-3 bg-white/5 border border-white/10 rounded-2xl p-4">
                                <i data-lucide="clock" class="w-5 h-5 text-amberGold"></i>
                                <div>
                                    <span class="text-[10px] text-gray-400 block uppercase">Working Hours</span>
                                    <span class="text-sm font-bold text-white">Mon - Sat: 8 AM - 7 PM</span>
                                </div>
                            </div>
                        </div>
                    </div>

                    <!-- Interactive Quick Inquiry Form -->
                    <div class="relative z-10 w-full lg:max-w-md bg-charcoal border border-white/10 p-6 sm:p-8 rounded-2xl shadow-xl">
                        <h4 class="text-lg font-display font-bold text-white uppercase mb-4">Express Contact Form</h4>
                        
                        <div class="space-y-4">
                            <div>
                                <label class="text-[10px] font-bold text-gray-400 uppercase tracking-widest block mb-1">Your Full Name</label>
                                <input id="contactName" type="text" placeholder="John Doe" class="w-full bg-obsidian border border-white/10 rounded-xl px-4 py-3 text-sm text-gray-200 focus:outline-none focus:border-amberGold">
                            </div>
                            <div>
                                <label class="text-[10px] font-bold text-gray-400 uppercase tracking-widest block mb-1">Your Phone / Contact Method</label>
                                <input id="contactPhone" type="text" placeholder="e.g. 0912..." class="w-full bg-obsidian border border-white/10 rounded-xl px-4 py-3 text-sm text-gray-200 focus:outline-none focus:border-amberGold">
                            </div>
                            <div>
                                <label class="text-[10px] font-bold text-gray-400 uppercase tracking-widest block mb-1">Message / Interests</label>
                                <textarea id="contactMsg" rows="3" placeholder="I want to check physical lot availability..." class="w-full bg-obsidian border border-white/10 rounded-xl px-4 py-3 text-sm text-gray-200 focus:outline-none focus:border-amberGold resize-none"></textarea>
                            </div>
                            <button onclick="submitContactForm()" class="w-full bg-gradient-to-r from-amberGold to-amberDark text-obsidian font-bold py-3.5 rounded-xl text-xs tracking-wider hover:opacity-90 transition-all duration-300 uppercase flex items-center justify-center space-x-2">
                                <span>Submit Quick Enquiry</span>
                                <i data-lucide="check-circle" class="w-4 h-4"></i>
                            </button>
                        </div>
                    </div>

                </div>
            </div>
        </section>

    </main>

    <!-- FOOTER -->
    <footer class="bg-obsidian border-t border-white/5 py-12">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 grid grid-cols-1 md:grid-cols-4 gap-8">
            <!-- Brand Column -->
            <div class="md:col-span-2">
                <a href="#" class="flex items-center space-x-2 group mb-4">
                    <div class="w-10 h-10 rounded-lg bg-gradient-to-br from-amberGold to-amberDark flex items-center justify-center shadow-lg shadow-amberGold/20">
                        <span class="text-obsidian font-display font-extrabold text-xl tracking-wider">G</span>
                    </div>
                    <div>
                        <span class="text-white font-display font-bold text-lg tracking-widest block leading-none uppercase">Grace</span>
                        <span class="text-[10px] text-amberGold font-semibold tracking-[0.25em] block uppercase leading-none mt-1">Car Market</span>
                    </div>
                </a>
                <p class="text-gray-400 text-xs font-light max-w-sm leading-relaxed mt-4 font-sans">
                    Providing our clients premium access to local-used and inbound vehicles with premium customer guidance, trusted pricing, and seamless legal assistance.
                </p>
            </div>

            <!-- Links Column -->
            <div>
                <h5 class="text-xs font-bold text-white uppercase tracking-widest mb-4">Quick Navigation</h5>
                <ul class="space-y-2.5 text-xs text-gray-400 font-light">
                    <li><a href="#" class="hover:text-amberGold transition-colors">Home Showroom</a></li>
                    <li><a href="#inventory" class="hover:text-amberGold transition-colors">Explore All Cars</a></li>
                    <li><a href="#physical-lot" class="hover:text-amberGold transition-colors">Physical Lot Details</a></li>
                    <li><a href="#contact" class="hover:text-amberGold transition-colors">Direct Inquiry Form</a></li>
                </ul>
            </div>

            <!-- Contact column -->
            <div>
                <h5 class="text-xs font-bold text-white uppercase tracking-widest mb-4">Helpline Support</h5>
                <ul class="space-y-3 text-xs text-gray-400 font-light">
                    <li class="flex items-center space-x-2">
                        <i data-lucide="phone" class="w-4 h-4 text-amberGold shrink-0"></i>
                        <a href="tel:0911215448" class="hover:text-white transition-colors">0911 215448</a>
                    </li>
                    <li class="flex items-center space-x-2">
                        <i data-lucide="map-pin" class="w-4 h-4 text-amberGold shrink-0"></i>
                        <span>Bole, Addis Ababa, Ethiopia</span>
                    </li>
                    <li class="flex items-center space-x-2">
                        <i data-lucide="clock" class="w-4 h-4 text-amberGold shrink-0"></i>
                        <span>Mon - Sat (8AM - 7PM)</span>
                    </li>
                </ul>
            </div>
        </div>

        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 mt-12 pt-8 border-t border-white/5 flex flex-col sm:flex-row items-center justify-between text-xs text-gray-500 font-light gap-4">
            <p>&copy; 2026 Grace Car Market. All rights reserved.</p>
            <div class="flex space-x-6">
                <a href="tel:0911215448" class="hover:text-amberGold transition-colors">Direct Dial</a>
                <a href="#contact" class="hover:text-amberGold transition-colors">Support Portal</a>
            </div>
        </div>
    </footer>


    <!-- DYNAMIC CAR DETAILS MODAL (Details dynamically match photo info) -->
    <div id="carModal" class="fixed inset-0 z-50 overflow-y-auto hidden" aria-labelledby="modal-title" role="dialog" aria-modal="true">
        <div class="flex items-end justify-center min-h-screen pt-4 px-4 pb-20 text-center sm:block sm:p-0">
            <!-- Modal overlay background -->
            <div onclick="closeCarModal()" class="fixed inset-0 bg-obsidian/95 backdrop-blur-md transition-opacity" aria-hidden="true"></div>

            <span class="hidden sm:inline-block sm:align-middle sm:h-screen" aria-hidden="true">&#8203;</span>

            <!-- Modal Content Frame -->
            <div class="inline-block align-bottom bg-charcoal border border-white/10 rounded-3xl text-left overflow-hidden shadow-2xl transform transition-all sm:my-8 sm:align-middle sm:max-w-4xl sm:w-full">
                <!-- Close Button -->
                <button onclick="closeCarModal()" class="absolute top-4 right-4 z-20 bg-obsidian/80 border border-white/10 text-gray-400 hover:text-white hover:border-amberGold w-9 h-9 rounded-xl flex items-center justify-center transition-colors">
                    <i data-lucide="x" class="w-5 h-5"></i>
                </button>

                <div class="grid grid-cols-1 lg:grid-cols-2 gap-0">
                    <!-- Gallery/Image -->
                    <div class="relative bg-obsidian h-64 lg:h-full min-h-[350px] overflow-hidden flex items-center justify-center border-r border-white/5">
                        <img id="modalCarImage" src="" alt="Premium car detailed image" class="w-full h-full object-cover">
                        <!-- Dynamic overlay details -->
                        <div class="absolute bottom-4 left-4 right-4 bg-obsidian/95 backdrop-blur-md border border-white/5 p-4 rounded-2xl">
                            <span id="modalCarBadge" class="bg-amberGold text-obsidian text-[10px] font-bold px-2.5 py-1 rounded-md uppercase tracking-wide inline-block mb-1">SUV</span>
                            <h3 id="modalCarTitle" class="text-lg font-display font-bold text-white uppercase">Premium Model Title</h3>
                        </div>
                    </div>

                    <!-- Right Specification Details and Contact Trigger -->
                    <div class="p-6 sm:p-8 flex flex-col justify-between space-y-6">
                        <div>
                            <span class="text-xs font-bold text-amberGold tracking-widest uppercase">Overview & Technical Specs</span>
                            <div class="flex justify-between items-baseline mt-2 mb-6 border-b border-white/5 pb-4">
                                <h4 id="modalCarSpecsTitle" class="text-xl font-display font-bold text-white uppercase">Vehicle Specifics</h4>
                                <span id="modalCarPrice" class="text-xl font-bold text-amberGold">Call for Price</span>
                            </div>

                            <!-- Specs Grid List -->
                            <div class="grid grid-cols-2 gap-y-4 gap-x-6 text-xs mb-8">
                                <div class="border-b border-white/5 pb-2">
                                    <span class="text-gray-500 uppercase text-[9px] font-bold tracking-widest block">Brand / Maker</span>
                                    <span id="modalCarBrand" class="text-white font-medium">Honda</span>
                                </div>
                                <div class="border-b border-white/5 pb-2">
                                    <span class="text-gray-500 uppercase text-[9px] font-bold tracking-widest block">Transmission</span>
                                    <span id="modalCarTransmission" class="text-white font-medium">Automatic</span>
                                </div>
                                <div class="border-b border-white/5 pb-2">
                                    <span class="text-gray-500 uppercase text-[9px] font-bold tracking-widest block">Mileage</span>
                                    <span id="modalCarMileage" class="text-white font-medium">Verified Lot</span>
                                </div>
                                <div class="border-b border-white/5 pb-2">
                                    <span class="text-gray-500 uppercase text-[9px] font-bold tracking-widest block">Fuel Type</span>
                                    <span id="modalCarFuel" class="text-white font-medium">Hybrid / Petrol</span>
                                </div>
                                <div class="border-b border-white/5 pb-2">
                                    <span class="text-gray-500 uppercase text-[9px] font-bold tracking-widest block">Body / Class</span>
                                    <span id="modalCarType" class="text-white font-medium">Sedan</span>
                                </div>
                                <div class="border-b border-white/5 pb-2">
                                    <span class="text-gray-500 uppercase text-[9px] font-bold tracking-widest block">Reg. Status</span>
                                    <span id="modalCarStatus" class="text-white font-medium">Showroom Physical Lot</span>
                                </div>
                            </div>

                            <!-- Custom Note or Feature tag list -->
                            <div class="bg-obsidian/50 border border-white/5 p-4 rounded-xl text-xs text-gray-400 font-light leading-relaxed mb-6">
                                <span class="text-amberGold font-medium">Showroom Notice:</span> This vehicle is parked at our premium Bole lot. Contact our direct concierge to confirm live physical availability before making dynamic bank transfers.
                            </div>
                        </div>

                        <!-- Sticky Direct Dial Button -->
                        <div>
                            <a id="modalDirectCall" href="tel:0911215448" class="w-full bg-gradient-to-r from-amberGold to-amberDark hover:opacity-90 text-obsidian font-bold py-4 rounded-xl text-xs tracking-wider uppercase transition-all duration-300 flex items-center justify-center space-x-2 shadow-lg shadow-amberGold/15">
                                <i data-lucide="phone-call" class="w-4 h-4"></i>
                                <span>Call Showroom: 0911 215448</span>
                            </a>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </div>


    <!-- CUSTOM FLOATING INTERACTION STATUS BAR (NOTIFICATION OVERLAY) -->
    <div id="toastNotification" class="fixed bottom-6 right-6 z-50 translate-y-24 opacity-0 transition-all duration-300 pointer-events-none">
        <div class="bg-charcoal border border-amberGold/30 text-white px-5 py-4 rounded-2xl shadow-2xl shadow-black/80 flex items-center space-x-3 max-w-sm">
            <div class="w-8 h-8 rounded-full bg-amberGold/10 flex items-center justify-center">
                <i data-lucide="bell" class="w-4 h-4 text-amberGold"></i>
            </div>
            <div>
                <p id="toastMessage" class="text-xs font-light text-gray-300">Message dispatched successfully.</p>
            </div>
        </div>
    </div>


    <!-- FLOATING WHATSAPP & TELEGRAM FLOATING WIDGET -->
    <div class="fixed bottom-6 left-6 z-40 flex flex-col space-y-3">
        <!-- Direct Telegram Link based on original lot sign -->
        <a href="https://t.me/+251911215448" target="_blank" class="w-12 h-12 rounded-full bg-[#24A1DE] flex items-center justify-center text-white shadow-lg hover:scale-110 transition-transform duration-200" title="Direct Telegram Access">
            <svg class="w-6 h-6 fill-current" viewBox="0 0 24 24">
                <path d="M12 2C6.48 2 2 6.48 2 12s4.48 10 10 10 10-4.48 10-10S17.52 2 12 2zm4.64 6.8c-.15 1.58-.8 5.42-1.13 7.19-.14.75-.42 1-.68 1.03-.58.05-1.02-.38-1.58-.75-.88-.58-1.38-.94-2.23-1.5-.99-.65-.35-1.01.22-1.59.15-.15 2.71-2.48 2.76-2.69.01-.03.01-.14-.07-.2-.08-.06-.19-.04-.27-.02-.12.02-1.96 1.25-5.54 3.69-.52.36-.97.53-1.35.52-.42-.01-1.23-.24-1.83-.44-.74-.24-1.33-.37-1.28-.79.03-.22.33-.45.91-.69 3.56-1.55 5.94-2.57 7.14-3.07 3.4-.14 4.1.04 4.1.04z" />
            </svg>
        </a>
        <!-- Direct Phone Tap Link -->
        <a href="tel:0911215448" class="w-12 h-12 rounded-full bg-amberGold flex items-center justify-center text-obsidian shadow-lg hover:scale-110 transition-transform duration-200" title="Tap to Call Now">
            <i data-lucide="phone" class="w-5 h-5"></i>
        </a>
    </div>


    <!-- BACKEND APPLICATION SCRIPTS -->
    <script>
        // MOCK CAR DATA SHOWROOM DATABASE (Corresponds with User Photos)
        const CAR_DATABASE = {
            'honda-grace': {
                brand: "Honda",
                model: "Grace Hybrid Sedan",
                badge: "Direct from Lot",
                year: 2017,
                price: "Call for Price",
                transmission: "Automatic",
                mileage: "Verified Clean",
                fuel: "Hybrid (Dual-Motor Eco)",
                type: "Sedan",
                status: "Parked on Physical Lot",
                image: "1000001934.jpg"
            },
            'toyota-hilux': {
                brand: "Toyota",
                model: "Hilux Double Cabin 4x4",
                badge: "Heavy Duty",
                year: "2018-2021",
                price: "Call for Specs",
                transmission: "Manual/Automatic",
                mileage: "Verified Inspection",
                fuel: "Diesel Turbocharged",
                type: "Pickup Truck",
                status: "Available at Showroom Lot",
                image: "1000001932.webp"
            },
            'toyota-vitz': {
                brand: "Toyota",
                model: "Vitz / Yaris Series Compact",
                badge: "Best Value Hatch",
                year: "Recent Arrivals",
                price: "Inquire Direct",
                transmission: "Automatic",
                mileage: "Low Fuel Consumer",
                fuel: "Petrol / Highly Eco",
                type: "Hatchback Daily",
                status: "Multi-Color Lot Options",
                image: "1000001933.webp"
            }
        };

        // MODAL MANAGEMENT
        function openCarModal(key) {
            const car = CAR_DATABASE[key];
            if(!car) return;

            document.getElementById('modalCarImage').src = car.image;
            document.getElementById('modalCarBadge').textContent = car.badge;
            document.getElementById('modalCarTitle').textContent = car.brand + " " + car.model;
            document.getElementById('modalCarSpecsTitle').textContent = car.model;
            document.getElementById('modalCarPrice').textContent = car.price;

            document.getElementById('modalCarBrand').textContent = car.brand;
            document.getElementById('modalCarTransmission').textContent = car.transmission;
            document.getElementById('modalCarMileage').textContent = car.mileage;
            document.getElementById('modalCarFuel').textContent = car.fuel;
            document.getElementById('modalCarType').textContent = car.type;
            document.getElementById('modalCarStatus').textContent = car.status;

            // Direct Call update
            document.getElementById('modalDirectCall').href = `tel:0911215448`;

            const modal = document.getElementById('carModal');
            modal.classList.remove('hidden');
            document.body.classList.add('overflow-hidden');
            lucide.createIcons();
        }

        function closeCarModal() {
            const modal = document.getElementById('carModal');
            modal.classList.add('hidden');
            document.body.classList.remove('overflow-hidden');
        }

        // NOTIFICATION HANDLER
        function showNotification(text) {
            const toast = document.getElementById('toastNotification');
            const msg = document.getElementById('toastMessage');
            msg.textContent = text;
            
            toast.classList.remove('translate-y-24', 'opacity-0');
            toast.classList.add('translate-y-0', 'opacity-100');

            setTimeout(() => {
                toast.classList.add('translate-y-24', 'opacity-0');
                toast.classList.remove('translate-y-0', 'opacity-100');
            }, 3500);
        }

        // SOURCING INQUIRY FORM
        function triggerSourcingInquiry() {
            const val = document.getElementById('sourceVehicleInput').value;
            if(!val.trim()) {
                showNotification("Please write a brand or trim model first.");
                return;
            }
            showNotification(`Inquiry for "${val}" dispatched! We will contact you at 0911215448.`);
            document.getElementById('sourceVehicleInput').value = '';
        }

        // CONTACT SUBMIT
        function submitContactForm() {
            const name = document.getElementById('contactName').value;
            const phone = document.getElementById('contactPhone').value;
            const msg = document.getElementById('contactMsg').value;

            if(!name || !phone) {
                showNotification("Please fill name & phone so we can reach you.");
                return;
            }

            showNotification(`Thank you ${name}. Our agent is reviewing your query now!`);
            document.getElementById('contactName').value = '';
            document.getElementById('contactPhone').value = '';
            document.getElementById('contactMsg').value = '';
        }

        // ==========================================
        // THREE.JS 3D AUTOMOTIVE GRAPHICS PIPELINE
        // ==========================================
        let scene, camera, renderer, controls, carModelGroup;
        let isWireframeMode = false;
        let accentColors = [0xE2B13C, 0x00FF88, 0x00E1FF, 0xFF0055]; // Gold, Green, Cyan, Magenta
        let currentAccentIndex = 0;

        function initThreeJS() {
            const container = document.getElementById('threejs-container');
            const width = container.clientWidth;
            const height = container.clientHeight;

            // 1. Setup Scene & Fog
            scene = new THREE.Scene();
            scene.background = new THREE.Color(0x111113); // Matched Charcoal Grey
            scene.fog = new THREE.FogExp2(0x111113, 0.08);

            // 2. Setup Camera
            camera = new THREE.PerspectiveCamera(40, width / height, 0.1, 100);
            camera.position.set(6, 3, 8);

            // 3. Setup WebGL Renderer
            renderer = new THREE.WebGLRenderer({ antialias: true, alpha: true });
            renderer.setSize(width, height);
            renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2));
            renderer.shadowMap.enabled = true;
            renderer.shadowMap.type = THREE.PCFSoftShadowMap;
            container.appendChild(renderer.domElement);

            // 4. Orbit Controls
            controls = new THREE.OrbitControls(camera, renderer.domElement);
            controls.enableDamping = true;
            controls.dampingFactor = 0.05;
            controls.maxPolarAngle = Math.PI / 2 - 0.05; // Prevent camera going underground
            controls.minDistance = 3;
            controls.maxDistance = 15;

            // 5. Lighting Setup
            const ambientLight = new THREE.AmbientLight(0x333333);
            scene.add(ambientLight);

            // Main Directional Spot Light representing Showroom highlight
            const mainLight = new THREE.DirectionalLight(0xE2B13C, 2);
            mainLight.position.set(5, 8, 5);
            mainLight.castShadow = true;
            mainLight.shadow.mapSize.width = 1024;
            mainLight.shadow.mapSize.height = 1024;
            scene.add(mainLight);

            // Colored Rim / Neon Light
            const rimLight = new THREE.PointLight(accentColors[currentAccentIndex], 3, 10);
            rimLight.position.set(-4, 1, -4);
            scene.add(rimLight);
            window.rimLight = rimLight; // Expose to change color dynamically

            // 6. Grid Helper (Elegant digital stage floor)
            const gridHelper = new THREE.GridHelper(30, 30, 0xE2B13C, 0x222225);
            gridHelper.position.y = -0.5;
            scene.add(gridHelper);

            // 7. Dynamic Showroom Podium
            const podiumGeom = new THREE.CylinderGeometry(2.5, 2.7, 0.2, 32);
            const podiumMat = new THREE.MeshStandardMaterial({
                color: 0x070708,
                roughness: 0.2,
                metalness: 0.8
            });
            const podium = new THREE.Mesh(podiumGeom, podiumMat);
            podium.position.y = -0.6;
            podium.receiveShadow = true;
            scene.add(podium);

            // 8. Generate Low-Poly Sports Car
            generateShowroomCar();

            // 9. Resize handler
            window.addEventListener('resize', onWindowResize);

            // 10. Start Loop
            animate();
        }

        function generateShowroomCar() {
            if (carModelGroup) scene.remove(carModelGroup);

            carModelGroup = new THREE.Group();

            const bodyMaterial = new THREE.MeshStandardMaterial({
                color: 0x1f1f23,
                roughness: 0.1,
                metalness: 0.9,
                wireframe: isWireframeMode
            });

            const glassMaterial = new THREE.MeshStandardMaterial({
                color: accentColors[currentAccentIndex],
                transparent: true,
                opacity: 0.6,
                roughness: 0.0,
                metalness: 1.0,
                wireframe: isWireframeMode
            });

            const wheelMaterial = new THREE.MeshStandardMaterial({
                color: 0x0a0a0c,
                roughness: 0.8,
                metalness: 0.2,
                wireframe: isWireframeMode
            });

            const accentMaterial = new THREE.MeshStandardMaterial({
                color: accentColors[currentAccentIndex],
                roughness: 0.3,
                metalness: 0.8,
                emissive: accentColors[currentAccentIndex],
                emissiveIntensity: 0.8,
                wireframe: isWireframeMode
            });

            // MAIN CHASSIS
            const mainBodyGeom = new THREE.BoxGeometry(2.8, 0.4, 1.2);
            const mainBody = new THREE.Mesh(mainBodyGeom, bodyMaterial);
            mainBody.position.y = 0.1;
            mainBody.castShadow = true;
            mainBody.receiveShadow = true;
            carModelGroup.add(mainBody);

            // CABIN/ROOF
            const cabinGeom = new THREE.BoxGeometry(1.3, 0.45, 1.0);
            const cabin = new THREE.Mesh(cabinGeom, glassMaterial);
            cabin.position.set(-0.2, 0.5, 0);
            cabin.castShadow = true;
            carModelGroup.add(cabin);

            // FRONT HOOD ACCENT SLOPE
            const hoodGeom = new THREE.BoxGeometry(0.8, 0.2, 1.15);
            const hood = new THREE.Mesh(hoodGeom, bodyMaterial);
            hood.position.set(1.0, 0.0, 0);
            hood.rotation.z = -0.15;
            hood.castShadow = true;
            carModelGroup.add(hood);

            // REAR SPOILER
            const spoilerWingGeom = new THREE.BoxGeometry(0.2, 0.05, 1.3);
            const spoilerWing = new THREE.Mesh(spoilerWingGeom, accentMaterial);
            spoilerWing.position.set(-1.3, 0.45, 0);
            
            const spoilerSupportLGeom = new THREE.BoxGeometry(0.05, 0.2, 0.05);
            const spoilerSupportL = new THREE.Mesh(spoilerSupportLGeom, bodyMaterial);
            spoilerSupportL.position.set(-1.3, 0.3, 0.4);

            const spoilerSupportR = spoilerSupportL.clone();
            spoilerSupportR.position.z = -0.4;

            carModelGroup.add(spoilerWing, spoilerSupportL, spoilerSupportR);

            // WHEELS
            const wheelGeom = new THREE.CylinderGeometry(0.35, 0.35, 0.25, 16);
            wheelGeom.rotateX(Math.PI / 2);

            const frontLeftWheel = new THREE.Mesh(wheelGeom, wheelMaterial);
            frontLeftWheel.position.set(0.9, -0.1, 0.65);
            frontLeftWheel.castShadow = true;

            const frontRightWheel = frontLeftWheel.clone();
            frontRightWheel.position.z = -0.65;

            const rearLeftWheel = frontLeftWheel.clone();
            rearLeftWheel.position.x = -0.9;

            const rearRightWheel = frontRightWheel.clone();
            rearRightWheel.position.x = -0.9;

            carModelGroup.add(frontLeftWheel, frontRightWheel, rearLeftWheel, rearRightWheel);

            // NEON UNDERGLOW BAR
            const neonGeom = new THREE.BoxGeometry(1.8, 0.05, 0.9);
            const neon = new THREE.Mesh(neonGeom, accentMaterial);
            neon.position.y = -0.25;
            carModelGroup.add(neon);

            // Position and add group to scene
            carModelGroup.position.y = 0.1;
            scene.add(carModelGroup);
        }

        function onWindowResize() {
            const container = document.getElementById('threejs-container');
            const width = container.clientWidth;
            const height = container.clientHeight;

            camera.aspect = width / height;
            camera.updateProjectionMatrix();

            renderer.setSize(width, height);
        }

        function animate() {
            requestAnimationFrame(animate);

            // Slowly rotate the car automatically to display dimensions
            if (carModelGroup) {
                carModelGroup.rotation.y += 0.004;
            }

            controls.update();
            renderer.render(scene, camera);
        }

        // CONTROL TRIGGERS FOR THE SHOWROOM UI
        document.getElementById('toggleWireframe').addEventListener('click', () => {
            isWireframeMode = !isWireframeMode;
            generateShowroomCar();
            showNotification(isWireframeMode ? "X-Ray Engine Wireframe activated" : "Solid high-gloss renders restored");
        });

        document.getElementById('toggleLight').addEventListener('click', () => {
            currentAccentIndex = (currentAccentIndex + 1) % accentColors.length;
            const newColor = accentColors[currentAccentIndex];
            
            // Update light and generate geometry to apply changes
            if (window.rimLight) {
                window.rimLight.color.setHex(newColor);
            }
            generateShowroomCar();
            showNotification("Showroom accent color cycled successfully.");
        });

        // INIT & LOAD ROUTINE
        window.addEventListener('DOMContentLoaded', () => {
            lucide.createIcons();
            setTimeout(() => {
                initThreeJS();
            }, 300);
        });
    </script>
</body>
</html>

```
