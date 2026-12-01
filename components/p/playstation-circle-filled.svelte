<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/mboh_tbvs.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="mboh_tbvs"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:playstation-circle-filled" {...props}></Icon>
