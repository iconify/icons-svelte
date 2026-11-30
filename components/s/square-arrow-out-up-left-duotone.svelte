<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/c/ceu1von_l.css';
import '../../css/f/fg6evyjap.css';
import '../../css/z/zn1z56q7p.css';
import '../../css/l/l6e2wzbuh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="ceu1von_l"/><path class="fg6evyjap"/><path class="zn1z56q7p"/><path class="l6e2wzbuh"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:square-arrow-out-up-left-duotone" {...props}></Icon>
