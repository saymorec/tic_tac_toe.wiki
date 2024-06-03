## Game Logic Overview
This page explains the core game logic of the Tic Tac Toe game, including how player interactions are handled, how the game state is managed, and how the game board is rendered.

## Event Handling

#### Square Click Event
The `handleSquareClick` function handles player interactions when a square is clicked.

**Code Snippet:**
```javascript
function handleSquareClick(index) {
  if (boardState[index] !== '' || !gameActive) return;
  boardState[index] = currentPlayer;
  renderBoard();
  currentPlayer = currentPlayer === 'X' ? 'O' : 'X';
  checkGameStatus();
  if (gameActive) {
    setStatus(`Player ${currentPlayer}'s turn`);
  }
}
```

#### Explanation:

* Check if the square is already filled: If the square is not empty or the game is not active, the function exits.
* Update the board state: The current player's move is recorded.
* Render the updated board: The game board is re-rendered to reflect the move.
* Switch players: The current player is toggled between 'X' and 'O'.
* Check game status: The game checks if there is a winner or a tie.
* Update status message: If the game is still active, it sets the status message to indicate the next player's turn.


## Game Status Checks

#### Checking the Game Status
The `checkGameStatus` function determines if the game has been won or if it is a tie.

**Code Snippet:**

```javascript
 function checkGameStatus() {
  const prevPlayer = currentPlayer === 'X' ? 'O' : 'X'; // Get previous player
  if (checkWinner(prevPlayer)) {
    setStatus(`Player ${prevPlayer} wins!`);
    gameActive = false;
    return;
  }
  if (!boardState.includes('')) {
    setStatus(`It's a tie!`);
    gameActive = false;
    return;
  }
}
```

#### Explanation:

* Determine previous player: The function identifies the player who made the last move.
* Check for a winner: Calls `checkWinner` to see if the previous player has won.
* Handle win: If there's a winner, updates the status and sets `gameActive` to `false`.
* Check for tie: If no empty squares are left and there's no winner, declares a tie and sets `gameActive` to `false`.

## Checking for a Winner
The `checkWinner` function evaluates if a player has met any winning condition.

**Code Snippet:**
```javascript
function checkWinner(player) {
  const winningConditions = [
    [0, 1, 2], [3, 4, 5], [6, 7, 8], // Rows
    [0, 3, 6], [1, 4, 7], [2, 5, 8], // Columns
    [0, 4, 8], [2, 4, 6] // Diagonals
  ];
  return winningConditions.some(condition => condition.every(index => boardState[index] === player));
}
```

#### Explanation:

* Define winning conditions: Lists all possible winning combinations.
* Check conditions: Uses `some` and `every` to check if any winning combination is met by the given player.
* Return result: Returns `true` if a winning combination is found, otherwise `false`.


## Rendering the Game Board
#### Rendering Logic

The `renderBoard` function updates the game board in the DOM.

**Code Snippet:**

```javascript
function renderBoard() {
  const board = document.getElementById('board');
  board.innerHTML = '';
  boardState.forEach((value, index) => {
    const square = document.createElement('div');
    square.classList.add('square');
    square.textContent = value;
    if (value === 'X') {
      square.classList.add('selected_x');
    } else if (value === 'O') {
      square.classList.add('selected_o');
    }
    square.addEventListener('click', () => handleSquareClick(index));
    board.appendChild(square);
  });
}
```

#### Explanation:

* Get board element: Retrieves the board element from the DOM.
* Clear the board: Empties the board's current content.
* Populate board: Iterates through `boardState` to create and append squares, setting their content and classes.
* Add event listeners: Attaches a click event listener to each square.


## Game Status Updates
#### Setting the Status
The `setStatus` function updates the game status message.

**Code Snippet:**

```javascript
function setStatus(status) {
  const statusElement = document.getElementById('status');
  statusElement.textContent = status;
}
```

#### Explanation:

* Update status message: Sets the text content of the status element to the provided status message.

## Resetting the Game
#### Reset Logic

The `resetGame` function resets the game state to start a new game.

**Code Snippet:**

```javascript
function resetGame() {
  currentPlayer = 'X';
  gameActive = true;
  boardState = ['', '', '', '', '', '', '', '', ''];
  renderBoard();
  setStatus(`Player ${currentPlayer}'s turn`);
}
```

#### Explanation:

* Reset variables: Sets `currentPlayer` to 'X', `gameActive` to `true`, and clears `boardState`.
* Render `board`: Calls `renderBoard` to update the display.
* Set status: Updates the status message to indicate the first player's turn.


## Initialization
#### Initializing the Game

The game is initialized when the DOM is fully loaded.

**Code Snippet:**

```javascript
if (typeof document !== 'undefined') {
  document.addEventListener('DOMContentLoaded', function () {
    const resetButton = document.getElementById('resetButton');
    resetButton.addEventListener('click', resetGame);
    renderBoard();
  });
}
```

#### Explanation:

* Wait for DOMContentLoaded: Ensures the DOM is loaded before accessing elements.
* Setup reset button: Attaches an event listener to the reset button.
* Render initial board: Calls `renderBoard` to display the initial empty board.

## Exporting Functions for Testing
Functions are exported for unit testing purposes.

**Code Snippet:**
```javascript
if (typeof module !== 'undefined' && module.exports) {
  module.exports = {
    handleSquareClick,
    checkGameStatus,
    checkWinner,
    resetGame,
    setStatus,
    renderBoard,
    get boardState() { return boardState; },
    set boardState(state) { boardState = state; },
    get currentPlayer() { return currentPlayer; },
    set currentPlayer(player) { currentPlayer = player; },
    get gameActive() { return gameActive; },
    set gameActive(active) { gameActive = active; }
  };
}
```

#### Explanation:

* Export functions and state: Makes the core functions and game state accessible for testing.
* Use getters and setters: Allows controlled access to internal variables.

## Conclusion
This documentation covers the essential game logic of the Tic Tac Toe application. For any questions or further assistance, feel free to refer to other sections of this Wiki or reach out to the maintainers.

