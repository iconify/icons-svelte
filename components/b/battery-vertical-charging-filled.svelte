<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/a7tfzyq_g.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="a7tfzyq_g"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:battery-vertical-charging-filled" {...props}></Icon>
