<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/qqb4oqo7s.css';
import '../../css/l/lwvlbx_qh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="qqb4oqo7s"/><path class="lwvlbx_qh"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="lucide-extended:calendar-arrow-down-filled" {...props}></Icon>
