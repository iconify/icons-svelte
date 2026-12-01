<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/ximao8b9k.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ximao8b9k"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:square-percentage-filled" {...props}></Icon>
