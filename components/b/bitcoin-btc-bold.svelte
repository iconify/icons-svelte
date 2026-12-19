<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/u/ua7maqfvr.css';
import '../../css/d/d9ar_0bek.css';
import '../../css/s/s-ezmqy0p.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="ua7maqfvr"/><path class="d9ar_0bek"/><path class="s-ezmqy0p"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:bitcoin-btc-bold" {...props}></Icon>
