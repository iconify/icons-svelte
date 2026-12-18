<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/ms5nu5bup.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ms5nu5bup"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:tv-solid" {...props}></Icon>
