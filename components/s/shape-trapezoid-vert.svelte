<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jokig0pbm.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="jokig0pbm"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:shape-trapezoid-vert" {...props}></Icon>
