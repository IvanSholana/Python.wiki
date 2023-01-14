INI PROGRAM

``````Java
package TicTacToe;

import FlappyBird2.Game;

import javax.swing.*;
import java.awt.*;
import java.awt.event.ActionEvent;
import java.awt.event.ActionListener;
import java.util.Random;

class TicTacToeGame extends JFrame implements ActionListener {

    // PANEL
    JPanel ButtonPanel = new JPanel();
    JPanel ScorePanel = new JPanel();
    JPanel TittlePanel = new JPanel();
    JPanel ButtonPanel2 = new JPanel();
    // LABEL
    JLabel TittleLabel = new JLabel();
    JLabel CommandText = new JLabel();
    JLabel ScoresX = new JLabel();
    JLabel ScoresY = new JLabel();
    // BUTTON
    JButton[] Buttons = new JButton[9];
    JButton[] PlayerButton = new JButton[2];
    // GAMES COMPONENT
    private boolean GameStart = false;
    private String Turn;
    Random random = new Random();
    private int PCTurn;
    private int ScoreX = 0;
    private int ScoreY = 0;
    private String CharPlayer,CharPC;
    private int answer = -1;

    TicTacToeGame() {
        this.setSize(400, 600);
        this.setVisible(true);
        this.setResizable(false);
        this.setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
        this.setLayout(null);
        this.setTitle("Tic Tac Toe");
        this.setLocationRelativeTo(null);

        // BUTTON PANEL
        ButtonPanel.setLayout(new GridLayout(3, 3));
        ButtonPanel.setBackground(Color.darkGray);
        ButtonPanel.setBounds(0, 170, 400, 400);
        ButtonPanel.setOpaque(true);

        for (int a = 0; a < Buttons.length; a++) {
            Buttons[a] = new JButton();
            ButtonPanel.add(Buttons[a]);
            Buttons[a].setFont(new Font("Tahoma", Font.BOLD, 50));
            Buttons[a].setForeground(Color.GREEN);
            Buttons[a].setFocusable(false);
            Buttons[a].addActionListener(this);
        }
        this.add(ButtonPanel);

        // TITTLE TEXT
        TittleLabel.setForeground(Color.GREEN);
        TittleLabel.setText("TIC TAC TOE");
        TittleLabel.setFont(new Font("TAHOMA", Font.BOLD, 50));
        TittleLabel.setHorizontalAlignment(JLabel.CENTER);
        TittleLabel.setVerticalAlignment(JLabel.CENTER);
        // COMAND TEXT
        CommandText.setText("PILIH PEMAIN PERTAMA");
        CommandText.setFont(new Font("TAHOMA", Font.BOLD, 20));
        CommandText.setForeground(Color.WHITE);
        CommandText.setHorizontalAlignment(JLabel.CENTER);
        CommandText.setVerticalAlignment(JLabel.CENTER);
        // TITTLE PANEL
        TittlePanel.setBounds(0, 0, this.getContentPane().getWidth(), 100);
        TittlePanel.setBackground(Color.BLACK);
        TittlePanel.setLayout(new GridLayout(2, 1));
        TittlePanel.add(TittleLabel);
        TittlePanel.add(CommandText);
        this.add(TittlePanel);
        // BUTTON PANEL 2
        ButtonPanel2.setBounds(this.getContentPane().getWidth() / 2 - 100, TittlePanel.getHeight() + 10, this.getContentPane().getWidth() / 2, 50);
        ButtonPanel2.setBackground(Color.white);
        ButtonPanel2.setLayout(new GridLayout(1, 2, 10, 5));
        // FIRST PLAYER BUTTON
        PlayerButton[0] = new JButton();
        PlayerButton[1] = new JButton();
        PlayerButton[0].setText("HUMAN");
        PlayerButton[1].setText("PC");
        PlayerButton[0].setFocusable(false);
        PlayerButton[1].setFocusable(false);
        PlayerButton[0].setFocusable(false);
        PlayerButton[0].addActionListener(this);
        PlayerButton[1].addActionListener(this);
        ButtonPanel2.add(PlayerButton[0]);
        ButtonPanel2.add(PlayerButton[1]);
        this.add(ButtonPanel2);
        // START GAME
        GameStart(false);
    }


