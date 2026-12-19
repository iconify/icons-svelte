<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/vf49z2b_t.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="vf49z2b_t"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:refresh-2-plus" {...props}></Icon>
