public float speed;
private Rigidbody _rb; 
public  Player player;
void Start()
{
   _rb = GetComponent<Rigidbody>(); 
}


void Update()
{
    speed = 10;
    var direction = Vector3.zero;
    
    if (Input.GetKey(KeyCode.W))
    {
        direction += Vector3.back;
    }
    if (Input.GetKey(KeyCode.D))
    {
        direction += Vector3.left;
    }
    if (Input.GetKey(KeyCode.A))
    {
        direction += Vector3.right;
    }
    if (Input.GetKey(KeyCode.S))
    {
        direction += Vector3.forward;
    }
    
    if (Input.GetKey(KeyCode.LeftShift))
    {
        speed = 15;
    }
    _rb.velocity = direction * speed;
}
