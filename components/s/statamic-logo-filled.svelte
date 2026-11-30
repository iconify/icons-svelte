<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/lctmss1sy.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="lctmss1sy"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:statamic-logo-filled" {...props}></Icon>
