<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>Mon Ami-verssaire Parfait 🎉</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Google Fonts: Inter -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800;900&display=swap" rel="stylesheet">

    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Inter', 'sans-serif'],
                    },
                    colors: {
                        brand: {
                            50: '#fdf4ff',
                            100: '#fae8ff',
                            500: '#a855f7',
                            600: '#9333ea',
                            700: '#7e22ce',
                            900: '#3b0764',
                        }
                    },
                    animation: {
                        'float': 'float 3s ease-in-out infinite',
                        'pop': 'pop 0.45s cubic-bezier(0.175, 0.885, 0.32, 1.275) forwards',
                        'pulse-slow': 'pulse 3s cubic-bezier(0.4, 0, 0.6, 1) infinite',
                    },
                    keyframes: {
                        float: {
                            '0%, 100%': { transform: 'translateY(0)' },
                            '50%': { transform: 'translateY(-8px)' },
                        },
                        pop: {
                            '0%': { opacity: '0', transform: 'scale(0.85) translateY(12px)' },
                            '100%': { opacity: '1', transform: 'scale(1) translateY(0)' },
                        }
                    }
                }
            }
        }
    </script>

    <style>
        /* Custom styles for tactile feel & card flip animation */
        body {
            background: radial-gradient(circle at top right, #4c1d95 0%, #1e1b4b 45%, #0f172a 100%);
            min-height: 100vh;
            -webkit-tap-highlight-color: transparent;
        }

        .perspective-1000 {
            perspective: 1000px;
        }

        .card-inner {
            position: relative;
            width: 100%;
            height: 100%;
            transition: transform 0.75s cubic-bezier(0.4, 0.2, 0.2, 1);
            transform-style: preserve-3d;
        }

        .card-inner.is-flipped {
            transform: rotateY(180deg);
        }

        .card-face {
            position: absolute;
            width: 100%;
            height: 100%;
            -webkit-backface-visibility: hidden;
            backface-visibility: hidden;
        }

        .card-face-back {
            transform: rotateY(180deg);
        }

        /* Subtle glassmorphism */
        .glass {
            background: rgba(255, 255, 255, 0.94);
            backdrop-filter: blur(12px);
            -webkit-backdrop-filter: blur(12px);
        }

        /* Hide scrollbars cleanly */
        .no-scrollbar::-webkit-scrollbar {
            display: none;
        }
        .no-scrollbar {
            -ms-overflow-style: none;
            scrollbar-width: none;
        }

        /* Confetti Canvas */
        #confetti-canvas {
            position: fixed;
            inset: 0;
            width: 100%;
            height: 100%;
            pointer-events: none;
            z-index: 50;
        }
    </style>
