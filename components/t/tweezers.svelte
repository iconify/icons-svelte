<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/acdim8b4h.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="acdim8b4h"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kubai-line:tweezers" {...props}></Icon>
