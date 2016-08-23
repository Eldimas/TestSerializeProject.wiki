Welcome to the TestSerializeProject wiki!
      
 `[TestMethod]`
        `public void GetSerializeUser()`
        `{`
            `//Arrange`
            `var userRepository = new UserRepository();`

            `var user = new User();`
            `user.Id = 1;`
            `user.Name = "User name";`
            `//что-то добавил`

            `var extended = "{\"Id\":1,\"Name\":\"User name\"}";`

            `//Act`
            `var actual = userRepository.GetSerializeUser(user);`
            `//Assert`
            `Assert.AreEqual(extended, actual);`
        `}`