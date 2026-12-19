<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/ijububb7g.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ijububb7g"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:calendar-plus" {...props}></Icon>
