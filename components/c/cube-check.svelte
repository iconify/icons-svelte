<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/a/adm5quhcn.css';
import '../../css/b/b10w_8bnw.css';
import '../../css/y/ydbuczb5t.css';
import '../../css/a/a1e46vbik.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="adm5quhcn"/><path class="b10w_8bnw"/><path class="ydbuczb5t"/><path class="a1e46vbik"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:cube-check" {...props}></Icon>
