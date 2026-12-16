<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xo--2bc7u.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="xo--2bc7u"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:message-circle-warning-gloss" {...props}></Icon>
