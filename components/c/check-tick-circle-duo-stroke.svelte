<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/i2x13e2kj.css';
import '../../css/w/wk2-h0bju.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="i2x13e2kj"/><path class="wk2-h0bju"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:check-tick-circle-duo-stroke" {...props}></Icon>
