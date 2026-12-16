<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/s459fybqk.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="s459fybqk"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:arrow-right-left-solid" {...props}></Icon>
