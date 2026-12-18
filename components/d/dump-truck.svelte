<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/p/pfy_2vb2f.css';
import '../../css/u/uyaerccrt.css';
import '../../css/y/yhi1sj4jx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="pfy_2vb2f"/><line x1="8.75" x2="15.25" y1="17.5" y2="17.5"/><circle class="uyaerccrt"/><circle class="yhi1sj4jx"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:dump-truck" {...props}></Icon>
