<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/yu8bmt75o.css';
import '../../css/l/lktufvb-h.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="yu8bmt75o"/><path class="lktufvb-h"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:notion-contrast" {...props}></Icon>
