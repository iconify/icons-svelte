<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/x_75g_6df.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="x_75g_6df"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="hugeicons:circle-gauge" {...props}></Icon>
