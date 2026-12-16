<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/vpjbdsbmo.css';
import '../../css/p/pfyzebb1q.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<rect class="vpjbdsbmo"/><path class="pfyzebb1q"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="selfhst:sanctuarycue" {...props}></Icon>
