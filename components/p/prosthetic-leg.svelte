<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/bmxn5cc6u.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="bmxn5cc6u"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:prosthetic-leg" {...props}></Icon>
