<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/m3jlwlm2c.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="m3jlwlm2c"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:arrow-badge-up" {...props}></Icon>
