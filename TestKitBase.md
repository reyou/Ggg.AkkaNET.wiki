### Project File
```
<Project Sdk="Microsoft.NET.Sdk">

  <PropertyGroup>
    <OutputType>Exe</OutputType>
    <TargetFramework>netcoreapp2.1</TargetFramework>
  </PropertyGroup>

  <ItemGroup>
    <PackageReference Include="Akka" Version="1.3.11" />
    <PackageReference Include="Akka.TestKit" Version="1.3.11" />
    <PackageReference Include="Akka.TestKit.Xunit2" Version="1.3.11" />
    <PackageReference Include="FluentAssertions" Version="5.6.0" />
  </ItemGroup>

</Project>
```
### Program.cs
```
  class Program
    {
        static void Main(string[] args)
        {

            using (ActorSystem system = ActorSystem.Create("main-system"))
            {

                TestKitBase testKitBase = new TestKit(system);
                // TestKit-based probe which allows sending, reception and reply.
                TestProbe probe = testKitBase.CreateTestProbe(system, "test-probe");
                IActorRef deviceActor = system.ActorOf(Device.Props("group", "device"));
                deviceActor.Tell(new ReadTemperature(requestId: 42), probe.Ref);
                RespondTemperature response = probe.ExpectMsg<RespondTemperature>();
                response.RequestId.Should().Be(42);
                response.Value.Should().BeNull();
                Console.WriteLine("UserMessage: App is finished.");
                // Exit the system after ENTER is pressed
                Console.ReadLine();
            }
        }
    }
```
