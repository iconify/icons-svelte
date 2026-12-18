<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/mun2a1scg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="mun2a1scg"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:home-alt" {...props}></Icon>
