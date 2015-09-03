# Accessing your user's attributes from Twig

You thought we forgot about this did you? <br />
You can easily access your logged-in user attributes from any of your twig templates through the bos_user object.

**Example:**

    <p>Hi {{ bos_user.username }}! Your e-mail is {{ bos_user.email }}. Thank you for using BOSUserBundle!</p>