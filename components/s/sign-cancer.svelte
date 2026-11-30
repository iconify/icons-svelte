<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xfq3ie5eb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="xfq3ie5eb"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="esoteric:sign-cancer" {...props}></Icon>
