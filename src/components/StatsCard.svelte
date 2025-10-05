<script>
  let { likedBeers, dislikedBeers, totalBeers, onRestart, onReset } = $props();
</script>

<div class="stats-card">
  <div class="stats-header">
    <p>Przejrzałeś wszystkie dostępne piwa</p>
  </div>
  
  <div class="stats-overview">
    <div class="overview-item">
      <div class="overview-number">{totalBeers}</div>
      <div class="overview-label">Piw przejrzanych</div>
    </div>
    <div class="overview-item liked">
      <div class="overview-number">{likedBeers.length}</div>
      <div class="overview-label">❤️ Polubionych</div>
    </div>
    <div class="overview-item disliked">
      <div class="overview-number">{dislikedBeers.length}</div>
      <div class="overview-label">❌ Odrzuconych</div>
    </div>
  </div>

  {#if likedBeers.length > 0}
    <div class="beer-section">
      <h3>❤️ Twoje ulubione piwa</h3>
      <div class="beer-list">
        {#each likedBeers as beer}
          <div class="beer-item liked">
            <div class="beer-info">
              <strong>{beer.name}</strong>
              <span class="beer-type">{beer.type}</span>
            </div>
            <div class="beer-stats-mini">
              <span>🍯 {beer.sweetness}/10</span>
              <span>🌿 {beer.bitterness}/10</span>
              <span>🍺 {beer.alcohol}%</span>
            </div>
          </div>
        {/each}
      </div>
    </div>
  {/if}

  {#if dislikedBeers.length > 0}
    <div class="beer-section">
      <h3>❌ Piwa które odrzuciłeś</h3>
      <div class="beer-list">
        {#each dislikedBeers as beer}
          <div class="beer-item disliked">
            <div class="beer-info">
              <strong>{beer.name}</strong>
              <span class="beer-type">{beer.type}</span>
            </div>
            <div class="beer-stats-mini">
              <span>🍯 {beer.sweetness}/10</span>
              <span>🌿 {beer.bitterness}/10</span>
              <span>🍺 {beer.alcohol}%</span>
            </div>
          </div>
        {/each}
      </div>
    </div>
  {/if}

  <div class="final-actions">
    <button class="menu-btn primary" onclick={onRestart}>
      Przejrzyj ponownie
    </button>
    <button class="menu-btn reset" onclick={onReset}>
      Wyczyść wszystko
    </button>
  </div>
</div>

<style>
  .stats-card {
    background: white;
    border-radius: 20px;
    padding: 20px;
    margin-top: 20px;
    box-shadow: 0 8px 30px rgba(0, 0, 0, 0.15);
    max-width: 100%;
    width: 100%;
    box-sizing: border-box;
  }

  .stats-header {
    text-align: center;
    margin-bottom: 25px;
  }

  .stats-header p {
    color: #666;
    margin: 0;
    font-size: 1em;
  }

  .stats-overview {
    display: flex;
    justify-content: space-between;
    margin-bottom: 25px;
    gap: 8px;
    flex-wrap: wrap;
  }

  .overview-item {
    text-align: center;
    flex: 1;
    min-width: 0;
    padding: 12px 8px;
    border-radius: 12px;
    background: #f8f9fa;
    box-sizing: border-box;
  }

  .overview-item.liked {
    background: linear-gradient(135deg, #e8f5e8, #d4edda);
    border: 2px solid #c3e6cb;
  }

  .overview-item.disliked {
    background: linear-gradient(135deg, #fdeaea, #f8d7da);
    border: 2px solid #f5c6cb;
  }

  .overview-number {
    font-size: 2em;
    font-weight: bold;
    color: #333;
    margin-bottom: 4px;
    line-height: 1;
  }

  .overview-label {
    font-size: 0.75em;
    color: #666;
    font-weight: bold;
    line-height: 1.2;
    word-break: break-word;
  }

  .beer-section {
    margin: 20px 0;
  }

  .beer-section h3 {
    color: #333;
    margin: 0 0 15px 0;
    font-size: 1.2em;
    text-align: center;
  }

  .beer-list {
    display: flex;
    flex-direction: column;
    gap: 10px;
  }

  .beer-item {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 12px;
    border-radius: 10px;
    border-left: 4px solid;
  }

  .beer-item.liked {
    background: #f8fff8;
    border-left-color: #28a745;
  }

  .beer-item.disliked {
    background: #fff8f8;
    border-left-color: #dc3545;
  }

  .beer-info {
    display: flex;
    flex-direction: column;
    align-items: flex-start;
    flex: 1;
  }

  .beer-info strong {
    color: #333;
    font-size: 1em;
    margin-bottom: 2px;
  }

  .beer-type {
    color: #ff3e00;
    font-size: 0.8em;
    text-transform: uppercase;
    font-weight: bold;
  }

  .beer-stats-mini {
    display: flex;
    gap: 6px;
    font-size: 0.75em;
    color: #666;
    flex-shrink: 0;
  }

  .beer-stats-mini span {
    background: rgba(0, 0, 0, 0.05);
    padding: 2px 4px;
    border-radius: 6px;
    white-space: nowrap;
  }

  .final-actions {
    display: flex;
    gap: 12px;
    justify-content: center;
    margin-top: 25px;
  }

  .menu-btn {
    background: linear-gradient(135deg, #2196F3, #1976D2);
    color: white;
    border: none;
    padding: 12px 20px;
    border-radius: 20px;
    font-size: 0.9em;
    font-weight: bold;
    cursor: pointer;
    transition: all 0.3s ease;
    flex: 1;
    max-width: 180px;
  }

  .menu-btn:hover {
    transform: translateY(-2px);
    box-shadow: 0 4px 15px rgba(33, 150, 243, 0.3);
  }

  .menu-btn.primary {
    background: linear-gradient(135deg, #28a745, #20c997);
  }

  .menu-btn.primary:hover {
    box-shadow: 0 4px 15px rgba(40, 167, 69, 0.3);
  }

  .menu-btn.reset {
    background: linear-gradient(135deg, #FF9800, #F57C00);
  }

  .menu-btn.reset:hover {
    box-shadow: 0 4px 15px rgba(255, 152, 0, 0.3);
  }

  /* MOBILE NOT TESTED */
  @media (max-width: 480px) {
    .stats-card {
      padding: 15px;
      margin-top: 10px;
    }
    
    .stats-overview {
      flex-direction: column;
      gap: 10px;
    }
    
    .overview-item {
      padding: 15px;
    }
    
    .overview-number {
      font-size: 2.2em;
    }
    
    .overview-label {
      font-size: 0.85em;
    }
    
    .beer-item {
      flex-direction: column;
      align-items: flex-start;
      gap: 8px;
    }
    
    .beer-stats-mini {
      align-self: stretch;
      justify-content: space-around;
    }
    
    .final-actions {
      flex-direction: column;
      gap: 10px;
    }
    
    .menu-btn {
      max-width: none;
    }
  }

  @media (max-width: 350px) {
    .stats-overview {
      gap: 8px;
    }
    
    .overview-item {
      padding: 10px 6px;
    }
    
    .overview-number {
      font-size: 1.8em;
    }
    
    .overview-label {
      font-size: 0.7em;
    }
  }
</style>