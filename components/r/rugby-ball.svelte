<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/lb72w3bev.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="lb72w3bev"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:rugby-ball" {...props}></Icon>
