<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tfh0_p93k.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="tfh0_p93k"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:cube-unfolded-filled" {...props}></Icon>
