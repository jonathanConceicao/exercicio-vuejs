<script>
    export default {
    data() {
        return {
        num1: 0,
        num2: 0,
        operacao: 'adicao',
        resultado: null
        };
    },
    methods: {
        calcular() {
        switch (this.operacao) {
            case 'adicao':
            this.resultado = this.num1 + this.num2;
            break;
            case 'subtratracao':
            this.resultado = this.num1 - this.num2;
            break;
            case 'multiplicacao':
            this.resultado = this.num1 * this.num2;
            break;
            case 'divicao':
            this.resultado = this.num2 !== 0 ? this.num1 / this.num2 : 'Erro: Divisão por zero';
            break;
            default:
            this.resultado = 0;
        }
        }
    }
    }
</script>

<template>
<div class="container mt-5">
        <h1>Calculadora Aritmética</h1>
        <div class="row mt-4">
        <div class="col-md-3">
            <input v-model.number="num1" type="number" class="form-control" placeholder="Número 1" />
        </div>
        <div class="col-md-3">
            <select v-model="operacao" class="form-control">
            <option value="adicao">+</option>
            <option value="subtratracao">-</option>
            <option value="multiplicacao">*</option>
            <option value="divicao">/</option>
            </select>
        </div>
        <div class="col-md-3">
            <input v-model.number="num2" type="number" class="form-control" placeholder="Número 2" />
        </div>
        <div class="col-md-3">
            <button @click="calcular" class="btn btn-primary">Calcular</button>
        </div>
        </div>
        <div class="row mt-4">
        <div class="col-md-9">
            <h2 class="resultado">Resultado: {{ resultado }}</h2>
        </div>
        </div>
    </div>
</template>

<style>
.btn-primary {
      border-radius: 5pc;
      margin-top: 10px;
      border: 10px solid rgb(236, 240, 234);
      }

      .resultado {
      border: 10px solid rgb(0, 87, 128);
      background-color: rgba(56, 17, 226, 0.664);
      padding: 30px;

  }
</style>