<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/b/bobuljpvt.css';
import '../../css/k/k8iu5repv.css';
import '../../css/t/t-v1z2bsk.css';
import '../../css/e/e944hvj3p.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="bobuljpvt"/><path class="k8iu5repv"/><path class="t-v1z2bsk"/><path class="e944hvj3p"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:like-dislike-outline" {...props}></Icon>
