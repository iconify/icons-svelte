<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/q/qd-oy9bjs.css';
import '../../css/z/zexs2acwu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="qd-oy9bjs"/><path class="zexs2acwu"/><line x1="2.75" x2="21.25" y1="20.5" y2="20.5"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:standing-stones" {...props}></Icon>
