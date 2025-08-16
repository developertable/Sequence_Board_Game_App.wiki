# Technical Documentation 🛠️

## 🏗️ **Architecture Overview**

### **Design Pattern: Model-View-Controller (MVC)**

┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│     MODEL       │    │      VIEW       │    │   CONTROLLER    │
│                 │    │                 │    │                 │
│ • Board.java    │◄──►│SequenceGameGUI  │◄──►│ GameController  │
│ • Player.java   │    │ • GUI Components│    │ • Game Logic    │
│ • Card.java     │    │ • Event Handling│    │ • Turn Management│
│ • Deck.java     │    │ • Visual Updates│    │ • Rule Validation│
└─────────────────┘    └─────────────────┘    └─────────────────┘

### **Core Components**

## 📁 **Class Structure**

### **Game Logic Classes**

#### **Board.java** - Game Board Management
```java
public class Board {
    // Core Responsibilities:
    // • 10x10 game board representation
    // • Sequence detection algorithms
    // • Chip placement validation
    // • Rule enforcement
    
    Key Methods:
    - placeChip(int row, int col, int playerId)
    - countSequences(int playerId)
    - hasPlayerWon(int playerId)
    - isValidMove(Card card, int row, int col, int playerId)
}

Player.java - Player Data Management

public class Player {
    // Core Responsibilities:
    // • Hand management (7 cards)
    // • Player identification
    // • Card operations
    
    Key Methods:
    - addCard(Card card)
    - removeCard(Card card)
    - getHand()
}

Card.java & Deck.java - Card System

public class Card {
    // Represents individual playing cards
    // Handles Jack type identification
}

public class Deck {
    // Manages 2-deck system (104 cards)
    // Shuffling and drawing operations
}

User Interface Classes
SequenceGameGUI.java - Main Interface

public class SequenceGameGUI extends JFrame {
    // Core Responsibilities:
    // • Swing-based user interface
    // • Game board rendering
    // • User input handling
    // • Visual feedback and animations
    
    Key Components:
    - JPanel boardPanel (10x10 grid)
    - JButton[] handButtons (player hand)
    - JLabel statusLabel (game information)
    - Timer turnTimer (15-second limit)
}

AI System Classes
AIPlayer.java - Artificial Intelligence

public class AIPlayer {
    // Three difficulty levels with distinct strategies
    // Heuristic evaluation system
    // Move selection algorithms
    
    AI Levels:
    - EASY: 30% strategic, 70% random
    - MEDIUM: Full strategic evaluation
    - HARD: Advanced algorithms with lookahead
}

🎯 Key Algorithms
Sequence Detection Algorithm

// Checks all four directions from each position
private List<List<int[]>> findAllValidSequences(int playerId) {
    int[][] directions = {
        {0, 1},   // horizontal
        {1, 0},   // vertical  
        {1, 1},   // diagonal down-right
        {1, -1}   // diagonal down-left
    };
    
    // For each position and direction:
    // 1. Check if 5 consecutive chips form sequence
    // 2. Validate sequence doesn't extend beyond 5
    // 3. Handle corner spaces as wild
    // 4. Ensure sequences can share max 1 chip
}

AI Move Evaluation

// Heuristic scoring system
private int evaluateMove(Board board, AIMove move, Player ai, Player human) {
    int score = 0;
    
    // Priority 1: Winning moves
    if (wouldWinGame(move)) score += 100000;
    
    // Priority 2: Block opponent wins  
    if (wouldBlockOpponentWin(move)) score += 50000;
    
    // Priority 3: Sequence progress
    score += evaluateSequenceProgress(move) * 1000;
    
    // Priority 4: Board position value
    score += evaluateBoardPosition(move) * 100;
    
    return score;
}

🎨 GUI Implementation
Board Rendering

GridLayout (10x10) for game board
Custom JPanel cells with click handlers
Dynamic color coding for chips and sequences
Visual highlighting for valid moves

Game State Visualization

// Color scheme for different game states
PLAYER1_COLOR = Color(0xf7b173);           // Orange
PLAYER2_COLOR = Color(0x90d9f4);           // Blue  
PLAYER1_SEQUENCE_COLOR = Color(0xfc7d56);  // Coral
PLAYER2_SEQUENCE_COLOR = Color(0x1fbbf5);  // Bright Blue
CORNER_COLOR = Color.YELLOW;               // Free spaces

Event Handling

Mouse click detection for cell selection
Card selection highlighting with green borders
Turn timer countdown with visual warnings
Real-time game state updates

🔄 Game Flow Control
Turn Management

Player Selection - Human or AI turn determination
Input Validation - Legal move verification
Board Updates - Chip placement and visual refresh
Win Condition Check - Sequence detection and game end
AI Response - Automated opponent moves with thinking delay

Timer System
// 15-second turn timer implementation
private Timer turnTimer;
private int timeLeft = TURN_TIME_SECONDS;

private void startTurnTimer() {
    turnTimer = new Timer(1000, e -> {
        timeLeft--;
        updateTimerDisplay();
        if (timeLeft <= 0) handleTimeOut();
    });
}

📊 Performance Considerations
Optimization Techniques

Efficient sequence detection - O(1) for most operations
Smart AI pruning - Reduced search space for better performance
Lazy evaluation - Calculate complex scores only when needed
Memory management - Proper disposal of GUI components

Scalability Features

Modular design - Easy to add new AI levels
Configurable parameters - Timer duration, board size adaptable
Extension points - Plugin architecture for new game modes

This technical foundation enables robust, maintainable, and extensible gameplay!
---

## **Page 4: AI Implementation**

**Create a new page titled:** `AI-Implementation`

```markdown
# AI Implementation Guide 🤖

