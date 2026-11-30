<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/i/i-ovag4fh.css';
import '../../css/u/ubgnv6zjs.css';
import '../../css/c/cc-ix0k9t.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="i-ovag4fh"/><path class="ubgnv6zjs"/><path class="i-ovag4fh"/><path class="cc-ix0k9t"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:clover-duotone" {...props}></Icon>
