<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/c/cwnpgv3-c.css';
import '../../css/x/xion5pbdh.css';
import '../../css/u/uege8vbyu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="cwnpgv3-c"/><path class="xion5pbdh"/><path class="uege8vbyu"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:money-forbidden-bold" {...props}></Icon>
