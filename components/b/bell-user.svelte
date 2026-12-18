<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/oydhabbrm.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="oydhabbrm"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:bell-user" {...props}></Icon>
