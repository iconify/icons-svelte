<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/m5vd7cbhm.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="m5vd7cbhm"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:line-point-triangle-left" {...props}></Icon>
