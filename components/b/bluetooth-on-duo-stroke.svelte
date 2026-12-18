<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jxxussbdq.css';
import '../../css/m/m-ju5__ft.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="jxxussbdq"/><path class="m-ju5__ft"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:bluetooth-on-duo-stroke" {...props}></Icon>
