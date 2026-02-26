<script>
  // importiamo il lifecycle hook onMount da Svelte per eseguire codice dopo il montaggio
  import { onMount } from 'svelte';

  // Stato dell'applicazione: autenticazione, token, messaggi e approvazione
  let isAuthenticated = false;               // flag di login
  let jwtToken = "";                       // memorizza il JWT restituito dal server
  let statusMessage = "Accedi per continuare"; // testo visualizzato all'utente
  let isPendingApproval = false;            // indica se il check-in richiede approvazione

  // Costanti di configurazione
  const GOOGLE_CLIENT_ID = "260557308224-9nrjp9fdep84coblolaa4f6k25fpfnrg.apps.googleusercontent.com"; // ID OAuth
  const API_BASE_URL = "http://localhost:5000"; // URL base del backend (porta 5000)

  // 1. Funzione per generare un'identità del dispositivo (Fingerprint)
  function getDeviceFingerprint() {
    // combina userAgent e dimensioni schermo per ottenere stringa unica
    return navigator.userAgent + "-" + screen.width + "x" + screen.height;
  }

  // 2. Gestione Login Google -> Backend
  async function handleGoogleResponse(response) {
    // log iniziale per debugging
    console.log("Token ricevuto da Google, autenticazione col backend...");
    
    try {
      // invia POST a /api/auth/google con il token ricevuto da Google
      const res = await fetch(`${API_BASE_URL}/api/auth/google`, {
        method: 'POST',                         // metodo HTTP
        headers: { 'Content-Type': 'application/json' }, // header JSON
        body: JSON.stringify(response.credential) // corpo: stringa del token
      });

      if (res.ok) {
        // se ok, salva JWT, aggiorna stato e messaggio
        jwtToken = await res.json();
        isAuthenticated = true;
        statusMessage = "Connessione riuscita! Registrazione presenza...";
        
        // Dopo il login, eseguiamo automaticamente il check-in
        await performCheckIn();
      } else {
        // gestione errore server
        statusMessage = "Errore durante il login al server.";
      }
    } catch (err) {
      // cattura eccezioni di rete
      console.error(err);
      statusMessage = "Impossibile contattare il server.";
    }
  }

  // 3. Gestione Check-In [FromBody] string deviceFingerprint
  async function performCheckIn() {
    // calcola impronta dispositivo
    const fingerprint = getDeviceFingerprint();

    try {
      // invia richiesta di check-in al backend
      const res = await fetch(`${API_BASE_URL}/api/check-ins`, {
        method: 'POST',
        headers: {
          'Content-Type': 'application/json',     // tipo del corpo
          'Authorization': `Bearer ${jwtToken}`    // token JWT nell'header Authorization
        },
        body: JSON.stringify(fingerprint) // corpo: fingerprint come stringa JSON
      });

      // leggi risposta JSON
      const result = await res.json();
      statusMessage = result.Message || result.title; // aggiorna messaggio utente
      if (result.RequiresApproval) {
        // se è richiesta approvazione, imposta flag
        isPendingApproval = true;
      }
    } catch (err) {
      // errore rete o parsing
      console.error(err);
      statusMessage = "Errore durante il check-in.";
    }
  }

  // Inizializzazione pulsante Google
  onMount(() => {
    // funzione ricorsiva che verifica se l'oggetto google è caricato
    const initGoogle = () => {
      const g = window['google'];                   // prendi oggetto globale
      if (g && g.accounts) {
        // inizializza il client con ID e callback
        g.accounts.id.initialize({
          client_id: GOOGLE_CLIENT_ID,
          callback: handleGoogleResponse
        });

        const btn = document.getElementById("googleBtn"); // trova il div per il bottone
        if (btn) {
          btn.innerHTML = "";                         // pulisci contenuto
          g.accounts.id.renderButton(btn, { theme: "filled_blue", size: "large" }); // genera il button
        }
      } else {
        // se google non è ancora pronto, riprova dopo mezzo secondo
        setTimeout(initGoogle, 500);
      }
    };
    initGoogle(); // avvia init
  });
</script>

<main>
  <img
    src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcTRegAZq9bzMYtaCafVwmbya9871OPWRuyN4g&s"
    alt="Logo"
    class="floating-logo"
  />

  <div class="card">
    {#if !isAuthenticated}
      <h1>Registro Firme Docenti</h1>
      <p class="status">{statusMessage}</p>
      
      <div id="googleBtn" class="button-container">
        <span>Caricamento Google...</span>
      </div>
    {:else}
      <h1>Bentornato!</h1>
      <p class="status {isPendingApproval ? 'warning' : 'success'}">{statusMessage}</p>
      
      <div class="info-box">
        <p><small>Token JWT acquisito correttamente.</small></p>
      </div>

      <button class="btn-logout" on:click={() => location.reload()}>Esci</button>
    {/if}
  </div>
</main>

<style>
  main {
    font-family: 'Segoe UI', sans-serif;
    display: flex;
    justify-content: center;
    align-items: center;
    height: 100vh;
    width: 100vw;
    background-color: #f0f2f5;
    margin: 0;
    overflow: hidden;
    position: relative;
  }

  .floating-logo {
    position: absolute;
    width: 120px;
    z-index: 1;
    opacity: 0.3;
    pointer-events: none;
    animation: moveAround 20s linear infinite;
  }

  @keyframes moveAround {
    0%   { top: 10%; left: 10%; transform: rotate(0deg); }
    25%  { top: 10%; left: 70%; transform: rotate(90deg); }
    50%  { top: 70%; left: 70%; transform: rotate(180deg); }
    75%  { top: 70%; left: 10%; transform: rotate(270deg); }
    100% { top: 10%; left: 10%; transform: rotate(360deg); }
  }

  .card {
    position: relative;
    z-index: 10;
    background: white;
    padding: 40px;
    border-radius: 12px;
    box-shadow: 0 10px 25px rgba(0,0,0,0.1);
    text-align: center;
    width: 350px;
  }

  .status {
    color: #666;
    margin: 15px 0;
    font-weight: 500;
  }

  .success { color: #2e7d32; }
  .warning { color: #f57c00; }

  .button-container {
    margin-top: 20px;
    min-height: 44px;
    display: flex;
    justify-content: center;
  }

  .info-box {
    background: #f8f9fa;
    padding: 10px;
    border-radius: 6px;
    margin: 10px 0;
    border: 1px solid #eee;
  }

  h1 { color: #1a73e8; margin-bottom: 10px; }

  .btn-logout {
    margin-top: 20px;
    cursor: pointer;
    background: none;
    border: none;
    text-decoration: underline;
    color: #666;
  }
</style>