<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>KDEX - Store | Curated Tech, Smartwatches & Keyboards (Vintage)</title>
    
    <!-- SEO Metadata for Search Engines -->
    <meta name="description" content="Shop the KDEX online store for curated tech products: smartwatches, power banks, mechanical keyboards, and more. Get great deals and discounts!">
    <meta name="keywords" content="KDEX, tech store, smart watch, mechanical keyboard, power bank, wireless mouse, electronics, online shopping">
    
    <!-- Open Graph / Social Media Tags (for sharing previews) -->
    <meta property="og:title" content="KDEX - Curated Tech Products Store">
    <meta property="og:description" content="Shop the KDEX online store for curated tech products: smartwatches, power banks, mechanical keyboards, and more.">
    <meta property="og:type" content="website">
    
    <!-- Load Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        // Changed to serif for a more classic, vintage feel
                        sans: ['Georgia', 'serif'], 
                        serif: ['Georgia', 'serif'],
                    },
                    colors: {
                        // New Vintage Color Palette
                        'kdex-primary': '#5C4033', // Deep Coffee Brown (Text/Headers)
                        'kdex-accent': '#B8860B', // Dark Goldenrod (Buttons/Highlights)
                        'kdex-bg': '#F5E6CC',     // Muted Cream/Beige (Background)
                        'kdex-card': '#FFFBF5',   // Slightly lighter card background
                    }
                }
            }
        }
    </script>
    <style>
        /* Custom styling for subtle aesthetic enhancements */
        .product-item {
            transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
            /* Soft, aged paper-like shadow */
            box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1); 
        }
        .product-item:hover {
            transform: translateY(-2px); /* Less dramatic lift */
            box-shadow: 0 6px 10px rgba(0, 0, 0, 0.15); /* Softer hover shadow */
        }
        /* Enhanced button styling for both Add to Cart and Buy Now */
        .action-button {
            transition: all 0.2s;
            /* Give buttons a subtle inset look */
            box-shadow: inset 0 1px 0 rgba(255, 255, 255, 0.2), 0 1px 2px rgba(0, 0, 0, 0.2);
            border: 1px solid rgba(0, 0, 0, 0.1);
        }
        .action-button:hover {
            transform: scale(1.0); /* Remove the scale for vintage feel */
            box-shadow: inset 0 1px 0 rgba(255, 255, 255, 0.2), 0 2px 4px rgba(0, 0, 0, 0.3);
            opacity: 0.9;
        }
        /* Style for the main container and body background */
        body {
            background-color: var(--kdex-bg);
            color: #5C4033;
        }
    </style>
