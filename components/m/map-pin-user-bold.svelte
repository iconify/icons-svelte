<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/q0-e33j_q.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="q0-e33j_q"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:map-pin-user-bold" {...props}></Icon>
