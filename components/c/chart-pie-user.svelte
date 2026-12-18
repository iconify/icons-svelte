<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/d-_z7y6rb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="d-_z7y6rb"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:chart-pie-user" {...props}></Icon>
