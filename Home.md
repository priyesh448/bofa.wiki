Welcome to the bofa wiki!
using System.Net;

IPAddress ipAddress = IPAddress.Parse("192.168.1.100");
IPAddress subnetMask = IPAddress.Parse("255.255.255.0");
byte[] ipAddressBytes = ipAddress.GetAddressBytes();
byte[] subnetMaskBytes = subnetMask.GetAddressBytes();
byte[] networkAddressBytes = new byte[ipAddressBytes.Length];
for (int i = 0; i < ipAddressBytes.Length; i++)
{
    networkAddressBytes[i] = (byte)(ipAddressBytes[i] & subnetMaskBytes[i]);
}
IPAddress networkAddress = new IPAddress(networkAddressBytes);
IPAddress networkAddressWithMask = new IPAddress(
    networkAddressBytes.Zip(subnetMaskBytes, (x, y) => (byte)(x & y)).ToArray());

if (ipAddress.Equals(networkAddressWithMask))
{
    Console.WriteLine("IP address {0} is in subnet {1}", ipAddress, networkAddressWithMask);
}
else
{
    Console.WriteLine("IP address {0} is NOT in subnet {1}", ipAddress, networkAddressWithMask);
}