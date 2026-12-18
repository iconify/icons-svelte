<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/ic69wac5s.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ic69wac5s"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:volume-mute" {...props}></Icon>
