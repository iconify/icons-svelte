<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/isd0c3b3c.css';
import '../../css/b/b5z_ai9mi.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="isd0c3b3c"/><path class="b5z_ai9mi"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:briefcase-job-contrast" {...props}></Icon>
