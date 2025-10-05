<script>
  import { onMount } from 'svelte';
  import BeerCard from './components/BeerCard.svelte'
  import ActionButton from './components/ActionButton.svelte'
  import StatsCard from './components/StatsCard.svelte'
  import beersData from './beerData.json'
  import { setCookie, getCookie } from './lib/cookie.js'
  
  let currentBeerIndex = 0
  let likedBeers = []
  let dislikedBeers = []
  let reviewedBeerIds = new Set()
  
  $: currentBeer = beersData[currentBeerIndex]
  $: hasMoreBeers = currentBeerIndex < beersData.length - 1

  onMount(() => {
    const savedLiked = getCookie('likedBeers') || [];
    const savedDisliked = getCookie('dislikedBeers') || [];
    const savedIndex = getCookie('currentBeerIndex') || 0;
    
    likedBeers = savedLiked;
    dislikedBeers = savedDisliked;
    currentBeerIndex = savedIndex;
    
    reviewedBeerIds = new Set([
      ...savedLiked.map(beer => beer.id),
      ...savedDisliked.map(beer => beer.id)
    ]);
    
    console.log('Loaded from cookies:', {
      likedCount: likedBeers.length,
      dislikedCount: dislikedBeers.length,
      currentIndex: currentBeerIndex
    });
  });

  $: if (typeof window !== 'undefined') {
    setCookie('likedBeers', likedBeers);
    setCookie('dislikedBeers', dislikedBeers);
    setCookie('currentBeerIndex', currentBeerIndex);
  }

  function handleLike() {
    console.log('Liked:', currentBeer.name);
    
    if (!reviewedBeerIds.has(currentBeer.id)) {
      likedBeers = [...likedBeers, currentBeer];
      reviewedBeerIds.add(currentBeer.id);
    }
    
    moveToNextBeer();
  }

  function handleDislike() {
    console.log('Disliked:', currentBeer.name);
    
    if (!reviewedBeerIds.has(currentBeer.id)) {
      dislikedBeers = [...dislikedBeers, currentBeer];
      reviewedBeerIds.add(currentBeer.id);
    }
    
    moveToNextBeer();
  }
  
  function moveToNextBeer() {
    currentBeerIndex += 1;
    if (currentBeerIndex >= beersData.length) {
      console.log('All beers reviewed!');
      console.log('Liked beers:', likedBeers.map(beer => beer.name));
    }
  }

  function resetChoices() {
    likedBeers = [];
    dislikedBeers = [];
    currentBeerIndex = 0;
    reviewedBeerIds = new Set();
    
    setCookie('likedBeers', []);
    setCookie('dislikedBeers', []);
    setCookie('currentBeerIndex', 0);
    
    console.log('Choices reset!');
  }

 function viewFavorites() {
    if (likedBeers.length === 0) {
      alert('Nie masz jeszcze ulubionych piw!');
      return;
    }
    
    const favoriteNames = likedBeers.map(beer => beer.name).join('\n- ');
    alert(`Twoje ulubione piwa:\n- ${favoriteNames}`);
  }

  function showLikedBeers() {
    if (likedBeers.length === 0) {
      alert('Nie polubiłeś jeszcze żadnego piwa!');
      return;
    }
    
    const likedNames = likedBeers.map(beer => `${beer.name} (${beer.type})`).join('\n• ');
    alert(`❤️ Polubione piwa (${likedBeers.length}):\n\n• ${likedNames}`);
  }

  function showDislikedBeers() {
    if (dislikedBeers.length === 0) {
      alert('Nie odrzuciłeś jeszcze żadnego piwa!');
      return;
    }
    
    const dislikedNames = dislikedBeers.map(beer => `${beer.name} (${beer.type})`).join('\n• ');
    alert(`❌ Odrzucone piwa (${dislikedBeers.length}):\n\n• ${dislikedNames}`);
  }
</script>

