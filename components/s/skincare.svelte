<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/p/p3_s9bbsq.css';
import '../../css/b/b7zcpkbvu.css';
import '../../css/s/s9yqkobhu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="p3_s9bbsq"/><path class="b7zcpkbvu"/><path class="s9yqkobhu"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:skincare" {...props}></Icon>
