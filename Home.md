Welcome to the drradioutils wiki!

Will clean up an organize later. For now I am looking for some help with something that is giving me a cut hip and I figure it is something simple that is eluding me.

rivfeed4.php is the original php script that works as expected.
rivfeed4.py is the replacement python script that just will not work.

mysql logs from each:

`



#=========================================================
# From rivfeed4.php
#201227 13:12:05	 2404 Query	SELECT * FROM rivque WHERE MainBid ORDER BY BidAmt DESC, BidId ASC LIMIT 1
#		 2404 Query	DELETE FROM rivque WHERE BidId = '371'
#		 2404 Query	SELECT * FROM rivque WHERE ParentBid = '371'
#		 2404 Query	DELETE FROM rivque WHERE ParentBid = '371'

#		 2404 Query	INSERT INTO rivtran (TranId, BidId, CUT_NAME, CART_NUMBER, ARTIST, TITLE, BidAmt, BidTime, LiveQueTime) VALUES ( '', '371', '010001_001', '10001', 'Rupert & The Rolling Coins', 'The Mail', '6.00', '2020-12-27 13:03:53', '2020-12-27 13:12:06' )
#		 2404 Query	INSERT INTO rivtran (TranId, BidId, ParentBid, CUT_NAME, CART_NUMBER, ARTIST, TITLE, BidAmt, OBidAmt, BidTime, LiveQueTime) VALUES ( '', '372', '371', '010001_001', '10001', 'Rupert & The Rolling Coins', 'The Mail', '2.00', '2.00', '2020-12-27 13:04:06', '2020-12-27 13:12:06' )
#		 2404 Query	INSERT INTO rivtran (TranId, BidId, ParentBid, CUT_NAME, CART_NUMBER, ARTIST, TITLE, BidAmt, OBidAmt, BidTime, LiveQueTime) VALUES ( '', '373', '371', '010001_001', '10001', 'Rupert & The Rolling Coins', 'The Mail', '3.00', '3.00', '2020-12-27 13:04:18', '2020-12-27 13:12:06' )
#=========================================================
# From rivfeed4.py
#201227 13:24:24	 2430 Query	SELECT * FROM rivque WHERE MainBid ORDER BY BidAmt DESC, BidId ASC LIMIT 1
#		 2430 Query	DELETE FROM rivque WHERE BidId = '374'
#		 2430 Query	SELECT * FROM rivque WHERE ParentBid = '374'
#		 2430 Query	DELETE FROM rivque WHERE ParentBid = '374'

#		 2430 Query	INSERT INTO rivtran (TranId, BidId, CUT_NAME, CART_NUMBER, ARTIST, TITLE, BidAmt, BidTime, LiveQueTime) VALUES ( '', '374', '010001_001', '10001', 'Rupert & The Rolling Coins', 'The Mail', '5.00', '2020-12-27 13:15:26', '2020-12-27 13:24:24.894618' )
#		 2430 Query	INSERT INTO rivtran (TranId, BidId, ParentBid, CUT_NAME, CART_NUMBER, ARTIST, TITLE, BidAmt, OBidAmt, BidTime, LiveQueTime) VALUES ( '', '375', '374', '010001_001', '10001', 'Rupert & The Rolling Coins', 'The Mail', '2.00', '2.00', '2020-12-27 13:15:36', '2020-12-27 13:24:24.898540' )
#		 2430 Query	INSERT INTO rivtran (TranId, BidId, ParentBid, CUT_NAME, CART_NUMBER, ARTIST, TITLE, BidAmt, OBidAmt, BidTime, LiveQueTime) VALUES ( '', '376', '374', '010001_001', '10001', 'Rupert & The Rolling Coins', 'The Mail', '2.00', '2.00', '2020-12-27 13:15:45', '2020-12-27 13:24:24.900105' )

`
The php scripts affects the database tables as I expect. The python script has no effect on the database tables that I can see.

Anyone have an ideas on where I should look next? I have been at this for a few days now.