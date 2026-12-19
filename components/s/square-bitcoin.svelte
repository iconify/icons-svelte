<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/iyuvjob4q.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="iyuvjob4q"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:square-bitcoin" {...props}></Icon>
