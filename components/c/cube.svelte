<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/a/adm5quhcn.css';
import '../../css/b/b10w_8bnw.css';
import '../../css/c/c_qic1b0e.css';
import '../../css/t/tv2f2ub6j.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="adm5quhcn"/><path class="b10w_8bnw"/><path class="c_qic1b0e"/><path class="tv2f2ub6j"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:cube" {...props}></Icon>
