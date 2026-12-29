# HomePro

Use your HomePro account from an AI assistant. Ask about your home record, get a price range for a job, request a quote, book an open time. If you run a pro company, a rental company, an HOA board, or a realtor or partner account on HomePro, the same connection can work with those tools too.

HomePro is a hosted service. This repository holds only the connection files. There is no source code here and nothing to install or run.

## Server

    https://www.thehomeproai.com/api/mcp

Streamable HTTP. Sign in with OAuth 2.1 (PKCE, dynamic client registration). Use the www address, because the bare domain redirects. You need a HomePro account.

## What you control at sign-in

The sign-in page shows one block for each kind of tool your account qualifies for: your home, your pro business, your rental company, your realtor and partner tools, your rental as a renter, and homes you own that a manager runs. Each block has a read permission and a make-changes permission. You can untick any of them. The make-changes box for your home starts unticked.

An assistant only gets tools for roles your account really holds, and only for the kinds you ticked. A tool you did not allow is not listed and is refused if called. An assistant can only use homes, jobs, leases and companies that already belong to your account.

## How changes work, and what is not checked

The server lists up to 410 tools, counting every role. Most only read. The ones that send, share, publish, delete or change access are listed by name below. Some tools only appear when a feature is switched on, so a person may see fewer.

- 121 of the 125 do nothing on the first call and answer with plain words to read back to you. They run on a second call that carries confirmed: true.
- The tools that send something to another person also need a confirmation token. The first call returns it. It only works for the same account, the same tool and the exact same details, for 15 minutes. If the details change, it stops working.
- Four tools save to your home record on the first call with no read-back step: add_asset, add_task, log_service and remember. The server tells the assistant to ask you first, but it does not enforce that.
- Two more tools act on the first call, on the person's own AI helpers only: run_my_helper starts a helper now, and teach_my_helper saves new instructions for a helper or pauses it. A helper's own actions that reach a person or cost money still wait for a yes.
- HomePro cannot see your conversation, so it cannot check that you said yes. The read-back and the token are built so an assistant has to show you the details before it can act. Whether it waits for your answer is up to the assistant and the app it runs in. Your AI app may also ask you to approve each tool call. HomePro does not control that.

## Tools that send, share, delete or change access

Every tool here can change something. Where a tool is shown with "token", it needs the confirmation token described above.

### Send a message, request or notice to another person

Homeowner and family

- request_quote (token): sends a quote request for a job to the area's HomePro pro. The pro sees the job and the ZIP code, and not your name or address until you accept a price.
- book_time (token): books an open time on a pro's calendar. The pro gets the home's address.
- send_pro_followup (token): sends the pro a short follow-up in the job chat.
- job_action (token): messages a pro on a job, approves or declines a price change, or reports a problem. Saying the work is finished, and paying, stay in the HomePro app.
- ask_hoa_approval (token): sends your HOA board a change request, such as a new fence.
- reply_hoa_violation (token): sends your reply to an HOA violation notice, and can tell the board it is fixed.
- cast_hoa_vote (token): casts your home's vote in an open HOA vote. One vote per home, and it cannot be changed.
- task_approve_email (token): approving sends the email a HomePro helper wrote to another person, from HomePro, word for word. Denying sends nothing.

Pro business

- send_quote_options (token): sends a customer two or three options for a job.
- send_invoice (token): sends a draft invoice to the customer. Its total becomes the job's price.
- reply_in_thread (token): sends a customer a message on a job thread, from the business.
- move_visit (token): moves a job to a new day and time. The customer is told.
- approve_marketing_campaign (token): sends a marketing campaign by email, text or both to past customers and the business's list, under unsubscribe and text consent rules.
- reorder_parts (token): makes a purchase order and sends it to a supplier.
- offer_service_part (token): sends a homeowner the part number installed on a job, for their review.
- register_install_warranty (token): sends a homeowner a warranty registration for what was installed.
- ask_home_brief_ok (token): asks a household for permission to see their home brief. They get a note in the app and an email.

Realtor and partner

- send_to_follow_up_boss (token): sends one client and the agent's note to the agent's own Follow Up Boss account.
- invite_value_email_client (token): emails one past client an invite to get monthly home value emails.
- send_inspection_report (token): sends a delivered inspection report to the buyer, with a free link to set up their HomePro home.

Rental company, property manager and HOA board

