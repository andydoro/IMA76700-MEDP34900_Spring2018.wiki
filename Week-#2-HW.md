**Video:**

https://vimeo.com/269803300

**Code:**

int yellowa = 9;

int reda = 7;

int whitea = 6;

int whiteb = 5;

int redb = 4;

int yellowb = 2;

void setup() {
  
// put your setup code here, to run once:

  pinMode(yellowa, OUTPUT);

  pinMode(reda, OUTPUT);

  pinMode(whitea, OUTPUT);  


  pinMode(whiteb, OUTPUT);

  pinMode(redb, OUTPUT);  

  pinMode(yellowb, OUTPUT);

}

void loop() {

  // put your main code here, to run repeatedly:

{

  digitalWrite(yellowa, HIGH);

  digitalWrite(yellowb, HIGH);

  delay(500);

  digitalWrite(reda, HIGH);

  digitalWrite(redb, HIGH);

  delay(500);

  digitalWrite(whitea, HIGH);

  digitalWrite(whiteb, HIGH);

  delay(500);
  
}

  {

  digitalWrite(yellowa, LOW);

  digitalWrite(yellowb, LOW);

  delay(500);

  digitalWrite(reda, LOW);

  digitalWrite(redb, LOW);

  delay(500);

  digitalWrite(whitea, LOW);

  digitalWrite(whiteb, LOW);

  delay(100);
  

  digitalWrite(yellowa, HIGH);

  digitalWrite(yellowb, HIGH);

  delay(100);
 
  digitalWrite(whitea, HIGH);

  digitalWrite(whiteb, HIGH);

  delay(100);

  }

  {

  digitalWrite(whitea, LOW);

  digitalWrite(whiteb, LOW);

  digitalWrite(reda, HIGH);

  digitalWrite(redb, HIGH);

  }

  {

  digitalWrite(reda, LOW);

  digitalWrite(redb, LOW);

  delay(500);

  digitalWrite(reda, HIGH);

  digitalWrite(redb, HIGH);

  delay(1500);
  

  digitalWrite(yellowa, HIGH);


  digitalWrite(yellowb, HIGH);

  delay(500);

  digitalWrite(reda, HIGH);

  digitalWrite(redb, HIGH);

  delay(500);

  digitalWrite(whitea, HIGH);

  digitalWrite(whiteb, HIGH);

  delay(500);
  
}

  {

  digitalWrite(yellowa, LOW);

  digitalWrite(yellowb, LOW);

  delay(1000);

  digitalWrite(reda, LOW);

  digitalWrite(redb, LOW);

  delay(1000);

  digitalWrite(whitea, LOW);

  digitalWrite(whiteb, LOW);

  delay(1500);

  }

}








