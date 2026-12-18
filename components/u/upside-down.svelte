<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/m/m4l-9ybuj.css';
import '../../css/v/v1w2x1bdg.css';
import '../../css/e/erpd2gbcd.css';
import '../../css/q/qb0oihwfu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="m4l-9ybuj"/><circle class="v1w2x1bdg"/><circle class="erpd2gbcd"/><path class="qb0oihwfu"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:upside-down" {...props}></Icon>
