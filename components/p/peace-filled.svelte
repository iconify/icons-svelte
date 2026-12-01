<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/my8b55yhs.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="my8b55yhs"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:peace-filled" {...props}></Icon>
