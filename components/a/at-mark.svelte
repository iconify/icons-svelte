<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/f2p_x3tze.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="f2p_x3tze"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:at-mark" {...props}></Icon>
