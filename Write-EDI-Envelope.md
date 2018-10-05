## Writing complete EDI Envelope with one message- Console App
```cs
using System;
using EdiEngine.Standards.X12_004010.Maps;
using System.Linq;
using EdiEngine;
using EdiEngine.Common.Definitions;
using EdiEngine.Runtime;
using SegmentDefinitions =EdiEngine.Standards.X12_004010.Segments;

namespace ConsoleApplication1
{
    class Program
    {
        static void Main()
        {
            M_940 map = new M_940();
            EdiTrans t = new EdiTrans(map);

            // W05
            var sDef = (MapSegment)map.Content.First(s => s.Name == "W05");

            var seg = new EdiSegment(sDef);
            seg.Content.AddRange(new[] {
                new EdiSimpleDataElement((MapSimpleDataElement)sDef.Content[0], "N"),
                new EdiSimpleDataElement((MapSimpleDataElement)sDef.Content[1], "538686"),
                new EdiSimpleDataElement((MapSimpleDataElement)sDef.Content[2], null),
                new EdiSimpleDataElement((MapSimpleDataElement)sDef.Content[3], "001001"),
                new EdiSimpleDataElement((MapSimpleDataElement)sDef.Content[4], "538686")
            });

            t.Content.Add(seg);

            var g = new EdiGroup("OW");
            g.Transactions.Add(t);

            var i = new EdiInterchange();
            i.Groups.Add(g);

            EdiBatch b = new EdiBatch();
            b.Interchanges.Add(i);

            //Add all service segments
            EdiDataWriterSettings settings = new EdiDataWriterSettings(
                new SegmentDefinitions.ISA(), new SegmentDefinitions.IEA(),
                new SegmentDefinitions.GS(), new SegmentDefinitions.GE(),
                new SegmentDefinitions.ST(), new SegmentDefinitions.SE(),
                "ZZ", "SENDER", "ZZ", "RECEIVER", "GSSENDER", "GSRECEIVER",
                "00401", "004010", "T", 100, 200, "\r\n", "*");

            EdiDataWriter w = new EdiDataWriter(settings);
            Console.WriteLine(w.WriteToString(b));
            Console.Read();
        }
    }
}
```
The console output is 
```
ISA*00*          *00*          *ZZ*SENDER         *ZZ*RECEIVER       *171129*0957*U*00401*000000100*0*T*>
GS*OW*GSSENDER*GSRECEIVER*20171129*0957*200*X*004010
ST*940*0001
W05*N*538686**001001*538686
SE*3*0001
GE*1*200
IEA*1*000000100
```