<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hs4539scf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="hs4539scf"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:mail-lock" {...props}></Icon>
