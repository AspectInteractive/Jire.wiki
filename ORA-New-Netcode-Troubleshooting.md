An issue was identified with the [new netcode](https://github.com/OpenRA/OpenRA/pull/19588) for ORA, which attempts to add dynamic latency to ORA. It was found that [50 ms of lag](https://github.com/OpenRA/OpenRA/pull/19588#issuecomment-899032305) is being introduced as a result of net code changes, when compared to setting netTickScale to 1 in the current net code. Below are the steps for removing this lag, which reveal which parts are introducing it:

diff --git a/OpenRA.Game/Game.cs b/OpenRA.Game/Game.cs
index 928e3f42a5..9c68760069 100644
--- a/OpenRA.Game/Game.cs
+++ b/OpenRA.Game/Game.cs
@@ -30,7 +30,7 @@ namespace OpenRA
 {
        public static class Game
        {
-               public const int DefaultNetTickScale = 3; // 120 ms net tick for 40 ms local tick
+               public const int DefaultNetTickScale = 1; // 120 ms net tick for 40 ms local tick
                public const int NewNetcodeNetTickScale = 1; // Net tick every world frame
                public const int TimestepJankThreshold = 250; // Don't catch up for delays larger than 250ms
                const int MaxSimLagBeforeFrameDrops = 50;
diff --git a/OpenRA.Game/Network/Connection.cs b/OpenRA.Game/Network/Connection.cs
index acaab0e3d4..d28c64cd04 100644
--- a/OpenRA.Game/Network/Connection.cs
+++ b/OpenRA.Game/Network/Connection.cs
@@ -238,7 +238,7 @@ void NetworkConnectionReceive()
                                        var len = stream.ReadInt32();
                                        var client = stream.ReadInt32();
                                        var buf = stream.ReadBytes(len);
-                                       if (UseNewNetcode && client == LocalClientId && len == 9 && buf[4] == (byte)OrderType.Ack)
+                                       if (!UseNewNetcode && client == LocalClientId && len == 9 && buf[4] == (byte)OrderType.Ack)
                                                Ack(buf);
                                        else if (len == 0)
                                                throw new NotImplementedException();
@@ -297,7 +297,7 @@ public override void Send(int frame, List<byte[]> orders)
                        var ms = new MemoryStream(8 + ordersLength);

                        // Always write data for old netcode
-                       if (orders.Count > 0 || !UseNewNetcode)
+                       if (orders.Count > 0 || UseNewNetcode)
                        {
                                // Write our packet to be acked
                                var ackMs = new MemoryStream(ordersLength);
@@ -307,9 +307,10 @@ public override void Send(int frame, List<byte[]> orders)

                                var ackArray = ackMs.GetBuffer();

-                               if (UseNewNetcode)
+                               /*if (UseNewNetcode)
                                        awaitingAckPackets.Enqueue(ackArray);
-                               else
+                               else*/
+                               if (true)
                                {
                                        // Have to send data to self with frame information
                                        var dataMs = new MemoryStream(ackArray.Length + 4);
diff --git a/OpenRA.Game/Network/OrderManager.cs b/OpenRA.Game/Network/OrderManager.cs
index 8c9d2f0643..e800b47368 100644
--- a/OpenRA.Game/Network/OrderManager.cs
+++ b/OpenRA.Game/Network/OrderManager.cs
@@ -357,7 +357,8 @@ public bool TryTick()
                        return willTick;
                }

-               bool IsNetTick => LocalFrameNumber % (LobbyInfo.GlobalSettings.UseNewNetcode ? Game.NewNetcodeNetTickScale : Game.DefaultNetTickScale) == 0;
+               bool IsNetTick => LocalFrameNumber % Game.DefaultNetTickScale == 0;
+               /*bool IsNetTick => LocalFrameNumber % (LobbyInfo.GlobalSettings.UseNewNetcode ? Game.NewNetcodeNetTickScale : Game.DefaultNetTickScale) == 0;*/

                void CompensateForLatency()
                {
diff --git a/OpenRA.Game/Orders/UnitOrderGenerator.cs b/OpenRA.Game/Orders/UnitOrderGenerator.cs
index 3380029f2b..d6d3039966 100644
--- a/OpenRA.Game/Orders/UnitOrderGenerator.cs
+++ b/OpenRA.Game/Orders/UnitOrderGenerator.cs
@@ -43,6 +43,7 @@ static Target TargetForInput(World world, CPos cell, int2 worldPixel, MouseInput

                public virtual IEnumerable<Order> Order(World world, CPos cell, int2 worldPixel, MouseInput mi)
                {
+                       System.Console.WriteLine("Order issued at " + (System.DateTime.Now.Ticks / System.TimeSpan.TicksPerMillisecond));
                        var target = TargetForInput(world, cell, worldPixel, mi);
                        var actorsAt = world.ActorMap.GetActorsAt(cell).ToList();
                        var orders = world.Selection.Actors
diff --git a/OpenRA.Game/Server/Server.cs b/OpenRA.Game/Server/Server.cs
index 89e09e95a3..af43320fa8 100644
--- a/OpenRA.Game/Server/Server.cs
+++ b/OpenRA.Game/Server/Server.cs
@@ -302,8 +302,8 @@ public Server(List<IPEndPoint> endpoints, ServerSettings settings, ModData modDa
                                                        GameState = GameState.Playing;

                                                var shouldFlush = true;
-                                               if (LobbyInfo.GlobalSettings.UseNewNetcode && State == ServerState.GameStarted && GameState == GameState.Playing)
-                                                       shouldFlush = serverGame.TryTick(this);
+                                               /*if (LobbyInfo.GlobalSettings.UseNewNetcode && State == ServerState.GameStarted && GameState == GameState.Playing)
+                                                       shouldFlush = serverGame.TryTick(this);*/

                                                if (shouldFlush)
                                                        foreach (var c in Conns)
@@ -839,8 +839,8 @@ public void ReceiveOrders(Connection conn, int frame, byte[] data)
                        // HACK: This is not a good way to detect and relay sync hashes but it is currently the only way
                        else if (data.Length != 0 && (OrderType)data[0] == OrderType.SyncHash)
                                DispatchOrdersToClients(conn, frame, data, true);
-                       else if (LobbyInfo.GlobalSettings.UseNewNetcode && State == ServerState.GameStarted && GameState == GameState.Playing)
-                               serverGame.OrderBuffer.BufferOrders(conn.PlayerIndex, data);
+                       /*else if (LobbyInfo.GlobalSettings.UseNewNetcode && State == ServerState.GameStarted && GameState == GameState.Playing)
+                               serverGame.OrderBuffer.BufferOrders(conn.PlayerIndex, data);*/
                        else
                                DispatchOrdersToClients(conn, frame, data);

@@ -1066,24 +1066,24 @@ void InterpretServerOrder(Connection conn, Order o)

                                        case "SlowDown":
                                                {
-                                                       if (LobbyInfo.GlobalSettings.UseNewNetcode)
+                                                       /*if (LobbyInfo.GlobalSettings.UseNewNetcode)
                                                        {
                                                                var amount = int.Parse(o.TargetString);
                                                                serverGame.SlowDown(amount);
                                                        }
                                                        else
                                                                Log.Write("server", "Received request to slow down from client {0} but not using new netcode!", conn.PlayerIndex);
-
+                                                       */
                                                        break;
                                                }

                                        case "Loaded":
                                                {
-                                                       if (LobbyInfo.GlobalSettings.UseNewNetcode)
+                                                       /*if (LobbyInfo.GlobalSettings.UseNewNetcode)
                                                                conn.Loaded = true;
                                                        else
                                                                Log.Write("server", "Received Loaded message from client {0} but not using new netcode!", conn.PlayerIndex);
-
+                                                       */
                                                        break;
                                                }
                                }
@@ -1282,7 +1282,7 @@ public void StartGame()

                                SyncLobbyInfo();

-                               if (LobbyInfo.GlobalSettings.UseNewNetcode)
+                               if (!LobbyInfo.GlobalSettings.UseNewNetcode)
                                {
                                        serverGame = new ServerGame(40);
                                        foreach (var c in Conns)
diff --git a/OpenRA.Launcher/Properties/launchSettings.json b/OpenRA.Launcher/Properties/launchSettings.json
index 68b7c06495..c0e8986ad6 100644
--- a/OpenRA.Launcher/Properties/launchSettings.json
+++ b/OpenRA.Launcher/Properties/launchSettings.json
@@ -6,7 +6,7 @@
     },
     "Red Alert": {
       "commandName": "Project",
-      "commandLineArgs": "Engine.EngineDir=\"..\" Game.Mod=ra"
+      "commandLineArgs": "Engine.EngineDir=\"..\" Game.Mod=ra Launch.Map=\"G:\\tmp\\ORA_newnet\\OpenRA\\mods\\ra\\maps\\warwind2.oramap\""
     },
     "Dune 2000": {
       "commandName": "Project",
@@ -17,4 +17,4 @@
       "commandLineArgs": "Engine.EngineDir=\"..\" Game.Mod=ts"
     }
   }
-}
+}
\ No newline at end of file
diff --git a/OpenRA.Mods.Common/Activities/Move/Move.cs b/OpenRA.Mods.Common/Activities/Move/Move.cs
index fc5681efbe..fcea1dd0a6 100644
--- a/OpenRA.Mods.Common/Activities/Move/Move.cs
+++ b/OpenRA.Mods.Common/Activities/Move/Move.cs
@@ -153,6 +153,7 @@ static int HashList<T>(List<T> xs)
                List<CPos> EvalPath(BlockedByActor check)
                {
                        var path = getPath(check).TakeWhile(a => a != mobile.ToCell).ToList();
+                       System.Console.WriteLine("Path created at " + (System.DateTime.Now.Ticks / System.TimeSpan.TicksPerMillisecond));
                        return path;
                }
