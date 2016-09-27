Given the following ViewModel:

```C#
public class Skill
{
	public string Type { get;}
	public string Name { get;}

	public Skill (string name, string skillType)
	{
		Name = name;
		Type = skillType;
	}
}

public class Person: ViewModelBase
{
	private string _LastName;
	public string LastName
	{
		get { return _LastName; }
		set { Set(ref _LastName, value, "LastName"); }
	}

	private string _Name;
	public string Name
	{
		get { return _Name; }
		set { Set(ref _Name, value, "Name"); }
	}

	private Skill _MainSkill;
	public Skill MainSkill
	{
		get { return _MainSkill; }
		set { Set(ref _MainSkill, value, "MainSkill"); }
	}
	   
	public IList<Skill> Skills { get; private set; }

	public ICommand RemoveSkill { get; private set; }
	
	public Person()
	{
		Skills = new ObservableCollection<Skill>();
		RemoveSkill = new RelayCommand<Skill>(s=> this.Skills.Remove(s));
	}	  
}
```

## Bind to a property:
```HTML
<span>{{Name}}<\span>
```

## Bind to a nested property:
```HTML
<span>{{Skill.Name}}<\span>
```

## Bind to a Collection:
```HTML
<div v-for:"skill in Skills">{{skill.Name}}<\div>
```

## Bind to a Command (simple option):
```HTML
<button @:click:"RemoveSkill.Execute(skill)"><\button>
```
