<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/n/ncl-tcckk.css';
import '../../css/s/sal06itsk.css';
import '../../css/u/u6a2rvbov.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="ncl-tcckk"/><path class="sal06itsk"/><path class="u6a2rvbov"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:tokens" {...props}></Icon>
