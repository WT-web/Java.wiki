### _Welcome to the Java wiki!_
## _Java is an object-oriented programming language, not only to absorb the advantages of the C + + language, but also discard the C + + difficult to understand the concept of multiple inheritance, pointers, so the Java language has powerful and easy to use two features. As the representative of the static object-oriented programming language, the Java language realizes the object-oriented theory very well, and allows the programmer to carry on the complex programming with the elegant way of thinking. Java is simple, object-oriented, distributed, robust, secure, platform independent and portable, multi-threaded, dynamic and so on. Java can write desktop applications, Web applications, distributed systems, embedded system applications, and more._
# **hello Word：**
***

`
class Javahelloworld {
    public static void main(String args[]){
        System.out.println("hello world\n");
    }
}`
# **BASIC INPUT and output:**
***

`
import java.util.Scanner;
public class ScannerTest {
    public static void main(String[] args){
        Scanner scanner=new Scanner(System.in);
        System.out.print("Please enter a number");
        int a=scanner.nextInt();
        System.out.printf("%dAnd the square root of that is%d\n",a,a*a);
    }
}`
# 

# _Square of the number in the Java graphical interface:_

***
`import java.awt.*;
import java.awt.event.*;
import javax.swing.*;/**Contain JFrame*/
public class AppGraphInOut {
    public static  void main(String args[]){
        new AppFrame();
    }
}
 
class AppFrame extends  JFrame
{
    JTextField in=new JTextField(10);
    JButton btn=new JButton("Square it");
    JLabel out=new JLabel("The label used to display the square result");
    public AppFrame()
    {
        setLayout(new FlowLayout());
        getContentPane().add(in);
        getContentPane().add(btn);
        getContentPane().add(out);
        btn.addActionListener(new BtnActionAdapter());
        setSize(400,100);
        setDefaultCloseOperation(DISPOSE_ON_CLOSE);
        setVisible(true);
    }
 
    class BtnActionAdapter implements ActionListener
    {
        public void actionPerformed(ActionEvent e)
        {
            String s=in.getText();
            double d=Double.parseDouble(s);
            double sq=d*d;
            out.setText(d+"And the square root of that is："+sq);
        }
    }
}
`
#_ **Java Bit Operation:**_
`public class BitwiseOperators {
    public static  void main(String args[]){
        int a=0b1100;
        int b=0b1010;
        print("a    ",a);
        print("b    ",b);
        print("a&b  ",a&b);
        print("a|b  ",a|b);
        print("a^b  ",a^b);
        print("~a   ",~a);
        print("a<<2 ",a<<2);
        print("a>>2 ",a>>2);
        print("a>>>2    ",a>>>2);
    }
    static void print(String prefix,int n){
        String s=Integer.toBinaryString(n);
        while(s.length()<4)s="0"+s;
        System.out.print(prefix+" "+s+"\n");
    }
}
`
![Output result](https://img-blog.csdn.net/20180825142823967?watermark/2/text/aHR0cHM6Ly9ibG9nLmNzZG4ubmV0L3NhbG1vbndpbGxpYW0=/font/5a6L5L2T/fontsize/400/fill/I0JBQkFCMA==/dissolve/70)
# _**Concentric circles:**_
`import java.awt.*;
import javax.swing.*;
 
public class Circle99Frame extends JFrame {
    public static void main(String args[])
    {
        JFrame frame=new Circle99Frame();
        frame.setDefaultCloseOperation(DISPOSE_ON_CLOSE);
        frame.setSize(600,600);
        frame.setVisible(true);
    }
    public void paint(  Graphics g)
    {
        g.drawString("circle 99",20,20);
        int x0=getSize().width/2;
        int y0=getSize().height/2;
        for(int r=0;r<getSize().height/2;r+=10)
        {
            g.setColor(getRandomColor());
            g.drawOval(x0-r,y0-r,r*2,r*2);
        }
    }
    Color getRandomColor()
    {
        return new Color(
                (int)(Math.random()*255),//randomItself only produces decimals between (0 ~ 1) ，
                (int)(Math.random()*255),
                (int)(Math.random()*255)
        );
    }
}`
#**_ The following is a common and crude login interface. This program is a combination of the two classes. First Look at the code:_**
 
import javax.swing.JFrame;
 
import javax.swing.JPanel;
 
public class DemoFrame extends JFrame{
 
    public DemoFrame(DemoPanel panel)
 
    {
 
        this.setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
 
        this.setSize(300, 200);
 
        this.setTitle("Frame Demo");
 
        this.add(panel);
 
        this.setResizable(false);
 
        this.setVisible(true);
 
    }
 
 
 
    public static void main(String[] args)
 
    {
 
        DemoPanel panel = new DemoPanel();
 
        DemoFrame Frame = new DemoFrame(panel);
 
    }
 
}  
import java.awt.GridLayout;
 
 
 
import javax.swing.JButton;
 
import javax.swing.JLabel;
 
import javax.swing.JPanel;
 
import javax.swing.JPasswordField;
 
import javax.swing.JTextField;
 
 
 
public class DemoPanel extends JPanel{
 
 
 
    private JLabel labelUser, labelPassWd;            //标签      用户名，密码
 
    private JButton buttonLogin, buttonReset;         //按钮      登录，重置
 
    private JTextField textFieldUserName;             //文本框  用户名输入
 
    private JPasswordField passWdField;               //密码框  密码输入
 
    private JPanel panelUserName;
 
    private JPanel panelPassWd;
 
    private JPanel panelLoginButton;
 
 
 
    public DemoPanel(){
 
        this.labelUser = new JLabel("用户名");
 
        this.labelPassWd = new JLabel("密    码");
 
        this.buttonLogin = new JButton("登录");
 
        this.buttonReset = new JButton("重置");
 
        this.textFieldUserName = new JTextField(10);
 
        this.passWdField = new JPasswordField(10);
 
        this.panelPassWd = new JPanel();
 
        this.panelUserName = new JPanel();
 
        this.panelLoginButton = new JPanel();
 
 
 
        this.setLayout(new GridLayout(3, 1));  //网格式布局
 
 
 
        this.panelUserName.add(this.labelUser);
 
        this.panelUserName.add(this.textFieldUserName);
 
        this.panelPassWd.add(this.labelPassWd);
 
        this.panelPassWd.add(this.passWdField);
 
        this.panelLoginButton.add(buttonLogin);
 
        this.panelLoginButton.add(buttonReset);
 
 
 
        this.add(this.panelUserName);
 
        this.add(this.panelPassWd);
 
        this.add(this.panelLoginButton);
 
    }`
# _**Simple adder：**_
`package TEST;
 
 
 
import javax.swing.JOptionPane;  //导入类
 
 
 
public class TEST
 
{
 
    public static void main(String args[])
 
    {
 
        String input_pane1,input_pane2;
 
        int n1,n2,sum;
 
        input_pane1 = JOptionPane.showInputDialog("Please input the first number");  //输入框1
 
        input_pane2 = JOptionPane.showInputDialog("Please input the second number"); //输入框2
 
        n1 = Integer.parseInt(input_pane1); //获取输入框中输入数据的整数类型
 
        n2 = Integer.parseInt(input_pane2);//获取输入框中输入数据的整数类型
 
        sum = n1+n2;
 
        JOptionPane.showMessageDialog(null, "The sum is: "+sum,"Adding Device",JOptionPane.PLAIN_MESSAGE);
 
        //第1个参数：null 显示在中央
 
        //第2个参数：要显示的字符
 
        //第3个参数：标题栏信息
 
        //第4个参数：对话框类型
 
        System.exit(0);  //终结图形用户界面程序必须的
 
    }
 
}`
## _**This is entry level Java programming, so go for it**_

