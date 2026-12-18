<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/umi2krbez.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="umi2krbez"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:cloud-check" {...props}></Icon>
