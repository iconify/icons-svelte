<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/yvf_atimf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="yvf_atimf"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:slice-filled" {...props}></Icon>
