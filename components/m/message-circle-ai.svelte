<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xfsya9b0a.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="xfsya9b0a"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:message-circle-ai" {...props}></Icon>
