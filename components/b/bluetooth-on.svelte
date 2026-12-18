<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/kcfb-z5mi.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="kcfb-z5mi"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:bluetooth-on" {...props}></Icon>
