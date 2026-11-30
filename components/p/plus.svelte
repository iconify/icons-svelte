<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/syaekebtb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="syaekebtb"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:plus" {...props}></Icon>
