<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/wi7x5pbbt.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="wi7x5pbbt"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:tip-lightning" {...props}></Icon>
