body { margin: 0; overflow: hidden; }

#background {
	position: absolute;
	z-index: 0;
	left: 10px;
	top: 10px;
}
#screen {
	position: fixed;
	z-index: 1;
	right: 10px;
	top: 10px;
}
#editor {
	position: fixed;
	z-index: 2;
	left: 10px;
	top: 10px;
	/*width: 640px;
	height: 640px;*/
	image-rendering: pixelated;
}
#status {
	position: fixed;
	display: inline-flex;
	min-width: 600px;
	min-height: 50px;
	z-index: 3;
	top: 10px;
	right: 400px;
	background-color: rgba(0,0,0,0.8);
	color: White;
	font-family: 'consolas';
	font-size: 1em;
}
.statusColumn {
	padding-left: 1em;
}
#menu {
	position: fixed;
	z-index: 4;
	right: 10px;
	top: 10px;
	width: 400px;
	height: 640px;
	background-color: rgba(127,127,127,0.7);
	overflow-y: scroll;
	overflow-x: hidden;
}
#menu_head {
	width: 100%;
	min-height: 60px;
	max-height: 60px;
	height: 60px;
	background-color: rgba(255,0,0,0.0);
}
#menu_body {
	width: 100%;
	min-height: 600px;
	max-height: 600px;
	height: 600px;
	background-color: rgba(0,255,0,0.0);
}
#menu_close {
	position: fixed;
	z-index: 5;
	top: 10px;
	right: 0;
	width: 40px;
	height: 40px;
	font-family: consolas;
	font-size: 20px;
	color: Gray;
	line-height: 1em;
	border-radius: 0;
	border: 1px solid Gray;
}
.menu_but {
	width: 20px;
	height: 20px;
	border: 1px solid rgba(0,0,0,0.1);
	border-radius: 0;
	background-position: center center;
	background-repeat: no-repeat;
}
#adi_pon1 { background-image: url("adi_pon1.png"); }
#adi_pon2 { background-image: url("adi_pon2.png"); }
#menu_body h3 { margin:0; margin-left: 4px; }
#menu_body h4 { margin:0; margin-left: 8px; margin-top: 8px; }
.menu_card {
	padding-left: 5px;
	box-sizing: border-box;
	width: 100%;
}
.menu_card_body {
	padding-left: 8px;
}
.lastLineBut {
	width: 32px;
	height: 16px;
	border-radius: 0;
	background-position: center center;
	background-repeat: no-repeat;
	background-size: cover;
	border-width: 0;
}
.lastLineBut:hover {
	background-blend-mode: multiply;
	border: 1px solid LightGray;
	box-sizing: border-box;
}
#lastLineBut0 { background-image: url("lastLineBut0.png"); }
#lastLineBut1 { background-image: url("lastLineBut1.png"); }
#lastLineBut2 { background-image: url("lastLineBut2.png"); }
#lastLineBut3 { background-image: url("lastLineBut3.png"); }

.menuGeneralBut {
	border-radius: 0;
	width: 20px;
	height: 20px;
	border-width: 0;
	background-repeat: no-repeat;
	background-position: center center;
}
#tools_mouse {
	position: absolute;
	top: 260px;
	right: 40px;
}
.tool_active { border: 1px solid Blue; }
#panoramica { background-image: url("panoramica.png"); }
#lig_pon1 {   background-image: url("lig_pon1.png"); }
#lig_pon2 {   background-image: url("lig_pon2.png"); }
#eraser {     background-image: url("eraser.png"); }
#sel_ret {    background-image: url("sel_ret.png"); }
#sel_lac {    background-image: url("sel_lac.png"); }
#sel_eli {    background-image: url("sel_eli.png"); }
#sel_pre {    background-image: url("sel_pre.png"); }
#mov_pon {    background-image: url("mov_pon.png"); }
#mov_sel {    background-image: url("mov_sel.png"); }
#zoom {       background-image: url("zoom.png"); }

#finImage {
	display: inline-block;
	height: 0;
}
#finImageInner {
	position: relative;
	top: 8px;
}

#background, #screen {
	border: 1px solid Black;
	margin-left: -1px;
	margin-top: -1px;
}

.vis_mode, .edit_mode {
	width: 20px;
	height: 20px;
	border-radius: 0;
	border-width: 1px;
}

#mapListHead {
	width: 90%;
	min-height: 30px;
	height: 30px;
	background-color: rgba(0,0,0,0.2);
	color: White;
	font-size: 20px;
	line-height: 1em;
	text-align: center;
}
#mapList {
	background-color: rgba(0,0,0,0.2);
	width: 90%;
	min-height: 50px;
	max-height: 200px;
	height: 100px;
	overflow-y: scroll;
}
#mapListFooter {
	width: 90%;
	min-height: 30px;
	height: 30px;
	text-align: right;
}
#mapListSave {
	height: 30px;
	cursor: pointer;
}
.mapListItem {
	//background-color: rgba(0,255,255,0.7);
	margin: 3px auto 3px 5%;
	width: 90%;
	min-height: 1em;
	height: 1.4em;
	padding-top: 0.2em;
	padding-bottom: 0.2em;
	font-family: 'consolas';
	font-size: 24px;
	line-height: 1em;
	text-align: center;
	border: 1px solid transparent;
	box-sizing: border-box;
	color: White;
	cursor: pointer;
}
.mapListItem:hover {
	border: 1px solid Black;
	background-color: rgba(0,0,0,0.2);
}
.mapListActive {
	background-color: rgba(0,0,0,0.2);
}

.deactive {
	opacity: 0.3;
}

#gridSet {
	width: 100px;
	display: inline-flex;
}
.gridSet {
	width: 24px;
	height: 24px;
	background-position: center center;
	background-repeat: no-repeat;
}
.gridSet:first-child {
	background-image: url("gridSet0.png");
	border-radius: 15px 0 0 15px;
}
.gridSet:nth-child(2) {
	background-image: url("gridSet1.png");
}
.gridSet:last-child {
	background-image: url("gridSet2.png");
	border-radius: 0 15px 15px 0;
}

#zoomSetLabel {
	display: inline-block;
	height: 30px;
	vertical-align: middle;
}
#zoomSet {
	width: 85%;
	height: 15px;
}