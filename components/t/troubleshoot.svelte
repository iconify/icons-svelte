<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/psi737zew.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="psi737zew"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:troubleshoot" {...props}></Icon>
