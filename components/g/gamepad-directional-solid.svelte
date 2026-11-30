<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xbr0l73ox.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="xbr0l73ox"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:gamepad-directional-solid" {...props}></Icon>
