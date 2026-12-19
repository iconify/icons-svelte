<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xn62y5hcw.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="xn62y5hcw"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:circle-chevron-double-down" {...props}></Icon>