</head>
<body class="text-slate-900 antialiased flex flex-col items-center justify-start sm:justify-center p-3 sm:p-6">

    <!-- Canvas Confettis -->
    <canvas id="confetti-canvas"></canvas>

    <!-- Conteneur Principal Mobile-First -->
    <main class="w-full max-w-md mx-auto flex flex-col gap-4 z-10 pb-8">

        <!-- En-tête de l'application -->
        <header class="text-center pt-2 pb-1 text-white">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-white/15 backdrop-blur-md border border-white/20 text-xs font-semibold tracking-wide text-amber-300 mb-3 shadow-sm">
                <span>🤫 Tirage 100% Anonyme</span>
                <span>•</span>
                <span>Secret Frienday</span>
            </div>
            <h1 id="header-title" class="text-2xl sm:text-3xl font-black tracking-tight text-transparent bg-clip-text bg-gradient-to-r from-amber-200 via-yellow-100 to-pink-200 drop-shadow-sm">
                Mon Ami-verssaire Parfait
            </h1>
            <p class="text-xs sm:text-sm text-indigo-200/90 mt-1">
                Qui va gâter qui ? Tirez au sort en toute discrétion 🎁
            </p>
        </header>

        <!-- ========================================================== -->
        <!-- VUE 1 : CRÉATION & CONFIGURATION (Organisateur)            -->
        <!-- ========================================================== -->
        <section id="view-setup" class="glass rounded-3xl p-5 sm:p-6 shadow-2xl border border-white/40 animate-pop">
            <div class="flex items-center justify-between mb-4">
                <h2 class="text-lg font-extrabold text-slate-900 flex items-center gap-2">
                    <span>🎉</span> Organiser le tirage
                </h2>
                <button type="button" id="btn-load-demo" class="text-xs font-semibold text-purple-600 hover:text-purple-800 bg-purple-50 hover:bg-purple-100 px-2.5 py-1.5 rounded-xl transition">
                    Charger un exemple
                </button>
            </div>

            <!-- Paramètres de l'événement -->
            <div class="space-y-3 mb-5">
                <div>
                    <label for="event-title" class="block text-xs font-bold text-slate-600 uppercase tracking-wider mb-1">
                        Nom de l'événement
                    </label>
                    <input type="text" id="event-title" value="Mon Anniversaire Parfait" placeholder="Ex: Les 25 ans de la team"
                        class="w-full px-3.5 py-2.5 rounded-2xl bg-slate-50 border border-slate-200 text-sm font-medium focus:outline-none focus:ring-2 focus:ring-purple-500 focus:border-transparent transition">
                </div>

                <div class="grid grid-cols-2 gap-3">
                    <div>
                        <label for="event-budget" class="block text-xs font-bold text-slate-600 uppercase tracking-wider mb-1">
                            Budget max (opt.)
                        </label>
                        <input type="text" id="event-budget" placeholder="Ex: 20 €"
                            class="w-full px-3.5 py-2.5 rounded-2xl bg-slate-50 border border-slate-200 text-sm font-medium focus:outline-none focus:ring-2 focus:ring-purple-500 transition">
                    </div>
                    <div>
                        <label for="event-date" class="block text-xs font-bold text-slate-600 uppercase tracking-wider mb-1">
                            Date / Note (opt.)
                        </label>
                        <input type="text" id="event-date" placeholder="Ex: Samedi 14 juin"
                            class="w-full px-3.5 py-2.5 rounded-2xl bg-slate-50 border border-slate-200 text-sm font-medium focus:outline-none focus:ring-2 focus:ring-purple-500 transition">
                    </div>
                </div>
            </div>

            <!-- Ajout de participants -->
            <div class="mb-4">
                <div class="flex items-center justify-between mb-1.5">
                    <label for="participant-input" class="text-xs font-bold text-slate-600 uppercase tracking-wider">
                        Participants (<span id="participant-count">0</span>)
                <form id="add-participant-form" class="space-y-2">
                    <div class="flex gap-2">
                        <input type="text" id="participant-input" placeholder="Prénom d'un ami..." autocomplete="off"
                            class="flex-1 px-3.5 py-2.5 rounded-2xl bg-slate-50 border border-slate-200 text-sm font-medium focus:outline-none focus:ring-2 focus:ring-purple-500 transition">
                        <button type="submit" class="px-4 py-2.5 rounded-2xl bg-slate-900 hover:bg-slate-800 active:scale-95 text-white text-sm font-bold transition shadow-md shrink-0">
                            Ajouter
                        </button>
                    </div>
                    <input type="text" id="participant-hint-input" placeholder="💡 Indice / idée cadeau (opt. ex: J'adore le café, Taille M...)" autocomplete="off"
                        class="w-full px-3.5 py-2 rounded-2xl bg-slate-50 border border-slate-200 text-xs font-medium text-slate-700 placeholder:text-slate-400 focus:outline-none focus:ring-2 focus:ring-purple-500 transition">
                </form>

                <!-- Liste des participants -->
                <div id="participants-list" class="mt-3 flex flex-col gap-2 max-h-60 overflow-y-auto no-scrollbar">
                    <!-- Généré dynamiquement -->
                </div>
                <p id="empty-participants-hint" class="text-xs text-slate-400 italic mt-2 text-center py-3 bg-slate-50/80 rounded-2xl border border-dashed border-slate-200">
                    Ajoute au moins 3 prénoms pour lancer la pioche 🎈
                </p>
            </div>

            <!-- Exclusions (Optionnel) -->
            <details id="exclusions-details" class="mb-5 group bg-slate-50 rounded-2xl border border-slate-200/80 overflow-hidden">
                <summary class="px-3.5 py-2.5 text-xs font-bold text-slate-600 cursor-pointer flex items-center justify-between select-none list-none">
                    <span class="flex items-center gap-1.5">🚫 Ajouter une exclusion <span class="font-normal text-slate-400">(optionnel)</span></span>
                    <span class="transition-transform group-open:rotate-180 text-slate-400">▼</span>
                </summary>
                <div class="px-3.5 pb-3.5 pt-1 border-t border-slate-200/60 space-y-2.5">
                    <p class="text-[11px] text-slate-500">Utile pour éviter qu'un couple ne se tire au sort mutuellement.</p>
                    <div class="flex items-center gap-1.5">
                        <select id="excl-from" class="flex-1 px-2.5 py-2 rounded-xl bg-white border border-slate-200 text-xs font-medium focus:outline-none focus:ring-2 focus:ring-purple-500"></select>
                        <span class="text-xs font-bold text-slate-400">→✗</span>
                        <select id="excl-to" class="flex-1 px-2.5 py-2 rounded-xl bg-white border border-slate-200 text-xs font-medium focus:outline-none focus:ring-2 focus:ring-purple-500"></select>
                        <button type="button" id="btn-add-exclusion" class="px-3 py-2 rounded-xl bg-purple-100 text-purple-700 hover:bg-purple-200 text-xs font-bold transition">
                            OK
                        </button>
                    </div>
                    <div id="exclusions-list" class="flex flex-wrap gap-1.5"></div>
                </div>
            </details>

            <!-- Bouton Principal CTA -->
            <button type="button" id="btn-start-draw"
                class="w-full py-3.5 px-5 rounded-2xl bg-gradient-to-r from-purple-600 via-fuchsia-600 to-amber-500 hover:opacity-95 active:scale-[0.98] text-white font-extrabold text-base shadow-lg shadow-purple-500/30 transition flex items-center justify-center gap-2 disabled:opacity-50 disabled:cursor-not-allowed">
                <span>✨ Lancer le tirage au sort</span>
            </button>
        </section>

        <!-- ========================================================== -->
        <!-- VUE 2 : PARTAGE & PIOCHE (Après le tirage)                 -->
        <!-- ========================================================== -->
        <section id="view-dashboard" class="hidden glass rounded-3xl p-5 sm:p-6 shadow-2xl border border-white/40 animate-pop">
            <!-- Résumé de l'événement -->
            <div class="text-center mb-4">
                <div class="inline-flex items-center gap-1.5 px-3 py-1 rounded-full bg-emerald-100 text-emerald-700 text-xs font-bold mb-2">
                    <span>✅ Tirage effectué avec succès</span>
                </div>
                <h2 id="dash-event-title" class="text-xl font-black text-slate-900">Mon Anniversaire Parfait</h2>
                <div id="dash-meta" class="flex items-center justify-center gap-2 text-xs text-slate-500 font-medium mt-1">
                    <!-- Budget & date injectés ici -->
                </div>
            </div>

            <!-- Onglets de mode -->
            <div class="grid grid-cols-2 p-1 bg-slate-100 rounded-2xl mb-4">
                <button type="button" id="tab-links" class="py-2 px-3 rounded-xl text-xs font-bold transition shadow-sm bg-white text-purple-700">
                    🔗 Liens secrets
                </button>
                <button type="button" id="tab-passplay" class="py-2 px-3 rounded-xl text-xs font-bold transition text-slate-500 hover:text-slate-700">
                    📱 Sur place
                </button>
            </div>

            <!-- Onglet A : Liens secrets (À distance) -->
            <div id="panel-links" class="space-y-3">
                <div class="p-3 rounded-2xl bg-amber-50 border border-amber-200/70 text-xs text-amber-800 leading-relaxed">
                    <strong>100% confidentiel :</strong> Chaque lien contient le résultat encodé uniquement pour cette personne. Envoie-lui en privé sur WhatsApp ou SMS !
                </div>

                <div id="secret-links-list" class="space-y-2.5 max-h-80 overflow-y-auto no-scrollbar pr-0.5">
                    <!-- Généré dynamiquement -->
                </div>
            </div>

            <!-- Onglet B : Mode Pass-le-téléphone (Sur place) -->
            <div id="panel-passplay" class="hidden space-y-3">
                <div class="p-3 rounded-2xl bg-purple-50 border border-purple-200/70 text-xs text-purple-800 leading-relaxed">
                    <strong>Mode soirée :</strong> Passe le téléphone à chacun. Il clique sur son prénom, découvre son résultat, puis referme !
                </div>

                <div id="passplay-grid" class="grid grid-cols-2 gap-2.5 max-h-80 overflow-y-auto no-scrollbar">
                    <!-- Généré dynamiquement -->
                </div>
            </div>

            <!-- Pied de page / Réinitialiser -->
            <div class="mt-5 pt-4 border-t border-slate-200/80 flex items-center justify-between gap-2">
                <button type="button" id="btn-reset-draw" class="w-full py-2.5 rounded-2xl bg-slate-100 hover:bg-rose-50 hover:text-rose-600 text-slate-600 text-xs font-bold transition">
                    🔄 Recommencer un nouveau tirage
                </button>
            </div>
        </section>

        <!-- ========================================================== -->
        <!-- VUE 3 : EXPÉRIENCE DE RÉVÉLATION (Pioche Anonyme)          -->
        <!-- ========================================================== -->
        <section id="view-reveal" class="hidden glass rounded-3xl p-5 sm:p-6 shadow-2xl border border-white/40 animate-pop text-center">

            <!-- Étape 1 : Confirmation d'identité -->
            <div id="reveal-step-confirm" class="py-4 space-y-5">
                <div class="w-20 h-20 mx-auto rounded-full bg-gradient-to-br from-purple-100 to-amber-100 flex items-center justify-center text-4xl shadow-inner animate-float">
                    👀
                </div>
                <div class="space-y-1.5">
                    <p id="reveal-event-badge" class="text-xs font-bold uppercase tracking-wider text-purple-600"></p>
                    <h2 class="text-2xl font-black text-slate-900">
                        Tu es bien <span id="reveal-giver-name" class="text-transparent bg-clip-text bg-gradient-to-r from-purple-600 to-pink-600"></span> ?
                    </h2>
                    <p class="text-sm text-slate-500 max-w-xs mx-auto leading-relaxed">
                        Assure-toi que personne ne regarde ton écran avant d'ouvrir ton enveloppe secrète !
                    </p>
                </div>

                <div class="space-y-2.5 pt-2">
                    <button type="button" id="btn-go-envelope" class="w-full py-3.5 rounded-2xl bg-gradient-to-r from-purple-600 via-fuchsia-600 to-amber-500 text-white font-extrabold text-base shadow-lg shadow-purple-500/30 active:scale-[0.98] transition">
                        🤫 Oui, c'est moi !
                    </button>
                    <button type="button" id="btn-cancel-reveal" class="w-full py-2.5 rounded-2xl text-slate-500 hover:text-slate-700 hover:bg-slate-100 text-xs font-bold transition">
                        Ce n'est pas moi, retour
                    </button>
                </div>
            </div>

            <!-- Étape 2 & 3 : Carte Mystère Flip (Enveloppe -> Révélation) -->
            <div id="reveal-step-card" class="hidden py-2 space-y-5">
                <div>
                    <p class="text-xs font-bold uppercase tracking-wider text-purple-600 mb-0.5">
                        Ton tirage secret
                    </p>
                    <p id="reveal-card-subtitle" class="text-sm text-slate-500 font-medium">
                        Touche l'enveloppe pour découvrir qui tu vas gâter
                    </p>
                </div>

                <!-- Conteneur Flip 3D -->
                <div class="perspective-1000 w-full h-64 mx-auto cursor-pointer" id="mystery-card-wrapper">
                    <div id="mystery-card-inner" class="card-inner">
                        <!-- Face avant (Enveloppe fermée) -->
                        <div class="card-face rounded-3xl bg-gradient-to-br from-indigo-900 via-purple-800 to-fuchsia-800 text-white shadow-xl border-2 border-amber-300/60 flex flex-col items-center justify-center p-6 select-none">
                            <div class="text-6xl mb-3 animate-pulse-slow drop-shadow-md">✉️</div>
                            <span class="px-4 py-1.5 rounded-full bg-white/15 backdrop-blur-sm border border-white/25 text-sm font-bold text-amber-200">
                                Piocher mon nom ✨
                            </span>
                            <span class="text-[11px] text-indigo-200 mt-3">Appuie ici pour révéler</span>
                        </div>

                        <!-- Face arrière (Nom révélé) -->
                        <div class="card-face card-face-back rounded-3xl bg-gradient-to-br from-amber-50 via-white to-pink-50 text-slate-900 shadow-xl border-2 border-amber-400 flex flex-col items-center justify-center p-6">
                            <span class="text-4xl mb-2">🎁</span>
                            <p class="text-xs font-bold uppercase tracking-widest text-slate-500 mb-1">
                                Tu dois faire un cadeau à
                            </p>
                            <div id="reveal-receiver-name" class="text-3xl sm:text-4xl font-black text-transparent bg-clip-text bg-gradient-to-r from-purple-700 via-fuchsia-600 to-amber-600 py-1 break-words max-w-full">
                                ...
                            </div>
                            <div id="reveal-receiver-hint" class="hidden mt-2 w-full px-3 py-2 rounded-2xl bg-purple-50 border border-purple-200/80 text-purple-900 text-xs font-medium leading-snug">
                                <!-- Indice / idée cadeau de la personne piochée -->
                            </div>
                            <div id="reveal-reminder-box" class="mt-2.5 px-3 py-1.5 rounded-xl bg-amber-100/80 text-amber-900 text-xs font-semibold flex items-center gap-1.5">
                                <!-- Budget / Date -->
                            </div>
                        </div>
                    </div>
                </div>

                <!-- Actions après révélation -->
                <div class="space-y-2">
                    <button type="button" id="btn-open-envelope" class="w-full py-3.5 rounded-2xl bg-slate-900 hover:bg-slate-800 text-white font-extrabold text-sm shadow-md active:scale-[0.98] transition">
                        🎁 Ouvrir mon enveloppe
                    </button>
                    <button type="button" id="btn-hide-reveal" class="hidden w-full py-3.5 rounded-2xl bg-slate-900 hover:bg-slate-800 text-white font-extrabold text-sm shadow-md active:scale-[0.98] transition">
                        🔒 Cacher & Refermer
                    </button>
                    <p id="reveal-footer-note" class="text-[11px] text-slate-400">
                        Chut ! Garde ce nom secret jusqu'à l'anniversaire 🤫
                    </p>
                </div>
            </div>
        </section>

        <!-- Toast de notification (Sans alert()) -->
        <div id="toast" class="fixed bottom-5 left-1/2 -translate-x-1/2 z-50 px-4 py-2.5 rounded-2xl bg-slate-900/95 text-white text-xs font-bold shadow-xl flex items-center gap-2 opacity-0 pointer-events-none transition-all duration-300 translate-y-2">
            <span id="toast-message">Copié !</span>
        </div>

        <!-- Modale de confirmation personnalisée (Sans confirm()) -->
        <div id="confirm-modal" class="hidden fixed inset-0 z-50 bg-slate-950/60 backdrop-blur-sm flex items-center justify-center p-4">
            <div class="w-full max-w-xs bg-white rounded-3xl p-5 shadow-2xl text-center animate-pop">
                <div class="text-3xl mb-2">⚠️</div>
                <h3 id="confirm-modal-title" class="text-base font-extrabold text-slate-900 mb-1">Recommencer ?</h3>
                <p id="confirm-modal-desc" class="text-xs text-slate-500 mb-5 leading-relaxed">
                    Le tirage actuel sera effacé et tu devras relancer une nouvelle pioche.
                </p>
                <div class="grid grid-cols-2 gap-2.5">
                    <button type="button" id="btn-confirm-cancel" class="py-2.5 rounded-xl bg-slate-100 hover:bg-slate-200 text-slate-700 text-xs font-bold transition">
                        Annuler
                    </button>
                    <button type="button" id="btn-confirm-ok" class="py-2.5 rounded-xl bg-rose-600 hover:bg-rose-700 text-white text-xs font-bold transition shadow-md">
                        Oui, effacer
                    </button>
                </div>
            </div>
        </div>

    </main>

    <!-- Footer discret -->
    <footer class="text-center text-[11px] text-indigo-300/60 pb-4 z-10">
        Fait avec ❤️ pour des anniversaires inoubliables • Aucune donnée n'est envoyée sur un serveur
    </footer>

    <script>
        /* ==========================================================
         * ÉTAT DE L'APPLICATION
         * ========================================================== */
        const state = {
            eventTitle: "Mon Anniversaire Parfait",
            eventBudget: "",
            eventDate: "",
            participants: [],
            hints: {}, // { 'Alice': 'J\'adore le café' }
            exclusions: [], // [{ from: 'Alice', to: 'Bob' }]
            assignments: {}, // { 'Alice': 'Charlie', ... }
            revealedSet: new Set(), // Pour le mode Pass-le-téléphone
            activeReveal: null, // { t, b, d, g, r, h, isFromHash }
            currentConfirmCallback: null
        };

        /* ==========================================================
         * UTILITAIRES : Encodage Base64 UTF-8 (pour URL secrète)
         * ========================================================== */
        function encodeSecretPayload(obj) {
            const jsonStr = JSON.stringify(obj);
            const utf8Bytes = new TextEncoder().encode(jsonStr);
            let binaryStr = "";
            utf8Bytes.forEach(b => binaryStr += String.fromCharCode(b));
            return btoa(binaryStr).replace(/\+/g, '-').replace(/\//g, '_').replace(/=+$/, '');
        }

        function decodeSecretPayload(encoded) {
            try {
                let base64 = encoded.replace(/-/g, '+').replace(/_/g, '/');
                while (base64.length % 4) base64 += '=';
                const binaryStr = atob(base64);
                const bytes = new Uint8Array(binaryStr.length);
                for (let i = 0; i < binaryStr.length; i++) {
                    bytes[i] = binaryStr.charCodeAt(i);
                }
                const jsonStr = new TextDecoder().decode(bytes);
                return JSON.parse(jsonStr);
            } catch (err) {
                console.error("Erreur de décodage du lien secret:", err);
                return null;
            }
        }

        /* ==========================================================
         * TOAST & MODALE (Remplace alert / confirm)
         * ========================================================== */
        let toastTimer = null;
        function showToast(message) {
            const toast = document.getElementById('toast');
            const msgEl = document.getElementById('toast-message');
            msgEl.textContent = message;
            toast.classList.remove('opacity-0', 'translate-y-2', 'pointer-events-none');
            toast.classList.add('opacity-100', 'translate-y-0');

            clearTimeout(toastTimer);
            toastTimer = setTimeout(() => {
                toast.classList.add('opacity-0', 'translate-y-2', 'pointer-events-none');
                toast.classList.remove('opacity-100', 'translate-y-0');
            }, 2600);
        }

        function showConfirm(title, desc, onConfirm) {
            document.getElementById('confirm-modal-title').textContent = title;
            document.getElementById('confirm-modal-desc').textContent = desc;
            state.currentConfirmCallback = onConfirm;
            document.getElementById('confirm-modal').classList.remove('hidden');
        }

        function closeConfirm() {
            document.getElementById('confirm-modal').classList.add('hidden');
            state.currentConfirmCallback = null;
        }

        /* ==========================================================
         * COPIER DANS LE PRESSE-PAPIERS (Compatible iFrame)
         * ========================================================== */
        function copyToClipboard(text) {
            const tempInput = document.createElement('textarea');
            tempInput.value = text;
            tempInput.style.position = 'fixed';
            tempInput.style.opacity = '0';
            document.body.appendChild(tempInput);
            tempInput.select();
            try {
                document.execCommand('copy');
                showToast("Lien secret copié ! 📋");
            } catch (err) {
                showToast("Impossible de copier le lien");
            }
            document.body.removeChild(tempInput);
        }

        /* ==========================================================
         * ANIMATION DE CONFETTIS (Canvas léger)
         * ========================================================== */
        const confettiCanvas = document.getElementById('confetti-canvas');
        const ctx = confettiCanvas.getContext('2d');
        let confettiParticles = [];
        let confettiAnimId = null;

        function resizeCanvas() {
            confettiCanvas.width = window.innerWidth;
            confettiCanvas.height = window.innerHeight;
        }
        window.addEventListener('resize', resizeCanvas);
        resizeCanvas();

        function launchConfetti() {
            const colors = ['#f59e0b', '#ec4899', '#a855f7', '#38bdf8', '#fde047', '#34d399'];
            confettiParticles = [];
            for (let i = 0; i < 110; i++) {
                confettiParticles.push({
                    x: Math.random() * confettiCanvas.width,
                    y: -20 - Math.random() * 140,
                    size: 6 + Math.random() * 7,
                    color: colors[Math.floor(Math.random() * colors.length)],
                    speedX: (Math.random() - 0.5) * 5,
                    speedY: 3 + Math.random() * 4.5,
                    rotation: Math.random() * 360,
                    rotationSpeed: (Math.random() - 0.5) * 12,
                    opacity: 1
                });
            }
            if (confettiAnimId) cancelAnimationFrame(confettiAnimId);
            animateConfetti();
        }

        function animateConfetti() {
            ctx.clearRect(0, 0, confettiCanvas.width, confettiCanvas.height);
            let active = false;

            confettiParticles.forEach(p => {
                p.y += p.speedY;
                p.x += p.speedX;
                p.rotation += p.rotationSpeed;
                if (p.y > confettiCanvas.height * 0.72) {
                    p.opacity -= 0.02;
                }
                if (p.opacity > 0 && p.y < confettiCanvas.height + 30) {
                    active = true;
                    ctx.save();
                    ctx.translate(p.x, p.y);
                    ctx.rotate(p.rotation * Math.PI / 180);
                    ctx.globalAlpha = Math.max(0, p.opacity);
                    ctx.fillStyle = p.color;
                    ctx.fillRect(-p.size / 2, -p.size / 2, p.size, p.size * 0.65);
                    ctx.restore();
                }
            });

            if (active) {
                confettiAnimId = requestAnimationFrame(animateConfetti);
            } else {
                ctx.clearRect(0, 0, confettiCanvas.width, confettiCanvas.height);
            }
        }

        /* ==========================================================
         * ALGORITHME DE DÉRANGEMENT (Secret Santa fiable)
         * Garantie : personne ne se tire soi-même + respect exclusions
         * ========================================================== */
        function generateDerangement(names, exclusions) {
            const isExcluded = (from, to) => {
                return exclusions.some(e => e.from === from && e.to === to);
            };

            // Fisher-Yates shuffle avec tentatives multiples
            for (let attempt = 0; attempt < 500; attempt++) {
                const receivers = [...names];
                for (let i = receivers.length - 1; i > 0; i--) {
                    const j = Math.floor(Math.random() * (i + 1));
                    [receivers[i], receivers[j]] = [receivers[j], receivers[i]];
                }

                let valid = true;
                for (let i = 0; i < names.length; i++) {
                    if (names[i] === receivers[i] || isExcluded(names[i], receivers[i])) {
                        valid = false;
                        break;
                    }
                }

                if (valid) {
                    const result = {};
                    names.forEach((giver, idx) => {
                        result[giver] = receivers[idx];
                    });
                    return result;
                }
            }
            return null; // Si exclusions impossibles à satisfaire
        }

        /* ==========================================================
         * NAVIGATION ENTRE LES VUES
         * ========================================================== */
        function showView(viewId) {
            ['view-setup', 'view-dashboard', 'view-reveal'].forEach(id => {
                document.getElementById(id).classList.add('hidden');
            });
            document.getElementById(viewId).classList.remove('hidden');
        }

        /* ==========================================================
         * RENDU : VUE ORGANISATEUR (Participants & Exclusions)
         * ========================================================== */
        function renderParticipants() {
            const listEl = document.getElementById('participants-list');
            const hintEl = document.getElementById('empty-participants-hint');
            const countEl = document.getElementById('participant-count');
            const startBtn = document.getElementById('btn-start-draw');

            countEl.textContent = state.participants.length;
            listEl.innerHTML = '';

            if (state.participants.length === 0) {
                hintEl.classList.remove('hidden');
            } else {
                hintEl.classList.add('hidden');
                state.participants.forEach((name, idx) => {
                    const hint = state.hints[name] || '';
                    const card = document.createElement('div');
                    card.className = 'flex items-center justify-between gap-2 p-2.5 rounded-2xl bg-purple-50/70 border border-purple-200/80 shadow-sm';
                    card.innerHTML = `
                        <div class="flex-1 min-w-0 space-y-1">
                            <div class="flex items-center gap-1.5">
                                <span class="w-6 h-6 rounded-lg bg-gradient-to-br from-purple-500 to-fuchsia-500 text-white font-black text-[11px] flex items-center justify-center shrink-0">
                                    ${escapeHtml(name.charAt(0).toUpperCase())}
                                </span>
                                <span class="text-xs font-extrabold text-purple-950 truncate">${escapeHtml(name)}</span>
                            </div>
                            <input type="text" value="${escapeHtml(hint)}" placeholder="💡 Ajouter un indice / idée cadeau..."
                                class="hint-edit-input w-full px-2.5 py-1.5 rounded-xl bg-white/90 border border-purple-200/70 text-[11px] font-medium text-slate-700 placeholder:text-slate-400 focus:outline-none focus:ring-2 focus:ring-purple-400 transition">
                        </div>
                        <button type="button" data-idx="${idx}" class="btn-remove w-7 h-7 rounded-xl bg-purple-200/60 hover:bg-rose-100 hover:text-rose-600 text-purple-700 flex items-center justify-center text-xs font-black transition shrink-0" title="Supprimer">✕</button>
                    `;
                    card.querySelector('.hint-edit-input').addEventListener('input', (e) => {
                        state.hints[name] = e.target.value.trim();
                    });
                    card.querySelector('.btn-remove').addEventListener('click', () => {
                        const removed = state.participants[idx];
                        state.participants.splice(idx, 1);
                        delete state.hints[removed];
                        state.exclusions = state.exclusions.filter(e => e.from !== removed && e.to !== removed);
                        renderParticipants();
                    });
                    listEl.appendChild(card);
                });
            }

            startBtn.disabled = state.participants.length < 3;
            renderExclusionControls();
        }

        function renderExclusionControls() {
            const selFrom = document.getElementById('excl-from');
            const selTo = document.getElementById('excl-to');
            const listExcl = document.getElementById('exclusions-list');

            const optionsHtml = state.participants.map(p => `<option value="${escapeHtml(p)}">${escapeHtml(p)}</option>`).join('');
            selFrom.innerHTML = optionsHtml;
            selTo.innerHTML = optionsHtml;
            if (state.participants.length >= 2) {
                selTo.selectedIndex = 1;
            }

            listExcl.innerHTML = '';
            state.exclusions.forEach((excl, idx) => {
                const tag = document.createElement('span');
                tag.className = 'inline-flex items-center gap-1 px-2.5 py-1 rounded-xl bg-rose-50 border border-rose-200 text-rose-700 text-[11px] font-bold';
                tag.innerHTML = `
                    <span>${escapeHtml(excl.from)} ↛ ${escapeHtml(excl.to)}</span>
                    <button type="button" class="ml-1 hover:text-rose-900">✕</button>
                `;
                tag.querySelector('button').addEventListener('click', () => {
                    state.exclusions.splice(idx, 1);
                    renderExclusionControls();
                });
                listExcl.appendChild(tag);
            });
        }

        function escapeHtml(str) {
            const div = document.createElement('div');
            div.textContent = str;
            return div.innerHTML;
        }

        /* ==========================================================
         * RENDU : VUE DASHBOARD (Liens secrets & Pass-le-téléphone)
         * ========================================================== */
        function renderDashboard() {
            document.getElementById('dash-event-title').textContent = state.eventTitle;
            document.getElementById('header-title').textContent = state.eventTitle;

            const metaEl = document.getElementById('dash-meta');
            const metaParts = [];
            if (state.eventBudget) metaParts.push(`💰 Budget : ${escapeHtml(state.eventBudget)}`);
            if (state.eventDate) metaParts.push(`📅 ${escapeHtml(state.eventDate)}`);
            metaEl.innerHTML = metaParts.join(' <span class="text-slate-300">•</span> ') || `${state.participants.length} participants`;

            // 1. Liens secrets
            const linksList = document.getElementById('secret-links-list');
            linksList.innerHTML = '';

            const baseUrl = window.location.href.split('#')[0];

            state.participants.forEach(giver => {
                const receiver = state.assignments[giver];
                const receiverHint = state.hints[receiver] || '';
                const payload = {
                    t: state.eventTitle,
                    b: state.eventBudget,
                    d: state.eventDate,
                    g: giver,
                    r: receiver,
                    h: receiverHint
                };
                const encoded = encodeSecretPayload(payload);
                const secretUrl = `${baseUrl}#secret=${encoded}`;

                // Message pré-rempli pour WhatsApp
                let waText = `Coucou ${giver} ! 🎉\nVoici ton lien secret pour le tirage au sort de "${state.eventTitle}"`;
                if (state.eventDate || state.eventBudget) {
                    const details = [];
                    if (state.eventDate) details.push(`📅 ${state.eventDate}`);
                    if (state.eventBudget) details.push(`💰 Budget : ${state.eventBudget}`);
                    waText += ` (${details.join(' • ')})`;
                }
                waText += ` :\n${secretUrl}\n\n🤫 Chut, clique dessus sans montrer à personne pour découvrir qui tu vas gâter !`;
                const whatsappUrl = `https://wa.me/?text=${encodeURIComponent(waText)}`;

                const row = document.createElement('div');
                row.className = 'flex items-center justify-between gap-2 p-3 rounded-2xl bg-slate-50 border border-slate-200/80';
                row.innerHTML = `
                    <div class="flex items-center gap-2.5 min-w-0">
                        <div class="w-9 h-9 rounded-xl bg-gradient-to-br from-purple-500 to-fuchsia-500 text-white font-black text-sm flex items-center justify-center shrink-0 shadow-sm">
                            ${escapeHtml(giver.charAt(0).toUpperCase())}
                        </div>
                        <div class="min-w-0">
                            <p class="text-sm font-extrabold text-slate-900 truncate">${escapeHtml(giver)}</p>
                            <p class="text-[11px] text-slate-400">Lien secret prêt 🔒</p>
                        </div>
                    </div>
                    <div class="flex items-center gap-1.5 shrink-0">
                        <a href="${whatsappUrl}" target="_blank" rel="noopener noreferrer"
                            class="btn-wa px-2.5 py-2 rounded-xl bg-[#25D366] hover:bg-[#1ebe5d] active:scale-95 text-white text-xs font-bold transition shadow-sm inline-flex items-center gap-1"
                            title="Envoyer sur WhatsApp">
                            <svg class="w-3.5 h-3.5 fill-current" viewBox="0 0 24 24" aria-hidden="true">
                                <path d="M20.52 3.48A11.86 11.86 0 0 0 12.06 0C5.46 0 .09 5.37.09 11.97c0 2.11.55 4.17 1.6 5.99L0 24l6.21-1.63a11.92 11.92 0 0 0 5.85 1.49h.01c6.6 0 11.97-5.37 11.97-11.97 0-3.2-1.25-6.2-3.52-8.41ZM12.07 21.8h-.01a9.87 9.87 0 0 1-5.03-1.38l-.36-.21-3.68.96.98-3.59-.24-.37a9.85 9.85 0 0 1-1.51-5.24c0-5.45 4.44-9.89 9.9-9.89 2.64 0 5.13 1.03 6.99 2.9a9.82 9.82 0 0 1 2.9 7c0 5.45-4.44 9.82-9.94 9.82Zm5.43-7.4c-.3-.15-1.76-.87-2.03-.97-.27-.1-.47-.15-.67.15-.2.3-.77.97-.94 1.17-.17.2-.35.22-.64.07-.3-.15-1.25-.46-2.38-1.47-.88-.78-1.47-1.75-1.65-2.05-.17-.3-.02-.46.13-.6.13-.13.3-.35.45-.52.15-.17.2-.3.3-.5.1-.2.05-.37-.02-.52-.07-.15-.67-1.61-.92-2.21-.24-.58-.49-.5-.67-.51h-.57c-.2 0-.52.07-.79.37-.27.3-1.04 1.02-1.04 2.48 0 1.46 1.06 2.88 1.21 3.08.15.2 2.09 3.19 5.06 4.47.71.3 1.26.49 1.69.62.71.23 1.35.2 1.86.12.57-.09 1.76-.72 2.01-1.41.25-.7.25-1.29.17-1.41-.07-.12-.27-.2-.57-.35Z"/>
                            </svg>
                            <span class="hidden sm:inline">WhatsApp</span>
                        </a>
                        <button type="button" class="btn-copy px-2.5 py-2 rounded-xl bg-purple-600 hover:bg-purple-700 active:scale-95 text-white text-xs font-bold transition shadow-sm">
                            Copier
                        </button>
                        <button type="button" class="btn-open px-2 py-2 rounded-xl bg-white hover:bg-slate-100 border border-slate-200 text-slate-600 text-xs font-bold transition" title="Tester le lien">
                            👁️
                        </button>
                    </div>
                `;

                row.querySelector('.btn-copy').addEventListener('click', () => copyToClipboard(secretUrl));
                row.querySelector('.btn-open').addEventListener('click', () => {
                    openRevealScreen({ ...payload, isFromHash: false, isTestLink: true });
                });

                linksList.appendChild(row);
            });

            // 2. Mode Pass-le-téléphone
            const grid = document.getElementById('passplay-grid');
            grid.innerHTML = '';

            state.participants.forEach(giver => {
                const isDone = state.revealedSet.has(giver);
                const btn = document.createElement('button');
                btn.type = 'button';
                btn.disabled = isDone;
                btn.className = isDone
                    ? 'p-4 rounded-2xl bg-emerald-50/70 border border-emerald-200 text-emerald-700 flex flex-col items-center justify-center gap-1 cursor-not-allowed opacity-80'
                    : 'p-4 rounded-2xl bg-white hover:bg-purple-50 active:scale-95 border-2 border-slate-200 hover:border-purple-400 text-slate-900 flex flex-col items-center justify-center gap-1 shadow-sm transition';

                btn.innerHTML = `
                    <span class="text-2xl">${isDone ? '✅' : '🎁'}</span>
                    <span class="text-sm font-extrabold truncate max-w-full">${escapeHtml(giver)}</span>
                    <span class="text-[11px] font-semibold ${isDone ? 'text-emerald-600' : 'text-purple-600'}">
                        ${isDone ? 'Déjà pioché' : 'Piocher'}
                    </span>
                `;

                if (!isDone) {
                    btn.addEventListener('click', () => {
                        const receiver = state.assignments[giver];
                        openRevealScreen({
                            t: state.eventTitle,
                            b: state.eventBudget,
                            d: state.eventDate,
                            g: giver,
                            r: receiver,
                            h: state.hints[receiver] || '',
                            isFromHash: false,
                            isTestLink: false
                        });
                    });
                }

                grid.appendChild(btn);
            });
        }

        /* ==========================================================
         * LOGIQUE DE RÉVÉLATION (Étapes 1, 2 & 3)
         * ========================================================== */
        function openRevealScreen(data) {
            state.activeReveal = data;

            document.getElementById('header-title').textContent = data.t || "Mon Anniversaire Parfait";
            document.getElementById('reveal-event-badge').textContent = data.t || "Mon Anniversaire Parfait";
            document.getElementById('reveal-giver-name').textContent = data.g;
            document.getElementById('reveal-receiver-name').textContent = data.r;

            const hintBox = document.getElementById('reveal-receiver-hint');
            if (data.h && data.h.trim() !== '') {
                hintBox.innerHTML = `<span class="font-bold text-purple-700">💡 Indice :</span> ${escapeHtml(data.h.trim())}`;
                hintBox.classList.remove('hidden');
            } else {
                hintBox.classList.add('hidden');
                hintBox.innerHTML = '';
            }

            const reminderParts = [];
            if (data.b) reminderParts.push(`💰 Budget : ${data.b}`);
            if (data.d) reminderParts.push(`📅 ${data.d}`);
            const reminderBox = document.getElementById('reveal-reminder-box');
            if (reminderParts.length > 0) {
                reminderBox.textContent = reminderParts.join(' • ');
                reminderBox.classList.remove('hidden');
            } else {
                reminderBox.classList.add('hidden');
            }

            // Reset des étapes et de la carte
            document.getElementById('reveal-step-confirm').classList.remove('hidden');
            document.getElementById('reveal-step-card').classList.add('hidden');
            document.getElementById('mystery-card-inner').classList.remove('is-flipped');
            document.getElementById('btn-open-envelope').classList.remove('hidden');
            document.getElementById('btn-hide-reveal').classList.add('hidden');
            document.getElementById('reveal-card-subtitle').textContent = "Touche l'enveloppe pour découvrir qui tu vas gâter";

            // Bouton retour (masqué si ouvert directement via lien secret)
            const cancelBtn = document.getElementById('btn-cancel-reveal');
            cancelBtn.textContent = data.isFromHash ? "Créer mon propre tirage" : "Ce n'est pas moi, retour";

            showView('view-reveal');
        }

        function flipAndRevealCard() {
            const inner = document.getElementById('mystery-card-inner');
            if (inner.classList.contains('is-flipped')) return;

            inner.classList.add('is-flipped');
            document.getElementById('btn-open-envelope').classList.add('hidden');
            document.getElementById('btn-hide-reveal').classList.remove('hidden');
            document.getElementById('reveal-card-subtitle').textContent = "Voici ton ami(e) secret(e) !";

            // Verrouiller pour le mode Pass-le-téléphone
            if (state.activeReveal && !state.activeReveal.isFromHash && !state.activeReveal.isTestLink) {
                state.revealedSet.add(state.activeReveal.g);
            }

            setTimeout(() => launchConfetti(), 260);
        }

        /* ==========================================================
         * ÉCOUTEURS D'ÉVÉNEMENTS
         * ========================================================== */
        document.getElementById('add-participant-form').addEventListener('submit', (e) => {
            e.preventDefault();
            const input = document.getElementById('participant-input');
            const hintInput = document.getElementById('participant-hint-input');
            const name = input.value.trim();
            const hint = hintInput.value.trim();
            if (!name) return;

            if (state.participants.some(p => p.toLowerCase() === name.toLowerCase())) {
                showToast("Ce prénom est déjà dans la liste !");
                return;
            }
            state.participants.push(name);
            if (hint) state.hints[name] = hint;
            input.value = '';
            hintInput.value = '';
            renderParticipants();
        });

        document.getElementById('btn-load-demo').addEventListener('click', () => {
            state.participants = ["Léa", "Lucas", "Mehdi", "Sarah", "Chloé"];
            state.hints = {
                "Léa": "J'adore le thé matcha et les bougies",
                "Lucas": "Un livre de SF ou un bon café",
                "Mehdi": "Taille M, fan de jeux de société",
                "Sarah": "Tout ce qui touche au chocolat noir !",
                "Chloé": "Des chaussettes rigolotes ou une plante"
            };
            state.exclusions = [];
            document.getElementById('event-budget').value = "20 €";
            document.getElementById('event-date').value = "Samedi 14 juin";
            renderParticipants();
            showToast("Exemple chargé ! ✨");
        });

        document.getElementById('btn-add-exclusion').addEventListener('click', () => {
            const from = document.getElementById('excl-from').value;
            const to = document.getElementById('excl-to').value;
            if (!from || !to) return;
            if (from === to) {
                showToast("Personne ne peut déjà se tirer soi-même !");
                return;
            }
            if (state.exclusions.some(e => e.from === from && e.to === to)) {
                showToast("Cette exclusion existe déjà.");
                return;
            }
            state.exclusions.push({ from, to });
            renderExclusionControls();
        });

        document.getElementById('btn-start-draw').addEventListener('click', () => {
            if (state.participants.length < 3) {
                showToast("Ajoute au moins 3 participants !");
                return;
            }

            state.eventTitle = document.getElementById('event-title').value.trim() || "Mon Anniversaire Parfait";
            state.eventBudget = document.getElementById('event-budget').value.trim();
            state.eventDate = document.getElementById('event-date').value.trim();

            const result = generateDerangement(state.participants, state.exclusions);
            if (!result) {
                showToast("Tirage impossible avec ces exclusions 😢");
                return;
            }

            state.assignments = result;
            state.revealedSet.clear();
            renderDashboard();
            showView('view-dashboard');
            launchConfetti();
        });

        // Onglets Dashboard
        const tabLinks = document.getElementById('tab-links');
        const tabPassplay = document.getElementById('tab-passplay');
        const panelLinks = document.getElementById('panel-links');
        const panelPassplay = document.getElementById('panel-passplay');

        tabLinks.addEventListener('click', () => {
            tabLinks.className = 'py-2 px-3 rounded-xl text-xs font-bold transition shadow-sm bg-white text-purple-700';
            tabPassplay.className = 'py-2 px-3 rounded-xl text-xs font-bold transition text-slate-500 hover:text-slate-700';
            panelLinks.classList.remove('hidden');
            panelPassplay.classList.add('hidden');
        });

        tabPassplay.addEventListener('click', () => {
            tabPassplay.className = 'py-2 px-3 rounded-xl text-xs font-bold transition shadow-sm bg-white text-purple-700';
            tabLinks.className = 'py-2 px-3 rounded-xl text-xs font-bold transition text-slate-500 hover:text-slate-700';
            panelPassplay.classList.remove('hidden');
            panelLinks.classList.add('hidden');
        });

        // Reset Draw
        document.getElementById('btn-reset-draw').addEventListener('click', () => {
            showConfirm(
                "Nouveau tirage ?",
                "Le tirage actuel sera effacé et tu pourras modifier la liste des participants.",
                () => {
                    state.assignments = {};
                    state.revealedSet.clear();
                    showView('view-setup');
                }
            );
        });

        // Modale confirmation
        document.getElementById('btn-confirm-cancel').addEventListener('click', closeConfirm);
        document.getElementById('btn-confirm-ok').addEventListener('click', () => {
            if (state.currentConfirmCallback) state.currentConfirmCallback();
            closeConfirm();
        });

        // Révélation interactions
        document.getElementById('btn-go-envelope').addEventListener('click', () => {
            document.getElementById('reveal-step-confirm').classList.add('hidden');
            document.getElementById('reveal-step-card').classList.remove('hidden');
        });

        document.getElementById('btn-cancel-reveal').addEventListener('click', () => {
            if (state.activeReveal && state.activeReveal.isFromHash) {
                window.location.hash = '';
                showView('view-setup');
            } else {
                renderDashboard();
                showView('view-dashboard');
            }
        });

        document.getElementById('mystery-card-wrapper').addEventListener('click', flipAndRevealCard);
        document.getElementById('btn-open-envelope').addEventListener('click', flipAndRevealCard);

        document.getElementById('btn-hide-reveal').addEventListener('click', () => {
            if (state.activeReveal && state.activeReveal.isFromHash) {
                // Revenir à la confirmation pour cacher le nom immédiatement
                document.getElementById('mystery-card-inner').classList.remove('is-flipped');
                document.getElementById('reveal-step-card').classList.add('hidden');
                document.getElementById('reveal-step-confirm').classList.remove('hidden');
                document.getElementById('btn-open-envelope').classList.remove('hidden');
                document.getElementById('btn-hide-reveal').classList.add('hidden');
                showToast("Résultat caché en sécurité 🔒");
            } else {
                renderDashboard();
                showView('view-dashboard');
                showToast("Écran sécurisé ! À la personne suivante 📱");
            }
        });

        /* ==========================================================
         * INITIALISATION : Détection d'un lien secret dans l'URL
         * ========================================================== */
        function initApp() {
            const hash = window.location.hash || '';
            if (hash.startsWith('#secret=')) {
                const encoded = hash.replace('#secret=', '');
                const data = decodeSecretPayload(encoded);
                if (data && data.g && data.r) {
                    openRevealScreen({ ...data, isFromHash: true, isTestLink: false });
                    return;
                }
            }
            // Sinon, charger un petit exemple prêt à tester
            state.participants = ["Léa", "Lucas", "Mehdi", "Sarah"];
            state.hints = {
                "Léa": "J'adore le thé matcha",
                "Lucas": "Un livre de SF",
                "Mehdi": "Fan de café",
                "Sarah": "Chocolat noir !"
            };
            document.getElementById('event-budget').value = "20 €";
            renderParticipants();
            showView('view-setup');
        }

        window.addEventListener('DOMContentLoaded', initApp);
    </script>
</body>
</html>