<main>
  <h1>Piwo wybieracz</h1>
  
  {#if currentBeer}
    <div class="beer-counter">
      Piwo {currentBeerIndex + 1} z {beersData.length}
    </div>
    
    <div class="stats-bar">
      <button class="stat-item clickable" on:click={showLikedBeers}>
        ❤️ Polubiono: {likedBeers.length}
      </button>
      <button class="stat-item clickable" on:click={showDislikedBeers}>
        ❌ Odrzucono: {dislikedBeers.length}
      </button>
    </div>
    
    <BeerCard beer={currentBeer} onLike={handleLike} onDislike={handleDislike} />
    
    <div class="swipe-hint">
      👈 Przeciągnij w lewo aby odrzucić | Przeciągnij w prawo aby polubić 👉
    </div>
    
    <ActionButton onLike={handleLike} onDislike={handleDislike} />
    
    <div class="action-menu">
      <button class="menu-btn" on:click={viewFavorites}>
        Pokaż ulubione
      </button>
      <button class="menu-btn reset" on:click={resetChoices}>
        Resetuj wybory
      </button>
    </div>
  {:else}
    <StatsCard 
      likedBeers={likedBeers}
      dislikedBeers={dislikedBeers}
      totalBeers={beersData.length}
      onRestart={() => currentBeerIndex = 0}
      onReset={resetChoices}
    />
  {/if}
</main>

<style>
  main {
    text-align: center;
    padding: 2em;
    max-width: 400px;
    margin: 0 auto;
    min-height: 100vh;
    background: linear-gradient(180deg, #FFFFFF 0%, #FFBF00 100%);
  }

  h1 {
    background: linear-gradient(180deg, #FFFFFF 0%, #FF0000 100%);
    background-clip: text;
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
    text-transform: uppercase;
    font-size: 2.5em;
    font-weight: 900;
    margin: 0 0 1em 0;
    text-shadow: none; 
  }
  
  .beer-counter {
    background: rgba(255, 255, 255, 0.8);
    border-radius: 20px;
    padding: 8px 16px;
    margin: 0 0 10px 0;
    display: inline-block;
    font-weight: bold;
    color: #333;
  }
  
  .stats-bar {
    display: flex;
    gap: 15px;
    justify-content: center;
    margin: 0 0 20px 0;
  }
  
  .stat-item {
    background: rgba(255, 255, 255, 0.7);
    padding: 5px 10px;
    border-radius: 15px;
    font-size: 0.9em;
    font-weight: bold;
    color: #333;
    border: none;
    cursor: default;
  }
  
  .stat-item.clickable {
    cursor: pointer;
    transition: all 0.3s ease;
    border: 2px solid transparent;
  }
  
  .stat-item.clickable:hover {
    background: rgba(255, 255, 255, 0.9);
    transform: translateY(-2px);
    box-shadow: 0 4px 10px rgba(0, 0, 0, 0.1);
    border-color: rgba(255, 255, 255, 0.8);
  }
  
  .stat-item.clickable:active {
    transform: translateY(0);
  }
  
  .swipe-hint {
    margin: 15px 0;
    font-size: 0.8em;
    color: rgba(0, 0, 0, 0.6);
    font-style: italic;
  }
  
  .action-menu {
    display: flex;
    gap: 10px;
    justify-content: center;
    margin-top: 20px;
  }
  
  .menu-btn {
    background: linear-gradient(135deg, #2196F3, #1976D2);
    color: white;
    border: none;
    padding: 10px 15px;
    border-radius: 20px;
    font-size: 0.9em;
    font-weight: bold;
    cursor: pointer;
    transition: all 0.3s ease;
  }
  
  .menu-btn:hover {
    transform: translateY(-2px);
    box-shadow: 0 4px 15px rgba(33, 150, 243, 0.3);
  }
  
  .menu-btn.reset {
    background: linear-gradient(135deg, #FF9800, #F57C00);
  }
  
  .menu-btn.reset:hover {
    box-shadow: 0 4px 15px rgba(255, 152, 0, 0.3);
  }
</style>