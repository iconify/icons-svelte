<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cwtkxbc_g.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="cwtkxbc_g"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:arrow-left-2-twotone" {...props}></Icon>
