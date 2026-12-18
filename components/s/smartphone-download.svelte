<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dhv_nobqw.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="dhv_nobqw"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:smartphone-download" {...props}></Icon>
