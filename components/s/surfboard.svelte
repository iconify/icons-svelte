<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/eig4r-u0u.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="eig4r-u0u"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:surfboard" {...props}></Icon>
