# IDS-3
Tareas ids 3
using System;
using System.Collections.Generic;
using System.ComponentModel;
using System.Data;
using System.Drawing;
using System.Linq;
using System.Text;
using System.Threading.Tasks;
using System.Windows.Forms;

namespace Actividad1
{
    public partial class Form1 : Form
    {
        public Form1()
        {
            // Mensaje de bienvenida
            Console.WriteLine("Bienvenidos a UMI/Universidad Coppel");
            Console.WriteLine("------------------------------------");

            // Solicitud y captura de datos
            Console.Write("Nombre completo: ");
            string nombreCompleto = Console.ReadLine();

            Console.Write("Edad: ");
            string edad = Console.ReadLine();

            Console.Write("Fecha de Nacimiento: ");
            string fechaNacimiento = Console.ReadLine();

            Console.Write("Carrera a la que desea ingresar: ");
            string carrera = Console.ReadLine();

            Console.WriteLine(); // Salto de línea estético

            // Mensaje final con los datos capturados
            Console.WriteLine($"Gracias {nombreCompleto} por formar parte de UMI/Universidad Coppel, Bienvenido a la carrera {carrera}.");
            InitializeComponent();

            // Pausa para que no se cierre la ventana al terminar
            Console.WriteLine("\nPresiona cualquier tecla para salir...");
            Console.ReadLine();
        }

        private void Form1_Load(object sender, EventArgs e)
        {

        }

        private void listBox1_SelectedIndexChanged(object sender, EventArgs e)
        {

        }
    }
}
