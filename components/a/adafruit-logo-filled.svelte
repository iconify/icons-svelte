<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/q1x8xmblm.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="q1x8xmblm"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:adafruit-logo-filled" {...props}></Icon>
