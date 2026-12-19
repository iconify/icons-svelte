<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/ule3n6_7w.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ule3n6_7w"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:emoji-snooze" {...props}></Icon>
