# Login model proposal

## Access database:

### Login

```
 email: string;
 password : string;
``` 

## Lean Mood (possibility per company)

### User

```
 email: string;
 roles: string[]; ('admin', 'trainer', 'student')
 trainings: [
    trainingID: string;
    role: string; ('trainer', 'student')
 ];
```

### Training

```
name: string;
markdownContent: string;
files[]: ComplexStructure;
```