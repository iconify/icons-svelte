<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/lsov6efze.css';
import '../../css/q/qu7n0xkar.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="lsov6efze"/><path class="qu7n0xkar"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:check-tick-square-broken-duo-stroke" {...props}></Icon>
