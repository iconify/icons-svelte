<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/oyl983bvf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="oyl983bvf"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:circuit-microphone" {...props}></Icon>
