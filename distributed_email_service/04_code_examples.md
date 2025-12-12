# Code Examples - Distributed Email Service

## Table of Contents

1. [Email Service Core](#email-service-core)
2. [Storage Service](#storage-service)
3. [API Server](#api-server)
4. [Worker Services](#worker-services)

---

## Email Service Core

### Email Models

```python
from dataclasses import dataclass, field
from datetime import datetime
from typing import List, Optional, Dict
from uuid import UUID, uuid4
from enum import Enum

class EmailStatus(Enum):
    DRAFT = "draft"
    QUEUED = "queued"
    SENT = "sent"
    DELIVERED = "delivered"
    FAILED = "failed"

@dataclass
class EmailAddress:
    email: str
    name: Optional[str] = None
    
    def __str__(self) -> str:
        if self.name:
            return f"{self.name} <{self.email}>"
        return self.email

@dataclass
class Attachment:
    id: UUID
    filename: str
    content_type: str
    size: int
    blob_key: str
    is_inline: bool = False
    content_id: Optional[str] = None

@dataclass
class Email:
    id: UUID = field(default_factory=uuid4)
    user_id: UUID = None
    thread_id: UUID = None
    folder_id: str = "inbox"
    
    # Addresses
    from_address: EmailAddress = None
    to_addresses: List[EmailAddress] = field(default_factory=list)
    cc_addresses: List[EmailAddress] = field(default_factory=list)
    bcc_addresses: List[EmailAddress] = field(default_factory=list)
    reply_to: Optional[EmailAddress] = None
    
    # Content
    subject: str = ""
    body_text: str = ""
    body_html: str = ""
    snippet: str = ""
    
    # Attachments
    attachments: List[Attachment] = field(default_factory=list)
    
    # Metadata
    labels: List[str] = field(default_factory=list)
    is_read: bool = False
    is_starred: bool = False
    is_draft: bool = False
    
    # Headers
    message_id: str = ""
    in_reply_to: Optional[str] = None
    references: List[str] = field(default_factory=list)
    
    # Timestamps
    created_at: datetime = field(default_factory=datetime.utcnow)
    received_at: Optional[datetime] = None
    sent_at: Optional[datetime] = None
    
    # Status
    status: EmailStatus = EmailStatus.DRAFT
    
    @property
    def has_attachments(self) -> bool:
        return len(self.attachments) > 0
    
    def generate_snippet(self, max_length: int = 200) -> str:
        """Generate snippet from body."""
        text = self.body_text or ""
        if len(text) > max_length:
            return text[:max_length] + "..."
        return text
```

### Email Service

```python
from typing import List, Optional, Dict, Any
from uuid import UUID
import asyncio

class EmailService:
    """Core email service for send/receive operations."""
    
    def __init__(
        self,
        storage: 'StorageService',
        queue: 'MessageQueue',
        search: 'SearchService',
        spam_filter: 'SpamFilter'
    ):
        self.storage = storage
        self.queue = queue
        self.search = search
        self.spam_filter = spam_filter
    
    async def send_email(
        self,
        user_id: UUID,
        to: List[EmailAddress],
        subject: str,
        body_text: str,
        body_html: str = "",
        cc: List[EmailAddress] = None,
        bcc: List[EmailAddress] = None,
        attachments: List[Attachment] = None,
        reply_to_id: UUID = None,
        scheduled_at: datetime = None
    ) -> Email:
        """Send a new email."""
        
        # Get sender info
        user = await self.storage.get_user(user_id)
        from_address = EmailAddress(email=user.email, name=user.name)
        
        # Create email object
        email = Email(
            user_id=user_id,
            from_address=from_address,
            to_addresses=to,
            cc_addresses=cc or [],
            bcc_addresses=bcc or [],
            subject=subject,
            body_text=body_text,
            body_html=body_html,
            attachments=attachments or [],
            status=EmailStatus.QUEUED
        )
        
        # Generate message ID
        email.message_id = f"<{email.id}@mail.example.com>"
        
        # Handle reply threading
        if reply_to_id:
            original = await self.storage.get_email(user_id, reply_to_id)
            if original:
                email.thread_id = original.thread_id
                email.in_reply_to = original.message_id
                email.references = original.references + [original.message_id]
        else:
            email.thread_id = email.id
        
        # Generate snippet
        email.snippet = email.generate_snippet()
        
        # Check outbound spam
        spam_result = await self.spam_filter.check_outbound(email)
        if spam_result.is_spam:
            raise ValueError(f"Email blocked: {spam_result.reason}")
        
        # Save to sent folder
        email.folder_id = "sent"
        await self.storage.save_email(email)
        
        # Queue for delivery
        if scheduled_at:
            await self.queue.schedule(email, scheduled_at)
        else:
            await self.queue.enqueue(email)
        
        # Index for search
        await self.search.index_email(email)
        
        return email
    
    async def receive_email(self, raw_email: bytes, recipient: str) -> Email:
        """Process received email."""
        
        # Parse raw email
        email = self._parse_raw_email(raw_email)
        
        # Find recipient user
        user = await self.storage.get_user_by_email(recipient)
        if not user:
            raise ValueError(f"Unknown recipient: {recipient}")
        
        email.user_id = user.id
        email.received_at = datetime.utcnow()
        
        # Run spam check
        spam_result = await self.spam_filter.check_inbound(email)
        
        if spam_result.score > 7:
            # Reject high-confidence spam
            raise ValueError("Email rejected as spam")
        elif spam_result.score > 3:
            email.folder_id = "spam"
            email.labels.append("spam")
        else:
            email.folder_id = "inbox"
        
        # Find or create thread
        email.thread_id = await self._find_or_create_thread(email)
        
        # Save email
        await self.storage.save_email(email)
        
        # Index for search
        await self.search.index_email(email)
        
        # Send notification
        await self._notify_new_email(user, email)
        
        return email
    
    async def get_inbox(
        self,
        user_id: UUID,
        folder_id: str = "inbox",
        limit: int = 50,
        cursor: str = None
    ) -> Dict[str, Any]:
        """Get emails in folder."""
        return await self.storage.list_emails(
            user_id=user_id,
            folder_id=folder_id,
            limit=limit,
            cursor=cursor
        )
    
    async def get_email(self, user_id: UUID, email_id: UUID) -> Optional[Email]:
        """Get single email."""
        email = await self.storage.get_email(user_id, email_id)
        
        if email and not email.is_read:
            # Mark as read
            email.is_read = True
            await self.storage.update_email(user_id, email_id, {"is_read": True})
        
        return email
    
    async def search_emails(
        self,
        user_id: UUID,
        query: str,
        limit: int = 50,
        cursor: str = None
    ) -> Dict[str, Any]:
        """Search emails."""
        return await self.search.search(
            user_id=user_id,
            query=query,
            limit=limit,
            cursor=cursor
        )
    
    async def move_email(
        self,
        user_id: UUID,
        email_id: UUID,
        folder_id: str
    ):
        """Move email to folder."""
        await self.storage.update_email(
            user_id, email_id, {"folder_id": folder_id}
        )
        await self.search.update_email(
            user_id, email_id, {"folder_id": folder_id}
        )
    
    async def delete_email(self, user_id: UUID, email_id: UUID, permanent: bool = False):
        """Delete email."""
        if permanent:
            await self.storage.delete_email(user_id, email_id)
            await self.search.delete_email(user_id, email_id)
        else:
            await self.move_email(user_id, email_id, "trash")
    
    def _parse_raw_email(self, raw: bytes) -> Email:
        """Parse raw email bytes into Email object."""
        import email
        from email import policy
        
        msg = email.message_from_bytes(raw, policy=policy.default)
        
        # Extract addresses
        from_addr = msg.get('From', '')
        to_addrs = msg.get_all('To', [])
        cc_addrs = msg.get_all('Cc', [])
        
        # Extract body
        body_text = ""
        body_html = ""
        attachments = []
        
        if msg.is_multipart():
            for part in msg.walk():
                content_type = part.get_content_type()
                
                if content_type == 'text/plain':
                    body_text = part.get_content()
                elif content_type == 'text/html':
                    body_html = part.get_content()
                elif part.get_filename():
                    # Attachment
                    attachments.append(Attachment(
                        id=uuid4(),
                        filename=part.get_filename(),
                        content_type=content_type,
                        size=len(part.get_payload(decode=True)),
                        blob_key=""  # Will be set when saved
                    ))
        else:
            body_text = msg.get_content()
        
        return Email(
            from_address=self._parse_address(from_addr),
            to_addresses=[self._parse_address(a) for a in to_addrs],
            cc_addresses=[self._parse_address(a) for a in cc_addrs],
            subject=msg.get('Subject', ''),
            body_text=body_text,
            body_html=body_html,
            message_id=msg.get('Message-ID', ''),
            in_reply_to=msg.get('In-Reply-To'),
            references=msg.get('References', '').split(),
            attachments=attachments
        )
    
    def _parse_address(self, addr: str) -> EmailAddress:
        """Parse email address string."""
        import re
        match = re.match(r'(.+)\s*<(.+)>', addr)
        if match:
            return EmailAddress(email=match.group(2), name=match.group(1).strip())
        return EmailAddress(email=addr.strip())
    
    async def _find_or_create_thread(self, email: Email) -> UUID:
        """Find existing thread or create new one."""
        if email.in_reply_to:
            # Find email with this message_id
            original = await self.storage.find_by_message_id(
                email.user_id, email.in_reply_to
            )
            if original:
                return original.thread_id
        
        return email.id
    
    async def _notify_new_email(self, user, email: Email):
        """Send notification for new email."""
        # Implementation depends on notification service
        pass
```

---

## Storage Service

### Cassandra Storage

```python
from cassandra.cluster import Cluster
from cassandra.query import SimpleStatement
from typing import List, Optional, Dict, Any
from uuid import UUID
import json

class CassandraStorage:
    """Cassandra-based email storage."""
    
    def __init__(self, contact_points: List[str], keyspace: str):
        self.cluster = Cluster(contact_points)
        self.session = self.cluster.connect(keyspace)
        self._prepare_statements()
    
    def _prepare_statements(self):
        """Prepare CQL statements."""
        self.insert_email = self.session.prepare("""
            INSERT INTO emails_by_folder (
                user_id, folder_id, received_at, email_id,
                thread_id, from_email, from_name, subject, snippet,
                is_read, is_starred, has_attachments, labels, size_bytes,
                body_blob_key
            ) VALUES (?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?)
        """)
        
        self.select_emails = self.session.prepare("""
            SELECT * FROM emails_by_folder
            WHERE user_id = ? AND folder_id = ?
            ORDER BY received_at DESC
            LIMIT ?
        """)
        
        self.select_email = self.session.prepare("""
            SELECT * FROM email_details
            WHERE user_id = ? AND email_id = ?
        """)
        
        self.update_email = self.session.prepare("""
            UPDATE emails_by_folder
            SET is_read = ?, is_starred = ?, folder_id = ?, labels = ?
            WHERE user_id = ? AND folder_id = ? AND received_at = ? AND email_id = ?
        """)
    
    async def save_email(self, email: Email) -> None:
        """Save email to Cassandra."""
        # Save to emails_by_folder
        self.session.execute(self.insert_email, [
            email.user_id,
            email.folder_id,
            email.received_at or email.created_at,
            email.id,
            email.thread_id,
            email.from_address.email,
            email.from_address.name,
            email.subject,
            email.snippet,
            email.is_read,
            email.is_starred,
            email.has_attachments,
            set(email.labels),
            len(email.body_text) + len(email.body_html),
            email.body_blob_key if hasattr(email, 'body_blob_key') else ""
        ])
        
        # Save full details
        await self._save_email_details(email)
    
    async def list_emails(
        self,
        user_id: UUID,
        folder_id: str,
        limit: int = 50,
        cursor: str = None
    ) -> Dict[str, Any]:
        """List emails in folder."""
        rows = self.session.execute(self.select_emails, [
            user_id, folder_id, limit
        ])
        
        emails = []
        for row in rows:
            emails.append({
                "id": str(row.email_id),
                "thread_id": str(row.thread_id),
                "from": {"email": row.from_email, "name": row.from_name},
                "subject": row.subject,
                "snippet": row.snippet,
                "is_read": row.is_read,
                "is_starred": row.is_starred,
                "has_attachments": row.has_attachments,
                "received_at": row.received_at.isoformat()
            })
        
        return {
            "emails": emails,
            "has_more": len(emails) == limit,
            "next_cursor": None  # Implement cursor-based pagination
        }
    
    async def get_email(self, user_id: UUID, email_id: UUID) -> Optional[Email]:
        """Get single email with full details."""
        row = self.session.execute(self.select_email, [user_id, email_id]).one()
        
        if not row:
            return None
        
        return self._row_to_email(row)
    
    async def update_email(
        self,
        user_id: UUID,
        email_id: UUID,
        updates: Dict[str, Any]
    ) -> None:
        """Update email fields."""
        # Get current email to find partition key
        email = await self.get_email(user_id, email_id)
        if not email:
            return
        
        self.session.execute(self.update_email, [
            updates.get('is_read', email.is_read),
            updates.get('is_starred', email.is_starred),
            updates.get('folder_id', email.folder_id),
            set(updates.get('labels', email.labels)),
            user_id,
            email.folder_id,
            email.received_at,
            email_id
        ])
    
    async def delete_email(self, user_id: UUID, email_id: UUID) -> None:
        """Delete email."""
        email = await self.get_email(user_id, email_id)
        if not email:
            return
        
        self.session.execute("""
            DELETE FROM emails_by_folder
            WHERE user_id = ? AND folder_id = ? AND received_at = ? AND email_id = ?
        """, [user_id, email.folder_id, email.received_at, email_id])
        
        self.session.execute("""
            DELETE FROM email_details WHERE user_id = ? AND email_id = ?
        """, [user_id, email_id])
    
    def _row_to_email(self, row) -> Email:
        """Convert Cassandra row to Email object."""
        return Email(
            id=row.email_id,
            user_id=row.user_id,
            thread_id=row.thread_id,
            folder_id=row.folder_id,
            from_address=EmailAddress(email=row.from_email, name=row.from_name),
            subject=row.subject,
            is_read=row.is_read,
            is_starred=row.is_starred,
            labels=list(row.labels) if row.labels else [],
            received_at=row.received_at
        )
```

### Blob Storage

```python
import boto3
from botocore.config import Config
from typing import Optional
import gzip

class BlobStorage:
    """S3-based blob storage for email content."""
    
    def __init__(self, bucket: str, region: str = "us-east-1"):
        self.bucket = bucket
        self.s3 = boto3.client(
            's3',
            region_name=region,
            config=Config(signature_version='s3v4')
        )
    
    def _generate_key(self, user_id: str, email_id: str, content_type: str) -> str:
        """Generate S3 key."""
        prefix = user_id[:2]
        return f"{prefix}/{user_id}/{email_id}/{content_type}"
    
    async def store_body(
        self,
        user_id: str,
        email_id: str,
        body_text: str,
        body_html: str
    ) -> str:
        """Store email body."""
        key = self._generate_key(user_id, email_id, "body")
        
        content = {
            "text": body_text,
            "html": body_html
        }
        
        # Compress content
        compressed = gzip.compress(json.dumps(content).encode())
        
        self.s3.put_object(
            Bucket=self.bucket,
            Key=key,
            Body=compressed,
            ContentType='application/gzip',
            Metadata={
                'user_id': user_id,
                'email_id': email_id
            }
        )
        
        return key
    
    async def get_body(self, blob_key: str) -> Dict[str, str]:
        """Retrieve email body."""
        response = self.s3.get_object(Bucket=self.bucket, Key=blob_key)
        compressed = response['Body'].read()
        content = gzip.decompress(compressed)
        return json.loads(content)
    
    async def store_attachment(
        self,
        user_id: str,
        email_id: str,
        attachment_id: str,
        data: bytes,
        content_type: str,
        filename: str
    ) -> str:
        """Store attachment."""
        key = self._generate_key(user_id, email_id, f"attachments/{attachment_id}")
        
        self.s3.put_object(
            Bucket=self.bucket,
            Key=key,
            Body=data,
            ContentType=content_type,
            Metadata={
                'filename': filename,
                'user_id': user_id,
                'email_id': email_id
            }
        )
        
        return key
    
    async def get_attachment(self, blob_key: str) -> bytes:
        """Retrieve attachment."""
        response = self.s3.get_object(Bucket=self.bucket, Key=blob_key)
        return response['Body'].read()
    
    def generate_download_url(self, blob_key: str, expires_in: int = 3600) -> str:
        """Generate presigned download URL."""
        return self.s3.generate_presigned_url(
            'get_object',
            Params={'Bucket': self.bucket, 'Key': blob_key},
            ExpiresIn=expires_in
        )
```

---

## API Server

### FastAPI Application

```python
from fastapi import FastAPI, HTTPException, Depends, Query
from fastapi.security import OAuth2PasswordBearer
from pydantic import BaseModel, EmailStr
from typing import List, Optional
from uuid import UUID
from datetime import datetime

app = FastAPI(title="Email Service API", version="1.0.0")
oauth2_scheme = OAuth2PasswordBearer(tokenUrl="token")

# Request/Response Models
class EmailAddressModel(BaseModel):
    email: EmailStr
    name: Optional[str] = None

class SendEmailRequest(BaseModel):
    to: List[EmailAddressModel]
    cc: Optional[List[EmailAddressModel]] = []
    bcc: Optional[List[EmailAddressModel]] = []
    subject: str
    body_text: str
    body_html: Optional[str] = ""
    attachment_ids: Optional[List[str]] = []
    scheduled_at: Optional[datetime] = None

class EmailResponse(BaseModel):
    id: str
    thread_id: str
    folder_id: str
    from_addr: EmailAddressModel
    to: List[EmailAddressModel]
    subject: str
    snippet: str
    is_read: bool
    is_starred: bool
    has_attachments: bool
    received_at: datetime

class EmailListResponse(BaseModel):
    emails: List[EmailResponse]
    has_more: bool
    next_cursor: Optional[str]

class SearchResponse(BaseModel):
    results: List[EmailResponse]
    total: int
    has_more: bool

# Dependency to get current user
async def get_current_user(token: str = Depends(oauth2_scheme)):
    # Validate token and return user
    user = await validate_token(token)
    if not user:
        raise HTTPException(status_code=401, detail="Invalid token")
    return user

# Endpoints
@app.post("/v1/emails", status_code=202)
async def send_email(
    request: SendEmailRequest,
    user = Depends(get_current_user)
):
    """Send a new email."""
    try:
        email = await email_service.send_email(
            user_id=user.id,
            to=[EmailAddress(email=a.email, name=a.name) for a in request.to],
            cc=[EmailAddress(email=a.email, name=a.name) for a in request.cc],
            bcc=[EmailAddress(email=a.email, name=a.name) for a in request.bcc],
            subject=request.subject,
            body_text=request.body_text,
            body_html=request.body_html,
            scheduled_at=request.scheduled_at
        )
        
        return {
            "id": str(email.id),
            "status": "queued",
            "message": "Email queued for delivery"
        }
    except ValueError as e:
        raise HTTPException(status_code=400, detail=str(e))

@app.get("/v1/emails", response_model=EmailListResponse)
async def list_emails(
    folder_id: str = Query("inbox"),
    limit: int = Query(50, le=100),
    cursor: Optional[str] = None,
    user = Depends(get_current_user)
):
    """List emails in folder."""
    result = await email_service.get_inbox(
        user_id=user.id,
        folder_id=folder_id,
        limit=limit,
        cursor=cursor
    )
    return result

@app.get("/v1/emails/{email_id}")
async def get_email(
    email_id: UUID,
    user = Depends(get_current_user)
):
    """Get single email."""
    email = await email_service.get_email(user.id, email_id)
    
    if not email:
        raise HTTPException(status_code=404, detail="Email not found")
    
    return email

@app.patch("/v1/emails/{email_id}")
async def update_email(
    email_id: UUID,
    is_read: Optional[bool] = None,
    is_starred: Optional[bool] = None,
    folder_id: Optional[str] = None,
    labels: Optional[List[str]] = None,
    user = Depends(get_current_user)
):
    """Update email."""
    updates = {}
    if is_read is not None:
        updates["is_read"] = is_read
    if is_starred is not None:
        updates["is_starred"] = is_starred
    if folder_id is not None:
        updates["folder_id"] = folder_id
    if labels is not None:
        updates["labels"] = labels
    
    await email_service.storage.update_email(user.id, email_id, updates)
    
    return {"status": "updated"}

@app.delete("/v1/emails/{email_id}")
async def delete_email(
    email_id: UUID,
    permanent: bool = Query(False),
    user = Depends(get_current_user)
):
    """Delete email."""
    await email_service.delete_email(user.id, email_id, permanent)
    return {"status": "deleted", "permanent": permanent}

@app.get("/v1/search", response_model=SearchResponse)
async def search_emails(
    q: str,
    limit: int = Query(50, le=100),
    cursor: Optional[str] = None,
    user = Depends(get_current_user)
):
    """Search emails."""
    result = await email_service.search_emails(
        user_id=user.id,
        query=q,
        limit=limit,
        cursor=cursor
    )
    return result

@app.get("/v1/folders")
async def list_folders(user = Depends(get_current_user)):
    """List folders with counts."""
    folders = await email_service.storage.get_folders(user.id)
    return {"folders": folders}

@app.post("/v1/attachments")
async def upload_attachment(
    file: UploadFile,
    user = Depends(get_current_user)
):
    """Upload attachment."""
    content = await file.read()
    
    if len(content) > 25 * 1024 * 1024:  # 25MB limit
        raise HTTPException(status_code=413, detail="File too large")
    
    attachment_id = str(uuid4())
    blob_key = await blob_storage.store_attachment(
        user_id=str(user.id),
        email_id="pending",
        attachment_id=attachment_id,
        data=content,
        content_type=file.content_type,
        filename=file.filename
    )
    
    return {
        "id": attachment_id,
        "filename": file.filename,
        "size": len(content),
        "content_type": file.content_type
    }

# Health check
@app.get("/health")
async def health_check():
    return {"status": "healthy"}
```

---

## Worker Services

### Delivery Worker

```python
import asyncio
from kafka import KafkaConsumer
from typing import Dict, Any
import json

class DeliveryWorker:
    """Worker that processes email delivery queue."""
    
    def __init__(
        self,
        kafka_servers: List[str],
        smtp_pool: 'SMTPConnectionPool',
        storage: 'StorageService',
        dns_resolver: 'DNSResolver'
    ):
        self.consumer = KafkaConsumer(
            'email.outbound',
            bootstrap_servers=kafka_servers,
            group_id='delivery-workers',
            value_deserializer=lambda m: json.loads(m.decode())
        )
        self.smtp_pool = smtp_pool
        self.storage = storage
        self.dns = dns_resolver
    
    async def run(self):
        """Main worker loop."""
        for message in self.consumer:
            try:
                await self.process_message(message.value)
                self.consumer.commit()
            except Exception as e:
                await self.handle_error(message.value, e)
    
    async def process_message(self, data: Dict[str, Any]):
        """Process a delivery message."""
        email_id = data['email_id']
        user_id = data['user_id']
        recipients = data['recipients']
        
        # Get email content
        email = await self.storage.get_email(user_id, email_id)
        if not email:
            return
        
        # Group recipients by domain
        by_domain = self._group_by_domain(recipients)
        
        # Deliver to each domain
        for domain, addrs in by_domain.items():
            await self.deliver_to_domain(email, domain, addrs)
    
    async def deliver_to_domain(
        self,
        email: Email,
        domain: str,
        recipients: List[str]
    ):
        """Deliver email to a specific domain."""
        # Resolve MX records
        mx_records = await self.dns.resolve_mx(domain)
        
        # Try each MX server
        for mx in mx_records:
            try:
                client = await self.smtp_pool.get_connection(mx.hostname)
                
                # Send email
                await client.ehlo("mail.example.com")
                await client.starttls()
                await client.mail_from(email.from_address.email)
                
                for rcpt in recipients:
                    await client.rcpt_to(rcpt)
                
                # Build message
                message = self._build_message(email)
                response = await client.data(message)
                
                if response.is_success:
                    await self._mark_delivered(email, recipients)
                    return
                
            except Exception as e:
                continue
        
        # All MX servers failed
        await self._handle_delivery_failure(email, recipients)
    
    def _group_by_domain(self, recipients: List[str]) -> Dict[str, List[str]]:
        """Group recipients by domain."""
        groups = {}
        for rcpt in recipients:
            domain = rcpt.split('@')[1]
            if domain not in groups:
                groups[domain] = []
            groups[domain].append(rcpt)
        return groups
    
    def _build_message(self, email: Email) -> bytes:
        """Build RFC 5322 message."""
        from email.mime.multipart import MIMEMultipart
        from email.mime.text import MIMEText
        
        msg = MIMEMultipart('alternative')
        msg['From'] = str(email.from_address)
        msg['To'] = ', '.join(str(a) for a in email.to_addresses)
        msg['Subject'] = email.subject
        msg['Message-ID'] = email.message_id
        msg['Date'] = email.created_at.strftime('%a, %d %b %Y %H:%M:%S %z')
        
        if email.body_text:
            msg.attach(MIMEText(email.body_text, 'plain'))
        if email.body_html:
            msg.attach(MIMEText(email.body_html, 'html'))
        
        return msg.as_bytes()

class IndexWorker:
    """Worker that indexes emails for search."""
    
    def __init__(
        self,
        kafka_servers: List[str],
        indexer: 'EmailIndexer',
        storage: 'StorageService'
    ):
        self.consumer = KafkaConsumer(
            'email.index',
            bootstrap_servers=kafka_servers,
            group_id='index-workers',
            value_deserializer=lambda m: json.loads(m.decode())
        )
        self.indexer = indexer
        self.storage = storage
    
    async def run(self):
        """Main worker loop."""
        for message in self.consumer:
            try:
                await self.process_message(message.value)
                self.consumer.commit()
            except Exception as e:
                print(f"Index error: {e}")
    
    async def process_message(self, data: Dict[str, Any]):
        """Process an index message."""
        action = data['action']
        email_id = data['email_id']
        user_id = data['user_id']
        
        if action == 'index':
            email = await self.storage.get_email(user_id, email_id)
            if email:
                await self.indexer.index_email(email)
        elif action == 'update':
            updates = data.get('updates', {})
            await self.indexer.update_email(user_id, email_id, updates)
        elif action == 'delete':
            await self.indexer.delete_email(user_id, email_id)
```

---

## Next Steps

- **[05_architecture_deep_dive.md](./05_architecture_deep_dive.md)**: System architecture
- **[06_final_design.md](./06_final_design.md)**: Final design and recommendations
