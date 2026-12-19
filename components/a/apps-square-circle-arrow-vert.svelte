<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/y-uz1db1o.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="y-uz1db1o"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:apps-square-circle-arrow-vert" {...props}></Icon>
