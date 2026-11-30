<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hyn3wvbgg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="hyn3wvbgg"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:bitrise-logo" {...props}></Icon>
