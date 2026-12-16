<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/i7boolbam.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="i7boolbam"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="meteor-icons:google-drive" {...props}></Icon>
