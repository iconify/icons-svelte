<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/p09qbkggp.css';
import '../../css/q/qu7n0xkar.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="p09qbkggp"/><path class="qu7n0xkar"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:check-tick-circle-broken-duo-stroke" {...props}></Icon>
