# TSN_CSh_lab4
Работа с окнами и графикой на C# для Windows в Visual Studio 2022

![srcreenshot](screenshot.png)

```
using System.Text;

namespace TSN_CSh_lab4
{
    public partial class Form1 : Form
    {
        const string textToDraw = "C# - это очень круто";
        string textForTicker = "    Это окно можно перемещать мышкой! А также вписать текст в верхнее окошко! ";
        StringBuilder tickerString;
        int tickerLetterIndex = 0;

        // Инициализация окна
        public Form1()
        {
            InitializeComponent();
            tickerString = new(textForTicker);
        }

        // Нажатие левой кнопки мыши на компоненте pictureBox1
        private void pictureBox1_MouseMove(object sender, MouseEventArgs e)
        {
            pictureBox1.Capture = false; // Отключаем перехват событий мыши у компонента
            int WM_NCHITTEST = 0xa1; // Переменная с кодом сообщения
            IntPtr HTCAPTION = new IntPtr(2); // Переменная с кодом области
            IntPtr zero = IntPtr.Zero; // Переменная с пустым значением
            Message m = Message.Create(Handle, WM_NCHITTEST, HTCAPTION, zero);
            WndProc(ref m); // Вызываем метод WndProc с параметром заданным выше
        }

        // Метод таймера
        private void timer1_Tick(object sender, EventArgs e)
        {
            label1.Text = tickerString.ToString();
            label1.Invalidate();
            tickerString.Remove(0, 1).Append(textForTicker[tickerLetterIndex]);
            tickerLetterIndex++;
            tickerLetterIndex =
                (tickerLetterIndex == textForTicker.Length) ? 0 : tickerLetterIndex;
        }

        // Метод, вызываемый для дополнительной отрисовки pictureBox1
        private void pictureBox1_Paint(object sender, PaintEventArgs e)
        {
            {
                Graphics g = e.Graphics;
                SolidBrush my_brush = new SolidBrush(Color.BlueViolet);
                g.DrawString(textToDraw, new Font(this.Font.Name, 14),
                    my_brush, pictureBox1.Width / 2 - 92,
                    pictureBox1.Height / 2 - 100);
                g.DrawEllipse(new Pen(Color.BlueViolet, 3),
                    pictureBox1.Width / 2 - 192,
                    pictureBox1.Height / 2 - 180, 380, 350);
            }
        }

        // Метод, вызываемый при изменении текста в textBox1
        private void textBox1_TextChanged(object sender, EventArgs e)
        {
            textForTicker = " " + textBox1.Text + " ";
            tickerLetterIndex = 0;
            tickerString = new(textForTicker);
        }

        // Минимизация окна
        private void button2_Click(object sender, EventArgs e)
        {
            this.WindowState = FormWindowState.Minimized;
        }

        // Закрытие окна
        private void button1_Click(object sender, EventArgs e)
        {
            Close();
        }

    }
}
```
