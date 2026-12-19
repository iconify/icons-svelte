<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/t9zo_hbkn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="t9zo_hbkn"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:chart-pie-8" {...props}></Icon>
