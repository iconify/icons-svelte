<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/y2g4is_ts.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="y2g4is_ts"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="simple-icons:nx" {...props}></Icon>
