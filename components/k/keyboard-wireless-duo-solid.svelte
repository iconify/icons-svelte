<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/m8_0hlb1y.css';
import '../../css/v/v936ahbgu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="m8_0hlb1y"/><path class="v936ahbgu"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:keyboard-wireless-duo-solid" {...props}></Icon>
