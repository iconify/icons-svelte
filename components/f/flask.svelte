<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/mb2p-lbdf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="mb2p-lbdf"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="meteor-icons:flask" {...props}></Icon>
