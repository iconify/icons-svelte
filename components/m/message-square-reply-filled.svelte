<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/yibqi4b2i.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="yibqi4b2i"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="lucide-extended:message-square-reply-filled" {...props}></Icon>
