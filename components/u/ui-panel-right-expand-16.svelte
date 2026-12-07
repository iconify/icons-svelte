<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/a5z_d3bka.css';
import '../../css/w/wk8n8abhk.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":16,"height":16};
const content = `<path class="a5z_d3bka"/><path clip-rule="evenodd" class="wk8n8abhk"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qlementine-icons:ui-panel-right-expand-16" {...props}></Icon>
