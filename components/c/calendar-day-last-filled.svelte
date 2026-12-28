<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/gn6e61b-c.css';
import '../../css/k/kfu6t5n0o.css';
import '../../css/g/gjba8cbzj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="gn6e61b-c"/><path clip-rule="evenodd" class="kfu6t5n0o"/><path class="gjba8cbzj"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="lucide-extended:calendar-day-last-filled" {...props}></Icon>