- message_tenant (token): writes to a tenant. They get a notice.
- send_rent_reminder (token): emails tenants who still owe this month, and texts those who turned texts on.
- reply_to_prospect (token): replies to a rental prospect as a person. The reply goes through a fair housing check first.
- send_emergency_pro (token): texts and alerts a checked HomePro pro to come to an open emergency.
- assign_punch_item (token): gives a punch list item to a subcontractor with a private link.
- decide_hoa_request (token): approves or declines a homeowner's change request. The homeowner gets an email.
- send_hoa_violation_notice (token): emails a violation notice letter to the people at a home.

Renter and owner of managed homes

- message_landlord (token): sends the renter's landlord or manager a message.
- request_repair (token): sends a repair request to the landlord.
- decide_repair (token): says yes or no to a repair waiting on an owner's OK. On a yes with a vendor chosen, the job goes to the vendor right away and the manager is told.

Crew and sales

- crew_extra_work (token): tells the office about extra work a customer may want.
- crew_report_problem (token): reports a problem on a job to the office.
- crew_mark_done (token): marks a job done. The customer is told.
- crew_ask_time_off (token): asks the office for time off.
- crew_decide_time_off: approves or declines a time off request, with a note the worker sees.
- rep_deal_promises (token): sets the promises made to a customer on a deal, which the crew reads.
- rep_build_options (token): builds Good, Better and Best options for a deal to show the customer.
- rep_quote_deal (token): puts a quote on a deal. A discount over the limit sends the owner an alert.

Setup, helpers and newer tools

- send_links: emails many people their own HomePro link at once, such as renters, owners, a pro's customers or a partner's clients. For customers and clients, the person must say they agreed to hear from them.
- invite_people: emails invites to a pro's team, a rental company's staff, a partner's coworkers, or the homes in an HOA. Each person gets their own sign-in and sees only what their role allows.
- invite_teammate: emails a coworker an invite to a partner's team. Team leads only.
- send_invoice_reminder: sends one customer a reminder about an open invoice, from the business.
- send_draft_quote: sends the customer a quote that was drafted with draft_quote.
- reply_to_request: replies to a new request with a price and picks up the job.
- mark_on_my_way: texts the customer that the pro is on the way, with the minutes.
- ask_for_review: asks one customer to review a finished job.
- answer_local_price: when the homeowner says yes to a local business's price, emails that business the homeowner's name, address and contact details.
- change_visit: moves, skips or stops a repeat visit. A move or a note is emailed to the pro when HomePro has the pro's email.
- create_work_order: makes a work order for a property and can send it to a vendor right away. Over the owner's limit, the owner is asked first.
- send_a_pro: sends an existing work order to its vendor, or to the owner first when it is over their limit.
- ask_vendor_prices: emails up to three of the company's vendors a private link to price open repairs.
- pick_vendor_price: picks one vendor's price. The job goes to that vendor, or to the owner first when over their limit.
- send_owner_statement: emails every owner on file the link to their statement for a month.
- send_setup_link: makes a free home setup link for a buyer and returns the link to send.
- share_home_report: emails a client the home report the realtor made for them.
- send_written_report: emails a finished inspection report to its client with a private link.
- set_second_visit: picks the time for a second inspection visit and tells the buyer and seller sides.
- finish_second_visit: records what the inspector found on a second visit and tells the buyer side.
- email_build_buyer: emails a builder's buyer their private link and what waits on them. Two a day at most.
- send_client_report: emails a client the home report a partner made for them.
- make_value_report: makes a home value report for a client. The agent can then share or email it.
- record_build_payment: records a payment on a build. The buyer sees that payment on their page.
- answer_my_helper: says yes or no to one thing a helper is waiting on. A yes may send a message, book or change something.
- join_pro_waitlist: puts the person on a waitlist. HomePro emails them when a pro joins.

### Publish, share or show to others

- leave_review (token): posts a 1 to 5 star review, with an optional comment, on the pro's public page.
- post_review_reply (token): posts a public reply to a review on HomePro or Google, with the business's name on it.
- share_value_report: turns a share link on, or off, for a realtor's value report. A new link each time. Nothing is sent. The agent sends the link.
- create_buyer_handoff_link (token): makes the one-time link a buyer opens to take over the home's record. It replaces any open link made before.
- post_hoa_minutes: posts meeting minutes that every home in the HOA can read.
- create_hoa_vote: creates a vote that homes in the HOA see when it opens.
- create_open_house and set_open_house_status: set up, close or reopen a sign-in page for open house visitors.
- crew_decide_time_off: approves or declines a time off request, with a note the worker sees.
- reopen_repair: reopens a closed tenant repair request, with the same history, job and pro.
- update_hoa_violation: changes a violation, including notes the home can see.
- set_repair_promise: sets the time a tenant repair will be handled by. The tenant sees it.

