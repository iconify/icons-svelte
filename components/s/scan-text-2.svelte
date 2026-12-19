<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/i71cz_z7l.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="i71cz_z7l"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:scan-text-2" {...props}></Icon>
