using UnityEngine;

///ИИ на основе алгоритма Minimax (полный перебор дерева игры)
public class MinimaxAI
{
    public Player AIPlayer;
    public Player HumanPlayer;

    // Статистика для отчёта / отладки
    public int NodesVisited;
    public int[] LastMoveScores = new int[9]; // оценка каждого хода на корне
    const int NotEvaluated = int.MinValue;

    public MinimaxAI(Player ai)
    {
        AIPlayer = ai;
        HumanPlayer = ai == Player.X ? Player.O : Player.X;
    }

    /// <summary>
    /// Оценка терминального состояния:
    /// победа ИИ: +10, победа человека: -10, ничья: 0.
    /// </summary>
    public int Evaluate(TicTacToeState state)
    {
        Player w = state.GetWinner();
        if (w == AIPlayer) return 10;
        if (w == HumanPlayer) return -10;
        return 0;
    }

    /// Выбор лучшего хода для текущей позиции (ходит ИИ)
    public int GetBestMove(TicTacToeState state)
    {
        NodesVisited = 0;
        for (int i = 0; i < 9; i++) LastMoveScores[i] = NotEvaluated;

        int bestScore = int.MinValue;
        int bestMove = -1;

        foreach (int move in state.GetLegalMoves())
        {
            // После хода ИИ очередь соперника -> is_maximizing = false
            int score = Minimax(state.ApplyMove(move), 1, false);
            LastMoveScores[move] = score;

            if (score > bestScore)
            {
                bestScore = score;
                bestMove = move;
            }
        }
        return bestMove;
    }

    /// Рекурсивный Minimax.
    /// isMaximizing = true  -> ходит ИИ (берём максимум),
    /// isMaximizing = false -> ходит человек (берём минимум).
    /// depth нужен, чтобы ИИ предпочитал быструю победу и затягивал поражение.
    int Minimax(TicTacToeState state, int depth, bool isMaximizing)
    {
        NodesVisited++;

        if (state.IsTerminal())
        {
            int e = Evaluate(state);
            if (e > 0) return e - depth; // чем быстрее победа, тем лучше
            if (e < 0) return e + depth; // чем позже поражение, тем лучше
            return 0;
        }

        if (isMaximizing)
        {
            int best = int.MinValue;
            foreach (int move in state.GetLegalMoves())
                best = Mathf.Max(best, Minimax(state.ApplyMove(move), depth + 1, false));
            return best;
        }
        else
        {
            int best = int.MaxValue;
            foreach (int move in state.GetLegalMoves())
                best = Mathf.Min(best, Minimax(state.ApplyMove(move), depth + 1, true));
            return best;
        }
    }

    public bool WasEvaluated(int move) { return LastMoveScores[move] != NotEvaluated; }
}
