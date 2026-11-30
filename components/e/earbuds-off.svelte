<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/f/fihz9yidg.css';
import '../../css/c/cfz25mbev.css';
import '../../css/u/u9cr9bcye.css';
import '../../css/s/sxs-rfblv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="fihz9yidg"/><path class="cfz25mbev"/><path class="u9cr9bcye"/><path class="sxs-rfblv"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:earbuds-off" {...props}></Icon>
