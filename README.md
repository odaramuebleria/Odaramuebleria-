# Odaramuebleria-
Venta de muebles online
<!DOCTYPE html>
<html lang="es">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Odara Mueblería - Diseño Artesanal</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <style>
        body {
            box-sizing: border-box;
        }

        @import url('https://fonts.googleapis.com/css2?family=Playfair+Display:wght@400;500;600&family=Inter:wght@300;400;500&display=swap');

        .font-playfair {
            font-family: 'Playfair Display', serif;
        }

        .font-inter {
            font-family: 'Inter', sans-serif;
        }

        .wood-gradient {
            background: linear-gradient(135deg, #8B4513 0%, #A0522D 50%, #CD853F 100%);
        }

        .hero-bg {
            background: linear-gradient(rgba(0, 0, 0, 0.4), rgba(0, 0, 0, 0.4)),
                url('data:image/svg+xml,<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 1200 800"><rect fill="%23D2B48C" width="1200" height="800"/><rect fill="%23CD853F" x="0" y="0" width="400" height="800" opacity="0.3"/><rect fill="%23A0522D" x="800" y="0" width="400" height="800" opacity="0.2"/></svg>');
            background-size: cover;
            background-position: center;
        }

        .card-hover {
            transition: all 0.3s ease;
        }

        .card-hover:hover {
            transform: translateY(-5px);
            box-shadow: 0 20px 40px rgba(0, 0, 0, 0.1);
        }

        .gold-accent {
            color: #D4AF37;
        }

        .nav-link {
            position: relative;
            transition: color 0.3s ease;
        }

        .nav-link:hover {
            color: #D4AF37;
        }

        .nav-link::after {
            content: '';
            position: absolute;
            width: 0;
            height: 2px;
            bottom: -5px;
            left: 0;
            background-color: #D4AF37;
            transition: width 0.3s ease;
        }

        .nav-link:hover::after {
            width: 100%;
        }
    </style>
</head>

<body class="font-inter bg-stone-50">
    <header class="bg-white shadow-sm sticky top-0 z-50">
        <nav class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="flex justify-between items-center h-16">
                <div class="flex items-center">
                    <h1 class="font-playfair text-2xl font-semibold text-stone-800">
                        <span class="gold-accent">Odara</span> Mueblería
                    </h1>
                </div>
                <div class="hidden md:flex space-x-8">
                    <a href="#inicio" class="nav-link text-stone-700 font-medium">Inicio</a>
                    <a href="#catalogo" class="nav-link text-stone-700 font-medium">Catálogo</a>
                    <a href="#contacto" class="nav-link text-stone-700 font-medium">Contacto</a>
                    <a href="https://instagram.com/odaramuebleria" target="_blank" rel="noopener noreferrer"
                        class="nav-link text-stone-700 font-medium">Instagram</a>
                </div>
                <button id="mobile-menu-btn" class="md:hidden p-2">
                    <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2"
                            d="M4 6h16M4 12h16M4 18h16"></path>
                    </svg>
                </button>
            </div>
            <div id="mobile-menu" class="md:hidden hidden pb-4">
                <a href="#inicio" class="block py-2 text-stone-700">Inicio</a>
                <a href="#catalogo" class="block py-2 text-stone-700">Catálogo</a>
                <a href="#contacto" class="block py-2 text-stone-700">Contacto</a>
                <a href="https://instagram.com/odaramuebleria" target="_blank" rel="noopener noreferrer"
                    class="block py-2 text-stone-700">Instagram</a>
            </div>
        </nav>
    </header>
    <section id="inicio" class="hero-bg h-full flex items-center justify-center text-white">
        <div class="text-center px-4 py-32">
            <h2 class="font-playfair text-4xl md:text-6xl font-semibold mb-6 leading-tight">
                Diseño artesanal hecho a mano,<br>
                <span class="gold-accent">con alma y madera</span>
            </h2>
            <p class="text-xl md:text-2xl mb-8 font-light max-w-2xl mx-auto">
                Cada pieza cuenta una historia única, creada con pasión y dedicación artesanal
            </p>
            <a href="#catalogo"
                class="inline-block bg-amber-600 hover:bg-amber-700 text-white px-8 py-3 rounded-lg font-medium transition-colors duration-300">
                Ver Catálogo
            </a>
        </div>
    </section>
    <section class="py-20 bg-white">
        <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="grid md:grid-cols-2 gap-12 items-center">
                <div>
                    <h3 class="font-playfair text-3xl md:text-4xl font-semibold text-stone-800 mb-6">
                        Sobre <span class="gold-accent">Nosotros</span>
                    </h3>
                    <p class="text-stone-600 text-lg leading-relaxed mb-6">
                        En Odara Mueblería creemos que cada hogar merece piezas únicas que reflejen la personalidad de
                        quienes lo habitan. Trabajamos con maderas nobles seleccionadas cuidadosamente, combinando
                        técnicas tradicionales de carpintería con diseños contemporáneos.
                    </p>
                    <p class="text-stone-600 text-lg leading-relaxed">
                        Nuestros acabados personalizados y la atención al detalle en cada proceso garantizan muebles que
                        no solo son hermosos, sino que están hechos para durar generaciones.
                    </p>
                </div>
                <div class="bg-stone-100 rounded-lg p-8">
                    <svg class="w-full h-64 text-stone-400" fill="currentColor" viewBox="0 0 400 300">
                        <rect x="50" y="100" width="300" height="150" rx="10" fill="#8B4513" opacity="0.8" />
                        <rect x="70" y="120" width="80" height="110" rx="5" fill="#A0522D" />
                        <rect x="170" y="120" width="80" height="110" rx="5" fill="#A0522D" />
                        <rect x="270" y="120" width="60" height="110" rx="5" fill="#A0522D" />
                        <circle cx="110" cy="175" r="15" fill="#D4AF37" opacity="0.6" />
                        <circle cx="210" cy="175" r="15" fill="#D4AF37" opacity="0.6" />
                        <circle cx="300" cy="175" r="12" fill="#D4AF37" opacity="0.6" />
                        <rect x="60" y="80" width="280" height="20" rx="10" fill="#654321" />
                        <text x="200" y="50" text-anchor="middle" class="font-playfair text-lg" fill="#8B4513">Taller
                            Artesanal</text>
                    </svg>
                </div>
            </div>
        </div>
    </section>
    <section id="catalogo" class="py-20 bg-stone-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="text-center mb-16">
                <h3 class="font-playfair text-3xl md:text-4xl font-semibold text-stone-800 mb-4">
                    Nuestro <span class="gold-accent">Catálogo</span>
                </h3>
                <p class="text-stone-600 text-lg max-w-2xl mx-auto">
                    Descubrí nuestra colección de muebles artesanales, cada uno diseñado y fabricado con la más alta
                    calidad
                </p>
            </div>
            <div class="flex flex-wrap justify-center mb-12 gap-4">
                <button class="category-btn active bg-amber-600 text-white px-6 py-2 rounded-full font-medium transition-colors"
                    data-category="sillas">
                    Sillas
                </button>
                <button
                    class="category-btn bg-white text-stone-700 px-6 py-2 rounded-full font-medium transition-colors hover:bg-stone-100"
                    data-category="mesas">
                    Mesas
                </button>
                <button
                    class="category-btn bg-white text-stone-700 px-6 py-2 rounded-full font-medium transition-colors hover:bg-stone-100"
                    data-category="muebles">
                    Muebles y Almacenamiento
                </button>
                <button
                    class="category-btn bg-white text-stone-700 px-6 py-2 rounded-full font-medium transition-colors hover:bg-stone-100"
                    data-category="mesas-luz">
                    Mesas de Luz
                </button>
            </div>

            <div id="products-grid" class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
                <div class="product-card category-sillas bg-white rounded-lg shadow-md overflow-hidden card-hover">
                    <div class="h-48 bg-gradient-to-br from-amber-100 to-amber-200 flex items-center justify-center">
                        <svg class="w-24 h-24 text-amber-700" fill="currentColor" viewBox="0 0 100 100">
                            <rect x="20" y="70" width="60" height="25" rx="3" fill="#8B4513" />
                            <rect x="25" y="30" width="50" height="40" rx="5" fill="#A0522D" />
                            <rect x="20" y="15" width="60" height="20" rx="10" fill="#CD853F" />
                            <circle cx="35" cy="50" r="3" fill="#D4AF37" />
                            <circle cx="50" cy="50" r="3" fill="#D4AF37" />
                            <circle cx="65" cy="50" r="3" fill="#D4AF37" />
                        </svg>
                    </div>
                    <div class="p-6">
                        <h4 class="font-playfair text-xl font-semibold text-stone-800 mb-2">Silla Capitoné</h4>
                        <p class="text-stone-600 mb-4">Elegante silla con botones decorativos o lisa. Disponible en
                            cuerina, pana o tela.</p>
                        <div class="flex flex-wrap gap-2">
                            <span class="bg-stone-100 text-stone-700 px-3 py-1 rounded-full text-sm">Cuerina</span>
                            <span class="bg-stone-100 text-stone-700 px-3 py-1 rounded-full text-sm">Pana</span>
                            <span class="bg-stone-100 text-stone-700 px-3 py-1 rounded-full text-sm">Tela</span>
                        </div>
                    </div>
                </div>

                <div class="product-card category-sillas bg-white rounded-lg shadow-md overflow-hidden card-hover">
                    <div class="h-48 bg-gradient-to-br from-stone-100 to-stone-200 flex items-center justify-center">
                        <svg class="w-24 h-24 text-stone-700" fill="currentColor" viewBox="0 0 100 100">
                            <rect x="15" y="70" width="70" height="25" rx="3" fill="#8B4513" />
                            <rect x="20" y="30" width="60" height="40" rx="3" fill="#A0522D" />
                            <rect x="15" y="15" width="70" height="20" rx="8" fill="#CD853F" />
                        </svg>
                    </div>
                    <div class="p-6">
                        <h4 class="font-playfair text-xl font-semibold text-stone-800 mb-2">Silla Trineo</h4>
                        <p class="text-stone-600 mb-4">Diseño moderno con base tipo trineo. Disponible en cuerina, pana o
                            tela.</p>
                        <div class="flex flex-wrap gap-2">
                            <span class="bg-stone-100 text-stone-700 px-3 py-1 rounded-full text-sm">Cuerina</span>
                            <span class="bg-stone-100 text-stone-700 px-3 py-1 rounded-full text-sm">Pana</span>
                            <span class="bg-stone-100 text-stone-700 px-3 py-1 rounded-full text-sm">Tela</span>
                        </div>
                    </div>
                </div>

                <div class="product-card category-sillas bg-white rounded-lg shadow-md overflow-hidden card-hover">
                    <div class="h-48 bg-gradient-to-br from-amber-100 to-stone-200 flex items-center justify-center">
                        <svg class="w-24 h-24 text-amber-800" fill="currentColor" viewBox="0 0 100 100">
                            <rect x="25" y="70" width="50" height="25" rx="3" fill="#8B4513" />
                            <rect x="30" y="35" width="40" height="35" rx="5" fill="#A0522D" />
                            <rect x="25" y="20" width="50" height="20" rx="10" fill="#CD853F" />
                        </svg>
                    </div>
                    <div class="p-6">
                        <h4 class="font-playfair text-xl font-semibold text-stone-800 mb-2">Silla Borneo</h4>
                        <p class="text-stone-600 mb-4">Estilo contemporáneo con líneas limpias. Disponible en cuerina,
                            pana o tela.</p>
                        <div class="flex flex-wrap gap-2">
                            <span class="bg-stone-100 text-stone-700 px-3 py-1 rounded-full text-sm">Cuerina</span>
                            <span class="bg-stone-100 text-stone-700 px-3 py-1 rounded-full text-sm">Pana</span>
                            <span class="bg-stone-100 text-stone-700 px-3 py-1 rounded-full text-sm">Tela</span>
                        </div>
                    </div>
                </div>

                <div class="product-card category-mesas bg-white rounded-lg shadow-md overflow-hidden card-hover"
                    style="display: none;">
                    <div class="h-48 bg-gradient-to-br from-amber-100 to-amber-200 flex items-center justify-center">
                        <svg class="w-32 h-24 text-amber-700" fill="currentColor" viewBox="0 0 120 80">
                            <ellipse cx="60" cy="20" rx="50" ry="8" fill="#8B4513" />
                            <rect x="25" y="20" width="8" height="50" fill="#A0522D" />
                            <rect x="87" y="20" width="8" height="50" fill="#A0522D" />
                            <ellipse cx="30" cy="70" rx="12" ry="4" fill="#654321" />
                            <ellipse cx="90" cy="70" rx="12" ry="4" fill="#654321" />
                        </svg>
                    </div>
                    <div class="p-6">
                        <h4 class="font-playfair text-xl font-semibold text-stone-800 mb-2">Mesa 2 Copas</h4>
                        <p class="text-stone-600 mb-4">Mesa elegante con base de dos copas, perfecta para comedores.</p>
                        <span class="bg-amber-100 text-amber-800 px-3 py-1 rounded-full text-sm">Madera Maciza</span>
                    </div>
                </div>

                <div class="product-card category-mesas bg-white rounded-lg shadow-md overflow-hidden card-hover"
                    style="display: none;">
                    <div class="h-48 bg-gradient-to-br from-stone-100 to-stone-200 flex items-center justify-center">
                        <svg class="w-28 h-24 text-stone-700" fill="currentColor" viewBox="0 0 100 80">
                            <rect x="20" y="15" width="60" height="8" rx="4" fill="#8B4513" />
                            <rect x="25" y="23" width="6" height="40" fill="#A0522D" />
                            <rect x="45" y="23" width="6" height="40" fill="#A0522D" />
                            <rect x="69" y="23" width="6" height="40" fill="#A0522D" />
                            <rect x="49" y="23" width="6" height="40" fill="#A0522D" />
                        </svg>
                    </div>
                    <div class="p-6">
                        <h4 class="font-playfair text-xl font-semibold text-stone-800 mb-2">Mesa Ratona 4 Copas</h4>
                        <p class="text-stone-600 mb-4">Mesa de centro con cuatro patas tipo copa, ideal para living.</p>
                        <span class="bg-amber-100 text-amber-800 px-3 py-1 rounded-full text-sm">Madera Maciza</span>
                    </div>
                </div>

                <div class="product-card category-mesas bg-white rounded-lg shadow-md overflow-hidden card-hover"
                    style="display: none;">
                    <div class="h-48 bg-gradient-to-br from-amber-100 to-stone-200 flex items-center justify-center">
                        <svg class="w-32 h-24 text-amber-800" fill="currentColor" viewBox="0 0 120 80">
                            <rect x="15" y="15" width="90" height="10" rx="5" fill="#8B4513" />
                            <rect x="20" y="25" width="6" height="40" fill="#2F2F2F" />
                            <rect x="94" y="25" width="6" height="40" fill="#2F2F2F" />
                        </svg>
                    </div>
                    <div class="p-6">
                        <h4 class="font-playfair text-xl font-semibold text-stone-800 mb-2">Mesa Manhattan Petiribí</h4>
                        <p class="text-stone-600 mb-4">Mesa moderna con madera petiribí maciza y patas de hierro.</p>
                        <div class="flex flex-wrap gap-2">
                            <span class="bg-amber-100 text-amber-800 px-3 py-1 rounded-full text-sm">Petiribí</span>
                            <span class="bg-stone-100 text-stone-700 px-3 py-1 rounded-full text-sm">Hierro</span>
                        </div>
                    </div>
                </div>

                <div class="product-card category-muebles bg-white rounded-lg shadow-md overflow-hidden card-hover"
                    style="display: none;">
                    <div class="h-48 bg-gradient-to-br from-amber-100 to-amber-200 flex items-center justify-center">
                        <svg class="w-32 h-24 text-amber-700" fill="currentColor" viewBox="0 0 120 80">
                            <rect x="20" y="20" width="80" height="50" rx="4" fill="#8B4513" />
                            <rect x="25" y="25" width="25" height="20" rx="2" fill="#A0522D" />
                            <rect x="55" y="25" width="25" height="20" rx="2" fill="#A0522D" />
                            <rect x="85" y="25" width="10" height="40" rx="2" fill="#CD853F" />
                            <circle cx="37" cy="35" r="2" fill="#D4AF37" />
                            <circle cx="67" cy="35" r="2" fill="#D4AF37" />
                        </svg>
                    </div>
                    <div class="p-6">
                        <h4 class="font-playfair text-xl font-semibold text-stone-800 mb-2">Vajillero RH</h4>
                        <p class="text-stone-600 mb-4">Vajillero estilo Restoration Hardware con amplio almacenamiento.
                        </p>
                        <span class="bg-amber-100 text-amber-800 px-3 py-1 rounded-full text-sm">Roble</span>
                    </div>
                </div>

                <div class="product-card category-muebles bg-white rounded-lg shadow-md overflow-hidden card-hover"
                    style="display: none;">
                    <div class="h-48 bg-gradient-to-br from-stone-100 to-stone-200 flex items-center justify-center">
                        <svg class="w-28 h-32 text-stone-700" fill="currentColor" viewBox="0 0 100 120">
                            <rect x="25" y="20" width="50" height="80" rx="4" fill="#8B4513" />
                            <rect x="30" y="25" width="40" height="25" rx="2" fill="none" stroke="#A0522D"
                                stroke-width="2" />
                            <rect x="30" y="55" width="40" height="20" rx="2" fill="#A0522D" />
                            <rect x="30" y="80" width="40" height="15" rx="2" fill="#A0522D" />
                            <circle cx="65" cy="65" r="2" fill="#D4AF37" />
                        </svg>
                    </div>
                    <div class="p-6">
                        <h4 class="font-playfair text-xl font-semibold text-stone-800 mb-2">Cristalero Petiribí</h4>
                        <p class="text-stone-600 mb-4">Cristalero con puertas de vidrio y estantes internos.</p>
                        <span class="bg-amber-100 text-amber-800 px-3 py-1 rounded-full text-sm">Petiribí Placa</span>
                    </div>
                </div>

                <div class="product-card category-muebles bg-white rounded-lg shadow-md overflow-hidden card-hover"
                    style="display: none;">
                    <div class="h-48 bg-gradient-to-br from-amber-100 to-stone-200 flex items-center justify-center">
                        <svg class="w-32 h-20 text-amber-800" fill="currentColor" viewBox="0 0 120 70">
                            <rect x="20" y="25" width="80" height="35" rx="4" fill="#8B4513" />
                            <rect x="25" y="30" width="15" height="25" rx="2" fill="#A0522D" />
                            <rect x="45" y="30" width="15" height="25" rx="2" fill="#A0522D" />
                            <rect x="65" y="30" width="15" height="25" rx="2" fill="#A0522D" />
                            <rect x="85" y="30" width="10" height="25" rx="2" fill="#A0522D" />
                            <circle cx="32" cy="42" r="1.5" fill="#D4AF37" />
                            <circle cx="52" cy="42" r="1.5" fill="#D4AF37" />
                            <circle cx="72" cy="42" r="1.5" fill="#D4AF37" />
                        </svg>
                    </div>
                    <div class="p-6">
                        <h4 class="font-playfair text-xl font-semibold text-stone-800 mb-2">Cómoda RH</h4>
                        <p class="text-stone-600 mb-4">Cómoda con múltiples cajones, disponible en RH o petiribí.</p>
                        <div class="flex flex-wrap gap-2">
                            <span class="bg-amber-100 text-amber-800 px-3 py-1 rounded-full text-sm">Roble</span>
                            <span class="bg-stone-100 text-stone-700 px-3 py-1 rounded-full text-sm">Petiribí</span>
                        </div>
                    </div>
                </div>

                <div class="product-card category-mesas-luz bg-white rounded-lg shadow-md overflow-hidden card-hover"
                    style="display: none;">
                    <div class="h-48 bg-gradient-to-br from-amber-100 to-amber-200 flex items-center justify-center">
                        <svg class="w-20 h-24 text-amber-700" fill="currentColor" viewBox="0 0 80 100">
                            <rect x="20" y="30" width="40" height="50" rx="4" fill="#8B4513" />
                            <rect x="25" y="35" width="30" height="15" rx="2" fill="#A0522D" />
                            <rect x="25" y="55" width="30" height="20" rx="2" fill="#A0522D" />
                            <circle cx="55" cy="42" r="2" fill="#D4AF37" />
                            <circle cx="55" cy="65" r="2" fill="#D4AF37" />
                        </svg>
                    </div>
                    <div class="p-6">
                        <h4 class="font-playfair text-xl font-semibold text-stone-800 mb-2">Mesa de Luz RH</h4>
                        <p class="text-stone-600 mb-4">Mesa de luz estilo Restoration Hardware con cajones. Se vende el
                            par.</p>
                        <div class="flex flex-wrap gap-2">
                            <span class="bg-amber-100 text-amber-800 px-3 py-1 rounded-full text-sm">Roble</span>
                            <span class="bg-stone-100 text-stone-700 px-3 py-1 rounded-full text-sm">Par</span>
                        </div>
                    </div>
                </div>

                <div class="product-card category-mesas-luz bg-white rounded-lg shadow-md overflow-hidden card-hover"
                    style="display: none;">
                    <div class="h-48 bg-gradient-to-br from-stone-100 to-stone-200 flex items-center justify-center">
                        <svg class="w-20 h-24 text-stone-700" fill="currentColor" viewBox="0 0 80 100">
                            <rect x="20" y="30" width="40" height="50" rx="4" fill="#8B4513" />
                            <rect x="25" y="40" width="30" height="30" rx="2" fill="#A0522D" />
                            <circle cx="55" cy="55" r="2" fill="#D4AF37" />
                        </svg>
                    </div>
                    <div class="p-6">
                        <h4 class="font-playfair text-xl font-semibold text-stone-800 mb-2">Mesa de Luz Petiribí</h4>
                        <p class="text-stone-600 mb-4">Mesa de luz en madera petiribí con diseño minimalista. Se vende el
                            par.</p>
                        <div class="flex flex-wrap gap-2">
                            <span class="bg-amber-100 text-amber-800 px-3 py-1 rounded-full text-sm">Petiribí</span>
                            <span class="bg-stone-100 text-stone-700 px-3 py-1 rounded-full text-sm">Par</span>
                        </div>
                    </div>
                </div>

                <div class="product-card category-mesas-luz bg-white rounded-lg shadow-md overflow-hidden card-hover"
                    style="display: none;">
                    <div class="h-48 bg-gradient-to-br from-amber-100 to-stone-200 flex items-center justify-center">
                        <svg class="w-20 h-24 text-amber-800" fill="currentColor" viewBox="0 0 80 100">
                            <rect x="20" y="30" width="40" height="50" rx="6" fill="#8B4513" />
                            <rect x="25" y="35" width="30" height="40" rx="3" fill="#A0522D" />
                            <circle cx="40" cy="55" r="3" fill="#D4AF37" />
                        </svg>
                    </div>
                    <div class="p-6">
                        <h4 class="font-playfair text-xl font-semibold text-stone-800 mb-2">Mesa de Luz Dallas</h4>
                        <p class="text-stone-600 mb-4">Mesa de luz con diseño contemporáneo y líneas suaves. Se vende el
                            par.</p>
                        <div class="flex flex-wrap gap-2">
                            <span class="bg-amber-100 text-amber-800 px-3 py-1 rounded-full text-sm">Paraíso</span>
                            <span class="bg-stone-100 text-stone-700 px-3 py-1 rounded-full text-sm">Par</span>
                        </div>
                    </div>
                </div>
            </div>
        </div>

    </section>
    <section class="py-20 bg-white">
        <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="text-center mb-16">
                <h3 class="font-playfair text-3xl md:text-4xl font-semibold text-stone-800 mb-4">
                    Materiales y <span class="gold-accent">Terminaciones</span>
                </h3>
                <p class="text-stone-600 text-lg max-w-2xl mx-auto">
                    Trabajamos con las mejores maderas y ofrecemos una amplia gama de acabados personalizados
                </p>
            </div>
            <div class="grid md:grid-cols-2 gap-12">
                <div>
                    <h4 class="font-playfair text-2xl font-semibold text-stone-800 mb-6">Maderas Nobles</h4>
                    <div class="space-y-4">
                        <div class="flex items-center space-x-3">
                            <div class="w-4 h-4 bg-amber-600 rounded-full"></div>
                            <span class="text-stone-700 font-medium">Roble</span>
                        </div>
                        <div class="flex items-center space-x-3">
                            <div class="w-4 h-4 bg-yellow-700 rounded-full"></div>
                            <span class="text-stone-700 font-medium">Pino</span>
                        </div>
                        <div class="flex items-center space-x-3">
                            <div class="w-4 h-4 bg-stone-400 rounded-full"></div>
                            <span class="text-stone-700 font-medium">Álamo</span>
                        </div>
                        <div class="flex items-center space-x-3">
                            <div class="w-4 h-4 bg-amber-800 rounded-full"></div>
                            <span class="text-stone-700 font-medium">Petiribí</span>
                        </div>
                        <div class="flex items-center space-x-3">
                            <div class="w-4 h-4 bg-yellow-900 rounded-full"></div>
                            <span class="text-stone-700 font-medium">Guayubira</span>
                        </div>
                    </div>

                    <h5 class="font-playfair text-xl font-semibold text-stone-800 mt-8 mb-4">Acabados</h5>
                    <div class="flex flex-wrap gap-3">
                        <span class="bg-stone-100 text-stone-700 px-4 py-2 rounded-lg">Macizo</span>
                        <span class="bg-stone-100 text-stone-700 px-4 py-2 rounded-lg">Placa</span>
                    </div>
                </div>

                <div>
                    <h4 class="font-playfair text-2xl font-semibold text-stone-800 mb-6">Colores de Pintura</h4>
                    <div class="grid grid-cols-2 gap-4">
                        <div class="flex items-center space-x-3">
                            <div class="w-6 h-6 bg-white border-2 border-stone-300 rounded"></div>
                            <span class="text-stone-700">Blanco</span>
                        </div>
                        <div class="flex items-center space-x-3">
                            <div class="w-6 h-6 bg-stone-200 rounded"></div>
                            <span class="text-stone-700">Blanco Gastado</span>
                        </div>
                        <div class="flex items-center space-x-3">
                            <div class="w-6 h-6 bg-amber-200 rounded"></div>
                            <span class="text-stone-700">Capuchino Claro</span>
                        </div>
                        <div class="flex items-center space-x-3">
                            <div class="w-6 h-6 bg-amber-700 rounded"></div>
                            <span class="text-stone-700">Capuchino Oscuro</span>
                        </div>
                        <div class="flex items-center space-x-3">
                            <div class="w-6 h-6 bg-black rounded"></div>
                            <span class="text-stone-700">Negro</span>
                        </div>
                        <div class="flex items-center space-x-3">
                            <div class="w-6 h-6 bg-stone-700 rounded"></div>
                            <span class="text-stone-700">Negro Gastado</span>
                        </div>
                    </div>
                </div>
            </div>
        </div>

    </section>
    <section id="contacto" class="py-20 wood-gradient text-white">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8 text-center">
            <h3 class="font-playfair text-3xl md:text-4xl font-semibold mb-6">
                Contactanos
            </h3>
            <p class="text-xl mb-8 opacity-90">
                ¿Tenés alguna consulta o querés un presupuesto personalizado? Estamos aquí para ayudarte
            </p>
            <div class="flex flex-col sm:flex-row gap-6 justify-center items-center">
                <a href="https://wa.me/5491123456789?text=Hola! Me interesa conocer más sobre los muebles de Odara Mueblería"
                    target="_blank" rel="noopener noreferrer"
                    class="bg-green-600 hover:bg-green-700 text-white px-8 py-4 rounded-lg font-medium transition-colors duration-300 flex items-center space-x-3">
                    <svg class="w-6 h-6" fill="currentColor" viewBox="0 0 24 24">
                        <path
                            d="M17.472 14.382c-.297-.149-1.758-.867-2.03-.967-.273-.099-.471-.148-.67.15-.197.297-.767.966-.94 1.164-.173.199-.347.223-.644.075-.297-.15-1.255-.463-2.39-1.475-.883-.788-1.48-1.761-1.653-2.059-.173-.297-.018-.458.13-.606.134-.133.298-.347.446-.52.149-.174.198-.298.298-.497.099-.198.05-.371-.025-.52-.075-.149-.669-1.612-.916-2.207-.242-.579-.487-.5-.669-.51-.173-.008-.371-.01-.57-.01-.198 0-.52.074-.792.372-.272.297-1.04 1.016-1.04 2.479 0 1.462 1.065 2.875 1.213 3.074.149.198 2.096 3.2 5.077 4.487.709.306 1.262.489 1.694.625.712.227 1.36.195 1.871.118.571-.085 1.758-.719 2.006-1.413.248-.694.248-1.289.173-1.413-.074-.124-.272-.198-.57-.347m-5.421 7.403h-.004a9.87 9.87 0 01-5.031-1.378l-.361-.214-3.741.982.998-3.648-.235-.374a9.86 9.86 0 01-1.51-5.26c.001-5.45 4.436-9.884 9.888-9.884 2.64 0 5.122 1.03 6.988 2.898a9.825 9.825 0 012.893 6.994c-.003 5.45-4.437 9.884-9.885 9.884m8.413-18.297A11.815 11.815 0 0012.05 0C5.495 0 .16 5.335.157 11.892c0 2.096.547 4.142 1.588 5.945L.057 24l6.305-1.654a11.882 11.882 0 005.683 1.448h.005c6.554 0 11.89-5.335 11.893-11.893A11.821 11.821 0 0020.885 3.106" />
                    </svg>
                    <span>WhatsApp</span>
                </a>

                <a href="https://instagram.com/odaramuebleria" target="_blank" rel="noopener noreferrer"
                    class="bg-pink-600 hover:bg-pink-700 text-white px-8 py-4 rounded-lg font-medium transition-colors duration-300 flex items-center space-x-3">
                    <svg class="w-6 h-6" fill="currentColor" viewBox="0 0 24 24">
                        <path
                            d="M12 2.163c3.204 0 3.584.012 4.85.07 3.252.148 4.771 1.691 4.919 4.919.058 1.266.069 1.646.069 4.854 0 3.204-.012 3.584-.07 4.85-.148 3.252-1.691 4.771-4.919 4.919-1.266.058-1.646.069-4.854.069-3.204 0-3.584-.012-4.85-.07-3.252-.148-4.771-1.691-4.919-4.919-.058-1.266-.069-1.646-.069-4.854 0-3.204.012-3.584.07-4.85.148-3.252 1.691-4.771 4.919-4.919 1.266-.058 1.646-.069 4.854-.069zm0-2.163c-3.259 0-3.667.014-4.947.072-4.358.203-6.78 2.625-6.984 6.984-.058 1.28-.072 1.688-.072 4.947 0 3.259.014 3.668.072 4.947.204 4.358 2.626 6.78 6.984 6.984 1.28.058 1.688.072 4.947.072 3.259 0 3.668-.014 4.947-.072 4.358-.204 6.78-2.626 6.984-6.984.058-1.28.072-1.688.072-4.947 0-3.259-.014-3.667-.072-4.947-.204-4.358-2.625-6.78-6.984-6.984-1.28-.058-1.687-.072-4.947-.072zm0 5.838a6.162 6.162 0 100 12.324 6.162 6.162 0 000-12.324zm0 10.162a4 4 0 110-8 4 4 0 010 8zm6.541-10.162a1.44 1.44 0 100 2.88 1.44 1.44 0 000-2.88z" />
                    </svg>
                    <span>Instagram</span>
                </a>
            </div>
        </div>
    </section>

    <footer class="bg-stone-800 text-white py-8">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center">
            <p class="font-playfair text-xl font-semibold mb-2">
                Odara Mueblería
            </p>
            <p class="text-stone-400 text-sm">
                Diseño Artesanal y Muebles con Alma. Todos los derechos reservados &copy; 2025
            </p>
        </div>
    </footer>

    <script>
        // 1. Funcionalidad del Menú Móvil
        const mobileMenuBtn = document.getElementById('mobile-menu-btn');
        const mobileMenu = document.getElementById('mobile-menu');

        mobileMenuBtn.addEventListener('click', () => {
            mobileMenu.classList.toggle('hidden');
        });

        // 2. Funcionalidad de Filtrado de Catálogo (Cat Tabs)
        const categoryButtons = document.querySelectorAll('.category-btn');
        const products = document.querySelectorAll('.product-card');

        categoryButtons.forEach(button => {
            button.addEventListener('click', () => {
                // A. Quitar el estilo 'activo' de todos los botones
                categoryButtons.forEach(btn => {
                    btn.classList.remove('bg-amber-600', 'text-white');
                    btn.classList.add('bg-white', 'text-stone-700', 'hover:bg-stone-100');
                });

                // B. Añadir el estilo 'activo' al botón clicado
                button.classList.add('bg-amber-600', 'text-white');
                button.classList.remove('bg-white', 'text-stone-700', 'hover:bg-stone-100');

                const category = button.getAttribute('data-category');

                // C. Mostrar/Ocultar Productos
                products.forEach(product => {
                    // Muestra solo si el producto tiene la clase de la categoría
                    if (product.classList.contains(`category-${category}`)) {
                        product.style.display = 'block';
                    } else {
                        product.style.display = 'none';
                    }
                });
            });
        });
    </script>
</body>

</html>
