<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/k/k3fum3bfs.css';
import '../../css/z/z1ybk3w5h.css';
import '../../css/g/gi7preq4v.css';
import '../../css/n/n2wlip-7g.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="k3fum3bfs"/><path class="z1ybk3w5h"/><path class="gi7preq4v"/><path class="n2wlip-7g"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:text-wrap" {...props}></Icon>
