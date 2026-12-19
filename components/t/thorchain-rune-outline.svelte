<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/ou_r-w5tv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ou_r-w5tv"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:thorchain-rune-outline" {...props}></Icon>
