<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/e49t1e6gr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="e49t1e6gr"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:message-square-2-dots" {...props}></Icon>
