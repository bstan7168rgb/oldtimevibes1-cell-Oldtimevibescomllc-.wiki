<!DOCTYPE html>
<html>
  <head>
    <title>Hello, World!</title>
    <link rel="stylesheet" href="styles.css" />
  </head>
  <body>
      <h1 class="title">Hello World!</h1>
      <p id="currentTime"></p>
      <script src="script.js"></script>
  </body>
</html>
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Old-Time Vibes | Music Store, Media & AI</title>
    
    <script src="https://cdn.tailwindcss.com"></script>
    <script async src="https://js.stripe.com/v3/buy-button.js"></script>
    <script src="https://unpkg.com/imagekit-javascript/dist/imagekit.min.js"></script>
    <link q="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/css/all.min.css" rel="stylesheet">
    <script src="https://www.gstatic.com/firebasejs/9.23.0/firebase-app-compat.js"></script>
    <script src="https://www.gstatic.com/firebasejs/9.23.0/firebase-functions-compat.js"></script>
    
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    colors: {
                        'vintage-gold': '#CC8847',
                        'deep-wood': '#5e352d',
                        'forest-green': '#385b3b',
                        'cream-bg': '#f4f0e6',
                        'dark-bg': '#1a1a1a',
                        'dark-card': '#2d2d2d'
                    }
                }
            }
        }

        const firebaseConfig = {
            apiKey: "YOUR_FIREBASE_API_KEY", 
            authDomain: "oldtimevibes-d14bd.firebaseapp.com",
            databaseURL: "https://oldtimevibes-d14bd-default-rtdb.firebaseio.com",
            projectId: "oldtimevibes-d14bd",
            storageBucket: "oldtimevibes-d14bd.firebasestorage.app",
            messagingSenderId: "637974675702",
            appId: "1:637974675702:web:838ba1ccb1cf676486ecd7",
            measurementId: "G-2SB8R4434G"
        };
        firebase.initializeApp(firebaseConfig);
        const functions = firebase.functions();
    </script>
    
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;600;700;900&display=swap');
        
        body { 
            font-family: 'Inter', sans-serif; 
            background-color: #1a1a1a; 
            color: white; 
            background-image: 
                linear-gradient(rgba(26, 26, 26, 0.92), rgba(26, 26, 26, 0.96)),
                url('https://uploads.onecompiler.io/444vq9uft/445yt2ydr/1763540953617.jpg'); 
            background-size: cover;
            background-position: center;
            background-attachment: fixed;
            min-height: 100vh;
        }
        
        .btn-primary { background-color: #CC8847; color: #1a1a1a; transition: all 0.3s ease; }
        .btn-primary:hover { background-color: white; transform: translateY(-2px); }
        
        .nav-link { color: #d1d5db; cursor: pointer; transition: all 0.3s ease; white-space: nowrap; }
        .nav-link:hover { color: #CC8847; }
        .nav-link.active { color: #CC8847; border-bottom: 2px solid #CC8847; }
        
        .page-section { display: none; animation: fadeIn 0.5s ease-in-out; min-height: calc(100vh - 200px); }
        .page-section.active { display: block; }
        
        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(10px); }
            to { opacity: 1; transform: translateY(0); }
        }
        
        .admin-edit-overlay {
            position: absolute; inset: 0; background-color: rgba(0,0,0,0.7);
            display: flex; align-items: center; justify-content: center;
            opacity: 0; transition: opacity 0.2s; cursor: pointer;
        }
        .group:hover .admin-edit-overlay { opacity: 1; }
        
        .header-hidden { transform: translateY(-100%); }
        #main-header { transition: transform 0.3s ease-in-out; }
        
        .chat-bubble { padding: 10px 15px; border-radius: 15px; margin-bottom: 10px; max-width: 80%; font-size: 0.95rem; }
        .chat-user { background-color: #385b3b; color: white; align-self: flex-end; margin-left: auto; border-bottom-right-radius: 2px; }
        .chat-ai { background-color: #2d2d2d; color: #d1d5db; border: 1px solid #CC8847; align-self: flex-start; border-bottom-left-radius: 2px; }
        
        .custom-scrollbar::-webkit-scrollbar { width: 8px; }
        .custom-scrollbar::-webkit-scrollbar-track { background: #2d2d2d; }
        .custom-scrollbar::-webkit-scrollbar-thumb { background-color: #CC8847; border-radius: 4px; }
        
        .parental-control-form {
            background: linear-gradient(135deg, #2d1b10 0%, #4a2c1a 100%);
            border: 1px solid #8b4513;
            box-shadow: 0 0 20px rgba(139, 69, 19, 0.5);
        }
        .control-item {
            background-color: rgba(45, 45, 45, 0.7);
            border: 1px solid #5d4037;
            transition: all 0.3s ease;
        }
        .control-item:hover {
            background-color: rgba(70, 50, 30, 0.8);
            transform: translateY(-3px);
        }
        
        .toggle-switch { position: relative; display: inline-block; width: 50px; height: 24px; }
        .toggle-switch input { opacity: 0; width: 0; height: 0; }
        .slider-switch {
            position: absolute; cursor: pointer; top: 0; left: 0; right: 0; bottom: 0;
            background-color: #ccc; transition: .4s; border-radius: 24px;
        }
        .slider-switch:before {
            position: absolute; content: ""; height: 16px; width: 16px; left: 4px; bottom: 4px;
            background-color: white; transition: .4s; border-radius: 50%;
        }
        input:checked + .slider-switch { background-color: #CC8847; }
        input:checked + .slider-switch:before { transform: translateX(26px); }
    </style>
</head>
<body class="bg-dark-bg min-h-screen flex flex-col">
    
    <header id="main-header" class="bg-deep-wood shadow-2xl sticky top-0 z-50 border-b border-vintage-gold">
        <div class="max-w-7xl mx-auto px-4 py-3 flex flex-col md:flex-row justify-between items-center">
            <div class="flex justify-between w-full md:w-auto items-center mb-2 md:mb-0 gap-4">
                <a href="#" onclick="showPage('home')" class="flex items-center gap-2 group">
                    <img src="https://uploads.onecompiler.io/444vq9uft/445yt2ydr/1763540953617.jpg" alt="OTV Logo" class="h-12 w-12 rounded-full border-2 border-vintage-gold shadow-lg group-hover:scale-105 transition">
                    <span class="font-bold text-xl tracking-wide hidden sm:block text-white">Old-Time Vibes</span>
                </a>
                <button onclick="toggleCart()" class="md:hidden bg-vintage-gold text-dark-bg font-bold py-1 px-3 rounded-full shadow-lg">
                    <i class="fas fa-shopping-cart"></i> <span id="cart-count-mobile" class="ml-1 text-xs">0</span>
                </button>
            </div>
            <nav class="flex flex-wrap justify-center gap-4 text-sm font-medium">
                <a onclick="showPage('home')" class="nav-link active" id="nav-home">Home</a>
                <a onclick="showPage('shop')" class="nav-link" id="nav-shop">Music Store</a>
                <a onclick="showPage('media')" class="nav-link" id="nav-media">Media</a>
                <a onclick="showPage('ai-assistant')" class="nav-link text-vintage-gold" id="nav-ai"><i class="fas fa-robot mr-1"></i> Ask Barnaby</a>
                <a onclick="showPage('contact')" class="nav-link" id="nav-contact">Contact</a>
                <a onclick="showPage('admin')" class="nav-link text-red-400" id="nav-admin">Admin</a>
                <a onclick="showPage('parental-controls')" class="nav-link text-purple-400" id="nav-parental">Parental Controls</a>
            </nav>
            <div class="hidden md:block ml-4">
                <button onclick="toggleCart()" class="bg-vintage-gold hover:bg-white text-dark-bg font-bold py-2 px-4 rounded-full shadow-lg transition transform hover:-translate-y-1">
                    <i class="fas fa-shopping-cart mr-2"></i> Cart
                    <span id="cart-count" class="ml-2 bg-dark-bg text-white text-xs px-2 py-1 rounded-full">0</span>
                </button>
            </div>
        </div>
    </header>

    <main class="flex-grow container mx-auto p-4 sm:p-8 relative">
        
        <!-- Home Page -->
        <section id="home-page" class="page-section active">
            <div class="text-center pt-10 pb-12">
                <img src="https://uploads.onecompiler.io/444vq9uft/445yt2ydr/1763540953617.jpg" alt="Logo" class="h-56 w-56 rounded-full border-4 border-vintage-gold shadow-2xl mx-auto mb-6">
                <h1 class="text-5xl md:text-6xl font-extrabold text-white mb-6">Old-Time Vibes <span class="text-vintage-gold">Supply</span></h1>
                <p class="text-gray-400 mb-10 text-xl max-w-2xl mx-auto">Authentic gear, vintage apparel, and master-crafted instruments.</p>
                <div class="flex justify-center gap-4 flex-wrap">
                    <button onclick="showPage('shop')" class="bg-forest-green hover:bg-vintage-gold text-white font-bold py-3 px-8 rounded-lg shadow-lg transition transform hover:scale-105">Shop Gear</button>
                    <button onclick="showPage('ai-assistant')" class="bg-dark-card border border-vintage-gold text-vintage-gold hover:bg-vintage-gold hover:text-black font-bold py-3 px-8 rounded-lg shadow-lg">Talk to Barnaby</button>
                </div>
            </div>
        </section>

        <!-- Music Store -->
        <section id="shop-page" class="page-section">
            <h2 class="text-4xl font-bold text-vintage-gold mb-8 border-b border-gray-700 pb-4">Music Equipment & Store</h2>
            <div id="store-grid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-6"></div>
        </section>

        <!-- Media Lounge -->
        <section id="media-page" class="page-section">
            <h2 class="text-4xl font-bold text-white mb-8 border-b border-gray-700 pb-4">Media Lounge</h2>
            <div class="grid md:grid-cols-2 gap-8 text-gray-300">
                <div class="bg-dark-card p-6 rounded-lg shadow-xl border-t-4 border-vintage-gold">
                    <h3 class="text-2xl font-bold text-white mb-2"><i class="fas fa-music mr-2 text-vintage-gold"></i>Shop Playlist</h3>
                    <audio id="audio-player" controls class="w-full rounded shadow-lg mb-4 bg-gray-700"></audio>
                    <div class="flex justify-between items-center bg-black/40 p-3 rounded border border-gray-700">
                        <p class="text-sm italic truncate mr-2">Now Playing: <span id="current-track-name" class="text-vintage-gold font-bold">Waiting...</span></p>
                        <button onclick="nextTrack()" class="text-xs bg-gray-700 hover:bg-vintage-gold hover:text-black px-3 py-1 rounded transition">Skip >></button>
                    </div>
                </div>
                <div class="bg-dark-card p-6 rounded-lg shadow-xl border-t-4 border-forest-green">
                    <h3 class="text-2xl font-bold text-white mb-4"><i class="fas fa-video mr-2 text-forest-green"></i>Featured Video</h3>
                    <div class="aspect-w-16 aspect-h-9 bg-black rounded overflow-hidden">
                        <video controls class="w-full rounded shadow-lg" preload="metadata">
                            <source src="https://www.w3schools.com/html/mov_bbb.mp4" type="video/mp4">
                            Your browser does not support video.
                        </video>
                    </div>
                </div>
            </div>
        </section>

        <!-- AI Assistant -->
        <section id="ai-assistant-page" class="page-section">
            <h2 class="text-4xl font-bold text-white mb-8 border-b border-gray-700 pb-4">Barnaby - AI Luthier</h2>
            <div class="grid md:grid-cols-3 gap-8">
                <div class="md:col-span-2 bg-dark-card p-6 rounded-xl border border-vintage-gold shadow-2xl flex flex-col h-[500px]">
                    <div id="chat-history" class="flex-grow bg-black/30 rounded border border-gray-700 p-4 overflow-y-auto flex flex-col gap-2 mb-4 custom-scrollbar">
                        <div class="chat-bubble chat-ai">Hello! I'm Barnaby. Ask me about guitar wiring, wood types, or vintage history.</div>
                    </div>
                    <div class="flex gap-2">
                        <input type="text" id="genkit-input" class="bg-gray-800 border border-gray-600 text-white p-3 rounded flex-grow focus:border-vintage-gold focus:outline-none" placeholder="Type your question...">
                        <button onclick="callGenkitLuthier()" class="btn-primary px-4 rounded font-bold"><i class="fas fa-paper-plane"></i></button>
                    </div>
                </div>
                <div class="md:col-span-1 bg-dark-card p-6 rounded-xl border border-forest-green shadow-2xl h-fit">
                    <h3 class="text-2xl font-bold text-forest-green mb-4">Capabilities</h3>
                    <ul class="list-disc list-inside text-gray-400 space-y-2 mb-4">
                        <li>Identify wood types.</li>
                        <li>Suggest wiring modifications.</li>
                        <li>Explain vintage history.</li>
                    </ul>
                </div>
            </div>
        </section>

        <!-- Contact -->
        <section id="contact-page" class="page-section">
            <h2 class="text-4xl font-bold text-white mb-8 border-b border-gray-700 pb-4">Contact</h2>
            <div class="bg-dark-card p-8 rounded-xl shadow-lg max-w-2xl mx-auto text-center border border-gray-700">
                <p class="text-2xl mb-6 text-white"><i class="fas fa-envelope text-vintage-gold mr-2"></i> oldtimevibes1@gmail.com</p>
                <p class="text-2xl mb-8 text-white"><i class="fas fa-phone text-vintage-gold mr-2"></i> (580) 485-9474</p>
                <div class="border-t border-gray-600 pt-6">
                    <p class="text-vintage-gold font-bold text-lg">Old-Time Vibes LLC</p>
                    <p class="text-gray-400 italic">McCord, Oklahoma</p>
                </div>
            </div>
        </section>

        <!-- Parental Controls -->
        <section id="parental-controls-page" class="page-section">
            <div class="max-w-4xl mx-auto parental-control-form p-8 rounded-xl shadow-2xl mt-8">
                <h2 class="text-4xl font-bold text-white mb-8 text-center border-b border-gray-600 pb-4">Parental Controls</h2>
                
                <div class="grid grid-cols-1 md:grid-cols-2 gap-8">
                    <div class="control-item p-6 rounded-xl">
                        <h3 class="text-2xl font-bold text-vintage-gold mb-4 flex items-center">
                            <i class="fas fa-user-shield mr-2"></i> Content Filtering
                        </h3>
                        <div class="space-y-4">
                            <div class="flex justify-between items-center">
                                <span>Music Library Access</span>
                                <label class="toggle-switch">
                                    <input type="checkbox" id="music-access" checked>
                                    <span class="slider-switch"></span>
                                </label>
                            </div>
                            <div class="flex justify-between items-center">
                                <span>Video Content</span>
                                <label class="toggle-switch">
                                    <input type="checkbox" id="video-content">
                                    <span class="slider-switch"></span>
                                </label>
                            </div>
                        </div>
                    </div>
                    
                    <div class="control-item p-6 rounded-xl">
                        <h3 class="text-2xl font-bold text-forest-green mb-4 flex items-center">
                            <i class="fas fa-clock mr-2"></i> Time Restrictions
                        </h3>
                        <div class="space-y-4">
                            <div>
                                <label class="block text-gray-400 mb-2">Maximum Daily Usage (hours)</label>
                                <input type="range" id="usage-range" min="0" max="24" value="12" class="w-full h-2 bg-gray-700 rounded-lg appearance-none cursor-pointer">
                                <div class="flex justify-between text-sm text-gray-400 mt-1">
                                    <span>0</span>
                                    <span id="usage-value">12</span>
                                    <span>24</span>
                                </div>
                            </div>
                            
                            <div>
                                <label class="block text-gray-400 mb-2">Allowed Hours</label>
                                <div class="grid grid-cols-4 gap-2" id="day-buttons">
                                    <button type="button" class="day-btn bg-gray-800 text-white py-2 rounded transition">Mon</button>
                                    <button type="button" class="day-btn bg-gray-800 text-white py-2 rounded transition">Tue</button>
                                    <button type="button" class="day-btn bg-gray-800 text-white py-2 rounded transition">Wed</button>
                                    <button type="button" class="day-btn bg-gray-800 text-white py-2 rounded transition">Thu</button>
                                    <button type="button" class="day-btn bg-gray-800 text-white py-2 rounded transition">Fri</button>
                                    <button type="button" class="day-btn bg-gray-800 text-white py-2 rounded transition">Sat</button>
                                    <button type="button" class="day-btn bg-gray-800 text-white py-2 rounded transition">Sun</button>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>
                
                <div class="mt-8 control-item p-6 rounded-xl">
                    <h3 class="text-2xl font-bold text-purple-400 mb-4 flex items-center">
                        <i class="fas fa-lock mr-2"></i> Password Protection
                    </h3>
                    <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
                        <div>
                            <label class="block text-gray-400 mb-2">New Password</label>
                            <input type="password" id="parent-pass" class="w-full p-3 rounded bg-gray-900 border border-gray-600 text-white" placeholder="Create password">
                        </div>
                        <div>
                            <label class="block text-gray-400 mb-2">Confirm Password</label>
                            <input type="password" id="parent-pass-confirm" class="w-full p-3 rounded bg-gray-900 border border-gray-600 text-white" placeholder="Confirm password">
                        </div>
                    </div>
                    
                    <div class="mt-6 flex flex-col sm:flex-row justify-between items-center gap-4">
                        <p id="parental-status" class="text-sm font-medium"></p>
                        <button onclick="saveParentalSettings()" class="bg-vintage-gold hover:bg-white text-dark-bg font-bold py-3 px-8 rounded-lg shadow-lg transition">
                            Save Settings
                        </button>
                    </div>
                </div>
            </div>
        </section>
    </main>

    <!-- Cart Modal -->
    <div id="cart-modal" class="fixed inset-0 z-50 hidden items-center justify-center p-4 bg-black/80 backdrop-blur-sm">
        <div class="bg-white rounded-xl w-full max-w-md p-6 shadow-2xl relative text-left border border-gray-200">
            <div class="flex justify-between items-center border-b pb-4 mb-4">
                <h2 class="text-2xl font-bold text-dark-bg">Your Cart</h2>
                <button onclick="toggleCart()" class="text-gray-500 hover:text-red-500 font-bold text-2xl transition">&times;</button>
            </div>
            <div id="cart-items-container" class="space-y-4 max-h-64 overflow-y-auto mb-4 text-black custom-scrollbar"></div>
            <div class="border-t pt-4 bg-gray-50 -mx-6 px-6 -mb-6 pb-6 rounded-b-xl">
                <div class="flex justify-between text-xl font-bold text-dark-bg mb-4">
                    <span>Total:</span> <span id="cart-total">$0.00</span>
                </div>
                <button onclick="window.location.href='https://buy.stripe.com/28E14oaGv8Sn2ow8M29Ve0o'" class="bg-vintage-gold hover:bg-gray-800 hover:text-white w-full font-bold py-3 rounded-lg text-dark-bg shadow-md transition">
                    Checkout with Stripe
                </button>
            </div>
        </div>
    </div>

    <footer class="bg-black text-center p-6 text-sm text-gray-500 border-t border-gray-800">
        &copy; 2026 Old-Time Vibes LLC. All rights reserved.
    </footer>

    <script>
        const stripePublicKey = "pk_live_51SX2E1IBMzln5OyFhNDFITa7IzBbg2KTXfGv8GQsaxXIQ7gXjKX4b7I2AdESOh0E6rk4btLdpGhYPNSo60A1LZdN00WvjfTKoM";
        let cart = [];
        let isAdmin = false;
        let products = [
            { id: 1, name: "Ernie Ball Slinky Strings", price: 7.99, category: "music", image: "https://uploads.onecompiler.io/444vq9uft/445yt2ydr/1763835000076.jpg" },
            { id: 2, name: "Snark Clip-on Tuner", price: 19.99, category: "music", image: "https://uploads.onecompiler.io/444vq9uft/445yt2ydr/1763833120649.jpg" },
            { id: 3, name: "Boss SD-1 Overdrive", price: 64.99, category: "music", image: "https://uploads.onecompiler.io/444vq9uft/445yt2ydr/1763831585495.jpg" },
            { id: 4, name: "Vintage Acoustic 1970", price: 450.00, category: "music", stripeBuyId: "buy_btn_1SZZVkIBMzln5OyFQRCqV3vc", image: "https://uploads.onecompiler.io/444vq9uft/445yt2ydr/1763833868666.jpg" }
        ];

        function showPage(pageId) {
            document.querySelectorAll('.page-section').forEach(p => p.classList.remove('active'));
            document.querySelectorAll('.nav-link').forEach(l => l.classList.remove('active'));
            
            let targetId = pageId + '-page';
            const target = document.getElementById(targetId);
            if(target) target.classList.add('active');
            
            const activeLink = document.getElementById('nav-' + pageId) || document.querySelector(`.nav-link[onclick*="${pageId}"]`);
            if(activeLink) activeLink.classList.add('active');
            if(pageId === 'shop') renderInventory();
            document.getElementById('cart-modal').style.display = 'none';
        }

        function renderInventory() {
            const storeGrid = document.getElementById('store-grid');
            if(storeGrid) {
                storeGrid.innerHTML = products.map(item => `
                    <div class="bg-dark-card rounded-lg p-4 shadow-lg relative group border border-transparent hover:border-vintage-gold transition h-full flex flex-col">
                        <div class="h-48 w-full bg-gray-800 rounded mb-4 overflow-hidden relative">
                            <img src="${item.image}" class="w-full h-full object-cover group-hover:scale-110 transition duration-500">
                        </div>
                        <h3 class="text-white font-bold text-lg leading-tight flex-grow">${item.name}</h3>
                        <p class="text-vintage-gold font-bold text-xl mt-2">$${item.price.toFixed(2)}</p>
                        <button onclick="addToCart('${item.name}', ${item.price})" class="mt-4 w-full bg-gray-700 text-white font-bold py-2 rounded hover:bg-vintage-gold hover:text-dark-bg transition">Add to Cart</button>
                    </div>
                `).join('');
            }
        }

        function addToCart(name, price) {
            cart.push({name, price});
            updateCart();
            document.getElementById('cart-modal').style.display = 'flex';
        }

        function updateCart() {
            document.getElementById('cart-count').innerText = cart.length;
            document.getElementById('cart-count-mobile').innerText = cart.length;
            const container = document.getElementById('cart-items-container');
            if(cart.length === 0) {
                container.innerHTML = '<p class="text-gray-500 italic text-center py-4">Your cart is empty.</p>';
                document.getElementById('cart-total').innerText = '$0.00';
            } else {
                let total = 0;
                container.innerHTML = cart.map(i => {
                    total += i.price;
                    return `<div class="flex justify-between border-b border-gray-200 py-2"><span class="medium">${i.name}</span><span>$${i.price.toFixed(2)}</span></div>`;
                }).join('');
                document.getElementById('cart-total').innerText = '$' + total.toFixed(2);
            }
        }

        function toggleCart() {
            const m = document.getElementById('cart-modal');
            m.style.display = (m.style.display === 'flex') ? 'none' : 'flex';
        }

        function checkAdmin() {
            if(document.getElementById('admin-pass').value === 'The1One.Sb') {
                isAdmin = true;
                document.getElementById('admin-login').classList.add('hidden');
                document.getElementById('admin-panel-content').classList.remove('hidden');
            } else {
                document.getElementById('login-error').classList.remove('hidden');
            }
        }

        let audioPlaylist = [
            { name: "Vintage Blues - Track 1", url: "https://www.soundhelix.com/examples/mp3/SoundHelix-Song-1.mp3" }
        ];
        const player = document.getElementById('audio-player');
        if(player && audioPlaylist.length > 0) {
            player.src = audioPlaylist[0].url;
            document.getElementById('current-track-name').innerText = audioPlaylist[0].name;
        }

        async function callGenkitLuthier() {
            const input = document.getElementById('genkit-input');
            const history = document.getElementById('chat-history');
            const question = input.value.trim();
            if(!question) return;
            history.innerHTML += `<div class="chat-bubble chat-user">${question}</div>`;
            input.value = '';
            
            try {
                const luthierFlow = firebase.functions().httpsCallable('luthierFlow');
                const result = await luthierFlow({ prompt: question });
                const aiResponse = result.data.text || "I'm tuning up right now, ask again later.";
                history.innerHTML += `<div class="chat-bubble chat-ai">${aiResponse}</div>`;
            } catch (error) {
                history.innerHTML += `<div class="chat-bubble chat-ai" style="color:#f87171;">Backend Note: Ensure Firebase Functions are deployed for full AI responses.</div>`;
            }
            history.scrollTop = history.scrollHeight;
        }

        // Parental Controls Interactive Listeners
        document.getElementById('usage-range').addEventListener('input', (e) => {
            document.getElementById('usage-value').innerText = e.target.value;
        });

        document.querySelectorAll('.day-btn').forEach(btn => {
            btn.addEventListener('click', () => {
                btn.classList.toggle('bg-vintage-gold');
                btn.classList.toggle('text-dark-bg');
                btn.classList.toggle('bg-gray-800');
                btn.classList.toggle('text-white');
                btn.classList.toggle('font-bold');
            });
        });

        function saveParentalSettings() {
            const p1 = document.getElementById('parent-pass').value;
            const p2 = document.getElementById('parent-pass-confirm').value;
            const status = document.getElementById('parental-status');

            if(p1 && p1 !== p2) {
                status.className = "text-sm font-medium text-red-400";
                status.innerText = "Passwords do not match!";
                return;
            }

            status.className = "text-sm font-medium text-green-400";
            status.innerText = "Settings saved successfully!";
            localStorage.setItem('parental_controls_saved', 'true');
        }

        document.addEventListener('DOMContentLoaded', () => {
            showPage('home');
            let lastScroll = 0;
            window.addEventListener('scroll', () => {
                const current = window.scrollY;
                const header = document.getElementById('main-header');
                if(current > lastScroll && current > 50) header.classList.add('header-hidden');
                else header.classList.remove('header-hidden');
                lastScroll = current;
            });
        });
    </script>
</body>
</html>
