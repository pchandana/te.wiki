using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;
using System.Net;
using System.IO;
using System.Xml.Serialization;
using System.Net.Http;
using System.Net.Http.Formatting;

namespace ConsoleApplication1
{
    class Program
    {
        static void Main(string[] args)
        {
            var value = new Person() { Name = "Alice", Age = 23 };

            var xml = new XmlMediaTypeFormatter();
            string str = Serialize(xml, value);

            //var json = new JsonMediaTypeFormatter();
            //str = Serialize(json, value);

            // Round trip
            //Person person2 = Deserialize<Person>(json, str);
            Person person2 = Deserialize<Person>(xml, str);
        }

        static string Serialize<T>(MediaTypeFormatter formatter, T value)
        {
            // Create a dummy HTTP Content.
            Stream stream = new MemoryStream();
            var content = new StreamContent(stream);
            /// Serialize the object.
            formatter.WriteToStreamAsync(typeof(T), value, stream, content, null).GetAwaiter().GetResult();
            // Read the serialized string.
            stream.Position = 0;
            return content.ReadAsStringAsync().Result;
        }

        static T Deserialize<T>(MediaTypeFormatter formatter, string str) where T : class
        {
            // Write the serialized string to a memory stream.
            Stream stream = new MemoryStream();
            StreamWriter writer = new StreamWriter(stream);
            writer.Write(str);
            writer.Flush();
            stream.Position = 0;
            // Deserialize to an object of type T
            return formatter.ReadFromStreamAsync(typeof(T), stream, null, null).Result as T;
        }
    }
}
