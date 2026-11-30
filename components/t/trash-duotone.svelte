<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/z/zzzhx8bvf.css';
import '../../css/j/jbzl1pb6d.css';
import '../../css/i/ixgsarvgk.css';
import '../../css/r/rp5tnubzi.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="zzzhx8bvf"/><path class="jbzl1pb6d"/><path class="ixgsarvgk"/><path class="rp5tnubzi"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:trash-duotone" {...props}></Icon>
