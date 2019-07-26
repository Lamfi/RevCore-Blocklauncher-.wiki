#  **API**

Модули:
<p><b>Player</b></p>

* Player.onBlock(id) - данный метод позваляет вернуть boolean значение true/false в случае если игрок стоит на блоке который мы указали
* Player.seeSky() - возращает true/false если игрок по кординатам видит небо,полезно для модов на реализм.
* Player.setMaxHealth(health) - устанавливает максимальное возможное количество жизней.
* Player.setHealth(health) - устанавливает хп игроку. 1- 0.5 сердешка
* Player.getPoisition() - хранит в себе объект из кординат x,y,z,relevant: округленные x,y,z
* Player.getPointed() - хранит в себе объект с подобъектами vec:x,y,z. block:id,data,side,x,y,z. entity.
<p><b> Пример </b></p>
<p> var coords = Player.getPointed() </p>
<p> print(coords.block.id)//в принте выдаст айди блока на который мы смотрим</p>
