<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/s/su-9xqn6e.css';
import '../../css/a/adm5quhcn.css';
import '../../css/h/h_hnep6eb.css';
import '../../css/p/py7pribrx.css';
import '../../css/t/t2i3gebcp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="su-9xqn6e"/><path class="adm5quhcn"/><path class="h_hnep6eb"/><path class="py7pribrx"/><path class="t2i3gebcp"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:cube-search" {...props}></Icon>
