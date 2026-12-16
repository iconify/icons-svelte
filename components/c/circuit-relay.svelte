<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jku_dtb-f.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="jku_dtb-f"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:circuit-relay" {...props}></Icon>
