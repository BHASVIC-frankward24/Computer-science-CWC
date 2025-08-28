# Computer-science-CWC
## I was unable to attatch the the Unity project to this repository as it was somehow nearly 2GB and github only allows files up to 100MB Please let me know how I can upload it instead  
## Notes  
### Sprite sheets are numerous sprites put into one image file, more efficient than using a different image file for each sprite  
### Animator componetnt needed to animate your charecter, RigidBody2D component needed for gravity and colliding with other objects/instances (freezing Z rotation stops things from faling over)  
### CapsualCollider2D (Without the 2D there means it's 3D) is also used to collide with other instances/objects, used to walk on the ground and recudes the amount of times it clips into BoxCollider2Ds  
### To link a script to your object you need to drag it into the inspector and add it as a component  
### ctrl + d duplicates selected instances and holding down v whilst dragging an object helps clip it to the edge of another  
### You can impliment audio into the game with the AudioSource component  
### Movement controls in the video are pre-set to A and D or left and right arrows for horizontal movement (Using the lines: "movementX = Input.GetAxisRaw("Horizontal");" and "transform.position += new Vector3(movementX, 0f, 0f) * movementForce * Time.deltaTime;" However this is based off your frame rate)  
### Variables, functions and classes work the same as in java  
### Debug.Log(""); is used as the print function, though you can also just use print("");  
### Starting functions start with Awake(), before using Start()  
### Update() is excecuted each frame  
### you can get and set data in components by using them as if they were a class  
### You can get the data from other classes easier with teh "GameObject.FindWithTag()" function  
### [SerializeField] Lets the following line be editted in the inspector of an object if it is private  
### IEnumerator lets you add a delay before a line (or more) of code is executed  
### to spawn an enemy use the line "spawnedMonster = Instantiate(monsterReference[randomIndex]);"  
### Code to jump: "myBody.AddForce(new Vector2(0f, jumpForce), ForceMode2D.Impulse);"  
### Code for a player hitting an enemy: "private void OnCollisionEnter2D(Collision2D collision)  
###    {  
###        if (collision.gameObject.CompareTag(GROUND_TAG))  
###        { 
###            isGrounded = true;  
###        }  
###        if (collision.gameObject.CompareTag("Enemy"))  
###        {  
###            Destroy(gameObject);  
###        }  
###    }"  
### Or if the enemy has "Is Trigger" ticked on their collider: "private void OnTriggerEnter2D(Collider2D collision)  
###     {  
###         if (collision.gameObject.CompareTag("Enemy"))  
###         {  
###             Destroy(gameObject);  
###         }  
###     }"  
### code to remove a player/enemy that goes too far: "private void OnTriggerEnter2D(Collider2D collision)  
###    {  
###        if (collision.CompareTag("Enemy") || collision.CompareTag("Player"))  
###            Destroy(collision.gameObject);  
###    }"  
### Code to load a scene: "SceneManager.LoadScene("SampleScene");"  
### 
