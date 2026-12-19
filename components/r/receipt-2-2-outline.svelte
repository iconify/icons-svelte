<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/d/d6v_3kr6k.css';
import '../../css/c/cca7nxb6m.css';
import '../../css/a/aporv1bll.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="d6v_3kr6k"/><path class="cca7nxb6m"/><path class="aporv1bll"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:receipt-2-2-outline" {...props}></Icon>
