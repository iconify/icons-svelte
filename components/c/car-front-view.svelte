<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/t1v6gns_r.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="t1v6gns_r"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:car-front-view" {...props}></Icon>
