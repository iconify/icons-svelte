<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/ie_-wsb6h.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ie_-wsb6h"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:message-circle-code" {...props}></Icon>
