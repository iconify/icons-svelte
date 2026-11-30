<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/e/e1dc4kxno.css';
import '../../css/o/ouojyg6nt.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="e1dc4kxno"/><path class="e1dc4kxno"/><path class="ouojyg6nt"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:bookmark-check-duotone" {...props}></Icon>
