<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/t/tzng3ybmj.css';
import '../../css/x/xynqm8kyd.css';
import '../../css/w/wsctirbvr.css';
import '../../css/c/cya2h9bxi.css';
import '../../css/z/zi52l2bkp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="tzng3ybmj"/><path class="xynqm8kyd"/><path class="wsctirbvr"/><path class="cya2h9bxi"/><path class="zi52l2bkp"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:bell-dot-filled" {...props}></Icon>
