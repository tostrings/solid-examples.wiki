# LSP1 DOCUMENTAÇÃO

--- 

Olá, este princípio e bem simples, devemos entender basicamente que NÃO devemos sobrescrever métodos de classes bases, como por exemplo:

```
package com.solid.lsp.bad;

public class Square extends Rectangle {

	@Override
	public void setWidth(double width) {
		super.setHeigth(width);
		super.setWidth(width);
	}
	
	@Override
	public void setHeigth(double heigth) {
		super.setWidth(heigth);
		super.setHeigth(heigth);
	}
}
```

a classe `Square` estende `Rectangle` e sobrescreve 2 métodos o `setWidth` e o `setHeigth`, tentando adaptar um `Square` em um `Rectangle`, quando usamos essa classe da seguinte forma:

```
public static void main( String[] args ){

		Rectangle rec = new Rectangle();
		rec.setWidth(10);
		rec.setHeigth(15);
		//should print 150
		
		Rectangle square = new Square();
		square.setWidth(10);
		square.setHeigth(15);
		//should print 150 but will print 225
		
		printArea(square);
		printArea(rec);
    }


	public static void printArea(Rectangle rec) {
		System.out.println(rec.area());
	}
```

temos um resultado estranho, pois `Square` sobrescreve métodos da classe base e muda seu comportamento.

**Resumindo**

Quando nos deparamos com uma situação em que já temos um Retângulo e nosso cliente FALA que necessita de um quadrado, talvez de cara muitos já pensem em estender de retângulo mas como mostrado no exemplo **bad** isso pode trazer complicações.

Uma ideia bem legal e pensarmos assim, *"Uma classe tem um"* e não *"Uma classe e um** quando falamos *e um* talvez já pensemos em herança.

**Good**

Existe várias forma de fazer um designer melhor para essa situação, escolhi fazer usando `interface` saquem [aqui](https://github.com/codless/solid-examples/blob/master/lsp/lsp1/src/main/java/com/solid/lsp/good/Area.java)

Criei uma interface chamada área

```
package com.solid.lsp.good;

public interface Area {

	public double result();
}
```
Criei novas implementações 

```
public class Square implements Area {

	private final double side;

	public Square(double side) {
		this.side = side;
	}

	@Override
	public double result() {
		return side * side;
	}
}
```
Implementação do rectangle

```
public final class Rectangle implements Area {

	private final double heigth;
	private final double width;

	public Rectangle(double heigth, double width) {
		this.heigth = heigth;
		this.width = width;
	}

	public double getHeigth() {
		return heigth;
	}

	public double getWidth() {
		return width;
	}

	@Override
	public double result() {
		return this.heigth * this.width;
	}
}
```

Dessa forma um `Square` e um `Rectangle` *TEM  ÁREA* ou qualquer outra funcionalidade.

a classe cliente ficaria mais ou menos assim:

```

public class App {

	public static void main( String[] args ){

		Rectangle rec = new Rectangle(10, 15);
		//should print 150
		
		Square square = new Square(10);
		//should print 100
		
		printResultOfArea(square);
		printResultOfArea(rec);
    }
	
	public static void printResultOfArea(Area area) {
		System.out.println(area.result());
	}
}
```