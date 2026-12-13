<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/qhf7gtswu.css';
import '../../css/e/etci6mbvr.css';
import '../../css/q/qk2q5zbzh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="qhf7gtswu"/><path class="etci6mbvr"/><path class="qk2q5zbzh"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="lucide-extended:calendar-rss-filled" {...props}></Icon>
