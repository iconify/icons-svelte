<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/t/tdsdo0bzn.css';
import '../../css/y/y_w5x4jkz.css';
import '../../css/w/w8r8t-got.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="tdsdo0bzn"/><path class="y_w5x4jkz"/><path class="w8r8t-got"/><path class="tdsdo0bzn"/><path class="y_w5x4jkz"/><path class="w8r8t-got"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:template-duotone" {...props}></Icon>
