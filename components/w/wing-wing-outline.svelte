<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/g/g3fw41zos.css';
import '../../css/p/p1cuxvbvu.css';
import '../../css/l/lzsez1bvp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="g3fw41zos"/><path class="p1cuxvbvu"/><path class="lzsez1bvp"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:wing-wing-outline" {...props}></Icon>
