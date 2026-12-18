<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/d/dwuxjkbqe.css';
import '../../css/n/nhuwnqb4c.css';
import '../../css/q/qxdcwkboq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="dwuxjkbqe"/><path class="nhuwnqb4c"/><rect class="qxdcwkboq"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:format-painter" {...props}></Icon>
