<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/gxq1b86fn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="gxq1b86fn"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:border-inner" {...props}></Icon>
