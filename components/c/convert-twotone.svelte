<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/y/y--uqlblo.css';
import '../../css/k/k6xinjbft.css';
import '../../css/i/it71cacow.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="y--uqlblo"/><path class="k6xinjbft"/><path class="it71cacow"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:convert-twotone" {...props}></Icon>
