<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/iywf2_pdx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="iywf2_pdx"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="meteor-icons:chevrons-right" {...props}></Icon>
