### 3/11/24
* figured out most important features to work on
  * device
    * pulse oximeter
    * gps tracking
    * fall detection
    * analog watch design
    * sleep tracking
  * app
    * care tips
    * learn patient habits - notify when something is out of the ordinary
    * meal tracking
    * assist family caregivers with routines
    * care tip articles
* communicating with dementia patients 
  * <img width="1920" alt="Screenshot 2024-03-11 at 12 23 25 PM" src="https://github.com/duhdon/Donald-Croteau/assets/159322890/f6a3837a-132a-43b4-9dfe-666b0075f063">
  * Dementia affects how people express themselves and understand what is being communicated to them.
  * Verbal communication can be affected by dementia
    * Difficulty finding a word.
    * Creating new words for ones that are forgotten.
    * Repeating a word or phrase (perseveration).
    * Difficulty organizing words into logical sentences.
    * Cursing or using other offensive language.
    * Reverting to the language that was first learned and
    * Talking less than usual.
  * quality and amount of sleep and stress levels can contribute to what kind of day a dementia patient has
  * speak clearly and slowly, using short sentences
  * make eye contact with the person when they're talking or asking questions
  * give them time to respond, because they may feel pressured if you try to speed up their answers
  * encourage them to join in conversations with others, where possible
  * let them speak for themselves during discussions about their welfare or health issues
  * try not to patronize them, or ridicule what they say
  * acknowledge what they have said, even if they do not answer your question, or what they say seems out of context – show that you've     * heard them and encourage them to say more about their answer
  * give them simple choices – avoid creating complicated choices or options for them
  * use other ways to communicate – such as rephrasing questions because they cannot answer in the way they used to
* care tips
  * establish a routine
    * provide a sense of security
    * Establishing a consistent daily routine for activities such as waking up, meals, medication times, and bedtime can help reduce confusion and anxiety. 
    * Incorporate familiar activities and rituals into the routine to provide comfort and stability.
  * Create a safe environment
    * People with dementia may have difficulty with balance, coordination, and judgment, increasing their risk of accidents and falls.
    * Remove potential hazards such as loose rugs, cluttered walkways, and sharp objects.
    * Install safety features like handrails in bathrooms and grab bars near toilets and showers.
    * Consider using locks or alarms on doors and windows to prevent wandering.
      * have separate alarms that report directly to the app
  * Encourage Independence
    * Although dementia may impair cognitive and physical abilities, it's important to support the person's remaining skills and promote independence whenever possible. 
    * Break tasks into manageable steps, provide visual cues or prompts, and offer assistance only when necessary.
    * Encouraging independence can help maintain the person's sense of identity and self-esteem.
  * Use Clear Communication
    * Dementia can affect language comprehension and expression, making communication challenging.
    * Use simple, straightforward language and avoid using jargon or complex sentences. 
    * Speak slowly and clearly, maintaining a calm and gentle tone. 
    * Use nonverbal cues such as gestures and facial expressions to enhance understanding. 
    * Allow the person with dementia enough time to process information and respond, being patient and attentive throughout the conversation.
  * Provide Cognitive Stimulation
    * Engaging in mentally stimulating activities can help preserve cognitive function and promote a sense of purpose for individuals with dementia.
    * Offer a variety of activities tailored to the person's interests and abilities, such as puzzles, word games, arts and crafts, or music therapy.
      * have a list of possible activities on the app
    * Encourage reminiscence by looking at old photographs or listening to familiar music, which can evoke positive memories and emotions.
  * Offer Emotional Support
    * Dementia can be a confusing and frightening experience for both the individual and their caregivers
    * Validate the person's feelings and emotions, even if they seem irrational or unfounded. 
    * Show empathy and understanding, using active listening techniques to acknowledge their concerns and fears. 
    * Reassure the person that they are safe and loved, providing comfort and companionship during moments of distress.
  * Take Care of Yourself
    * Caregiving for someone with dementia can be physically and emotionally demanding, leading to caregiver burnout and stress.
    * Prioritize self-care by setting aside time for relaxation, exercise, and social activities.
    * Seek support from family members, friends, or support groups who can offer assistance and understanding.
    * Consider utilizing respite care services to take regular breaks from caregiving responsibilities and prevent caregiver fatigue.
  * Seek Professional Help
    * Managing dementia care requires specialized knowledge and expertise. 
    * Consult healthcare professionals, such as doctors, nurses, social workers, and dementia specialists, for guidance and support. 
    * They can offer valuable resources, information, and referrals to community services and support groups
    * Consider joining a dementia caregiver support group to connect with others who are facing similar challenges and share experiences and coping strategies.
      * Make a section on the app that can be used to connect caregivers together
        * Make the app available to everyone with the 'extra' features at a subscription price
  * Monitor Health and Medications
    * Individuals with dementia may have complex medical needs and require regular monitoring of their health and medications.
    * Keep track of symptoms, changes in behavior, and any new health concerns.
    * Attend medical appointments with the person to discuss their care plan and address any questions or concerns.
    * Ensure that medications are taken as prescribed, following proper dosage instructions and scheduling regular medication reviews with healthcare providers.
      * app feature where you input the medications, dosage, and schedule, and send notifications when it is time to take each one
  * Plan for the Future
    * As dementia progresses, it's important to anticipate and plan for future care needs and preferences.
    * Discuss advance care planning, including legal and financial matters, with the person and their family members.
    * Consider creating advance directives, such as a living will or durable power of attorney for healthcare, to outline the person's wishes regarding medical treatment and end-of-life care.
    * Explore long-term care options, such as assisted living facilities or memory care units, and make arrangements in advance to ensure smooth transitions as care needs change.

