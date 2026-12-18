<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/igz_o1b1r.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="igz_o1b1r"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:arrow-badge-left" {...props}></Icon>
