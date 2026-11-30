<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/j/jtdu9dh0m.css';
import '../../css/c/c3qrg4bbr.css';
import '../../css/y/yhq-9aczm.css';
import '../../css/o/og-c-8hch.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="jtdu9dh0m"/><path class="c3qrg4bbr"/><path class="yhq-9aczm"/><path class="og-c-8hch"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:letter-r-duotone" {...props}></Icon>
