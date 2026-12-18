<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/aty5_keqt.css';
import '../../css/u/u7h1-leds.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="aty5_keqt"/><path class="u7h1-leds"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:chevron-big-left-contrast" {...props}></Icon>
