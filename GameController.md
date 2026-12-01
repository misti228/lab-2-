using System.Collections;
using UnityEngine;

/// Режим «человек против ИИ». Повесьте на пустой GameObject — больше ничего не нужно
public class GameController : MonoBehaviour
{
    TicTacToeState state;
    MinimaxAI ai;
    Player humanPlayer = Player.X;
    bool aiThinking;
    string info = "";

    GUIStyle cellStyle, labelStyle;

    void Start() { NewGame(true); }

    void NewGame(bool humanFirst)
    {
        StopAllCoroutines();
        aiThinking = false;
        state = new TicTacToeState();               // X всегда ходит первым
        humanPlayer = humanFirst ? Player.X : Player.O;
        ai = new MinimaxAI(humanFirst ? Player.O : Player.X);
        info = "";
        if (!humanFirst) StartCoroutine(AIMove());
    }

    bool IsHumanTurn() { return !state.IsTerminal() && !aiThinking && state.Current == humanPlayer; }

    void HumanMove(int cell)
    {
        state = state.ApplyMove(cell);
        if (!state.IsTerminal()) StartCoroutine(AIMove());
    }

    IEnumerator AIMove()
    {
        aiThinking = true;
        yield return new WaitForSeconds(0.3f); // небольшая пауза, чтобы было видно «думает»

        int move = ai.GetBestMove(state);

        // Информация для отчёта: оценка каждого хода
        string s = "Оценки ходов ИИ (клетка: score):\n";
        for (int i = 0; i < 9; i++)
            if (ai.WasEvaluated(i)) s += $"  {i}: {ai.LastMoveScores[i]}\n";
        s += $"Выбран ход: {move}, просмотрено узлов: {ai.NodesVisited}";
        info = s;
        Debug.Log(s);

        state = state.ApplyMove(move);
        aiThinking = false;
    }

    string StatusText()
    {
        Player w = state.GetWinner();
        if (w == humanPlayer) return "Ты гей";
        if (w != Player.None) return "ИИ победил!";
        if (state.IsBoardFull()) return "Ничья!";
        return aiThinking ? "ИИ думает..." : "Ваш ход (" + humanPlayer + ")";
    }

    void OnGUI()
    {
        if (cellStyle == null)
        {
            cellStyle = new GUIStyle(GUI.skin.button) { fontSize = 48, fontStyle = FontStyle.Bold };
            labelStyle = new GUIStyle(GUI.skin.label) { fontSize = 20 };
        }

        const float size = 110, ox = 40, oy = 80;
        GUI.Label(new Rect(ox, 20, 400, 40), StatusText(), labelStyle);

        for (int i = 0; i < 9; i++)
        {
            var r = new Rect(ox + (i % 3) * size, oy + (i / 3) * size, size, size);
            string t = state.Cells[i] == Player.None ? "" : state.Cells[i].ToString();
            if (GUI.Button(r, t, cellStyle) && IsHumanTurn() && state.Cells[i] == Player.None)
                HumanMove(i);
        }

        float by = oy + 3 * size + 20;
        if (GUI.Button(new Rect(ox, by, 160, 40), "Я хожу первым")) NewGame(true);
        if (GUI.Button(new Rect(ox + 170, by, 160, 40), "ИИ ходит первым")) NewGame(false);

        GUI.Label(new Rect(ox + 360, oy, 400, 300), info);
    }
}
