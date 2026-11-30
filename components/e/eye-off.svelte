<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/h/hvo1oxjrb.css';
import '../../css/f/flo2slmho.css';
import '../../css/a/a7rca48-n.css';
import '../../css/s/sxs-rfblv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="hvo1oxjrb"/><path class="flo2slmho"/><path class="a7rca48-n"/><path class="sxs-rfblv"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:eye-off" {...props}></Icon>
