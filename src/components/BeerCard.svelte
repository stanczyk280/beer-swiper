<script>
  let { beer, onLike, onDislike } = $props();
  
  beer = beer || {
    name: "Harnaś",
    type: "Lager",
    sweetness: 3,
    bitterness: 8,
    alcohol: 6.5,
    description: "Posiada wyrazisty, chmielowy smak i zapach. ",
    image: "/src/assets/beers/harnas.png"
  };

  let isDragging = $state(false);
  let startX = 0;
  let currentX = 0;
  let deltaX = $state(0);
  let rotation = $state(0);
  
  const SWIPE_THRESHOLD = 100;
  const MAX_ROTATION = 15;

  function handleStart(event) {
    isDragging = true;
    startX = event.type === 'mousedown' ? event.clientX : event.touches[0].clientX;
  }

  function handleMove(event) {
    if (!isDragging) return;
    
    event.preventDefault();
    currentX = event.type === 'mousemove' ? event.clientX : event.touches[0].clientX;
    deltaX = currentX - startX;
    
    rotation = (deltaX / window.innerWidth) * MAX_ROTATION;
  }

  function handleEnd(event) {
    if (!isDragging) return;
    
    isDragging = false;
    
    
    if (Math.abs(deltaX) > SWIPE_THRESHOLD) {
      if (deltaX > 0) {
        onLike?.();
      } else {
        onDislike?.();
      }
    }
    
    deltaX = 0;
    rotation = 0;
  }

  const opacity = $derived(() => isDragging ? Math.max(0.7, 1 - Math.abs(deltaX) / 300) : 1);
</script>

<div 
  class="beer-card" 
  class:dragging={isDragging}
  style="transform: translateX({deltaX}px) rotate({rotation}deg); opacity: {opacity};"
  role="button"
  tabindex="0"
  aria-label="Beer card, swipe to like or dislike"
  onmousedown={handleStart}
  onmousemove={handleMove}
  onmouseup={handleEnd}
  onmouseleave={handleEnd}
  ontouchstart={handleStart}
  ontouchmove={handleMove}
  ontouchend={handleEnd}
>
  {#if isDragging && Math.abs(deltaX) > 50}
    <div class="swipe-indicator {deltaX > 0 ? 'like' : 'dislike'}">
      {deltaX > 0 ? '👍 LIKE' : '👎 NOPE'}
    </div>
  {/if}

  <div class="beer-image">
    <img src={beer.image} alt={beer.name} />
  </div>

  <div class="beer-header">
    <h2>{beer.name}</h2>
    <p class="beer-type">{beer.type}</p>
  </div>
  
  <div class="beer-stats">
    <div class="stat">
      <span class="stat-label">Słodkość</span>
      <div class="stat-bar">
        <div class="stat-fill" style="width: {beer.sweetness * 10}%"></div>
      </div>
      <span class="stat-value">{beer.sweetness}/10</span>
    </div>
    
    <div class="stat">
      <span class="stat-label">Goryczka</span>
      <div class="stat-bar">
        <div class="stat-fill" style="width: {beer.bitterness * 10}%"></div>
      </div>
      <span class="stat-value">{beer.bitterness}/10</span>
    </div>

    <div class="stat">
      <span class="stat-label">Alkohol</span>
      <div class="stat-bar">
        <div class="stat-fill" style="width: {beer.alcohol * 10}%"></div>
      </div>
      <span class="stat-value">{beer.alcohol}%</span>
    </div>
  </div>
  
  <p class="beer-description">{beer.description}</p>
</div>

<style>
  .beer-card {
    background: white;
    border-radius: 15px;
    padding: 20px;
    box-shadow: 0 4px 20px rgba(0, 0, 0, 0.1);
    max-width: 300px;
    margin: 0 auto;
    cursor: grab;
    transition: transform 0.1s ease-out, opacity 0.1s ease-out;
    position: relative;
    user-select: none;
    touch-action: pan-x;
  }
  
  .beer-card.dragging {
    cursor: grabbing;
    transition: none;
  }
  
  .swipe-indicator {
    position: absolute;
    top: 20px;
    left: 50%;
    transform: translateX(-50%);
    padding: 10px 20px;
    border-radius: 20px;
    font-weight: bold;
    font-size: 1.2em;
    z-index: 10;
  }
  
  .swipe-indicator.like {
    background: rgba(76, 175, 80, 0.9);
    color: white;
  }
  
  .swipe-indicator.dislike {
    background: rgba(244, 67, 54, 0.9);
    color: white;
  }
  
  .beer-image {
    text-align: center;
    margin-bottom: 20px;
    height: 180px;
    display: flex;
    align-items: center;
    justify-content: center;
    overflow: hidden;
  }
  
  .beer-image img {
    width: 100px;
    height: 180px;
    object-fit: contain;
    object-position: center;
    border-radius: 8px;
    box-shadow: 0 2px 10px rgba(0, 0, 0, 0.1);
  }

  .beer-header h2 {
    margin: 0 0 5px 0;
    color: #333;
    font-size: 1.5em;
  }
  
  .beer-type {
    color: #ff3e00;
    font-weight: bold;
    margin: 0 0 20px 0;
    text-transform: uppercase;
    font-size: 0.9em;
  }
  
  .beer-stats {
    margin: 20px 0;
  }
  
  .stat {
    display: flex;
    align-items: center;
    margin: 10px 0;
    gap: 10px;
  }
  
  .stat-label {
    min-width: 80px;
    font-size: 0.9em;
    color: #666;
  }
  
  .stat-bar {
    flex: 1;
    height: 8px;
    background: #eee;
    border-radius: 4px;
    overflow: hidden;
  }
  
  .stat-fill {
    height: 100%;
    background: linear-gradient(90deg, #ff3e00, #ff6b35);
    transition: width 0.3s ease;
  }
  
  .stat-value {
    font-size: 0.8em;
    color: #666;
    min-width: 30px;
  }
  
  .beer-description {
    color: #555;
    line-height: 1.5;
    margin-top: 15px;
    font-style: italic;
  }
</style>