- post_open_spot: posts an open day, a cancelled spot or a group price that homes nearby can see.
- close_open_spot: takes down an open spot the pro posted.
- set_my_look: sets the person's color and hello words. For a business or rental company, their customers and renters see it too.
- update_build_step, add_build_change and add_build_bill: change a build timeline, add a change order, or add a progress bill. The buyer sees these on their page.

### Delete, remove, stop or cancel

- dismiss_inbox_email: removes one forwarded email from the home's inbox and deletes its attached files. This cannot be undone.
- stop_task: stops a HomePro helper task. Nothing more runs or is sent.
- cancel_emergency_pro: cancels the emergency request sent to a pro, so another pro can be asked.
- end_hoa_vote: closes an open HOA vote now, or cancels one that has not ended.
- edit_on_call: adds or removes a person on the emergency on-call list, or changes the order and timing. Nobody is paged by this.
- set_tax_area (token): adds, changes or removes a tax rate for a ZIP code or city.
- review_service_part: approves or declines a pending pro installation, or discards a guest part draft.
- save_pro_note: replaces your private note about a pro. An empty note clears it.
- assign_tech: gives a job to a team member or takes it off them.
- rep_deal_promises (token): replaces the promise list on a deal. An empty list clears it.

- delete_home: deletes one home and everything saved in it, for good. This cannot be undone. Owners only, and the person has to type the word DELETE.
- merge_homes: moves everything from a duplicate home into the one to keep, then deletes the copy. This cannot be undone.
- remove_equipment: takes one piece of equipment off the home's list. This cannot be undone. Past work and papers stay.
- undo_change: undoes one change made from chat. Messages, bookings and quotes that reached a person cannot be undone.
- undo_a_list: takes out everything one add_a_list saved. Rows that were used or changed since are kept.
- close_repair: closes a work order as done or canceled.

### Money: pay, charge, invoice or spend

No tool takes a card number or charges a card inside the chat. Payments happen on a HomePro page you open. These tools are still part of money flows:

- accept_quote (token): says yes to one price. The pro is told. You pay in the app, and HomePro holds the money until the job is done.
- job_action (token): messages a pro, answers a price change, or reports a problem. Saying the work is finished, and paying, stay in the HomePro app.
- Paying a bill, HOA dues or rent, and rent autopay, stay in the HomePro app. Those pay tools are not on the MCP list.
- decide_repair (token): approves or declines a repair cost for an owner.
- create_invoice (token): starts a draft invoice. Nothing goes to the customer until send_invoice.
- send_invoice (token): see above.
- update_price_item (token): changes a price on the business's price book, which sets quote and invoice prices.
- log_expense (token): saves a receipt or expense on a job or the business.
- reorder_parts (token): makes and sends a purchase order to a supplier.
- measure_roof (token): measures a roof from satellite and uses one of the plan's included measures.
- refresh_value_report_comps (token): pulls nearby sales again and uses one of the agent's paid lookups.
- approve_marketing_campaign (token): sends customer marketing under the business's plan and consent rules.
- update_warranty_company_job (token): saves what a home warranty company said it would pay. It keeps records only and moves no money.
- set_tax_area (token): see delete section. Changes tax added to new draft invoices.

No tool starts, changes or cancels a subscription or plan.

- get_paid_setup: opens or finishes the person's own Stripe account so their payments go straight to them, and returns a link to Stripe's page where they type bank details. No bank or card number is entered in the chat.

### Change who can see or do something

- invite_household_member (token): emails an invite to join the home as family (can add and change things) or viewer (can only look).
- answer_home_brief (token): says yes or no to a pro company seeing your home brief. Yes lets that company's office, techs and reps read it. You can say no later to stop sharing.
- answer_history_ask (token): says yes or no to a pro's request to see other work on a system since their first visit.
- ask_home_brief_ok (token): a pro company asks for access to a home brief.
- create_buyer_handoff_link (token): see above. The buyer who opens it takes over the record.
- edit_on_call, assign_tech, assign_vendor: change who is paged for emergencies, who works a job, or which vendor is on a work order.

Roles are never granted through the connection. Your assistant can only use tools for roles your HomePro account already holds.

