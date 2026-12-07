<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/ebhx_33mr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ebhx_33mr"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="vadivam:chocolate-bar" {...props}></Icon>
