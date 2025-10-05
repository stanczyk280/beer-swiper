<script>
  let { onLike, onDislike } = $props();
  
  function handleLike() {
    onLike?.();
  }
  
  function handleDislike() {
    onDislike?.();
  }
</script>

<div class="action-buttons">
  <button class="dislike-btn" onclick={handleDislike}>
    Nie mój styl
  </button>
  <button class="like-btn" onclick={handleLike}>
    Brzmi dobrze!
  </button>
</div>

<style>
  .action-buttons {
    display: flex;
    gap: 20px;
    justify-content: center;
    margin-top: 30px;
  }

  .like-btn, .dislike-btn {
    width: 150px;
    height: 50px;
    padding: 0;
    
    border: none;
    border-radius: 25px;
    font-size: 1em;
    font-weight: bold;
    cursor: pointer;
    transition: all 0.3s ease;
    
    display: flex;
    align-items: center;
    justify-content: center;
    text-align: center;
    
    white-space: nowrap;
    overflow: hidden;
    text-overflow: ellipsis;
  }

  .like-btn {
    background: linear-gradient(135deg, #4CAF50, #45a049);
    color: white;
    box-shadow: 0 4px 15px rgba(76, 175, 80, 0.3);
  }

  .like-btn:hover {
    transform: translateY(-2px);
    box-shadow: 0 6px 20px rgba(76, 175, 80, 0.4);
  }

  .dislike-btn {
    background: linear-gradient(135deg, #f44336, #da190b);
    color: white;
    box-shadow: 0 4px 15px rgba(244, 67, 54, 0.3);
  }

  .dislike-btn:hover {
    transform: translateY(-2px);
    box-shadow: 0 6px 20px rgba(244, 67, 54, 0.4);
  }

  .like-btn:active, .dislike-btn:active {
    transform: translateY(0);
  }
</style>