## 🧠 **AI Architecture Overview**

The Sequence Board Game AI uses a **heuristic evaluation system** with three distinct difficulty levels, each implementing different strategic approaches and thinking patterns.

## 🎯 **Difficulty Levels**

### 🤖 **Suppandi (Easy AI)**
**Philosophy:** "Sometimes smart, mostly random"

```java
Strategy Breakdown:
- 30% Strategic Moves - Basic winning/blocking
- 70% Random Moves - Unpredictable gameplay
- Thinking Time: ~500ms
- Target Audience: Beginners learning the game

Decision Making:

Random chance check (70% probability)
If strategic mode triggered:

Check for immediate wins
Check for obvious blocks
Look for sequence progress


Otherwise: Random valid move

🧠 Chacha Chaudhary (Medium AI)
Philosophy: "Smart tactical thinking with strategic evaluation”

Strategy Features:
- Full heuristic evaluation for every move
- Prioritized decision tree
- Defensive and offensive balance
- Thinking Time: ~1500ms
- Target Audience: Intermediate players

Evaluation Criteria:

Move Scoring System:
- Winning Move: +100,000 points
- Block Opponent Win: +50,000 points  
- Complete Sequence: +25,000 points
- Block Opponent Progress: +10,000 points
- Sequence Progress: +1,000 per step
- Board Position Value: +100 per advantage
- Corner Usage: +500 bonus

👑 Chanakya (Hard AI)
Philosophy: "Master strategist with advanced algorithms”

Advanced Features:
- All Medium AI capabilities
- Multiple sequence threat analysis
- Endgame optimization
- Tempo control evaluation
- Future position assessment
- Thinking Time: ~2500ms
- Target Audience: Expert players

Advanced Algorithms:

Multiple Threat Detection
Endgame Strategy Switching
Board Control Analysis
Opponent Pattern Recognition
Sacrifice Move Calculation

⚙️ Core AI Algorithms
Move Generation

private List<AIMove> getAllPossibleMoves(Board board, Player aiPlayer) {
    List<AIMove> moves = new ArrayList<>();
    
    for (Card card : aiPlayer.getHand()) {
        List<int[]> validPositions = board.getValidMoves(card, aiPlayer.getId());
        for (int[] pos : validPositions) {
            moves.add(new AIMove(card, pos[0], pos[1]));
        }
    }
    
    return moves;
}

Heuristic Evaluation Engine
Winning Move Detection

private boolean wouldWinGame(Board board, AIMove move, Player player) {
    // Simulate move and check if it creates 2nd sequence
    int currentSequences = board.countSequences(player.getId());
    
    if (currentSequences >= 1) {
        return wouldCreateWinningSequence(board, move.getRow(), move.getCol(), player.getId());
    }
    return false;
}

Sequence Progress Evaluation

private int countSequenceProgress(Board board, int row, int col, int playerId) {
    int maxProgress = 0;
    int[][] directions = {{0,1}, {1,0}, {1,1}, {1,-1}};
    
    for (int[] dir : directions) {
        int progress = 1; // This position
        
        // Count connected chips in both directions
        progress += countDirection(board, row, col, dir[0], dir[1], playerId);
        progress += countDirection(board, row, col, -dir[0], -dir[1], playerId);
        
        maxProgress = Math.max(maxProgress, progress);
    }
    
    return maxProgress;
}

Advanced Strategic Features (Hard AI)
Multiple Sequence Threat Analysis

private int countMultipleSequenceThreats(Board board, int row, int col, int playerId) {
    int threats = 0;
    int[][] directions = {{0,1}, {1,0}, {1,1}, {1,-1}};
    
    for (int[] dir : directions) {
        if (countSequenceProgress(board, row, col, playerId) >= 3) {
            threats++; // This direction creates a serious threat
        }
    }
    
    return threats; // Multiple threats = harder to defend
}

Endgame Strategy

private int evaluateEndgameStrategy(Board board, AIMove move, Player aiPlayer, Player humanPlayer) {
    int score = 0;
    
    // If AI has 1 sequence, prioritize quick win
    if (board.countSequences(aiPlayer.getId()) == 1) {
        if (wouldCompleteSequence(board, move, aiPlayer)) {
            score += 30000; // Very high priority
        }
        score += countMultipleSequenceThreats(board, move.getRow(), move.getCol(), aiPlayer.getId()) * 5000;
    }
    
    // If human has 1 sequence, focus on defense
    if (board.countSequences(humanPlayer.getId()) == 1) {
        if (wouldBlockHumanWin(board, move, humanPlayer)) {
            score += 40000; // Even higher priority
        }
    }
    
    return score;
}

Board Control Assessment

private int evaluateBoardControl(Board board, int row, int col, int playerId) {
    int control = 0;
    
    // Count controlled area around this position (5x5 region)
    for (int r = row - 2; r <= row + 2; r++) {
        for (int c = col - 2; c <= col + 2; c++) {
            if (isValidPosition(r, c)) {
                Integer chipOwner = board.getChipAt(r, c);
                if (chipOwner != null && chipOwner == playerId) {
                    control++; // More controlled area = better position
                }
            }
        }
    }
    
    return control;
}

🎮 AI Behavior Patterns
Decision-Making Flow

1. Generate All Possible Moves
   ↓
2. Evaluate Each Move with Heuristics  
   ↓
3. Apply Difficulty-Specific Modifications
   ↓
4. Select Best Move (or Random for Easy AI)
   ↓
5. Execute Move with Thinking Delay


Thinking Time Simulation

private int getAIThinkingTime() {
    switch (aiPlayer.getName()) {
        case "Suppandi": return 500;          // Quick decisions
        case "Chacha Chaudhary": return 1500; // Moderate thinking
        case "Chanakya": return 2500;         // Deep analysis
        default: return 1000;
    }
}

🔍 AI Debugging Features
Move Analysis Logging

// For development and tuning
private void logMoveAnalysis(AIMove move, int score) {
    System.out.println("AI Move Analysis:");
    System.out.println("Card: " + move.getCard());
    System.out.println("Position: (" + move.getRow() + "," + move.getCol() + ")");
    System.out.println("Score: " + score);
    System.out.println("Reasoning: " + getMoveReasoning(move, score));
}

Performance Metrics

Average thinking time per difficulty level
Win rate statistics against human players
Move quality assessment (strategic vs random)

🚀 AI Improvement Opportunities
Future Enhancements

Machine Learning Integration - Learn from human gameplay patterns
Opening Book - Predefined strong opening moves
Pattern Recognition - Identify and counter human strategies
Dynamic Difficulty - Adjust based on human skill level
Personality Traits - More distinct AI behaviors

Balancing Considerations

Easy AI: Should lose frequently but provide learning opportunities
Medium AI: Challenging but beatable with good strategy
Hard AI: Expert-level play that pushes human limits


The AI system provides engaging opponents that enhance the learning and competitive experience!

