<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/osi_k__za.css';
import '../../css/h/h9be41bds.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="osi_k__za"/><path class="h9be41bds"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:notion-duo-solid" {...props}></Icon>