</head>
<body class="bg-kdex-bg font-serif text-kdex-primary">

    <!-- Header - Darker top bar with subtle color accents -->
    <header class="bg-kdex-primary text-kdex-bg py-6 border-b-4 border-kdex-accent shadow-md">
        <!-- Added text-center here to center the title and tagline -->
        <div class="container mx-auto px-4 text-center">
            <h1 class="text-4xl font-serif font-extrabold tracking-wide uppercase">KDEX Emporium</h1>
            <p class="mt-1 text-sm opacity-80">Curated goods for the discerning tech enthusiast.</p>
        </div>
    </header>

    <!-- Product Grid Container -->
    <main class="container mx-auto px-4 py-12">
        <h2 class="text-3xl font-bold mb-8 text-kdex-primary border-b-2 border-kdex-accent pb-2">Featured Goods</h2>

        <!-- Responsive Grid Layout: 2 columns on small screens, 3 on medium/large -->
        <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-8">

            <!-- Product Item 1: Smartwatch -->
            <div class="product-item bg-kdex-card p-6 rounded-lg shadow-md border border-kdex-accent/30" data-name="kinddi-Series Smartwatch" data-price="1909.99">
                <img 
                   src="https://placehold.co/400x300/1D4ED8/FFFFFF?text=kinddi+Watch+Ultra" 
                    alt="kinddi-Series Smartwatch" 
                    class="w-full h-48 object-cover mb-4 rounded-md border border-gray-300"
                >
                <div class="text-center">
                    <p class="text-sm text-gray-600 mb-1 font-sans">Wearables</p>
                    <h3 class="product-name text-xl font-bold leading-tight mb-2">kinddi-Series Smartwatch</h3>
                    <div class="product-discount bg-kdex-accent text-kdex-primary text-xs font-semibold px-3 py-1 rounded inline-block mb-3 shadow-sm">15% OFF</div>
                    <p class="product-price text-3xl font-extrabold">₹1,909.99</p>
                    
                    <!-- DUAL BUTTONS -->
                    <div class="mt-4 flex space-x-3">
                        <button class="action-button w-1/2 bg-gray-300 text-kdex-primary py-3 rounded-lg font-semibold hover:bg-gray-400" onclick="handleAction('cart', this)">
                            Add to Basket
                        </button>
                        <button class="action-button w-1/2 bg-kdex-accent text-kdex-primary py-3 rounded-lg font-semibold hover:opacity-90" onclick="handleAction('buy', this)">
                            Acquire Now
                        </button>
                    </div>
                </div>
            </div>

            <!-- Product Item 2: Apple Watch Ultra -->
            <div class="product-item bg-kdex-card p-6 rounded-lg shadow-md border border-kdex-accent/30" data-name="Apple Watch Ultra" data-price="2490.00">
                <img 
                    src="https://placehold.co/400x300/1D4ED8/FFFFFF?text=Apple+Watch+Ultra" 
                    alt="Apple Watch Ultra" 
                    class="w-full h-48 object-cover mb-4 rounded-md border border-gray-300"
                >
                <div class="text-center">
                    <p class="text-sm text-gray-600 mb-1 font-sans">Premium Wearables</p>
                    <h3 class="product-name text-xl font-bold leading-tight mb-2">Apple Watch Ultra</h3>
                    <div class="product-discount bg-green-700/70 text-white text-xs font-semibold px-3 py-1 rounded inline-block mb-3 shadow-sm">SALE 15%</div>
                    <p class="product-price text-3xl font-extrabold">₹2,490.00</p>
                    
                    <!-- DUAL BUTTONS -->
                    <div class="mt-4 flex space-x-3">
                        <button class="action-button w-1/2 bg-gray-300 text-kdex-primary py-3 rounded-lg font-semibold hover:bg-gray-400" onclick="handleAction('cart', this)">
                            Add to Basket
                        </button>
                        <button class="action-button w-1/2 bg-kdex-accent text-kdex-primary py-3 rounded-lg font-semibold hover:opacity-90" onclick="handleAction('buy', this)">
                            Acquire Now
                        </button>
                    </div>
                </div>
            </div>

            <!-- Product Item 3: Power Bank -->
            <div class="product-item bg-kdex-card p-6 rounded-lg shadow-md border border-kdex-accent/30" data-name="MegaCharge Power Bank 10000mAh" data-price="490.50">
                <img 
                    src="https://placehold.co/400x300/10B981/FFFFFF?text=Power+Bank" 
                    alt="MegaCharge Power Bank 10000mAh" 
                    class="w-full h-48 object-cover mb-4 rounded-md border border-gray-300"
                >
                <div class="text-center">
                    <p class="text-sm text-gray-600 mb-1 font-sans">Accessories</p>
                    <h3 class="product-name text-xl font-bold leading-tight mb-2">MegaCharge Power Bank 10000mAh</h3>
                    <div class="product-discount bg-kdex-accent text-kdex-primary text-xs font-semibold px-3 py-1 rounded inline-block mb-3 shadow-sm">20% Discount</div>
                    <p class="product-price text-3xl font-extrabold">₹490.50</p>
                    
                    <!-- DUAL BUTTONS -->
                    <div class="mt-4 flex space-x-3">
                        <button class="action-button w-1/2 bg-gray-300 text-kdex-primary py-3 rounded-lg font-semibold hover:bg-gray-400" onclick="handleAction('cart', this)">
                            Add to Basket
                        </button>
                        <button class="action-button w-1/2 bg-kdex-accent text-kdex-primary py-3 rounded-lg font-semibold hover:opacity-90" onclick="handleAction('buy', this)">
                            Acquire Now
                        </button>
                    </div>
                </div>
            </div>
            
            <!-- Product Item 4: Wireless Mouse -->
            <div class="product-item bg-kdex-card p-6 rounded-lg shadow-md border border-kdex-accent/30" data-name="Ego Wireless Mouse" data-price="305.99">
                <img 
                    src="https://placehold.co/400x300/F97316/FFFFFF?text=Wireless+Mouse" 
                    alt="Ego Wireless Mouse" 
                    class="w-full h-48 object-cover mb-4 rounded-md border border-gray-300"
                >
                <div class="text-center">
                    <p class="text-sm text-gray-600 mb-1 font-sans">Peripherals</p>
                    <h3 class="product-name text-xl font-bold leading-tight mb-2">Ego Wireless Mouse</h3>
                    <div class="product-discount bg-blue-700/70 text-white text-xs font-semibold px-3 py-1 rounded inline-block mb-3 shadow-sm">16% Savings</div>
                    <p class="product-price text-3xl font-extrabold">₹305.99</p>
                    
                    <!-- DUAL BUTTONS -->
                    <div class="mt-4 flex space-x-3">
                        <button class="action-button w-1/2 bg-gray-300 text-kdex-primary py-3 rounded-lg font-semibold hover:bg-gray-400" onclick="handleAction('cart', this)">
                            Add to Basket
                        </button>
                        <button class="action-button w-1/2 bg-kdex-accent text-kdex-primary py-3 rounded-lg font-semibold hover:opacity-90" onclick="handleAction('buy', this)">
                            Acquire Now
                        </button>
                    </div>
                </div>
            </div>
            
            <!-- Product Item 5: Keyboard -->
            <div class="product-item bg-kdex-card p-6 rounded-lg shadow-md border border-kdex-accent/30" data-name="RGB Mechanical Keyboard" data-price="1200.00">
                <img 
                    src="https://placehold.co/400x300/8B5CF6/FFFFFF?text=Mechanical+Keyboard" 
                    alt="RGB Mechanical Keyboard" 
                    class="w-full h-48 object-cover mb-4 rounded-md border border-gray-300"
                >
                <div class="text-center">
                    <p class="text-sm text-gray-600 mb-1 font-sans">Gaming Gear</p>
                    <h3 class="product-name text-xl font-bold leading-tight mb-2">RGB Mechanical Keyboard</h3>
                    <div class="product-discount bg-red-800/70 text-white text-xs font-semibold px-3 py-1 rounded inline-block mb-3 shadow-sm">Limited Stock!</div>
                    <p class="product-price text-3xl font-extrabold">₹1,200.00</p>
                    
                    <!-- DUAL BUTTONS -->
                    <div class="mt-4 flex space-x-3">
                        <button class="action-button w-1/2 bg-gray-300 text-kdex-primary py-3 rounded-lg font-semibold hover:bg-gray-400" onclick="handleAction('cart', this)">
                            Add to Basket
                        </button>
                        <button class="action-button w-1/2 bg-kdex-accent text-kdex-primary py-3 rounded-lg font-semibold hover:opacity-90" onclick="handleAction('buy', this)">
                            Acquire Now
                        </button>
                    </div>
                </div>
            </div>
            
            <!-- Product Item 6: Sample Product -->
            <div class="product-item bg-kdex-card p-6 rounded-lg shadow-md border border-kdex-accent/30" data-name="Noise Cancelling Headphones X5" data-price="1750.00">
                <img 
                    src="https://placehold.co/400x300/34D399/FFFFFF?text=New+Headphones" 
                    alt="Noise Cancelling Headphones" 
                    class="w-full h-48 object-cover mb-4 rounded-md border border-gray-300"
                >
                <div class="text-center">
                    <p class="text-sm text-gray-600 mb-1 font-sans">Audio</p>
                    <h3 class="product-name text-xl font-bold leading-tight mb-2">Noise Cancelling Headphones X5</h3>
                    <div class="product-discount bg-green-700/70 text-white text-xs font-semibold px-3 py-1 rounded inline-block mb-3 shadow-sm">Free Shipping</div>
                    <p class="product-price text-3xl font-extrabold">₹1,750.00</p>
                    
                    <!-- DUAL BUTTONS -->
                    <div class="mt-4 flex space-x-3">
                        <button class="action-button w-1/2 bg-gray-300 text-kdex-primary py-3 rounded-lg font-semibold hover:bg-gray-400" onclick="handleAction('cart', this)">
                            Add to Basket
                        </button>
                        <button class="action-button w-1/2 bg-kdex-accent text-kdex-primary py-3 rounded-lg font-semibold hover:opacity-90" onclick="handleAction('buy', this)">
                            Acquire Now
                        </button>
                    </div>
                </div>
            </div>
        </div>
    </main>

    <!-- Footer for complete look -->
    <footer class="bg-kdex-primary text-kdex-bg text-center p-4 mt-12 border-t-4 border-kdex-accent">
        <p>&copy; 2025 KDEX Emporium. All rights reserved.</p>
    </footer>

    <!-- MODAL 1: ADD TO CART CONFIRMATION WINDOW -->
    <div id="cart-modal" class="hidden fixed inset-0 bg-kdex-primary bg-opacity-75 flex items-center justify-center p-4 z-50 transition-opacity duration-300">
        <div class="bg-kdex-card rounded-lg shadow-2xl p-6 w-full max-w-md transform scale-100 transition-transform duration-300 border-4 border-kdex-accent">
            <h3 id="cart-modal-title" class="text-2xl font-bold text-kdex-primary mb-4 border-b-2 border-kdex-primary/50 pb-2 flex items-center">
                <!-- Icon for Cart -->
                <svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6 mr-2 text-green-700" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 3h2l.4 2M7 13h10l4-8H5.4M7 13L5.4 5M7 13l-2.293 2.293c-.63.63-.184 1.707.707 1.707H17m0 0a2 2 0 100 4 2 2 0 000-4zm-8 2a2 2 0 11-4 0 2 2 0 014 0z" />
                </svg>
                Item Added to Basket!
            </h3>
            <p id="cart-modal-message" class="text-kdex-primary mb-6">
                <!-- Content injected here by JS -->
            </p>
            <div class="flex justify-end space-x-3">
                <button class="action-button px-4 py-2 bg-gray-300 text-kdex-primary rounded-lg font-medium hover:bg-gray-400" onclick="closeModal('cart')">
                    Continue Shopping
                </button>
                <button class="action-button px-4 py-2 bg-kdex-accent text-kdex-primary rounded-lg font-medium hover:opacity-90" onclick="closeModal('cart')">
                    View Basket
                </button>
            </div>
        </div>
    </div>

    <!-- MODAL 2: BUY NOW / CHECKOUT WINDOW -->
    <div id="buy-modal" class="hidden fixed inset-0 bg-kdex-primary bg-opacity-75 flex items-center justify-center p-4 z-50 transition-opacity duration-300">
        <div class="bg-kdex-card rounded-lg shadow-2xl p-6 w-full max-w-lg transform scale-100 transition-transform duration-300 border-4 border-kdex-accent">
            <h3 id="buy-modal-title" class="text-2xl font-bold text-kdex-accent mb-4 border-b-2 border-kdex-primary/50 pb-2 flex items-center">
                <!-- Icon for Checkout -->
                <svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6 mr-2 text-kdex-accent" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 8c1.657 0 3 .895 3 2s-1.343 2-3 2-3-.895-3-2 1.343-2 3-2zM12 14c-1.657 0-3 .895-3 2v4h6v-4c0-1.105-1.343-2-3-2z" />
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17 13v-3a5 5 0 00-10 0v3" />
                </svg>
                Immediate Acquisition
            </h3>
            <p id="buy-modal-message" class="text-kdex-primary mb-6">
                <!-- Content injected here by JS -->
            </p>
            
            <p class="text-sm text-gray-500 mb-6">
                (This window serves as a prompt for your shipping and payment details.)
            </p>

            <div class="flex justify-end space-x-3">
                <button class="action-button px-4 py-2 bg-gray-300 text-kdex-primary rounded-lg font-medium hover:bg-gray-400" onclick="closeModal('buy')">
                    Cancel Order
                </button>
                <button class="action-button px-4 py-2 bg-green-700/70 text-white rounded-lg font-medium hover:opacity-90" onclick="closeModal('buy')">
                    Finalize Purchase
                </button>
            </div>
        </div>
    </div>

    <script>
        // Function to open a specific modal
        function openModal(type) {
            const modalElement = document.getElementById(type === 'cart' ? 'cart-modal' : 'buy-modal');
            if (modalElement) {
                modalElement.classList.remove('hidden');
            }
        }

        // Function to close a specific modal
        function closeModal(type) {
            const modalElement = document.getElementById(type === 'cart' ? 'cart-modal' : 'buy-modal');
            if (modalElement) {
                modalElement.classList.add('hidden');
            }
        }

        // Main function to handle button clicks and set modal content
        function handleAction(action, button) {
            // Find the closest product item container to get data attributes
            const productItem = button.closest('.product-item');
            const name = productItem.getAttribute('data-name');
            const price = productItem.getAttribute('data-price');
            
            // Get the HTML elements for the modal content
            const modalTitle = document.getElementById(action === 'cart' ? 'cart-modal-title' : 'buy-modal-title');
            const modalMessage = document.getElementById(action === 'cart' ? 'cart-modal-message' : 'buy-modal-message');

            if (action === 'cart') {
                modalMessage.innerHTML = `<span class="font-bold text-lg">${name}</span> has been successfully added to your shopping **basket**. You may continue browsing the emporium or proceed to view your basket.`;
                openModal('cart');
            } else if (action === 'buy') {
                modalMessage.innerHTML = `You are about to acquire <span class="font-bold text-lg">${name}</span> for the price of **₹${parseFloat(price).toFixed(2)}**. Please prepare to complete the transaction.`;
                openModal('buy');
            }
        }
    </script>
</body>
</html>
