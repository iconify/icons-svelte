<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/sexry91pz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="sexry91pz"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:ruler-2-filled" {...props}></Icon>
