We separate the code of project into 6 parts:
* Hang(# Hang)
* PrimitiveGenerator
* FreeCameraEntity
* PacmanScript
* CageScript
* food

# Hang
We build up a physics model of a standard tower crane including tower mast, jib, trolley and hook.

## Jib
The player can control the jib to rotate by pressing left arrow or right arrow. Here we set the rotating speed to 10.
```C#
const float MOVE_SPEED = 10f;

void Update()
{
    if (Input.GetKey(KeyCode.LeftArrow))
    {
        this.transform.Rotate(0, -MOVE_SPEED * Time.deltaTime, 0);
    }
    else if (Input.GetKey(KeyCode.RightArrow))
    {
        this.transform.Rotate(0, MOVE_SPEED * Time.deltaTime, 0);
    }
}
```

## Trolley
**1. Control (script)**<br>
The player can control the trolley to move by pressing Q or E. Here we set the rotating speed to 2.<br>
To make sure that the movement of the trolley is always along the jib axis, we place it under the layer of Jib.

```C#
public class Trolley : MonoBehaviour
{

    const float MOVE_SPEED = 2f;
    const float MAX_LIMIT = -0.01119985f;
    const float MIN_LIMIT = -0.1710316f;
    float m_Position;

    void Update()
    {

        m_Position = this.transform.localPosition.y;

        if (Input.GetKey(KeyCode.Q))
        {
            if (m_Position < MAX_LIMIT)
            {
                this.transform.Translate(0, 0, -MOVE_SPEED * Time.deltaTime);
            }
        }
        else if (Input.GetKey(KeyCode.E))
        {
            if (m_Position > MIN_LIMIT)
            {
                this.transform.Translate(0, 0, MOVE_SPEED * Time.deltaTime);
            }
        }
    }
}
```
The constant variable MAX_LIMIT and MIN_LIMIT can make sure the movement of the trolley will not go exceed the range of the jib.<br>

**2. Configurable Joint**<br>
We add a configurable joint on this game object and set the connected body as "trolley-joint-body", which is the game object we create to connect the trolley and the hook.<br>
The following table specifies some parameters we have adjusted:<br>

Parameters|Adjustment
:------------:|:----------------:
Connected Body|trolley-joint-body
X Motion|Locked
Y Motion|Locked
Z Motion|Locked
Angular X Motion|Free
Angular Y Motion|Free
Angular Z Motion|Free

## TrolleyJointBody
This is the object we create to connect between trolley and hook.<br><br>
**1. Configurable Joint**<br>
The following table specifies some parameters we have adjusted:<br>

Parameters|Adjustment
:------------:|:-------:
Connected Body|hook
X Motion|Limited
Y Motion|Limited
Z Motion|Limited
Angular X Motion|Free
Angular Y Motion|Free
Angular Z Motion|Free

**2. Control (script)**<br>
Originally, we try to control the up and down movement by setting the hook's position. However, we notice that if we want to simulate the suspension system with the swaying motion, the parameter "isKinematic" in the rigid body of the hook must be set to false. To solve this issue, we try to manipulate the linear limit of the joint between the trolley-joint-body and the hook.
```C#
public class TrolleyJointBody : MonoBehaviour {

    const float MOVE_SPEED = 2f;

    void Start() {
        var limit = this.GetComponent<ConfigurableJoint>().linearLimit;
        limit.limit = 0;
    }
    
    void Update() {

        // Control
        var limit = this.GetComponent<ConfigurableJoint>().linearLimit;
        
        if (Input.GetKey(KeyCode.UpArrow)) {
            limit.limit -= MOVE_SPEED * Time.deltaTime;
            this.GetComponent<ConfigurableJoint>().linearLimit = limit;
        } else if (Input.GetKey(KeyCode.DownArrow)) {
            limit.limit += MOVE_SPEED * Time.deltaTime;
            this.GetComponent<ConfigurableJoint>().linearLimit = limit;
        }
    }
}
```

## Hook
The hook is used to detect and lift other objects. We divide the functions into two parts below.<br><br>

**1. Detection**<br>
We use a ray to detect if there are objects under the hook within a distance of 1.<br>
Once the object is detected, it will be turned into yellow until the hook leaves.
```C#
void DetectObjects() {
    Ray ray = new Ray(this.transform.position, Vector3.down);
    RaycastHit hit;

    if (Physics.Raycast(ray, out hit, ATTACH_DISTANCE)) {
        if (m_DetectedObject == hit.collider.gameObject) {
            return;
        }
        RecoverDetectedObject();

        if (hit.collider.gameObject.tag == "spirit" || hit.collider.gameObject.tag == "pacman")
        {
            MeshRenderer renderer = hit.collider.GetComponent<MeshRenderer>();
            if (renderer != null)
            {
                renderer.material.color = Color.yellow;
                m_DetectedObject = hit.collider.gameObject;
            }
        }
    } else {
        RecoverDetectedObject();
    }
}

void RecoverDetectedObject() {
    if (m_DetectedObject != null) {
        if (m_DetectedObject.tag == "spirit")
        {
            m_DetectedObject.GetComponent<MeshRenderer>().material.color = Color.white;
        }
        m_DetectedObject = null;
    }
}
```

**2. Attach and Detach**<br>
The space key is to execute the AttachOrDetachObject function.<br>
When attaching objects, we generate a configurable joint to connect the hook and the detected object. And when detaching objects, we destroy this configurable joint so the connection will no longer exist.
```C#
void AttachOrDetachObject() {
    if (m_JointForObject == null)
    { // Attach
        if (m_DetectedObject != null)
        {
            // Create a configurable joint then joint them
            ConfigurableJoint joint = this.gameObject.AddComponent<ConfigurableJoint>();
            joint.xMotion = ConfigurableJointMotion.Locked;
            joint.yMotion = ConfigurableJointMotion.Locked;
            joint.zMotion = ConfigurableJointMotion.Locked;
            joint.angularXMotion = ConfigurableJointMotion.Free;
            joint.angularYMotion = ConfigurableJointMotion.Free;
            joint.angularZMotion = ConfigurableJointMotion.Free;


            joint.autoConfigureConnectedAnchor = false;
            if (m_DetectedObject.tag == "pacman") {
                joint.connectedAnchor = new Vector3(0f, 0f, 0f);
            }
            if (m_DetectedObject.tag == "spirit") {
                joint.connectedAnchor = new Vector3(0f, 0.7f, 0f);
            }
                
            

            joint.connectedBody = m_DetectedObject.GetComponent<Rigidbody>();

            m_JointForObject = joint;

            if (m_DetectedObject.tag == "spirit")
            {
                m_DetectedObject.GetComponent<MeshRenderer>().material.color = Color.red;
            }
            m_DetectedObject = null;
        }
    }
    else
    { // Detach
        if (m_JointForObject.tag == "spirit")
        {
            m_JointForObject.connectedBody.GetComponent<MeshRenderer>().material.color = Color.white;
        }
        GameObject.Destroy(m_JointForObject);
        m_JointForObject = null;
    }       
}
```
It is also worth noting that here we use "tags" to distinguish different types of objects for the different behaviors when attaching and detaching. The connected anchor and the change of color is different depends on which type of object it interacts with.

## Cable
To simulate the tower crane's suspension system, we add a line renderer between the hook and the trolley. The two points of the line is set at the position of the hook and the trolley anytime.
```C#
public class Cable : MonoBehaviour {
    [SerializeField] GameObject hook;
    [SerializeField] GameObject trolley;
    
    void Start() {
        this.GetComponent<LineRenderer>().material.color = Color.black;
    }
    
    void Update() {
        this.GetComponent<LineRenderer>().SetPosition(0, trolley.transform.position);
        this.GetComponent<LineRenderer>().SetPosition(1, hook.transform.position);
    }
}
```

# FreeCameraEntity
The camera angle can be controlled by moving the mouse.<br>
To do this, we first get the player's mouse position using a variable called "m_MousePosition".<br>
```C#
void Start() {
    m_MousePosition = Input.mousePosition;
}
```
The following code shows the angular transformation. The if-else statement states that this will be triggered only when the player is pressing the left button.<br>
```C#
void Update() {
    // Solve mouse movement issue by left button
    if(Input.GetMouseButtonDown(0)) {
        m_MousePosition = Input.mousePosition;
    } else if(Input.GetMouseButton(0)) {
        Vector3 mouseDeltaPosition = m_MousePosition - Input.mousePosition;

        m_HorizontalAngle += mouseDeltaPosition.x * 0.1f;
        m_VerticalAngle = Mathf.Clamp(m_VerticalAngle - mouseDeltaPosition.y * 0.1f, -89f, 89f);
        this.transform.localEulerAngles = new Vector3(m_VerticalAngle, m_HorizontalAngle, 0f);

        m_MousePosition = Input.mousePosition;
    }
}
```
This free-camera-entity is placed under the layer of the jib to simulate the operator's view from the cabin.

# PacmanScript
We first set the variables and event we need.
```C#
float speed = 5f;
Collider[] food;
int pointIndex = 1;
Vector3 LookDirection;
Quaternion targetLook;
bool havingFood = false;
bool noMoreFood = false;
```
When Pacman falls into Cage, it would start scanning the food in Cage and get the position of it.<br>
SearchRadius only need to be bigger than the side length of Cage.
```C#
public void GetNearest() {
    int SearchRadius = 50;
    food = Physics.OverlapSphere(this.transform.position, SearchRadius, 1 << LayerMask.NameToLayer("food"));
    if (food.Length > 0){
        havingFood = true;
    }
}
```
When havingFood is true, Pacman would head to the first food.<br>
Later on, when Pacman eats all the food in Cage, it would stop moving.
```C#
public void moveForward()
{
    LookDirection = this.transform.position- food[pointIndex-1].transform.position;
    targetLook = Quaternion.LookRotation(LookDirection);
    this.transform.rotation = targetLook;
    this.transform.Translate(Vector3.back * Time.deltaTime * speed);
}
void Update()
{
    if(havingFood == true)
        moveForward();
    if (noMoreFood)
        speed = 0f;
}
```
We deal with triggers by the code below.<br>
Since Pacman would first hit Cage, then foods, the first "if" is to check if Pacman fall into Cage.<br>
The second "if" is to check if Pacman moves to the given food position.<br>
The third "if" is to check if the food is the last one.<br>
Otherwise, Pacman heads to the next food.
```C#
public void OnTriggerEnter(Collider other)
{
    GameObject cage = GameObject.Find("cage");
    CageScript cageScript = cage.GetComponent<CageScript>();
    if (other.tag == "cage"){
        GetNearest();
    }
    if (other.transform.position == food[pointIndex-1].transform.position){
        if (pointIndex == food.Length){
            havingFood = false;
            noMoreFood = true;
            Destroy(other.gameObject);
            cageScript.ChangeScore(-1);
        }
        else
        {
            Destroy(other.gameObject);
            cageScript.ChangeScore(-1);
            pointIndex++;
        }
    }
}
```

# CageScript

We first set the variables and event we need.

```C#
[SerializeField] Text m_Score;
public delegate void ScoreEvent(int score);
public event ScoreEvent OnScoreAdded = (s) => { };
private int score;
```
Add the event and it's function to call.
The ShowScore function would make the score display on the window.
```C#
void Awake(){
    OnScoreAdded += HandleOnScoreAdded;
}

private void HandleOnScoreAdded(int score){
    ShowScore(score);
}

public void ShowScore(int score){
    m_Score.text = score.ToString();
}
```
The code below is to make the score work.
```C#
public void OnTriggerEnter(Collider other){
    if (other.tag == "spirit"){
        ChangeScore(1);
        OnScoreAdded(score);
    }
}

public void OnTriggerExit(Collider other){
    if (other.tag == "spirit"){
        ChangeScore(-1); 
        Debug.Log("Score:" + score);
        OnScoreAdded(score);
    }
}

public void ChangeScore(int i){
    score = score + i;
    OnScoreAdded(score);
}
```


# food

This code would be added in spheres. <br>
That's because when spheres hang into the cage, it's layer would be turned into "food" layer.<br>
Since the Pacman would later eat all of food, we have to ensure the food won't roll.<br>
That's, the sphere would be frozen when it hit the floor of cage.

```C#
public class food : MonoBehaviour
{
    Rigidbody m_Rigidbody;

    // Start is called before the first frame update
    void Start()
    {
        m_Rigidbody = this.gameObject.GetComponent<Rigidbody>();
    }

    private void OnCollisionEnter(Collision collision)
    {
        if (collision.gameObject.name == "cage_floor")
        {
            m_Rigidbody.isKinematic = true;
            this.gameObject.GetComponent<SphereCollider>().isTrigger = true;
            this.gameObject.layer = LayerMask.NameToLayer("food");

        }
    }
}
```