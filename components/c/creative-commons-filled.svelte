<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tgepjmjlt.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="tgepjmjlt"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:creative-commons-filled" {...props}></Icon>
