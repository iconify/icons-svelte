<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/nk9khmbaf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="nk9khmbaf"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:file-alert-filled" {...props}></Icon>
