<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/i7g4vk4si.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="i7g4vk4si"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:premium-rights-filled" {...props}></Icon>
