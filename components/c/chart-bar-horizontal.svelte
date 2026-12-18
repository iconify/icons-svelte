<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/gp_8x1bzb.css';
import '../../css/l/laifmypui.css';
import '../../css/h/hrgfq43pm.css';
import '../../css/r/rnw71bytw.css';
import '../../css/h/hesib5wnl.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="gp_8x1bzb"><path class="laifmypui"/><path class="hrgfq43pm"/><path class="rnw71bytw"/><path class="hesib5wnl"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kubai-line:chart-bar-horizontal" {...props}></Icon>
