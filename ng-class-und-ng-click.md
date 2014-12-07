Liste mit Items, die beim Anklicken ihre Klasse ändern und unter anderem eine Funktionen ausüben.

Das HTML

```html
<ul>
	<li data-ng-repeat="item in items">
		<span 	class="some-default-css-class" 
				data-ng-class="{'active' : item.active, 'inactive' : !item.active}" 
				data-ng-click="clickFunction(item)">
			{{item.name}}
		</span>
	</li>
</ul>
```

Das Javascript

```javascript

scope.items = {
	{name: 'item1',
	 active:	false
	},
	{name: 'item2',
	 active:	false
	},
	...
}

scope.clickFunction = function(item) {
	// toggle state of item
	item.active = !item.active
	
	// do other stuff
}
```

Der click Function kann ein Objekt übergeben werden. Tatsächlich wird nur eine Referenz übergeben und eine Änderung an diesem Objekt ändert das Original Objekt innerhalb von ``scope.items``.  
**ng-class** evaluiert den Inhalt als *expression* und entscheidet welche Klassen zum **class** Attribut hinzugefügt werden oder nicht.
