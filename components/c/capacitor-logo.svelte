<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dmn9dabdo.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="dmn9dabdo"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:capacitor-logo" {...props}></Icon>
