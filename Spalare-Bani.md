# Simple Calculator

This is a simple calculator embedded directly in the wiki page.

<form name="calculator">
    <input type="text" name="display" id="display" disabled>
    <br>
    <input type="button" value="1" onclick="addToDisplay('1')">
    <input type="button" value="2" onclick="addToDisplay('2')">
    <input type="button" value="3" onclick="addToDisplay('3')">
    <br>
    <input type="button" value="+" onclick="addToDisplay('+')">
    <input type="button" value="=" onclick="calculate()">
    <input type="button" value="C" onclick="clearDisplay()">
</form>

<script>
    function addToDisplay(value) {
        document.calculator.display.value += value;
    }

    function calculate() {
        try {
            document.calculator.display.value = eval(document.calculator.display.value);
        } catch {
            document.calculator.display.value = "Error";
        }
    }

    function clearDisplay() {
        document.calculator.display.value = "";
    }
</script>
