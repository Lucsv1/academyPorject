<template>
  <div class="container">
    <h1>Ficha de Treino</h1>

    <div class="accordion">
      <input type="radio" name="treino" id="treinoA" checked />
      <label for="treinoA">Treino A (Peito + Ombros)</label>
      <div class="content">
        <ol>
          <li>Supino Inclinado (Halteres)</li>
          <li>Supino Articulado 1 + as 2</li>
          <li>Supino Vertical (2 tipos)</li>
          <li>Peck Deck (final drop)</li>
          <li>Desenvolvimento Militar + Desenvolvimento Lateral</li>
          <li>Desenvolvimento Frontal (Barra)</li>
        </ol>
      </div>

      <input type="radio" name="treino" id="treinoB" />
      <label for="treinoB">Treino B (Pernas)</label>
      <div class="content">
        <ol>
          <li>Cadeira Extensora</li>
          <li>Leg 180 uni</li>
          <li>Agachamento Rack</li>
          <li>Agachamento a Fundo (a dois)</li>
          <li>Flexora em pé</li>
          <li>Flexora Sentada</li>
          <li>Elevação em pé na máquina</li>
        </ol>
      </div>

      <input type="radio" name="treino" id="treinoC" />
      <label for="treinoC">Treino C (Costas + Ombros)</label>
      <div class="content">
        <ol>
          <li>Pully Frente</li>
          <li>Remada Cavalinho</li>
          <li>Remada Curvada</li>
          <li>Remada Reta (final drop)</li>
          <li>Desenvolvimento Voo (Peck Deck)</li>
          <li>Puxada Alta + Encolhimento</li>
        </ol>
      </div>

      <input type="radio" name="treino" id="treinoD" />
      <label for="treinoD">Treino D (Bíceps + Tríceps)</label>
      <div class="content">
        <ol>
          <li>Rosca Scoot</li>
          <li>Rosca Direta (W)</li>
          <li>Rosca Martelo</li>
          <li>Rosca Inclinada</li>
          <li>Tríceps Banco + Tríceps Pully</li>
          <li>Tríceps Testa (Halteres)</li>
          <li>Tríceps Francês (Corda)</li>
        </ol>
      </div>
    </div>
  </div>
</template>

<style scoped>
body {
  font-family: Arial, sans-serif;
  background: #f5f5f5;
  display: flex;
  justify-content: center;
  padding: 20px;
}

.container {
  width: 100%;
  max-width: 500px;
}

h1 {
  text-align: center;
  margin-bottom: 20px;
}

.accordion {
  display: flex;
  flex-direction: column;
}

input[type='radio'] {
  display: none;
}

label {
  background-color: #007bff;
  color: white;
  padding: 12px;
  margin-bottom: 5px;
  cursor: pointer;
  border-radius: 5px;
  font-weight: bold;
}

.content {
  background-color: white;
  border: 1px solid #ddd;
  border-top: none;
  padding: 10px 15px;
  display: none;
  border-radius: 0 0 5px 5px;
}

input[type='radio']:checked + label + .content {
  display: block;
}

ul {
  padding-left: 18px;
  margin: 0;
}

li {
  margin-bottom: 6px;
}
</style>