- invite_people and invite_teammate: see the send section. They give other people their own sign-in and role.
- set_me_up: opens the person's HomePro account in the role they choose, or adds a second role.
- make_my_helper: builds a helper or small tool that can later act for the person. That helper's own sends still wait for a yes.
- partner_invite_link: returns the partner's invite link. A client who opens it gets a free home record. It does not add anyone to the partner account.
- set_my_look: sets the person's color and hello words. For a business or rental company, their customers and renters see it too.
- answer_home_brief, answer_history_ask and ask_home_brief_ok: see above. They change who can read a home brief or later work on a system.

### One tool that looks like a read

- check_setup_link: shows a setup link someone sent you (from a realtor, inspector or lender). Opening it here marks the link as opened for the sender, the same as opening it in a browser.

## Tools that only save to your own records or drafts

These change data in your own HomePro account and tell no one: add_asset, add_task, log_service and remember (no read-back step), then save_home_measurement, record_part_outcome, save_home_report, complete_reminder, snooze_reminder, add_belonging, report_robot_problem, add_document_from_url, log_request_outcome, add_claim_denial, save_denial_reply, file_inbox_email, start_warranty_claim, start_task, task_answer, add_customer_note, clock_in_out, draft_review_reply, mark_callback, set_labor_warranty_term, mark_warranty_claim_sent, set_starter_answer, log_outside_lead_reply, set_outside_lead_status, outside_lead_to_customer, save_client_note, draft_report_note, draft_call_opener, draft_value_summary, draft_open_house_follow_up, draft_listing_description, update_deal_timeline, save_pro_check, add_value_email_client, add_nearby_sale, set_listing_lead_status, log_hoa_violation, update_hoa_budget, draft_lease_renewal, set_showing_hours, record_turnover, update_value_report, crew_im_here, crew_check_step, crew_log_material, crew_sign_notice, crew_read_promises, rep_move_deal, rep_decide_discount.

Drafts are saved, never sent. For example start_warranty_claim saves a draft email and the person sends it from the app.

## What HomePro stores

- Your account data stays in your HomePro account: equipment, tasks, service history, documents, notes, drafts, and for pro, rental and realtor accounts their business records. Tools that save something write it there, and it stays until you delete it or delete your account.
- HomePro keeps a record of each connection: which app you allowed, which home, and when it was last used. It keeps that while your account is active or until you disconnect the app.
- HomePro receives each tool request the AI app sends, which is the tool name and its details. It does not receive your whole chat and it keeps no separate log of the questions an AI app asked. Its hosting provider may keep ordinary server logs.
- Confirmation tokens are not stored. They check themselves.
- Document answers contain a private link that works for 10 minutes, not the file.
- What HomePro sends back becomes part of your chat in the AI app. That company handles it under its own terms and privacy policy.
- Disconnecting an assistant on the Connect your AI page revokes its access tokens right away. It does not delete data already in your HomePro account or your chat in the AI app.
- HomePro does not sell what an AI app asks for and does not use it to build an advertising profile.

## Good to know

- Price ranges are estimates, not quotes.
- A HomePro pro's phone number and email are never shared by these tools. Pro, rental and realtor tools do return the customer, tenant and lead contact details already in that business's own account.
- Booking a pro depends on local pros, who apply and are approved city by city.
- A feature that is switched off, or needs a paid plan or Stripe, says so in plain words. It does not pretend to work.

## Try asking

- What's the model of my water heater, and when was it put in?
- What's due on my house this month?
- Add our new dishwasher: Bosch, put in last week. (Saves right away.)
- How much does a furnace tune-up usually cost?
- Find a plumber who can come this week. (You hear the details and say yes before anything is booked.)
- If you run a pro company: Who owes me money this week?

## Add it to your assistant

Step by step pages for ChatGPT, Claude, Gemini and others are at https://www.thehomeproai.com/app/connect

Cursor and other clients that read a .mcp.json file can use the one in this repository:

    {
      "mcpServers": {
        "homepro": {
          "url": "https://www.thehomeproai.com/api/mcp"
        }
      }
    }

## Links

- Website: https://www.thehomeproai.com
- Setup page: https://www.thehomeproai.com/app/connect
- Plain-text docs for assistants: https://www.thehomeproai.com/llms.txt
- Privacy policy: https://www.thehomeproai.com/privacy
- Terms: https://www.thehomeproai.com/terms
- Support: support@thehomeproai.com
- This repository: https://github.com/arboroffice/homepro-mcp

## License

The files in this repository are MIT licensed. The HomePro service is covered by its own terms.
