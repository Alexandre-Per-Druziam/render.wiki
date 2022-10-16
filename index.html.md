<!DOCTYPE html>
<html lang="pt-br">
	<head>
		<meta charset="UTF-8"/>
		<title>editor</title>
		<link rel="stylesheet" href="resources/styles.css"/>
		<script src="resources/globVars.js">Não há suporte para scripts.</script>
		<script src="resources/player.js"></script>
		<script src="resources/keyboard.js"></script>
		<script src="resources/mouse.js"></script>
		<script src="resources/fps.js"></script>
		<script src="resources/loadsave.js"></script>
		<script src="resources/editor.js"></script>
		<script src="resources/status.js"></script>
		<script src="resources/graphic.js"></script>
		<script src="resources/draw.js"></script>
		<script src="resources/init.js"></script>
	</head>
	<body>
		<canvas id="background"></canvas>
		<canvas id="screen"></canvas>
		<canvas id="editor"></canvas>
		<div id="status">status</div>
		<button id="menu_close">X</button>
		<div id="menu">
			<img id="tools_mouse" src="resources/mouse.png"/>
			<div id="menu_head">
			<h4>teclas: F1, m, espaço, a, d, w, s, seta direita, seta esquerda<br/>
			nota: o renderizador funciona, o editor não<br/></h4>
			</div>
			<div id="menu_body">
				<h3>Carregar ou guardar Mapa</h3>
				<div class="menu_card">
					<div class="menu_card_body">
						<div id="mapListHead">0 mapas encontrados</div>
						<div id="mapList">
						</div>
						<div id="mapListFooter">
							<button id="mapListCenter" onclick="map.center();" title="centraliza o mapa com a origem no meio da tela">Centralizar</button>
							<button id="mapListSave" onclick="map.save();map.saveInfo();">Guardar mapa</button>
						</div>
					</div>
				</div>
				<h3>Ferramentas</h3>
				<h4>Adicionar pontos</h4>
				<div class="menu_card">
					<div class="menu_card_body">
						<span><button id="adi_pon1" class="menu_but tool_but" onclick="editor_button_select(this);" title="Adiciona apenas um ponto por clique do mouse"></button>
						<button id="adi_pon2" class="menu_but tool_but deactive" onclick="editor_button_select(this);" title="Adiciona um ponto a cada clique do mouse"></button></span><br/>
						<span class="deactive"><input id="adi_pon_che1" type="checkbox" onclick="editor_button_select(this);"/><label>não duplicar pontos</label></span><br/>
						<span class="deactive"><input id="adi_pon_che2" type="checkbox" onclick="editor_button_select(this);"/><label>visualizar última linha do setor</label></span>
					</div>
				</div>
				<div class="menu_card deactive">
					<div class="menu_card_body">
						<button id="lastLineBut0" class="lastLineBut" onclick="editor_button_select(this);"></button><button id="lastLineBut1" class="lastLineBut" onclick="editor_button_select(this);"></button><button id="lastLineBut2" class="lastLineBut" onclick="editor_button_select(this);"></button><button id="lastLineBut3" class="lastLineBut" onclick="editor_button_select(this);"></button>
					</div>
				</div>
				<div class="menu_card">
					<div class="menu_card_body">
					<span>pressione <div id="finImage"><img id="finImageInner" src="resources/c.png"/></div> para finalizar</span>
					</div>
				</div>
				<h4>Panorâmica</h4>
				<div class="menu_card">
					<div class="menu_card_body">
						<button id="panoramica" class="menuGeneralBut tool_but" onclick="editor_button_select(this);" title="botão esquerdo do mouse com a mesma função do botão do meio"></button>
					</div>
				</div>
				<h4>Ligar pontos já definidos</h4>
				<div class="menu_card">
					<div class="menu_card_body">
						<button id="lig_pon1" class="menuGeneralBut tool_but deactive" onclick="editor_button_select(this);" title="ligar com aresta apenas uma vez"></button>
						<button id="lig_pon2" class="menuGeneralBut tool_but deactive" onclick="editor_button_select(this);" title="ligar com aresta continuamente"></button>
					</div>
				</div>
				<h4>Apagar pontos</h4>
				<div class="menu_card">
					<div class="menu_card_body">
						<button id="eraser" class="menuGeneralBut tool_but deactive" onclick="editor_button_select(this);" title="apagar pontos"></button>
					</div>
				</div>
				<h4>Seleção</h4>
				<div class="menu_card">
					<div class="menu_card_body">
						<button id="sel_ret" class="menuGeneralBut tool_but" onclick="editor_button_select(this);" title="selecionar com retângulo"></button>
						<button id="sel_lac" class="menuGeneralBut tool_but deactive" onclick="editor_button_select(this);" title="selecionar com forma livre"></button>
						<button id="sel_eli" class="menuGeneralBut tool_but" onclick="editor_button_select(this);" title="selecionar com elipse"></button>
						<button id="sel_pre" class="menuGeneralBut tool_but deactive" onclick="editor_button_select(this);" title="selecionar com preenchimento"></button>
					</div>
				</div>
				<h4>Mover</h4>
				<div class="menu_card">
					<div class="menu_card_body">
						<button id="mov_pon" class="menuGeneralBut tool_but" onclick="editor_button_select(this);" title="mover pontos selecionados"></button>
						<button id="mov_sel" class="menuGeneralBut tool_but" onclick="editor_button_select(this);" title="mover seleção"></button>
					</div>
				</div>
				<h4>Zoom</h4>
				<div class="menu_card">
					<div class="menu_card_body">
						<button id="zoom" class="menuGeneralBut tool_but" onclick="editor_button_select(this);" title="lupa"></button>
					</div>
				</div>
				<hr/>
				<h3>Visualizar</h3>
				<div class="menu_card">
					<div class="menu_card_body">
						<button id="vis_vertex" class="vis_mode" onclick="editor_vis_mode(this)" title="vértices (vertex)">v</button>
						<button id="vis_edge" class="vis_mode" onclick="editor_vis_mode(this)" title="arestas (edge)">e</button>
						<button id="vis_index" class="vis_mode" onclick="editor_vis_mode(this)" title="índices (index)">i</button>
					</div>
				</div>
				<hr/>
				<h3>Editar</h3>
				<div class="menu_card">
					<div class="menu_card_body">
						<button id="edit_object" class="edit_mode" onclick="editor_edit_mode(this)" title="objetos (object)">o</button>
						<span>|</span>
						<button id="edit_vertex" class="edit_mode" onclick="editor_edit_mode(this)" title="vértices (vertex)">v</button>
						<button id="edit_edge" class="edit_mode deactive" onclick="editor_edit_mode(this)" title="arestas (edge)">e</button>
						<button id="edit_face" class="edit_mode" onclick="editor_edit_mode(this)" title="face (face)">f</button>
						<button id="merge_vertex" class="" onclick="editor_merge_points(this)" title="unir pontos">unir pontos</button>
					</div>
					<div class="menu_card_body">
						<div id="gridSet">
							<button id="gridSetNon" class="gridSet" onclick="gridSetFunc(this);"></button>
							<button id="gridSetDot" class="gridSet" onclick="gridSetFunc(this);"></button>
							<button id="gridSetLin" class="gridSet" onclick="gridSetFunc(this);"></button>
						</div>
						<span><input id="gridSetChe" type="checkbox" onclick="gridSetFunc(this);"/><label>Ajustar à grade</label></span>
						<div>
							<span><label>grade: </label><input id="gridSetChe2" type="number" size="5" oninput="gridSetFunc(this);"/></span>
						</div>
						<br/>
						<div>
							<span><label id="zoomSetLabel">zoom: </label><input id="zoomSet" type="range" step="1" oninput="map_zoomSet(this);"/></span>
						</div>
					</div>
				</div>
				<h3>Setor</h3>
				<div class="menu_card">
					<div class="menu_card_body">
						<label>setor selecionado: </label><input id="secIndex" oninput="editor_sector_change(this);" type="number" size="8" title="valor de índice do setor em map.sectors[]"/><span id="secIndexText"></span><br/>
						<label>ceil: </label><input id="secCeil" placeholder="ceil" oninput="editor_sector_change(this);" type="number" size="8" title="valor do teto do setor"/><br/>
						<label>floor: </label><input id="secFloor" placeholder="floor" oninput="editor_sector_change(this);" type="number" size="8" title="valor do chão do setor" /><br/>
						<label>indexes: </label><input id="secIndexes" placeholder="indexes" oninput="editor_sector_change(this);" type="text" size="40" title="valores dos índices dos pontos do setor"/><br/>
						<label>neighbors: </label><input id="secNeighbors" placeholder="neighbors" oninput="editor_sector_change(this);" type="text" size="40" title="valores dos índices dos setores vizinhos de cada ponto do setor"/>
					</div>
				</div>
				<h3>Ponto</h3>
				<div class="menu_card">
					<div class="menu_card_body">
						<label>x: </label><input id="pointX" placeholder="x" oninput="editor_point_change(this);" type="number" size="8" title=""/><br/>
						<label>y: </label><input id="pointY" placeholder="y" oninput="editor_point_change(this);" type="number" size="8" title="" /><br/>
						<label>índice: </label><input id="pointIndex" placeholder="index" oninput="editor_point_change(this);" type="number" size="8" title="valor do índice deste ponto no vetor de pontos"/><br/>
					</div>
				</div>
				<br/>
			</div>
		</div>
	</body>
</html>