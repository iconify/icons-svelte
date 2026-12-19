<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/nysf66g_l.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="nysf66g_l"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:calendar-2-days" {...props}></Icon>
