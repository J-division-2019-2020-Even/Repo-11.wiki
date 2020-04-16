#include <Servo.h>

Servo servo1;

Servo servo2;

int buzzer=14;

int pos = 0;

void setup() {

  pinMode(1,INPUT);

  pinMode(2,INPUT);

  pinMode(3,INPUT);

  pinMode(4,INPUT);

  pinMode(5,INPUT);

  pinMode(6,INPUT);

  pinMode(9,INPUT);

  servo1.attach(10);

  servo2.attach(11);

  pinMode(12,OUTPUT);

  pinMode(13,OUTPUT);

  Serial.begin(9600);

}

void loop() {

  Serial.println("Press Button 1 for Juice A and full glass\n ");

  Serial.println("Press Button 2 for Juice A and half glass\n ");

  Serial.println("Press Button 3 for Juice B and full glass\n ");

  Serial.println("Press Button 4 for Juice B and half glass\n ");

  Serial.println("Press Button 5 for MIX Juice  and full glass\n ");

  Serial.println("Press Button 6 for MIX Juice  and half glass\n ");

  int a=digitalRead(1);

  int b=digitalRead(2);

  int c=digitalRead(3);

  int d=digitalRead(4);

  int e=digitalRead(5);

  int f=digitalRead(6);

  int g=digitalRead(9);

  if(a==HIGH || b==HIGH || c==HIGH || d==HIGH || e==HIGH || f==HIGH)

  {

  if(a==HIGH && g==HIGH)  //for juice A and full glass

    {

      Serial.println("5 seconds to reach under juice A dispenser\n ");

      digitalWrite(13,HIGH);

      digitalWrite(12,LOW);

      delay(5000);

      digitalWrite(13,HIGH);

      digitalWrite(12,HIGH);

      Serial.println("juice A dispenser is opening and juice A is dispensing till full glass\n ");

     for (pos = 0; pos <= 90; pos += 1)// goes from 0 degrees to 90 degrees and open the dispenser of juice A
      
     {

     servo1.write(pos);
              
      delay(100);
                      
      }
       
     


delay(6000);
       
     



for (pos = 90; pos >= 0; pos -= 1)// goes from 90 degrees to 0 degrees and closes the dispenser of juice A

       { 
     servo1.write(pos);
              
         


     delay(100);
                      
        }
       
     

   Serial.println("5 seconds to reach at collecting section \n ");

      digitalWrite(13,LOW);

      digitalWrite(12,HIGH);

      delay(5000);

      digitalWrite(13,HIGH);

      digitalWrite(12,HIGH);

    }



if(b==HIGH && g==HIGH)//for juice A and half glass

    {

      Serial.println("5 seconds to reach under juice A dispenser\n ");

      digitalWrite(13,HIGH);

      digitalWrite(12,LOW);

      delay(5000);

      digitalWrite(13,HIGH);


      digitalWrite(12,HIGH);

      Serial.println("juice A dispenser is opening and juice A is dispensing till half glass\n ");
     
       


for (pos = 0; pos <= 90; pos += 1)  // goes from 0 degrees to 90 degrees and open the dispenser of juice A

       {

        servo1.write(pos);
              
        

       delay(100);
                      
        }
       
        
       delay(3000);
       
       

      for (pos = 90; pos >= 0; pos -= 1) // goes from 90 degrees to 0 degrees and closes the dispenser of juice A

       {

        servo1.write(pos);
              
         
        delay(100);
                      
        }
       
      Serial.println("5 seconds to reach at collecting section \n ");

      digitalWrite(13,LOW);

      digitalWrite(12,HIGH);

      delay(5000);

      digitalWrite(13,HIGH);

      digitalWrite(12,HIGH);

    }

    if(c==HIGH && g==HIGH)  //for juice B  and full glass

    {

      
     Serial.println("2.5 seconds to reach under juice B dispenser\n ");

      digitalWrite(13,HIGH);

      digitalWrite(12,LOW);

      delay(2500);

      digitalWrite(13,HIGH);

      digitalWrite(12,HIGH);

      Serial.println("juice B dispenser is opening and juice B is dispensing till full glass\n ");
     
       


     for (pos = 0; pos <= 90; pos += 1)  // goes from 0 degrees to 90 degrees and open the dispenser of juice B

       {

        

       servo2.write(pos); 
             
        

       delay(100); 
                     
        }
       
       
       delay(6000);
       
       
       for (pos = 90; pos >= 0; pos -= 1) // goes from 90 degrees to 0 degrees and closes the dispenser of juice B

       
      { 
       servo2.write(pos); 
             
        
       delay(100); 
                     
        }
       
      Serial.println("2.5 seconds to reach at collecting section \n ");

      digitalWrite(13,LOW);

      digitalWrite(12,HIGH);

      delay(2500);

      digitalWrite(13,HIGH);

      digitalWrite(12,HIGH);

    }


    if(d==HIGH && g==HIGH)  //for juice B  and half glass

    {

      

     Serial.println("2.5 seconds to reach under juice B dispenser\n ");

      

     digitalWrite(13,HIGH);

      

     digitalWrite(12,LOW);

     

      delay(2500);

      
     digitalWrite(13,HIGH);

      
      digitalWrite(12,HIGH);

      

       Serial.println("juice B dispenser is opening and juice B is dispensing till half glass\n ");
     
       

       for (pos = 0; pos <= 90; pos += 1)  // goes from 0 degrees to 90 degrees and open the dispenser of juice B

       {

       
     servo2.write(pos); 
             
        

     delay(100); 
                     
        }
       
       delay(3000);
       
       for (pos = 90; pos >= 0; pos -= 1) // goes from 90 degrees to 0 degrees and closes the dispenser of juice B

       {
      
       servo2.write(pos); 
             
         
        delay(100);
                      
        }
       
      Serial.println("2.5 seconds to reach at collecting section \n ");

      digitalWrite(13,LOW);

      digitalWrite(12,HIGH);

      delay(2500);

      digitalWrite(13,HIGH);

      digitalWrite(12,HIGH);

    }

    if(e==HIGH && g==HIGH)  //for Mix juice   and Full glass

    {

      Serial.println("2.5 seconds to reach under juice B dispenser\n ");

      digitalWrite(13,HIGH);

      digitalWrite(12,LOW);

      delay(2500);

      digitalWrite(13,HIGH);

      digitalWrite(12,HIGH);

      

       Serial.println("juice B dispenser is opening and juice B is dispensing\n ");
     
       

      for (pos = 0; pos <= 90; pos += 1)  // goes from 0 degrees to 90 degrees and open the dispenser of juice B

       {

        servo2.write(pos); 
             
        delay(100); 
                     
        }
       
       delay(3000);
       
       
        for (pos = 90; pos >= 0; pos -= 1) // goes from 90 degrees to 0 degrees and closes the dispenser of juice B

       { servo2.write(pos);
              
         
        delay(100); 
                     
        }

      Serial.println("2.5 seconds to reach under juice A dispenser\n ");

      
     digitalWrite(13,HIGH);

      
     digitalWrite(12,LOW);
      delay(2500);
      digitalWrite(13,HIGH);
      digitalWrite(12,HIGH);
      Serial.println("juice A dispenser is opening and juice A is dispensing \n ");
       
        for (pos = 0; pos <= 90; pos += 1)  // goes from 0 degrees to 90 degrees and open the dispenser of juice A
       {
          

        servo1.write(pos);              
         

        delay(100);                      
        }
       
       delay(3000);
       
       
      for (pos = 90; pos >= 0; pos -= 1) // goes from 90 degrees to 0 degrees and closes the dispenser of juice A

       { 
        servo1.write(pos);              
         
         delay(100);                      
        }
      Serial.println("5 seconds to reach at collecting section \n ");
      digitalWrite(13,LOW);
      digitalWrite(12,HIGH);
      delay(5000);
      digitalWrite(13,HIGH);
      digitalWrite(12,HIGH);
    }



    if(f==HIGH && g==HIGH)  //for Mix juice   and Full glass
    {
      Serial.println("2.5 seconds to reach under juice B dispenser\n ");

      digitalWrite(13,HIGH);

      digitalWrite(12,LOW);

      delay(2500);

      digitalWrite(13,HIGH);

      digitalWrite(12,HIGH);

      Serial.println("juice B dispenser is opening and juice B is dispensing\n ");
     
       for (pos = 0; pos <= 90; pos += 1)  // goes from 0 degrees to 90 degrees and open the dispenser of juice B

       {

        servo2.write(pos); 
             
        delay(100);
                      
        }
       
       delay(1500);
       
       for (pos = 90; pos >= 0; pos -= 1) // goes from 90 degrees to 0 degrees and closes the dispenser of juice B

       { 

         servo2.write(pos);  
            
         delay(100); 
                     
        }

      Serial.println("2.5 seconds to reach under juice A dispenser\n ");

      digitalWrite(13,HIGH);

      digitalWrite(12,LOW);

      delay(2500);

      digitalWrite(13,HIGH);

      digitalWrite(12,HIGH);

      Serial.println("juice A dispenser is opening and juice A is dispensing \n ");
       
        for (pos = 0; pos <= 90; pos += 1)  // goes from 0 degrees to 90 degrees and open the dispenser of juice A

       {
        
       servo1.write(pos); 
             
        delay(100);
                      
        }
       
       delay(1500);
       
       for (pos = 90; pos >= 0; pos -= 1) // goes from 90 degrees to 0 degrees and closes the dispenser of juice A

       { servo1.write(pos); 
             
         delay(100);
                      
        }

      Serial.println("5 seconds to reach at collecting section \n ");

      digitalWrite(13,LOW);

      digitalWrite(12,HIGH);

      delay(5000);

      digitalWrite(13,HIGH);

      digitalWrite(12,HIGH);

    }

     if(g==HIGH)  //For buzzer output after glass reach collection section

     {

      Serial.println("Allert with buzzer  \n ");


    for(pos=0;pos<5;pos++)

    {

    tone(buzzer,450);

    delay(1000);

    notone(buzzer);

    delay(1000);
  
    }

     }

  }
  
}