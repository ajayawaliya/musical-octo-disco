# musical-octo-disco
using UnityEngine;

public class BikeController : MonoBehaviour
{
    public float speed = 50f;
    public float turnSpeed = 80f;
    public float leanAngle = 30f;

    void Update()
    {
        float move = Input.GetAxis("Vertical");
        float turn = Input.GetAxis("Horizontal");

        transform.Translate(Vector3.forward * move * speed * Time.deltaTime);
        transform.Rotate(Vector3.up * turn * turnSpeed * Time.deltaTime);

        float lean = -turn * leanAngle;
        transform.rotation = Quaternion.Euler(
            transform.rotation.eulerAngles.x,
            transform.rotation.eulerAngles.y,
            lean
        );
    }
}
