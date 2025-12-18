import javax.swing.*;
import java.awt.*;

public class LayoutDemo1 extends JFrame {
    
    public LayoutDemo1() {
        setTitle("Демонстрация менеджеров компоновки");
        setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
        setSize(600, 400);
        setLocationRelativeTo(null);
        
        
        setLayout(new BorderLayout(10, 10)); // Горизонтальные и вертикальные отступы
        
       
        
        
        JPanel northPanel = new JPanel();
        northPanel.setBackground(Color.RED);
        northPanel.add(new JLabel("СЕВЕР (North)"));
        add(northPanel, BorderLayout.NORTH);
        
        
        JPanel southPanel = new JPanel();
        southPanel.setBackground(Color.GREEN);
        southPanel.add(new JLabel("ЮГ (South)"));
        add(southPanel, BorderLayout.SOUTH);
        
        
        JPanel westPanel = new JPanel();
        westPanel.setBackground(Color.YELLOW);
        westPanel.add(new JLabel("ЗАПАД (West)"));
        add(westPanel, BorderLayout.WEST);
        
        
        JPanel eastPanel = new JPanel();
        eastPanel.setBackground(Color.CYAN);
        eastPanel.add(new JLabel("ВОСТОК (East)"));
        add(eastPanel, BorderLayout.EAST);
        
       
        JPanel centerPanel = new JPanel();
        centerPanel.setBackground(Color.LIGHT_GRAY);
        
        
        centerPanel.setLayout(new FlowLayout(FlowLayout.CENTER, 10, 10));
        
       
        centerPanel.add(new JLabel("ЦЕНТР с FlowLayout:"));
        centerPanel.add(new JButton("Кнопка 1"));
        centerPanel.add(new JButton("Кнопка 2"));
        centerPanel.add(new JButton("Кнопка 3"));
        centerPanel.add(new JButton("Кнопка 4"));
        centerPanel.add(new JButton("Кнопка 5"));
        
        
        centerPanel.add(new JTextField(15));
        
       
        centerPanel.add(new JCheckBox("Опция 1"));
        centerPanel.add(new JCheckBox("Опция 2"));
        
        add(centerPanel, BorderLayout.CENTER);
        
        setVisible(true);
    }
    
    public static void main(String[] args) {
        SwingUtilities.invokeLater(() -> new LayoutDemo1());
    }
}
