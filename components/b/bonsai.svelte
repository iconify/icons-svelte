<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/s/s8p7xmbvn.css';
import '../../css/a/a4yvsd3cp.css';
import '../../css/p/phcbc8b-d.css';
import '../../css/j/j-y6g3l2f.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="s8p7xmbvn"/><path class="a4yvsd3cp"/><rect class="phcbc8b-d"/><rect class="j-y6g3l2f"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:bonsai" {...props}></Icon>
