<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/nt_mmzr0e.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="nt_mmzr0e"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:search-2-check" {...props}></Icon>
