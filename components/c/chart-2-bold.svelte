<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/db8v5hb4a.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="db8v5hb4a"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:chart-2-bold" {...props}></Icon>
