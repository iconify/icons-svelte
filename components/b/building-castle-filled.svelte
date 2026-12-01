<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/sgt94m15t.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="sgt94m15t"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:building-castle-filled" {...props}></Icon>