### 2/26/24
* Put tempo document into wiki
* Arduino researching
  * Serial Communication
    * Serial.begin()
      * initializes serial communication between board and computer
      * Defined in the void setup() function, the same place the baud rate is specified
    * Serial.print()
      * Prints data to the serial port
      * Can be viewed in the Arduino IDE Serial Monitor
    * Serial.read() 
      * Reads the incoming serial data
  * GPIO/Pin Management
    * pinMode()
      * Configures a digital pin to behave as an input or output
      * Configured inside the void setup() function
    * digitalRead()
      * Reads the state of a digital pin.
      * Used to, for example, detect a button click
    * digitalWrite()
      * Writes a high or low state to a digital pin
      * Used to switch on or off a component 
    * analogRead()
      * Reads the voltage of an analog pin, and returns a value between 0-1023
      * Used to read analog components
    * analogWrite
      * Writes a value between 0-255
      * Used for dimming lights or setting the speed of a motor
      * Also referred to as PWM, or Pulse Width Modulation.
  * Structure
    * The structure of the Arduino API is based on C++, and can be considered the building block of a program
    * Conditionals
      * Some of the most popular used elements in any program
      * Typically consists of an if and else statement
      * You can use several in your code
    * Loops/Iterations
      * The for and while loops are commonly used to execute a block of code for a set number of times, or while a condition is met
      * To break out of a loop, you can use break. 
    * Comparison Operators
      * Used to compare one property to another
        * != - not equal to
        * < - less than
        * <= - less than or equal to
        * == - equal to
        * > - greater than
        * >= - greater than or equal to
    * Compound operators
      * Consist of two operators, used to perform two operations in the same statement
      * Can, for example, be to add + and assign = a value at the same time.

### 2/22/24
* Arduino research
   * Arduino API
     * Core specific API
       * Every Arduino board needs a "core" or "package" installed in order to program it 
       * Each package has the standard Arduino API, but also a specific API that can only be used with specific boards
   * Arduino software tools
     * A typical workflow
       * Step 1 - install your board. This is installing the right “package” for your board, without this package, you cannot use your board. Installing is done right on the IDE, and is quick and easy
       * Step 2 - Create a new sketch - This is your main program file where you write a set of instructions for the microcomputer to execute
       * Step 3 - Compile your sketch - The code that we write isn’t exactly what it looks like when it gets uploaded, compiling the code checks it for errors, and converts it into binary. If something fails, you will get an error message
       * Step 4 - Upload your sketch - once it is compiled, the code can be uploaded. Here, we connect the board to the computer physically and select the right serial port
       * Step 5 (optional) - Serial monitor - This tool is available in all IDEs and it allows for data to be sent form the board to your computer
  * Quick  reference
    * Most common elements in the standard Arduino API
    * General
      * setup()
        * Where you make program configurations
      * loop()
        * Where your main program is stored, it will run as long as the board is powered
      * delay()
        * Pauses the program for a set number of milliseconds
      * millis()
        * Allows you to have multiple events happening at the same time, without pausing the program
        * Done by measuring the time (in milliseconds) passed since the program started
        * With the use of intervals and continuously storing time for last event, a simple algorithm can be made to have events happening at specific times without pausing the program
      * Functions
        * You can create custom functions that either just executes code and returns to the program, or that returns a result
      * Variable definition
        * Can either be locally or globally
          * Variables defined in the loop() are considered local
          * Variables defined at the top of the sketch are considered global
      * Data types
        * Several different kinds
          * Storing data in int (integer
          * For numbers with a lot of decimals, we can use float
          * To store a string we use the String function
          * For simple switches and true/false, we use booleans
  * Serial communication
      * The easiest way to know what goes on on your board
      * We use the Serial class for this
        * Serial.begin()
          *Initializes serial communication between board and computer. This is defined in the void setup() function, where you specify the speed of communication (baud rate)