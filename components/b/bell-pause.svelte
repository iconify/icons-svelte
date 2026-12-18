<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/y9l_3ib7d.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="y9l_3ib7d"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:bell-pause" {...props}></Icon>
