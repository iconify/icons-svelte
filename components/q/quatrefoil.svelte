<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/qmxl1okgj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="qmxl1okgj"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:quatrefoil" {...props}></Icon>
