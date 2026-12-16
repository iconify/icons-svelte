<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/sv7ay2bxn.css';
import '../../css/g/gm5jg3b9k.css';
import '../../css/d/d8b7sfnun.css';
import '../../css/l/lj16r0b7x.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="sv7ay2bxn"><path class="gm5jg3b9k wm-shadow"/><path class="d8b7sfnun wm-shadow"/><path class="lj16r0b7x"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons-brutal:rotate-3d" {...props}></Icon>
