Angular JS 2
Learning Source :
https://www.youtube.com/watch?v=uD6Okha_Yj0

04/11/2015

- Angular 1 - 2009
- Angular JS 2
	- Shadow DOM Replaces Transclusion
	- ES6 Modules Replaces Angular Modules
	- DeepTree Benchmark (Deep Complex App)
	- View Cash - Performance
	- AngularJS 1 Concepts
		- Controller 	- Provider
		- Factory		- Directive
		- Service 		- Transclusion
		- Module
	
Motivation:
	- Performance
ATScript:
	
	Step 1:
	
	@Component({
		selector: 'foo',	//HTML Tag
		template: new TemplateConfig({url:'/foo.html'});
	})
	class Foo{}

	Step 2:
		
		@Component({
			selector: 'todo-app',  //HTML Tag
			template: new TemplateConfig({url:'/todos.html'});
		})
		class TodoApp{ // ES6 - Controller
			todos;
			constructor(){
				this.todos=['item1','item2'];
			}
		}
	
Code Bootstrapping
		
AngularJS 1.x Bootstrapping
		
			var app=angular.module('app',[]);
			
			<body ng-app='app'></body>
			
			... 
		
AngularJS 2 Bootstrapping
				
1) Create Component:
				
					@Component({
					selector: 'todo-app',  //HTML Tag
					template: new TemplateConfig({url:'/todos.html'});
					})
					
					export class TodoApp{ // ES6 - Controller
					todos;
					constructor(){
						this.todos=['item1','item2'];
						}
					}
				
2) bootstrap:
				
					import {bootstrap} from 'angular';
					import {TodoApp} from 'todoapp';
					bootstrap{TodoApp}
					
					
			
AtScript/ES6 Script Compilation:
				
Steps :
	
1. Create Component
2. Create Template
3. bootstrap
4. Transpilation (May go tomorrow)
				
			Example 2:

				@Component({
					selector: 'name-change',
					template: new TemplateConfig ({url : 'name-change.html'})
				})
				class NameChange{
					name;
					constructor(){
						this.name='';
					}
					changeName(newName){
						this.name=newName;
					}
				}
				
Template:
				
				<div>My name is {{name}}</div>
				
				<div>
					<input #newname type="text">  <!-- Local Variables : Just to the template --> 
					<button (click)="changeName(newname.value)"
							[disabled]="newname=value=='David'"> Change Name </button>
							
				</div>
				
Other (Property Binding):
				<div>
					<input #newname type="text">
					<span [textContent]="newname.value"></span>
				</div>
				
				
		
		
		
		
		
		

	
		