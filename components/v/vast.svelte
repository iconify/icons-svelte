<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/m9h7ohbwv.css';
import '../../css/j/j95_en9ym.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="m9h7ohbwv"/><path class="j95_en9ym"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="selfhst:vast" {...props}></Icon>
