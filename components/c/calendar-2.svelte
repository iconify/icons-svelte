<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/l7i61kbsx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="l7i61kbsx"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:calendar-2" {...props}></Icon>
