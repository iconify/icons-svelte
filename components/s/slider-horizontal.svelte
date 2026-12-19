<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/y/yl4lbgjwr.css';
import '../../css/b/befv50dbe.css';
import '../../css/u/uv7lk7bfs.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="yl4lbgjwr"/><path class="befv50dbe"/><path class="uv7lk7bfs"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:slider-horizontal" {...props}></Icon>
