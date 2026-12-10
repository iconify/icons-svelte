<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/u-w35yb8n.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="u-w35yb8n"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:user-clock-bold" {...props}></Icon>
