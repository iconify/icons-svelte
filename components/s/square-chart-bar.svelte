<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/zl2kmn-cg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="zl2kmn-cg"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:square-chart-bar" {...props}></Icon>
