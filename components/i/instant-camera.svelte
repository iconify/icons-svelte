<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/j/jmxurkbmw.css';
import '../../css/t/tssd8hy9b.css';
import '../../css/q/qxbjh0bgh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="jmxurkbmw"/><circle class="tssd8hy9b"/><path class="qxbjh0bgh"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:instant-camera" {...props}></Icon>
