<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tj8x_ebih.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="tj8x_ebih"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:number-0" {...props}></Icon>
