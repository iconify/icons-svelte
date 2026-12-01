<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/il4wgkbir.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="il4wgkbir"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:noise-reduction-filled" {...props}></Icon>
