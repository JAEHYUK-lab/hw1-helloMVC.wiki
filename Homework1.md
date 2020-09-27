과제1.Servlet 웹 애플리케이션
1692016 김재혁입니다.

# DoRegister.java

//registerForm.jsp에서 입력한 값을 받아온다.

		String id = request.getParameter("id");
		String password = request.getParameter("password");
		String name = request.getParameter("name");
		String gender = request.getParameter("gender");
		String email = request.getParameter("email");

//CustomerService.java에서 set한 값들을 불러온다.

		CustomerService service = (CustomerService) CustomerService.getInstance();
		Customer customer = service.register(id, password, name, gender, email);

//id나 password를 입력하지 않으면 error 페이지

		if(id.isEmpty() || password.isEmpty()) {
			page = "/view/error.jsp";
			request.setAttribute("id", id);
		}

//id와 password 둘 다 입력했으면 회원가입 완료 페이지

		else {
			page = "/view/registerSuccess.jsp";
			request.setAttribute("customer", customer);
		}

## CustomerService.java

//customers HashMap에 값을 저장

	public Customer register(String id, String password, String name, String gender, String email) {
		Customer customer = new Customer(id, password, name, gender, email);
		
		customer.setId(id);
		customer.setPassword(password);
		customer.setName(name);
		customer.setGender(gender);
		customer.setEmail(email);
		
		addCustomer(customer);
		
		return customer;
	}

