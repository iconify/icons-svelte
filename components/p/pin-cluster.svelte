<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/wza_ru00o.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="wza_ru00o"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:pin-cluster" {...props}></Icon>
