<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/bbcm-4bbs.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="bbcm-4bbs"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:message-reply-filled" {...props}></Icon>
