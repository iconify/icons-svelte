<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/ec11apb8c.css';
import '../../css/l/l71s_rb5z.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="ec11apb8c"/><path class="l71s_rb5z"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="selfhst:komprise" {...props}></Icon>