    private void GameStart(boolean GameStart) {
        this.GameStart = GameStart;
        answer = -1;
        if (!GameStart) {
            for (int a = 0; a < Buttons.length; a++) {
                Buttons[a].setEnabled(false);
            }
        } else {
            for (int a = 0; a < Buttons.length; a++) {
                Buttons[a].setEnabled(true);
                }
            PilihCharacter();
        }
    }
private void PilihCharacter(){
    String[] massage = {"X","O"};
    int Character =  answer = JOptionPane.showOptionDialog(null,"Pilih Karaktermu","Confirm",JOptionPane.YES_NO_CANCEL_OPTION,JOptionPane.INFORMATION_MESSAGE,null,massage,0);
    if(Character == 0){
        CharPlayer = "X";
        CharPC = "O";
    }else if(Character == 1){
        CharPlayer = "O";
        CharPC = "X";
    }
}
    @Override
    public void actionPerformed(ActionEvent e) {
        if (e.getSource() == PlayerButton[0]) {
            GameStart(true);
            Turn = "HUMAN";
        } else if (e.getSource() == PlayerButton[1]) {
            GameStart(true);
            Turn = "PC";
        }
        if (Turn.equals("HUMAN")) {
            HumanFirst(e);
        } else if (Turn.equals("PC")) {
            PCFirst(e,1);
        }
        repaint();
    }

    private void HumanFirst(ActionEvent e) {
        check();
        CHECKSERI();
        for (int a = 0; a < Buttons.length; a++) {
            if (e.getSource() == Buttons[a]) {
                if (Buttons[a].getText() == "") {
                    Buttons[a].setForeground(Color.GREEN);
                    Buttons[a].setText(CharPlayer);
                    answer = -1;
                    // PC TURN
                    check();
                    if (CHECKSERI() < 9 && answer != 0) {
                        PCTurn = random.nextInt(9);
                        while (Buttons[PCTurn].getText() != "") {
                            PCTurn = random.nextInt(9);
                        }
                        Buttons[PCTurn].setForeground(Color.BLUE);
                        Buttons[PCTurn].setText(CharPC);
                    }
                }
            }
            answer = -1;
        }
    }

    private void PCFirst(ActionEvent e, int i) {
        check();
        CHECKSERI();
        if (CHECKSERI() < 1) {
            PCTurn = random.nextInt(9);
            while (Buttons[PCTurn].getText() != "") {
                PCTurn = random.nextInt(9);
            }
            Buttons[PCTurn].setForeground(Color.BLUE);
            Buttons[PCTurn].setText(CharPC);
        }
        for (int a = 0; a < Buttons.length; a++) {
            if (e.getSource() == Buttons[a] && answer != 0) {
                if (Buttons[a].getText() == "") {
                    Buttons[a].setForeground(Color.GREEN);
                    Buttons[a].setText(CharPlayer);
                    // PC TURN
                    check();
                    CHECKSERI();
                    if (CHECKSERI() < 9) {
                        PCTurn = random.nextInt(9);
                        while (Buttons[PCTurn].getText() != "") {
                            PCTurn = random.nextInt(9);
                        }
                        Buttons[PCTurn].setForeground(Color.BLUE);
                        Buttons[PCTurn].setText(CharPC);
                    }
                    CHECKSERI();
                }
            }
        }
        answer = -1;
    }

