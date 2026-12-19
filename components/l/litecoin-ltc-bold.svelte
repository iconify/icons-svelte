<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/ggbyl2bgf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ggbyl2bgf"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:litecoin-ltc-bold" {...props}></Icon>
