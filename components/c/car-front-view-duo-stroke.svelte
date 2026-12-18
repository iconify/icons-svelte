<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/vmofqhb4z.css';
import '../../css/g/gk2qksbkm.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="vmofqhb4z"/><path class="gk2qksbkm"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:car-front-view-duo-stroke" {...props}></Icon>
