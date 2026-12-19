<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cqj1g2bxl.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="cqj1g2bxl"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:circle-ellipse-horiz-line" {...props}></Icon>