    public void check() {
        if (Buttons[0].getText() == "X" && Buttons[1].getText() == "X" && Buttons[2].getText() == "X") {
            xWins(0, 1, 2);
        }
        if (Buttons[3].getText() == "X" && Buttons[4].getText() == "X" && Buttons[5].getText() == "X") {
            xWins(3, 4, 5);
        }
        if (Buttons[6].getText() == "X" && Buttons[7].getText() == "X" && Buttons[8].getText() == "X") {
            xWins(6, 7, 8);
        }
        if (Buttons[0].getText() == "X" && Buttons[3].getText() == "X" && Buttons[6].getText() == "X") {
            xWins(0, 3, 6);
        }
        if (Buttons[1].getText() == "X" && Buttons[4].getText() == "X" && Buttons[7].getText() == "X") {
            xWins(1, 4, 7);
        }
        if (Buttons[2].getText() == "X" && Buttons[5].getText() == "X" && Buttons[8].getText() == "X") {
            xWins(2, 5, 8);
        }
        if (Buttons[0].getText() == "X" && Buttons[4].getText() == "X" && Buttons[8].getText() == "X") {
            xWins(0, 4, 8);
        }
        if (Buttons[2].getText() == "X" && Buttons[4].getText() == "X" && Buttons[6].getText() == "X") {
            xWins(2, 4, 6);
        }

        // O WINS
        if (Buttons[0].getText() == "O" && Buttons[1].getText() == "O" && Buttons[2].getText() == "O") {
            oWins(0, 1, 2);
        }
        if (Buttons[3].getText() == "O" && Buttons[4].getText() == "O" && Buttons[5].getText() == "O") {
            oWins(3, 4, 5);
        }
        if (Buttons[6].getText() == "O" && Buttons[7].getText() == "O" && Buttons[8].getText() == "O") {
            oWins(6, 7, 8);
        }
        if (Buttons[0].getText() == "O" && Buttons[3].getText() == "O" && Buttons[6].getText() == "O") {
            oWins(0, 3, 6);
        }
        if (Buttons[1].getText() == "O" && Buttons[4].getText() == "O" && Buttons[7].getText() == "O") {
            oWins(1, 4, 7);
        }
        if (Buttons[2].getText() == "O" && Buttons[5].getText() == "O" && Buttons[8].getText() == "O") {
            oWins(2, 5, 8);
        }
        if (Buttons[0].getText() == "O" && Buttons[4].getText() == "O" && Buttons[8].getText() == "O") {
            oWins(0, 4, 8);
        }
        if (Buttons[2].getText() == "O" && Buttons[4].getText() == "O" && Buttons[6].getText() == "O") {
            oWins(2, 4, 6);
        }
    }

    public void xWins(int a, int b, int c) {
        ScoreX++;
        Buttons[a].setBackground(Color.GREEN);
        Buttons[b].setBackground(Color.GREEN);
        Buttons[c].setBackground(Color.GREEN);
        for (int x = 0; x < 9; x++) {
            Buttons[x].setEnabled(false);
        }
        Reset(1);
    }

    public void oWins(int a, int b, int c) {
        ScoreY++;
        Buttons[a].setBackground(Color.GREEN);
        Buttons[b].setBackground(Color.GREEN);
        Buttons[c].setBackground(Color.GREEN);
        for (int x = 0; x < 9; x++) {
            Buttons[x].setEnabled(false);
        }
        Reset(2);
    }
    private int CHECKSERI() {
        int seri = 0;
        for (int a = 0; a < 9; a++) {
            if (Buttons[a].getText() != "") {
                seri++;
            }
        }
        if (seri == 9) {
            for (int a = 0; a < Buttons.length; a++) {
                Buttons[a].setEnabled(false);
            }
            Reset(3);
        }
        return seri;
    }
    private void Reset(int Kondisi){
        if(Kondisi == 1){
            answer = JOptionPane.showConfirmDialog(null,"X MENANG, Main lagi?","Confirm",JOptionPane.YES_NO_CANCEL_OPTION);
        }else if(Kondisi == 2){
            answer = JOptionPane.showConfirmDialog(null,"O MENANG, Main lagi?","Confirm",JOptionPane.YES_NO_CANCEL_OPTION);
        }else if(Kondisi == 3){
            answer = JOptionPane.showConfirmDialog(null,"SERI, Main lagi?","Confirm",JOptionPane.YES_NO_CANCEL_OPTION);
        }
        if(answer == 0){
            for(int x = 0; x < 9; x++){
                Buttons[x].setEnabled(true);
                Buttons[x].setText("");
                Buttons[x].setBackground(Color.WHITE);
            }
            PlayerButton[0].setEnabled(true);
            PlayerButton[1].setEnabled(true);
            PilihCharacter();
        }else {
            for(int x = 0; x < 9; x++){
                Buttons[x].setText("");
                Buttons[x].setBackground(Color.LIGHT_GRAY);
            }
            PlayerButton[0].setEnabled(false);
            PlayerButton[1].setEnabled(false);
        }
    }
}


public class QuizzPBO {
    public static void main(String[] args) {
        TicTacToeGame Game = new TicTacToeGame();
    }
}

``````