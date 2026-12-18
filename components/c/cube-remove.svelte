<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/a/adm5quhcn.css';
import '../../css/s/sva1m0jvc.css';
import '../../css/x/xnkof9ozg.css';
import '../../css/y/y-f60w8df.css';
import '../../css/y/y7odncxif.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="adm5quhcn"/><path class="sva1m0jvc"/><path class="xnkof9ozg"/><path class="y-f60w8df"/><path class="y7odncxif"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:cube-remove" {...props}></Icon>
