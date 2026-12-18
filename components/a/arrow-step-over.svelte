<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/c/ccl-6x_0t.css';
import '../../css/q/qy2wjvotv.css';
import '../../css/e/ec23o83kv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="ccl-6x_0t"/><path class="qy2wjvotv"/><circle class="ec23o83kv"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:arrow-step-over" {...props}></Icon>
