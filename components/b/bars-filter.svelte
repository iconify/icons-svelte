<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/iofca4hfs.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="iofca4hfs"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="meteor-icons:bars-filter" {...props}></Icon>
