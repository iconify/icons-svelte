<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/b/b0s3b55ni.css';
import '../../css/r/rhby84ipp.css';
import '../../css/o/oaj56ib0v.css';
import '../../css/t/tqqoyjbjl.css';
import '../../css/b/bw3k20ogo.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="b0s3b55ni"/><path class="rhby84ipp"/><path class="oaj56ib0v"/><path class="tqqoyjbjl"/><path class="bw3k20ogo"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:data-2-bold" {...props}></Icon>
