<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/k/k8i0flbch.css';
import '../../css/d/d9x0r-sgn.css';
import '../../css/j/jf55bgb_a.css';
import '../../css/z/z_6d01b_f.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="k8i0flbch"/><path class="d9x0r-sgn"/><path class="jf55bgb_a"/><path class="z_6d01b_f"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:document-cloud-outline" {...props}></Icon>
