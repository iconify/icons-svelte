<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/ke2ar3iei.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ke2ar3iei"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:pointer-grab" {...props}></Icon>
