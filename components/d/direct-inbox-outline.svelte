<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/k/k709ffgdo.css';
import '../../css/x/xt3b8dlnv.css';
import '../../css/b/bjyvkbolj.css';
import '../../css/b/bw4611n2n.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="k709ffgdo"/><path class="xt3b8dlnv"/><path class="bjyvkbolj"/><path class="bw4611n2n"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:direct-inbox-outline" {...props}></Icon>
