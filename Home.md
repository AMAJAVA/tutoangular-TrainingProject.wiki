Welcome to the tutoangular-TrainingProject wiki!
+ npm install --save bootstrap@3 ==> installer bootstrap@3
+ ng generate component compnent_name ==> commande permettant de créer dun composant directement sous le composant principale
+ ng serve ==> lancer le serveur de teste sur le port 4200
+ the selector attribute of the component behave like CSS selector, so angular recognize the selector in the component.html ==> Si nous mettons le selector entre [], comme pour CSS, il se transforme en attribut et il doit être appleler comme un attribut dans une balise html 
+ For component we should use element selector 
+ There are types of databinding between typescript Code and template html : 
	- outputData(from typeScript to html) :: string Interpolation {{data}} or property Binding ([property]="data") ==> il faut pas mixer les deux pour une m^me balise ou propriété HTML
	- React to Events : Event Binding ((event) = "expression")
	- Two-Way-Binding ([(ngModel)] = "data") ==> FormsModule is Required for Two-Way-Binding!, ngModel called an angular directives
+ [] ===> les crochet signifie property binding
+ () ===> les parenthèses signifient event binding
+ <variable-type> ==> permet de caster une variable à un type connue 
+ $event ==> permet de fetcher les évenements sur des éléments HTML
+ Directives are Instruction in the DOM
+ *ngIf ==> Directives that check if a condition is realised to show or not a composant/property ==> it's a structural directive 
+ *ngIf="expression; else marker" ==> allow to display a template if the condition doesn't fulfilled 
+ Unlike structural directives, attribute directives don't add or remove elements. They only change the element they were placed on.
+ ngStyle is an attribute directive that allow a dynamic styling of a property
+ ngClass is an attribute directive tha add a class to a html balise if a condition is fulffilled 
+ *ngFor is a structural directive
+ We can add custom event directive 
+ We can use proprety binding to bind data to our personal data 
+ By DEFAULT all property of a component are accessible only inside the component not from outside the component
+ The dicorator @Input() property allows us to access a property from outside of the component. We can pass a string to the Input to assign an alias to our property
+ The dicarator @Output() property allow us to make a property listenable from outside of the current component. We can pass a string to the Output to assign an alias to our property
+ CSS property normaly applicated to all property of the document but with angular css is forced to applicate rules only to the composent where the styles are defined. ==> Angular encapsulat property with classes named by component which allow to force the CSS rules to be applicable only for the component
+ The Behavior of CSS with angular can be changed if we add the property encapsulation : ViewEncapsulation.None to the decorator @Component
+ We can add a local reference to any HTML property of a template with adding # ==> this reference could be used where ever we want inside the template
+ In Angular 8+, the @ViewChild() syntax needs to be changed slightly: Instead of: @ViewChild('serverContentInput') serverContentInput: ElementRef; use @ViewChild('serverContentInput', {static: true}) serverContentInput: ElementRef;
The same change (add { static: true } as a second argument) needs to be applied to ALL usages of @ViewChild() (and also @ContentChild()) IF you plan on accessing the selected element inside of ngOnInit(). If you DON'T access the selected element in ngOnInit (but anywhere else in your component), set static: false instead! If you're using Angular 9, you only need to add { static: true } (if needed) but not { static: false }.
+ @ViewChild('reference', {static:true/false}) : allow us to access directly to a reference defined in a template from the component
+ Everything placed betwen the openning and closing tag of your own component is lost by default. Angular will not take care about it but we can change it using a special directive named ng-content 
+ @ContentChild
+ We can't have more than one structural directive on the same element (*ngIF and *ngFor for example)
+ We can use the property directives ngClass and ngStyle in the same element 
+ It's better to user renderer to manipulate element than to manipulate directly the element. ==> read more about Renderer class !!!
+ HostBinding('value') myValue; est exactement identique à [value]="myValue"  Et HostListener('click') myClick(){ } est exactement identique à (click)="myClick()" 
+ HostBinding et HostListener sont écrits dans des directives et les autres (...) et [..] sont écrits dans des modèles (de composants).
+ *ngIF behind the scenes behave like : <ng-template [ngIf]="XXX"> ... </ng-template> 
+ When we build a new custom structural directive we need to be sure that the Input set method has the same name as the Selector of the Directive
+ANgular Dependency Injector is a hierarchical injector that means if we provide a service in same component angular framework create instance of this service for this component and all the child of this component==> The same instance of the service provided is shared between the component and all it's children. If a service is provided by the app.Module component the same instance will be shared in the applciation and it's components
+ To inject service in something it has to have a metadata : a component has a metadata thanks to @component, a Directive has a metadata thinks to @Directive but a service hasn't a metadata
+ To inject something into a Service you need to use a particular Decorator called @Injectable ==> this decorator is used in the service that receive the injection
+ In the last Angular recommandation, it's recomanded to use the @Injectable decorator even if a service will not inject other service or component
+ ng g s ServiceName --nospec : generate a service with commande line
+ Array.slice() ==> allow to get a copy of the array and not the referenced array in the memory
+ Array.push(... arrayOfitems) ==> add a list of item from an arrayOfItems to the Array. The ... called the spread operator it allow to convert table to a list of items
+ 