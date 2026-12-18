<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/l/lxzz25ofp.css';
import '../../css/w/wym6vubyl.css';
import '../../css/q/q85zcbchq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="lxzz25ofp"/><circle class="wym6vubyl"/><path class="q85zcbchq"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:child-seat" {...props}></Icon>
